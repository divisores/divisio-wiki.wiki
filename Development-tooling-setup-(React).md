
> It may contain NextJS specific configurations

# Linter & Prettier setup

## Tools
- [ESLint](https://eslint.org/) for coding standard
- [Prettier](calendar.google.com/calendar/b/2/r) for coding style formatter
- [EditorConfig](https://editorconfig.org/) for coding format (important due to support different editors and IDEs)
- [Husky](https://github.com/typicode/husky) for git hooks

## Required dev dependencies
- `eslint`
- `eslint-config-prettier`
- `eslint-plugin-prettier`
- `eslint-plugin-react`
- `eslint-plugin-react-hooks`
- `husky`
- `@typescript-eslint/eslint-plugin`
- `@typescript-eslint/parser`
- `prettier`
- `lint-staged`

Or
`
yarn add -D eslint eslint-config-prettier eslint-plugin-prettier eslint-plugin-react eslint-plugin-react-hooks husky @typescript-eslint/eslint-plugin @typescript-eslint/parser prettier lint-staged
`

## Setup references

#### .eslintrc.json
```json
{
  "env": {
    "browser": true,
    "es2020": true,
    "jest": true,
    "node": true
  },
  "settings": {
    "react": {
      "version": "detect"
    }
  },
  "extends": [
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:prettier/recommended"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaFeatures": {
        "jsx": true
    },
    "ecmaVersion": 2020,
    "sourceType": "module"
  },
  "plugins": [
    "react",
    "react-hooks",
    "@typescript-eslint"
  ],
  "rules": {
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "off",
    "react/prop-types": "off",
    "react/display-name": "off",
    "react/react-in-jsx-scope": "off",
    "@typescript-eslint/explicit-module-boundary-types": "off",
    "@typescript-eslint/no-empty-interface": [
      "error",
      {
        "allowSingleExtends": true
      }
    ]
  }
}
```

#### .prettierrc
```json
{
  "trailingComma": "none",
  "semi": false,
  "singleQuote": true
}

```

#### .eslintignore
```json
!.storybook
!.jest
// or whatever you want
```

#### .lintstagedrc.json
```json
{
  "src/**/*": [
    "yarn lint --fix",
    "yarn test --findRelatedTests --bail"
  ]
}
```

#### .editorconfig
```json
root = true

[*]
indent_style = spaces
indent_size = 2
end_of_line = lf
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```

#### package.json scripts
```json
"lint": "eslint src/** --max-warnings=0",
"pre-commit": "lint-staged"
```

#### .vscode/settings.json (**`Important!`**)
```json
{
  "editor.formatOnSave": false,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

# Typescript

## Required dependencies
- `@babel/preset-typescript`
- `typescript`

Or `yarn add -D @babel/preset-typescript typescript`

## Setup reference

#### tsconfig.json
```json
{
  "compilerOptions": {
    "baseUrl": "src",
    "target": "es5",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve"
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx"
  ],
  "exclude": [
    "node_modules"
  ]
}
```

#### next-env.d.ts (NextJS only)
```ts
/// <reference types="next" />
/// <reference types="next/types/global" />
/// <reference types="next-images" />
```

# Testing

## Required dependencies
- `jest`
- `@types/jest`
- `@testing-library/react`
- `@testing-library/jest-dom`

## Setup references

#### package.json scripts
```json
"test": "jest --passWithNoTests",
"test:watch": "yarn test --watch",
```

**.jest/setup.ts**
```typescript
import '@testing-library/jest-dom'
import 'jest-styled-components'
```

#### jest.config.js
```js
module.exports = {
  testEnvironment: 'jsdom',
  testPathIgnorePatterns: ['/node_modules/', '/.next/'],
  collectCoverage: true,
  collectCoverageFrom: ['src/**/*.ts(x)?', '!src/**/stories.tsx'],
  setupFilesAfterEnv: ['<rootDir>/.jest/setup.ts']
}
```

# StyledComponents

## Required dependencies
- `styled-components`
- `@types/styled-components`
- `babel-plugin-styled-components`
- `jest-styled-components`

Or 
Dev: `yarn add -D @types/styled-components babel-plugin-styled-components babel-plugin-styled-components jest-styled-components`

Prod: `yarn add styled-components`

## Setup references

#### styled-components.d.ts
```ts
import theme from 'styles/theme'

type Theme = typeof theme

declare module 'styled-components' {
  export interface DefaultTheme extends Theme {}
}
```

#### .babelrc (Contain NextJS specific configurations)
```json
{
  "presets": ["next/babel", "@babel/preset-typescript"],
  "plugins": [
    [
      "babel-plugin-styled-components",
      {
        "ssr": true,
        "displayName": true
      }
    ]
  ],
  "env": {
    "test": {
      "plugins": [
        [
          "babel-plugin-styled-components",
          {
            "ssr": false,
            "displayName": false
          }
        ]
      ]
    }
  }
}
```

#### pages/_document.tsx (NextJS only)
```ts
import Document, {
  DocumentContext,
  Html,
  Head,
  Main,
  NextScript
} from 'next/document'
import { ServerStyleSheet } from 'styled-components'

export default class MyDocument extends Document {
  static async getInitialProps(ctx: DocumentContext) {
    const sheet = new ServerStyleSheet()
    const originalRenderPage = ctx.renderPage

    try {
      ctx.renderPage = () =>
        originalRenderPage({
          enhanceApp: (App) => (props) =>
            sheet.collectStyles(<App {...props} />)
        })

      const initialProps = await Document.getInitialProps(ctx)
      return {
        ...initialProps,
        styles: (
          <>
            {initialProps.styles}
            {sheet.getStyleElement()}
          </>
        )
      }
    } finally {
      sheet.seal()
    }
  }

  render() {
    return (
      <Html lang="pt-BR">
        <Head />
        <link href="/fonts/style.css" rel="stylesheet" />
        <body>
          <Main />
          <div id="modal" />
          <NextScript />
        </body>
      </Html>
    )
  }
}
```

# VSCode plugins

## Linter
- `JavaScript and TypeScript Nightly`
- `ESLint`
- `Prettier - Code formatter`
- `EditorConfig for VS Code`

## Daily usage
- `vscode-icons`
- `vscode-styled-components`
- `Dracula Official` (Dracula Theme)
- `GraphQL for VSCode`
- `Git Blame`

__

**See our boilerplates**
- [divisio-frontend-next-boilerplate](https://github.com/divisioinc/divisio-frontend-next-boilerplate)