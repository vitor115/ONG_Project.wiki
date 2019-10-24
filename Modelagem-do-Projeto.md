***

## **Diagrama de Classe**
![Diagrama de Classes](https://cdn.discordapp.com/attachments/425776473299746816/636725629345333296/unknown.png)
## Classes:

* ONG: Órgão responsável pelos institutos de acolhimento, possuindo uma operação _CriarRestrições()_ já que é responsável pela organização e desenvolvimento de regras para serem aplicadas pelos funcionários nas instituições.

* Funcionário: Classe que deriva outras duas sub-classes(Assistente Social e Orientador), possuindo como atributos _RG, Nome e CPF_ para identificação da pessoa em que está trabalhando; Com uma operação de _AcessarHistórico()_ para que haja melhor controle e registro dos conviventes que escolheram se cadastrar no instituto.

* Orientador: Classe derivada de **Funcionário**, que herda a operação de _AcessarHistórico()_ e seus atributos(RG, Nome, CPF), possuindo novas operações independentes das anteriores, onde o orientador realiza _CheckIn(), AssociarVisitante(), DesenvolverOficina() e EncaminharParaCentro_.

* Assistente Social: Classe derivada de **Funcionário** que herda os atributos e operações presentes dentro do mesmo, assim como mantém uma relação com os conviventes presentes no instituto.  

* Convivente: Classe representando os conviventes do instituto(sendo associado ou não), possui o atributo _Identificador()_ para tentar generalizar os básicos de identificação de pessoas associadas ou não, também possuindo operações gerais para todos como _Alimentar-se(), RealizarHigienePessoal(), ParticiparDeOficina(), ReceberDoação()_.

* Associado: Classe derivada de **Convivente**, onde possui mais atributos(_Nome, data de nascimento e nome da mãe_) por ser alguém que utiliza o instituto mais de uma vez possuindo um "privilégio" por ser um associado ele tem a possibilidade de fazer o empréstimo de um livro.

* Não Associado: Classe derivada de **Convivente**, possui o mesmo atributo e operações do mesmo citado, porém tendo a operação _Associar-se()_ abrindo a possibilidade de se tornar um convivente cadastrado.

***

## **Diagrama de caso de uso**

![](https://cdn.discordapp.com/attachments/425776473299746816/628401978011025408/Modelo_Caso_de_Uso.jpg)
***
![](https://cdn.discordapp.com/attachments/425776473299746816/636686136559009812/unknown.png)

## Atores:

* Convivente: convivente são todos os usuários da Ong, que podem utilizar diversos serviços oferecidos como participar das refeições, utilizar o chuveiro, tanque de larvar roupa, participar das oficinas, receber doações e ter uma assistência social.

* Não associado: é um convivente que pode se associar para ter privilégios nos serviços oferecidos além de ganhar acesso a livros.

* Associado: É um convivente que além de poder usufruir alguns serviços ele tem também acesso a livros.

* Voluntario: São umas das pessoas que podem desenvolver oficinas para os conviventes.

* Orientador: são os funcionários responsáveis pelo funcionamento da ong. Associando conviventes, criando restrições para os mesmos, fazer seu encaminhamento para centros de acolhimentos, além de poderem desenvolver oficinas.

* Assistente social: pessoa responsável pelo acompanhamento dos conviventes.


