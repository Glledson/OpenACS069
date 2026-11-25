# OpenACS069 — roadmap

**Status:** plano aprovado em 25/11/2026 (foco: arquitetura; base: GenieACS; alvo: Debian 13 + Docker).
Atualize a coluna **Estado** conforme as fases avançarem.

---

## Fase 0 — Definição ✅ (25/11)

- [x] Visão no `README.md` (instalação, implantação, atualização)
- [x] Base definida: GenieACS
- [x] Ambiente definido: Debian 13 + Docker Compose
- [x] Arquitetura documentada em `docs/ARQUITETURA.md`
- [ ] Responder as 6 pendências da seção 8 da arquitetura (domínio/TLS, escala, URL do ACS,
      firmware, versão, backup offsite)

## Fase 1 — Stack base e instalação repetível

**Entrega:** `docker compose up -d` sobe ACS funcional; login na UI; CPE de teste faz Inform.

- [ ] `docker-compose.yml` com `mongo`, `genieacs-cwmp`, `genieacs-nbi`, `genieacs-fs`, `genieacs-ui`
- [ ] `.env.example` com versões, connection string e `GENIEACS_UI_JWT_SECRET` (sem valores reais)
- [ ] Volumes nomeados para Mongo e extensões; healthcheck do Mongo
- [ ] NBI em `127.0.0.1` e portas publicadas só onde necessário
- [ ] `backup.sh` (dump do Mongo + `.env` + provisions) e `restore.sh`
- [ ] `install.sh` guiado (whiptail), no espírito do `Setup_Server`
- [ ] Smoke test documentado: `curl` no NBI, login na UI, Inform de um CPE de teste

## Fase 2 — Provisionamento

**Entrega:** modelo de CPE de teste recebe configuração automática sem intervenção manual.

- [ ] Estrutura `provisions/` com scripts versionados (um por finalidade)
- [ ] `presets/` por modelo/vendor com condições explícitas
- [ ] Convenção de tags (`novo`, `ativo`, `manutencao`) e o que cada uma dispara
- [ ] Testes de provision com um CPE real ou simulador
- [ ] Distribuição de firmware pelo FS com `FS_URL_PREFIX` validado

## Fase 3 — Implantação segura e operação

**Entrega:** ACS atrás de HTTPS com login, operação documentada.

- [ ] Reverse proxy (Caddy ou nginx) com TLS e autenticação da UI — **decisão pendente**
- [ ] TLS no CWMP (direto ou terminado no proxy)
- [ ] Usuários/permissões da UI; NBI mantido em loopback
- [ ] Runbook de operação: ver devices, aplicar preset, disparar tarefa, ler parâmetro
- [ ] Rotação de logs (30 dias) e retenção de dados

## Fase 4 — Atualização

**Entrega:** atualizar sem surpresa e voltar se algo quebrar.

- [ ] Processo "backup → staging → smoke test → produção" documentado
- [ ] `CHANGELOG.md` no padrão *Keep a Changelog* (como no OpenGlass)
- [ ] Matriz de compatibilidade GenieACS ↔ MongoDB ↔ imagem base
- [ ] Procedimento de rollback testado uma vez

## Fase 5 — Integrações e relatórios (opcional)

- [ ] Consultas NBI via CLI para inventário e compliance
- [ ] Alertas de CPE offline / parâmetro divergente
- [ ] Integração com o sistema de gestão do ISP (depende da decisão da Fase 0)

---

## Convenções do projeto

- Comandos em pt-BR nos READMEs; mensagens de commit curtas (`docs: ...`, `feat: ...`, `fix: ...`).
- Segredos apenas no `.env` local — nunca no Git, nunca no BRAIN.
- Toda decisão nova entra em `docs/ARQUITETURA.md` (seção Decisões) e no log do BRAIN.
- Nenhuma versão `latest` em produção.
