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


 
