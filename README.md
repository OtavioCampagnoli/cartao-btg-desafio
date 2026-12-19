# Desafio de Cartão de Crédito — BTG

Material de estudo em Mermaid para o desafio de arquitetura. Os diagramas usam uma leitura inspirada em Event Storming: comandos representam intenções, eventos representam fatos ocorridos, políticas representam regras/reações e projeções mostram o estado consultado pelo cliente.

## Arquivos

- `01-regras-do-desafio.mmd` — critérios das ofertas, benefícios, resultado esperado e regra ainda não especificada.
- `02-casos-de-uso-event-storming.mmd` — três casos de uso: solicitar cartão, avaliar/processar proposta e consultar/comunicar status.
- `03-perguntas-e-decisoes.mmd` — perguntas de escala, disponibilidade, integração, falhas, privacidade e comunicação.
- PDFs e SVGs renderizados pelo Mermaid CLI para leitura e compartilhamento.

## Premissas e decisões em aberto

- Os limites “acima de” são estritos: renda/investimentos iguais ao limite não satisfazem o critério; conta com exatamente dois anos também não satisfaz “mais de 2 anos”.
- O cliente recebe um protocolo para acompanhar a proposta.
- Criação da conta cartão e ativação dos benefícios são etapas separadas e podem falhar independentemente.
- Para ilustrar o caminho feliz, o diagrama assume provisoriamente que benefícios válidos podem seguir mesmo se algum benefício selecionado for inválido. O produto precisa decidir se a proposta inteira deve ser recusada ou se o processamento parcial é aceito.
- A estratégia síncrona ou assíncrona depende de volume, picos, disponibilidade e latência dos sistemas consultados.
- Histórico e logs devem evitar dados pessoais sensíveis desnecessários; usar protocolo/referências e controle de acesso.

## Renderizar novamente

Na pasta deste material:

```bash
mmdc -i 01-regras-do-desafio.mmd -o 01-regras-do-desafio.pdf
mmdc -i 02-casos-de-uso-event-storming.mmd -o 02-casos-de-uso-event-storming.pdf
mmdc -i 03-perguntas-e-decisoes.mmd -o 03-perguntas-e-decisoes.pdf
```
