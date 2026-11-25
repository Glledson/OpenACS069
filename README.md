<div align="center">

<img src="docs/assets/logo.png" alt="OpenACS069" width="220">

# OpenACS069

</div>

Nova interface e experiência para gerenciamento TR-069 (CWMP), com foco em simplificar:

- **Instalação**: setup rápido e guiado do ambiente.
- **Implantação**: provisionamento e operação mais simples em produção.
- **Atualização**: evolução segura do sistema com menos esforço operacional.

## Status

Fase de definição concluída em 25/11/2026: base **GenieACS**, ambiente **Debian 13 + Docker**,
arquitetura e roadmap documentados. Implementação ainda não iniciada.

## Plano e arquitetura

| Documento | O que contém |
|---|---|
| [`docs/ARQUITETURA.md`](docs/ARQUITETURA.md) | Componentes, portas, fluxos de provisionamento, persistência, segurança e decisões |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Fases 0 a 5, entregáveis e pendências que exigem decisão |

## Stack planejada

| Serviço | Função |
|---|---|
| `genieacs-cwmp` | Endpoint CWMP dos CPEs (7547) |
| `genieacs-nbi` | API REST de automação (7557, somente loopback — sem auth por design) |
| `genieacs-fs` | Distribuição de firmware (7567) |
| `genieacs-ui` | Interface web (3000, atrás de reverse proxy com HTTPS) |
| MongoDB | Persistência de devices, presets, provisions e arquivos |

## Objetivos

- Reduzir a complexidade operacional de plataformas ACS/TR-069.
- Oferecer fluxos claros para onboarding, configuração e manutenção.
- Facilitar atualizações com processos previsíveis e documentados.
