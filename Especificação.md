##  Fluxo Principal de Associação

1.  Ator: Funcionário recebe as informações passadas pelo novo convivente(Nome, nome da mãe e data de nascimento)
1.  Sistema: Sistema pesquisa se as informações recebidas não foram previamente associadas
1.  Sistema associa as informações do novo convivente

###  Fluxo Alternativo de Associação(Informações já associadas)

3. Sistemas: Sistema informa uma mensagem de erro "convivente já associado"
4. Sistema: Sistema volta para o passo 1

### Caso de Uso Específico
![Caso de Uso](https://cdn.discordapp.com/attachments/425776473299746816/636680523212652564/unknown.png)


### Telas do protótipo
![](https://cdn.discordapp.com/attachments/425776473299746816/636683809886044161/unknown.png)

***


## Fluxo Principal de Check-In

1. Ator: Funcionário seleciona qual serviço sera utilizado pelo convivente
1. Sistema: Sistema checa se ha vaga para a ação solicitada 
1. Sistema: Sistema abre a opção para a leitura do QR Code e mostra o numero de vagas disponíveis 
1. Ator: Funcionário escaneia o QR Code do convivente
1. Sistema: Sistema valida o QR Code
1. Sistema: Sistema salva a frequência da atividade sob o convivente em questão e decrementa o numero de vagas

### Fluxo Alternativo de Check-In Passo-2 (limite de vagas)

2. Sistema: Verifica que não ha vaga na ação solicitada 
3. Sistema: Sistema volta para o passo 1

### Fluxo Alternativo de Check-In Passo-5(QR Code invalido)

5. Sistema: Sistema checa a invalidade do QR Code apresentado
6. Sistema: Sistema volta para o passo 4

### Fluxo Alternativo de Check-In Passo-1(Opção oficina selecionada)

1. Ator: Funcionario solicita a opcao oficina
2. Ator: Funcionario seleciona a oficina desejada pelo convivente
3. Sistema: Sistema abre a opção para a leitura do QR Code e mostra o numero de vagas disponíveis 
4. Sistema: Sistema volta para o passo 4



### Caso de Uso Específico

![caso de uso - check in](https://cdn.discordapp.com/attachments/425776473299746816/645330106553991178/unknown.png)

### Telas do protótipo

![](https://cdn.discordapp.com/attachments/425776473299746816/636683955403489300/unknown.png)

***


## Fluxo Principal de Encaminhamento

1. Ator: Funcionário escolhe o centro de acolhimento 
2. Sistema: Sistema abre a opção para a leitura do QR Code e mostra o numero de vagas disponíveis 
3. Ator: Funcionário escaneia o QR Code do convivente
4. Sistema: Sistema valida o QR Code
5. Sistema: Sistema mostra a localização do local e as informações do convivente 

Fluxo Alternativo de Acolhimento Passo-4(QR Code invalido)

4. Sistema: Sistema checa a validade do QR Code apresentado
5. Sistema: Sistema volta para o passo 1

### Caso de Uso Específico

![caso de uso - encaminhamento](https://cdn.discordapp.com/attachments/425776473299746816/636680643874390036/unknown.png)
### Telas do Protótipo

![](https://cdn.discordapp.com/attachments/425776473299746816/636684045757054978/unknown.png)
