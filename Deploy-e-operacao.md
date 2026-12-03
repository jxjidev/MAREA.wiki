# Deploy e operação

## Onde fica

Instância EC2 na AWS, região sa-east-1, com Elastic IP fixo. O endereço público
usa nip.io, que resolve o IP a partir do próprio nome, o que permite ter
certificado TLS válido sem domínio registrado.

| Componente | Onde |
|---|---|
| Código | `/home/ubuntu/MAREA` |
| Variáveis | `/home/ubuntu/MAREA/backend/.env` |
| Serviço | `systemctl status marea` |
| Nginx | `/etc/nginx/sites-available/marea` |
| Log do deploy | `/home/ubuntu/deploy.log` |
| Script de deploy | `/home/ubuntu/deploy.sh` |

## Como publicar

```bash
ssh ubuntu@18.229.105.19
~/deploy.sh
```

O script compara `HEAD` com `origin/main` e sai sem fazer nada se forem iguais.
Havendo commit novo, ele puxa, instala, gera o cliente Prisma, aplica migrações
pendentes e reinicia o serviço.

O deploy é **manual por decisão**. Houve um período em que ele rodava por cron a
cada minuto, o que publicava qualquer commit da `main` sem passar pelo CI. Ver
[Decisões de projeto](Decisoes-de-projeto).

## Conferência depois de publicar

```bash
curl -s -o /dev/null -w 'saude: %{http_code}\n' https://18.229.105.19.nip.io/api/saude
curl -s -o /dev/null -w 'protegida: %{http_code}\n' https://18.229.105.19.nip.io/api/sono
```

Esperado: `200` e `401`. O `401` na segunda é sinal de saúde, não de problema:
significa que a autenticação está valendo.

## Quando alguma coisa quebra

**O serviço está de pé?**

```bash
systemctl status marea
sudo journalctl -u marea --since '1 hour ago' --no-pager | tail -40
```

O journal mostra apenas o arranque do processo e os tiques do agendador de
lembretes. **A aplicação não registra requisições em log.** Isso já custou uma
investigação: um usuário relatou falha ao salvar e não havia rastro nenhum.
Agregação de log é um item em aberto.

**Houve erro de servidor?**

```bash
curl -s -c /tmp/s.txt -o /dev/null -X POST https://18.229.105.19.nip.io/api/auth/login \
  -H 'Content-Type: application/json' -d '{"email":"demo@marea.app","senha":"SENHA"}'

curl -s -b /tmp/s.txt https://18.229.105.19.nip.io/api/metricas | python3 -m json.tool
```

O `/api/metricas` devolve latência por rota e contagem de erro. **Atenção ao que
esse contador significa:** ele conta apenas falhas de servidor, 5xx. Resposta
400, 401 ou 429 aparece como sucesso. Zero erros ali não quer dizer que nenhuma
requisição falhou.

**O banco está respondendo?**

```bash
sudo -u postgres psql -d marea_prod -c 'select count(*) from usuario;'
```

O `/api/saude` responde 200 mesmo com o banco fora, de propósito: ele existe para
dizer se o processo está vivo, e é disso que o monitor externo depende.

## Monitoramento

Monitor externo no UptimeRobot, verificando `GET /api/saude` a cada 5 minutos a
partir da América do Norte, com alerta por e-mail.

O tempo de resposta que o monitor mostra, na casa dos 600 ms, não é comparável ao
indicador K3, que fica abaixo de 50 ms. O monitor mede a ida e volta completa
entre continentes, com rede e TLS. O K3 mede o processamento dentro do servidor.

## Tarefas agendadas

| Quando | O quê |
|---|---|
| 09:00 UTC, diário | `repovoar.py`, que repõe os dados de demonstração |
| A cada 15 min, dentro do processo | Verificação de doses não registradas, para enviar lembrete |

O agendador de lembretes vive no processo da API, não em cron. Reinício do
serviço zera a fase do intervalo.

## Certificado

Renovação automática pelo certbot, com timer do systemd. Para conferir:

```bash
systemctl list-timers certbot.timer
sudo certbot certificates
```

A aplicação envia HSTS com validade de 30 dias. Se a renovação falhar e o
certificado expirar, navegadores que já visitaram o site recusam a conexão
durante esse período. É o motivo de o prazo ser curto em vez de um ano.
