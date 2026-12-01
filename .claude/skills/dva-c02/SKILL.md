---
name: dva-c02
description: Simulador de estudo para a certificação AWS Certified Developer – Associate (DVA-C02), dividido por domínio, com banco fixo de 30 questões por domínio em blocos de 10, cronômetro e transcript. Use quando o usuário chamar /dva-c02, pedir simulado/questões da DVA-C02 ou Developer Associate, ou quiser continuar o estudo por domínio.
---

# DVA-C02 — Simulador por domínio

Skill de estudo da **AWS Certified Developer – Associate (DVA-C02)**. Ela segue as regras do projeto:

- `steering/global-instructions.md`: não chutar e usar só fontes oficiais.
- `steering/study.md`: regras de toda resposta.
- `steering/exam-simulator.md`: fluxo e templates do simulado. **Os templates de lá são obrigatórios.**

## Regras do usuário (prioridade máxima)

1. **Perguntar antes de qualquer ação**: antes de começar um bloco, salvar arquivo ou criar questões novas, confirmar com o usuário.
2. **Tudo em português (pt-BR)**: questões, alternativas, explicações, resumo e transcript. Os nomes de serviços e termos técnicos da AWS ficam em inglês (ex.: *visibility timeout*, *partition key*).
3. O usuário se organiza **por domínio (pilar)**. Ordem de estudo: domínio 1 → 2 → 3 → 4.

## Exam Context

> ⚠️ Estes dados vêm de memória e **não foram validados** no guia oficial, porque o acesso a docs.aws.amazon.com estava bloqueado na sessão. Quando houver acesso, conferir em
> https://docs.aws.amazon.com/aws-certification/latest/developer-associate-02/developer-associate-02.html e corrigir aqui.

| Detalhe | Valor |
|---|---|
| exam_name | AWS Certified Developer – Associate |
| exam_code | DVA-C02 |
| question_count | 65 (50 com nota + 15 sem nota) |
| time_limit_minutes | 130 |
| passing_score | 720 / 1000 |
| nível | Associate (só múltipla escolha e "selecione DUAS") |
| per_question_budget | 130 / 65 = **2 min** |

| # | Domínio | Peso | Pasta |
|---|---|---|---|
| 1 | Desenvolvimento com serviços da AWS (*Development with AWS Services*) | 32% | `domain-1/` |
| 2 | Segurança (*Security*) | 26% | `domain-2/` *(pendente)* |
| 3 | Implantação (*Deployment*) | 24% | `domain-3/` *(pendente)* |
| 4 | Solução de problemas e otimização (*Troubleshooting and Optimization*) | 18% | `domain-4/` *(pendente)* |

## Estrutura dos arquivos

```
.claude/skills/dva-c02/
├── SKILL.md
└── domain-N/
    ├── questions.md   # 30 questões, blocos A (1–10), B (11–20), C (21–30). SEM gabarito
    └── answers.md     # gabarito + explicação + referência de cada questão
ExamResults/DVA-C02/
├── progress.md        # quadro de progresso por domínio/bloco
└── AAAAMMDD-HHMM-DVA-C02-D[N]-[bloco].md   # transcript de cada sessão
```

Se `domain-N/questions.md` ainda não existir, avisar o usuário e **perguntar** se pode criar as 30 questões do domínio. Seguir as "Question Generation Rules" do `exam-simulator.md`: questões baseadas em cenário, cerca de 2–3 "selecione DUAS" a cada 10, distratores plausíveis e nenhuma questão que exija ler código. Montar os blocos com o mesmo formato do domínio 1.

## Fluxo da sessão

1. **Início**: ler `ExamResults/DVA-C02/progress.md` (se existir) e mostrar onde o usuário parou. Sugerir o próximo bloco e **perguntar** qual bloco fazer.
2. **Setup**: usar o template "Session Setup" do `exam-simulator.md`, traduzido para português e com a mesma estrutura. A linha Exam fica `DVA-C02 — Domínio N, Bloco X`. O tempo é 10 × 2 min = ~20 minutos. O usuário pode responder "Start"/"Começar", "Ready"/"Pronto" e "Next"/"Próxima".
3. **Cada questão**: copiar a questão de `questions.md` **exatamente como está**, no formato de questão do `exam-simulator.md`. Pode exibir a numeração do bloco ou a original, mas manter a original no resumo. Logo antes de mostrar a questão, rodar `date +%s` para marcar o INÍCIO.
4. **"Ready"**: rodar `date +%s` para marcar o FIM e calcular o tempo decorrido. Usar o template "When Ready" traduzido.
5. **Resposta e justificativa**: só nesse momento consultar `answers.md`. Usar o template de avaliação certo (certo, errado ou parcial). Nas "selecione DUAS", a questão só conta como certa se as duas alternativas estiverem corretas. Avaliar também a justificativa do usuário.
6. **Fim do bloco**: mostrar o Session Summary e o Exam Transcript com os templates do `exam-simulator.md` (§5 e §6), em português. A tabela de domínios mostra os 4 domínios; os que ficaram fora do bloco aparecem como 0/0 e "—".
7. **Salvar**: **perguntar** se pode salvar. Se o usuário aceitar, gravar o transcript e atualizar `progress.md` com data, domínio, bloco, nota e as questões erradas (para revisar depois).

## Regras de conteúdo

- Nunca mostrar o gabarito antes da resposta do usuário.
- Pedido de dica: dar só uma pista pequena e registrar no resumo que houve dica.
- Pular questão: registrar como pulada, com tempo 0.
- Se o usuário contestar um gabarito, conferir na documentação oficial quando houver acesso. Se não houver, dizer que não é possível verificar agora. Não inventar.
- As referências em `answers.md` foram escritas sem acesso à documentação. Se algum link estiver quebrado, avisar o usuário e corrigir quando houver acesso.
