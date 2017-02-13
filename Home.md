#Welcome to the Trenuino wiki!  
##Componentes utilizados e fundamentações teóricas

###Sensor ultrassônico HC-SR04  
Este módulo possui um circuito pronto com emissor (trigger) e receptor (echo) acoplados. Ativando o pino trig,  o módulo emite ondas sonoras e ao encontrar um obstáculo, no caso uma parede, a onda é refletida e captada pelo sensor echo.   

![sensor ultrassônico](https://pandoralab.com.br/wp-content/uploads/2016/08/Modulo-HC-SR04-Pinagem-300x177.jpg)
![funcionamento do sensor](https://pandoralab.com.br/wp-content/uploads/2016/08/DESENHO-SENSOR-DISTANCIA-VALENDO-300x288.png)    

Dado a diferença de tempo da emissão e recepção, podemos calcular a distância do sensor até o obstáculo utilizando a seguinte equação: distância = (tempo*0.034/2) cm, onde 340 m/s a velocidade do som aproximado e dividido por 2 pelo motivo da ida e volta do som.   
Este sensor é capaz de mensurar distâncias de 3 cm a 400 cm com ótima precisão; mas possui um ângulo de leitura precisa em uma faixa de 30°,  logo, o posicionamento do sensor é importante (melhor posição quando perpendicular à parede).    
![melhor ângulo de leitura](https://pandoralab.com.br/wp-content/uploads/2016/08/angle-sensor-ultrassonic-300x280.jpg)

###Motor de passo  
o motor utilizado possui 200 passos para completar uma volta, assim, estima-se 1.8°/passo. Para o seu funcionamento é necessário a utilização do circuito integrado ULN2003APG Darlington Array que corresponde a uma ponte H (essencial para o motor de passo).
A cada passada realizada, o sensor acoplado sob o eixo do motor é ativado e realizada diversas medidas em um mesmo ponto na tentativa de evitar a captura de uma distância incorreta. 
Das capturas, é registrado apenas a distância mediana (utilizar a média aritmética não é boa para a aplicação devido a ocorrência de medição com grande discrepância em algum ponto).   

###Processamento das medidas coletas   
O protótipo coleta os seguintes dados e armazena em um arquivo .csv em um cartão micro SD: ângulo (ϴ) e distância (d). Para o cálculo da área e o seu mapeamento em um gráfico, é necessário a realização de uma transformação de coordenadas polares (ϴ,d) em cartesiana (x,y) dos pontos coletados utilizando as seguintes expressões: x = d*cos(ϴ) e y = d*sen(ϴ).  
Com uma aplicação desenvolvida, os pontos são ligados para formar a figura da área convexa (polígono) capturada, e a partir desta estimar sua área e perímetro.
