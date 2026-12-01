# Dicionário DVA-C02: meus gaps, organizados por serviço

> Cada serviço no topo, e embaixo os termos que eu preciso lembrar.
> ⭐ = errei pelo menos uma vez | 🔥 = errei de novo na revisão (prioridade máxima)

---

## 🗄️ Amazon DynamoDB

- **GSI (Global Secondary Index)**: índice com **outra chave de partição**. Dá para criar a qualquer momento e tem capacidade própria. ⭐
- **LSI (Local Secondary Index)**: **mesma chave de partição**, outra sort key. **Só na criação da tabela**. ⭐
- **TransactWriteItems**: várias gravações (até em tabelas diferentes) **juntas ou nenhuma**. Custa 2x. ⭐
- **BatchWriteItem**: grava em lote, mas **NÃO é atômico**. O que falhar volta em `UnprocessedItems`.
- **LastEvaluatedKey**: "tem mais página". Repetir passando o valor em `ExclusiveStartKey`. Cada chamada lê **1 MB antes do filtro**. ⭐
- **FilterExpression**: aplicada **depois** da leitura, não economiza RCU.
- **Scan**: lê a tabela inteira, caro. Quase nunca é a resposta.
- **TTL**: apaga itens sozinho (atributo em **epoch segundos**), sem custo de WCU. ⭐
- **Optimistic locking**: atributo de versão + escrita condicional para não sobrescrever a alteração de outro. ⭐
- **Conditional write** (`attribute_not_exists`): só grava se a condição bater. Base da idempotência.
- **RCU**: 4 KB. Forte = 1, **eventual = ½**, transacional = 2. **WCU**: 1 KB. Sempre arredondar para cima. ⭐
- **dynamodb:LeadingKeys**: cada usuário só acessa os itens com a chave = o ID dele.
- **Export to S3**: exporta a tabela sem consumir RCU.

## ⚡ DynamoDB Accelerator (DAX)

- **DAX**: cache **só do DynamoDB**, com latência de **microssegundos**. Só troca o cliente do SDK, sem lógica de cache. Só leitura **eventual**. ⭐

## 🧠 Amazon ElastiCache

- **Lazy loading (cache-aside)**: grava no cache só **no miss**, com **TTL**. Só o que é lido. Se o cache cair, lê o banco. ⭐
- **Write-through**: grava no cache **a cada escrita**. Sempre atualizado, mas desperdiça memória.
- **Write-behind**: grava primeiro no cache. Risco de perder dados.
- **ElastiCache vs DAX**: ElastiCache = **genérico** (RDS, sessões), **com código**. DAX = só DynamoDB, **sem código**. ⭐

---

## 📬 Amazon SQS

- **Delay queue**: `DelaySeconds` **na fila**. Atrasa a 1ª entrega de **todas** as mensagens (até 15 min), sem mudar o produtor. 🔥
- **Message timer**: `DelaySeconds` no **SendMessage**. Atraso por mensagem, definido pelo produtor.
- **Long polling** (`WaitTimeSeconds`): espera mensagens chegarem numa fila vazia, **máx. 20 s**. **Não atrasa nada.** 🔥
- **Visibility timeout**: invisível **enquanto processa**. Com Lambda, ≥ 6x o timeout da função. ⭐
- **maxReceiveCount**: quantas tentativas antes de ir para a DLQ (≥ 5 com Lambda).
- **DLQ redrive** (`StartMessageMoveTask`): devolve as mensagens da DLQ para a fila original depois do fix.
- **ReportBatchItemFailures + batchItemFailures**: só as mensagens com falha voltam. Config no ESM **+** retorno no código. ⭐
- **FIFO**: ordem + deduplicação de 5 min. **NÃO garante exactly-once** no consumidor. ⭐

## 📣 Amazon SNS

- **Fan-out SNS + SQS**: cada consumidor com **sua própria fila**. Fila compartilhada = consumidores competindo. ⭐
- **Filter policy**: cada assinatura recebe só as mensagens que casam (atributos ou corpo).

## 🚦 Amazon EventBridge

- **Rule + event pattern**: roteia eventos **por conteúdo** (inclusive numérico: `> 5000`) para até 5 destinos, **sem código de roteamento**. 🔥
- **Novo consumidor = nova regra**, sem mudar o produtor.
- **Scheduler**: agendar invocações (cron), inclusive acima de 15 min.

## 🌊 Amazon Kinesis Data Streams

- **Hot shard**: chave de partição com poucos valores. Solução: chave de **alta cardinalidade** (ID do dispositivo/sensor). 🔥
- **PutRecords / FailedRecordCount**: retorna **200 mesmo com falhas**. Reenviar só as que falharam, com backoff. 🔥
- **Enhanced fan-out**: 2 MB/s **por consumidor**, só na **LEITURA**. Nunca resolve escrita. 🔥
- **Parallelization factor**: até 10 lotes por shard na Lambda. Mais vazão sem mais shards, mantendo a ordem. ⭐
- **Limite por shard**: escrita 1 MB/s ou 1.000 registros/s, leitura 2 MB/s.
- **Kinesis vs SQS FIFO**: Kinesis = tempo real, **vários consumidores**, replay. ⭐

## 🚒 Amazon Data Firehose

- **Firehose**: entrega gerenciada no S3/Redshift/OpenSearch, com **buffer** e conversão para **Parquet**, sem consumidor. Near real time.

---

## λ AWS Lambda

- **Provisioned concurrency**: ambientes **pré-aquecidos**. Elimina o **cold start** (em um alias). **Pago.** 🔥
- **Reserved concurrency**: **garante (piso) e limita (teto)** a concorrência da função. **Grátis.** Não aquece nada. `0` = pausar. 🔥
- **SnapStart**: snapshot do init para Java, reduz o cold start barato.
- **Memória = CPU**: mais memória dá mais CPU (1.769 MB ≈ 1 vCPU), e pode até ficar mais barato.
- **Lambda Power Tuning**: testa várias memórias e mostra duração × custo.
- **Layer**: bibliotecas compartilhadas, em `/opt`, até 5 por função.
- **Limite de pacote**: 50 MB zip / 250 MB descompactado. Acima disso, **imagem no ECR (10 GB)** ou **EFS**. ⭐
- **Resource-based policy**: **quem pode invocar** (push: API GW, S3, SNS, EventBridge). `aws_lambda_permission`. ⭐
- **Execution role**: **o que a Lambda faz** (inclui ler SQS/Kinesis, que são poll). ⭐
- **Destinations**: para onde vai o resultado de sucesso/falha de uma invocação assíncrona (melhor que a DLQ).
- **Idempotency key**: chave única + escrita condicional para não processar duas vezes (Powertools Idempotency).

## 🔀 AWS Step Functions

- **Map**: a **mesma lógica para cada item** de uma lista (tamanho variável), com `MaxConcurrency`. 🔥
- **Parallel**: ramificações **fixas e diferentes** ao mesmo tempo. ⭐
- **Choice**: **if/else**. Não itera. 🔥
- **Wait**: espera um tempo ou uma data.
- **Standard**: longo (até 1 ano), exactly-once, **callback com `.waitForTaskToken`**. ⭐
- **Express**: curto (5 min), alto volume, at-least-once. ⭐
- **Retry / Catch**: retentativas e tratamento de erro por estado.

## 🚪 Amazon API Gateway

- **502 Malformed Lambda proxy response**: faltou `statusCode` ou o `body` não é **string**. 🔥
- **CORS**: erro **só no navegador**. **NUNCA causa 502.** 🔥
- **504**: timeout da integração (**29 s**). **429**: throttling / usage plan. **403**: auth ou rota inexistente.
- **Lambda authorizer**: autenticação customizada (token proprietário) que retorna policy + context. Cache de até 1 h.
- **API key**: identifica e limita, **não autentica**.
- **Stage variables**: variáveis por estágio (ex.: apontar para o alias dev/prod da Lambda). ⭐

---

## 🔐 AWS IAM / STS

- **Permissions boundary**: um teto numa role. Nem com AdministratorAccess passa do definido. Condição `iam:PermissionsBoundary`.
- **Trust policy**: **quem pode assumir** a role (cross-account). ⭐
- **OIDC provider**: CI externo (GitHub/GitLab) assume a role com `AssumeRoleWithWebIdentity`, sem chaves. ⭐
- **Cadeia de credenciais do SDK**: env vars → arquivo de credenciais → **instance profile / task role**. ⭐
- **Deny explícito**: sempre vence. Boundary e SCP **só limitam**, nunca concedem.

## 🔑 AWS KMS

- **Key policy**: quem manda no acesso à chave. **Sem a declaração "root" da conta, o IAM é ignorado.** ⭐
- **Envelope encryption**: `GenerateDataKey` + criptografia local (o KMS só aceita até 4 KB direto). ⭐
- **CMK (customer managed)**: edita a policy, **desabilita**, rotação configurável, cross-account. ⭐
- **AWS managed (`aws/s3`)**: tem CloudTrail, mas **não edita a policy nem desabilita**.

## 🪣 Amazon S3

- **SSE-S3**: criptografa, mas **sem controle nem auditoria** da chave. ⭐
- **SSE-KMS (CMK)**: controle por key policy + **auditoria no CloudTrail** + rotação. ⭐
- **SSE-C**: você envia a chave em cada requisição.
- **S3 Bucket Key**: até 99% menos chamadas ao KMS no SSE-KMS, **sem mudar o código**. 🔥
- **URL pré-assinada**: o backend assina, e o navegador envia/baixa direto, sem credenciais.
- **CORS no bucket**: necessário quando o navegador chama o S3 de outro domínio. ⭐
- **Multipart upload**: obrigatório acima de 5 GB, recomendado acima de 100 MB. Paralelo, e reenvia só a parte que falhou.
- **Transfer Acceleration**: acelera pela distância geográfica (edge).
- **Lifecycle**: expira ou muda a classe dos **objetos** (não existe no DynamoDB!).

## 👤 Amazon Cognito

- **User Pool**: login (usuários, JWT). **Identity Pool**: credenciais **AWS** temporárias.
- **Identity Pool não autenticado**: credenciais para visitantes sem login (role guest).
- **`${cognito-identity.amazonaws.com:sub}`**: cada usuário só acessa o próprio prefixo no S3, com **uma única role**. ⭐
- **Pre sign-up trigger**: valida ou rejeita o cadastro **antes** de criar o usuário. ⭐
- **Post confirmation**: depois do cadastro (gravar perfil, boas-vindas).
- **Pre token generation**: adiciona claims ao JWT. **User migration**: migra do legado sem reset de senha.
- **MFA obrigatória + TOTP**: segundo fator com app autenticador (nativo).

## 🤫 AWS Secrets Manager / SSM Parameter Store

- **Secrets Manager**: segredos com **rotação automática** (RDS nativo, AWSPENDING → AWSCURRENT). Pago.
- **Parameter Store**: config e segredo simples, **grátis**, **sem rotação**.

## 🎛️ AWS AppConfig

- **AppConfig**: feature flag sem deploy, com **rollout gradual**, **validador** e **rollback por alarme**.

---

## 🏗️ AWS CodeBuild

- **buildspec.yml**: arquivo do CodeBuild (install, pre_build, build, post_build). ⭐
- **Privileged mode**: para rodar `docker build` ("Cannot connect to the Docker daemon"). ⭐
- **Cache**: S3 ou local + `cache: paths` (`.m2`, `node_modules`). **O CodeBuild TEM cache!** ⭐
- **post_build**: roda **no build**, antes do deploy existir.

## 🚀 AWS CodeDeploy

- **appspec.yml**: arquivo do CodeDeploy. ⭐
- **AfterInstall**: depois de copiar os arquivos (configurar). **ValidateService**: hook final (testar se subiu). ⭐
- **OneAtATime / HalfAtATime / AllAtOnce**: configurações de deploy em EC2.

## 🔁 AWS CodePipeline

- **Manual approval**: pausa + SNS, e expira em 7 dias.

## 📜 AWS CloudFormation

- **Export / ImportValue**: usar a saída de **outra stack**. Ref/GetAtt = mesma stack. ⭐
- **Change set**: mostra **o que vai mudar**. **validate-template**: só a sintaxe. ⭐
- **CreationPolicy + cfn-signal**: espera a EC2 terminar o bootstrap antes do COMPLETE. ⭐
- **DependsOn**: só a ordem de criação.
- **Stack policy**: protege contra **update**. **DeletionPolicy Retain**: não perde o recurso ao apagar a stack.

## 🐿️ AWS SAM

- **DeploymentPreference**: Canary/Linear + `Alarms` + rollback para a Lambda. ⭐
- **PreTraffic**: hook **ANTES** de qualquer tráfego. **PostTraffic**: hook **DEPOIS** de 100%. 🔥
- **sam local start-api**: sobe as rotas de **API Gateway** localmente. 🔥
- **sam local generate-event + invoke -e**: testa localmente uma função acionada por **evento** (S3/SQS/SNS). 🔥
- **sam sync --watch**: sincroniza rápido com a **nuvem**. ⭐
- **sam validate**: só confere o template. ⭐

## 🧱 AWS CDK

- **cdk bootstrap**: cria o S3, ECR e roles, **uma vez por conta + região**. ⭐
- **cdk init**: só cria o projeto local (**não** é o `terraform init`!). ⭐
- **synth / diff / deploy**: gerar o template / ver as diferenças / implantar.

## 🌱 AWS Elastic Beanstalk

- **.ebextensions/*.config**: pacotes, comandos e variáveis, versionados com o código. ⭐
- **Immutable**: instâncias novas num ASG temporário. Rollback = matar as novas.
- **Blue/green**: outro ambiente + swap de CNAME.

---

## 🔍 AWS X-Ray

- **Subsegmentos**: **cronômetro** de cada chamada dentro da função (instrumentar o SDK e o HTTP). 🔥
- **Annotations**: **etiquetas** indexadas para **filtrar** traces. Não medem tempo. 🔥
- **Metadata**: dados extras, não indexados.

## 📊 Amazon CloudWatch

- **EMF (Embedded Metric Format)**: métrica personalizada via log JSON, sem PutMetricData.
- **Metric filter**: padrão de log → métrica + alarme (só eventos **novos**).
- **Logs Insights**: consulta ad hoc em logs **existentes** (`fields | filter | sort | limit`).

---

## 🔁 Pares que eu confundo (escrever primeiro no rascunho)

| Serviço | Isto | ≠ | Aquilo |
|---|---|---|---|
| Lambda | Provisioned (cold start, pago) | ≠ | Reserved (garantir/limitar, grátis) |
| S3 | SSE-KMS CMK (controle + auditoria) | ≠ | SSE-S3 (só criptografa) |
| DynamoDB | TransactWriteItems (atômico) | ≠ | BatchWriteItem (parcial) |
| DynamoDB | GSI (outra PK, a qualquer hora) | ≠ | LSI (mesma PK, só na criação) |
| SQS | Delay queue (antes da entrega) | ≠ | Long polling (espera, 20 s) ≠ Visibility (processando) |
| Step Functions | Map (cada item) | ≠ | Parallel (ramificações fixas) ≠ Choice (if/else) |
| Lambda | Resource policy (quem invoca) | ≠ | Execution role (o que ela faz) |
| Cache | DAX (DynamoDB, sem código) | ≠ | ElastiCache (genérico, com código) |
| Kinesis | Chave de alta cardinalidade (escrita) | ≠ | Enhanced fan-out (leitura) |
| API Gateway | 502 (resposta malformada) | ≠ | CORS (só navegador) ≠ 504 (timeout) |
| CodeDeploy | AfterInstall (configurar) | ≠ | ValidateService (testar) |
| SAM | PreTraffic (antes) | ≠ | PostTraffic (depois) |
| SAM | start-api (rotas HTTP) | ≠ | invoke -e (evento) |
| CDK | cdk bootstrap (conta/região) | ≠ | cdk init (projeto local) |
| CloudFormation | Change set (o que muda) | ≠ | validate-template (sintaxe) |
| X-Ray | Subsegmento (cronômetro) | ≠ | Annotation (etiqueta) |
| Step Functions | Standard (callback, longo) | ≠ | Express (curto, volume) |
| ElastiCache | Lazy loading (só o lido + TTL) | ≠ | Write-through (sempre atualizado) |
