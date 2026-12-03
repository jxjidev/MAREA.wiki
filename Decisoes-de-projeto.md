# Decisões de projeto

Registro do que foi decidido, por quê, e o que cada decisão custa. A intenção é
que quem mexer no projeto no futuro, inclusive o autor daqui a seis meses, não
desfaça sem querer uma escolha que tinha razão de ser.

## Remover medicamento desativa, não apaga

As doses registradas apontam para o medicamento com `onDelete: Cascade`. Apagar
um medicamento apagaria junto todo o histórico de doses dele, e a aderência
calculada nos meses anteriores mudaria sozinha. Alguém que olhasse um relatório
antigo veria um número diferente do que viu antes.

Então remover marca `ativo: false`. O medicamento some da lista e o histórico
continua íntegro.

**Custa:** a tabela acumula registros inativos, e toda consulta de listagem
precisa lembrar do filtro.

## A janela do lembrete é igual ao intervalo do agendador

O agendador roda a cada 15 minutos e o lembrete considera uma dose atrasada
entre 0 e 15 minutos. Como janela e intervalo são iguais, exatamente um tique cai
dentro de cada janela, e a dose gera um lembrete só.

A alternativa seria guardar estado de "já avisei sobre esta dose hoje", com
tabela, escrita e limpeza. A igualdade entre janela e intervalo resolve sem
estado nenhum.

**Custa:** os dois valores ficam acoplados. Mudar o intervalo sem mudar a janela
causa lembrete repetido ou lembrete perdido, e o teste que cobre isso precisa ser
lido antes de mexer.

## A base pessoal nunca afrouxa o limiar

A sugestão de limiar de sono usa a mediana das noites da pessoa, mas o valor
sugerido nunca fica abaixo do padrão de população nem abaixo do que o usuário já
configurou.

A razão é específica deste domínio. Numa fase de sono reduzido prolongado, uma
referência que acompanha o comportamento desce junto com o quadro. A regra passa
a considerar quatro horas de sono como o normal daquela pessoa e **para de
sinalizar exatamente quando deveria sinalizar**. A referência aprenderia o
episódio.

Com o piso, personalizar só pode tornar a regra mais sensível.

**Custa:** para quem dorme pouco por escolha e está bem, a regra continua
avisando. Preferiu-se o falso positivo ao falso negativo.

## O humor usa moda, não média

A escala de humor é ordinal, de 1 a 5. Média de escala ordinal não significa
nada: a distância entre "triste" e "neutro" não é necessariamente igual à
distância entre "neutro" e "feliz". O relatório mostra o nível mais frequente e a
distribuição.

## `GET /api/alertas` devolve 500 quando o banco está fora

Seria mais simples devolver lista vazia. Mas lista vazia significa "não há
sinalização nenhuma", e isso é uma afirmação sobre a saúde da pessoa que o
sistema não tem como fazer com o banco fora.

Num aplicativo de monitoramento de saúde, silêncio por falha é pior que erro
visível.

## `GET /api/saude` não toca no banco

Ele responde se o processo está vivo. O monitor externo depende dele, e um
endpoint de saúde que consulta o banco deixa de responder justamente quando mais
se precisa saber o estado da máquina.

## Dias sem registro somem do gráfico, não viram zero

Zero litros de água é diferente de "não registrei". Plotar zero inventaria um
dado que não existe.

## Parâmetro com valor padrão: a estratégia e o que ela escondeu

Ao transformar a camada de dados de usuário único para múltiplos usuários, as 25
funções ganharam `usuarioId = USUARIO_DEMO` como parâmetro com valor padrão.
Isso permitiu que os testes existentes continuassem passando sem alteração, e a
mudança foi aditiva em vez de destrutiva.

**O custo apareceu.** Uma função intermediária, `anotarSinalizacoes`, recebeu o
identificador na chamada mas não na assinatura. O JavaScript ignora argumento
extra em silêncio, o valor padrão assumiu, e **as sinalizações de todos os
usuários passaram a ser gravadas na conta de demonstração**. Nenhum dos 435
testes falhou, porque o padrão fazia o código errado parecer certo. Quem
encontrou foi a análise estática, apontando "esta função espera 1 argumento, mas
2 foram fornecidos".

**A lição:** o passo final planejado, remover os valores padrão e tornar o
parâmetro obrigatório, não foi executado. Ele teria quebrado os testes em
qualquer ponto esquecido. Vale fazer.

## Deploy é manual

Houve um período em que o `deploy.sh` rodava por cron **a cada minuto**. Isso
publicava qualquer commit da `main` em até sessenta segundos, sem passar pelo
resultado do CI. Um commit com teste vermelho foi para produção assim.

O cron foi removido. O caminho certo é um job no Actions com `needs` no job de
testes, e isso é trabalho futuro.

## Arquivos de teste rodam em série

`fileParallelism: false` no vitest. Dois arquivos de teste tocam o mesmo banco, e
um deles limpa as tabelas no `afterAll`. Em paralelo, essa limpeza apagava o
registro que o outro acabara de criar, e o sintoma era uma falha que aparecia e
sumia sozinha entre execuções.

**Custa:** a suíte demora mais.

## O Sonar recebe a cobertura por artefato

O job de análise estática não instala dependências nem roda a suíte de novo. Ele
baixa o `lcov.info` produzido pelo job de testes.

Antes ele refazia tudo, e o `npm ci` dele morria baixando binários do Prisma,
depois de sete minutos tentando. Três execuções seguidas falharam por isso, sem
relação nenhuma com o código.

## A conta de demonstração é pública

Credenciais divulgadas junto do trabalho, para que avaliadores percorram a
aplicação sem obstáculo. Ela é isenta do limite de tentativas por conta, porque
a senha não é secreta e o limite só poderia ser usado para trancar a
demonstração.

**Condição:** vale enquanto a conta guardar dados fabricados. Com dado real, a
decisão precisa ser revista.

## A CSP aceita código embutido, e isso está escrito

A política fecha tudo em `'self'`, mas `script-src` inclui `'unsafe-inline'`,
porque a página tem script embutido e 28 atributos `onclick`. Isso bloqueia
script externo e conexão para fora, mas não protege contra injeção inline.

Existe teste que **afirma** essa limitação, justamente para que ninguém leia a
presença de uma CSP e conclua mais proteção do que existe.

## Erro de cliente devolve status de cliente

O tratador de erro respondia 500 para tudo, inclusive para corpo JSON
malformado, que é erro de quem chamou. Agora ele respeita o status quando o erro
já traz um na faixa 4xx.

## Testes que afirmam pouco

Dois casos apareceram no projeto e merecem atenção ao escrever teste novo:

Os testes de remoção faziam o POST de criação **sem verificar o resultado**.
Quando a criação falhava, o teste acusava o DELETE, que estava correto.

O teste "gera um PDF para um mês com uma única noite" verificava apenas que o
arquivo começa com `%PDF-` e tem mais de mil bytes. O gráfico saía **em branco**,
porque o traçado precisa de dois pontos, e o teste passava.

Nos dois casos o teste existia, era verde, e não garantia o que o nome prometia.

## Convenções

**Código em português.** Nomes de função, variável e arquivo seguem o domínio, em
português. Isso colide com uma regra do Sonar que espera `error_` no `catch`, e a
colisão é conhecida e aceita.

**Sem comentários no código.** O código deve se explicar pelos nomes. O que
precisa de explicação vai para esta wiki ou para a RFC.

**Sem travessão nos textos do projeto**, código e documentos.
