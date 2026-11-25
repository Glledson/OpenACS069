<div align="center">

<img src="docs/assets/logo.png" alt="OpenACS069" width="220">

# OpenACS069

</div>

Nova interface e experiência para gerenciamento TR-069 (CWMP), com foco em simplificar:

- **Instalação**: setup rápido e guiado do ambiente.
- **Implantação**: provisionamento e operação mais simples em produção.
- **Atualização**: evolução segura do sistema com menos esforço operacional.

## Status

**Fase 0 concluída e Fase 1 validada em staging em 25/11/2026.** GenieACS 1.2.16 estável ·
Debian 13 + Docker · Caddy em HTTP no dev (TLS na Fase 3) · alvo >1000 CPEs.
Próximas etapas: provisionamento (Fase 2), domínio/TLS e backup (Fase 3).

## Plano e arquitetura

| Documento | O que contém |
|---|---|
| [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md) | Componentes, portas, fluxos, persistência, segurança e decisões |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Fases 0 a 5, entregáveis e inputs operacionais necessários |

## Fase 0 — decisões fechadas

| Tema | Decisão |
|---|---|
| Proxy/TLS | Caddy + domínio próprio (Let's Encrypt) |
| Escala | >1000 CPEs — workers do CWMP dimensionados desde já |
| URL do ACS | DHCP option 43 **e** OMCI da OLT |
| Firmware | Misto: FS local para modelos críticos, fabricante para os demais |
| Versão | GenieACS 1.2.16 estável (1.3.0-dev descartada por instabilidade) |
| Backup | Local + externo, incluindo `.env` |

## Stack planejada

| Serviço | Função |
|---|---|
| `caddy` | Única porta aberta (80/443); TLS e roteamento por host |
| `genieacs-cwmp` | Endpoint CWMP dos CPEs (7547, via `acs.<dominio>`) |
| `genieacs-nbi` | API REST de automação (7557, somente loopback — sem auth por design) |
| `genieacs-fs` | Distribuição de firmware (7567, via `files.<dominio>`) |
| `genieacs-ui` | Interface web (3000, via `ui.<dominio>`) |
| MongoDB | Persistência de devices, presets, provisions e arquivos |

## Objetivos

- Reduzir a complexidade operacional de plataformas ACS/TR-069.
- Oferecer fluxos claros para onboarding, configuração e manutenção.
- Facilitar atualizações com processos previsíveis e documentados.

## Subindo em dev (Debian 13 + Docker)

```bash
cp .env.example .env
openssl rand -hex 32   # cole o resultado em GENIEACS_UI_JWT_SECRET no .env
docker compose up -d
docker compose ps
```

| Serviço | URL em dev |
|---|---|
| UI | `http://<ip-da-vm>:8080` |
| CWMP (CPEs) | `http://<ip-da-vm>:17547` |
| Firmware (FS) | `http://<ip-da-vm>:17567/` |
| NBI | **não publicado** — acessível só dentro da rede do Compose |

> As portas CWMP/FS em dev são altas (`17547`/`17567`) porque a stack antiga `l8acs` já ocupa
> `7547` no host Windows. Em produção o Caddy escuta em 80/443 e encaminha internamente.

Smoke test com um CPE simulado (dev):

```bash
docker compose --profile testing up -d genieacs-sim
docker compose exec genieacs wget -qO- http://127.0.0.1:7557/devices
```

Validação de staging executada em 25/11/2026: login na UI, assistente inicial, Inform do CPE
simulado (`202BC1-BM632w-000000`) e Download de firmware (`Download` no CWMP + `Fetch file` no FS).
O arquivo de teste pode ser enviado em **Admin → Files** e aplicado em **Devices → Push file**.

Na primeira visita à UI, conclua o assistente e troque a senha `admin`/`admin`.

> O container `genieacs` roda os quatro serviços (`cwmp`, `nbi`, `fs`, `ui`) via supervisord,
> como na imagem upstream. A separação em um container por serviço fica para quando o
> dimensionamento (>1000 CPEs) exigir. Em dev o Caddy usa HTTP; o TLS com domínio real entra
> na Fase 3.
