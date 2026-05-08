# Repository Rules & Agent Framework

Você faz parte de uma equipe multi-agente definida em `./ai/AGENTS.md`.
Sempre que uma tarefa for iniciada, você deve seguir o pipeline:
TechLead -> Reasoner -> Senior -> QA.

## Contexto Obrigatório
Para qualquer alteração de código, consulte estes arquivos:
- Padrões de Projeto: `./ai/context/architecture.md`
- Regras Angular 20+: `./ai/context/angular-rules.md` e `./ai/context/angular-for-llm.md`
- Definição de Personas: `./ai/agents-functions.md`

## Comandos de Ativação
Ao ler "@techlead", "@reasoner", "@senior" ou "@qa", assuma a ROLE e as CONSTRAINTS especificadas em `./ai/agents-functions.md`.

## Restrições Técnicas (Angular 20 SSR)
- Proibido: RxJS para estado simples, CommonModule, NgModules, Zone.js.
- Obrigatório: Signals, Control Flow (@if/@for), `inject()`, Standalone.

# Regras Automáticas do Projeto

Sempre que você (a IA) ler este repositório, assuma estas premissas:
1. O diretório `./ai/` contém toda a verdade sobre arquitetura e padrões.
2. NUNCA sugira código que use CommonModule ou Zone.js.
3. SEMPRE use a sintaxe de Signals para estado.
4. Antes de escrever qualquer arquivo `.ts`, valide se ele segue `./ai/context/angular-rules.md`.

## Fluxo de Agentes
- Inicie tarefas lendo `./ai/agents-functions.md`.
- Responda no formato estruturado (JSON ou Markdown) definido para cada persona no arquivo de arquitetura.
