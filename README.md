# amparo-digital-front

Frontend em monorepo criado com [Better T Stack](https://github.com/AmanVarshney01/create-better-t-stack). A base atual usa React 19, React Router 7, Tailwind CSS 4, Biome e um pacote compartilhado de UI com `shadcn/ui`.

## Como a aplicação funciona

O Better T Stack gera um monorepo com `workspaces` do npm. Isso permite separar a aplicação web, os componentes compartilhados e as configurações comuns sem duplicar código.

### Estrutura principal

```text
amparo-digital-front/
├── apps/
│   └── web/                 # Aplicação frontend
├── packages/
│   ├── config/              # Pacote de configuração compartilhada
│   ├── env/                 # Validação e tipagem de variáveis de ambiente
│   └── ui/                  # Componentes e estilos compartilhados
├── package.json             # Scripts e workspaces do monorepo
└── package-lock.json        # Lockfile com as versões instaladas
```

### Fluxo entre os pacotes

1. O `npm` resolve os `workspaces` definidos no arquivo [package.json](/Users/rafael/Documents/uemg/aplicação-extensao/amparo-digital-front/package.json).
2. A aplicação em [apps/web](/Users/rafael/Documents/uemg/aplicação-extensao/amparo-digital-front/apps/web) consome:
   - `@amparo-digital-front/ui` para componentes e estilos
   - `@amparo-digital-front/env` para validar variáveis de ambiente
3. O React Router monta as rotas a partir dos arquivos em `src/routes`.
4. O layout global da aplicação fica em [apps/web/src/root.tsx](/Users/rafael/Documents/uemg/aplicação-extensao/amparo-digital-front/apps/web/src/root.tsx), onde são ligados:
   - `ThemeProvider` para tema claro/escuro
   - `Header` compartilhado pela aplicação
   - `Toaster` para notificações
5. A rota inicial está em [apps/web/src/routes/_index.tsx](/Users/rafael/Documents/uemg/aplicação-extensao/amparo-digital-front/apps/web/src/routes/_index.tsx).

## Papel de cada pasta

### `apps/web`

É a aplicação que roda no navegador.

- `src/root.tsx`: layout principal, providers e tratamento de erro
- `src/routes.ts`: usa `flatRoutes()` para registrar as rotas automaticamente
- `src/routes/*`: páginas da aplicação
- `vite.config.ts`: configuração do Vite

### `packages/ui`

É a biblioteca compartilhada de interface. O `shadcn/ui` já está configurado aqui.

- `src/components/*`: componentes reutilizáveis
- `src/styles/globals.css`: tokens, cores, tema e estilos globais
- `components.json`: configuração do `shadcn` para gerar componentes nesse pacote

Importe os componentes assim:

```tsx
import { Button } from "@amparo-digital-front/ui/components/button";
```

### `packages/env`

Centraliza a validação das variáveis de ambiente com `zod` e `@t3-oss/env-core`, evitando acesso solto a `process.env`.

## shadcn/ui no projeto

O `shadcn` já estava presente no monorepo e foi mantido com versão fixa. A estratégia atual é:

- gerar componentes base compartilhados em `packages/ui`
- consumir esses componentes na aplicação `apps/web`
- manter a customização visual centralizada em `packages/ui/src/styles/globals.css`

Para adicionar novos componentes compartilhados:

```bash
npx shadcn add accordion dialog popover sheet table -c packages/ui
```

Para componentes específicos da aplicação, use o `components.json` dentro de `apps/web`.

## Versões fixas das dependências

As dependências foram configuradas com versões exatas nos `package.json`, e o arquivo `.npmrc` do projeto passa a usar:

```ini
save-exact=true
```

Isso evita que futuras instalações gravem intervalos como `^` ou `~`, reduzindo o risco de incompatibilidade entre máquinas e ambientes.

## Como instalar dependências

### Instalar tudo do monorepo

Para instalar todas as dependências de todos os workspaces:

```bash
npm install
```

### Instalar uma dependência na aplicação web

Para adicionar uma dependência só no workspace `apps/web`:

```bash
npm install nome-do-pacote --workspace web
```

Exemplo:

```bash
npm install axios --workspace web
```

### Instalar uma dependência de desenvolvimento na aplicação web

```bash
npm install -D nome-do-pacote --workspace web
```

Exemplo:

```bash
npm install -D @types/lodash --workspace web
```

### Instalar uma dependência em um pacote compartilhado

Para adicionar uma dependência ao pacote de UI:

```bash
npm install nome-do-pacote --workspace @amparo-digital-front/ui
```

Para adicionar uma dependência ao pacote de env:

```bash
npm install nome-do-pacote --workspace @amparo-digital-front/env
```

Como o projeto usa `save-exact=true`, essas instalações já serão gravadas com versão fixa.

## Como rodar

Instale as dependências:

```bash
npm install
```

Inicie o ambiente de desenvolvimento:

```bash
npm run dev
```

A aplicação web sobe em `http://localhost:5173`.

## Scripts úteis

- `npm run dev`: inicia os workspaces que possuem script `dev`
- `npm run dev:web`: inicia apenas a aplicação web
- `npm run build`: gera build dos workspaces
- `npm run check-types`: executa checagem de tipos nos workspaces
- `npm run check`: roda o Biome para lint e formatação
