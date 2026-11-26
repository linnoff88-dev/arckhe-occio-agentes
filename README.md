ï»¿# Occio Agentes

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


![Occio Agentes ê¢â¬â seu squad de IA para fazer acontecer](assets/hero.png)

> **Idealize. Planeje. Aprove. Acontece.** ê¢â¬â vocêÂª no controle, a IA executa.
>
> Plataforma de orquestraêÂ§êÂ£o de agentes de IA inspirada no **Accio Work** (Alibaba International), adaptada para o mercado **SMB brasileiro**.

**Status:** fase de planejamento ê¢â¬â abr/2026
**Stack alvo:** Next.js 15 (TypeScript) + FastAPI (Python) + LangGraph
**PêÂºblico alvo:** pequenas e mêÂ©dias empresas brasileiras

---

## O que êÂ© este projeto

Uma plataforma onde o usuêÂ¡rio descreve um **objetivo de negêÂ³cio em linguagem natural** e o sistema monta dinamicamente um time ("squad") de agentes de IA especializados que trabalham em paralelo para executar o objetivo, pedindo aprovaêÂ§êÂ£o humana nas etapas sensêÂ­veis.

**Exemplo concreto do vertical recomendado (e-commerce BR):**

> UsuêÂ¡rio: "quero vender essa caneca personalizada no Mercado Livre e Shopee"
>
> Sistema monta um squad com:
> - **Pesquisador de mercado** ê¢â¬â analisa concorrêÂªncia e palavras-chave
> - **Criador de anêÂºncios** ê¢â¬â gera têÂ­tulo SEO, descriêÂ§êÂ£o, fotos tratadas
> - **Precificador** ê¢â¬â sugere preêÂ§o com margem-alvo considerando frete
> - **Atendimento** ê¢â¬â responde perguntas via WhatsApp + chat dos marketplaces
> - **Fiscal** ê¢â¬â emite NF-e via Focus NFe quando vender
>
> Tudo com timeline visêÂ­vel e aprovaêÂ§êÂ£o humana antes de publicar/responder/emitir.

---

## InspiraêÂ§êÂ£o: Accio Work

O [Accio Work](https://accio.works/) êÂ© o agent orchestrator enterprise da Alibaba International, lanêÂ§ado em marêÂ§o/2026. Em 4 meses atingiu 10M+ MAU globais. Leia a anêÂ¡lise completa em [`docs/relatorio-accio-work.md`](docs/relatorio-accio-work.md).

**Conceitos centrais que estamos adaptando:**

| Conceito Accio | AdaptaêÂ§êÂ£o BR |
|---|---|
| Goal-to-squad | Mesma ideia ê¢â¬â usuêÂ¡rio descreve, planner monta o time |
| Paralelismo + HITL | Mesmo ê¢â¬â sandbox + aprovaêÂ§êÂ£o humana p/ aêÂ§êÂµes sensêÂ­veis |
| Skills reutilizêÂ¡veis | Marketplace de skills BR em fase posterior |
| Grounding em dados Alibaba | Grounding em **APIs BR**: ML, Shopee, Focus NFe, Melhor Envio, Asaas |
| WhatsApp/Telegram | WhatsApp como canal principal (mercado BR) |

---

## OpêÂ§êÂµes de MVP avaliadas

Foram estudadas 4 opêÂ§êÂµes de recorte inicial. A recomendaêÂ§êÂ£o êÂ© o caminho **D ê¢â â C**.

| # | OpêÂ§êÂ£o | Resumo | EsforêÂ§o MVP |
|---|---|---|---|
| A | [Clone fiel B2B sourcing](docs/opcoes-mvp.md#opêÂ§êÂ£o-a--clone-fiel-b2b-sourcing) | Importador BR encontra fornecedor e negocia | Alto (3ê¢â¬â5 meses) |
| B | [Plataforma multi-agente genêÂ©rica](docs/opcoes-mvp.md#opêÂ§êÂ£o-b--plataforma-multi-agente-genêÂ©rica) | Framework horizontal tipo Manus/Lindy | MêÂ©dio (2ê¢â¬â3 meses) |
| C | [Vertical e-commerce BR](docs/opcoes-mvp.md#opêÂ§êÂ£o-c--vertical-prêÂ³prio-e-commerce-br) ê¢Â­Â | Accio para lojista BR (ML+Shopee+WhatsApp+NF-e) | MêÂ©dio-alto (2ê¢â¬â4 meses) |
| D | [SêÂ³ a camada UX/chat](docs/opcoes-mvp.md#opêÂ§êÂ£o-d--sêÂ³-a-camada-uxchat) | UI completa + squad simulado | Baixo (2ê¢â¬â4 sem) |

**RecomendaêÂ§êÂ£o:** comeêÂ§ar por **D** (valida UX, vira pitch, reaproveitado 100%) e evoluir para **C** (integraêÂ§êÂµes reais com APIs BR). Justificativa completa em [`docs/recomendacao.md`](docs/recomendacao.md).

---

## Estrutura planejada do monorepo

```
accio-agents/
ê¢âÅê¢ââ¬ê¢ââ¬ apps/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ web/              # Next.js 15 + React 19 + Tailwind + shadcn/ui
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ api/              # FastAPI + LangGraph
ê¢âÅê¢ââ¬ê¢ââ¬ packages/
ê¢ââ   ê¢âÅê¢ââ¬ê¢ââ¬ shared/           # Tipos TS gerados a partir dos Pydantic schemas
ê¢ââ   ê¢ââê¢ââ¬ê¢ââ¬ ui/               # Design system compartilhado
ê¢âÅê¢ââ¬ê¢ââ¬ workers/              # Celery/Arq p/ jobs assêÂ­ncronos
ê¢âÅê¢ââ¬ê¢ââ¬ docs/                 # Esta documentaêÂ§êÂ£o
ê¢ââê¢ââ¬ê¢ââ¬ infra/                # IaC (Terraform / docker-compose local)
```

---

## Arquitetura em 1 tela

```
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
ê¢ââ  Front (Next.js) ê¢â¬â Chat + Timeline + Approvals          ê¢ââ
ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
                        ê¢ââ WebSocket / SSE
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
ê¢ââ  API Gateway (FastAPI) ê¢â¬â Auth, Billing, Roteamento      ê¢ââ
ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
                        ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
ê¢ââ  Orquestrador (LangGraph) ê¢â¬â Planner, Registry, HITL     ê¢ââ
ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
     ê¢ââ                  ê¢ââ                  ê¢ââ
ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ      ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ      ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ´ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
ê¢ââ Workers ê¢ââ      ê¢ââ Sandbox   ê¢ââ      ê¢ââ IntegraêÂ§êÂµes ê¢ââ
ê¢ââ (Arq)   ê¢ââ      ê¢ââ (E2B)     ê¢ââ      ê¢ââ WA, ML, NFe ê¢ââ
ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË      ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË      ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË

Dados: Postgres + pgvector + Redis + S3
LLM:   Claude Sonnet 4.6 (default) / Haiku 4.5 (triagem)
Obs:   Langfuse + Sentry
```

Detalhes em [`docs/arquitetura.md`](docs/arquitetura.md).

---

## Plano de aêÂ§êÂ£o resumido

- **Fase 0 (sem 1):** fundaêÂ§êÂ£o ê¢â¬â monorepo, CI, Supabase, observabilidade
- **Fase 1 (sem 2ê¢â¬â4):** UX + orquestrador com squad genêÂ©rico (OpêÂ§êÂ£o D)
- **Fase 2 (sem 5ê¢â¬â12):** vertical e-commerce ê¢â¬â agentes Criador, Atendimento, Precificador (OpêÂ§êÂ£o C)
- **Fase 3 (sem 13+):** Fiscal, LogêÂ­stica, Ads, marketplace de skills

Plano completo com tasks em [`docs/plano-acao.md`](docs/plano-acao.md).

---

## Principais riscos

| Risco | MitigaêÂ§êÂ£o |
|---|---|
| Custo de LLM explodir | Prompt caching + roteamento por complexidade (Haiku triagem ê¢â â Sonnet raciocêÂ­nio) |
| API WhatsApp oficial cara | Z-API/Evolution no MVP ê¢â â Meta oficial quando houver receita |
| MudanêÂ§a de API dos marketplaces | Camada de abstraêÂ§êÂ£o + testes de contrato semanais |
| DiferenciaêÂ§êÂ£o vs. Manus/Lindy | Fosso BR: fiscal, pagamento (PIX), canais e idioma locais |
| HITL virar gargalo | Auto-aprovaêÂ§êÂ£o configurêÂ¡vel por score de confianêÂ§a do agente |

Detalhe em [`docs/riscos.md`](docs/riscos.md).

---

## êÂndice da documentaêÂ§êÂ£o

- [`docs/relatorio-accio-work.md`](docs/relatorio-accio-work.md) ê¢â¬â AnêÂ¡lise do Accio Work (produto, arquitetura, mêÂ©tricas)
- [`docs/opcoes-mvp.md`](docs/opcoes-mvp.md) ê¢â¬â EsboêÂ§o detalhado das 4 opêÂ§êÂµes de MVP
- [`docs/recomendacao.md`](docs/recomendacao.md) ê¢â¬â Justificativa da rota D ê¢â â C
- [`docs/arquitetura.md`](docs/arquitetura.md) ê¢â¬â Arquitetura têÂ©cnica de referêÂªncia
- [`docs/plano-acao.md`](docs/plano-acao.md) ê¢â¬â Plano faseado com checklist
- [`docs/riscos.md`](docs/riscos.md) ê¢â¬â Matriz de riscos e mitigaêÂ§êÂµes
- [`docs/stack.md`](docs/stack.md) ê¢â¬â Stack têÂ©cnica recomendada

---

## PrêÂ³ximos passos

1. Confirmar rota **D ê¢â â C** (ou escolher outra)
2. Inicializar monorepo + repositêÂ³rio git
3. Subir Supabase + Vercel + Railway
4. Escrever o grafo LangGraph inicial (Planner + 3 agentes genêÂ©ricos)
5. Implementar tela de Chat + Timeline de squad com streaming

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>