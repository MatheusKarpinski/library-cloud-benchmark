# Resultados experimentais

Status: **MEDIDO** (campanha principal, cold start e sonda de escala, 28 e 29/11/2026). Os dados brutos estão em `results\azure\` (fora do Git: contêm o endereço das APIs e o identificador da assinatura). Cada valor abaixo foi calculado a partir de arquivos informados pelo autor: `execucoes.csv`, os 36 `.summary.json` do k6, as métricas exportadas do Azure Monitor (`metricas-final`), `rodadas.csv` (cold start) e `instancias-functions.csv` (Application Insights). Horários em UTC (o PC do autor está em UTC-3).

Nada aqui é recomendação de arquitetura. Onde a causa de um resultado **não foi determinada**, está escrito assim.

## 1. O que foi executado

| Item | Detalhe |
|---|---|
| Campanha principal | `run-battery.ps1 -Repetitions 3 -Tag campanha -IdleBetweenBlocksMinutes 8`; 36 execuções, de 20:18:12Z a 22:55:55Z de 28/11/2026 (cerca de 2 h 38 min) |
| Níveis (taxa de iterações por segundo) | low 20 por 2 min; medium 100 por 3 min; high 300 por 3 min; leitura e escrita; 3 repetições |
| Ordem e espera | alvos em sequência, nunca juntos; ordem alternada a cada repetição; dentro de cada bloco (repetição e teste), as execuções seguem low, medium, high, cada nível primeiro em um alvo e depois no outro; 8 min sem acesso antes de cada bloco; 30 s entre execuções do mesmo bloco |
| Estado inicial de cada execução | só a primeira execução de cada bloco parte de zero depois dos 8 min de espera; as seguintes partem com o que sobrou das anteriores. Pela métrica `Replicas`, o Container App tinha, nos 3 min antes de cada execução: 0 réplicas em todas as `low` (em leitura `low`, repetição 3, a série foi 5, 2 e 0: o Container App ainda estava voltando a zero), 2 a 5 em `medium` e 5 em `high`. Para o Functions o estado inicial não foi verificado (`InstanceCount` subnotifica, seção 6) |
| Gerador de carga | o PC do autor (Windows 10), para os dois alvos, pela internet doméstica; desvio de relógio medido pelo script: 3 s |
| Ambientes | Container App 1 vCPU e 2 GiB (0 a 5 réplicas; sem regra de escala personalizada, `cooldownPeriod` 300 s e `pollingInterval` 30 s); Function App Flex Consumption, instância de 2.048 MB, `maximumInstanceCount` 5, 0 instâncias sempre prontas; mesmo PostgreSQL (General Purpose D2ds_v5, 10.000 livros no início) |
| Cold start | `cold-start.ps1 -Rounds 5 -IdleMinutes 15 -Tag coldstart`; rodada 2 refeita (ver seção 5) |
| Sonda de escala | uma execução extra de escrita `high` no Functions, em 29/11/2026 (seção 6) |

## 2. Resultados do k6 (campanha, 36 execuções)

Todas as 36 execuções terminaram e gravaram o `.summary.json`. As que saíram com código 99 violaram só os limites informativos (descartadas diferentes de zero ou p95 acima de 1.000 ms); isso não é falha do teste. Valores em milissegundos, calculados pelo k6 na fase de carga; "média" é a média das 3 repetições.

### 2.1 Latência

| Teste | Nível | Alvo | Mediana (média das 3) | p95 média (mín–máx) | p99 (média) | Máximo (maior) |
|---|---|---|---|---|---|---|
| leitura | low (20/s) | Container App | 58,7 | 68,0 (29,4–144,8) | 80,8 | 677 |
| leitura | low (20/s) | Functions | 25,8 | 37,7 (35,6–40,9) | 58,6 | 385 |
| leitura | medium (100/s) | Container App | 19,1 | 28,9 (28,5–29,3) | 36,9 | 458 |
| leitura | medium (100/s) | Functions | 24,7 | 39,2 (37,0–42,2) | 66,2 | 2.312 |
| leitura | high (300/s) | Container App | 1.104,5 | 2.933,2 (1.148,7–3.882,0) | 12.331,7 | 60.001 |
| leitura | high (300/s) | Functions | 2.670,3 | 6.094,0 (5.839,8–6.378,2) | 10.087,2 | 16.606 |
| escrita | low (20/s) | Container App | 18,2 | 23,1 (22,6–23,5) | 48,6 | 938 |
| escrita | low (20/s) | Functions | 21,8 | 31,8 (27,3–40,5) | 64,8 | 536 |
| escrita | medium (100/s) | Container App | 17,0 | 22,1 (20,5–25,0) | 2.569,8 | 60.001 |
| escrita | medium (100/s) | Functions | 22,6 | 37,6 (33,6–45,0) | 59,2 | 2.084 |
| escrita | high (300/s) | Container App | 55,2 | 59,4 (20,9–135,4) | 259,6 | 5.737 |
| escrita | high (300/s) | Functions | 61,5 | 262,9 (63,2–577,0) | 1.754,7 | 60.013 |

### 2.2 Vazão, falhas, descartadas, escala e banco

| Teste | Nível | Alvo | Vazão média (req/s) | Falhas (média) | Descartadas média (mín–máx) | Réplicas / instâncias (Azure Monitor, máx.) | Instâncias do Functions (Application Insights) | CPU do banco, máx. | Conexões no banco, máx. |
|---|---|---|---|---|---|---|---|---|---|
| leitura | low (20/s) | Container App | 20,0 | 0,00% | 0 (0–0) | 3 | — | 12,5% | 14 |
| leitura | low (20/s) | Functions | 20,0 | 0,00% | 0 (0–0) | 1 | 1 | 8,3% | 15 |
| leitura | medium (100/s) | Container App | 100,0 | 0,00% | 0 (0–0) | 5 | — | 27,4% | 35 |
| leitura | medium (100/s) | Functions | 100,0 | 0,00% | 0 (0–0) | 1 | 4–5 | 26,6% | 40 |
| leitura | high (300/s) | Container App | 295,0 | 0,30% | 900 (97–2.024) | 5 | — | 91,1% | 171 |
| leitura | high (300/s) | Functions | 266,7 | 0,27% | 6.000 (4.726–6.882) | 1 | 22–27 | 90,9% | 161 |
| escrita | low (20/s) | Container App | 60,0 | 0,00% | 0 (0–0) | 5 | — | 5,2% | 27 |
| escrita | low (20/s) | Functions | 60,0 | 0,00% | 0 (0–0) | 1 | 1 | 6,1% | 28 |
| escrita | medium (100/s) | Container App | 259,8 | 0,19% | 2.318 (0–5.125) | 5 | — | 10,9% | 60 |
| escrita | medium (100/s) | Functions | 300,0 | 0,00% | 0 (0–0) | 1 | 11–13 | 9,2% | 66 |
| escrita | high (300/s) | Container App | 899,8 | 0,00% | 13 (0–40) | 5 | — | 20,4% | 137 |
| escrita | high (300/s) | Functions | 803,1 | 0,36% | 5.611 (51–16.600) | 2 | 25–31 | 19,9% | 188 |

Notas da tabela: As conexões do banco são compartilhadas: o máximo do Container App em leitura e escrita `high` da repetição 2 (171 e 137) pode incluir conexões de instâncias do Functions da execução anterior (30 s antes); hipótese **não verificada**; nas demais execuções do Container App o máximo foi de 48 a 71. "Réplicas / instâncias (Azure Monitor)" é o máximo de `Replicas` (Container App) e de `InstanceCount` (Functions) na janela de cada execução (±30 s). **Para o Functions, `InstanceCount` subnotificou** a escala (seção 6): a coluna do Application Insights é a que corresponde às conexões vistas no banco. CPU e conexões do banco são os máximos por minuto na janela de cada execução, o maior entre as 3 repetições.

Latência por repetição, vazão e descartadas de cada execução estão em `consolidado-por-execucao.csv`.

## 3. Leitura dos dados (observações; causas só quando há evidência)

1. **Níveis `low` e leitura `medium`:** 0% de falhas e 0 descartadas nos dois alvos. O Functions usou 1 instância em `low` e 4 a 5 na leitura `medium` (Application Insights); o Container App, de 2 a 5 réplicas. A mediana ficou entre cerca de 17 e 26 ms (fora o deslocamento do item 5), com o Container App um pouco menor em `medium` e na escrita.
2. **Leitura `high`:** a CPU do banco chegou a cerca de **90%** nas 6 execuções, nos dois alvos; houve falhas em média de 0,30% (Container App) e 0,27% (Functions). Neste nível o banco saturou, então a latência medida mistura o efeito do banco e o da plataforma: **não** atribuir a diferença só à arquitetura. Descartadas (por repetição): Container App 97, 578 e 2.024; Functions 4.726, 6.882 e 6.392. A vazão efetiva ficou em 289 a 300 req/s no Container App e 262 a 274 req/s no Functions.
3. **Escrita `high`:** a CPU do banco ficou em cerca de 20%. Container App: 40, 0 e 0 descartadas. Functions: 51, 181 e **16.600** descartadas (a repetição 3 chegou a 613 req/s, 1,08% de falhas e máximo de 60 s; **causa não determinada**).
4. **Escrita `medium` no Container App, repetições 1 e 2:** 0,29% e 0,27% de falhas, 1.830 e 5.125 descartadas, requisições com até 30 s e 60 s, com o banco folgado (CPU cerca de 9%) e 5 réplicas. A repetição 3 saiu sem falhas e sem descartadas. **Causa não determinada**: nas três repetições a métrica `Replicas` mostrava 5 réplicas nos 3 minutos anteriores (estado herdado da execução `low` e da `medium` do outro alvo no mesmo bloco), então não foi uma subida de réplicas a partir de zero.
5. **Deslocamento de cerca de 110 ms na latência inteira** em três execuções: leitura `low` no Container App (repetição 3, mediana 135,4 ms), escrita `high` no Functions (repetição 2, mediana 137,0 ms) e escrita `high` no Container App (repetição 2, mediana 131,2 ms). As duas últimas foram consecutivas (21:53:41Z a 22:00:15Z). Atinge os dois alvos em horários diferentes; **não determinado**; hipótese não testada: variação na rede ou no PC do gerador (que não foram medidos).
6. **Contagem de livros:** começou em 10.000 e terminou em 10.324. A diferença apareceu só nas 3 execuções com falhas ou timeouts: escrita `medium` no Container App (+84 e +27) e escrita `high` no Functions, repetição 3 (+213). Ciclos de escrita (criar, atualizar, apagar) interrompidos deixam livros no banco. As demais 15 execuções de escrita mantiveram a contagem. O banco **não** foi reposto entre as execuções.
7. **Variação entre repetições:** é grande em vários grupos (por exemplo, p95 do Container App em leitura `high`: 1.149 a 3.882 ms). Com 3 repetições não há base para testes estatísticos; apresentar faixas, não só médias.

## 4. Escala observada

- **Container App:** `Replicas` chegou a 5 (o máximo configurado) a partir do nível `medium`, e também na escrita `low`; voltou a zero nas esperas entre blocos (série por minuto em `metricas-final`).
- **Functions:** o Application Insights registrou de **22 a 31 instâncias distintas** nas 6 execuções `high` e de 11 a 13 na escrita `medium`, apesar de `maximumInstanceCount` 5 (seção 6).

## 5. Cold start (5 rodadas válidas)

Cada rodada: 15 min sem acesso aos dois serviços, então 3 requisições seguidas a cada um (`GET /api/books?size=1`), a ordem alternando entre rodadas. Em todas as rodadas válidas, as métricas indicavam 0 réplicas e 0 instâncias nos 6 minutos anteriores.

| Rodada | Container App, 1ª requisição (ms) | Functions, 1ª requisição (ms) |
|---|---|---|
| 1 | 21.607 | 2.047 |
| 2 (refeita) | 23.091 | 2.009 |
| 3 | 27.986 | 2.026 |
| 4 | 21.082 | 1.913 |
| 5 | 25.298 | 2.112 |
| **Média** | **23.813** | **2.021** |
| Mediana | 23.091 | 2.026 |
| Mínimo e máximo | 21.082 e 27.986 | 1.913 e 2.112 |

Requisições seguintes (aquecidas, 10 por serviço): Container App 35 a 41 ms (média 37,7); Functions 40 a 49 ms (média 43,4). Todas com status 200.

- **Rodada 2 original (23:59Z de 28/11):** as 6 requisições deram `status -1` (sem resposta HTTP): as 3 do Functions em 31 ms, 1 ms e 1 ms, as 3 do Container App em 32 s, 21 s e 21 s; a consulta de métricas respondeu `n/d`: falha **local** no PC; a causa **não foi determinada** (T-024). A rodada foi refeita em 29/11 (01:27Z) e as linhas com falha **não** entram nas estatísticas; permanecem em `rodadas.csv`.
- **Limitações:** a primeira requisição inclui a conexão com o banco (igual nos dois) e o handshake TLS a partir do PC; 5 rodadas; um único caminho de requisição; as requisições do Container App e do Functions de uma mesma rodada ocorrem em sequência, e não ao mesmo tempo.

## 6. Escala do Functions acima do máximo configurado

- **Configuração efetiva** (`az functionapp scale config show`, 29/11/2026): `maximumInstanceCount` 5, `instanceMemoryMB` 2048, `alwaysReady` vazio.
- **Application Insights** (consulta em `requests`, `dcount(cloud_RoleInstance)` por minuto): escrita `high`, repetição 1 (21:02:01Z a 21:05:03Z): **31 instâncias**, 30 delas com a primeira requisição até 4 s depois do começo da carga e uma 17 s depois; 5 pararam de atender entre 21:04:23Z e 21:04:49Z e as outras 26 atenderam até 21:04:58Z ou depois (a execução terminou às 21:05:03Z); cada uma atendeu entre 694 e 11.267 requisições; a soma, 161.383, é igual ao total de requisições da execução.
- **Banco:** com `DB_POOL_MAX=5` por instância, 31 instâncias correspondem a 155 conexões; o banco registrou 130 a 188 nessas execuções. A métrica `InstanceCount` do Azure Monitor mostrou 1 a 2 instâncias: **subnotificou** e não deve ser usada para contar instâncias.
- **Sonda de repetição** (29/11/2026, 02:39Z, escrita `high`, Functions, mesma configuração): 53.943 iterações, 161.829 requisições, 0% de falhas, 57 descartadas, 355 VUs; mediana 22,8 ms, p90 29,8, p95 37,2, p99 112,0, máximo 2.198,9 ms; livros antes e depois 10.324; Application Insights: 30, 26, 25 e 25 instâncias nos 4 minutos da carga. **Reproduziu** a escala acima de 5.
- **Interpretação:** a documentação da Microsoft descreve o máximo de instâncias como o teto de escala do app (C47), mas o experimento observou 25 a 31 instâncias com o valor 5 configurado. **Causa não determinada**; não afirmar defeito da plataforma sem mais evidência. Consequência para a comparação: nos testes de escrita `medium` e `high` e na leitura `high`, o Functions **não** teve a mesma capacidade máxima do Container App (teto de 5 réplicas). Os níveis `low` e a leitura `medium` ficaram dentro de 5 instâncias nos dois alvos.
- A sonda teve p95 de 37 ms, contra 63, 148 e 577 ms nas três repetições da campanha com o mesmo teste e número parecido de instâncias: a variação entre execuções do Functions em escrita `high` é grande e **sem causa determinada**.

## 7. Limitações

- Gerador de carga único, no PC do autor, pela internet; CPU e rede do PC **não medidas**; limite de 1.000 VUs atingido em uma execução (escrita `high`, Functions, repetição 3).
- 3 repetições por grupo; sem análise estatística; execuções de um mesmo grupo em horários diferentes (a ordem alternou, mas o efeito do horário não foi isolado).
- Banco compartilhado e saturado em leitura `high` (CPU cerca de 90%): resultados desse nível refletem também o banco.
- Capacidade máxima diferente entre os alvos nos níveis altos (seção 6).
- O banco não foi reposto entre execuções (10.000 a 10.324 livros).
- Custo por arquitetura **não comparável**: o relatório não traz lançamento do Container App, agrega todas as atividades e não informa quantidades (seção 8).

## 8. Custo registrado (relatório exportado em 30/11/2026)

O relatório do Gerenciamento de Custos, exportado em 30/11/2026 para o grupo de recursos `rg-library-tcc`, traz o custo por recurso e por medidor, em reais e em dólares. O arquivo **não informa o intervalo de datas nem as quantidades consumidas**.

| Recurso | Medidor principal | Custo (R$) | Participação (%) |
|---|---|---|---|
| PostgreSQL Flexible Server | Computação General Purpose (vCore) | 24,51 | 75,85 |
| Azure Container Registry | Camada Basic | 5,66 | 17,51 |
| Azure Functions (Flex Consumption) | Execuções sob demanda | 2,09 | 6,46 |
| Conta de armazenamento | Operações de armazenamento | 0,06 | 0,18 |
| Log Analytics | Ingestão de dados | < 0,01 | < 0,01 |
| Azure Container Apps | Sem lançamento no relatório | — | — |
| **Total** | | **32,32** (US$ 6,01) | **100,00** |

- O total corresponde a cerca de 3,0% do crédito de avaliação (R$ 1.075,17). O medidor de tempo de execução do Functions aparece com custo zero.
- **Não há lançamento do Azure Container Apps** nem do seu ambiente. A documentação de cobrança do serviço prevê, no plano de consumo, franquias mensais gratuitas e ausência de cobrança com zero réplicas (C31), mas a razão da ausência neste caso **não foi verificada**.
- O valor reúne todas as atividades (testes de fumaça, calibração, campanha, cold start e sonda), sem separação por cenário, e não há quantidades por medidor: o custo por cenário ou por mil requisições **não pôde ser calculado**.
- O banco, componente de maior peso, é compartilhado e não diferencia as plataformas. Em consequência, **o custo por arquitetura não pôde ser comparado** com estes dados.

## 9. Pendências

- Custo por dia e por medidor, com quantidades, e verificação da ausência de lançamento do Container App no relatório.
- Exportar as evidências antes de apagar o grupo de recursos.
