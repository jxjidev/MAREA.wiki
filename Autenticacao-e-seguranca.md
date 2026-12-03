# Autenticação e segurança

Esta página diz o que está protegido **e o que não está**. A segunda parte é a
que importa quando alguém pergunta.

## O que protege hoje

**Transporte.** TLS com certificado Let's Encrypt e renovação automática. HSTS
com validade de 30 dias.

**Senha.** bcrypt com custo 10, que gera e embute um sal próprio por senha. Duas
contas com a mesma senha produzem hashes diferentes. Mínimo de 8 caracteres no
cadastro.

**Sessão.** Token assinado em HS256, guardado em cookie `httpOnly`, o que impede
o JavaScript da página de lê-lo, com `SameSite=Lax`, marca `Secure` sob HTTPS e
validade de 7 dias. O algoritmo é fixado na verificação, então um token
apresentado como não assinado é recusado.

**Autorização.** Todas as rotas sob `/api/` exigem sessão, com cinco exceções
deliberadas: `GET /api/saude`, de que o monitor externo depende, e as quatro
rotas de autenticação. Os dados são isolados por conta, com teste que grava em
duas e confere que nenhuma lê a outra.

**Enumeração de contas.** Senha errada e e-mail inexistente produzem a mesma
resposta e levam o mesmo tempo, porque uma comparação de hash é executada também
quando a conta não existe. Sem isso, a diferença de tempo denunciaria quais
endereços estão cadastrados.

**Força bruta.** Limite de tentativas por conta e por origem. Ver abaixo.

**Injeção de SQL.** Não existe consulta crua no projeto. Tudo passa pelo Prisma,
que parametriza.

**Cabeçalhos.** `helmet` com CSP, `X-Frame-Options`, `X-Content-Type-Options`,
`Referrer-Policy` e HSTS. O `X-Powered-By` está desligado.

Esses cabeçalhos valem para **todas** as respostas, inclusive a `index.html`.
Isso não era verdade quando eles subiram: o nginx servia os arquivos estáticos
direto do disco e só encaminhava `/api/` ao Express, então a CSP chegava nas
respostas JSON, onde ela quase não protege nada, e faltava no documento HTML,
que é o único lugar onde ela decide de onde o navegador pode carregar script.
Ver "O nginx encaminha tudo ao Express" nas decisões de projeto.

## Limite de tentativas

Janela de 15 minutos. Dez falhas por conta, sessenta por origem. Só falhas
contam, e o acerto zera o contador da conta.

Três decisões dentro disso:

**O contador por e-mail conta o endereço digitado, exista a conta ou não.** Se
só contasse para contas existentes, o próprio limite viraria enumerador.

**O acerto limpa o contador da conta, mas não o da origem.** Caso contrário um
atacante com uma conta válida própria zeraria o contador do IP a cada dez
tentativas.

**A conta de demonstração é isenta do limite por conta**, configurada em
`CONTA_PUBLICA`. A senha dela é pública por projeto, então o limite não protege
nada ali, e em compensação permitiria que dez erros de digitação trancassem a
demonstração. O limite por origem continua valendo para ela. Sem a variável
configurada, nenhuma conta é isenta.

O contador vive em memória, com teto de chaves e descarte das mais antigas, para
que ninguém faça o processo consumir memória tentando entrar com um milhão de
endereços inventados. Reinício do serviço zera a contagem.

## Exclusão de conta

`DELETE /api/auth/conta` apaga a conta e tudo que pertence a ela. O botão fica em
Perfil, atrás de uma confirmação que pede a senha.

**A exclusão é do banco, não do código.** As nove chaves estrangeiras que apontam
para `usuario` têm `ON DELETE CASCADE`, então remover a linha do usuário remove
sono, hidratação, humor, medicamentos, doses, configurações, notificações,
relatórios e inscrições de push, tudo na mesma transação. A alternativa seria
nove `deleteMany` no aplicativo, e essa lista envelhece: tabela nova entra e
ninguém lembra de incluir.

**O que garante que não envelheça.** Um teste varre o catálogo do PostgreSQL e
falha se qualquer chave estrangeira apontando para `usuario` deixar de apagar em
cascata, nomeando a tabela culpada. Outro cria uma conta com dados nas nove
tabelas e exige contagem zero em todas depois da exclusão.

**A senha é pedida de novo, mesmo com sessão ativa.** Quem tem o cookie já pode
fazer todo o resto, então a senha não é defesa contra atacante com sessão. Ela
defende contra duas outras coisas: o clique acidental, numa operação que não tem
desfazer, e a requisição forjada de outro site, enquanto não existir token CSRF.

**A conta de demonstração é recusada.** A senha dela é pública, e a checagem vem
antes da conferência da senha.

**Não há exclusão lógica.** Isso contrasta de propósito com
`desativarMedicamento`, que preserva o histórico de doses porque esse histórico é
dado do usuário e tem valor clínico. Aqui a LGPD exige que o dado deixe de
existir, e marcar `desativado = true` seria descumprir fingindo cumprir.

## O que NÃO protege

**A CSP aceita código embutido.** A página tem estilo e script embutidos e dezenas
de atributos `onclick`. A política fecha tudo em `'self'`, o que bloqueia script
externo injetado e conexão para fora, mas `script-src` ainda inclui
`'unsafe-inline'`. Ou seja, ela **não** protege contra injeção inline. Tornar a
política rigorosa exige extrair o script e trocar os `onclick` por ouvintes de
evento.

**Não há token CSRF.** O `SameSite=Lax` cobre o caso comum, porque o navegador
não envia o cookie numa requisição vinda de outro site, mas é mitigação, não
defesa em camadas.

**Não há verificação de e-mail.** Qualquer endereço serve para cadastrar.

**Não há recuperação de senha.** Quem esquece a senha perde a conta. A §5.1 da
RFC lista o serviço de e-mail como previsto e não implementado.

**Não há registro de acesso.** Sem trilha para auditoria nem para investigar
incidente.

**A senha definida direto no banco não passa pela política.** Trocar o hash via
SQL contorna a exigência de 8 caracteres. É operação administrativa, mas vale
saber.

**As dependências de desenvolvimento têm avisos.** O `npm audit` aponta seis,
todos em `prisma` e `vitest`, nenhum em pacote carregado pelo processo em
produção.

## A conta de demonstração

`demo@marea.app` é pública por decisão de projeto, com credenciais divulgadas
junto do trabalho, para que avaliadores e visitantes percorram a aplicação. Ela
guarda dados fabricados, não informação de pessoa nenhuma.

Se algum dia ela guardar dado real, essa decisão precisa ser revista junto com a
isenção do limite de tentativas.
