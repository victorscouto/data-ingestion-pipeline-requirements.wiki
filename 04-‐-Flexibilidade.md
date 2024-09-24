Perguntas para Entender os Requisitos de Ingestão de Dados

Sobre os Dados:
* Fontes: Quais são as fontes dos dados (bancos de dados, APIs, arquivos)?
* Formatos: Quais os formatos atuais dos dados (CSV, JSON, XML)?
* Volume: Qual o volume de dados esperado por dia/semana/mês?
* Velocidade: Qual a velocidade de geração dos dados (batch, streaming)?
* Esquema: Existe um esquema definido para os dados? Se sim, ele é estático ou dinâmico?
* Qualidade: Quais os requisitos de qualidade dos dados (completude, consistência, acurácia)?

Sobre a Transformação:
* Limpeza: Quais os tipos de limpeza de dados são necessários (remoção de duplicados, tratamento de nulos, conversão de tipos)?
* Enriquecimento: É necessário enriquecer os dados com informações externas?
* Transformações: Quais as transformações complexas são necessárias (agregações, joins, cálculos)?

Sobre a Saída:
* Formato: O formato Parquet já está definido? Há alguma preferência de compressão?
* Esquema: Qual o esquema final do arquivo Parquet? Ele é compatível com as ferramentas de análise?
* Partição: É necessário particionar os arquivos Parquet por alguma dimensão (data, categoria)?
* Metadados: Quais metadados adicionais devem ser incluídos no arquivo Parquet?

Sobre a Infraestrutura:
* Ambiente: Em qual ambiente a pipeline será executada (cloud, on-premises)?
* Ferramentas: Quais ferramentas estão disponíveis (Spark, Airflow, etc.)?
* Armazenamento: Onde os dados serão armazenados (S3, Blob Storage)?

Sobre a Flexibilidade:
* Novos Formatos: A pipeline precisa suportar novos formatos de dados no futuro?
* Esquemas: Os esquemas dos dados podem mudar com frequência?
* Fontes: Novas fontes de dados podem ser adicionadas à pipeline?

Considerações Adicionais:
* Governança: Existem políticas de governança de dados a serem seguidas?
* Monitoramento: Como a qualidade da pipeline e dos dados será monitorada?
* Logs: Quais logs serão gerados para rastrear a execução da pipeline?

Lembre-se: A flexibilidade é fundamental. Utilize ferramentas e linguagens que permitam lidar com diferentes formatos e esquemas de dados.

Exemplos de Ferramentas:
* Spark: Para processamento distribuído de grandes volumes de dados.
* Airflow: Para orquestração de workflows.
* Schema Registry: Para gerenciar a evolução de esquemas.

Com base nessas informações, você poderá:
* Escolher as ferramentas adequadas.
* Definir a arquitetura da pipeline.
* Desenvolver código reutilizável e escalável.
