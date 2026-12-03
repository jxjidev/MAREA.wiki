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
parâmetro obrigatório, ficou pendente. Ele teria quebrado os testes em qualquer
ponto esquecido.

**Feito depois, e com uma correção de rota.** Remover o valor padrão sozinho
pioraria a situação. No Prisma, um campo `undefined` dentro de um `where` não
filtra por nada: ele é **removido do filtro**, e
`findMany({ where: { usuarioId: undefined } })` devolve as linhas de todos os
usuários. O valor padrão ao menos confinava o esquecimento a uma conta. Então as
25 funções perderam o padrão e ganharam `exigirUsuario(usuarioId)` como primeira
linha, que lança erro quando o identificador não vem. O esquecimento virou
exceção imediata em vez de consulta sem filtro.

No mesmo movimento, `servicos/push.js` ganhou `CONTA_DOS_LEMBRETES`. O agendador
sempre atendeu somente a conta de demonstração, mas por omissão, apoiado no valor
padrão. Agora é declaração, com teste verificando qual conta ele consulta.

**E o parametro obrigatorio achou mais do que se esperava.** Três testes
falharam de imediato, porque chamavam `anotarSinalizacoes` com um argumento só.
O motivo da falha, porém, era pior que a falha. A função tem um `try/catch` que
devolve 0, para que uma falha de escrita no histórico não derrube a listagem de
alertas. Esse `catch` engolia também o erro da guarda, transformando um erro de
programação em "nenhuma sinalização gravada", em silêncio. A validação subiu para
antes do `try`, e a guarda mudou de lugar: virou `dominio/usuario.js`, importada
tanto pela camada de dados quanto pelo `app.js`, em vez de duas cópias.

Havia ainda um teste chamado "sem usuário informado, recai no padrão da camada de
dados". Ele afirmava exatamente o comportamento que estava sendo removido. Passou
a afirmar o oposto: que a operação é recusada e que a camada de dados não chega a
ser tocada.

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
porque a página tem script embutido e dezenas de atributos `onclick`. Isso
bloqueia script externo e conexão para fora, mas não protege contra injeção
inline. A contagem exata fica de fora deste texto de propósito: ela mudou na
primeira funcionalidade nova e ia envelhecer de novo.

Existe teste que **afirma** essa limitação, justamente para que ninguém leia a
presença de uma CSP e conclua mais proteção do que existe.

Há um efeito colateral que vale conhecer antes de mexer na página. O script é um
`<script type="module">`, e função declarada em módulo não vai para o escopo
global. Como `onclick` em atributo HTML só enxerga o global, existe um
`Object.assign(window, { ... })` no fim do arquivo listando as funções chamadas
pelos atributos. Quem acrescenta um botão e esquece dessa lista entrega um botão
que não faz nada, e nenhum teste de backend acusa. Tornar a CSP rigorosa elimina
os atributos e, junto com eles, a necessidade dessa lista.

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

## O nginx encaminha tudo ao Express

Os cabeçalhos de segurança subiram, e um `curl` na `/` não mostrou nenhum deles.
A causa: o nginx tinha `location /` servindo o `public/` do disco com
`try_files`, e só `location /api/` ia para o Express. O helmet nunca tocava na
`index.html`.

A CSP estava presente exatamente onde não serve, nas respostas JSON, e ausente
no documento HTML, que é o único lugar onde ela restringe o carregamento de
script.

Duas correções eram possíveis: repetir os cabeçalhos num `add_header` do nginx,
ou mandar o `location /` para o Express, que já serve o `public/` com helmet.
Escolhemos a segunda. A primeira criaria duas fontes para a mesma verdade, que
divergiriam na primeira mudança. A segunda mantém a política no repositório,
versionada e coberta por `app.cabecalhos.test.js`, que agora verifica a
`index.html` além dos arquivos estáticos.

O custo: o nginx entregava os estáticos com `sendfile`, direto do disco, e agora
eles passam pelo Node. Em escala isso pesaria. Com um usuário de demonstração e
quatro avaliadores, não.

Perdemos também o fallback `try_files $uri $uri/ /index.html`. Foi verificado
antes: não há `pushState` nem roteamento no cliente, todo caminho que o app usa
é arquivo real. O fallback só devolveria a página com status 200 numa URL
digitada errada, o que é pior que um 404 honesto.

O bloco de proxy virou `snippets/marea-proxy.conf`, incluído pelos quatro
`location`, em vez de quatro cópias das mesmas seis linhas.

## A conta é apagada de verdade, e a senha é pedida de novo

O RF16 exige exclusão definitiva dos dados. Duas decisões moldaram a
implementação.

A primeira foi deixar o apagamento com o banco. O schema já declarava
`ON DELETE CASCADE` em todas as chaves estrangeiras, de modo que remover a linha
de `usuario` leva embora as nove tabelas dependentes numa transação só. Escrever
nove `deleteMany` no aplicativo daria o mesmo resultado hoje e um resultado
errado depois, porque uma tabela nova não entra sozinha nessa lista. A cascata
entra, desde que a tabela nova a declare, e um teste que varre o catálogo do
PostgreSQL garante que ela declare.

A segunda foi exigir a senha mesmo numa rota já autenticada. Isso não protege
contra quem roubou o cookie, que já poderia fazer todo o resto. Protege contra o
clique acidental, numa operação sem desfazer, e contra requisição forjada de
outro site, enquanto o token CSRF não existe.

E a conta de demonstração não pode ser excluída. A senha dela é pública por
projeto, então sem essa trava qualquer pessoa apagaria a demonstração durante uma
avaliação.

**Não é exclusão lógica**, e o contraste com `desativarMedicamento` é proposital.
Lá o histórico de doses sobrevive porque é dado do usuário e tem valor clínico.
Aqui o requisito é o oposto: o dado precisa deixar de existir.

**O que o Prisma quase cobrou.** A função de remover usa
`deleteMany({ where: { id } })`, e o Prisma remove do filtro todo campo
`undefined`. Um `id` ausente deixaria o `where` vazio e apagaria a tabela de
usuários inteira, levando o banco junto pela cascata. É a mesma armadilha que
custou o vazamento de sinalizações, com um preço bem maior. A guarda
`exigirUsuario` entra na primeira linha, e um teste prova que a chamada é
recusada antes de tocar no banco.

## Convenções

**Código em português.** Nomes de função, variável e arquivo seguem o domínio, em
português. Isso colide com uma regra do Sonar que espera `error_` no `catch`, e a
colisão é conhecida e aceita.

**Sem comentários no código.** O código deve se explicar pelos nomes. O que
precisa de explicação vai para esta wiki ou para a RFC.

**Sem travessão nos textos do projeto**, código e documentos.
