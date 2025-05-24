
## Objetivo
O projeto atua como um repositório centralizador de diversas fontes sobre a língua waiwai.  
Público-alvo:
- Pessoas interessadas na cultura waiwai  
- Meio acadêmico  
- Comunidade indígena (colaboradores para documentar, ensinar e ressignificar a língua)

Escopo inicial:
- Plataforma com lista de palavras e significados  
- Evoluiu para incluir:
  - Fontes que pesquisaram os significados
  - Colaboração de alunos indígenas da UFOPA (Universidade Federal do Oeste do Pará)
  - Registro e ressignificação de termos

---

## Tech Stack
- **Front-end**: React + TypeScript  
- **Estilização**: combinação de Tailwind CSS, Ant Design e Styled-Components  
- **Rotas**: React Router  
- **Data fetching**: TanStack Query + Axios  

---

## Diagrama de Arquitetura

O front-end é organizado em módulos e camadas, seguindo a estrutura abaixo:
```yml
src/
├─ assets/ # Imagens, fontes e outros anexos genéricos
├─ componentes/ # Componentes React reutilizáveis
├─ config/ # Instâncias de configuração (ex: axios, tema)
├─ constraints/ # Regras e definições de rotas
├─ contexts/ # React Context API (autenticação, tema, etc.)
├─ hooks/ # Custom hooks para lógica compartilhada
├─ pages/ # Páginas correspondentes a rotas do app
├─ sample/ # Exemplos e protótipos temporários
├─ services/ # Serviços externos (chamadas a APIs, integrações)
├─ types/ # Definições de tipos TypeScript
└─ utils/ # Funções utilitárias (formatação, decodificação de token, etc.)
```

### Fluxo de Requisições
1. Componentes da UI disparam queries/mutations via TanStack Query  
2. Axios executa chamadas HTTP para o back-end/API externa  
3. Respostas são tipadas em `src/types/` e disponibilizadas via Context ou diretamente no componente  

---