Perguntas focadas em Resiliência para Pipelines de Ingestão de Dados.

Tolerância a Falhas:
 * Quais os componentes da pipeline são considerados críticos e requerem maior redundância?
 * Como serão gerenciados os erros durante o processamento?
 * Qual o tempo máximo tolerável para recuperação de falhas?
 * Como será garantida a continuidade do processamento em caso de falhas de infraestrutura?

Reprocessamento de Dados:
 * Como será identificado quais dados precisam ser reprocessados após uma falha?
 * Qual o mecanismo de reprocessamento será utilizado (registro de offset, checkpoints)?
 * Como será evitado o reprocessamento duplicado de dados?
 * Qual o impacto do reprocessamento no desempenho da pipeline?

Escalabilidade:
 * A pipeline precisa ser capaz de escalar horizontalmente para lidar com picos de carga durante a recuperação de falhas?
 * Como será gerenciada a escalabilidade da pipeline em situações de alta demanda?

Testes de Resiliência:
 * Quais os tipos de testes serão realizados para avaliar a resiliência da pipeline (falhas simuladas, testes de carga)?
 * Com que frequência os testes de resiliência serão executados?

Monitoramento:
 * Como será monitorada a saúde da pipeline para detectar problemas antes que eles impactem a disponibilidade?
 * Quais as métricas de saúde serão utilizadas (latência, throughput, erros)?
 * Como serão configurados os alertas para notificar sobre problemas de resiliência?

Outras Questões:
 * Qual o nível de serviço (SLA) esperado para a disponibilidade da pipeline?
 * Como será gerenciada a evolução da pipeline ao longo do tempo em termos de resiliência?
Conceitos importantes a considerar:
 * Idempotência: Operações que podem ser executadas múltiplas vezes sem alterar o resultado final.
 * Exactly-Once Semantics: Garantia de que cada evento é processado exatamente uma vez.
 * At-Least-Once Semantics: Garantia de que cada evento é processado pelo menos uma vez, permitindo duplicatas.
 * Checkpoints: Pontos de salvamento do estado da pipeline para permitir a recuperação em caso de falha.

Exemplo de cenário de falha: Imagine que uma falha de rede interrompe a transferência de dados de uma fonte externa para a pipeline. A pipeline deve ser capaz de detectar essa falha, tentar reconectar-se à fonte de dados e, após a reconexão, reprocessar os dados que não foram transferidos corretamente.

Ao responder a essas perguntas, você estará no caminho certo para construir uma pipeline de dados resiliente, capaz de se recuperar de falhas e garantir a continuidade do processamento.
