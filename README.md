### Olá, eu sou o Nytrevy 👋

Construo **Agent Skills para o Claude**: ferramentas que fazem o modelo resolver tarefas reais com método, testes e
evidência, não com chute. Foco em automação para desenvolvedores e em finanças e impostos no Brasil.

*I build tested Agent Skills for Claude: CI triage for developers, and tax and small-business tools for Brazil.*

#### Projetos

| Projeto | O que faz |
|---|---|
| [**ci-failure-triage**](https://github.com/Nytrevy/ci-failure-triage) | Diagnostica falhas do GitHub Actions: primeiro erro real, flaky ou regressão, causa raiz e a menor correção segura. 99% de acerto em 48 execuções de teste, 36/36 nos testes de segurança. |
| [**mei-assistente**](https://github.com/Nytrevy/mei-assistente) | Lê o extrato do banco do MEI e gera relatório mensal, alerta de limite de faturamento, DASN-SIMEI e IR. Roda tudo localmente. |
| [**elisao-fiscal-brasil**](https://github.com/Nytrevy/elisao-fiscal-brasil) | Planejamento tributário lícito no Brasil: IRPF, dividendos, MEI/Simples/Presumido, holding e reforma IBS/CBS, com simulador em Python. |

#### Como trabalho

- Cada skill tem testes unitários, CI e um benchmark contra o Claude sem a skill.
- Segurança por padrão: leitura antes de ação, sem segredos nos logs, nada é alterado sem confirmação.
- Releases versionadas, com changelog e o pacote `.skill` pronto para instalar.

**Stack:** Python · Bash · GitHub Actions · Claude / Agent Skills
