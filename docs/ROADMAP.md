# OpenACS069 — roadmap

**Status:** Fase 0 **concluída em 25/11/2026**. Foco: arquitetura; base: GenieACS 1.2.16 estável;
alvo: Debian 13 + Docker; proxy: Caddy; escala alvo: >1000 CPEs.
Atualize a coluna **Estado** conforme as fases avançarem. Decisões detalhadas em
`docs/ARQUITETURA.md`.

---

## Fase 0 — Definição ✅ (concluída em 25/11/2026)

- [x] Visão no `README.md` (instalação, implantação, atualização)
- [x] Base definida: GenieACS 1.2.16 estável (1.3.0-dev descartada por ser instável)
- [x] Ambiente definido: Debian 13 + Docker Compose
- [x] Proxy/TLS definido: Caddy + domínio próprio (Let's Encrypt)
- [x] Escala alvo definida: >1000 CPEs
- [x] URL do ACS: DHCP option 43 **e** OMCI da OLT
- [x] Firmware: misto (FS local para modelos críticos, URL do fabricante para os demais)
- [x] Backup: local + externo, incluindo `.env`
- [x] Arquitetura e decisões documentadas em `docs/ARQUITETURA.md`

| Pendência anterior | Decisão fechada |
|---|---|
| Domínio e TLS | Caddy + domínio próprio, TLS automático via Let's Encrypt |
| Escala e vendors | >1000 CPEs — dimensionar workers, fila de `tasks` e backup desde já |
| Distribuição da URL do ACS | DHCP option 43 **e** OMCI da OLT |
| Firmware | Misto: `genieacs-fs` para críticos, fabricante para o resto |
| Versão do GenieACS | 1.2.16 estável (1.2.15 corrigiu RCE; 1.3.0-dev é instável) |
| Backup offsite | Local + externo, com `.env` (JWT secret e connection string) |

## Fase 1 — Stack base e instalação repetível

**Entrega:** `docker compose up -d` sobe ACS funcional; Caddy termina TLS; login na UI; CPE de teste
faz Inform.

- [ ] `docker-compose.yml` com `mongo`, `genieacs-cwmp`, `genieacs-nbi`, `genieacs-fs`,
      `genieacs-ui` e `caddy`
- [ ] `.env.example` com `GENIEACS_VERSION=1.2.16`, versão do Mongo fixada, connection string,
      `GENIEACS_UI_JWT_SECRET` (48–64 caracteres, sem valor real) e `GENIEACS_FS_URL_PREFIX`
- [ ] Caddy configurado para `acs.<dominio>`, `ui.<dominio>` e `files.<dominio>` (domínio real a
      informar)
- [ ] Volumes nomeados para Mongo e extensões; healthcheck do Mongo
- [ ] NBI em `127.0.0.1` sem porta publicada; Caddy como única porta aberta (80/443)
- [ ] `GENIEACS_CWMP_WORKER_PROCESSES` ajustado ao número de cores do host
- [ ] `backup.sh` (dump do Mongo + `.env` + provisions) e `restore.sh`, com cópia externa
- [ ] `install.sh` guiado (whiptail), no espírito do `Setup_Server`
- [ ] Smoke test documentado: `curl` no NBI via loopback, login na UI, Inform de CPE de teste

## Fase 2 — Provisionamento

**Entrega:** modelo de CPE de teste recebe configuração automática sem intervenção manual.

- [ ] Estrutura `provisions/` com scripts versionados (um por finalidade)
- [ ] `presets/` por modelo/vendor com condições explícitas
- [ ] Convenção de tags (`novo`, `ativo`, `manutencao`) e o que cada uma dispara
- [ ] Testes de provision com CPE real ou simulador
- [ ] Firmware misto: Download pelo FS (`FS_URL_PREFIX` validado) e por URL do fabricante

## Fase 3 — Implantação segura e operação

**Entrega:** ACS operando em HTTPS com login e runbook utilizável em produção.

- [x] Reverse proxy definido: **Caddy** (decisão da Fase 0)
- [ ] TLS terminado no Caddy; `GENIEACS_CWMP_SSL_CERT`/`_KEY` **não** configurados neste desenho
- [ ] Usuários/permissões da UI; NBI mantido em loopback
- [ ] Runbook de operação: ver devices, aplicar preset, disparar tarefa, ler parâmetro
- [ ] Documentar no runbook o comando **OMCI específico do vendor da OLT** e a configuração do
      DHCP option 43
- [ ] Rotação de logs (30 dias) e política de retenção para >1000 devices

## Fase 4 — Atualização

**Entrega:** atualizar sem surpresa e voltar se algo quebrar.

- [ ] Processo "backup → staging → smoke test → produção" documentado
- [ ] `CHANGELOG.md` no padrão *Keep a Changelog* (como no OpenGlass)
- [ ] Matriz de compatibilidade GenieACS 1.2.16 ↔ MongoDB ↔ imagem base
- [ ] Procedimento de rollback testado uma vez

## Fase 5 — Integrações e relatórios (opcional)

- [ ] Consultas NBI via CLI para inventário e compliance
- [ ] Alertas de CPE offline / parâmetro divergente
- [ ] Integração com o sistema de gestão do ISP

---

## Inputs operacionais necessários para a Fase 1

Não são decisões de arquitetura — são dados que o operador precisa fornecer:

| Input | Para que serve |
|---|---|
| Nome real do domínio | Caddy, `FS_URL_PREFIX` e URLs do ACS (DHCP 43 / OMCI) |
| Destino e credenciais do backup externo | `backup.sh` e agendamento |
| Modelos/vendores dos CPEs | Condições dos presets iniciais e escolha de firmware local/fabricante |
| Modelo/vendor da OLT | Comando OMCI exato no runbook da Fase 3 |

---

## Convenções do projeto

- Comandos em pt-BR nos READMEs; mensagens de commit curtas (`docs: ...`, `feat: ...`, `fix: ...`).
- Segredos apenas no `.env` local — nunca no Git, nunca no BRAIN.
- Toda decisão nova entra em `docs/ARQUITETURA.md` (seção Decisões) e no log do BRAIN.
- Nenhuma versão `latest` em produção.
