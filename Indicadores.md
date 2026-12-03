# Indicadores

Situação em 3 de dezembro de 2026. A fonte formal é a §9.4 da RFC; esta página
resume e aponta como cada número foi obtido.

| Indicador | Meta | Situação |
|---|---|---|
| K1 Cobertura backend | ≥ 75% | 100% em 468 testes |
| K2 Cobertura frontend | ≥ 25% | 100% em 63 testes |
| K3 Tempo de resposta p95 | < 300 ms | 49,5 ms |
| K4 Tempo para um registro | < 30 s | 24 s, medição única do autor |
| K5 Interações por registro | ≤ 3 | Atendido |
| K6 Registro offline | 100% | **Não atendido** |
| K7 Lighthouse PWA | ≥ 90 | 100 |
| K8 Issues críticas | 0 | Nenhum Blocker, nenhum High |
| K9 Disponibilidade | ≥ 99% | 100% na janela observada |
| K10 SUS | ≥ 68 | 91,9 em 4 participantes |

## Como cada um foi obtido

**K1 e K2** vêm do relatório de cobertura do vitest, verificado no CI a cada
push.

**K3** vem do `GET /api/metricas`, instrumentação própria em produção, sobre 106
requisições reais.

**K4** é uma medição única do autor, não o teste cronometrado com usuários que a
§3 previa. Uma medição a 24 s, contra meta de 30 s, é margem estreita e não
sustenta afirmação de consistência.

**K6 não é atendido.** O registro offline não foi implementado, e a justificativa
está na §9.3 da RFC.

**K8** foi verificado no acervo completo do SonarCloud, não só no código novo. As
issues que restam são de severidade Medium e Low, e a maioria é uma regra de
nomenclatura de `catch` que colide com a decisão de escrever o código em
português.

**K9** é medido por observador externo, o UptimeRobot, porque verificador
hospedado na própria instância não registra a indisponibilidade dela. A janela
observada é curta e está nomeada na RFC.

**K10** é amostra de conveniência de quatro pessoas, nenhuma do público-alvo,
recrutadas entre conhecidos do autor. O valor indica ausência de barreiras
graves na interface, não satisfação com representatividade.

## O achado que não está na tabela

Um participante que atribuiu 95,0 de usabilidade respondeu que **não usaria a
aplicação diariamente**, porque provavelmente esqueceria.

Facilidade de uso e adesão ao registro diário são problemas diferentes, e o valor
do MAREA depende do segundo. Nenhum indicador da lista mede isso.
