# OpenACS069 — arquitetura de implementação

**Status:** plano técnico (25/11/2026). Nada disso está implementado ainda.
**Base decidida:** GenieACS · **Alvo decidido:** Debian 13 + Docker.

Este documento traduz a visão do `README.md` (instalação, implantação, atualização) em componentes,
fluxos e decisões verificáveis. Fatos do GenieACS foram conferidos na documentação oficial
(`docs.genieacs.com`, acessada em 25/11/2026).

---

## 1. Escopo

**Dentro:** ACS TR-069/CWMP para CPEs de ISP, com provisionamento configurável, interface de
operação, distribuição de firmware e atualização segura do próprio ACS.

**Fora (por enquanto):** TR-369/USP, gestão de assinantes/financeiro, emissão de certificados por
CPE, integração com sistema de gestão do ISP, alta disponibilidade multi-servidor.

---

## 2. Visão geral

```
   CPEs (roteadores/ONTs)
        |  TR-069 / CWMP (HTTP ou HTTPS)
        v
   ┌──────────────────────────────────────────────────────────────┐
   │                    Docker Compose (Debian 13)                │
   │                                                              │
   │  ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌────────┐ │
   │  │ genieacs- │   │ genieacs- │   │ genieacs- │   │genieacs│ │
   │  │   cwmp    │   │   nbi     │   │    fs     │   │  -ui   │ │
   │  │  :7547    │   │  :7557    │   │  :7567    │   │ :3000  │ │
   │  └─────┬─────┘   └─────┬─────┘   └─────┬─────┘   └───┬────┘ │
   │        \          (sem auth)           |             |      │
   │         \              |               |             |      │
   │          └──────────────┼───────────────┴─────────────┘      │
   │                         v                                    │
   │                  ┌─────────────┐                            │
   │                  │  MongoDB    │  devices, tasks, presets,  │
   │                  │  :27017     │  provisions, files, users  │
   │                  └──────┬──────┘                            │
   │                         | volume persistente                │
   └─────────────────────────┼────────────────────────────────────┘
                             v
                     backup (dump + config)
```

---

## 3. Componentes

| Serviço | Porta default | Bind default | Papel | Exposição planejada |
|---|---|---|---|---|
| `genieacs-cwmp` | 7547 | `::` | Endpoint CWMP onde os CPEs conectam; recebe Inform, executa provisions e devolve comandos | **Público** (CPEs), com TLS no fronts |
| `genieacs-nbi` | 7557 | `127.0.0.1` | API REST para automação e para a própria UI | **Só loopback** — sem autenticação por design |
| `genieacs-fs` | 7567 | `::` | Distribui arquivos de firmware/imagem para os CPEs | Interno ou via proxy; `FS_URL_PREFIX` se estiver atrás de proxy |
| `genieacs-ui` | 3000 | `::` | Interface web de operação | **Atrás de reverse proxy com HTTPS e login** |
| MongoDB | 27017 | — | Persistência de dispositivos, tarefas, presets, scripts e arquivos | Rede interna do Compose, sem porta publicada |
| Reverse proxy | 443 (8080 no dev) | — | TLS, autenticação da UI, header seguro no NBI | **Proposta a confirmar** (Caddy ou nginx) |

> O NBI não tem autenticação: a documentação recomenda mantê-lo em loopback e, se precisar de
> acesso remoto, protegê-lo com reverse proxy que adicione autenticação. Publicar 7557 é
> equivalente a dar controle total do ACS a quem alcançar a porta.

---

## 4. Fluxos principais

### 4.1 Provisionamento de um CPE (o coração do sistema)

1. O CPE conecta em `http(s)://<acs>/:7547` e envia **Inform** (serial, modelo, parâmetros).
2. O `genieacs-cwmp` grava/atualiza o device no MongoDB e executa os **presets** cuja condição casa
   (ex.: `DeviceID.Model` = certo modelo, ou tag `novo`).
3. Cada preset chama um **provision** (script JavaScript) que declara os parâmetros desejados via
   `declare()`, `set()` e `commit()` — nunca "adivinha" valores.
4. Se houver mudança, o ACS responde ao Inform com `SetParameterValues`/`Reboot` etc.
5. O resultado volta em um novo Inform; o device fica com `tags` e parâmetros atualizados.
6. A UI mostra o device, seus parâmetros, tarefas pendentes e histórico de sessões.

**Regra de ouro (mesma do IAgo):** valor de configuração só existe em preset/provision versionado
no repositório. A UI é visão operacional, não fonte da verdade para regras de negócio.

### 4.2 Firmware

- Pequeno volume: `genieacs-fs` (:7567) guarda o arquivo no Mongo e gera a URL de Download.
- Se FS e CWMP estiverem atrás de proxy ou em hosts diferentes, definir `GENIEACS_FS_URL_PREFIX`
  com a URL pública, senão o CPE recebe um endereço que não alcança.
- Firmware é sempre **declarado por provision** (parâmetro `URL` + `Download`), não digitado na mão.

### 4.3 Operação e automação

- Interface: `genieacs-ui` (:3000) atrás do proxy; login local do GenieACS por enquanto.
- Automação: chamadas ao NBI (`127.0.0.1:7557`) a partir de scripts na própria máquina ou de
  containers na mesma rede — nunca de fora.
- Consultas úteis: listar devices por tag, disparar tarefa, ler parâmetro, aplicar preset.

### 4.4 Atualização do próprio OpenACS (o terceiro objetivo do README)

1. Fixar versão de `genieacs` e `mongo` em um arquivo de versões (`.env`), nunca `latest`.
2. Antes de subir: `backup` do Mongo + cópia do `.env` e dos scripts de provision.
3. Subir em staging (ou com um CPE de teste) e checar: login na UI, Inform de teste, provision
   aplicado, download de firmware.
4. Só então aplicar em produção; rollback = voltar a tag anterior da imagem + restaurar dump.

Migrações de esquema do Mongo feitas pelo GenieACS não são revertidas automaticamente — backup
primeiro, downgrade depois só se o release permitir.

---

## 5. Persistência e configuração

### 5.1 Dados (coleções principais do Mongo — conferir na versão fixada)

| Coleção | Conteúdo |
|---|---|
| `devices` | CPEs, parâmetros, tags, última sessão |
| `tasks` | comandos pendentes (set, get, download, reboot) |
| `presets` | regras de aplicação por condição |
| `provisions` | scripts JavaScript de provisionamento |
| `virtualParameters` | parâmetros calculados |
| `files` | firmware/imagens servidas pelo FS |
| `users`, `permissions`, `sessions` | acesso à UI |

O volume do Mongo é o único estado durável do ACS. **Sem ele + sem o `.env`, não há recuperação.**

### 5.2 Variáveis (todas com prefixo `GENIEACS_`)

| Variável | Uso | Valor planejado |
|---|---|---|
| `GENIEACS_MONGODB_CONNECTION_URL` | conexão com o banco | `mongodb://mongo:27017/genieacs` (rede interna) |
| `GENIEACS_UI_JWT_SECRET` | assina o cookie da UI | gerado no install, guardado no `.env` |
| `GENIEACS_CWMP_PORT`, `GENIEACS_NBI_PORT`, `GENIEACS_FS_PORT`, `GENIEACS_UI_PORT` | portas | 7547 / 7557 / 7567 / 3000 |
| `GENIEACS_NBI_INTERFACE` | bind do NBI | `127.0.0.1` (manter) |
| `GENIEACS_EXT_DIR` | scripts de extensão | volume montado do repo |
| `GENIEACS_*_ACCESS_LOG_FILE` | logs de acesso | `/var/log/genieacs/...`, com rotação |
| `GENIEACS_CWMP_SSL_CERT` / `_KEY` | TLS no CWMP | definido na Fase 3 (proxy ou direto) |

> **Divergência de docs:** o guia de instalação sugere um JWT de 128 bytes em hex (256 caracteres),
> mas a referência de variáveis diz que `UI_JWT_SECRET` aceita **até 64 caracteres**. Gerar um
> secreto aleatório de **48–64 caracteres** e validar o login na Fase 1.

---

## 6. Decisões tomadas (25/11/2026)

| # | Decisão | Motivo |
|---|---|---|
| 1 | Usar **GenieACS** como base | Open-source maduro, API REST e provisionamento por scripts — reduz complexidade operacional sem reimplementar CWMP |
| 2 | **Debian 13 + Docker Compose** | Padrão dos projetos anteriores; isola Node/Mongo do sistema e torna a instalação repetível |
| 3 | NBI em `127.0.0.1`, sem porta publicada | API sem autenticação por design |
| 4 | UI atrás de reverse proxy com HTTPS (proposta) | A doc alerta que produção exige TLS e `UI_JWT_SECRET` único |
| 5 | Versões fixadas em `.env`, nunca `latest` | Atualização previsível é um dos objetivos do projeto |
| 6 | Provisions/presets versionados no Git | Regras de configuração auditáveis e reproduzíveis |
| 7 | Primeiro documento = plano, não código | Decisão do usuário para evitar retrabalho |

---

## 7. Riscos e mitigações

| Risco | Mitigação |
|---|---|
| NBI exposto = controle total sem auth | Bind em loopback; firewall; se precisar remoto, proxy com auth |
| CPEs configurados com URL errada | Documentar a URL do ACS e validar com um CPE de teste antes de rollout |
| Atualização quebra provisions | Versão fixada + staging + smoke test + dump antes |
| Mongo sem auth na rede interna | Rede interna do Compose, sem publicar 27017; credenciais se habilitadas ficam no `.env` |
| Firmware com URL inalcançável | `FS_URL_PREFIX` coerente com o proxy; testar Download real |
| Perda do `.env` | Cópia junto do backup (JWT secret e connection string) |
| Crescimento de logs/histórico | logrotate (30 dias) e política de retenção a definir |

---

## 8. Pendências que exigem decisão antes da Fase 1

1. **Domínio e TLS:** Caddy (automático) ou nginx + certificado existente?
2. **Escala e vendors:** quantos CPEs e quais modelos? Define quantos presets iniciais.
3. **Distribuição da URL do ACS:** DHCP option 43, config de fábrica ou config manual?
4. **Firmware:** hospedar no FS local ou usar URL do fabricante?
5. **Versão do GenieACS:** `1.2.x` estável ou `1.3.0-dev` (docs mais recentes)?
6. **Backup offsite:** local apenas ou cópia externa?

---

## 9. Fontes

- `https://docs.genieacs.com/en/latest/installation-guide.html` — componentes, pré-requisitos
  (Node ≥ 12.13, MongoDB ≥ 3.6), systemd, JWT, logrotate.
- `https://docs.genieacs.com/en/latest/environment-variables.html` — portas, binds, variáveis.
- `https://docs.genieacs.com/en/latest/api-reference.html` — NBI REST.
- `docs/ROADMAP.md` — próximas fases e entregáveis.
