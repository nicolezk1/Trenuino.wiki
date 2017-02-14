Ao utilizarmos o Trenuino em uma caixa de papelão de 26 cm de largura e 33 cm de comprimento, obtivemos os seguintes dados:
![imagem](https://github.com/nicolezk1/Trenuino/blob/master/Imagens/exemplo.png)

Com os seguintes dados:

Perímetro: 119.66cm 

Área: 744.18cm^2 

O resultado possui muito ruído e imprecisão, por conta da imprecisão do próprio sensor. Quanto aos cantos da caixa, há mais ruído por conta do posicionamento do sensor em relação à superfície da parede - o ideal seria o sensor ficar perpendicular às paredes, em todas as intâncias. Isso, no entanto, é utópico com a nossa configuração, pois ao tentar capturar a distância em regiões próximas de quinas, o sensor não estará posicionado idealmente e retornará valores imprecisos. Isto ocorre pois o ângulo de leitura do sensor é de 15° e a reflexão da onda sonora nessas regiões não é perpendicular ao receptor: a onda percorre uma distância maior até o seu retorno, assim aumentando a variação do tempo e, consequentemente, a distância. Quanto maior a área do polígono a ser analisada, mais divergência teremos.

Podemos diminuir o erro desconsiderando os outliers/ruídos e aproximar alguns pontos utilizando técnicas de interpolação, como foi feito no código em Python, gerando assim a imagem dada acima. Para fins de comparação, pode-se comparar o resultado final com o resultado sem o tratamento de ruídos, como mostrado abaixo.

![imagem2](https://github.com/nicolezk1/Trenuino/blob/master/Imagens/exemplo_com_ruido.png)