# DVA-C02 — Domínio 2: Segurança (26%)

> Banco de questões em blocos de 10. **Sem gabarito neste arquivo**: o gabarito fica em `answers.md`.
> Bloco A pronto. Blocos B e C pendentes.

---

## Bloco A (questões 1–10)

### Q1
Um aplicativo mobile permite que os usuários façam login com a conta Google. Depois do login, cada usuário precisa enviar fotos diretamente para um bucket Amazon S3, e só pode gravar dentro do próprio prefixo (pasta) do bucket. A solução deve ser a mais segura e não pode guardar credenciais de longo prazo no aplicativo. Qual abordagem atende?

A) Criar um IAM user para cada usuário do aplicativo e distribuir as access keys no primeiro login.
B) Embutir no aplicativo as access keys de um IAM user com permissão de gravação no bucket inteiro.
C) Usar um Amazon Cognito identity pool com o Google como provedor de identidade e uma IAM role para usuários autenticados, cuja policy limita o acesso ao prefixo do usuário com a variável de policy do Cognito identity ID.
D) Tornar o bucket público para gravação e validar o prefixo no código do aplicativo.

### Q2
Um time expõe uma REST API no Amazon API Gateway. Os usuários já fazem login por um Amazon Cognito user pool, e o front-end envia o token JWT no header Authorization. O time quer que só usuários autenticados chamem a API, com o menor esforço de desenvolvimento e operação. O que deve ser configurado?

A) Um Lambda authorizer que baixa as chaves públicas do user pool e valida a assinatura do JWT.
B) Autorização do tipo IAM (AWS_IAM) no método, exigindo requisições assinadas com Signature Version 4.
C) API keys com usage plans, distribuindo uma API key para cada usuário.
D) Um authorizer do tipo Cognito user pool (COGNITO_USER_POOLS) associado aos métodos da API.

### Q3
Uma aplicação precisa criptografar arquivos de cerca de 2 MB antes de gravá-los em um sistema de armazenamento. As chaves devem ser gerenciadas pelo AWS KMS. Nos testes, a chamada direta à API Encrypt do KMS falha por causa do tamanho do arquivo. Qual é a abordagem recomendada pela AWS?

A) Usar envelope encryption: chamar GenerateDataKey, criptografar o arquivo localmente com a data key em texto claro, guardar a data key criptografada junto com o arquivo e descartar a data key em texto claro da memória.
B) Dividir o arquivo em pedaços de 4 KB e chamar a API Encrypt do KMS para cada pedaço.
C) Pedir um aumento de quota para o tamanho máximo do payload da API Encrypt.
D) Usar a API GenerateRandom do KMS para gerar uma senha e guardá-la em texto claro junto com o arquivo.

### Q4
Uma aplicação em Amazon ECS se conecta a um banco Amazon RDS for MySQL. A política de segurança da empresa exige que a senha do banco seja trocada automaticamente a cada 30 dias, sem deploy da aplicação, e com o menor esforço operacional. Onde a credencial deve ficar?

A) Em um parâmetro SecureString no AWS Systems Manager Parameter Store, atualizado manualmente a cada 30 dias.
B) No AWS Secrets Manager, com rotação automática configurada para o banco RDS, e a aplicação lendo o segredo em tempo de execução.
C) Em environment variables da task definition, criptografadas com uma chave do KMS.
D) Em um arquivo de configuração criptografado em um bucket Amazon S3, trocado por um script agendado.

### Q5
O time de segurança exige que um bucket Amazon S3 com dados sensíveis aceite apenas conexões criptografadas em trânsito (HTTPS) e que todo objeto novo seja criptografado em repouso com uma chave do AWS KMS. Quais DUAS ações atendem aos requisitos? (Selecione DUAS.)

A) Adicionar uma bucket policy que nega todas as requisições quando a condição aws:SecureTransport for false.
B) Habilitar o S3 Versioning no bucket.
C) Configurar a default encryption do bucket com SSE-KMS.
D) Habilitar o MFA Delete no bucket.
E) Habilitar o S3 Transfer Acceleration no bucket.

### Q6
Uma aplicação roda em instâncias Amazon EC2 na conta A e precisa ler mensagens de uma fila Amazon SQS na conta B. A empresa proíbe o uso de credenciais de longo prazo e quer centralizar as permissões na conta B, com o princípio do menor privilégio. Qual solução atende?

A) Criar um IAM user na conta B e guardar as access keys dele no disco das instâncias da conta A.
B) Criar uma VPC peering entre as VPCs das duas contas.
C) Adicionar a instance profile da conta A a um IAM group da conta B.
D) Criar uma IAM role na conta B com permissão de leitura na fila e uma trust policy que confia na role das instâncias da conta A; a aplicação chama sts:AssumeRole para obter credenciais temporárias.

### Q7
Uma função AWS Lambda com alto volume de invocações lê uma chave de API de terceiros guardada no AWS Secrets Manager. O time percebeu que a função chama GetSecretValue em toda invocação, o que aumenta a latência e o custo. A chave precisa continuar no Secrets Manager. Qual solução reduz as chamadas com o menor esforço?

A) Copiar a chave para uma environment variable da função durante o deploy.
B) Usar a AWS Parameters and Secrets Lambda Extension, que guarda o segredo em cache dentro do ambiente de execução.
C) Guardar a chave em uma Lambda layer compartilhada entre as funções.
D) Aumentar a memória da função para acelerar a chamada ao Secrets Manager.

### Q8
Uma empresa vai guardar documentos financeiros no Amazon S3. A auditoria exige: registro no AWS CloudTrail de cada uso da chave de criptografia, controle de quem pode usar a chave por meio de uma key policy e possibilidade de desabilitar a chave a qualquer momento. A empresa não quer gerenciar chaves fora da AWS. Qual opção de criptografia atende?

A) SSE-S3 (chaves gerenciadas pelo Amazon S3).
B) SSE-C (chaves fornecidas pelo cliente em cada requisição).
C) SSE-KMS com uma customer managed key.
D) Criptografia no lado do cliente com uma chave guardada no código da aplicação.

### Q9
Uma função AWS Lambda precisa descriptografar dados com uma customer managed key do AWS KMS na mesma conta. A key policy dessa chave foi personalizada e hoje só dá permissão aos administradores da chave; ela não tem a declaração que libera o uso por IAM policies da conta. A função recebe AccessDeniedException ao chamar Decrypt. Quais DUAS ações, juntas, resolvem o problema seguindo o menor privilégio? (Selecione DUAS.)

A) Trocar a chave pela AWS managed key aws/lambda.
B) Adicionar à execution role da função uma IAM policy que permite kms:Decrypt no ARN da chave.
C) Habilitar a rotação automática da chave.
D) Adicionar a execution role da função a uma bucket policy do Amazon S3.
E) Alterar a key policy para permitir kms:Decrypt à execution role da função (ou para habilitar IAM policies da conta).

### Q10
Uma aplicação web gera relatórios em PDF e os guarda em um bucket Amazon S3 privado. Os usuários autenticados devem conseguir baixar o próprio relatório por um link que expira em 15 minutos. O bucket deve continuar privado. Qual solução atende com o menor esforço?

A) O back-end gera uma presigned URL do S3 para o objeto, com expiração de 15 minutos, e devolve o link ao usuário.
B) Tornar o bucket público e usar nomes de objeto aleatórios e difíceis de adivinhar.
C) Criar uma distribuição Amazon CloudFront com o bucket público como origem.
D) Criar um IAM user temporário para cada download e excluí-lo depois de 15 minutos.
