# Notas técnicas para a redação do TCC

Estas notas **não** são texto final. Cada item indica o tipo de afirmação. Acessos em 11/10/2026.
Revisar as fontes diretamente antes de citar; as páginas da Microsoft mudam com frequência.

## A. Hospedagem do Azure Functions

| # | Afirmação | Tipo | Fonte |
|---|---|---|---|
| A1 | O Azure Functions suporta apenas a versão 4.x do runtime; as 2.x e 3.x não são mais suportadas | [DOC] | Microsoft Learn — Azure Functions runtime versions (https://learn.microsoft.com/azure/azure-functions/functions-versions) |
| A2 | Java 21 é GA no Functions e é a última versão Java aceita no plano Linux Consumption | [DOC] | idem; Supported languages (https://learn.microsoft.com/azure/azure-functions/supported-languages) |
| A3 | A hospedagem Linux no plano Consumption será retirada após 30/09/2028; orientação de migrar para Flex Consumption | [DOC] | Supported languages (conteúdo localizado em página espelho da documentação; reconferir na versão em inglês antes de citar) |
| A4 | Flex Consumption é o plano serverless recomendado; tem escala a zero e permite instâncias "sempre prontas" para reduzir cold start | [DOC] | https://learn.microsoft.com/azure/azure-functions/flex-consumption-plan |
| A5 | No Flex, cobra-se tempo de execução das instâncias; com instâncias sempre prontas há também cobrança de linha de base (GB-segundos) | [DOC] | https://learn.microsoft.com/azure/azure-functions/functions-consumption-costs |
| A6 | Existem métricas do Azure Monitor ligadas à cobrança de instâncias sempre prontas | [DOC] | idem |

## B. Container Apps

| # | Afirmação | Tipo | Fonte |
|---|---|---|---|
| B1 | A escala horizontal é regida por regras declarativas; há regra HTTP baseada em requisições simultâneas por réplica | [DOC] | https://learn.microsoft.com/azure/container-apps/scale-app |
| B2 | O número mínimo de réplicas por revisão tem padrão 0 (escala a zero) | [DOC] | idem |

## C. Ferramentas de build e teste

| # | Afirmação | Tipo | Fonte |
|---|---|---|---|
| C1 | A página oficial de download do Maven indicava a série 3.9 como estável recomendada (a versão exata varia entre as capturas consultadas: 3.9.9 a 3.9.11); a série 4.x aparecia como prévia | [DOC] | https://maven.apache.org/download.cgi |
| C2 | JUnit 5.13.1, AssertJ 3.27.3 e maven-compiler-plugin 3.14.0 apareciam em arquivos de projetos públicos; maven-surefire-plugin 3.5.3 foi escolhido sem conferência individual | [DECISÃO] | arquivos públicos de dependências (Maven Central/GitHub); revisar versões ao rodar o build |

## C2. Spring Boot, PostgreSQL (Etapa 3)

| # | Afirmação | Tipo | Fonte |
|---|---|---|---|
| C3 | O Spring Boot dá suporte OSS a cada versão menor por pelo menos 12 meses e lança versões a cada seis meses | [DOC] | https://github.com/spring-projects/spring-boot/wiki/Supported-Versions |
| C4 | Em 10/06/2026 foi lançado o Spring Boot 4.1.0; o 4.1.1 saiu em 20/08/2026 | [DOC] | https://spring.io/blog/2026/06/10/spring-boot-4/ · https://spring.io/blog/2026/08/20/spring-boot-4-1-1-available-now/ |
| C5 | O OSS do Spring Boot 3.5 encerrou em 30/06/2026; o 4.0 encerra em 31/12/2026 | [DOC secundária] | artigo de terceiros (issoh.co.jp); **reconferir na página oficial de versões suportadas antes de citar** |
| C6 | No Spring Boot 4, `spring-boot-starter-web` foi renomeado para `spring-boot-starter-webmvc`, que inclui Tomcat e Jackson | [DOC] | Maven Central (descrição e dependências dos dois starters) |
| C7 | O serviço gerenciado de PostgreSQL do Azure suporta, entre outras, as versões 17 e 18 | [DOC] | https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-supported-versions |
| C8 | A linha 3.x do springdoc-openapi é a voltada ao Spring Boot 4 (compatibilidade explícita verificada até o 4.0.x) | [DOC secundária] | notas de versão no GitHub do projeto |

## C3. Testcontainers e Docker (Etapa 4)

| # | Afirmação | Tipo | Fonte |
|---|---|---|---|
| C9 | O Docker Engine 29 passou a exigir API mínima 1.44; clientes antigos do Testcontainers falham com "client version ... is too old" | [DOC secundária] | Notas de versão do Docker 29 (citadas em fóruns e relatos de terceiros); **conferir em https://docs.docker.com/engine/release-notes/29/** |
| C10 | O Testcontainers 2.0 (e o 2.0.2 em especial) é a linha compatível com Docker 29; o Spring Boot 4.0 traz o Testcontainers 2.0.2 por padrão | [DOC secundária] | Relatos de terceiros e atas de projeto; **reconferir nas notas de versão do Testcontainers e do Spring Boot** |
| C11 | No Testcontainers 2.x os módulos têm prefixo `testcontainers-` e as classes ficam em pacotes por módulo (`org.testcontainers.postgresql.PostgreSQLContainer`, não genérica); o suporte a JUnit 4 foi removido | [DOC secundária] | Notas da versão 2.0.0 do Testcontainers (GitHub) |

## C4. Azure Functions — adaptador Java (Etapa 5; acessos em 14/11/2026)

| # | Afirmação | Tipo | Fonte |
|---|---|---|---|
| C12 | `azure-functions-java-library` 3.2.4 consta no Maven Central com data de 07/03/2026; existe também a 3.3.0 (29/04/2026), **não avaliada** neste projeto | [DOC secundária] | https://mvnrepository.com/artifact/com.microsoft.azure.functions/azure-functions-java-library — **reconferir no próprio Maven Central antes de citar** |
| C13 | `azure-functions-maven-plugin` 1.40.0 consta como a versão mais recente listada, com data de 06/11/2025 | [DOC secundária] | https://mvnrepository.com/artifact/com.microsoft.azure/azure-functions-maven-plugin — **reconferir no Maven Central** |
| C14 | Azure Functions Core Tools 4.16.0 é a versão instalada na máquina do autor | informado pelo autor | — (a versão mais recente disponível **não foi consultada**) |
| C15 | O guia de Java do Functions lista o Java 21 para o runtime 4.x, mas as capturas consultadas divergem: uma lista o Java 21 para Windows e Linux; outra o descreve como *preview* no Linux. O mesmo guia diz que o Java do `pom.xml` deve corresponder ao Java usado no desenvolvimento e nos testes locais, e que `JAVA_HOME` deve apontar para o JDK usado na compilação | [DOC secundária / divergente] | https://learn.microsoft.com/azure/azure-functions/functions-reference-java — **reconferir na versão em inglês antes de citar** |
| C16 | Em projetos Java, o plugin monta `target/azure-functions/<app>` com `host.json`, uma pasta com `function.json` por função, o JAR e `lib/`; as dependências do `pom.xml` são empacotadas pelo `package` | [DOC] | idem |
| C17 | O guia afirma que é necessário configurar uma conta de armazenamento em `local.settings.json` para executar localmente gatilhos de Blob, Fila e Tabela (as funções deste projeto usam apenas gatilhos HTTP) | [DOC] | idem |

## C5. Imagem Docker da API em container (Etapa 6; acessos em 15/11/2026)

| # | Afirmação | Tipo | Fonte |
|---|---|---|---|
| C18 | A imagem oficial `eclipse-temurin` publica a tag `21-jre-noble` (JRE 21 sobre Ubuntu 24.04), para linux/amd64, com cerca de 95 MB comprimidos na listagem consultada (patch 21.0.10_7 na captura) | [DOC secundária] captura da listagem de tags do Docker Hub | https://hub.docker.com/_/eclipse-temurin/tags — **reconferir antes de citar** (tamanho e patch mudam) |
| C19 | A documentação das imagens oficiais lista variantes JRE do Java 21 (`alpine`, `jammy`, `ubi9-minimal` em captura antiga, sem `noble`); as listas mudam com o tempo, por isso a tag e o *digest* efetivos devem ser registrados após cada build | [DOC secundária] | https://github.com/docker-library/docs/blob/master/eclipse-temurin/README.md |
| C20 | Comportamento padrão da JVM sob limite de memória de contêiner (`MaxRAMPercentage`) e efeito de `-XX:MaxRAMPercentage=75.0` | **NÃO CONSULTADO** | Reconferir na documentação do JDK antes de citar; a validação local (Etapa 6, passo 7) mostra o `MaxHeapSize` efetivo |
| C21 | A imagem `maven:3.9-eclipse-temurin-21` para o estágio de build | [NÃO VERIFICADO] a tag aparece em exemplos públicos de Dockerfile Java (ex.: https://oneuptime.com/blog/post/2026-02-08-how-to-speed-up-docker-build-for-javamaven-projects/view); o `docker build` do autor a confirmou em 15/11/2026 | — |

## C6. Testes de carga com k6 (Etapa 7; acessos em 15/11/2026)

| # | Afirmação | Tipo | Fonte |
|---|---|---|---|
| C22 | O k6 está na linha 2.x: a v2.0.0 foi publicada em 11/05/2026 e a v2.3.0 era a versão estável mais recente em 28/09/2026 | [DOC secundária] | https://qaskills.sh/blog/k6-2-migration-guide-breaking-changes e https://github.com/grafana/k6/releases — **reconferir com `k6 version` na máquina usada** |
| C23 | A v2.0 removeu, entre outros, `--no-summary`, `--summary-mode=legacy` e o executor `externally-controlled`; o projeto usa os executores `constant-arrival-rate` e `ramping-arrival-rate` e `handleSummary`, não afetados pelas remoções listadas | [DOC] | https://grafana.com/docs/k6/latest/release-notes/v2.0.0.md |
| C24 | Instalação no Windows: `winget install k6 --source winget` ou instalador MSI oficial (`https://dl.k6.io/msi/k6-latest-amd64.msi`); a documentação também oferece imagem Docker `grafana/k6` | [DOC] | https://grafana.com/docs/k6/latest/set-up/install-k6.md |
| C25 | `handleSummary(data)` recebe o objeto com as métricas agregadas e pode gravar arquivos; os exemplos da documentação acessam valores como `data.metrics.<nome>.values.<estatística>`; a opção `summaryTrendStats` altera as estatísticas disponíveis | [DOC] | https://grafana.com/docs/k6/latest/results-output/end-of-test/custom-summary/ — **a estrutura exata na versão instalada deve ser conferida no arquivo `.summary.json` gravado** |
| C26 | Limites (*thresholds*) violados fazem o k6 terminar com código de saída 99 | [DOC secundária] | https://www.issoh.co.jp/md/tech/7581 — **reconferir na documentação oficial de thresholds (não consultada)** |
| C27 | Justificativa do modelo aberto (taxa de chegada) em relação ao modelo fechado (usuários virtuais fixos) | **NÃO CONSULTADO** | Citar a documentação do k6 sobre modelos de carga antes de usar a justificativa no texto do TCC |
| C28 | Versão do k6 instalada com `winget` em 20/11/2026: v2.4.0 (commit dd9395906d, go1.26.11, windows/amd64); a v2.4.0 é mais recente que a v2.3.0 citada em C22 | Observado na execução (autor) | Saída de `winget install k6` e de `k6 version`, informadas pelo autor em 20/11/2026 |
| C29 | A contagem (`count`) das métricas de latência só estava no objeto do `handleSummary` depois de incluir `count` em `summaryTrendStats`; sem ela, o resumo contou 163 requisições em vez de 150 | Observado na execução (autor) | Execuções `20261120-180243` e `20261120-181002`; a documentação de `summaryTrendStats` **NÃO CONSULTADA**: conferir antes de citar |
| C30 | No k6 v2.4.0, exceção no `setup` terminou a execução com código de saída 107 e o `handleSummary` foi chamado mesmo assim, com métricas vazias | Observado na execução (autor) | Execução `20261120-183138`; documentação **NÃO CONSULTADA**. O código 99 (C26) não foi exercitado |
| C31 | Container Apps, plano Consumption: cobrança por vCPU-segundo, GiB-segundo e requisições; gratuitos por assinatura e por mês: 180.000 vCPU-s, 360.000 GiB-s e 2 milhões de requisições; sem cobrança de recursos com zero réplicas; réplicas ociosas com mínimo > 0 pagam a taxa reduzida; só requisições vindas de fora do ambiente contam; sondas de saúde não contam | [DOC] (trechos obtidos por busca; página não aberta por inteiro) | https://learn.microsoft.com/azure/container-apps/billing · https://azure.microsoft.com/pricing/details/container-apps/ |
| C32 | Functions Flex Consumption: tamanhos de instância 512 MB (0,25 CPU), 2.048 MB (1 CPU, padrão) e 4.096 MB (2 CPU); instâncias "sempre prontas" (padrão 0); cobrança sob demanda (GB-s e execuções, com franquia mensal) e sempre pronta (base ociosa + execução + execuções, sem franquia); período mínimo faturável de 1.000 ms, arredondado a 100 ms. Os valores de exemplo da página de custos são de preço de *preview* e **não** são usados | [DOC] (trechos obtidos por busca; página não aberta por inteiro) | https://learn.microsoft.com/azure/azure-functions/flex-consumption-plan · https://learn.microsoft.com/azure/azure-functions/functions-consumption-costs |
| C33 | PostgreSQL servidor flexível: camadas Burstable, General Purpose e Memory Optimized; Burstable (modelo de créditos de CPU) não é recomendada para produção e, com CPU perto do limite por muito tempo, o servidor pode ficar inacessível; B1ms = 1 vCore e 2 GiB; armazenamento a partir de 32 GiB; retenção de backup de 7 a 35 dias; estimativa pela calculadora (Databases > Azure Database for PostgreSQL) | [DOC] (trechos obtidos por busca) | https://learn.microsoft.com/azure/postgresql/flexible-server/concepts-compute |
| C34 | Azure Monitor: ingestão de métricas de plataforma gratuita; logs cobrados por GB, com os primeiros 5 GB por mês por conta de cobrança gratuitos; consulta a logs Analytics gratuita; retenção de 31 dias incluída (90 dias para Application Insights baseado em workspace); métricas de plataforma retidas por 90 dias. Os valores em dinheiro **não** foram obtidos | [DOC] (trechos obtidos por busca) | https://azure.microsoft.com/pricing/details/monitor/ |
| C35 | Azure for Students: US$ 100 em créditos para uso em 12 meses, sem cartão na inscrição; ao esgotar os créditos a assinatura é desabilitada; renovação por nova inscrição, limitada a uma assinatura por cliente elegível; assinaturas excluídas não são recuperáveis (relatos da comunidade, **não** documentação oficial) | [DOC] (termos da oferta) · [DOC secundária] (relatos) | https://azure.microsoft.com/pricing/offers/ms-azr-0170p/ |
| C36 | Métricas do Azure Monitor para Container Apps (Replicas, Requests, UsageNanoCores, WorkingSetBytes, RestartCount, RxBytes, TxBytes, métricas Java) e para Functions Flex (instâncias, Always Ready Units, execuções sob demanda e sempre prontas, CpuPercentage); há trechos contraditórios sobre a métrica de memória no Functions. A lista efetiva depende do que o portal expuser (Etapa 8) | [DOC] (trechos obtidos por busca); lista efetiva observada em C42 | https://learn.microsoft.com/azure/azure-monitor/reference/supported-metrics/microsoft-app-containerapps-metrics · https://learn.microsoft.com/azure/azure-functions/monitor-functions-reference |
| C39 | Flex Consumption: `az functionapp list-flexconsumption-runtimes` mostrou Java 21 como padrão (fim de suporte em 01/09/2028) e também 25, 17, 11 e 8; Brazil South permitiu criar o app (Java 21, 2.048 MB, máximo de 5 instâncias) | Observado na execução (autor, 24/11/2026) | saída informada pelo autor |
| C40 | Criação do app Flex por `az functionapp create --flexconsumption-location ... --runtime java`, ajuste de instâncias por `az functionapp scale config set` e publicação por `az functionapp deployment source config-zip` | [DOC] (como criar e publicar no Flex); funcionou na execução | https://learn.microsoft.com/azure/azure-functions/flex-consumption-how-to |
| C41 | `az postgres flexible-server create` (camada, SKU, armazenamento, versão, backup e acesso público) e `firewall-rule create`; na versão do CLI do autor **não existe** `--high-availability` e `--server-name` é o servidor (T-015, T-016). Versão do CLI **não registrada** | [DOC] (parâmetros) · observado na execução | https://learn.microsoft.com/azure/postgresql/flexible-server/quickstart-create-server · https://learn.microsoft.com/cli/azure/postgres/flexible-server/firewall-rule |
| C42 | Métricas efetivas de plataforma: 31 no Container App (inclui `Replicas`, `Requests`, `UsageNanoCores`, `WorkingSetBytes`, `ResponseTime`, `CpuPercentage`, `MemoryPercentage` e 12 métricas `Jvm*`) e 9 no Function App Flex (inclui `InstanceCount`, `OnDemandFunctionExecutionCount`, `CpuPercentage`, `AverageMemoryWorkingSet` e `MemoryWorkingSet`) | Observado na execução (autor, 26/11/2026) | saída de `az monitor metrics list-definitions`; documentação sobre agregações e dimensões **NÃO CONSULTADA** |
| C43 | Métricas de plataforma do servidor PostgreSQL (lista obtida pelo autor em 27/11/2026): `cpu_percent`, `memory_percent`, `active_connections`, `max_connections`, `connections_failed`, `tps`, `iops`, `disk_iops_consumed_percentage`, `storage_percent`, `network_bytes_egress`, entre outras | Observado na execução (autor) | saída de `az monitor metrics list-definitions`; agregações e unidades **NÃO CONSULTADAS** |
| C37 | Pagamento conforme o uso do Azure: cobrança mensal em atraso; com cartão, a cobrança automática ocorre em até 10 dias após o fim do período; os orçamentos do Azure Cost Management são avisos (limite suave); o preço em reais exibido é referência (câmbio e IOF). O fechamento exato da fatura do autor **NÃO FOI VERIFICADO** | [DOC] (trechos obtidos por busca) | https://learn.microsoft.com/azure/cost-management-billing/understand/review-individual-bill · https://learn.microsoft.com/azure/cost-management-billing/understand/pay-bill |
| C38 | Azure Functions Flex Consumption disponível em Brazil South desde maio de 2025 (anúncio de disponibilidade geral de novas regiões). Um artigo antigo de suporte de terceiros diz o contrário; a confirmação final depende de `az functionapp list-flexconsumption-locations` na assinatura do autor | [DOC secundária] (Azure Updates e blog); **NÃO VERIFICADO** na assinatura | https://techcommunity.microsoft.com/blog/appsonazureblog/-/4414655 |
| C44 | Campanha de carga no Azure (28/11/2026): 36 execuções k6 nos dois alvos; níveis `low` e leitura `medium` sem falhas; leitura `high` com CPU do banco de cerca de 90% nos dois alvos; escrita `high` com 40/0/0 descartadas no Container App e 51/181/16.600 no Functions; escrita `medium` no Container App com falhas e requisições de 30 e 60 s em 2 de 3 repetições | Observado na execução (autor) | `execucoes.csv`, 36 `.summary.json`, `metricas-final` (tabelas em `experimental-results.md`) |
| C45 | Cold start (5 rodadas válidas, 15 min sem acesso): primeira requisição média de 23,8 s no Container App (21,1 a 28,0 s) e de 2,0 s no Functions (1,9 a 2,1 s); aquecidas, 37,7 ms e 43,4 ms | Observado na execução (autor) | `rodadas.csv`; rodada 2 original com `status -1` (T-024) excluída |
| C46 | Functions Flex com `maximumInstanceCount` 5 (`az functionapp scale config show`) chegou a 31 instâncias simultâneas (Application Insights, `dcount(cloud_RoleInstance)`; soma de requisições igual à do k6); `InstanceCount` do Azure Monitor mostrou 1 a 2; reproduzido na sonda de 29/11/2026 | Observado na execução (autor) | `instancias-functions.csv`, saída da consulta por instância, `sonda-escala\`; causa **não determinada** (T-025) |
| C47 | Documentação de escala orientada a eventos: um app só escala até o máximo permitido pelo plano e é possível definir um máximo menor para limitar a escala | [DOC] (trecho obtido por busca em 29/11/2026; a página completa **não** foi aberta; outros detalhes da página, como limites padrão por plano, **não** foram verificados) | https://learn.microsoft.com/azure/azure-functions/event-driven-scaling |
| C48 | Versões efetivas do ambiente (29/11/2026): VS Code 1.148.0; Azure CLI 2.93.0 (extensões `containerapp` 1.3.0b6 e `application-insights` 1.2.3); PowerShell 5.1.19041.6456; Windows 10 Pro build 19045; HikariCP 7.0.2; driver PostgreSQL 42.7.13; Testcontainers 2.0.5; Jackson 3.1.5; Tomcat embutido 11.0.24; PostgreSQL local 17.11 (Debian 17.11-1.pgdg13+2) | Observado na execução (autor) | Saídas de `code --version`, `az version`, `$PSVersionTable`, `mvn dependency:tree` e `SELECT version();` |
| C49 | Escala efetiva do Container App (29/11/2026): `minReplicas` 0, `maxReplicas` 5, `rules` nulo, `cooldownPeriod` 300 s, `pollingInterval` 30 s; o tempo observado para voltar a zero (cerca de 4 minutos ou mais, `observability.md`) é compatível com um período de resfriamento de 300 s (hipótese **não testada**); o limite de requisições simultâneas da regra de escala padrão **não** foi verificado | Observado na execução (autor) | Saída de `az containerapp show --query properties.template.scale` |
| C50 | Valores padrão documentados da escala do Container Apps: `cooldownPeriod` de 300 s e `pollingInterval` de 30 s | [DOC] (trechos obtidos por busca em 29/11/2026; as páginas completas **não** foram abertas) | https://learn.microsoft.com/azure/container-apps/scale-app |
| C51 | Custo registrado (30/11/2026): R$ 32,32 (US$ 6,01) no grupo de recursos; banco 75,85%, registro de contêineres 17,51%, execuções do Functions 6,46%, armazenamento 0,18%; sem lançamento do Container App; o relatório não informa período nem quantidades | Observado na execução (autor) | Relatório do Gerenciamento de Custos exportado em 30/11/2026 |

## D. Decisões de projeto (não são recomendações da literatura)

Java 21; Maven multi-módulo; JDBC puro; Spring Boot 4.1.1 no container; UUID gerado na aplicação; serviço único; paginação padrão 20/máx. 100; módulo `api-contract`; PostgreSQL 17; pool 5/1; OpenAPI manual; 503 para falha de persistência; testes de integração por etiqueta e perfil Maven; adaptador Functions com lógica HTTP sem dependência do runtime e rotas sem prefixo (ADR-020); Jackson 3 no Functions (ADR-021); imagem Docker multi-estágio com JRE Temurin 21 e `MaxRAMPercentage=75` (ADR-022); scripts de carga k6 com modelo de taxa de chegada e configuração por variáveis de ambiente (ADR-023). Ver ADRs.

## E. Hipóteses a testar (sem comprovação ainda)

- H1: o cold start do Java no Functions e a inicialização do Spring Boot no Container Apps contribuem de forma diferente para a latência da primeira requisição. *Parcialmente observada (C45): a primeira requisição levou cerca de 12 vezes mais no Container App; a contribuição de cada componente (imagem, JVM, Spring, conexão com o banco) **não** foi medida.*
- H2: o limite de conexões do PostgreSQL pode limitar a escala observada antes da plataforma. *Não observada: o máximo foi de 188 conexões, contra o limite de 859 (C44, C46); o que limitou a leitura `high` foi a CPU do banco (cerca de 90%).*
- H3: o tempo até uma falha de banco ser reportada ao cliente fica próximo de `DB_CONNECTION_TIMEOUT_MS` (5000 ms por padrão); não medido.

## F. Resultados medidos

**Medições de desempenho (28 e 29/11/2026, informadas pelo autor)** — [MEDIDO]: campanha de 36 execuções, cold start de 5 rodadas e uma sonda de escala; resultados, limitações e pontos sem causa determinada em `experimental-results.md` e fontes C44 a C47. Custo: ver C51 (por arquitetura, não comparável).

**Observações funcionais (Etapa 5, 14/11/2026, informado pelo autor)** — [MEDIDO como observação funcional, não de desempenho]:
- O Azure Functions local (Core Tools 4.16.0, runtime 4.1054.250.26428, JDK Oracle 21.0.9, Windows) executou a API Java 21 com Jackson 3.
- Em 42 cenários, as respostas do container e do Functions foram iguais em status e corpo; única diferença observada: `Content-Type` do 204 (`text/plain` no Functions; ausente no container), tratada como diferença inerente (T-010). Registros repetidos com o script ajustado: idênticos.
- O host do Functions entregou `GET /api/books/search` à função de `api/books/{id}`; a escolha passou ao código (T-008).

**Observações funcionais (Etapa 6, 15/11/2026, informado pelo autor)** — [MEDIDO como observação funcional, não de desempenho]:
- A imagem construída usa Temurin 21.0.13+9 (a listagem de tags consultada em C18 mostrava o patch 21.0.10; a tag é flutuante) e ocupa 444 MB em disco (120 MB de conteúdo no Docker Desktop).
- Respostas do contêiner iguais às do JAR nos 42 cenários do smoke.
- Início da aplicação em 1,3 s e 1,6 s (duas execuções, uma por registro; sem controle de carga) e `docker stop` em 0,5 s com *graceful shutdown*. Não são medições de desempenho: a metodologia exige repetições e controle de variáveis (Etapa 10).
- Digest da base `eclipse-temurin:21-jre-noble` consultado em 15/11/2026: `sha256:0d57a8e90c2bb844c5a8e1b2b71e11eff06dad7edcfd803cd21ed4ae203b2515`.

**Testes automatizados (Etapa 4, informado pelo autor em 12/11/2026)** — `mvn test` (57 testes) e `mvn test -Pintegration` (85 testes) passaram; contagem por módulo observada em 14/11/2026 (core 35, api-contract 11, infrastructure 22, adapter-container 17; soma 85); tempos não registrados. Com a Etapa 5: 104 testes (adapter-functions 19), 0 falhas, 0 erros, 0 ignorados.

**Observações funcionais (Etapa 3, 02/11/2026)** — [MEDIDO como observação funcional, não de desempenho]:
- A API em container responde 400, 404, 409 e 503 conforme o contrato; rota inexistente usa o formato do Spring (diferença entre adaptadores a considerar na comparação).
- Com o PostgreSQL parado, `/health` segue 200 e os endpoints de dados respondem 503; após religar o banco, a API se recupera sem reinício.
- Ver `testing.md` para a tabela completa.
