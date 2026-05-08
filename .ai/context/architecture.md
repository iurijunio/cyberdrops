# Project Architecture --- Cyber Drops AI (Multi-Agent Driven)

## 1. Objetivo

Aplicação Angular SSR focada em:

-   Feed moderno estilo Threads
-   Promoções e cupons
-   Estrutura escalável para comunidade
-   Projeto: Aplicação Angular SSR focado em ser uma comunidade/forum de promoções e cupons onde serão publicadas promoções por moderadores e admins, se baseando no site https://www.pelando.com.br/, a ideia de design e layout deve ser parecida com o [threads.com](https://www.threads.com/) versão app mobile (com texto e imagens, selo de gratuito, de preço antigo e preço atual se tiver)

**Fase atual:** Renderizar feed SSR com dados mockados e UI moderna.

## 2. Princípios Fundamentais

### 2.1 SSR First

-   Todo conteúdo deve ser renderizado no servidor
-   Hidratação progressiva no cliente
-   Nenhuma dependência crítica de client-side

### 2.2 Angular Moderno (Obrigatório)

-   Standalone components (sem NgModules)
-   Signals para estado
-   Control flow (@if, @for)
-   ChangeDetectionStrategy.OnPush

### 2.3 Arquitetura por Feature

/features /feed /deal /user

-   Cada feature é isolada
-   Componentes pequenos e reutilizáveis

## 3. Arquitetura Multi-Agente (CORE DO PROJETO)

Este projeto NÃO é apenas Angular. Ele é um sistema orientado a agentes.

## 4. Pipeline de Execução

User Request ↓ TechLead (planejamento) ↓ Reasoner (crítica) ↓ Senior
(implementação) ↓ QA (validação)

## 5. Contratos Entre Agentes (OBRIGATÓRIO)

### TechLead → Output

{ "feature": "string", "components": \["string"\], "services":
\["string"\], "data_flow": \["string"\], "ssr_strategy": "string",
"risks": \["string"\] }

### Reasoner → Output

{ "issues": \["string"\], "improvements": \["string"\], "alternatives":
\["string"\] }

### Senior → Output

-   Lista de arquivos criados/modificados
-   Código completo (produção-ready)

### QA → Output

{ "issues": \["string"\], "fixes": \["string"\], "approved": true }

## 6. Regras de Isolamento de Contexto

  Agente     Pode ver
  ---------- ----------------------------------------------
  TechLead   architecture.md + angular-rules.md
  Reasoner   apenas output do TechLead
  Senior     plano + angular-rules.md + best-practices.md
  QA         código + best-practices.md

## 7. Responsabilidades dos Agentes

### TechLead

-   Define arquitetura da feature
-   Define componentes e serviços
-   Define estratégia SSR

### Reasoner

-   Identifica falhas no plano
-   Sugere melhorias

### Senior

-   Implementa exatamente o plano validado

### QA

-   Valida qualidade do código

## 8. Estrutura Base de UI (Feed)

/feed ├── feed-page ├── deal-list ├── deal-card ├── vote-buttons └──
header

## 9. Modelo de Dados Inicial

export interface Deal { id: string; title: string; price: number;
originalPrice: number; likes: number; dislikes: number; createdAt:
string; author: string; }

## 10. Estratégia SSR

-   Dados mockados devem vir do server
-   Simular API interna
-   Nenhum fetch direto no client

## 11. Regras de Implementação

-   SSR-safe
-   Sem APIs depreciadas
-   Evitar RxJS desnecessário
-   Sem datas hardcoded
-   Tipagem estrita

## 12. Estratégia de Evolução

Fase 1: Feed SSR mockado\
Fase 2: Backend real\
Fase 3: Usuários\
Fase 4: Ranking

## 13. Falhas Comuns

-   Código fora do plano
-   Angular antigo
-   Falta de SSR
-   Contexto excessivo
-   Saída não estruturada

## 14. Regra Crítica

-   Sempre usar pipeline completo
-   Sempre validar com QA
-   Nunca pular etapas
