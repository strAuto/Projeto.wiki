Após receber as informações fornecidas pelos sistemas de navegação e sensoriamento, o carro autônomo deverá contar com um sistema de tomada de decisão com o intuito de decidir o que deverá ser feito, dadas as circunstâncias atuais.

Para tal, será implementado um simulador de sistema de tempo real, utilizando um escalonamento de processos com base em prioridades dinâmicas. O particionamento será estático, a fim de reduzir a complexidade do sistema, e o algoritmo de priorização dará maior importância às tarefas com tempo remanescente mais curto. 

Dessa forma, utilizando um algoritmo de escalonamento apropriado, pretende-se atingir o maior percentual possível de utilização da CPU simulada.

Segue abaixo uma previsão das tarefas que serão realizadas e que o sistema de tomada de decisão deverá levar em conta:

* Atualizar rota de navegação
* Conferir instrução de navegação
* Seguir em frente
* Virar à esquerda
* Virar à direita
* Mudar para a faixa da esquerda
* Mudar para a faixa da direita
* Conferir sensor frontal
* Conferir sensor direito
* Conferir sensor esquerdo
* Conferir sensor traseiro
* Aumentar velocidade
* Reduzir velocidade
* Parar
* Conferir medidor de combustível