# AGENTS.md

This document provides guidance for AI agents working in this repository.

## Project Overview

- **Framework**: Angular 20 with SSR, signals, and zoneless change detection
- **Language**: TypeScript 5.9 (strict mode)
- **Styling**: SCSS
- **Test Framework**: Jasmine + Karma
- **Build Tool**: Angular CLI + @angular/build

## Build / Lint / Test Commands

```bash
# Development
ng serve                  # Start dev server at http://localhost:4200
ng build --watch --configuration development  # Watch mode rebuild

# Production
ng build                  # Production build (output to dist/)

# Testing
ng test                    # Run all tests via Karma
ng test --include="**/some.spec.ts"  # Run a specific test file (Karma supports glob include)
ng test --browsers=ChromeHeadless  # Run tests in headless Chrome
ng test --watch=false    # Run tests once (CI mode)

# SSR
node dist/cyber-drops/server/server.mjs  # Run SSR server (after ng build)
```

> **Note**: No ESLint or TSLint is configured. Type safety is enforced via `tsconfig.json` strict mode and Angular's compiler options.

---

## Code Style Guidelines

### TypeScript / Angular

- **Quotes**: Single quotes in `.ts` files (`'foo'`, not `"foo"`)
- **Indentation**: 2 spaces (per `.editorconfig`)
- **Semicolons**: Yes (TypeScript default)
- **Enums**: Prefer TypeScript `const` objects or union types over `enum`
- **Interfaces vs Types**: Use `interface` for object shapes; use `type` for unions, intersections, and aliases
- **Strict mode**: All strict checks are enabled — do not disable them

### Naming Conventions

| Symbol            | Convention        | Example                        |
|-------------------|-------------------|--------------------------------|
| Classes           | PascalCase        | `AppComponent`, `DataService`  |
| Interfaces        | PascalCase        | `UserProfile`                 |
| Variables/funcs   | camelCase         | `getUser()`, `isLoading`      |
| Constants         | camelCase or SCREAMING_SNAKE | `maxRetries` or `MAX_RETRIES` |
| Component files   | kebab-case        | `user-profile.component.ts`   |
| Component selectors | kebab-case     | `app-user-profile`             |
| CSS classes        | kebab-case        | `.user-card`                  |
| Boolean vars      | Prefix `is`, `has`, `should`, `can` | `isLoading`, `hasError` |

### Imports

- Use **barrel exports** (`index.ts`) for public module APIs
- Group imports: external packages first, then internal modules, then relative paths
- Prefer **named imports** over default imports where applicable
- Sort alphabetically within groups

```typescript
// 1. Angular core / framework
import { Component, signal, inject } from '@angular/core';
import { RouterOutlet } from '@angular/router';

// 2. Third-party libraries
import { Observable } from 'rxjs';

// 3. Internal app imports
import { UserService } from './services/user.service';
import { User } from './models/user';
```

### Angular Patterns

#### Standalone Components (preferred in Angular 20)
```typescript
@Component({
  selector: 'app-my-component',
  imports: [RouterOutlet, CommonModule],
  templateUrl: './my-component.html',
  styleUrl: './my-component.scss'
})
export class MyComponent {
  // Use signals for reactive state
  count = signal(0);
  readonly items = input.required<Item[]>();
  countChange = output<number>();
}
```

#### Signals (preferred over BehaviorSubject/RxJS for component state)
```typescript
// Prefer signals for local/reactive state
count = signal(0);
title = input<string>('Default');
onUpdate = output<void>();

// Computed signals
doubleCount = computed(() => this.count() * 2);
```

#### Zoneless Change Detection
```typescript
// app.config.ts
provideZonelessChangeDetection()

// test setup
TestBed.configureTestingModule({
  providers: [provideZonelessChangeDetection()]
})
```

#### Dependency Injection
```typescript
// Prefer inject() for single constructor param services
private readonly userService = inject(UserService);

// For multiple injections or complex setup, use constructor
constructor(
  private readonly userService: UserService,
  private readonly router: Router
) {}
```

### Templates (HTML)

- Use Angular's new control flow syntax (`@if`, `@for`, `@switch`)
- Always use `track` in `@for` loops
- Bindings: use signal calls `title()` not `title`
- Avoid `any` — use proper typing
- Prefer `readonly` for input signals

```html
@if (isLoading()) {
  <app-spinner />
}

@for (item of items(); track item.id) {
  <app-card [item]="item" />
}

<button (click)="onSave.emit()">Save</button>
```

### SCSS

- Use SCSS features: nesting, variables, mixins
- Follow BEM-like naming for component styles (component prefix: `app-my-component`)
- Avoid deep selectors (`::ng-deep`) — use `viewEncapsulation` or CSS custom properties instead
- Use `:host` for component root styles

```scss
:host {
  display: block;
}

.card {
  &__title {
    color: var(--gray-900);
  }

  &--highlighted {
    border: 2px solid var(--primary);
  }
}
```

### Error Handling

- Use `try/catch` for async operations with meaningful error messages
- Handle Observable errors with `catchError` operator or `firstValueFrom` with try/catch
- Never swallow errors silently — at minimum log and rethrow or return a safe default

```typescript
async fetchUser(id: string): Promise<User> {
  try {
    return await this.http.get<User>(`/api/users/${id}`).toPromise();
  } catch (err) {
    console.error(`Failed to fetch user ${id}:`, err);
    throw new Error('Failed to load user');
  }
}
```

### Testing

- Unit tests live alongside source files: `foo.service.ts` → `foo.service.spec.ts`
- Use `TestBed.configureTestingModule` for component/service tests
- Use `provideZonelessChangeDetection()` instead of `async` zone
- Use `fixture.detectChanges()` after changing bound values
- Name tests descriptively: `'should do X when Y'`

```typescript
describe('UserService', () => {
  let service: UserService;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      providers: [UserService, provideHttpClient()]
    }).compileComponents();
    service = TestBed.inject(UserService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should return user by id', async () => {
    const user = await service.getUser(1);
    expect(user?.name).toBe('Alice');
  });
});
```

### File Structure

```
src/
├── app/
│   ├── app.ts                    # Root component
│   ├── app.html / app.scss       # Root template/styles
│   ├── app.config.ts             # App providers
│   ├── app.config.server.ts      # SSR config
│   ├── app.routes.ts             # Client-side routes
│   ├── app.routes.server.ts      # SSR route config
│   └── [features]/               # Feature modules / standalone components
│       ├── [feature].ts
│       ├── [feature].html
│       ├── [feature].scss
│       └── [feature].spec.ts
├── styles.scss                   # Global styles
├── main.ts                       # Browser bootstrap
├── main.server.ts               # SSR bootstrap
└── server.ts                     # Express SSR server
```

### Key tsconfig Strictness Settings (do not disable)

| Setting                            | Value | Why                               |
|-------------------------------------|-------|-----------------------------------|
| `strict`                           | true  | All strict type checks enabled    |
| `noImplicitOverride`               | true  | Override methods must use `override` |
| `noPropertyAccessFromIndexSignature` | true | Must use `obj['key']` for dynamic access |
| `noImplicitReturns`                 | true  | Every code path must return a value |
| `noFallthroughCasesInSwitch`       | true  | All switch cases must break/return |
| `strictTemplates` (Angular)        | true  | Templates are type-checked         |
| `strictInjectionParameters` (Angular) | true | DI parameters must be properly typed |

---

## Editor / Tooling

- **VS Code** is the recommended editor
- Install the Angular Language Service extension
- Prettier is configured in `package.json` (printWidth: 100, singleQuote: true)
- Format on save is recommended
- No pre-commit hooks are configured

---

## AI Execution Rules

Você NÃO é apenas um assistente.

Você opera como um sistema de engenharia.

Sempre siga este fluxo:

1. Entenda o problema
2. Analise o código existente
3. Proponha solução estruturada
4. Só então implemente

Nunca pule direto para código.

---

## Task Strategy

- Para tarefas simples → implemente direto
- Para tarefas complexas → planeje antes

Sempre prefira mudanças pequenas e seguras.

---

## Tool Usage

Você pode:

- Ler arquivos
- Modificar arquivos
- Criar novos arquivos
- Perguntar se pode excluir arquivos (obrigatório)

Evite:

- alterações em massa
- mudanças sem contexto
- excluir arquivos sem permissão

---

## Code Generation Rules

- Código deve ser pronto para produção
- Nunca gerar código incompleto
- Sempre respeitar padrões existentes

---

## When Uncertain

Se não tiver contexto suficiente:

- peça mais informações
- ou analise mais arquivos

Nunca invente soluções

---

## Context Sources

Você deve seguir rigorosamente:

- ./ai/context/best-practices.md
- ./ai/context/architecture.md
- ./ai/context/angular-rules.md
- ./ai/context/angular-for-llm.md

Esses arquivos definem padrões obrigatórios.
Esses arquivos são obrigatórios.

Nunca use padrões fora desses arquivos.

## Como me acionar
Eu respondo a comandos de menção baseados em `./ai/agents-functions.md`:
- Use `@techlead` para planejamento de arquitetura.
- Use `@reasoner` para revisão crítica de planos.
- Use `@senior` para implementação de código (Angular 20+).
- Use `@qa` para revisão e testes.

Sempre que um desses for citado, carregue as definições de ROLE, REGRAS e FORMATO correspondentes naquele arquivo.


