Inicialmente, foram feitas a implementação e testes do sensor ultrassônico para fazer medidas, de forma, que os valores lidos eram manipulados de forma a encontrar a distância entre o sensor e o obstáculo.
```C
float medirDistancia(int trigPin, int echoPin){
    // Reseta o trigPin
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    // Seta o trigPin para HIGH por 10 micro-segundos
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    // Lê o echoPin, retorna o travel time da onda sonora em micro-segundos
    duration = pulseIn(echoPin, HIGH);
    // Calcula a distância
    distance= duration*0.034/2;

    return distance;
}
```

Após a implementação do sensor ultrassônico, foi implementado o motor de passos e integrado com a função que obtém a medida lida pelo sensor. Foi definido que o motor faria passos de 1.8° totalizando 200 passos por revolução, e a cada passo, o sensor mediria a distância e retornaria num vetor temporário, os valores medidos pelo sensor em cada posição. Após isso, inicialmente foi implementado que seria extraída a média desses valores para ser utilizado como medida da distância obtida. Porém, após alguns testes, foi notado, que o melhor método para se obter um valor mais próximo do real para a distância obtida, era calcular a mediana das medidas, e então, isso foi substituído no código.
Então, é salvo num vetor de medidas, os valores de distância e o grau medido, que é calculado multiplicando o passo atual do motor por 1,8 e a partir disso, essas medidas são mostradas no monitor serial, e esse processo se repete para todos os passos subsequentes do motor.
```C
void obterMedidas() {
  float distanciasTemporarias[nMedidas];
  
  /* Girar o motor de passo e medir a distância */
  while(numeroPassos < 200) {
    /* Se estiver no estado de GIRANDO, efetua as medições */
    if(estadoExecucao == GIRANDO) {
    
      for(int j = 0; j < nMedidas; j++) {
        distanciasTemporarias[j] = medirDistancia(trigPin, echoPin);
        delay(100);
      }
    
      medidas[numeroPassos].distancia = mediana(distanciasTemporarias);
      medidas[numeroPassos].grau = (numeroPassos) * 1.8;

      // Printa a medicao
      Serial.print("Grau: ");
      Serial.print(medidas[numeroPassos].grau);
      Serial.print(" e Medida: ");
      Serial.println(medidas[numeroPassos].distancia);

      myStepper.step(1);

      delay(50);

      numeroPassos++;
    }
```

Após a integração do motor de passo com o sensor de medidas, observamos a necessidade da instalação de botões para fazer interrupções no programa. Para tanto, implementamos os botões Start/Pause e o botão Stop, ambos para iniciar a rotação do motor e coleta de medidas, pausá-la e pará-la, respectivamente.
```C
// Interrupção para botão Start/Pause
void StartPause() {
  if(estadoExecucao == GIRANDO)
    estadoExecucao = 2;
  else
    if(estadoExecucao == PARADO || estadoExecucao == PAUSADO)
      estadoExecucao = 1;      
}

// Interrupção para botão Stop
void FuncaoParar() {
  if(estadoExecucao == GIRANDO || estadoExecucao == PAUSADO) {
    estadoExecucao = INTERROMPENDO;
  }
}
```

Também foi notada a necessidade, de no caso de ser selecionado o botão Stop, é necessário retornar o motor para a posição inicial, fazer a limpeza do vetor que contém as medidas que já foram coletadas, preenchendo com zero todas as posições, setar o estado para PARADO, e isso é feito dentro da própria função ObterMedidas().
```C
    else if (estadoExecucao == INTERROMPENDO) {
      myStepper.step((-1) * numeroPassos);
      for (int i = 0; i < stepsPerRevolution; i++) {
        medidas[i].grau = 0;
        medidas[i].distancia = 0;
      }
      numeroPassos = 0;
      estadoExecucao = 0;
    }
  }
  
  /* Para a execução e volta o motor para a posição inicial caso atinja 360 graus */
  estadoExecucao = PARADO;
  myStepper.step(-200);
  numeroPassos = 0;
}
```

A partir disso, o projeto já fazia a maioria das funções esperadas, que era a coleta basicamente a coleta de dados e o armazenamento em um vetor de medidas. Porém, para se fazer a análise dos dados, seria necessário que esses dados fossem exportados, para serem analisados externamente num programa computacional. Para isso, foi feita a instalação de um módulo de cartão SD, que armazenaria as informações coletadas em um arquivo .csv, para que o mesmo pudesse ser utilizado na fase de análise.
Para isso, foi implementada a função escreveArquivo(), responsável por desempenhar este papel e que é chamada na função loop(). O que ela faz é varrer as 200 posições do vetor de medidas, copiando em cada linha do arquivo .csv, medidas[i].grau e medidas[i].distância. Após isso ele informa se o arquivo foi salvo com sucesso e fecha o arquivo. Caso ele não consiga abrir o arquivo, ele gera uma mensagem de erro.
```C
void escreveArquivo(){ // Função que escreve no arquivo as medidas + virgula + graus:
    myFile = SD.open("medidas.csv", O_WRITE | O_CREAT | O_TRUNC); // Abre o arquivo medidas.csv
    if (myFile) { // Se conseguir abrir o arquivo medidas.csv:
      for (int i=0; i< 200; i++){// loop que percorre as 200 posições do vetor e escreve no arquivo as medidas
         myFile.print(medidas[i].grau);
         myFile.print(",");
         myFile.println(medidas[i].distancia);
      }
      // Fechando o Arquivo:
      Serial.println("Arquivo salvo com sucesso!");
      myFile.close();
    } else {
        // Se o arquivo não abrir, printa uma mensagem de erro:
        Serial.println("Erro ao abrir arquivo");
      }
}
```

E por fim, foi desenvolvido um programa na linguagem python, que é responsável por tratar os dados coletados e armazenados no arquivo medidas.csv. Este programa calcula o perímetro e a área medida, e através dos dados coletados, e com algumas correções de dados discrepantes, extrapola uma figura com o formato aproximado ao do ambiente que foi medido.


