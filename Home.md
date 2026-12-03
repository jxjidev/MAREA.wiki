# MAREA

Aplicação web progressiva de automonitoramento diário para pessoas com Transtorno
Bipolar. Registra sono, hidratação, humor e medicação, avalia regras sobre esses
registros e devolve sinalizações, gráficos e um relatório mensal em PDF.

Projeto de Portfólio do 8º semestre de Engenharia de Software, Centro
Universitário Católica de Santa Catarina.

**Em produção:** https://18.229.105.19.nip.io
**Documento acadêmico:** [docs/RFC.md](https://github.com/jxjidev/MAREA/blob/main/docs/RFC.md)

## Por onde começar

| Se você quer | Vá para |
|---|---|
| Entender como o sistema é montado | [Arquitetura](Arquitetura) |
| Rodar o projeto na sua máquina | [Ambiente de desenvolvimento](Ambiente-de-desenvolvimento) |
| Publicar uma mudança ou investigar produção | [Deploy e operação](Deploy-e-operacao) |
| Entender o que dispara as sinalizações | [Motor de regras](Motor-de-regras) |
| Saber o que está protegido e o que não está | [Autenticação e segurança](Autenticacao-e-seguranca) |
| Entender por que algo foi feito assim | [Decisões de projeto](Decisoes-de-projeto) |
| Ver os números do projeto | [Indicadores](Indicadores) |

## Esta wiki e a RFC

A RFC é o documento acadêmico: contextualiza o problema, justifica as decisões
perante a literatura e presta contas dos indicadores. Esta wiki é o manual de
quem vai mexer no código: como rodar, como publicar, onde olhar quando algo
quebra, e por que as coisas são como são.

Quando as duas falarem do mesmo assunto, a RFC é a fonte para o que o projeto
**se propôs a fazer** e a wiki é a fonte para o que o sistema **faz hoje**.
