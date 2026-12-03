# Motor de regras

O motor avalia seis regras sobre os registros do usuário e devolve sinalizações.
Ele é código puro: recebe os registros, a data de hoje, os limiares e as regras
desligadas, e devolve uma lista. Não lê relógio, não lê banco.

## As regras

| Código | Dispara quando | Limiar padrão |
|---|---|---|
| MR01 | Não há registro nenhum há alguns dias | 3 dias |
| MR02 | Medicação aparece como não tomada em dias seguidos | 2 dias |
| MR03 | Últimas noites com menos sono que o habitual | menos de 6 h em 3 noites |
| MR04 | Horário de dormir variou muito na semana | amplitude de 2 h |
| MR05 | Humor num extremo da escala por dias seguidos | 3 dias |
| MR06 | Humor alternou entre extremos mais de uma vez na semana | 2 alternâncias |

Cada regra mora no próprio arquivo em `src/dominio/regras/`, com o próprio teste.

## Linguagem das mensagens

As mensagens são descritivas e nunca diagnósticas. "Suas últimas noites tiveram
menos sono que o habitual" descreve o registro. Não diz o que isso significa,
não sugere causa e não recomenda conduta.

Isso é deliberado: o sistema não é instrumento clínico, e o relatório traz
rodapé dizendo isso. A sinalização existe para a pessoa notar um padrão nos
próprios dados, não para interpretá-lo por ela.

## Limiares configuráveis

`GET /api/regras` e `PUT /api/regras/:codigo`. Cada regra pode ter o limiar
alterado, dentro do intervalo de 1 a 365, ou ser desligada.

## Base pessoal

`GET /api/regras/sugestoes` calcula a mediana das noites registradas e sugere um
limiar para a MR03 a partir do padrão da própria pessoa. A decisão de aplicar
fica com o usuário.

Três restrições que não são arbitrárias:

**Exige pelo menos 10 noites.** Abaixo disso não há padrão, há ruído.

**Usa mediana, não média.** Uma noite de 3 h ou de 12 h não deve arrastar a
referência.

**Nunca sugere abaixo do limiar padrão nem do valor já configurado.**
Personalizar só pode tornar a regra **mais** sensível.

Essa última é a mais importante, e a razão está em [Decisões de
projeto](Decisoes-de-projeto): uma referência que acompanha livremente o
comportamento aprende o episódio e para de sinalizar exatamente quando deveria.

## Persistência das sinalizações

A avaliação grava as sinalizações em `notificacao`, uma linha por regra por dia,
e o histórico fica em `GET /api/notificacoes`.

A avaliação é disparada pela leitura de `GET /api/alertas`. O agendador criado
para os lembretes **não** avalia regras. Completar isso é item de trabalho
futuro.
