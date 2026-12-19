# Roteiro de estudo para o desafio de cartões

Use este roteiro para se preparar para conversar sobre o diagrama. A meta é explicar as decisões com clareza, sem decorar cada caixa.

## 1. Revise as regras

Explique sem consultar o diagrama:

* Oferta A: renda acima de R$ 1.000.
* Oferta B: renda acima de R$ 15.000 e investimentos acima de R$ 5.000.
* Oferta C: renda acima de R$ 50.000 e conta corrente aberta há mais de 2 anos.
* Cashback e Pontos não podem ser combinados.
* Seguro viagem só está disponível na Oferta C.
* Sala VIP está disponível nas Ofertas B e C.

Os limites são estritos. Por exemplo, renda de exatamente R$ 1.000 não atende à Oferta A.

## 2. Conte a jornada do cliente

Pratique esta sequência:

1. O cliente envia dados, oferta e benefícios desejados.
2. O sistema valida os dados e cria um protocolo.
3. A elegibilidade da oferta é avaliada.
4. Os benefícios são validados para a oferta e entre si.
5. A conta cartão é criada.
6. Os benefícios válidos são ativados.
7. O status e o resultado são registrados e comunicados.
8. O cliente consulta a proposta pelo protocolo.

## 3. Explique os casos de uso

### Solicitar cartão

Recebe os dados e as escolhas do cliente, valida o formato e registra a proposta. Se os dados estiverem corretos, devolve um protocolo.

### Avaliar e processar

Confere a oferta, valida os benefícios, cria a conta cartão e ativa os benefícios permitidos.

### Consultar e comunicar

Mostra o estado atual, informa se o cartão foi criado e lista os benefícios que foram ativados.

## 4. Entenda os eventos

Eventos registram fatos que já ocorreram:

* `PropostaRecebida`: a solicitação foi registrada.
* `ElegibilidadeAprovada`: a oferta atende aos critérios.
* `CartaoCriado`: a conta cartão foi criada.
* `BeneficioAtivado`: um benefício foi ativado.
* `PropostaPendente`: há uma etapa que precisa de nova tentativa ou análise.
* `PropostaConcluida`: o processamento terminou.

A criação do cartão e a ativação dos benefícios são eventos diferentes. O cartão pode ser criado mesmo que um benefício falhe.

## 5. Pratique cenários de falha

### A oferta não é elegível

A proposta é recusada, o motivo fica registrado e o cliente recebe o status.

### A criação do cartão falha

O cartão não deve aparecer como criado. A proposta fica pendente ou falha, conforme a regra definida pelo produto. Uma nova tentativa não deve criar duplicidade.

### Um benefício falha

O cartão pode continuar criado. O sistema registra quais benefícios foram ativados e quais falharam. O status precisa deixar esse resultado parcial claro.

### A mesma solicitação chega novamente

Use um identificador da proposta ou uma chave de idempotência para evitar criar outro cartão ou ativar duas vezes o mesmo benefício.

## 6. Pense em dados e histórico

Esteja pronto para explicar que:

* Dados pessoais só devem ser acessados por quem precisa deles.
* Logs e eventos devem evitar dados pessoais completos.
* O protocolo pode identificar a proposta no histórico.
* O histórico registra mudanças de estado e resultados das etapas.
* O cliente recebe apenas as informações necessárias para acompanhar o pedido.

## 7. Prepare as perguntas em aberto

Não invente respostas para o que o desafio não definiu. Explique o que você confirmaria:

* Benefício inválido cancela toda a proposta ou apenas aquele benefício?
* Se a criação do cartão falhar, haverá nova tentativa automática ou análise manual?
* Se um benefício falhar, qual status o cliente deve ver?
* Qual é o volume diário e por minuto? Existem picos?
* O sistema precisa operar 24 horas por dia, todos os dias?
* Qual tempo de resposta é esperado?

Volume, picos e tempo de resposta ajudam a decidir se o processamento deve ocorrer na mesma chamada ou em segundo plano. Sem esses dados, evite assumir filas ou microsserviços como necessidade.

## 8. Perguntas prováveis na entrevista

**Você usaria processamento síncrono ou assíncrono?**

Eu confirmaria o tempo de resposta esperado, o volume, os picos e a latência dos sistemas envolvidos. Para uma operação rápida, a resposta síncrona pode ser suficiente. Se o processo demorar ou depender de sistemas instáveis, eu aceitaria a solicitação com um protocolo e atualizaria o status durante o processamento.

**Como evita criar cartões duplicados?**

Usaria uma chave idempotente ou o identificador da proposta. Uma repetição da mesma solicitação deve retornar o estado já conhecido, sem criar outro cartão.

**O que acontece se um benefício falhar?**

O cartão pode continuar criado. Eu registraria o resultado de cada benefício, mostraria o estado parcial ao cliente e definiria com o produto como retomar a ativação.

**Por que separar a criação do cartão da ativação de benefícios?**

São etapas com resultados e falhas diferentes. Separá-las permite saber com precisão o que já foi concluído e retomar apenas o que falta.

**O que faria com uma combinação inválida de benefícios?**

O sistema precisa validar a combinação antes da ativação. O desafio não define se isso cancela toda a proposta ou permite seguir com os benefícios válidos. Eu destacaria essa decisão para Produto.

## 9. Faça uma apresentação curta

Tente explicar o fluxo em três a cinco minutos, sem ler o diagrama. Use esta ordem:

1. Regras das ofertas e benefícios.
2. Casos de uso e etapas principais.
3. Estados e eventos importantes.
4. Falhas e retomada do processo.
5. Dados pessoais e histórico.
6. Perguntas que precisam de resposta antes de escolher detalhes de escala.

Uma forma de explicar uma premissa:

> “O enunciado não define esse comportamento. Para desenhar o fluxo, assumi X. Se Y acontecer, registro o estado e informo o cliente. Confirmaria essa regra com Produto.”

## 10. Checklist antes da conversa

* Consigo explicar cada regra sem olhar para o arquivo?
* Sei diferenciar comando, evento, política e projeção?
* Consigo explicar o que acontece quando uma etapa falha?
* Deixei claras as premissas e as decisões em aberto?
* Evitei propor infraestrutura antes de conhecer volume e latência?
