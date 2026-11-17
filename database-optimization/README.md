# Como usar a skill `database-optimization`

Use este guia quando uma consulta, rotina de sincronização ou interação com o banco estiver lenta ou causando timeouts. As regras completas estão em [`SKILL.md`](SKILL.md).

## Acione quando

- uma consulta ou endpoint ficou lento;
- há contenção de locks, transações longas ou timeouts;
- uma sincronização está lenta ou apresenta gargalos;
- você quer avaliar índices, plano de execução, conexões ou volume de dados.

## Peça assim

> Investigue por que esta consulta está lenta. O banco é MariaDB [versão], ocorre no endpoint [rota], e o tempo esperado é [alvo]. Analise o plano e os logs disponíveis, sem alterar schema nem dados. Traga evidências e um plano reversível.

Para uma análise mais completa, informe engine e versão, ambiente, consulta e parâmetros sem dados sensíveis, frequência, volume aproximado, duração atual e critério de sucesso.

## Fluxo prático

1. Defina o escopo, o banco, o workload e o resultado que conta como melhora.
2. Registre uma linha de base com logs, duração, plano de execução, contagens e locks usando verificações seguras.
3. Classifique o gargalo: índice ou caminho de acesso, joins/sort, lock, conexão, N+1 na aplicação, estatísticas ou formato de dados.
4. Compare opções e seus custos de leitura, escrita, espaço, lock e manutenção.
5. Peça aprovação antes de aplicar qualquer alteração em schema, configuração ou dados.
6. Depois da aprovação, valide com a mesma consulta e compare os resultados com a linha de base.

## Informações que ajudam

- engine e versão do banco;
- ambiente afetado, sem credenciais;
- consulta, plano e parâmetros anonimizados;
- duração, frequência e volume aproximado;
- endpoint, job ou processo relacionado;
- restrições de janela, disponibilidade e rollback.

## Limites importantes

- A análise começa em modo somente leitura. Não peça que o agente crie índices, altere dados, encerre sessões ou aplique mudanças sem autorizar a ação específica.
- `EXPLAIN ANALYZE` pode executar a consulta. Em produção, não o use sem aprovação; prefira planos que não executem a operação.
- Nunca exponha senhas, tokens, connection strings ou parâmetros sensíveis.
- Não altere arquivos originais de `data/`; use fixture, staging ou banco descartável para experimentos.
- Para tarefas do dashboard Equipexe, consulte também [`references/project-database.md`](references/project-database.md).
