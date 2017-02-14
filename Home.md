O **Trenuino** consiste em uma aplicação do Arduino para mapear a planta de um cômodo, fornecendo também seu perímetro e sua área. São utilizados componentes de hardware para a aquisição e um programa em software (Python) para efetuar os cálculos e exibir os resultados.

##Esquemático
![esquematico](https://github.com/nicolezk1/Trenuino/blob/master/Imagens/schematic.png)

##Componentes utilizados e fundamentação teórica


###Sensor ultrassônico HC-SR04  
Este módulo possui um circuito pronto com emissor (_trigger_) e receptor (_echo_) acoplados. Ativando o pino _trig_, o módulo emite ondas sonoras e ao encontrar um obstáculo, no caso uma parede, a onda é refletida e captada pelo sensor _echo_.   

![sensor ultrassônico](https://pandoralab.com.br/wp-content/uploads/2016/08/Modulo-HC-SR04-Pinagem-300x177.jpg)
![funcionamento do sensor](https://pandoralab.com.br/wp-content/uploads/2016/08/DESENHO-SENSOR-DISTANCIA-VALENDO-300x288.png)    

Dada a diferença de tempo da emissão e recepção, podemos calcular a distância do sensor até o obstáculo utilizando a seguinte equação: distância = (tempo * 0.034 / 2) cm, onde 340 m/s é a velocidade aproximada do som. Divide-se por 2 pois esse tempo é definido pela ida e volta do som.
Este sensor é capaz de mensurar distâncias de 3 cm a 400 cm com ótima precisão; mas possui um ângulo de leitura precisa em uma faixa de 30°, logo o posicionamento do sensor é importante (sua melhor posição occore quando perpendicular à parede).    
![melhor ângulo de leitura](https://pandoralab.com.br/wp-content/uploads/2016/08/angle-sensor-ultrassonic-300x280.jpg)

###Motor de passo  
O motor utilizado possui 200 passos para completar uma volta. Estima-se, assim, 1.8°/passo. Para o seu funcionamento é necessária a utilização do circuito integrado ULN2003APG Darlington Array que corresponde a uma ponte H.
A cada passada realizada, o sensor acoplado sob o eixo do motor é ativado e realizada diversas medidas em um mesmo ponto na tentativa de evitar a captura de uma distância incorreta. Das capturas, é registrada apenas a distância mediana (utilizar a média aritmética não é boa para a aplicação devido a ocorrência de medição com grande discrepância em algum ponto).

###Processamento das medidas coletadas   
O protótipo coleta os dados de ângulo (ϴ) e distância (d) e os armazena em um arquivo .csv em um cartão micro SD. Para o cálculo da área e o seu mapeamento em um gráfico, é necessária a realização de uma transformação de coordenadas polares (ϴ,d) em cartesianas (x,y) dos pontos coletados utilizando as seguintes expressões: x = d * cos(ϴ) e y = d * sen(ϴ).  
Com uma aplicação desenvolvida, os pontos são ligados para formar a figura da área convexa (polígono) capturada, e a partir deste polígono é calculada sua área e perímetro.
