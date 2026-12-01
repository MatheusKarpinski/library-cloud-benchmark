# Diário de desenvolvimento

## Etapa 1 — Planejamento (11/10/2026) — CONCLUÍDA

- **Objetivo:** definir stack, arquitetura, estrutura e riscos.
- **Entregue:** proposta de stack e arquitetura; ver `architecture-decisions.md`.
- **Decisões aprovadas pelo autor:** Java 21 + Maven multi-módulo, PostgreSQL compartilhado,
  JDBC puro, Clean Architecture, Spring Boot no container (ADR-001 a ADR-005).
- **Cuidados adicionais pedidos:** comparabilidade, cold start (aquecido e escala a zero),
  avaliação do Flex Consumption, controle do PostgreSQL, aprovação de custos antes de
  provisionar, documentação contínua → ADR-007, ADR-012, `experimental-methodology.md`,
  `deployment.md`.
- **Pesquisa em documentação oficial:** ver `tcc-notes.md`.

## Etapa 2 — Ambiente e núcleo (11/10/2026) — CONCLUÍDA E VALIDADA

- **Objetivo:** preparar o ambiente Windows/VS Code e implementar domínio e casos de uso.
- **Arquivos criados:** `pom.xml`, `core/pom.xml`, `.gitignore`, 11 classes de produção e
  5 de teste em `core/`, README e documentos em `docs/`.
- **Funcionalidades:** CRUD, pesquisa por título, paginação, validações centralizadas.
- **Verificação do autor (11/10/2026):** `java -version` 21.0.9 (Oracle), `mvn -v` 3.9.11, `JAVA_HOME` coerente com o JDK do Maven, Git 2.51.2. `mvn test`: 35 testes, 0 falhas, BUILD SUCCESS (3,8 s). Confirma também o `pom.xml`, o Surefire 3.5.3 e JUnit/AssertJ.
- **Problemas encontrados:** nenhum até aqui (usar `troubleshooting.md` se ocorrerem).
- **Pendências / próximos passos:** Etapa 3 (infraestrutura JDBC + adaptador Spring Boot),
  decisão de região (ADR-011).


## Pré-etapa 3 — Docker (11/10/2026) — VALIDADA

- Docker 29.8.2, Compose v5.5.1; `docker run --rm hello-world` executou com sucesso (saída informada pelo autor).

## Etapa 3 — Persistência e API em container (escrita em 11/10/2026; validada em 02/11/2026) — CONCLUÍDA E VALIDADA

- **Objetivo:** PostgreSQL local, repositório JDBC, adaptador Spring Boot com os endpoints e saúde.
- **Decisões:** ADR-014 (Spring Boot 4.1.1 e BOM), ADR-015 (módulo `api-contract`), ADR-016 (PostgreSQL 17 e pool), ADR-017 (OpenAPI estático), ADR-018 (contrato de erros e saúde).
- **Arquivos criados:** módulos `api-contract`, `infrastructure`, `adapter-container`; `db/schema.sql`, `db/seed.sql`; `docker-compose.yml`; `.env.example`; `scripts/load-env.ps1`, `scripts/db-reset.ps1`; `docs/openapi.yaml`.
- **Arquivos modificados:** `pom.xml` (módulos, BOM do Spring Boot, plugin), `README.md`, vários arquivos de `docs/`.
- **Verificação do autor (02/11/2026):** `mvn test` na raiz com BUILD SUCCESS (4 módulos); PostgreSQL `healthy`; carga de 10000 livros; API iniciada; blocos A, B, C e D de testes manuais conforme `testing.md`. O Spring Boot 4.1.1 compilou e iniciou com o código gerado.
- **Problemas encontrados e soluções:** campo extra `up` em `/health/ready` (corrigido, T-002); `Show-Error` sem corpo no PowerShell 5.1 (corrigido, T-003); política de execução (T-001); exibição do PowerShell (T-004). Ver `troubleshooting.md`.
- **Código alterado após a primeira versão:** `ReadinessResponse.isUp()` → `up()`; ajustes correspondentes em `HealthController` e `ResponseMappingTest`. Testes automatizados após a correção: build com sucesso (a API foi reiniciada a partir do novo build).
- **Decisões:** ADR-014 a ADR-018 seguem **propostas**, agora validadas funcionalmente; aguardam aprovação explícita do autor.
- **Pendências / próximos passos:** (1) Etapa 4: testes de integração com PostgreSQL real (Testcontainers) e dos endpoints; (2) registrar versões efetivas de HikariCP, driver PostgreSQL, Tomcat e `SELECT version();` do PostgreSQL; (3) confirmar a versão do PowerShell; (4) região do Azure (ADR-011); (5) medir o tempo de resposta durante falha de banco, se relevante.

## Etapa 4 — Testes de integração (11/2026) — CONCLUÍDA E VALIDADA (resultados informados em 12/11/2026)

- **Objetivo:** automatizar a verificação do repositório JDBC contra PostgreSQL real e da API por HTTP; conferir o `openapi.yaml` contra a aplicação.
- **Decisões:** ADR-019 (proposta). Testcontainers 2.x pelo BOM (compatível com Docker 29); testes de integração por `@Tag("integration")` e perfil Maven `integration`.
- **Arquivos criados:** `infrastructure/src/test/.../PostgresTestContainer.java`, `JdbcBookRepositoryIntegrationTest.java`; `adapter-container/src/test/.../PostgresTestContainer.java`, `RunningApplication.java`, `BookApiIntegrationTest.java`, `BookApiDatabaseDownIntegrationTest.java`, `OpenApiDocumentTest.java`.
- **Arquivos modificados:** `pom.xml` (propriedade `tests.excludedGroups`, configuração do Surefire, perfil `integration`), `infrastructure/pom.xml` e `adapter-container/pom.xml` (dependências de teste), `ApplicationConfig.java` (configuração pelo `Environment`), `README.md` e documentos de `docs/`.
- **Funcionalidades:** 28 testes de integração e 3 testes unitários novos (contrato OpenAPI).
- **Testes executados e resultados (informados pelo autor em 12/11/2026):** `mvn test` (57 testes) e `mvn test -Pintegration` (85 testes) passaram, com o Docker Desktop aberto. A saída completa não foi registrada; tempos **não constam**. Contagem por módulo observada em 14/11/2026 (relatórios do Surefire, execução com `-Pintegration`): core 35, api-contract 11, infrastructure 22, adapter-container 17 (soma 85).
- **Pendências:** registrar as versões efetivas do Testcontainers, HikariCP, driver PostgreSQL e Tomcat (`mvn dependency:tree`) e o `SELECT version();` do PostgreSQL; confirmar a versão do PowerShell; collation do PostgreSQL no Azure; região do Azure (ADR-011); aprovação dos ADR-014 a ADR-019.

## Etapa 5 — Adaptador Azure Functions (14/11/2026) — CONCLUÍDA E VALIDADA LOCALMENTE

- **Objetivo:** expor a mesma API no Azure Functions (plano Flex Consumption como destino final), reutilizando `core`, `api-contract` e `infrastructure`; executar localmente e comparar as respostas com as do container.
- **Decisões:** ADR-020 (adaptador Functions) e ADR-021 (JSON com Jackson 3), ambas propostas e validadas localmente.
- **Arquivos criados:**
  - `adapter-functions/pom.xml`, `host.json`, `local.settings.example.json`;
  - `adapter-functions/src/main/java/br/edu/tcc/librarycloud/functions/`: `ApiResult`, `JsonCodec`, `JsonCodecException`, `JacksonJsonCodec`, `BookApiHandler`, `FunctionComponents`, `BookFunctions`;
  - `adapter-functions/src/test/java/br/edu/tcc/librarycloud/functions/`: `BookApiHandlerTest` (14), `JacksonJsonCodecTest` (5), `support/InMemoryBookRepository`, `support/FailingBookRepository`;
  - `scripts/new-local-settings.ps1` e `scripts/api-smoke.ps1`.
- **Arquivos modificados:** `pom.xml` (módulo `adapter-functions`), `README.md` e os documentos de `docs/`. Também foram registrados os resultados da Etapa 4 informados pelo autor.
- **Código de produção alterado:** nenhum arquivo dos módulos `core`, `api-contract`, `infrastructure` e `adapter-container`.
- **Testes executados e resultados (informados pelo autor, 14/11/2026):** `mvn test` e `mvn test -Pintegration` com `BUILD SUCCESS`; relatórios do Surefire: core 35, api-contract 11, infrastructure 22, adapter-container 17 e adapter-functions 19 = **104 testes, 0 falhas, 0 erros, 0 ignorados**; `func start` local com Core Tools 4.16.0 e JDK 21.0.9; `api-smoke.ps1` nos dois endereços (42 cenários) e, após o ajuste do script, `Compare-Object` **sem saída**; banco parado e religado. Detalhes em `testing.md`.
- **Problemas encontrados e soluções:** T-008 (pesquisa capturada por `api/books/{id}`; a função `searchBooks` foi removida e `getBook` desvia o segmento `search`); T-009 (pasta empacotada antiga sem `clean`; empacotar com `clean`); T-010 (`Content-Type: text/plain` no 204 do Functions; diferença inerente). Ver `troubleshooting.md`.
- **Código alterado após a primeira versão:** `BookFunctions` (7 funções em vez de 8); `scripts/api-smoke.ps1` (registra `(sem corpo)` no lugar do `Content-Type` de respostas sem corpo).
- **Diferenças entre adaptadores observadas/esperadas:** `Content-Type` do 204 (observada); formato de rota inexistente, erro inesperado, conversão numérica de `page`/`size` e pool não fechado (esperadas, não exercitadas).
- **Pendências / próximos passos:** (1) aprovar ou ajustar os ADR-014 a ADR-021; (2) commit da Etapa 4 e da Etapa 5; (3) Etapa 6 (iniciada, ver abaixo); (4) pendências herdadas: versões efetivas (`mvn dependency:tree`, `SELECT version();`), collation, `DB_CONNECTION_TIMEOUT_MS` igual nos dois ambientes, região (ADR-011).

## Etapa 6 — Imagem Docker da API em container (15/11/2026) — CONCLUÍDA E VALIDADA LOCALMENTE

- **Objetivo:** empacotar o adaptador de container em uma imagem Docker reproduzível, executá-la localmente ligada ao banco do compose e verificar que responde como o JAR.
- **Decisão:** ADR-022 (proposta): build multi-estágio com `maven:3.9-eclipse-temurin-21`; execução em `eclipse-temurin:21-jre-noble`; usuário `app` sem privilégios; `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=75.0` como padrão (variável do experimento); configuração só por variáveis de ambiente.
- **Arquivos criados:** `Dockerfile`, `.dockerignore`, `scripts/run-image.ps1`.
- **Arquivos modificados:** `README.md` (status, estrutura, seção "Etapa 6") e os documentos de `docs/` (`architecture-decisions.md`, `architecture.md`, `implementation.md`, `testing.md`, `dev-log.md`, `tcc-notes.md`, `troubleshooting.md`, `deployment.md`, `README.md`). Também foram entregues, junto, os ajustes finais da Etapa 5 (contagens por módulo e smoke repetido).
- **Código de produção alterado:** nenhum arquivo dos módulos Java.
- **Testes executados e resultados (informados pelo autor, 15/11/2026):** `docker build` concluído; imagem de 444 MB em disco (120 MB de conteúdo), Temurin 21.0.13+9, usuário `app` (uid 10001), só o JAR em `/app`, nenhuma variável `DB_*`; API iniciada em 1,3 s e 1,6 s (duas execuções, não são medição de desempenho); smoke com 42 cenários **idêntico** ao do JAR; `docker stop` em 0,5 s com encerramento gracioso; passo opcional dos limites de recursos **não executado**. Detalhes em `testing.md`.
- **Ocorrências:** T-011 (digest da base com `docker image inspect`: erro do roteiro, corrigido para `buildx imagetools`) e T-012 (dica do Docker Desktop, sem falha); T-001 voltou ao reabrir os terminais (já documentada).
- **Riscos (situação):** tags `maven:3.9-eclipse-temurin-21` e `eclipse-temurin:21-jre-noble` e o build dentro da imagem: funcionaram; nome `postgres` na rede do compose: funcionou; senha por variável de ambiente do processo no PowerShell 5.1: funcionou; encerramento gracioso como PID 1: funcionou (0,5 s).
- **Pendências / próximos passos:** (1) opcional: executar o passo 7 (limites de memória e CPU) antes das medições; (2) aprovar ou ajustar os ADR-014 a ADR-022; (3) commit das Etapas 4, 5 e 6; (4) Etapa 7: scripts de carga com k6 (leitura e escrita separados, níveis configuráveis, URLs por variável de ambiente, exportação de resultados; verificar a instalação do k6); (5) pendências herdadas: versões efetivas (`mvn dependency:tree`, `SELECT version();`), collation, `DB_CONNECTION_TIMEOUT_MS` igual nos dois ambientes, região (ADR-011).

## Etapa 7 — Scripts de carga com k6 (15/11/2026; validada localmente em 20/11/2026) — CONCLUÍDA E VALIDADA EM SMOKES

- **Objetivo:** ter scripts de carga de leitura e de escrita separados, com níveis configuráveis, URL por variável de ambiente e resultados exportados em arquivo, para uso nas etapas de experimento.
- **Decisão:** ADR-023 (proposta): modelo aberto de taxa de chegada, configuração só por variáveis de ambiente, níveis provisórios, resumo em JSON com os parâmetros da execução, limites informativos.
- **Arquivos criados:** `k6/read.js`, `k6/write.js`, `k6/lib/common.js`, `k6/lib/api.js`, `scripts/run-k6.ps1`.
- **Arquivos modificados:** `README.md` (status, estrutura, pré-requisito, seção "Etapa 7") e os documentos de `docs/` (`architecture-decisions.md`, `tcc-notes.md`, `testing.md`, `dev-log.md`, `implementation.md`, `architecture.md`, `troubleshooting.md`, `README.md`). Também foram entregues, junto, os ajustes finais da Etapa 6 (resultados da validação, T-011 e T-012).
- **Código de produção alterado:** nenhum arquivo dos módulos Java.
- **Testes executados e resultados (informados pelo autor, 20/11/2026):** k6 v2.4.0 instalado com `winget`; smokes de leitura e de escrita nos alvos `image` e `functions` sem falhas (150 a 151 iterações; escrita com 453 requisições e diferença 0 no `teardown`; `totalElements` 10000 depois), perfil `ramp` (102 iterações) e alvo parado (código 107). Detalhes e identificadores das execuções em `testing.md`. **Não executados:** alvo `container` (JAR), níveis `low`, `medium` e `high`, limite violado (código 99).
- **Riscos (situação):** objeto do `handleSummary`: funcionou, com a ressalva da contagem (T-013); limites com etiquetas: contagem da fase de carga confirmada, código 99 não exercitado; variáveis de ambiente do PowerShell 5.1: funcionaram; ids e ISBNs sob concorrência: sem conflito nos smokes (até 5 VUs), níveis altos não executados.
- **Ocorrências:** T-013 (contagem de requisições da fase de carga incluía o `setup` e contagens por endpoint `n/d`: faltava `count` em `TREND_STATS`) e T-014 (execução abortada no `setup` gravava um resumo com zeros); T-001 voltou ao reabrir os terminais (já documentada).
- **Código alterado após a primeira versão:** `k6/lib/common.js` (`TREND_STATS` com `count`; `summaryOutputs` não grava arquivo quando não há iterações).
- **Observação:** os níveis são provisórios; a calibração (taxas, durações, número de repetições, localização do gerador de carga) é parte da metodologia da Etapa 10.
- **Pendências / próximos passos:** (1) commit da Etapa 7 (`feat: etapa 7 - scripts de carga k6 ...`; decidir se `.github/modernize/` entra); (2) aprovar ou ajustar os ADR-016, 020, 022 e 023 (os ADR-014, 015, 017, 018, 019 e 021 foram aceitos em 21/11/2026); (3) obter uma assinatura do Azure (ver o registro de 21/11/2026, abaixo) e então a Etapa 8: monitoramento com Azure Monitor (e depois Prometheus/Grafana); (4) pendências herdadas: versões efetivas (`mvn dependency:tree`, `SELECT version();`), collation, `DB_CONNECTION_TIMEOUT_MS` igual nos dois ambientes, região (ADR-011), passo opcional da Etapa 6 (limites de memória e CPU); (5) decidir onde guardar as evidências locais (`smoke-*.txt`, `log-image.txt`, `results\*.summary.json`) e se versioná-las.

## Registro de 21/11/2026 — ADR e assinatura do Azure

- **ADR aceitos pelo autor:** 014, 015, 017, 018, 019 e 021. Continuam propostas: 016, 020, 022 e 023 (revisão prevista depois das etapas do Azure).
- **Assinatura do Azure (informado pelo autor):** a assinatura usada em uma disciplina no ano anterior expirou e foi excluída (e-mail de exclusão no mês anterior). Nenhuma assinatura aparece no portal, mesmo com o filtro de assinaturas desabilitadas. A tentativa de renovar o Azure for Students e a inscrição no Azure for Students Starter foram negadas ("não qualificado").
- **Consequência:** as Etapas 8 (monitoramento), 9 (implantação), 10 e 11 dependem de uma assinatura. Opções em avaliação: recurso institucional (orientador/faculdade), suporte de cobrança da Microsoft, conta gratuita e pagamento conforme o uso (sem aprovar nenhum custo ainda).
- **Preparação:** `docs/azure-resource-plan.md` lista os recursos e as quantidades por etapa, sem preços, para montar a estimativa na calculadora oficial. Nenhum recurso será criado sem aprovação explícita dos custos pelo autor.
- **Estimativa de custo (informada pelo autor):** janela de validação da Etapa 9 em Brazil South = R$ 49,08 (detalhe em `azure-resource-plan.md`, seção 6). Orçamento máximo do autor: R$ 100,00, para as Etapas 8, 9 e 10 em até 10 dias. A estimativa da Etapa 10 ainda não foi feita.
- **Decisão de planejamento:** as Etapas 9 e 8 serão executadas em sequência (primeiro implantar, depois monitorar), porque as opções de monitoramento (destino de logs do ambiente do Container Apps, Application Insights do Functions) são escolhidas na criação dos recursos. Ver `observability.md`.

## Etapa 9 — Implantação no Azure (22 a 25/11/2026) — IMPLANTADA E VALIDADA EM SMOKES

- **Conta e crédito (informados pelo autor):** conta pessoal criada em 22/11/2026; crédito de R$ 1.075,17 válido até 22/12/2026 (a tela de créditos demorou a mostrá-lo). Orçamento de uso do autor: R$ 100 como referência. Detalhes em `deployment.md` e `azure-resource-plan.md`.
- **Decisões do autor (propostas aceitas na prática):** região Brazil South; banco General Purpose D2ds_v5 (evitar o gargalo da camada Burstable nas cargas altas); Container App com 1 vCPU, 2 GiB e 0 a 5 réplicas; Functions com instância de 2.048 MB e máximo de 5 instâncias; gerador de carga na máquina do autor. O ADR-011 continua formalmente pendente.
- **Recursos criados:** ver `deployment.md` (grupo, PostgreSQL, registro, identidade, ambiente e Container App, conta de armazenamento, Function App).
- **Resultados:** banco com 10.000 livros, PostgreSQL 17.11, collation `en_US.utf8`, 859 conexões; smoke de 42 cenários idêntico ao local nos dois endereços; k6 smoke de leitura e escrita nos dois (0% de falhas). Ver `testing.md`.
- **Ocorrências:** T-015 a T-023 (parâmetros do Azure CLI, variável vazia em terminal novo e dois zips errados do Functions). A causa do 404 do Functions foi o zip com uma pasta a mais no começo (log do Application Insights: "No functions were found... host.json ... /n-deploy/host.json"); corrigido com um zip montado e conferido antes da publicação.
- **Pendências fechadas:** versão efetiva do PostgreSQL, collation e limite de conexões (ADR-016).
- **Pendências / próximos passos:** (1) Etapa 8: listar as métricas que o portal mostra para os dois recursos e configurar o envio ao espaço de trabalho (`observability.md`); (2) Etapa 10: níveis do k6, repetições, aquecimento, cold start, gerador de carga; (3) exportar as evidências e apagar o grupo de recursos até cerca de 10/12/2026; (4) parar o banco ao fim de cada sessão; (5) commit das Etapas 7 e 9 (a pasta `results\azure` entra ou não no Git: decidir); (6) revisar os ADR-016, 020, 022 e 023; (7) decidir ADR-007, 011 e 012; (8) decidir sobre o acesso anônimo antes da Etapa 10; (9) registrar a versão do Azure CLI (`az version`), que não foi anotada.

## Etapa 8 — Monitoramento com Azure Monitor (26/11/2026) — CONCLUÍDA E VALIDADA (leitura e exportação das métricas)

- **Executado (informado pelo autor):** painéis de métricas no portal para os dois recursos; `az monitor metrics list-definitions` nos dois (31 e 9 métricas); `az monitor metrics list --metric Replicas` do Container App; consulta ao Application Insights por `az rest` (tabela `requests`). Resultados e limitações em `observability.md`.
- **Achados:** escala a zero do Container App visível em `Replicas` (0 fora dos testes; 1 a 2 réplicas durante os testes de 25/11); o Functions tem métrica de memória; o Application Insights não conta 4xx devolvido pelo código como falha; as métricas de resposta e de status HTTP do Functions vêm do Application Insights.
- **Exportação testada (informado pelo autor):** `scripts/export-azure-metrics.ps1 -Hours 30 -Tag teste` exportou 13 métricas (14 arquivos), sem falhas; `Replicas` máximo 2 e `InstanceCount` máximo 2. `CpuPercentage` do Functions veio sempre 0 (ver `observability.md`).
- **Correção de registro (revista duas vezes):** a frase da Etapa 9 sobre cold start foi retirada e depois reformulada: os dados de 1 minuto da métrica `Replicas` mostram o Container App em zero antes do teste, então o cold start é **provável**; o relógio do PC parece adiantado cerca de 2 minutos (a verificar). Tempos de volta a zero em `observability.md`.
- **Pendências:** verificar dados das métricas `Jvm*`, a divisão de `Requests` por status e as métricas do banco; investigar o `CpuPercentage` do Functions; Etapa 10.

## Registro de 27/11/2026 — prazo, relógio e plano da Etapa 10

- **Prazo (informado pelo autor):** a entrega do TCC-I é em 02/12/2026; substitui a meta de 10/12 (ver `experiment-plan.md`).
- **Relógio (informado pelo autor):** servidor 19:30:22 UTC contra PC 19:34:05 UTC: o PC está adiantado cerca de 3 min 43 s; confirma a suspeita de 26/11. A sincronizar antes da campanha.
- **Métricas do banco (informado pelo autor):** lista obtida com `az monitor metrics list-definitions`; entre outras, `cpu_percent`, `memory_percent`, `active_connections`, `max_connections`, `tps`, `connections_failed` e `disk_iops_consumed_percentage`.
- **Decisões do autor:** níveis `low`, `medium` e `high`; as coletas devem ser **justas para as duas arquiteturas**, e o PC pode ser desconsiderado se limitar ou tornar as métricas vagas. Proposta registrada: usar o PC para os dois alvos, com calibração e limitação registrada, e só então avaliar uma máquina virtual.
- **Escrito, não testado:** `scripts/run-battery.ps1`, `scripts/cold-start.ps1` e as 6 métricas do banco em `scripts/export-azure-metrics.ps1`.
- **Pendências:** sincronizar o relógio; testar os scripts (testes curtos); calibrar; registrar as regras de escala efetivas; decidir repetições (3 ou 2) e o gerador; executar a campanha e o cold start.

## Registro de 27/11/2026 (noite) — testes curtos e calibração

- **Executado (informado pelo autor):** relógio sincronizado; `run-battery.ps1 -DryRun` (36 execuções); teste curto da campanha; teste curto do cold start; calibração de leitura em `low` e `medium` nos dois alvos. Resultados em `experiment-plan.md`.
- **Ajustes:** estimativa de tempo do `run-battery.ps1` (sobrecarga de 60 s para 10 s por execução, pois a real foi cerca de 1 s); pré-alocação de usuários virtuais do k6 (`taxa / 5`) após 3 e 4 iterações descartadas no `medium`; métrica `tps` do banco retirada da exportação (sem dados).
- **Pendências:** calibrar `high` (leitura e escrita); decidir repetições (3 ou 2); campanha principal; cold start de 5 rodadas; exportar de novo as métricas cerca de 10 minutos depois da campanha (o Azure Monitor atrasa 1 a 3 minutos); parar o banco ao fim de cada sessão.

## Registro de 27/11/2026 (madrugada de 28/11) — calibração do `high`

- **Executado (informado pelo autor):** `run-battery.ps1 -Levels high -Tests read,write -Repetitions 1 -Tag calibracao-high`. Resultados e hipóteses em `experiment-plan.md`: 0% de falhas; 77 a 433 descartadas; cauda alta na leitura do Container App; banco com CPU máxima de 78,2%; 176 conexões ativas (esperadas cerca de 35, não explicado).
- **Decisões do autor:** 3 repetições; campanha principal em 28/11 e cold start em 29/11.
- **Ajuste:** pré-alocação de usuários virtuais do k6 igual à taxa (mínimo 5). **Escrito, não testado:** `scripts/consolidar-resultados.ps1`.
- **Pendências:** conferir a série por minuto das conexões e do banco; campanha principal; cold start; consolidar; parar o banco ao fim de cada sessão.

## Registro de 28/11/2026 — conferência da calibração e início da campanha

- **Conferido (informado pelo autor):** `consolidar-resultados.ps1` funcionou (4 linhas, `consolidado-por-execucao.csv` e `consolidado-por-grupo.csv`); série por minuto de réplicas, instâncias, conexões e CPU do banco (detalhes em `experiment-plan.md`).
- **Ajuste:** `run-battery.ps1` ganhou `-IdleBetweenBlocksMinutes` (espera sem acesso antes de cada bloco repetição x teste). Escrito, não testado.
- **Pendência aberta:** as conexões no banco durante o Functions (110 a 176) superam o esperado; consultar o Application Insights depois da campanha.

## Registro de 28/11/2026 (tarde e noite) — campanha principal

- **Executado (informado pelo autor):** `run-battery.ps1 -Repetitions 3 -Tag campanha -IdleBetweenBlocksMinutes 8` (opção A, sem encadear o cold start), de 20:18:12Z a 22:55:55Z; 36 execuções, todas concluídas. Todas as etapas anteriores já estavam commitadas (último commit: o da campanha, `etapa10-campanha`). Relógio do PC alinhado com o servidor (desvio medido pelo script: 3 s).
- **Exportação das métricas:** uma primeira exportação no minuto do fim da campanha ficou sem as últimas execuções (atraso do Azure Monitor); refeita depois, com a janela de 20:15:12Z a 23:05:55Z (`metricas-final`). O trecho de datas do bloco de exportação foi **TESTADO**. `consolidar-resultados.ps1` rodou sobre a campanha.
- **Resultados:** em `experimental-results.md`. Pontos sem causa determinada: escrita `medium` no Container App (repetições 1 e 2: requisições de 30 e 60 s e falhas), escrita `high` no Functions (repetição 3: 16.600 descartadas), deslocamento de cerca de 110 ms em três execuções, e a CPU do banco de cerca de 90% em toda leitura `high`.

## Registro de 28 e 29/11/2026 — cold start, instâncias do Functions e sonda

- **Cold start (informado pelo autor):** `cold-start.ps1 -Rounds 5 -IdleMinutes 15 -Tag coldstart`. A rodada 2 falhou por completo (`status -1`, T-024) e foi refeita com `-Rounds 2 -StartRound 2` (01:27Z de 29/11); as linhas com falha ficaram no `rodadas.csv` e não entram nas estatísticas. 5 rodadas válidas: primeira requisição média de 23,8 s (Container App) e 2,0 s (Functions).
- **Instâncias do Functions:** a consulta ao Application Insights (`instancias-functions.csv`, 67 minutos com tráfego) mostrou 22 a 31 instâncias nas execuções `high` e 11 a 13 na escrita `medium`; a consulta por instância confirmou 31 simultâneas na escrita `high`, repetição 1. `az functionapp scale config show` informou `maximumInstanceCount` 5; `DB_POOL_MAX` 5. A divergência está registrada em T-025 e em `experimental-results.md`.
- **Sonda de escala (29/11/2026, 02:39Z):** uma execução extra de escrita `high` no Functions; 25 a 30 instâncias de novo; 0% de falhas, 57 descartadas, p95 de 37,2 ms.
- **Encaminhamento proposto (a confirmar pelo autor):** manter os resultados da campanha e registrar a escala acima do máximo como achado e limitação, sem repetir os testes; elevar o teto do Container App para repetir os níveis altos fica como trabalho futuro.
- **Pendências:** custo por dia e por medidor (Gerenciamento de Custos); parar o banco; revisar os ADR 016, 020, 022 e 023 e decidir 007, 011 e 012; exportar as evidências e decidir o momento de apagar o grupo de recursos; análise e escrita dos resultados para a entrega de 02/12/2026.

## Registro de 29/11/2026 — versões efetivas do ambiente

- **Executado (informado pelo autor):** `code --version`, `az version`, `$PSVersionTable`, consulta ao sistema operacional, `mvn dependency:tree` (filtrado) e `SELECT version();` no PostgreSQL local. Fecha as pendências de versões efetivas registradas nas Etapas 3 a 6 e a pendência do `az version` da Etapa 10.
- **Resultado:** VS Code 1.148.0 (x64); Azure CLI 2.93.0 (`azure-cli-core` 2.93.0, `azure-cli-telemetry` 1.1.0; extensões `containerapp` 1.3.0b6 e `application-insights` 1.2.3); PowerShell 5.1.19041.6456; Windows 10 Pro, build 19045; HikariCP 7.0.2; driver PostgreSQL 42.7.13; Testcontainers 2.0.5; Jackson (`tools.jackson.core:jackson-databind`) 3.1.5; Tomcat embutido (`tomcat-embed-core`) 11.0.24; PostgreSQL local 17.11 (Debian 17.11-1.pgdg13+2), a mesma versão menor do PostgreSQL do Azure (17.11). Fonte C48 em `tcc-notes.md`.
- **Escala efetiva do Container App (`az containerapp show --query properties.template.scale`, informado pelo autor):** `minReplicas` 0, `maxReplicas` 5, `rules` nulo (nenhuma regra personalizada; vale a regra de escala padrão da plataforma), `cooldownPeriod` 300 s, `pollingInterval` 30 s. Fecha a pendência do registro dos valores efetivos de escala. Fontes C49 e C50.
- **Observação:** a extensão `application-insights` do CLI aparece instalada; as consultas ao Application Insights do projeto continuam usando `az rest` (T-023).

## Registro de 30/11/2026 — custo registrado

- **Executado (informado pelo autor):** exportação do relatório do Gerenciamento de Custos (CSV por recurso e por medidor) do grupo `rg-library-tcc`. Um segundo arquivo enviado em seguida é idêntico ao primeiro.
- **Resultado:** total de R$ 32,32 (US$ 6,01), cerca de 3,0% do crédito de avaliação; banco 75,85%, registro de contêineres 17,51%, execuções do Functions 6,46%, armazenamento 0,18%, Log Analytics menos de 0,01%. **Sem lançamento do Container App.** O arquivo não informa período nem quantidades. Detalhes em `experimental-results.md`, seção 8, e fonte C51.
- **Correção de leitura:** o máximo de conexões do Container App em duas execuções da repetição 2 (171 e 137) pode refletir conexões de instâncias do Functions da execução anterior (30 s antes), hipótese não verificada; registrado nas notas das tabelas.
- **Pendências:** custo por dia e por medidor, com quantidades, e verificação da ausência de lançamento do Container App; parar o banco; revisar os ADR 016, 020, 022 e 023 e decidir 007, 011 e 012; exportar as evidências antes de apagar o grupo de recursos.
