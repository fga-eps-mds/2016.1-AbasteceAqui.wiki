# 1. Planejamento Da Sprint
## 1.1 Papéis

![Imgur](http://i.imgur.com/MFwmsF5.png)

## 1.2 Backlog Da Sprint

![Imgur](http://i.imgur.com/4fhzQws.png)

## 1.3 Histórias De Usuário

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
![](http://i.imgur.com/IAVBHtX.png)
## 2.2 Burndown
![](http://i.imgur.com/MIYT6fo.png)
## 2.3 Velocity
![](https://lh3.googleusercontent.com/-IU76dxjODtE/V1nH5476nYI/AAAAAAAAAdM/JE8VIXm0U7k9FAtaTzT2ip12jSHi32BhgCCo/s599/velocity1.png)
# 3. Quadros 
## 3.1 Conhecimento
![](http://i.imgur.com/R3PhEfC.png)
## 3.2 Pareamento
![](http://i.imgur.com/EDD0naf.png)
## 3.3 Freqüência
![](http://i.imgur.com/pOJUxtv.png)
# 4. Qualidade
## 4.1 Saikuro

#### Métricas Fornecidas pelo Saikuro

**4.1.1 Métrica 01:** Média de linhas de código por método, em uma classe.

**Indicador:** Para aumentar a coesão do código, um único método deve possuir poucas responsabilidades. Como definir um número mágico como limite é muito subjetivo, a equipe definiu que os métodos que possuem um maior número de linhas, devem sempre ser analisados afim de uma possível refatoração desse método, em um ou mais métodos.

**Estratégia de solução:** Evitar métodos grandes, refatorando os mesmos em métodos menores.

**4.1.2 Métrica 02**: Complexidade ciclomática, está métrica refere-se ao numero de caminhos independentes que o software pode seguir. Sendo ideal a complexidade ser a miníma possível.

**Indicador**: Refatorar o código afim de baixar a complexidade do mesmo.

![Classes](http://i.imgur.com/nCInjFt.png)


![Methods](http://i.imgur.com/ugrSLXg.png)

![Arquivos](http://i.imgur.com/upQgvHg.png)

## 4.2 Rails Best Practices

**Métrica 03:** Refere-se a tópicos no código-fonte de um programa, que possivelmente indicam problemas arquiteturais 

![Rails Best Practices](http://i.imgur.com/U6WdANS.png)

## 4.3 Cobertura (Rspec)

**Métrica 04**: Medir quais métodos foram testados no código, e qual a porcentagem de métodos testados no software como um todo.

![Cobertura](http://i.imgur.com/ibvGLD2.png)

## 4.4 Stats

**Métrica 05**: Número de métodos por classe.

**Indicador:**Afim de aumentar a coesão do código, sabemos que uma classe deve possuir poucas responsabilidades. Como definir um número mágico como limite é muito subjetivo, a equipe definiu que as classes que possuem um maior número de métodos, devem sempre ser analisadas afim de uma possível refatoração dessa classe, em uma ou mais classes.

**Estratégia de solução:**Se necessário refatorar o código em novas classes, diminuindo assim a responsabilidade das mesmas  

![Stats](http://i.imgur.com/2Egx0cr.png)

## 4.5 Flay

![Flay](http://i.imgur.com/2cmzgWN.png)