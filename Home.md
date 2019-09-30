# Bem Vindo à wiki do Projeto Inforedes!

## **Apresentação dos integrantes**


* **Vitor Ravacci Nunes de Oliveira:** Estagiário na empresa _Tembici_ e Estudante de Ciência da Computação na Universidade Presbiteriana Mackenzie


* **Pedro Joanini Cardoso:** Monitor de Matemática Discreta e Estudante de Ciência da Computação na Universidade Presbiteriana Mackenzie


* **Lucas Toneto Pires:** Ex Monitor de Algoritmos de Programação e Estudante de Ciência da Computação na Universidade Presbiteriana Mackenzie


***

 

# Sobre o Projeto

## **Inforedes** 

A **Inforedes** atualmente é uma empresa que trabalha na área social, focada em desenvolver projetos de integração com a sociedade, educacionais e de apoio a populações carentes que vivem na margem da sociedade.


***

## **Missão/Visão e Valores**
 A **missão** que a empresa carrega é, contribuir para o desenvolvimento humano, seja ele social educacional e até cultural, com o objetivo de fortalecer as estruturas familiares e promover uma vida digna para todas as pessoas, tudo isso através de todo apoio possível, seja ele público, privado, nacional e internacional em projetos que promovem a sustentabilidade e responsabilidade social.

 Tendo como **visão** ser modelo de instituição protagonista em fazer tais tipos de ações que revertem o quadro de marginalização social que carrega-se atualmente.

 Os **valores** da empresa está no compromisso, sustentabilidade, na ética, nos negócios, nas redes e empreendedorismos sociais e na transparência; Tornando assim o processo empresarial muito mais claro e prevendo que todas acoes tomadas pela empresa carregarão junto de si os valores éticos e morais.

***

## **Divisão e Organização Interna**

 **Inforedes** Se divide em áreas de atuação interna, sendo o gestor de todos eles o presidente, e sub gestores que cuidam das áreas divididas em: Conselho Estatuário, Conselho Executivo, Conselho dos Membros Honorários, que são responsáveis respectivamente pelo, Núcleo de captação de recursos, Núcleo Administrativo Financeiro (Dividido em Departamento Pessoal e Marketing) e Núcleo Pedagógico e Metodológico de Elaboração de Projetos.

 O conselho Estatuário fica responsável por observar e avaliar quais serão as necessidades financeiras e demais recursos que serão necessários para a execução dos projetos sociais, gerenciando o Núcleo de Captação de recursos para encontrar parcerias que gerem todos os recursos necessários.

* O conselho Estatuário fica responsável por observar e avaliar quais serão as necessidades financeiras e demais recursos que serão necessários para a execução dos projetos sociais, gerenciando o Núcleo de Captação de recursos para encontrar parcerias que gerem todos os recursos necessários.

* O conselho executivo é o responsável por gerir o órgão interno da empresa, fazendo assim que o Núcleo Administrativo Financeiro execute tanto acoes internas, como o departamento pessoal, gestão de pessoas e RH; Quanto externas, que é tratar a imagem da empresa e alcançar os públicos alvos com o Departamento de Marketing.

* O conselho de Membros Honorários é responsável por gerir o Núcleo Pedagógico e Metodológico de elaboração de projetos, sendo desses o objetivo de elaborar os projetos que alcancem o máximo de pessoas possíveis e ajude a maioria delas usando um método fácil e que abranja os conhecimentos já obtido por elas.

### Organograma

![Organograma Inforedes](https://cdn.discordapp.com/attachments/621831879401799720/621841940396244993/unknown.png)


## **Parcerias**
Os projetos sociais que a ONG executa hoje, necessita de vários recursos para gerar esse tão grande impacto social, para isso ela interage com diversos parceiros como o a Prefeitura da Cidade de São Paulo, o FUMCAD (Fundo Municipal dos Direitos da Criança e do Adolescente) e demais empresas Privadas.


***


# **Reunião com os representantes da ONG**


# **Pessoas envolvidas**

* Orientado
  * Nome
  * RH
  * CPF
* Voluntário
  * Nome
  * CPF
  * RH
* Convivente
  * Associado
    * Obrigatório: Identificador, nome, data de nascimento e nome da mãe
  * Não associado
    * Identificador


# **Procedimentos após a chegada de um novo indivíduo:**


1. O indivíduo em questão primeiramente é abordado pelos orientadores presentes no local na sua hora de chegada
1. É realizada uma triagem(PIA Plano Individual de Atendimento) para ter o mínimo de informações e necessidades do indivíduo
1. É emitida uma carteirinha(Nome/Data de Nascimento/Nome dos parentes de 1º grau) para a sua melhor identificação e circulação dentro da ONG(mas pode-se criar uma carteirinha temporária para quem não pretende comparecer na ONG mais de uma vez) 
1. Gera-se um QR Code permitindo sua entrada e registro no banco de dados na ONG



# **Eventos Diários dentro da ONG**

* Café da manhã(Limite de 100 pessoas)
* Banho/Lavagem de roupas(9:30 ou 14:00 - Limite de 15 pessoas por horário)
* Atendimento Social (9:00)
* Almoço(11:30 - Limite de 300 pessoas)
* Oficinas(Horário/Número de vagas/Responsável pela oficina)
* Biblioteca(Identificação da pessoa que está com a posse temporária do livro e a identificação individual de cada livro)
* Encaminhamento do Centro de Acolhidos(podendo ser livre ou associado à ONG/necessita-se informar o Centro de Acolhidos que era associado)
* Arrecadamento de doações(Produto/Doador que recebe recibo ou não/Conveniente associado)
* Reforço das restrições existentes 



***

## **Diagrama de Classe**

"foto do diagrama de classes"

## Classes:

* ONG: Órgão responsável pelos institutos de acolhimento, possuindo uma operação _CriarRestrições()_ já que é responsável pela organização e desenvolvimento de regras para serem aplicadas pelos funcionários nas instituições.

* Funcionário: Classe que deriva outras duas sub-classes(Assistente Social e Orientador), possuindo como atributos _RG, Nome e CPF_ para identificação da pessoa em que está trabalhando; Com uma operação de _AcessarHistórico()_ para que haja melhor controle e registro dos conviventes que escolheram se cadastrar no instituto.

* Orientador: Classe derivada de **Funcionário**, que herda a operação de _AcessarHistórico()_ e seus atributos(RG, Nome, CPF), possuindo novas operações independentes das anteriores, onde o orientador realiza _CheckIn(), AssociarVisitante(), DesenvolverOficina() e EncaminharParaCentro_.

* Assistente Social: Classe derivada de **Funcionário** que herda os atributos e operações presentes dentro do mesmo, assim como mantém uma relação com os conviventes presentes no instituto.  

* Convivente: Classe representando os conviventes do instituto(sendo associado ou não), possui o atributo _Identificador()_ para tentar generalizar os básicos de identificação de pessoas associadas ou não, também possuindo operações gerais para todos como _Alimentar-se(), RealizarHigienePessoal(), ParticiparDeOficina(), ReceberDoação()_.

* Associado: Classe derivada de **Convivente**, onde possui mais atributos(_Nome, data de nascimento e nome da mãe_) por ser alguém que utiliza o instituto mais de uma vez possuindo um "privilégio" por ser um associado ele tem a possibilidade de fazer o empréstimo de um livro.

* Não Associado: Classe derivada de **Convivente**, possui o mesmo atributo e operações do mesmo citado, porém tendo a operação _Associar-se()_ abrindo a possibilidade de se tornar um convivente cadastrado.


 

