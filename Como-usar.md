Para usar o Trenuino, deve-se colocar o motor de passos equipado com o sensor (carinhosamente apelidado de Wall-e) no ambiente desejado. Note que no arduino devem estar conectados o shield com o devido cartão micro-SD, além da fonte de alimentação do motor.

A seguir, deve-se ligar todo o equipamento (o arduino e a fonte de alimentação) e apertar o botão Start/Pause. Intuitivamente, o botão *Start/Pause* pode pausar ou continuar a rotação do motor - e consequentemente as medições do sensor, enquanto o botão *Stop* cancela as medições feitas e retorna o motor para a posição inicial.

Após as medições terem completado (quando o motor retorna para a posição inicial), deve-se retirar o cartão micro-SD do shield e inseri-lo em um computador com Python instalado. Deve-se, então, apenas executar o arquivo trenuino.py para que o programa calcule, a partir do arquivo MEDICAO.csv criado pelo arduino, a área e o perímetro do cômodo, salvando-os em um arquivo .txt, e crie uma imagem .png com o formato aproximado do cômodo.


Você pode assistir a um vídeo sobre "Como usar o Arduino" clicando na imagem abaixo:
[![Como usar o trenuino](http://i.imgur.com/X5BUJjf.png)](https://youtu.be/Wh203odG7pI "Como usar o Trenuino")