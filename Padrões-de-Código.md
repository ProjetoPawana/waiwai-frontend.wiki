# Padrões de Código

Este documento consolida todas as configurações de ambiente de desenvolvimento, linting, formatação, convenções de nomenclatura, estrutura de pastas e aliases utilizados no projeto **waiwai-frontend**.

---

## 1. Aliases de Importação

### 1.1 TSConfig (`paths`)

Para manter imports limpos e evitar caminhos relativos longos, utilizamos *path aliases* no `tsconfig.json`:

```jsonc
{
  "compilerOptions": {
    "baseUrl": "./src",
    "paths": {
      "@/*": ["*"],
      "@/utils/*": ["utils/*"],
      "@/pages/*": ["pages/*"],
      "@/types/*": ["types/*"],
      "@/assets/*": ["assets/*"],
      "@/components/*": ["components/*"],
      "@/icons": ["components/Icons"],
      "@/constraints": ["constraints"],
      "@/layouts": ["components/Layouts"],
      "@/contexts": ["contexts"],
      "@/hooks": ["hooks"]
    }
  }
}
```

### 1.2 Vite (`vite.config.js`)

O mesmo mapeamento é aplicado no Vite para que a resolução funcione durante o *build* e no servidor de desenvolvimento:

```js
// vite.config.js
import { defineConfig } from 'vite';
import path from 'path';

export default defineConfig({
  resolve: {
    alias: {
      "@/": path.resolve(__dirname, "./src"),
      "@/utils": path.resolve(__dirname, "./src/utils"),
      "@/pages": path.resolve(__dirname, "./src/pages"),
      "@/types": path.resolve(__dirname, "./src/types"),
      "@/assets": path.resolve(__dirname, "./src/assets"),
      "@/components": path.resolve(__dirname, "./src/components"),
      "@/icons": path.resolve(__dirname, "./src/components/Icons"),
      "@/constraints": path.resolve(__dirname, "./src/constraints"),
      "@/layouts": path.resolve(__dirname, "./src/components/Layouts"),
      "@/contexts": path.resolve(__dirname, "./src/contexts"),
      "@/hooks": path.resolve(__dirname, "./src/hooks")
    }
  }
});
```

* **Consistência**: garante que o editor, o compilador TypeScript e o Vite leiam os mesmos aliases.

---

## 2. Linting & Formatação

### 2.1 Prettier

Configuração em `.prettierrc.yaml`:

```yaml
trailingComma: "es5"
tabWidth: 4
semi: true
singleQuote: false
```

* `trailingComma: "es5"` → Vírgulas finais em objetos, arrays e parâmetros de funções.
* `tabWidth: 4` → Indentação de 4 espaços.
* `semi: true` → Uso de ponto e vírgula ao final.
* `singleQuote: false` → Aspas duplas para strings.

### 2.2 ESLint

Configuração em `.eslintrc.cjs`:

```js
module.exports = {
  root: true,
  env: { browser: true, es2020: true },
  parser: "@typescript-eslint/parser",
  plugins: ["react-refresh", "@typescript-eslint"],
  extends: [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react-hooks/recommended"
  ],
  ignorePatterns: ["dist", ".eslintrc.cjs"],
  rules: {
    "react-refresh/only-export-components": [
      "warn",
      { allowConstantExport: true }
    ]
    // Adicione regras específicas do time aqui
  }
};
```

* **parser**: Suporte a TypeScript.
* **extends**: Conjuntos de regras recomendadas.
* **plugins**: React Fast Refresh e TypeScript.
* **ignorePatterns**: Ignorar build output e config.
* **rules**: Customizações, por exemplo validar export de componentes.

---

## 3. Convenções de Nomenclatura

* **Pastas**: lowercase no plural, sem espaços (ex: `components`, `pages`, `services`).
* **Arquivos**:

  * **Componentes**: `PascalCase.tsx` (ex: `UserCard.tsx`).
  * **Hooks**: prefixo `use`, `useCamelCase.ts` (ex: `useFetchData.ts`).
  * **Utilitários**: `camelCase.ts` (ex: `formatDate.ts`).
  * **Styles/Assets**: `kebab-case.ext` (ex: `logo-waiwai.svg`).
* **Índice de Componentes**: cada pasta de componente pode conter `index.tsx` que exporta o componente principal.

---

## 4. Estrutura de Pastas

Organização recomendada em `src/`:

```
src/
├─ assets/       # Imagens, ícones, fontes, arquivos estáticos
├─ components/   # Componentes React reutilizáveis
├─ config/       # Instâncias de configuração (ex: axios, tema, i18n)
├─ constraints/  # Definições de rotas, regras de validação, ACL
├─ contexts/     # React Contexts (auth, theme, settings)
├─ hooks/        # Custom Hooks (ex: useAuth, useDebounce)
├─ pages/        # Páginas vinculadas a rotas (React Router)
├─ sample/       # Protótipos, exemplos e mock data temporários
├─ services/     # Camada de integração com APIs externas
├─ types/        # Definições de tipos TypeScript globais
└─ utils/        # Funções utilitárias (formatação, parsing, helpers)
```

* **Modular**: cada domínio possui sua própria pasta, reduzindo acoplamento.
* **Clareza**: facilita a localização de código e onboarding de novos desenvolvedores.
---

## 5. Convenções Dados Mockados

### 5.1. Exports

Para manter consistência nos arquivos e facilitar o consumo correto dos módulos, seguimos estas regras:

| Categoria   | Padrão de export                                                      |
|-------------|-----------------------------------------------------------------------|
| **Component** | 📦 Arrow function e `export default` ao final do arquivo<br>`const MyComponent: React.FC<Props> = () => { … }`<br>`export default MyComponent;` |
| **Utils**     | 🛠️ Função normal com `export default` no próprio declaration<br>`export default function calculateSum(a: number, b: number): number { … }`  |
| **Types**     | 📋 Apenas tipos e interfaces, sempre com `export type` ou `export interface`<br>`export type User = { … }` |

### 5.2. Padronização de Mocks

Todos os dados mockados devem ficar centralizados em `/mocks`, sem bibliotecas externas, seguindo este padrão:
```sh
/mocks
├── README.md ← documentação da pasta
├── index.ts ← reexports
├── users.mock.ts ← dados estáticos manuais
├── products.mock.ts ← dados estáticos manuais
└── types
    ├── user.ts ← export type User = { … }
    └── product.ts ← export type Product = { … }
```

- **README.md**: breve explicação da pasta e como importar.
- **`*.mock.ts`**: arrays ou objetos literais com dados de exemplo (preenchimento manual).
- **`index.ts`**: reexporta todos os mocks para uso centralizado.
- **`types/*.ts`**: declarações de tipo para cada mock, sempre com `export type`.
#### Exemplo de uso

```ts
import { mockUsers, mockProducts } from '@/mocks';

console.log(mockUsers[0].name);
```

---

> **Dica Geral:** Mantenha essas configurações versionadas e atualizadas para refletir as melhores práticas do time e da comunidade.
