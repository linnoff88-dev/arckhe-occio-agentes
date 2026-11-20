# Occio Agentes

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


![Occio Agentes â€” seu squad de IA para fazer acontecer](assets/hero.png)

> **Idealize. Planeje. Aprove. Acontece.** â€” vocÃª no controle, a IA executa.
>
> Plataforma de orquestraÃ§Ã£o de agentes de IA inspirada no **Accio Work** (Alibaba International), adaptada para o mercado **SMB brasileiro**.

**Status:** fase de planejamento â€” abr/2026
**Stack alvo:** Next.js 15 (TypeScript) + FastAPI (Python) + LangGraph
**PÃºblico alvo:** pequenas e mÃ©dias empresas brasileiras

---

## O que Ã© este projeto

Uma plataforma onde o usuÃ¡rio descreve um **objetivo de negÃ³cio em linguagem natural** e o sistema monta dinamicamente um time ("squad") de agentes de IA especializados que trabalham em paralelo para executar o objetivo, pedindo aprovaÃ§Ã£o humana nas etapas sensÃ­veis.

**Exemplo concreto do vertical recomendado (e-commerce BR):**

> UsuÃ¡rio: "quero vender essa caneca personalizada no Mercado Livre e Shopee"
>
> Sistema monta um squad com:
> - **Pesquisador de mercado** â€” analisa concorrÃªncia e palavras-chave
> - **Criador de anÃºncios** â€” gera tÃ­tulo SEO, descriÃ§Ã£o, fotos tratadas
> - **Precificador** â€” sugere preÃ§o com margem-alvo considerando frete
> - **Atendimento** â€” responde perguntas via WhatsApp + chat dos marketplaces
> - **Fiscal** â€” emite NF-e via Focus NFe quando vender
>
> Tudo com timeline visÃ­vel e aprovaÃ§Ã£o humana antes de publicar/responder/emitir.

---

## InspiraÃ§Ã£o: Accio Work

O [Accio Work](https://accio.works/) Ã© o agent orchestrator enterprise da Alibaba International, lanÃ§ado em marÃ§o/2026. Em 4 meses atingiu 10M+ MAU globais. Leia a anÃ¡lise completa em [`docs/relatorio-accio-work.md`](docs/relatorio-accio-work.md).

**Conceitos centrais que estamos adaptando:**

| Conceito Accio | AdaptaÃ§Ã£o BR |
|---|---|
| Goal-to-squad | Mesma ideia â€” usuÃ¡rio descreve, planner monta o time |
| Paralelismo + HITL | Mesmo â€” sandbox + aprovaÃ§Ã£o humana p/ aÃ§Ãµes sensÃ­veis |
| Skills reutilizÃ¡veis | Marketplace de skills BR em fase posterior |
| Grounding em dados Alibaba | Grounding em **APIs BR**: ML, Shopee, Focus NFe, Melhor Envio, Asaas |
| WhatsApp/Telegram | WhatsApp como canal principal (mercado BR) |

---

## OpÃ§Ãµes de MVP avaliadas

Foram estudadas 4 opÃ§Ãµes de recorte inicial. A recomendaÃ§Ã£o Ã© o caminho **D â†’ C**.

| # | OpÃ§Ã£o | Resumo | EsforÃ§o MVP |
|---|---|---|---|
| A | [Clone fiel B2B sourcing](docs/opcoes-mvp.md#opÃ§Ã£o-a--clone-fiel-b2b-sourcing) | Importador BR encontra fornecedor e negocia | Alto (3â€“5 meses) |
| B | [Plataforma multi-agente genÃ©rica](docs/opcoes-mvp.md#opÃ§Ã£o-b--plataforma-multi-agente-genÃ©rica) | Framework horizontal tipo Manus/Lindy | MÃ©dio (2â€“3 meses) |
| C | [Vertical e-commerce BR](docs/opcoes-mvp.md#opÃ§Ã£o-c--vertical-prÃ³prio-e-commerce-br) â­ | Accio para lojista BR (ML+Shopee+WhatsApp+NF-e) | MÃ©dio-alto (2â€“4 meses) |
| D | [SÃ³ a camada UX/chat](docs/opcoes-mvp.md#opÃ§Ã£o-d--sÃ³-a-camada-uxchat) | UI completa + squad simulado | Baixo (2â€“4 sem) |

**RecomendaÃ§Ã£o:** comeÃ§ar por **D** (valida UX, vira pitch, reaproveitado 100%) e evoluir para **C** (integraÃ§Ãµes reais com APIs BR). Justificativa completa em [`docs/recomendacao.md`](docs/recomendacao.md).

---

## Estrutura planejada do monorepo

```
accio-agents/
â”œâ”€â”€ apps/
â”‚   â”œâ”€â”€ web/              # Next.js 15 + React 19 + Tailwind + shadcn/ui
â”‚   â””â”€â”€ api/              # FastAPI + LangGraph
â”œâ”€â”€ packages/
â”‚   â”œâ”€â”€ shared/           # Tipos TS gerados a partir dos Pydantic schemas
â”‚   â””â”€â”€ ui/               # Design system compartilhado
â”œâ”€â”€ workers/              # Celery/Arq p/ jobs assÃ­ncronos
â”œâ”€â”€ docs/                 # Esta documentaÃ§Ã£o
â””â”€â”€ infra/                # IaC (Terraform / docker-compose local)
```

---

## Arquitetura em 1 tela

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Front (Next.js) â€” Chat + Timeline + Approvals          â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                        â”‚ WebSocket / SSE
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  API Gateway (FastAPI) â€” Auth, Billing, Roteamento      â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                        â”‚
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Orquestrador (LangGraph) â€” Planner, Registry, HITL     â”‚
â””â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
     â”‚                  â”‚                  â”‚
â”Œâ”€â”€â”€â”€â”´â”€â”€â”€â”€â”      â”Œâ”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”      â”Œâ”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”
â”‚ Workers â”‚      â”‚ Sandbox   â”‚      â”‚ IntegraÃ§Ãµes â”‚
â”‚ (Arq)   â”‚      â”‚ (E2B)     â”‚      â”‚ WA, ML, NFe â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜      â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜      â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜

Dados: Postgres + pgvector + Redis + S3
LLM:   Claude Sonnet 4.6 (default) / Haiku 4.5 (triagem)
Obs:   Langfuse + Sentry
```

Detalhes em [`docs/arquitetura.md`](docs/arquitetura.md).

---

## Plano de aÃ§Ã£o resumido

- **Fase 0 (sem 1):** fundaÃ§Ã£o â€” monorepo, CI, Supabase, observabilidade
- **Fase 1 (sem 2â€“4):** UX + orquestrador com squad genÃ©rico (OpÃ§Ã£o D)
- **Fase 2 (sem 5â€“12):** vertical e-commerce â€” agentes Criador, Atendimento, Precificador (OpÃ§Ã£o C)
- **Fase 3 (sem 13+):** Fiscal, LogÃ­stica, Ads, marketplace de skills

Plano completo com tasks em [`docs/plano-acao.md`](docs/plano-acao.md).

---

## Principais riscos

| Risco | MitigaÃ§Ã£o |
|---|---|
| Custo de LLM explodir | Prompt caching + roteamento por complexidade (Haiku triagem â†’ Sonnet raciocÃ­nio) |
| API WhatsApp oficial cara | Z-API/Evolution no MVP â†’ Meta oficial quando houver receita |
| MudanÃ§a de API dos marketplaces | Camada de abstraÃ§Ã£o + testes de contrato semanais |
| DiferenciaÃ§Ã£o vs. Manus/Lindy | Fosso BR: fiscal, pagamento (PIX), canais e idioma locais |
| HITL virar gargalo | Auto-aprovaÃ§Ã£o configurÃ¡vel por score de confianÃ§a do agente |

Detalhe em [`docs/riscos.md`](docs/riscos.md).

---

## Ãndice da documentaÃ§Ã£o

- [`docs/relatorio-accio-work.md`](docs/relatorio-accio-work.md) â€” AnÃ¡lise do Accio Work (produto, arquitetura, mÃ©tricas)
- [`docs/opcoes-mvp.md`](docs/opcoes-mvp.md) â€” EsboÃ§o detalhado das 4 opÃ§Ãµes de MVP
- [`docs/recomendacao.md`](docs/recomendacao.md) â€” Justificativa da rota D â†’ C
- [`docs/arquitetura.md`](docs/arquitetura.md) â€” Arquitetura tÃ©cnica de referÃªncia
- [`docs/plano-acao.md`](docs/plano-acao.md) â€” Plano faseado com checklist
- [`docs/riscos.md`](docs/riscos.md) â€” Matriz de riscos e mitigaÃ§Ãµes
- [`docs/stack.md`](docs/stack.md) â€” Stack tÃ©cnica recomendada

---

## PrÃ³ximos passos

1. Confirmar rota **D â†’ C** (ou escolher outra)
2. Inicializar monorepo + repositÃ³rio git
3. Subir Supabase + Vercel + Railway
4. Escrever o grafo LangGraph inicial (Planner + 3 agentes genÃ©ricos)
5. Implementar tela de Chat + Timeline de squad com streaming

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>