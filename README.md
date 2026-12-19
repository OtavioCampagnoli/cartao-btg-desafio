# Desafio de cartão BTG

Material de estudo para o desafio de arquitetura.

Os diagramas usam ideias do Event Storming:

* Comandos mostram o que o sistema deve fazer.
* Eventos mostram o que aconteceu.
* Políticas mostram regras e reações.
* Projeções mostram o que o cliente consulta.

## Arquivos

* `01-regras-do-desafio.mmd`: ofertas, benefícios e resultados.
* `02-casos-de-uso-event-storming.mmd`: solicitação, avaliação, processamento e consulta.
* `03-perguntas-e-decisoes.mmd`: volume, disponibilidade, falhas e dados pessoais.
* `04-fluxo-completo.mmd`: fluxo de ponta a ponta com decisões principais.

## Regras

* Oferta A: renda acima de R$ 1.000.
* Oferta B: renda acima de R$ 15.000 e investimentos acima de R$ 5.000.
* Oferta C: renda acima de R$ 50.000 e conta corrente aberta há mais de 2 anos.
* Cashback e Pontos não podem ser usados juntos.
* Seguro viagem só está disponível na Oferta C.
* Sala VIP está disponível nas Ofertas B e C.
* O cliente deve ver o status, saber se o cartão foi criado e quais benefícios foram ativados.

Os valores são estritos. Por exemplo, renda de R$ 1.000 não atende ao critério da Oferta A.

## Premissas

* A conta corrente já existe.
* Cada proposta recebe um protocolo.
* Criar o cartão e ativar benefícios são etapas separadas.
* O rascunho segue com benefícios válidos. Produto deve confirmar se uma seleção inválida cancela toda a proposta ou apenas o benefício.
* Volume e tempo de resposta vão definir se o fluxo será síncrono ou assíncrono.
* Histórico e logs guardam apenas os dados necessários e protegem os dados pessoais.

## Renderizar com Mermaid CLI

```bash
mmdc -i 01-regras-do-desafio.mmd -o 01-regras-do-desafio.pdf
mmdc -i 02-casos-de-uso-event-storming.mmd -o 02-casos-de-uso-event-storming.pdf
mmdc -i 03-perguntas-e-decisoes.mmd -o 03-perguntas-e-decisoes.pdf
mmdc -i 04-fluxo-completo.mmd -o 04-fluxo-completo.pdf
```
