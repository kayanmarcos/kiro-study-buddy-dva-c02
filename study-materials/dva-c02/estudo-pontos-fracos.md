# 🎯 DVA-C02: estudo dos 10 pontos fracos

> Organizado por serviço. Para cada um: **modelo mental**, **como cai na prova** e **a armadilha**.

---

## λ AWS Lambda: Reserved vs Provisioned

**Modelo mental:** a concorrência da conta é um **estacionamento com 1.000 vagas**.

- **Reserved** = **vagas exclusivas com cerca**. A função de pedidos tem 300 vagas só dela (piso), e a de relatórios não pode passar de 100 (teto). **Grátis.**
- **Provisioned** = **carros já ligados e aquecidos** esperando o motorista. Sem cold start. **Pago.**

| No enunciado | Resposta |
|---|---|
| "Cold start", "latência na 1ª requisição", "latência consistente" | **Provisioned** |
| "Garantir capacidade", "uma função derruba a outra", "limitar", "sem custo" | **Reserved** |

> ⚠️ **Armadilha:** se o enunciado disser "**latência de inicialização não é problema**", **não é Provisioned**.

---

## 📬 Amazon SQS: Delay queue

**Modelo mental:** a **linha do tempo de uma mensagem**.

```
ENVIA → [DELAY: escondida antes da 1ª entrega, até 15 min]
  → disponível → consumidor pede
  → [LONG POLLING: espera chegar algo, até 20 s]
  → recebe → [VISIBILITY: escondida enquanto processa]
```

| No enunciado | Resposta |
|---|---|
| "Atrasar **todas** as mensagens", "produtor não pode mudar" | **Delay queue** (`DelaySeconds` na **fila**) |
| "Atrasar **algumas** mensagens" | **Message timer** (no `SendMessage`) |
| "Reduzir respostas vazias", "custo de polling" | **Long polling** |
| "Mensagem processada duas vezes porque demorou" | **Visibility timeout** |

> ⚠️ **Armadilha:** um `WaitTimeSeconds` maior que 20 **nem existe**. Se aparecer, elimine.

---

## 🌊 Kinesis Data Streams: escrita vs leitura

**Modelo mental:** o stream é uma **rodovia com N pistas (shards)**. A chave de partição decide a **pista**.

- **Escrita** (produtor, `PutRecords`): se todos usam a mesma chave, **todos entram na mesma pista** e ela engarrafa. Solução: **chave variada** (ID do dispositivo) + **reenviar os que falharam** (o PutRecords retorna 200 mesmo com falhas, veja `FailedRecordCount`).
- **Leitura** (consumidor): vários leitores dividem 2 MB/s por pista. Solução: **enhanced fan-out** (cada leitor ganha sua própria saída).

> ⚠️ **Pergunta que resolve:** "O erro está no **PutRecords (produtor)** ou no **GetRecords / IteratorAge (consumidor)**?" **Fan-out nunca resolve escrita.**

---

## 🚦 Amazon EventBridge: roteamento sem código

**Modelo mental:** um **carteiro com regras**: "se `status = ENVIADO`, entregue na logística; se `valor > 5000`, entregue na antifraude". Cada regra = **event pattern + destino**.

| No enunciado | Resposta |
|---|---|
| "Rotear **por conteúdo**", "vários consumidores", "**sem código de roteamento**", "novos consumidores sem mudar o produtor" | **EventBridge rule** |
| Já existe um tópico SNS e cada assinante quer só parte | **SNS filter policy** |

> ⚠️ **Armadilha:** "**criar uma Lambda que encaminha**" é **código de roteamento**, então está errado quando o enunciado diz "sem código".

---

## 🔀 AWS Step Functions: Map

**Modelo mental:** Map = **`for item in lista:`**, com no máximo N ao mesmo tempo.

| Estado | Equivale a |
|---|---|
| **Map** | `for item in lista` (paralelo, com `MaxConcurrency`) |
| **Parallel** | Fazer **A, B e C** (diferentes) ao mesmo tempo |
| **Choice** | `if / else` |
| **Wait** | `sleep` |

> ⚠️ **Armadilha:** a palavra "**paralelo**" no enunciado **não** significa o estado Parallel. Se houver uma **lista de tamanho variável**, é **Map**.

---

## 🚪 Amazon API Gateway: 502 vs CORS

**Modelo mental:** quem reclama?

- **API Gateway reclama (502, nos logs)** → a **resposta da Lambda está malformada** → precisa de `{statusCode, headers, body: STRING}`.
- **Navegador reclama ("blocked by CORS")** → o servidor respondeu 200, mas faltou `Access-Control-Allow-Origin`.

| Você vê | Causa |
|---|---|
| **502** + "Malformed Lambda proxy response" | Faltou `statusCode` / `body` não é string |
| **504** + "timed out" | Integração passou de **29 s** |
| Erro **no navegador**: "blocked by CORS" | Faltou o header de CORS |
| **429** | Throttling / usage plan |

> ⚠️ **Regra absoluta:** **CORS nunca gera 502.** Se o log diz "Malformed", a resposta é `statusCode` + `body` string.

---

## 🐿️ AWS SAM: Pre/Post e testes locais

**Pre vs Post:** o nome diz **quando**, em relação ao tráfego.

```
nova versão publicada
  → [PreTraffic]  testa com 0% de tráfego
  → 10% ... 100%  (alarme? → rollback)
  → [PostTraffic] valida depois de 100%
```

"Testar **antes de qualquer cliente**" → **PreTraffic**.

**Testes locais:** pergunte "**quem aciona a função?**"

| Gatilho | Comando |
|---|---|
| **API Gateway** (rotas HTTP) | `sam local start-api` |
| **S3, SQS, SNS, EventBridge** (evento) | `sam local generate-event` + `sam local invoke -e` |
| Testar via SDK | `sam local start-lambda` |

> ⚠️ **Armadilha:** `start-api` só serve para funções **atrás de API Gateway**.

---

## 🪣 Amazon S3: Bucket Key

**Modelo mental:** sem o Bucket Key, o S3 **liga para o KMS a cada objeto**. Com ele, o S3 pega **uma chave do bucket** e gera as chaves dos objetos **localmente**, o que corta **até 99%** das ligações.

| No enunciado | Resposta |
|---|---|
| SSE-KMS + "custo/throttling do KMS" + "**mesma chave**" + "**sem mudar o código**" | **S3 Bucket Key** |

> ⚠️ **Armadilha:** o Encryption SDK com cache **também reduz chamadas**, mas é **código na aplicação**.

---

## 🔍 AWS X-Ray: subsegmentos vs annotations

**Modelo mental:**

- **Subsegmento** = **cronômetro** ⏱️ em cada chamada (DynamoDB levou 20 ms, a API de frete levou 3,5 s).
- **Annotation** = **etiqueta** 🏷️ para **buscar** traces (`cliente = gold`).

| No enunciado | Resposta |
|---|---|
| "Qual chamada está lenta?", "detalhar a latência" | **Subsegmentos** (instrumentar o SDK e o HTTP com o X-Ray SDK) |
| "Filtrar traces por cliente/pedido" | **Annotations** |

---

## ✅ Na hora da prova

- Diga a **letra**. Em "Selecione DUAS", **conte as duas**.
- Pergunte: "**quem aciona?**", "**produtor ou consumidor?**", "**antes ou depois?**"
- Duas alternativas quase iguais? **Destaque a palavra que muda.**
- "Mínimo esforço / sem código" → elimine o que diz "**implementar**".
- Travou? **Marque para revisão** e siga. **Nunca deixe em branco.**

---

## 🧪 Autoteste rápido

1. Uma função de relatórios consome toda a concorrência e derruba a de pedidos. Sem custo. → ?
2. Atrasar todas as mensagens em 3 min sem mudar o produtor → ?
3. PutRecords com `FailedRecordCount > 0` e um shard saturado → quais duas ações?
4. Rotear eventos com `valor > 5000` para a antifraude, sem código → ?
5. Converter de 5 a 500 arquivos, no máximo 10 por vez → ?
6. Log diz "Malformed Lambda proxy response" → ?
7. Testar a nova versão **antes** de qualquer cliente → ?
8. Testar localmente uma Lambda acionada por SQS → ?
9. SSE-KMS caro, mesma CMK, sem mudar o código → ?
10. Descobrir qual chamada dentro da função está lenta → ?

---

## 🔑 Respostas do autoteste

1. Reserved concurrency
2. Delay queue
3. Chave de alta cardinalidade + reenviar as falhas
4. EventBridge rule
5. Map + MaxConcurrency 10
6. `statusCode` + `body` string
7. PreTraffic
8. `sam local generate-event sqs` + `sam local invoke -e`
9. S3 Bucket Key
10. Subsegmentos do X-Ray
