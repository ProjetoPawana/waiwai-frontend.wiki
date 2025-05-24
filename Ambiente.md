# Ambiente 

## Pré–requisitos
- **Node.js** v22.x ou superior  
- **TypeScript** (globalmente ou via `devDependency`)  
- **Yarn** (opcional — você pode usar `npm` se preferir)  
- **Editor recomendado**: Visual Studio Code (com o arquivo `.vscode/extensions.json` para sugestões de extensões)

---

## Clone & Setup
```bash
# Clone o front-end
git clone https://github.com/aejunior/waiwai-frontend.git

# Entre na pasta do projeto
cd waiwai-frontend

# Instale as dependências
npm install    # ou: yarn
```
Variáveis de Ambiente
Existem três arquivos de variáveis de ambiente, dependendo do modo de build:

- `.env.development`
- `.env.production`
- `.env.staging`

Exemplo de `.env.staging` (útil para rodar `vite build --mode staging`):
```env
# .env.staging
VITE_APP_TITLE=Dicionário Waiwai (staging)
VITE_API_BASE_URL=http://localhost:8080
``` 
> Dica: ao mudar de ambiente, use:
>```bash
> # para desenvolvimento
> npm run dev
> # para staging
> npm run build --mode staging
> ```

## Scripts Úteis
| Comando | Descrição |
|--|--|
| `npm run dev` | Inicia o servidor de desenvolvimento do Vite na porta 3000. Roda a aplicação em modo “watch”. |
| `npm run build` | Compila TypeScript (tsc) e gera o bundle de produção otimizado via Vite. |
| `npm run preview` | Abre um pequeno servidor estático para pré-visualizar o build de produção localmente. |
| `npm run lint` | Executa o ESLint em todos os arquivos .ts/.tsx, com zero warnings permitidos. |
> Obs.: se você preferir Yarn, basta trocar `npm run X` por `yarn X`.