# DVA-C02 — Domínio 1: Desenvolvimento com serviços da AWS (32%)

> Banco de 30 questões, em 3 blocos de 10. **Sem gabarito neste arquivo**: o gabarito fica em `answers.md`.

---

## Bloco A (questões 1–10)

### Q1
Uma aplicação usa uma função AWS Lambda com event source mapping para consumir mensagens de uma fila Amazon SQS standard. Algumas mensagens estão malformadas: a função falha, a mensagem volta para a fila e é reprocessada várias vezes até o fim do período de retenção, o que gera custo e ruído nos logs. O time quer isolar essas mensagens para análise depois de 5 tentativas. Qual solução atende ao requisito?

A) Configurar uma dead-letter queue (DLQ) nas configurações de invocação assíncrona da função Lambda.
B) Configurar um destino on-failure (Lambda destinations) apontando para outra fila SQS.
C) Configurar uma redrive policy na fila SQS de origem, apontando para uma DLQ com maxReceiveCount igual a 5.
D) Aumentar o período de retenção de mensagens da fila de origem para 14 dias.

### Q2
Uma aplicação grava o perfil do usuário em uma tabela Amazon DynamoDB e, logo em seguida, lê o mesmo item para exibir a confirmação na tela. Às vezes a leitura retorna a versão anterior do item. O desenvolvedor precisa garantir que a leitura sempre reflita a gravação mais recente. O que deve ser feito?

A) Usar GetItem com o parâmetro ConsistentRead definido como true.
B) Criar um global secondary index (GSI) e ler o item pelo índice.
C) Colocar um cluster Amazon DynamoDB Accelerator (DAX) na frente da tabela.
D) Ler o item a partir de uma réplica de global table em outra região.

### Q3
Uma aplicação de processamento em lote faz muitas chamadas à API do Amazon DynamoDB. Nos horários de pico, ela recebe erros esporádicos de throttling (ProvisionedThroughputExceededException). O time quer deixar a aplicação mais resiliente, seguindo as boas práticas da AWS. Qual abordagem deve ser usada?

A) Repetir a chamada imediatamente, em loop, até ela funcionar.
B) Mover a aplicação para outra região da AWS com mais capacidade.
C) Aumentar o timeout de conexão do cliente HTTP da aplicação.
D) Implementar retries com exponential backoff e jitter, por exemplo pela configuração de retry do AWS SDK.

### Q4
Quando um pedido é criado, o serviço de pedidos precisa notificar três serviços independentes: faturamento, estoque e e-mail. Cada serviço processa no próprio ritmo, e nenhuma mensagem pode ser perdida se um deles ficar indisponível por alguns minutos. A solução deve ser desacoplada e ter o menor esforço operacional. Qual arquitetura atende?

A) Uma única fila Amazon SQS standard, consultada (polling) pelos três serviços.
B) Um tópico Amazon SNS com uma fila Amazon SQS assinante para cada serviço (fan-out).
C) O serviço de pedidos chama as APIs dos três serviços de forma síncrona.
D) Uma fila Amazon SQS FIFO com três message group IDs, um para cada serviço.

### Q5
Uma função AWS Lambda abre uma conexão com o banco e cria um cliente do AWS SDK a cada invocação. Depois, ela faz um processamento pesado de CPU em um payload JSON grande. A duração média está alta e o custo está crescendo. Quais DUAS ações vão reduzir a duração das invocações? (Selecione DUAS.)

A) Mover a criação do cliente do SDK e da conexão com o banco para fora do handler, para reaproveitar o ambiente de execução.
B) Aumentar o timeout da função.
C) Configurar reserved concurrency na função.
D) Aumentar a memória configurada da função.
E) Mover os parâmetros de configuração para environment variables.

### Q6
Uma tabela Amazon DynamoDB em produção tem `orderId` como partition key. Surgiu um novo requisito: buscar pedidos de forma eficiente pelo e-mail do cliente. A tabela já tem milhões de itens. Qual é a solução mais eficiente?

A) Criar um local secondary index (LSI) com `email` como sort key.
B) Usar a operação Scan com uma FilterExpression em `email`.
C) Criar um global secondary index (GSI) com `email` como partition key.
D) Alterar a partition key da tabela existente para `email`.

### Q7
Uma função AWS Lambda processa registros de um Amazon Kinesis Data Stream. Um registro malformado faz a função falhar. O Lambda repete o lote inteiro, o shard para de avançar e a métrica IteratorAge cresce sem parar. Quais DUAS configurações isolam o registro problemático e mantêm o processamento andando? (Selecione DUAS.)

A) Aumentar o número de shards do stream.
B) Habilitar BisectBatchOnFunctionError no event source mapping.
C) Aumentar a memória da função Lambda.
D) Configurar uma redrive policy no Kinesis Data Stream.
E) Definir MaximumRetryAttempts e um destino on-failure (por exemplo, uma fila Amazon SQS) no event source mapping.

### Q8
Um catálogo de produtos no Amazon RDS é muito lido e atualizado poucas vezes por dia. A maioria dos produtos quase nunca é acessada, e a memória do cluster Amazon ElastiCache é limitada. O negócio aceita que um dado fique desatualizado por alguns minutos. Qual estratégia de cache é a mais adequada?

A) Lazy loading (cache-aside) com TTL.
B) Write-through para todos os produtos, sem TTL.
C) Write-through para todos os produtos, com TTL.
D) Cache local no diretório /tmp de cada função AWS Lambda.

### Q9
Um fluxo de aprovação de crédito tem várias etapas: validações automáticas, retries em caso de falha e uma aprovação manual de um analista, que pode levar até 7 dias. O time quer acompanhar visualmente cada execução. Qual solução atende?

A) Um workflow AWS Step Functions do tipo Express.
B) Funções AWS Lambda encadeadas, com uma espera (sleep) no código até a aprovação.
C) Uma fila Amazon SQS com delay queue configurada para 7 dias.
D) Um workflow AWS Step Functions do tipo Standard, com integração `.waitForTaskToken` na etapa de aprovação manual.

### Q10
Uma aplicação web precisa permitir que usuários enviem arquivos de até 2 GB direto do navegador para um bucket Amazon S3. Os arquivos não devem passar pelo backend, e nenhuma credencial de longo prazo pode ser exposta. Qual solução atende?

A) Liberar escrita pública no bucket com uma bucket policy.
B) O backend gera uma presigned URL do S3 para cada upload e devolve essa URL ao navegador.
C) Colocar access keys de um usuário IAM no código JavaScript da aplicação.
D) Fazer o upload por meio de um endpoint Amazon API Gateway integrado a uma função AWS Lambda que grava no S3.

---

## Bloco B (questões 11–20)

### Q11
Uma função AWS Lambda precisa ler dados de uma instância Amazon RDS que está em uma subnet privada. A mesma função também precisa chamar uma API de pagamentos pública na internet. Qual configuração atende aos dois requisitos?

A) Conectar a função a uma subnet pública com rota para um internet gateway.
B) Não conectar a função à VPC e tornar o endpoint do RDS público.
C) Conectar a função a subnets privadas cuja rota 0.0.0.0/0 aponte para um NAT gateway em uma subnet pública.
D) Conectar a função à VPC e criar um gateway VPC endpoint para a API de pagamentos.

### Q12
Uma tabela Amazon DynamoDB recebe eventos de IoT e usa `deviceType` como partition key. Esse atributo tem apenas 3 valores possíveis. Mesmo sem chegar à capacidade total provisionada, a tabela sofre throttling nas gravações. O que resolve o problema?

A) Redesenhar a chave para usar um atributo de alta cardinalidade como partition key, por exemplo `deviceId`.
B) Aumentar as write capacity units (WCU) provisionadas.
C) Criar um local secondary index (LSI).
D) Trocar as leituras para eventually consistent.

### Q13
O serviço de pedidos publica todos os eventos em um único tópico Amazon SNS. O serviço de logística assina o tópico com uma função AWS Lambda, mas só se interessa por eventos com o atributo `status = SHIPPED`. Hoje o filtro está no código, e a maioria das invocações é desperdiçada. Qual solução tem o menor esforço operacional?

A) Criar um tópico SNS para cada status e alterar o publicador.
B) Trocar o tópico SNS por uma fila Amazon SQS FIFO.
C) Manter o filtro no código e reduzir a memória da função.
D) Aplicar uma subscription filter policy na assinatura do serviço de logística.

### Q14
Uma função AWS Lambda consome uma fila Amazon SQS standard. O timeout da função é de 5 minutos, e o visibility timeout da fila é de 30 segundos. Alguns pagamentos estão sendo cobrados duas vezes. Quais DUAS ações o desenvolvedor deve tomar? (Selecione DUAS.)

A) Habilitar long polling na fila.
B) Configurar o visibility timeout da fila para no mínimo 6 vezes o timeout da função.
C) Tornar o processamento idempotente, por exemplo registrando o ID do pagamento com uma gravação condicional no Amazon DynamoDB.
D) Configurar a fila como delay queue de 15 minutos.
E) Reduzir o batch size do event source mapping para 1.

### Q15
Uma API no Amazon API Gateway chama uma função AWS Lambda em Java. Em picos repentinos de tráfego, os usuários percebem latências de vários segundos por causa dos cold starts. Quais DUAS ações reduzem esse problema? (Selecione DUAS.)

A) Configurar provisioned concurrency na função.
B) Configurar reserved concurrency na função.
C) Aumentar o timeout da função.
D) Mover as dependências para uma Lambda layer.
E) Habilitar o Lambda SnapStart.

### Q16
Uma aplicação guarda sessões de usuário no Amazon DynamoDB. Cada sessão deve ser removida automaticamente 24 horas depois de criada, sem consumir write capacity e com o mínimo de código. Qual solução atende?

A) Uma função AWS Lambda agendada que faz Scan na tabela e apaga os itens expirados.
B) Habilitar o Time to Live (TTL) do DynamoDB, com um atributo de expiração em formato epoch (segundos).
C) Configurar uma lifecycle policy do Amazon S3 para a tabela.
D) Usar o DynamoDB Streams para apagar os itens depois de 24 horas.

### Q17
Quando um objeto é criado em um bucket Amazon S3, vários consumidores precisam reagir, mas com filtros diferentes: um só quer objetos com prefixo `invoices/`, e outro só quer objetos maiores que 100 MB. Qual solução atende com o menor esforço?

A) Configurar S3 Event Notifications para um tópico Amazon SNS, filtrando por prefixo e sufixo.
B) Uma função AWS Lambda agendada que chama ListObjectsV2 a cada minuto.
C) Habilitar o envio de eventos do bucket para o Amazon EventBridge e criar regras com filtros por prefixo e por tamanho do objeto.
D) Habilitar data events do AWS CloudTrail e criar metric filters no Amazon CloudWatch.

### Q18
O upload de um vídeo no Amazon S3 deve disparar um processamento de transcodificação que leva até 40 minutos. O time quer uma solução serverless, sem gerenciar servidores. Qual opção atende?

A) Uma função AWS Lambda acionada pelo S3, com timeout configurado para 40 minutos.
B) Uma função AWS Lambda com a memória máxima, para terminar em menos tempo.
C) Uma fila Amazon SQS com delay de 40 minutos antes de acionar o Lambda.
D) Uma regra do Amazon EventBridge para o evento Object Created que executa uma task do Amazon ECS no AWS Fargate.

### Q19
Uma tabela Amazon DynamoDB guarda pedidos com partition key `customerId` e sort key `orderDate`, no formato ISO 8601. A aplicação precisa buscar todos os pedidos de um cliente em um intervalo de datas, da forma mais eficiente. Qual operação deve ser usada?

A) Query com uma KeyConditionExpression em `customerId` e `orderDate BETWEEN :inicio AND :fim`.
B) Scan com uma FilterExpression em `customerId` e `orderDate`.
C) GetItem para cada data do intervalo.
D) BatchGetItem com todas as combinações possíveis de chave.

### Q20
Uma aplicação gera eventos de clickstream em tempo real. A ordem dos eventos de cada usuário precisa ser mantida, várias aplicações precisam consumir os mesmos dados de forma independente, e deve ser possível reprocessar as últimas 24 horas. Qual serviço deve ser usado?

A) Amazon SQS standard.
B) Amazon Kinesis Data Streams.
C) Amazon SNS standard.
D) Amazon SQS FIFO.

---

## Bloco C (questões 21–30)

### Q21
Uma aplicação de e-commerce precisa, na mesma operação, criar um item de pedido e decrementar o estoque do produto no Amazon DynamoDB. As duas alterações devem acontecer juntas ou nenhuma deve acontecer, e a operação deve falhar se o estoque for menor que a quantidade pedida. Quais DUAS funcionalidades devem ser usadas? (Selecione DUAS.)

A) TransactWriteItems.
B) BatchWriteItem.
C) DynamoDB Streams.
D) Uma ConditionExpression na atualização do item de estoque.
E) Leituras eventually consistent.

### Q22
Um ranking de jogo guardado no Amazon DynamoDB recebe uma quantidade enorme de leituras repetidas e precisa de latência de microssegundos. O time quer o mínimo de mudança no código, que já usa a API do DynamoDB. Qual solução atende?

A) Amazon ElastiCache com lazy loading implementado na aplicação.
B) Criar um global secondary index (GSI).
C) Amazon DynamoDB Accelerator (DAX).
D) Aumentar as read capacity units (RCU) da tabela.

### Q23
Em uma conta, uma função AWS Lambda de processamento em lote tem picos que consomem toda a concorrência disponível na região. Durante esses picos, a função crítica de checkout sofre throttling. Qual ação resolve o problema com o menor esforço?

A) Configurar provisioned concurrency na função de lote.
B) Configurar reserved concurrency na função de lote, limitando o máximo de execuções simultâneas dela.
C) Aumentar o timeout da função de checkout.
D) Mudar a invocação da função de checkout para assíncrona.

### Q24
Um sistema bancário publica transações em uma fila Amazon SQS. As transações de um mesmo cliente precisam ser processadas em ordem, mas transações de clientes diferentes devem ser processadas em paralelo para ganhar vazão. Qual configuração atende?

A) Uma fila SQS standard, com envio em lote.
B) Uma fila SQS FIFO, com o mesmo MessageGroupId para todas as mensagens.
C) Uma fila SQS FIFO, com MessageDeduplicationId igual a `customerId`.
D) Uma fila SQS FIFO, com MessageGroupId igual a `customerId`.

### Q25
Uma função AWS Lambda é invocada de forma assíncrona. O time quer enviar o resultado das invocações bem-sucedidas para um event bus do Amazon EventBridge e enviar as falhas, com os detalhes do erro, para uma fila Amazon SQS, sem escrever código para isso. Qual recurso atende?

A) Lambda destinations, com destinos OnSuccess e OnFailure.
B) Uma dead-letter queue (DLQ) configurada na função.
C) Um subscription filter do Amazon CloudWatch Logs.
D) Rastreamento ativo do AWS X-Ray.

### Q26
Uma Query no Amazon DynamoDB devolve só parte dos itens esperados, e a resposta inclui o campo LastEvaluatedKey. O desenvolvedor precisa buscar todos os itens que atendem à condição. O que deve ser feito?

A) Aumentar as read capacity units (RCU) da tabela.
B) Trocar a Query por um Scan com o parâmetro Limit.
C) Repetir a Query passando ExclusiveStartKey igual ao LastEvaluatedKey recebido, até a resposta não trazer mais LastEvaluatedKey.
D) Usar leitura strongly consistent.

### Q27
Uma state machine do AWS Step Functions tem uma task que chama uma API de terceiros sujeita a erros transitórios. A task deve ser repetida até 3 vezes com exponential backoff. Se continuar falhando, o fluxo deve seguir para um estado que notifica o time. Qual é a solução mais simples?

A) Montar manualmente um loop com estados Wait e Choice, controlando um contador.
B) Usar os campos Retry (com MaxAttempts e BackoffRate) e Catch na definição da task.
C) Configurar uma dead-letter queue do Amazon SQS na state machine.
D) Criar um alarme do Amazon CloudWatch em ExecutionsFailed que reinicia a execução.

### Q28
Funções AWS Lambda acionadas por uma API gravam direto em um banco relacional legado que aceita no máximo 50 conexões simultâneas. Em picos de tráfego, aparecem erros de conexão. As requisições podem ser processadas de forma assíncrona. Quais DUAS ações resolvem o problema? (Selecione DUAS.)

A) Aumentar a memória das funções.
B) Configurar provisioned concurrency.
C) Enviar as requisições para uma fila Amazon SQS e processá-las de forma assíncrona.
D) Assinar o banco de dados diretamente em um tópico Amazon SNS.
E) Configurar maximum concurrency no event source mapping do SQS que aciona a função consumidora.

### Q29
Uma REST API no Amazon API Gateway expõe o endpoint `GET /products`, que chama uma função AWS Lambda. A maioria das requisições usa os mesmos parâmetros. O time quer reduzir a latência e o número de chamadas ao backend, e os dados podem ficar desatualizados por até 5 minutos. Qual solução atende?

A) Configurar um usage plan com throttling.
B) Configurar provisioned concurrency na função.
C) Aumentar a memória da função.
D) Habilitar o API caching no stage, com TTL de 300 segundos.

### Q30
Uma aplicação web roda em instâncias Amazon EC2 em um Auto Scaling group, atrás de um Application Load Balancer. Quando uma instância é encerrada no scale-in, os usuários perdem a sessão e precisam fazer login de novo. O time precisa de um armazenamento de sessão externo, altamente disponível e com latência abaixo de 1 milissegundo. Qual solução atende?

A) Guardar as sessões no Amazon ElastiCache, com replicação Multi-AZ.
B) Habilitar sticky sessions no Application Load Balancer.
C) Guardar as sessões no instance store de cada instância.
D) Guardar as sessões como objetos no Amazon S3.
