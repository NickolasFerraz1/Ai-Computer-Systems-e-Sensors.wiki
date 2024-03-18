// Definindo os pinos para o botão e o LED
const int BUTTON_PIN = 4; // Pino do botão (conectado ao GPIO18)
const int LED_PIN = 13;    // Pino do LED (conectado ao GPIO21)

bool estadoBotaoAnterior = HIGH; // Estado anterior do botão (inicialmente não pressionado)
bool estadoLED = LOW; // Estado inicial do LED (inicialmente desligado)

void setup() {
  pinMode(LED_PIN, OUTPUT);          // Configura o pino do LED como saída
  pinMode(BUTTON_PIN, INPUT); // Configura o pino do botão como entrada com pull-up
}

void loop() {
  // Lê o estado atual do botão (HIGH quando não pressionado, LOW quando pressionado)
  bool estadoBotaoAtual = digitalRead(BUTTON_PIN);

  // Verifica se houve uma transição de estado do botão
  if (estadoBotaoAtual != estadoBotaoAnterior && estadoBotaoAtual == LOW) {
    // Se o estado atual for diferente do anterior e o botão foi pressionado,
    // alterna o estado do LED
    estadoLED = !estadoLED;
    digitalWrite(LED_PIN, estadoLED); // Liga ou desliga o LED conforme o estado
  } else {
    // Mantém o estado atual do LED se o botão não foi pressionado
    digitalWrite(LED_PIN, estadoLED);
  }
  
  // Atualiza o estado anterior do botão
  estadoBotaoAnterior = estadoBotaoAtual;
}


// Definição do pino do LED
const int LED_PIN = 13; // Você pode substituir pelo pino desejado

void setup() {
  pinMode(LED_PIN, OUTPUT); // Configura o pino do LED como saída
}

void loop() {
  // Padrão de piscar: liga o LED por 200ms, desliga por 200ms, repete 3 vezes
  for (int i = 0; i < 3; i++) {
    digitalWrite(LED_PIN, HIGH); // Liga o LED
    delay(200); // Aguarda 200ms
    digitalWrite(LED_PIN, LOW); // Desliga o LED
    delay(200); // Aguarda 200ms
  }

  // Aguarda 1 segundo entre cada conjunto de piscadas
  delay(1000);
}

// 4. Escreva um código que faça um LED piscar em um padrão diferente enquanto um botão conectado ao pino qualquer estiver pressionado. 
// Use uma estrutura while para verificar o estado do botão continuamente.

// Definição do pino do LED
const int LED_PIN = 13; // Você pode substituir pelo pino desejado
const int BUTTON_PIN = 4;
bool estadoBotao;
void setup() {
  pinMode(LED_PIN, OUTPUT); // Configura o pino do LED como saída
  pinMode(BUTTON_PIN, INPUT_PULLUP);
}

void loop() {
  // Padrão de piscar: liga o LED por 200ms, desliga por 200ms, repete 3 vezes
  while (digitalRead(BUTTON_PIN) == LOW){
    digitalWrite(LED_PIN, HIGH); // Liga o LED
    delay(200); // Aguarda 200ms
    digitalWrite(LED_PIN, LOW); // Desliga o LED
    delay(200); // Aguarda 200ms
  }
    digitalWrite(LED_PIN, HIGH); // Liga o LED
    delay(600); // Aguarda 200ms
    digitalWrite(LED_PIN, LOW); // Desliga o LED
    delay(600); // Aguarda 200ms
  
    // Aguarda 1 segundo entre cada conjunto de piscadas
}




// Definição dos pinos dos LEDs
const int LED_RED_PIN = 13;
const int LED_GREEN_PIN = 12;
const int LED_BLUE_PIN = 14;

void setup() {
  pinMode(LED_RED_PIN, OUTPUT);
  pinMode(LED_GREEN_PIN, OUTPUT);
  pinMode(LED_BLUE_PIN, OUTPUT);
}

void loop() {
  // Gerar um número aleatório entre 1 e 3 para selecionar qual LED irá acender
  int LEDSelecionado = random(1, 4); // random(min, max) gera um número entre min (inclusive) e max (exclusive)

  // Determinar qual LED será acionado
  if (LEDSelecionado == 1) {
    analogWrite(LED_RED_PIN, 255); // Acende o LED vermelho
    delay(500); // Espera
    analogWrite(LED_RED_PIN, 0); // Apaga o LED vermelho
  } else if (LEDSelecionado == 2) {
    analogWrite(LED_GREEN_PIN, 255); // Acende o LED verde
    delay(500); // Espera
    analogWrite(LED_GREEN_PIN, 0); // Apaga o LED verde
  } else {
    analogWrite(LED_BLUE_PIN, 255); // Acende o LED azul
    delay(500); // Espera
    analogWrite(LED_BLUE_PIN, 0); // Apaga o LED azul
  }

  delay(100); // Pequeno atraso entre cada ciclo
}




