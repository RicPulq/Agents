Execute a rotina diária de revisão e melhoria de cobertura de testes Apex neste repositório usando o alias de Sandbox `full`.

Regras obrigatórias de execução:
- Trabalhe exclusivamente no Sandbox (confirme com `sf org display` antes de qualquer ação). Se detectar produção, pare imediatamente.
- Respeite `AGENTS.md` / `AGENT.md` e reutilize as factories de dados existentes.
- Não altere classes de produção para facilitar testes ou inflar cobertura; se encontrar um bug real de produção, apenas documente no relatório.
- Não faça `git commit`, `git push` nem deploy em produção.
- Limite o lote de correções a no máximo 3 classes hoje para manter o diff revisável.
- Sempre atualize a branch antes de principal "full" (git fecth e git pull) antes de ramificar

Regra de Orquestração no Orca
Utilizar a skill `regra-de-orquestracao`.


## NÃO RODAR DEPLOY, APENAS DRY-RUN

Fluxo diário (use as skills correspondentes):
1. Use a skill `sf-test-coverage-audit` para auditar o `ApexOrgWideCoverage`, listar o Top 10 de classes com mais linhas descobertas, listar falhas recentes em `ApexTestResult` e gerar/atualizar o relatório em `test-reports/YYYY-MM-DD.md` comparando com o relatório anterior (se existir).
2. Com base na priorização, escolha até 3 classes para atuar hoje (priorizando falhas bloqueantes e depois as classes com maior `NumLinesUncovered` que já possuam classe de teste).
3. Para cada classe escolhida, use a skill `sf-apex-test-fixer`: leia as linhas descobertas, corrija ou complemente os testes com assertions reais (`Assert.*`), faça deploy apenas dos arquivos de teste no Sandbox e rode `sf apex run test` validando o ganho.
4. Ao terminar o lote, use a skill `sf-test-review-gate` para revisar todo o `git diff`, apontar riscos e verificar se as mudanças estão prontas para commit/MR.
5. Encerre com um resumo executivo contendo:
   - Cobertura geral da org (antes vs. depois)
   - Classes tratadas hoje (antes vs. depois e linhas ganhas)
   - Erros de produção encontrados (se houver)
   - Sugestão das próximas 3 classes para a rotina de amanhã.