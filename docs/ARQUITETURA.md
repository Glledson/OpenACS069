# OpenACS069 — arquitetura de implementação

**Status:** plano técnico; **Fase 0 fechada em 25/11/2026**.
**Base:** GenieACS **1.2.16 estável** · **Alvo:** Debian 13 + Docker · **Proxy:** Caddy com TLS.
**Escala alvo:** mais de 1000 CPEs.

Este documento traduz a visão do `README.md` (instalação, implantação, atualização) em componentes,
fluxos e decisões verificáveis. Fatos do GenieACS foram conferidos na documentação oficial em
25/11/2026. Use a documentação **stable (1.2.x)**, não a `latest` (1.3.0-dev, instável).

---

## 1. Escopo

**Dentro:** ACS TR-069/CWMP para CPEs de ISP (>1000 dispositivos), com provisionamento configurável,
interface de operação, distribuição mista de firmware e atualização segura do próprio ACS.

**Fora (por enquanto):** TR-369/USP, gestão de assinantes/financeiro, emissão de certificados por
CPE, integração com sistema de gestão do ISP, alta disponibilidade multi-servidor.

---

## 2. Visão geral

```
   CPEs / ONTs (>1000)
        |  CWMP sobre HTTPS
        |  URL do ACS via DHCP option 43 OU OMCI (OLT)
        v
   ┌────────────────────────── Internet ──────────────────────────┐
   │                    Caddy (TLS, :443)                         │
   │   acs.<dominio>   -> genieacs-cwmp:7547                      │
   │   ui.<dominio>    -> genieacs-ui:3000                        │
   │   files.<dominio> -> genieacs-fs:7567                        │
   └────────────────────────────┬─────────────────────────────────┘
                                v
   ┌──────────────────────────────────────────────────────────────┐
   │                 Docker Compose (Debian 13)                   │
   │                                                              │
   │  ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌────────┐ │
   │  │ genieacs- │   │ genieacs- │   │ genieacs- │   │genieacs│ │
   │  │   cwmp    │   │   nbi     │   │    fs     │   │  -ui   │ │
   │  │  :7547    │   │  :7557    │   │  :7567    │   │ :3000  │ │
   │  │ workers>1 │   │  loopback │   │           │   │        │ │
   │  └─────┬─────┘   └─────┬─────┘   └─────┬─────┘   └───┬────┘ │
   │        \          (sem auth)           |             |      │
   │         \              |               |             |      │
   │          └──────────────┼───────────────┴─────────────┘      │
   │                         v                                    │
   │                  ┌─────────────┐                            │
   │                  │  MongoDB    │  devices, tasks, presets,  │
   │                  │  :27017     │  provisions, files, users  │
   │                  └──────┬──────┘                            │
   └─────────────────────────┼────────────────────────────────────┘
                             v
                 backup local + cópia externa
```

---

## 3. Componentes

| Serviço | Porta default | Bind default | Papel | Exposição decidida |
|---|---|---|---|---|
| `genieacs-cwmp` | 7547 | `::` | Endpoint CWMP; recebe Inform, executa provisions, devolve comandos | Público via Caddy (`acs.<dominio>`, HTTPS) |
| `genieacs-nbi` | 7557 | `127.0.0.1` | API REST de automação e da própria UI | **Só loopback** — sem auth por design |
| `genieacs-fs` | 7567 | `::` | Distribui firmware/imagens | Via Caddy (`files.<dominio>`); `FS_URL_PREFIX` obrigatório |
| `genieacs-ui` | 3000 | `::` | Interface web de operação | Via Caddy (`ui.<dominio>`, HTTPS) |
| `caddy` | 80/443 | — | TLS automático, roteamento por host | Única porta aberta na borda |
| MongoDB | 27017 | — | Persistência de devices, tarefas, presets, scripts e arquivos | Rede interna do Compose, sem porta publicada |

> O NBI não tem autenticação: publicar 7557 é dar controle total do ACS a quem alcançar a porta.

**Escala (>1000 CPEs):** `GENIEACS_CWMP_WORKER_PROCESSES=0` (padrão) já usa todos os cores; avaliar
número de cores do host e, se necessário, replicar `genieacs-cwmp` atrás de balanceador — a doc
oficial permite múltiplas instâncias de cada serviço em load balancing/failover. Monitorar
fila de `tasks`, tempo de processamento de Inform e conexões simultâneas antes do rollout.

---

## 4. Fluxos principais

### 4.1 Provisionamento de um CPE (o coração do sistema)

1. O CPE descobre a URL do ACS por **DHCP option 43** ou por **OMCI via OLT** (mecanismo dependente
   do vendor da OLT/ONT — documentar o comando específico no runbook da Fase 3).
2. O CPE conecta em `https://acs.<dominio>/` e envia **Inform** (serial, modelo, parâmetros).
3. O `genieacs-cwmp` grava/atualiza o device no Mongo e executa os **presets** cuja condição casa
   (ex.: `DeviceID.Model`, tag `novo`).
4. Cada preset chama um **provision** (JavaScript) que declara os parâmetros via `declare()`,
   `set()` e `commit()` — nunca "adivinha" valores.
5. Se houver mudança, o ACS responde com `SetParameterValues`/`Reboot` etc.
6. O resultado volta em novo Inform; o device fica com `tags` e parâmetros atualizados.
7. A UI mostra device, parâmetros, tarefas pendentes e histórico de sessões.

**Regra de ouro:** valor de configuração só existe em preset/provision versionado no Git. A UI é
visão operacional, não fonte da verdade para regras de negócio.

### 4.2 Firmware misto

- **Modelos críticos:** arquivos no `genieacs-fs`, sob controle do ISP, versionados e com
  `GENIEACS_FS_URL_PREFIX=https://files.<dominio>/` (senão o CPE recebe URL inalcançável).
- **Demais modelos:** URL do fabricante, declarada no provision — sem hospedar arquivo, mas com
  dependência externa (registrada como risco).
- Em ambos os casos, o Download é disparado por provision, nunca digitado na mão na UI.

### 4.3 Operação e automação

- Interface: `genieacs-ui` atrás do Caddy, com login local do GenieACS por enquanto.
- Automação: chamadas ao NBI (`127.0.0.1:7557`) de scripts na própria máquina ou containers da
  mesma rede — nunca de fora.
- Consultas úteis: listar devices por tag, disparar tarefa, ler parâmetro, aplicar preset.

### 4.4 Atualização do próprio OpenACS

1. Versão fixada: **GenieACS 1.2.16**; Mongo fixado no `.env`. Nunca `latest`.
2. Antes de subir: dump do Mongo + cópia do `.env`, presets e provisions.
3. Subir em staging (ou CPE de teste) e checar: login na UI, Inform de teste, provision aplicado,
   Download de firmware local e externo.
4. Aplicar em produção; rollback = voltar à tag anterior da imagem + restaurar dump.

Migrações de esquema do Mongo não são revertidas automaticamente — backup primeiro.

---

## 5. Persistência e configuração

### 5.1 Dados (coleções principais — conferir na 1.2.16)

| Coleção | Conteúdo |
|---|---|
| `devices` | CPEs, parâmetros, tags, última sessão |
| `tasks` | comandos pendentes (set, get, download, reboot) |
| `presets` | regras de aplicação por condição |
| `provisions` | scripts JavaScript de provisionamento |
| `virtualParameters` | parâmetros calculados |
| `files` | firmware servido pelo FS |
| `users`, `permissions`, `sessions` | acesso à UI |

O volume do Mongo é o único estado durável do ACS. Backup local **e** externo.

### 5.2 Variáveis (prefixo obrigatório `GENIEACS_`)

| Variável | Uso | Valor planejado |
|---|---|---|
| `GENIEACS_MONGODB_CONNECTION_URL` | conexão com o banco | `mongodb://mongo:27017/genieacs` (rede interna) |
| `GENIEACS_UI_JWT_SECRET` | assina cookie da UI | gerado no install, 48–64 caracteres, no `.env` |
| `GENIEACS_CWMP_PORT`, `NBI_PORT`, `FS_PORT`, `UI_PORT` | portas | 7547 / 7557 / 7567 / 3000 |
| `GENIEACS_NBI_INTERFACE` | bind do NBI | `127.0.0.1` (manter) |
| `GENIEACS_CWMP_WORKER_PROCESSES` | workers do CWMP | `0` (todos os cores), ajustar após teste de carga |
| `GENIEACS_EXT_DIR` | scripts de extensão | volume montado do repo |
| `GENIEACS_FS_URL_PREFIX` | URL pública do FS | `https://files.<dominio>/` |
| `GENIEACS_CWMP_SSL_CERT` / `_KEY` | TLS no CWMP | **não usar**: TLS termina no Caddy |
| `GENIEACS_*_ACCESS_LOG_FILE` | logs de acesso | `/var/log/genieacs/...`, com logrotate 30 dias |

> **Divergência de docs:** o guia sugere JWT de 128 bytes hex (256 caracteres), mas a referência
> limita `UI_JWT_SECRET` a 64 caracteres. Gerar 48–64 e validar o login na Fase 1.

---

## 6. Decisões tomadas

| # | Decisão | Motivo |
|---|---|---|
| 1 | **GenieACS 1.2.16 estável** | Última estável; 1.2.15 corrigiu RCE crítico e 1.2.16 corrigiu regressão na UI. 1.3.0-dev é instável |
| 2 | **Debian 13 + Docker Compose** | Repetível e isolado; padrão dos projetos anteriores |
| 3 | **Caddy + domínio próprio** | TLS automático via Let's Encrypt; uma única porta de entrada |
| 4 | NBI em `127.0.0.1`, sem porta publicada | API sem autenticação por design |
| 5 | UI e CWMP atrás do Caddy | HTTPS obrigatório em produção; TLS centralizado |
| 6 | `FS_URL_PREFIX` = `https://files.<dominio>/` | CPE precisa de URL publicamente alcançável |
| 7 | **Escala alvo > 1000 CPEs** | Dimensionar workers, fila de tasks e backup desde o início |
| 8 | URL do ACS via **DHCP option 43 e OMCI da OLT** | Cobre CPEs comuns e ONTs gerenciadas pela OLT |
| 9 | Firmware **misto** (FS local para críticos, fabricante para o resto) | Controle onde importa, sem hospedar tudo |
| 10 | Backup **local + externo** (inclui `.env`) | Sobreviver à falha do host |
| 11 | Versões fixadas em `.env`, nunca `latest` | Atualização previsível é objetivo do projeto |
| 12 | Presets/provisions versionados no Git | Regras auditáveis e reproduzíveis |
| 13 | Começar por plano, não código | Decisão do usuário para evitar retrabalho |

---

## 7. Riscos e mitigações

| Risco | Mitigação |
|---|---|
| NBI exposto = controle total sem auth | Bind em loopback; firewall; nunca publicar 7557 |
| >1000 CPEs satura o CWMP | Workers = cores; teste de carga; observar fila de `tasks` e tempo de Inform |
| URL do ACS divergente entre DHCP 43 e OMCI | Documentar as duas origens; validar com CPE e ONT reais no piloto |
| OMCI é específico por vendor da OLT | Registrar comando/modelo exato no runbook da Fase 3 |
| Firmware do fabricante indisponível | Usar FS local para modelos críticos; monitorar falhas de Download |
| `FS_URL_PREFIX` errado | Testar Download real com CPE atrás do Caddy |
| Atualização quebra provisions | Versão fixada + staging + smoke test + dump antes |
| Mongo sem auth na rede interna | Rede interna do Compose, sem publicar 27017 |
| Perda do host = perda do backup local | Cópia externa automática do dump + `.env` |
| Crescimento de logs/histórico | logrotate 30 dias e política de retenção |

---

## 8. Fase 0 — encerrada (25/11/2026)

| Pendência anterior | Decisão |
|---|---|
| Domínio e TLS | Caddy + domínio próprio, Let's Encrypt |
| Escala e vendors | >1000 CPEs; dimensionar desde já |
| Distribuição da URL do ACS | DHCP option 43 **e** OMCI da OLT |
| Firmware | Misto: FS local (críticos) + URL do fabricante |
| Versão do GenieACS | 1.2.16 estável |
| Backup offsite | Local + externo, com `.env` |

**Inputs ainda necessários para a Fase 1 (não são decisões de arquitetura):**
nome real do domínio, credenciais do destino externo do backup, modelos/vendores específicos dos
CPEs e da OLT (para escrever presets e o comando OMCI no runbook).

---

## 9. Fontes

- `https://docs.genieacs.com/en/stable/` — documentação da versão estável (1.2.x).
- `https://docs.genieacs.com/en/stable/installation-guide.html` — componentes, pré-requisitos
  (Node ≥ 12.13, MongoDB ≥ 3.6), systemd, JWT, logrotate.
- `https://docs.genieacs.com/en/stable/environment-variables.html` — portas, binds, variáveis.
- `https://github.com/genieacs/genieacs/releases` — v1.2.16 (latest estável).
- `https://genieacs.com/blog/2026/03/26/genieacs-1.2.15-released/` — correção de RCE crítico.
- `https://docs.genieacs.com/en/latest/api-reference.html` — NBI REST.
- `docs/ROADMAP.md` — próximas fases e entregáveis.
