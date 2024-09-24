Perguntas focadas em Confiabilidade para Pipelines de Ingestão de Dados.

Integridade dos Dados:
 * Quais os mecanismos de validação serão implementados para garantir a integridade dos dados durante a transferência e o processamento?
 * Como será garantida a consistência dos dados entre diferentes fontes?
 * Quais os procedimentos para detectar e corrigir dados corrompidos ou duplicados?

Tolerância a Falhas:
 * Quais os componentes da pipeline são mais críticos e requerem maior redundância?
 * Como serão gerenciados os erros durante o processamento?
 * Qual o tempo máximo tolerável para recuperação de falhas?
 * Como será garantida a continuidade do processamento em caso de falhas de infraestrutura?

Log e Monitoramento:
 * Quais os eventos serão logados para facilitar a depuração e a análise de problemas?
 * Como serão monitorados os indicadores de saúde da pipeline (latência, throughput, erros)?
 * Quais os alertas serão configurados para notificar sobre problemas de confiabilidade?

Testes:
 * Quais os tipos de testes serão realizados para garantir a confiabilidade da pipeline (unitários, de integração, de ponta a ponta)?
 * Como será medida a cobertura de testes?
 * Qual a frequência com que os testes serão executados?

Backup e Recuperação:
 * Qual a frequência com que os dados serão respaldados?
 * Como será garantida a integridade dos backups?
 * Qual o procedimento para restaurar os dados em caso de perda?

Segurança:
 * Quais as medidas de segurança serão implementadas para proteger os dados durante a transferência e o armazenamento?
 * Como será garantida a confidencialidade dos dados?
 * Como será gerenciado o acesso aos dados?

Outras Questões:
 * Qual o nível de serviço (SLA) esperado para a disponibilidade da pipeline?
 * Como será gerenciada a evolução da pipeline ao longo do tempo?

Lembre-se: A confiabilidade é um aspecto fundamental de qualquer pipeline de dados. Ao responder a essas perguntas, você poderá definir as melhores práticas para garantir que os dados sejam processados de forma precisa e consistente, mesmo em face de falhas e desafios inesperados.

Conceitos importantes a considerar:
 * Idempotência: Operações que podem ser executadas múltiplas vezes sem alterar o resultado final.
 * Exactly-Once Semantics: Garantia de que cada evento é processado exatamente uma vez.
 * At-Least-Once Semantics: Garantia de que cada evento é processado pelo menos uma vez, permitindo duplicatas.
Ao implementar esses conceitos e responder às perguntas acima, você estará no caminho certo para construir uma pipeline de dados confiável e robusta.
