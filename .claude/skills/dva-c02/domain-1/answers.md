# DVA-C02 — Domínio 1: gabarito

> **Só consultar depois da resposta e da justificativa do usuário.**
> Tarefas do domínio 1 (de memória, a validar): **1.1** Desenvolver código para aplicações hospedadas na AWS · **1.2** Desenvolver código para AWS Lambda · **1.3** Usar data stores no desenvolvimento de aplicações.
> As URLs de referência foram escritas sem acesso à documentação. Se alguma estiver quebrada, avisar o usuário.

| Q | Resposta | Tipo | Tarefa | Dificuldade |
|---|---|---|---|---|
| 1 | C | única | 1.2 | desafiadora |
| 2 | A | única | 1.3 | intermediária |
| 3 | D | única | 1.1 | intermediária |
| 4 | B | única | 1.1 | intermediária |
| 5 | A, D | DUAS | 1.2 | desafiadora |
| 6 | C | única | 1.3 | intermediária |
| 7 | B, E | DUAS | 1.2 | desafiadora |
| 8 | A | única | 1.3 | pegadinha |
| 9 | D | única | 1.1 | desafiadora |
| 10 | B | única | 1.1 | intermediária |
| 11 | C | única | 1.2 | intermediária |
| 12 | A | única | 1.3 | intermediária |
| 13 | D | única | 1.1 | intermediária |
| 14 | B, C | DUAS | 1.2 | desafiadora |
| 15 | A, E | DUAS | 1.2 | desafiadora |
| 16 | B | única | 1.3 | intermediária |
| 17 | C | única | 1.1 | pegadinha |
| 18 | D | única | 1.2 | intermediária |
| 19 | A | única | 1.3 | intermediária |
| 20 | B | única | 1.1 | desafiadora |
| 21 | A, D | DUAS | 1.3 | desafiadora |
| 22 | C | única | 1.3 | pegadinha |
| 23 | B | única | 1.2 | intermediária |
| 24 | D | única | 1.1 | desafiadora |
| 25 | A | única | 1.2 | pegadinha |
| 26 | C | única | 1.3 | intermediária |
| 27 | B | única | 1.1 | intermediária |
| 28 | C, E | DUAS | 1.1 | desafiadora |
| 29 | D | única | 1.1 | intermediária |
| 30 | A | única | 1.3 | intermediária |

---

## Bloco A

### Q1 — C
- **Por que C:** quando o Lambda lê de uma fila SQS, quem controla as novas tentativas é a **própria fila**. Toda vez que a mensagem volta a ficar visível, o contador de recebimentos (ReceiveCount) aumenta. Quando ele passa do `maxReceiveCount` da redrive policy, o SQS move a mensagem para a DLQ.
- **A:** a DLQ do Lambda só vale para **invocações assíncronas**. O event source mapping do SQS é síncrono.
- **B:** o destino on-failure no event source mapping existe para streams (Kinesis, DynamoDB Streams) e Kafka, **não para SQS**.
- **D:** aumentar a retenção só prolonga o problema.
- **Pegadinha:** confundir a DLQ da função com a DLQ da fila.
- Ref: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html · https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html

### Q2 — A
- **Por que A:** por padrão, as leituras do DynamoDB são *eventually consistent*. Com `ConsistentRead=true`, o GetItem, o Query e o Scan da tabela retornam o dado mais recente.
- **B:** GSIs só aceitam leitura *eventually consistent*.
- **C:** o DAX não guarda em cache leituras strongly consistent; ele as repassa para o DynamoDB. Então não ajuda aqui e ainda adiciona custo.
- **D:** a replicação entre regiões das global tables é assíncrona.
- Ref: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html

### Q3 — D
- **Por que D:** a boa prática da AWS para erros de throttling e erros transitórios é repetir com *exponential backoff* e *jitter* (variação aleatória). Os AWS SDKs já fazem isso, e dá para configurar (retry mode / max attempts).
- **A:** repetir imediatamente piora o throttling.
- **B e C:** não tratam a causa do problema.
- Ref: https://docs.aws.amazon.com/sdkref/latest/guide/feature-retry-behavior.html

### Q4 — B
- **Por que B:** o padrão **fan-out SNS → SQS** entrega uma cópia da mensagem para cada fila. Cada serviço consome a sua no próprio ritmo, e a fila guarda as mensagens se o serviço ficar fora do ar.
- **A:** em uma única fila, cada mensagem é consumida por **um só** consumidor.
- **C:** a chamada síncrona acopla os serviços e perde eventos se um deles estiver indisponível.
- **D:** o message group ID ordena as mensagens, mas não as duplica para cada consumidor.
- Ref: https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html

### Q5 — A, D
- **A:** o código fora do handler roda uma vez por ambiente de execução e é reaproveitado nas invocações seguintes (*warm*). Isso economiza a criação de clientes e conexões a cada chamada.
- **D:** no Lambda, a CPU é alocada em proporção à memória. Para um trabalho que usa muita CPU, mais memória costuma deixar a execução mais rápida, e às vezes até mais barata.
- **B:** aumentar o timeout só permite que a função rode por mais tempo.
- **C:** reserved concurrency controla quantas execuções rodam ao mesmo tempo, não a velocidade de cada uma.
- **E:** environment variables não mudam o desempenho.
- Ref: https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html · https://docs.aws.amazon.com/lambda/latest/dg/configuration-memory.html

### Q6 — C
- **Por que C:** um GSI pode ter uma partition key diferente da tabela e **pode ser criado em uma tabela que já existe**. Assim dá para fazer Query eficiente por `email`.
- **A:** um LSI usa a **mesma partition key** da tabela e só pode ser criado **junto com a tabela**.
- **B:** um Scan lê a tabela inteira, o que é caro e lento.
- **D:** não dá para mudar a chave primária de uma tabela existente.
- Ref: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html · https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/LSI.html

### Q7 — B, E
- **B:** com *bisect*, o lote que falhou é dividido em duas metades, que são tentadas separadamente. Isso vai isolando o registro com problema.
- **E:** limitar as tentativas e mandar os metadados do lote que falhou para um destino on-failure (SQS ou SNS) libera o shard para seguir em frente.
- **A e C:** não resolvem um registro "envenenado" (*poison record*).
- **D:** Kinesis não tem redrive policy; isso é coisa do SQS.
- Ref: https://docs.aws.amazon.com/lambda/latest/dg/with-kinesis.html

### Q8 — A
- **Por que A:** com lazy loading, só vai para o cache o que alguém realmente lê, o que economiza memória. O TTL limita quanto tempo um dado pode ficar desatualizado, e a regra de negócio aceita alguns minutos.
- **B e C:** write-through coloca **tudo** no cache, inclusive os produtos que ninguém lê. Isso desperdiça a pouca memória disponível. A opção B ainda guarda os dados para sempre.
- **D:** o /tmp é local de cada ambiente de execução, não é compartilhado e é efêmero.
- **Pegadinha:** a opção C parece boa por ter TTL, mas a palavra-chave da questão é "memória limitada + a maioria quase nunca é acessada".
- Ref: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/Strategies.html

### Q9 — D
- **Por que D:** um workflow *Standard* pode rodar por até 1 ano, tem histórico visual de cada execução, e o padrão `.waitForTaskToken` pausa o fluxo até alguém devolver o token (a aprovação manual).
- **A:** um workflow *Express* dura no máximo 5 minutos.
- **B:** uma função Lambda roda no máximo 15 minutos.
- **C:** o delay de uma fila SQS é de no máximo 15 minutos.
- Ref: https://docs.aws.amazon.com/step-functions/latest/dg/connect-to-resource.html#connect-wait-token · https://docs.aws.amazon.com/step-functions/latest/dg/concepts-standard-vs-express.html

### Q10 — B
- **Por que B:** uma presigned URL dá uma permissão temporária, com prazo de validade, usando a credencial de quem a gerou. O navegador manda o arquivo direto para o S3, sem passar pelo backend.
- **A:** escrita pública é inaceitável do ponto de vista de segurança.
- **C:** isso expõe credenciais de longo prazo.
- **D:** o payload do API Gateway tem limite de 10 MB, e o arquivo passaria pelo backend.
- Ref: https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html

---

## Bloco B

### Q11 — C
- **Por que C:** uma função Lambda conectada à VPC **não recebe IP público**. Para chegar à internet, ela precisa estar em subnets privadas com rota para um NAT gateway, e o NAT fica em uma subnet pública.
- **A:** em uma subnet pública, mesmo com internet gateway, a função continua sem IP público e sem acesso à internet.
- **B:** deixar o RDS público é inseguro.
- **D:** gateway endpoints existem só para S3 e DynamoDB.
- Ref: https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html

### Q12 — A
- **Por que A:** com apenas 3 valores de partition key, todo o tráfego cai em poucas partições (*hot partition*). Uma chave de alta cardinalidade espalha a carga.
- **B:** cada partição tem um limite próprio, então mais capacidade total não resolve o gargalo.
- **C:** um LSI usa a mesma partition key, então a concentração continua.
- **D:** a mudança é em leitura, mas o problema está nas gravações.
- Ref: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html

### Q13 — D
- **Por que D:** a filter policy faz o próprio SNS entregar só as mensagens que batem com os atributos (ou com o corpo da mensagem). Não precisa mudar o publicador nem o código.
- **A:** funciona, mas dá mais trabalho para operar e muda o publicador.
- **B:** não resolve o filtro.
- **C:** continua invocando a função à toa.
- Ref: https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html

### Q14 — B, C
- **B:** se o visibility timeout for menor que o tempo de processamento, a mensagem volta a ficar visível e outra execução a processa de novo. A AWS recomenda um visibility timeout de **pelo menos 6 vezes o timeout da função**.
- **C:** a fila SQS standard entrega cada mensagem **pelo menos uma vez** (*at-least-once*). Por isso, o consumidor precisa ser idempotente de qualquer forma.
- **A:** long polling reduz receives vazios, não duplicidade.
- **D:** o delay só atrasa a primeira entrega da mensagem.
- **E:** reduzir o batch size não muda o problema de visibilidade.
- Ref: https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html · https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html

### Q15 — A, E
- **A:** provisioned concurrency deixa ambientes de execução já inicializados, prontos para atender.
- **E:** o SnapStart, que surgiu para Java, restaura um snapshot do ambiente já inicializado e reduz bastante o tempo de inicialização.
- **B:** reserved concurrency só garante ou limita a concorrência; não pré-aquece ambientes.
- **C:** aumentar o timeout não muda a latência.
- **D:** usar uma layer muda a forma de empacotar o código, não o tempo de inicialização.
- Ref: https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html · https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html

### Q16 — B
- **Por que B:** o TTL do DynamoDB apaga automaticamente os itens cujo atributo de expiração (em epoch, segundos) já passou, **sem consumir WCU**.
- **A:** funciona, mas consome capacidade e exige código.
- **C:** S3 não se aplica ao DynamoDB.
- **D:** o Streams só reage a mudanças; não agenda exclusões.
- Ref: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html

### Q17 — C
- **Por que C:** com o envio de eventos para o EventBridge habilitado, cada consumidor pode ter uma regra com filtros avançados, como prefixo e **comparação numérica do tamanho do objeto**.
- **A:** o S3 Event Notifications filtra só por prefixo e sufixo, sem filtro por tamanho.
- **B:** polling dá trabalho e é ineficiente.
- **D:** essa solução é muito mais complexa e cara.
- **Pegadinha:** a opção A resolve metade do requisito (o prefixo), mas não o tamanho.
- Ref: https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventBridge.html

### Q18 — D
- **Por que D:** o Lambda tem limite de **15 minutos**. Uma task do ECS no Fargate é serverless, sem servidor para gerenciar, e não tem esse limite. O EventBridge pode executar a task direto quando o objeto é criado.
- **A:** não dá para configurar um timeout de 40 minutos no Lambda.
- **B:** não há garantia de que o processamento caiba em 15 minutos.
- **C:** o delay do SQS é de no máximo 15 minutos e não resolve a duração do processamento.
- Ref: https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html

### Q19 — A
- **Por que A:** a Query usa a chave primária, com igualdade na partition key e um intervalo na sort key, e lê só os itens necessários.
- **B:** o Scan lê a tabela inteira e só depois filtra.
- **C e D:** não funcionam para intervalos, porque exigem a chave exata de cada item e não são práticas.
- Ref: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.html

### Q20 — B
- **Por que B:** o Kinesis Data Streams mantém a ordem dentro de cada shard (os eventos de um usuário vão para o mesmo shard pela partition key). Ele também permite vários consumidores independentes e reprocessamento dentro do período de retenção (24 horas por padrão).
- **A e D:** em uma fila SQS, a mensagem consumida e apagada não pode ser reprocessada, e cada mensagem vai para um só consumidor.
- **C:** um tópico SNS standard não garante ordem nem permite replay.
- Ref: https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html

---

## Bloco C

### Q21 — A, D
- **A:** o TransactWriteItems garante atomicidade entre vários itens: ou tudo é gravado, ou nada é.
- **D:** a ConditionExpression no item de estoque (por exemplo, `estoque >= :qtd`) faz a transação inteira ser cancelada quando a condição falha.
- **B:** o BatchWriteItem **não é atômico** e não aceita condições.
- **C e E:** não garantem atomicidade.
- Ref: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html

### Q22 — C
- **Por que C:** o DAX é um cache em memória compatível com a API do DynamoDB e entrega leituras em microssegundos. A mudança no código se resume a trocar o cliente.
- **A:** o ElastiCache também é rápido, mas exige implementar a lógica de cache na aplicação.
- **B e D:** não chegam à latência de microssegundos.
- **Pegadinha:** a opção A é tecnicamente possível, mas a palavra-chave da questão é "mínimo de mudança no código".
- Ref: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DAX.html

### Q23 — B
- **Por que B:** reserved concurrency define o **máximo** de execuções simultâneas da função (e também reserva essa quantidade para ela). Limitar a função de lote deixa concorrência livre para as outras funções.
- **A:** provisioned concurrency pré-aquece ambientes, mas não limita a função de lote.
- **C e D:** não resolvem o throttling.
- Ref: https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html

### Q24 — D
- **Por que D:** em uma fila FIFO, a ordem é garantida **dentro de cada message group**. Com um grupo por cliente, as transações de cada cliente ficam em ordem, e grupos diferentes são processados em paralelo.
- **A:** uma fila standard não garante ordem.
- **B:** com um só grupo, todo o processamento fica serial.
- **C:** o deduplication ID serve para eliminar duplicatas. Usar o `customerId` nele descartaria transações legítimas do mesmo cliente dentro da janela de deduplicação.
- Ref: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html

### Q25 — A
- **Por que A:** Lambda destinations, em invocações assíncronas, enviam o resultado tanto do sucesso (OnSuccess) quanto da falha (OnFailure), com detalhes da invocação e da resposta, para SQS, SNS, EventBridge ou outra função Lambda.
- **B:** a DLQ só recebe as falhas e só o payload do evento, sem os detalhes do erro.
- **C e D:** servem para observabilidade, não para roteamento de resultados.
- **Pegadinha:** a opção B parece certa por causa das falhas, mas não atende ao requisito de enviar o sucesso.
- Ref: https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-retain-records.html

### Q26 — C
- **Por que C:** uma Query devolve no máximo 1 MB de dados por chamada. Quando há mais resultados, a resposta traz o LastEvaluatedKey, e a paginação continua passando esse valor como ExclusiveStartKey. Os paginators do SDK fazem isso automaticamente.
- **A, B e D:** não mudam o limite de 1 MB por página.
- Ref: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html

### Q27 — B
- **Por que B:** os campos `Retry` (com ErrorEquals, MaxAttempts, IntervalSeconds e BackoffRate) e `Catch` (com Next apontando para o estado de notificação) são nativos da Amazon States Language.
- **A:** funciona, mas é complexo à toa.
- **C e D:** não fazem parte do tratamento de erros nativo da task.
- Ref: https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html

### Q28 — C, E
- **C:** a fila SQS absorve os picos e desacopla a API do banco.
- **E:** o *maximum concurrency* do event source mapping do SQS limita quantas execuções da função consumidora rodam ao mesmo tempo, e com isso o número de conexões com o banco.
- **A e B:** não limitam as conexões. A opção B ainda aumenta a pressão sobre o banco.
- **D:** o SNS não entrega mensagens direto para um banco relacional.
- Observação: o Amazon RDS Proxy também ajudaria em um cenário real, mas não está entre as alternativas.
- Ref: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html

### Q29 — D
- **Por que D:** o cache do stage de uma REST API devolve as respostas sem chamar o backend durante o TTL. O TTL padrão é de 300 segundos, e o máximo é de 3600.
- **A:** o throttling limita o número de requisições, não as armazena em cache.
- **B e C:** cada requisição continua chamando o Lambda.
- Ref: https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-caching.html

### Q30 — A
- **Por que A:** o ElastiCache (Redis OSS ou Valkey), com replicação Multi-AZ, é um armazenamento de sessão externo, compartilhado, altamente disponível e com latência abaixo de 1 milissegundo. Com isso, a aplicação vira *stateless*.
- **B:** com sticky sessions, a sessão continua presa à instância e se perde no scale-in.
- **C:** o instance store é efêmero e local de cada instância.
- **D:** o S3 não tem latência abaixo de 1 milissegundo para esse uso.
- Ref: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/elasticache-use-cases.html
