<div align="center">

<img src="docs/assets/logo.png" alt="OpenACS069" width="220">

# OpenACS069

</div>

Nova interface e experiência para gerenciamento TR-069 (CWMP), com foco em simplificar:

- **Instalação**: setup rápido e guiado do ambiente.
- **Implantação**: provisionamento e operação mais simples em produção.
- **Atualização**: evolução segura do sistema com menos esforço operacional.

## Status

**Fase 0 concluída em 25/11/2026.** GenieACS 1.2.16 estável · Debian 13 + Docker · Caddy com TLS ·
alvo >1000 CPEs. Implementação ainda não iniciada — próxima etapa: Fase 1 (stack base).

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
