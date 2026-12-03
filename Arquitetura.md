# Arquitetura

## Visão geral

```
navegador (PWA)  ->  Nginx  ->  Node/Express  ->  PostgreSQL
                      TLS       systemd          Prisma
```

Uma única instância EC2 hospeda tudo. O Nginx termina o TLS e encaminha para a
API na porta 3000. O systemd mantém o processo de pé. O PostgreSQL roda na mesma
máquina.

## Tecnologias e por que cada uma

| Camada | Escolha | Razão |
|---|---|---|
| Interface | JavaScript puro, módulos ES, sem framework | O app tem poucas telas e muita regra. Framework traria build, dependências e superfície de atualização sem resolver nada que exista aqui. |
| Service Worker | Escrito à mão | Controle explícito sobre o que é cache-first e o que é network-first. Ver a seção de cache abaixo. |
| API | Node com Express 5 | Express 5 propaga rejeição de promessa para o tratador de erro, o que simplifica as rotas assíncronas. |
| Banco | PostgreSQL com Prisma 7 | Tipagem do cliente gerado e migrações versionadas. Usa `@prisma/adapter-pg`, então o cliente em execução não depende do motor em Rust. |
| Relatório | pdfkit | Gera o PDF em fluxo, sem navegador headless. |
| Notificação | web-push | Protocolo padrão de Web Push, com chaves VAPID. |
| Senha | bcryptjs | Puro JavaScript, não precisa compilar. Evita falha de `node-gyp` na instância pequena. |
| Sessão | jsonwebtoken | Token assinado, sem tabela de sessão e sem perder sessão a cada deploy. |

## Organização do backend

```
src/
  app.js            rotas e middlewares
  servidor.js       sobe o processo e o agendador de lembretes
  dominio/          regra de negócio pura, sem banco e sem HTTP
    motor.js        avalia as regras MR01 a MR06
    regras/         uma regra por arquivo
    base.js         base pessoal de sono e sugestão de limiar
    configuracao.js limiares, validação e mesclagem
    notificacao.js  agrupamento e deduplicação das sinalizações
    lembrete.js     quais doses estão em janela de lembrete
    senha.js        hash e validação de senha e e-mail
    sessao.js       token, cookie e detecção de conexão segura
    tentativas.js   limite de tentativas de entrada
    metricas.js     coletor de latência por rota
    relatorio.js    resumo mensal
    formato.js      formatação e geometria do gráfico
    pdf.js          composição do PDF
  dados/            acesso ao banco, uma função por operação
  servicos/         integrações externas (push)
```

A divisão que importa é entre `dominio/` e o resto. Nada em `dominio/` importa
Prisma, Express ou qualquer biblioteca de infraestrutura. Por isso essas funções
são testáveis sem banco e sem servidor, e por isso o tempo é sempre passado como
argumento em vez de lido do relógio: dá para testar uma janela de quinze minutos
sem esperar quinze minutos.

## Isolamento por conta

Toda tabela de registro tem `usuarioId`, e as chaves únicas são compostas com
ele. As 25 funções de `dados/registros.js` recebem o identificador do usuário, e
o `app.js` passa o usuário da sessão em todas as chamadas.

Existe teste que grava em duas contas e confere que nenhuma lê o registro da
outra. Ver [Decisões de projeto](Decisoes-de-projeto) para o que essa estratégia
custou.

## Cache do Service Worker

Duas estratégias convivem, e misturá-las causa um bug específico que já aconteceu
neste projeto:

- `index.html` é **network-first**. Mudança na página chega sem precisar de nada.
- Os módulos em `app/` são **cache-first**. São rápidos, mas ficam presos à versão.

Consequência prática: **qualquer alteração em `public/app/calculos.js` exige
subir a constante `VERSAO` no `sw.js`**. Sem isso, quem já tem o app instalado
recebe o HTML novo com o módulo antigo, e a tela quebra de um jeito que não
aparece em nenhum teste.
