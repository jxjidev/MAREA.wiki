# Ambiente de desenvolvimento

## O que você precisa

- Node 20 ou mais novo
- PostgreSQL 16 rodando local
- Git

## Primeira vez

```bash
git clone https://github.com/jxjidev/MAREA.git
cd MAREA/backend
npm ci
```

Crie o banco de desenvolvimento:

```bash
createdb marea_dev
```

Crie o arquivo `backend/.env`:

```
DATABASE_URL="postgresql://SEU_USUARIO@localhost:5432/marea_dev"
JWT_SEGREDO=gere-com-openssl-rand-hex-32
```

O `JWT_SEGREDO` precisa ter pelo menos 32 caracteres. Para gerar:

```bash
openssl rand -hex 32
```

Sem ele a aplicação sobe, mas o login responde 503.

Gere o cliente Prisma e aplique as migrações:

```bash
./node_modules/.bin/prisma generate
./node_modules/.bin/prisma migrate deploy
```

Suba:

```bash
npm run dev
```

A aplicação fica em http://localhost:3000.

## Armadilha mais comum

**`npm install` apaga o cliente Prisma gerado.** Toda vez que você instalar uma
dependência nova, rode `./node_modules/.bin/prisma generate` em seguida, senão a
suíte inteira quebra com `prisma.alguma_coisa is not a function`.

Use `./node_modules/.bin/prisma`, não `npx prisma`. O `npx` baixa a versão mais
recente publicada, que pode ser de um major incompatível com o projeto.

## Variáveis de ambiente

| Variável | Obrigatória | Para quê |
|---|---|---|
| `DATABASE_URL` | Sim | Conexão com o PostgreSQL |
| `JWT_SEGREDO` | Sim, para login | Assina o token de sessão. Mínimo de 32 caracteres |
| `CONTA_PUBLICA` | Não | E-mail isento do limite de tentativas. Ver [Autenticação e segurança](Autenticacao-e-seguranca) |
| `VAPID_PUBLICA` | Não | Chave pública do Web Push. Sem ela os lembretes ficam desligados |
| `VAPID_PRIVADA` | Não | Chave privada do Web Push |
| `VAPID_CONTATO` | Não | Contato exigido pelo protocolo VAPID |
| `PORT` | Não | Porta da API. Padrão 3000 |

## Testes

```bash
npm run test              # backend
npm run test:coverage     # backend com cobertura
npm run test:frontend     # frontend
npm run test:tudo         # os dois
```

Os testes de integração usam o **mesmo banco** apontado por `DATABASE_URL`, e
limpam o que criam. Confira que o `.env` aponta para o banco de desenvolvimento
antes de rodar: apontado para produção, a suíte apaga dados reais.

O `vitest.config.js` tem `fileParallelism: false`. Isso não é detalhe de estilo:
dois arquivos de teste tocam o banco, e em paralelo um apaga o que o outro acabou
de gravar. O sintoma era uma falha que aparecia e sumia sozinha.
