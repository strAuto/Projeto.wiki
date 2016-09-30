Devido ao fato do projeto consistir apenas de uma simulação, e não de um veículo autônomo propriamente dito, a modelagem do mundo também deverá ser simulada. Para isso, será criada uma matriz que irá simular um mapa artificial, com as seguintes informações:

* Vias
 * Direção – Coordenadas X e Y dos pontos de início e fim da via;
 * Sentido – Norte, sul, leste e oeste;
 * Velocidade – Limite de velocidade permitido para trafegar na via;
* Sinalização
 * Placas de pare;
 * Semáforos
  * Estado – Vermelho, amarelo ou verde;
  * Vias – Para quais vias o semáforo é aplicado;
  * Sentido – Para quais sentidos de fluxo o semáforo é aplicado;
  * Tempo – Quanto tempo o semáforo fica fechado e aberto;
* Obstáculos
 * Pedestres;
 * Veículos parados;
 * Acidentes;
* Interseções
 * Localização – Coordenadas X e Y dos pontos de início e fim da interseção.

Com tais informações, a interface do sistema será capaz de gerar uma imagem do mapa a cada iteração, de modo a facilitar a visualização do que os sistemas de navegação e sensoriamento receberão de entrada.

Como pode ser observado na relação de itens acima, as vias não possuem várias faixas. Isso se deve ao fato de que uma via será tratada como uma faixa, para simplificação do modelo. Dessa forma, no caso de uma via de várias faixas, deverão ser colocadas diversas vias anexas. Além disso, vias só podem ser construídas na vertical ou na horizontal.

> IMAGEM 2

Para a figura 2 é possível realizar a seguinte interpretação: as retas constituem vias que, quando rosa, seguem para a esquerda ou para baixo, e quando azuis, seguem para a direita ou para cima. Os pontos vermelhos e verdes são semáforos fechados e abertos, respectivamente. Já os pontos laranjas são placas de pare. Os pontos cinza maiores são cruzamentos. O carro autônomo é o ponto preto (localizado na parte inferior direita do mapa, indo para a esquerda).