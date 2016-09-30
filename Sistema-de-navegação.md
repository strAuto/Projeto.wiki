O sistema de navegação será o responsável por gerar a sequência de instruções para o carro autônomo ir da sua localização atual para o destino desejado.

Utilizando a matriz que irá simular um mapa artificial, o sistema de navegação irá gerar um grafo direcionado e valorado. No grafo, os vértices deverão representar cruzamentos. Já as arestas irão representar as vias (desprezando vias de mesmo sentido que ligam os mesmos cruzamentos), cujo peso será dado por seu tamanho. 

Como foi mencionado na seção anterior, uma vez que o modelo de mundo será simplificado, consequentemente o conjunto de instruções geradas pelo sistema de navegação, também. Basicamente o sistema será capaz de instruir o carro a seguir em frente, virar à direita ou à esquerda (assim que possível).