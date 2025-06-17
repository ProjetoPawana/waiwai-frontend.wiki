# Fluxo de Trabalho & Kanban

##  Quadro Kanban

Nosso quadro Kanban é dividido em cinco colunas principais:

1. Backlog – Ideias e demandas priorizadas aguardando planejamento.
1. To Do – Tarefas selecionadas para o próximo ciclo, prontas para iniciar.
1. In Progress – Itens em desenvolvimento ativo.
1. Review Needed – Concluídas e aguardando revisão de código ou validação de QA.
1. Done – Entregues e homologadas em produção.

Cada cartão no board corresponde a uma _issue_ no GitHub; ao mover de coluna, o time visualiza em que etapa cada tarefa está, garantindo um fluxo contínuo até a entrega.

## Andamento (Quadro)

| Andamento| Descrição |
|--|--|
| **Backlog**| Tarefas pendentes |
| **To Do**| Prontas para iniciar |
| **In Progress** | Em desenvolvimento ativo |
| **Review Needed** | Pronto para revisão de código | 
| **Blocked**| Dependendo de algo externo | 
| **Done**| Foi concluído |

## Critérios de Prioridade

| Andamento| Descrição |
|--|--|
| **P0 – Crítico** | Quebra de produção ou bloqueio total. Bugs que impedem deploy. Segurança comprometida. |
| **P1 – Alta** | Funcionalidade-chave faltando ou falha grave. Impacto em múltiplas áreas ou equipes. Demanda de cliente com prazo curto. |
| **P2 – Média** | Melhoria significativa de UX/UI ou performance. Bugs menores sem bloqueios críticos. Funcionalidades “must-have” para próxima release. |
| **P3 – Baixa**   | Ajustes cosméticos (UI tweaks). Refatorações desejáveis. Funcionalidades “nice to have”.|

> **Dica:** valide prioridades em cada planning e ajuste durante as dailies (não é o caso do projeto).

## Labels do Projeto

|Label| Descrição|
|--|--|
|**accessibility**| Ajustes para acessibilidade (A11y)|
|**bug**| Algo está quebrado ou não funciona como esperado|
|**chore**| Tarefas de manutenção (build, deps, configs)|
|**documentation**| Alterações ou acréscimos na documentação|
|**duplicate**| Esta issue ou PR já existe|
|**enhancement**| Nova funcionalidade ou melhoria de funcionalidade|
|**help wanted**| Precisa de atenção extra ou contribuição externa|
|**i18n**| Internacionalização / tradução|
|**integration**| Tarefas de integração com sistemas externos|
|**invalid**| Isto não parece correto|
|**lint**| Ajustes de estilo e linting|
|**performance**| Otimizações de velocidade e uso de recursos|
|**question**| Mais informações foram solicitadas|
|**refactor**| Refatoração de código sem mudar comportamento|
|**responsive**| Responsividade / design mobile|
|**security**| Falhas de segurança ou vulnerabilidades|
|**test**| Cobertura ou correção de testes|
|**ui**| Questões de interface (layout, componentes visuais)|
|**ux**| Problemas ou melhorias de experiência do usuário|
|**wontfix**| Isso não será trabalhado|
|**backend**| Tarefa da API do sistema |
|**frontend**| Tarefa do Frontend |

## Issue Templates
O repositório inclui templates de Issue configurados em `.github/ISSUE_TEMPLATE/`. Sempre que criar uma nova issue (via **New issue** ou **Add issue** no seu Kanban), **selecione o template adequado** (por ex. `Bug report`, `Feature request`, `Chore`) e preencha todos os campos definidos. Isso garante:

* Descrição padronizada e completa (passos, critérios, contexto).
* Aplicação automática de labels e assignees conforme o template.
* Consistência e agilidade no fluxo de trabalho.

## Fluxo de Trabalho & Convenções de Git

Para alinhar _branch names_ e _mensagens de commit_ com o padrão [**Conventional Commits**](https://www.conventionalcommits.org/en/v1.0.0/), siga:

### Nomenclatura de Branches
> `<tipo>/<id-da-issue>/<descrição-breve>`
* tipo: `feature`, `bugfix`, `hotfix`, `chore`, `docs`.
* id-da-issue: número da Issue ou cartão Kanban (ex: 42).
* descrição-breve: resumo em kebab-case (ex: validacao-formulario-entrar).

Exemplos:
```
feature/123/inclui-pagina-perfil-usuario
bugfix/98/corrige-vazamento-auth-token
hotfix/101/variavel-env-correta
```

### Mensagens de Commit
Formato: `<tipo>(<escopo>): <descrição curta>`

* tipo: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`, `style`.
* escopo (opcional): domínio ou módulo afetado (ex: `auth`, `ui`, `api`).
* descrição curta: verbo no imperativo e contexto ([regras aqui](https://github.com/iuricode/padroes-de-commits)).

Exemplos:
```
feat(auth): inclui entrar com oauth
fix(ui): alinhamento correto dos botões no cabeçalho
chore(build): atualiza dependencias para última versão
```
> **Referências:**
> - Conventional Commits: [ConventionalCommits.Org](https://www.conventionalcommits.org/en/v1.0.0/)
> - Exemplo de padrões: [iuricode/padroes-de-commits](https://github.com/iuricode/padroes-de-commits)

> **Nota:** manter estas convenções facilita automações (releases, changelogs) e legibilidade do histórico de commits.