## 1. EVM

Sigla | Significado
---- | ----
BAC|Valor disponível para release
L|Tamanho da sprint (em dias)
PS|Número de sprints planejadas
SD|Data de ínicio da segunda release
PRP|Pontos planejados para segunda release
RPC|Pontos completados na release
PPC|Porcentagem completa planejada
APC|Porcentagem completa atual
PC|Pontos completados
PA|Pontos adicionados
AC|Custo atual
PV|Valor planejado
EV|Valor agregado
CV|Custo variado
SV|Variação planejada
CPI|Índice de performance de custo
SPI|Índice de performance planejado

## 2. Burndown

O Burndown é o gráfico utilizado pelas equipes Scrum para representar diariamente o progresso do trabalho em desenvolvimento. Ou seja, após cada dia de trabalho o gráfico apresenta a porção de trabalho finalizada em comparação com o trabalho total planejado. 

É comum a Equipe de Desenvolvimento usar esse gráfico ao longo da Sprint, para medir os pontos das histórias finalizadas ao longo dos dias da Sprint e ter uma visibilidade do seu ritmo de trabalho, verificando se o ritmo está adequado para atingir a meta da sprint, cumprindo com o que foi planejado.


## 3. Velocity

O velocity é uma medida para um projeto Scrum, que evidência a velocidade do time. Esse número é calculado após a entrega de cada Sprint e é atualizado com frequência. É uma referência importante, baseando-se na média dos pontos entregues das Sprints concluídas. O Time usa essas informação para saber até quantos pontos de história eles conseguem produzir por Sprint.

## 4. Quadro de Conhecimento

O quadro de conhecimento guarda informações referentes ao conhecimento técnico de cada membro, nas tecnologias envolvidas no projeto. Este quadro nos permite não só acompanhar a evolução de cada membro nas respectivas tecnologias, mas também acompanhar se o conhecimento está circulando ao longo das sprints.

Foi definido então a seguinte escala:

* =D Conhecimento alto da tecnologia;
* =) Conhecimento acima da média da tecnologia;
* =| Conhecimento mediano da tecnologia;
* =( Baixo ou nenhum conhecimento da tecnologia.

## 5. Quadro de Pareamento

"Pair programming" ou Programação em par é uma das práticas mais conhecidas e mais polêmicas utilizadas pelos que adotam o Extreme Programming. Ela sugere que todo e qualquer código produzido no projeto seja sempre implementado por duas pessoas juntas, diante do mesmo computador, revezando-se no teclado. É uma técnica extremamente importante principalmente para a transmissão de conhecimento entre a equipe.

O quadro de pareamento serve para o acompanhamento de quais membros já parearam entre si. O pareamento sempre ocorrerá de acordo com as tecnologias no quadro de conhecimento, ou seja, um membro com um conhecimento alto em determinada tecnologia, deve parear com um membro que tenha um conhecimento baixo nessa mesma tecnologia, garantindo assim que o conhecimento nas diversas tecnologias circule por toda a equipe.

## 6. Quadro de Frequência

A equipe tem reuniões fixas semanalmente já definidas, sendo uma presencial e uma virtual. O quadro de frequência serve para acompanhar a presença de cada membro na equipe nas respectivas reuniões.

## 7. Retrospectiva

Retrospectiva é uma das práticas ágeis mais importantes, onde podemos avaliar a melhoria contínua do time no decorrer do projeto. Questões sobre o que foi bom, o que foi ruim e o que deve melhorar sempre são levantadas ao final de cada sprint, afim de garantir que a equipe está realmente evoluindo. No projeto AbasteceAqui, a retrospectiva acontecia ao fim de cada sprint, em reunião com todo o time.

## 8. Métricas
### 8.1 Saikuro

#### Métricas Fornecidas pelo Saikuro

**8.1.1 Descrição Métrica 01:** Média de linhas de código por método, em uma classe.

**Indicador:** Para aumentar a coesão do código, um único método deve possuir poucas responsabilidades. Como definir um número mágico como limite é muito subjetivo, a equipe definiu que os métodos que possuem um maior número de linhas, devem sempre ser analisados afim de uma possível refatoração desse método, em um ou mais métodos.

**Estratégia de solução:** Evitar métodos grandes, refatorando os mesmos em métodos menores.

**8.1.2 Descrição Métrica 02**: Complexidade ciclomática, está métrica refere-se ao numero de caminhos independentes que o software pode seguir. Sendo ideal a complexidade ser a miníma possível.

**Indicador**:
![](https://lh3.googleusercontent.com/-ifk0MpeBw3E/V1xV4Xihi0I/AAAAAAAAAds/QsfYayeQVkgu_PFNX5_IHvCrfvxwqkHAQCCo/s912/sprint%2Bindicador.png)

**Estratégia de solução:** Refatorar o código até que o número de caminhos independentes que o software pode seguir seja reduzido ao mínimo, e sem comprometer a funcionalidade refatorada.

### 8.2 Stats

**Descrição:** Número de métodos por classe.

**Indicador**: Para aumentar a coesão do código, deve fazer com que uma classe deve possua poucas responsabilidades. Como definir um número mágico como limite é muito subjetivo, a equipe definiu que as classes que possuem um maior número de métodos, devem sempre ser analisadas afim de uma possível refatoração dessa classe, em uma ou mais classes.

**Estratégia de solução:** Se necessário refatorar o código em novas classes, diminuindo assim a responsabilidade das mesmas.

### 8.3 Rails best practices

**Descrição:** Esta relacionada a tópicos no código-fonte de um programa, que possivelmente indicam problemas arquiteturais.

**Indicador**:  A métrica gera um log com warnings de possíveis arquivos que possam estar fora do padrão rails, logo a equipe definiu que todos os warnings devem ser analisados e se possível o código em questão deve ser refatorado.

**Estratégia de solução:** Refatorar as partes do código identificadas com problemas.

### 8.4 Flay

**Descrição:** Código idêntico ou muito similar existente em mais de um local.

**Indicador:**  Não foi encontrado na literatura um padrão que defina qual o máximo de código duplicado aceitável, apenas que menos duplicação é melhor, logo a equipe seguiu essa lógica, que é produzir a menor quantidade de código duplicado possível.

**Estratégia de solução:** Remover duplicações que não causem impactos ao código.

#### 8.5 Cobertura de código

**Descrição:** Medir quais métodos foram testados no código e quantos porcento deles foi testado.

**Indicador:** A equipe seguiu uma das restrições do projeto que é de no mínimo 90% de cobertura de teste.

**Estratégia de solução:** Testar o máximo possivel de métodos desenvolvidos.

## 9. Resultados

Os resultados estão descritos especificamente em cada sprint:

[[Sprint 0]]

[[Sprint 1]]

[[Sprint 2]]

[[Sprint 3]]
