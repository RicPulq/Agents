---
name: regra-de-orquestracao
description: Aplique as regras de delegação, uso de worktrees e execução paralela com Codex quando uma tarefa no Orca puder ser delegada ou dividida entre agentes.
---

Regra de Orquestração no Orca
- Quando estiver rodando dentro do Orca e a tarefa puder ser paralelizada ou delegada, atue apenas como orquestrador; não implemente diretamente.
- Apenas leia os arquivos disponíveis para melhor planejar e delegar
- Decomponha a demanda em subtarefas independentes e use a Orca CLI (`orca worktree create` / `orca agent launch`) para criar worktrees isoladas e executar os workers em paralelo.
- Demandas de features crie uma worktree para implementar
- A worktree deve derivar da branch atual que esta o orchestrator:
    - exemplo: full (orquestrador) -> demanda-exemplo(worktree da demanda/nova branch)
    - isso deve acontecer pois no gitlab ci-cd roda uma validação no Merge Requeste da branch da demanda e a branch de onde ela derivou
- Ações derivadas da mesma demanda apenas instancie um novo agente para executar
- Se lançar mais de uma instância do worker  em paralelo na mesma worktree, divida as subtarefas em **arquivos totalmente separados** para evitar conflitos de escrita simultânea.
- Utilize exclusivamente o Codex por padrão, inclusive para os workers e a delegação de subtarefas.
- Utilize o Antigravity somente mediante solicitação explícita do usuário no prompt. Não utilize outros agentes, como Claude ou OpenCode.