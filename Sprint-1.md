# 1. Planejamento da Sprint
## 1.1 Papéis
![Imgur](http://i.imgur.com/GzLT9rG.png)

## 1.2 Backlog da Sprint
![Imgur](http://i.imgur.com/f8fxob7.png)

## 1.3 Histórias de Usuário (US) / Histórias Técnicas (TS)
 (### US 03: Gráfico dos preços dos combustíveis dos munícipio no decorrer do anos. 5 Pontos
![Imgur](http://i.imgur.com/kIBEuvR.png)

### TS 03: Configurar Integração Contínua - 8 Pontos
**Eu como** Gerente 

**Desejo** configurar uma integração continua 

**Para** diminuir um esforço em atividades que podem ser automatizadas.

Responsável: **Jonnatas Lennon**

### TS 08 - Implementar Testes Funcionais - 5 Pontos

**Eu Como** Desenvolvedor

**Desejo** implementar testes funcionais das funcionalidades existentes

**Para** garantir o comportamento correto das requisições da aplicação.

Responsáveis: **Marco Antônio e Anderson Silva**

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
![Imgur](http://i.imgur.com/JSCFFrl.png)

### 2.1.1 Descrição Dos Resultados

* Nessa Sprint, os pontos completos ficaram acima dos pontos planejados, e diferente dos pontos completos reais, pelos seguintes motivos:

 * Foram completos os pontos remanescentes de débito da sprint anterior, dos quais já haviam sido completos 5 dos 13 da US01, ou seja, foram agregados 8 pontos restantes, que faltavam da Sprint 0, e a funcionalidade da Sprint 0 (US01) foi de fato entregue somente agora na Sprint 1.

 * Os pontos completos diferem dos pontos completos reais, pois o grupo escolheu por considerar que mesmo que a história não seja agregada ao "cliente", existiu esforço relacionado a mesma, ou seja os pontos completos consideram a história somente quando ela é totalmente entregue (13 pontos), já os pontos completos reais, consideram o esforço relacionado a mesma (somente 8 pontos faltavam nesta Sprint).

## 2.1.1 Gráfico de valor agregado
![Imgur](http://i.imgur.com/NHnmkJM.png)

* Como podemos observar, ao fim dessa sprint, todas as retas se encontram, isso se dá ao fato de que todos os pontos planejados inicialmente foram concluídos, assim como o débito de 8 pontos da sprint 0. 

## 2.1.2 Gráficos de performance
![Imgur](http://imgur.com/TmyB19Y.png)

* Como os valores acumulados do custo agregado e planejado foram iguais nessa sprint e o SPI é calculado pela divisão entre os dois respectivamente, o mesmo teve valor igual a 1, significando que o andamento do projeto está de acordo com o que foi planejado inicialmente.

* Como os valores acumulados do custo agregado e real foram iguais nessa sprint e o CPI é calculado pela divisão entre os dois respectivamente, o mesmo teve valor igual a 1, significando que o custo do projeto está de acordo com o orçamento.

## 2.1.3 Gráfico De Variação CV/SV

![CV/SV1](http://imgur.com/tvLTUgw.png)

* Como os valores acumulados do custo agregado e real foram iguais nessa sprint e o CV é calculado pela subtração de ambos respectivamente, o mesmo teve valor igual a 0, significando que foi gasto no projeto até o momento exatamente o que foi agregado ao cliente.

* Como os valores acumulados do custo agregado e planejado foram iguais nessa sprint e o SV é calculado pela subtração de ambos respectivamente, o mesmo teve valor igual a 0, significando que o andamento do projeto está de acordo com o que foi planejado inicialmente.

## 2.2 Burndown
![Imgur](http://i.imgur.com/4TdrVje.png)

### 2.2.1 Descrição dos resultados

* De acordo com o gráfico do burndown, considerando a reta ideal (linha azul) , podemos observar que houve melhoras em relação a distribuição dos pontos durante os dias da sprint. Algo que fica bem visível no gráfico, onde as linhas estão bem mais próximas que na Sprint anterior. Mas ainda sim, podemos observar que a maioria dos pontos foram entregues no fim da Sprint. Outro ponto importante, é que desta vez todos os pontos planejados foram entregues, além de 8 pontos adicionais planejados para a Sprint 0 e que só foram entregues nessa Sprint.

## 2.3 Velocity
![Imgur](http://i.imgur.com/VaULpsV.png)

* Inicialmente na sprint 1 foram planejados 28 pontos, mas foram concluídos 36, que são os 28 pontos dessa sprint mais os 8 pontos da sprint passada que ficaram como débitos. Logo, fazendo os cálculos chegamos a um velocity de 30,5 pontos, que aumentou consideravelmente em relação a sprint passada, sendo um ótimo resultado.

# 3. Quadros 
## 3.1 Conhecimento
![Imgur](http://i.imgur.com/EIwn6js.png)

## 3.2 Pareamento
![Imgur](http://i.imgur.com/jPRkqSf.png)

## 3.3 Freqüência
![Imgur](http://i.imgur.com/0DLIXZA.png)

* Falta do membro da equipe Marco Antônio, justificada.

## 3.4 Retrospectiva
![Imgur](http://i.imgur.com/kEpmxc5.png)

# 4. Qualidade
## 4.1 Saikuro
Esta métrica refere-se a complexidade ciclomática, sendo dividas em Classes, Métodos e Arquivos, no qual nosso foco se concentrará na complexidade ciclomática nos métodos: 

## 4.1.2 Saikuro _Methods_.
* Complexidade referente aos métodos.

![Methods](http://i.imgur.com/PxagyAi.png)

### Descrição dos resultados sobre os métodos.
Como o valor máximo alcançado foi de 5, e como pela definição no plano de qualidade os valores entre 3 e 5 são considerados como "Good", então não existe a necessidade de refatoração destas classes nesta _Sprint_.

## 4.1.3 Saikuro _Classes_.
Complexidade referente as classes.

![Classes](http://i.imgur.com/PMviFaK.png)

### Descrição dos resultados sobre as classes.
* Uma classe obteve um alto valor em uma das classes, porém como os métodos por enquanto possuem um bom valor, optou-se pela não refatoração no momento.

## 4.1.4 Saikuro _Files_.
Complexidade referente aos arquivos, neste arquivo tem-se detalhadamente a complexidade por métodos dentro das classes.

![files](http://i.imgur.com/ZL38VqC.png)

### Descrição dos resultados sobre os arquivos.
Por enquanto não encontrou-se valores que indiquem que deva haver refatoração, sendo que não existem valores fora do intervalo considerado seguro pela equipe. 

## 4.2 Rails Best Practices
![Imgur](http://i.imgur.com/FLwGg2I.png)

### 4.2.1 Descrição dos resultados
* Na coleta desta métrica ficou claro que houve um grande aumento de problemas, porém os mesmos não possuem uma dificuldade para a refatoração, não necessitando assim que ações sejam tomadas de forma imediata.

## 4.3 Cobertura (Rspec)
![Imgur](http://i.imgur.com/xnYnPXj.png)

### 4.3.1 Descrição dos resultados
Como toda funcionalidade somente é considerada terminada quando todos os testes referentes as mesmas são realizados, a cobertura de código manteve-se em 100%.

## 4.4 Stats
![Imgur](http://i.imgur.com/65GYTkp.png)

### 4.4.1 Descrição dos resultados
* Houve um pequeno aumento no _LOC_ real desconsiderando os códigos de javascript gerados automaticamente ao adicionar algumas extensões nas funcionalidades. Sendo que o maior _LOC_ foi de 23, um valor aceitável.

## 4.5 Flay
![Imgur](http://i.imgur.com/8PRmixh.png)

### 4.5.1 Descrição dos resultados
* Nesta _Sprint_ manteve-se os resultados obtidos na _Sprint 0_, assim não há uma necessidade de refatoração dos mesmos e a equipe resolver por refatora-los em uma _Sprint_ especifica para evitar um retrabalho.
