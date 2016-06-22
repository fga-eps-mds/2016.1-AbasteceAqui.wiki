# 1. Planejamento Da Sprint
## 1.1 Papéis

![Imgur](http://i.imgur.com/MFwmsF5.png)

## 1.2 Backlog da Sprint

![Imgur](http://i.imgur.com/4fhzQws.png)

## 1.3 Histórias de Usuário (US) / Histórias Técnicas (TS)

### US01: Determinar rota para melhor abastecimento, entre dois munícipios - 13 Pontos

![](https://lh3.googleusercontent.com/-PsmdRaRKfyw/V1l9CAh3tgI/AAAAAAAAAcs/FGWxYMpaHlgomgYqd-V9qSsQ_UIIMgOkACCo/s639/Us01.PNG)

### TS01: Refatorar o Parser - 8 Pontos

**Eu Como** Desenvolvedor

**Desejo** refatorar o parser.

**Para** que a base de dados seja atualizada constantemente

Responsáveis: **Victor Henrique e Anderson Silva**

### TS04: Pesquisar e configurar a gem cucumber (teste funcional) - 2 Pontos

**Eu Como** Desenvolvedor

**Desejo** pesquisar e configurar o cucumber

**Para** a automação de testes funcionais

Responsáveis: **Thiago Lima e Marco Antônio**

### TS05: Atuar como Scrum Master - 3 Pontos

**Eu Como** Gerente

**Desejo** atuar como scrum master

**Para** garantir que as práticas do scrum serão respeitadas.

### TS06: Atuar como Product Owner - 2 Pontos

**Eu Como** Gerente

**Desejo** atuar como P.O.

**Para** garantir que o produto esteja de acordo com a visão do cliente.

### TS07: Atuar como Tracker - 5 Pontos

**Eu Como** Gerente

**Desejo** atuar como tracker

**Para** garantir a qualidade do projeto.

# 2. Resultados
## 2.1 EVM
![](http://i.imgur.com/zRxVCKd.png)

### 2.1.1 Descrição dos Resultados

* Nessa Sprint, uma história (US01), deixou de ser agregada, com isso, obtivemos uma diferença entre o valor agregado, planejado e real. 

* Porém, a equipe definiu que apesar de uma história não tenha sido agregada completamente, existiu um esforço relacionado a ela.

* Com isso definido, foi decidido pela equipe e os desenvolvedores da história que foram terminados 5 pontos dos 13 planejados para a mesma.

* Por esse motivo os pontos agregados foram 20 e os pontos completos reais, foram 25. A partir disso existiu a diferença entre o valor agregado e o real. Já que realmente existiu trabalho referente a história, mas a mesma não foi entregue ao "cliente".

## 2.2 Burndown
![](http://i.imgur.com/MIYT6fo.png)

### 2.2.1 Descrição dos resultados

* Observando o gráfico acima referente a essa sprint, se considerarmos a reta ideal(linha azul), podemos observar que a equipe não distribuiu os pontos de maneira uniforme durante os dias da sprint, concluindo a maioria dos pontos apenas no início e no final da mesma. E também podemos observar que ficou um débito de 8 pontos referente a US01.

## 2.3 Velocity
![](https://lh3.googleusercontent.com/-IU76dxjODtE/V1nH5476nYI/AAAAAAAAAdM/JE8VIXm0U7k9FAtaTzT2ip12jSHi32BhgCCo/s599/velocity1.png)]

### 2.3.1 Descrição dos resultados

* Como o velocity é a média dos pontos concluídos entre as sprints, e no caso temos apenas uma sprint , o velocity foi exatamente 25 pontos, que foi o número de pontos concluídos nessa sprint. Ou seja, analisando inicialmente e talvez equivocadamente, 25 pontos é o número de pontos que a equipe entrega em média por Sprint de acordo com esta análise.

# 3. Quadros 
## 3.1 Conhecimento
![](http://i.imgur.com/R3PhEfC.png)
## 3.2 Pareamento
![](http://i.imgur.com/EDD0naf.png)
## 3.3 Freqüência
![](http://i.imgur.com/pOJUxtv.png)
## 3.4 Retrospectiva
![Imgur](http://i.imgur.com/rOObtG0.png)

# 4. Qualidade - Métricas
## 4.1 Saikuro
* Segue a ordem das classes que possuem maior complexidade e número de linhas:
![Classes](http://i.imgur.com/nCInjFt.png)

* Seguem os métodos de maior complexidade e número de linhas:
![Methods](http://i.imgur.com/ugrSLXg.png)

* Seguem os arquivos onde se situam maior complexidade e número de linhas:
![Arquivos](http://i.imgur.com/upQgvHg.png)

### 4.1.1 Descrição dos resultados
* É notorio que não deverá haver refatoramento posterior nas classes e dos métodos listados. Sendo as classe **"SearchController"** e **"State"** que possuem a maior quantidade de linhas e complexidade (9), entretanto o indicador utilizado pela equipe é de que quando a complexidade de um método chega ao nível 7 é preocupante, e deverá haver rafatoração, ou seja, a classe toda possuindo 9, a maioria dos métodos estão com baixa complexidade (em média 3), bem abaixo do indicador proposto. 

* Porém caso a equipe queira refatorar mesmo assim o código com intuito de abaixar ainda mais a complexidade dos métodos, existem alguns métodos prioritários a refatoração, sendo eles o **"self.search_county_research"** presente na classe **"County"** e o método **"self.calculate"** presente na classe **"Calculator"**, pois ambos tem complexidade e números de linhas mais elevados.

## 4.2 Rails Best Practices
![Rails Best Practices](http://i.imgur.com/U6WdANS.png)

### 4.2.1 Descrição dos resultados
* Com a coleta desta métrica, percebeu-se que existem possíveis 17 arquivos a serem refatorados no projeto, para que estejam de acordo com as melhores práticas do Rails, entre estes arquivos estão helpers, views e migrations. Provavelmente, existirá uma nova história técnica para esta refatoração na Sprint seguinte, a Sprint 1. É possível perceber que existem muitas refatorações fáceis de serem feitas, pois se tratam apenas de identação de código.

## 4.3 Cobertura (Rspec)
![Cobertura](http://i.imgur.com/ibvGLD2.png)

### 4.3.1 Descrição dos resultados
* O time conseguiu manter a cobertura de testes no código em 100%, algo que já havia sido alcançado na primeira release com a metodologia tradicional. A cobertura de código é a métrica que está sendo tratada como prioritária, ou seja, o código é sempre refatorado pela equipe, de modo que a cobertura atinja o seu máximo. Desta forma, não será necessária a introdução de uma nova história para refatoração dos testes para a Sprint seguinte.

## 4.4 Stats
![Stats](http://i.imgur.com/2Egx0cr.png)

### 4.4.1 Descrição dos resultados
* Nesta _Sprint,  os números referentes as métricas de linhas por código estão classificados como bons, uma vez que poucas historias foram desenvolvidas, não havendo assim a necessidade de uma refatoração para diminuição do valor destas métricas. Houve poucas linhas por métodos, sendo que o maior valor obtido foi de 10 _LOC_ na _Model_ este sendo bom valor. E o _LOC_ total foi de 1.650, devido aos métodos do Javascript gerados automaticamente. 


## 4.5 Flay
![Flay](http://i.imgur.com/2cmzgWN.png)

### 4.5.1 Descrição dos resultados
* De acordo com a métrica, houve uma pequeno acréscimo de duplicidade de código durante a Sprint com relação a métrica coletada anteriormente, logo o grupo decidiu que não será programada nenhuma refatoração de código para este objetivo na Sprint 1.