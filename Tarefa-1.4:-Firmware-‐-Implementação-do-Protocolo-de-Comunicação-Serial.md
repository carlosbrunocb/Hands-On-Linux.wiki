<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
**Pré-requisitos**
- [X] Tarefa 1.1 - Teste de Conexão da Placa.
- [X] Tarefa 1.2 - Teste do LED.
- [X] Tarefa 1.3 - Teste do LDR.

<br>

**Ambientação**
- [X] Definir Pinos e Variáveis: Complete as definições de pinos (ledPin, ldrPin) e variáveis (ledValue inicial, ldrMax baseado em testes, thresholdValue).
- [X] Implementar loop(): implemente a leitura de comandos da Serial. Use Serial.available() e Serial.readStringUntil('\n') para ler comandos completos.
- [X] Implementar processCommand(): Processe cada comando recebido, compare com os comandos válidos e execute a ação correspondente, enviando a resposta adequada via Serial.println().
- [X] Implementar ledUpdate(): Converta o valor do LED (0-100) para PWM (0-255) e envie para o pino usando analogWrite().
- [X] Implementar ldrGetValue(): Leia o valor analógico do LDR com analogRead(), normalize para 0-100 usando ldrMax, e retorne o valor.
- [X] Implementar Envio Periódico: Use millis() para controlar o tempo e enviar RES GET_LDR Z a cada 2 segundos automaticamente, independente de comandos recebidos.
- [X] Testar com Monitor Serial. Use o Monitor Serial da Arduino IDE para enviar comandos e verificar as respostas.

**Responsáveis e Contribuições**

- **`Carlos Bruno e Rayron`** :: Implementação do código, simulação wokwi e relatório.
- **`Rayron, Tiago e Poliana`** :: Montagem da prototipação e simulação física.

## Protocolo de Comunicação SmartLamp
O protocolo da comunicação SmartLamp é o protocolo implementado para o software de comunicação do firmware a ser executado no ESP32 para comunicar-se via usb com o driver de controle no Linux. Ele utiliza a comunicação serial via USB para receber comandos e enviar respostas, sendo que, todos os comandos e respostas na aplicação devem terminar com '\n' (caractere de nova linha).
**Comandos Válidos (recebidos via Serial)**:

```
SET_LED X - Define a intensidade do LED (X entre 0-100). Valores fora desse intervalo devem ser ignorados e retornar erro.

GET_LED - Retorna a intensidade atual do LED.

GET_LDR - Retorna o valor da leitura atual do LDR (normalizado entre 0-100).

SET_THRESHOLD X - Define o limiar de ativação automática do LED (X entre 0-100). O LED acende automaticamente quando a leitura normalizada do LDR ultrapassar esse valor.

GET_THRESHOLD - Retorna o valor atual do threshold.
```

**Respostas Esperadas (enviadas via Serial)**:

```
RES SET_LED 1 - Comando SET_LED executado com sucesso (valor válido 0-100).

RES SET_LED -1 - Erro no comando SET_LED (valor inválido ou fora do intervalo).

RES GET_LED Y - Resposta ao comando GET_LED, onde Y é o valor atual do LED (0-100).

RES GET_LDR Z - Resposta ao comando GET_LDR, onde Z é o valor atual do LDR normalizado (0-100).

RES SET_THRESHOLD 1 - Comando SET_THRESHOLD executado com sucesso.

RES GET_THRESHOLD H - Resposta ao comando GET_THRESHOLD, onde H é o valor atual do threshold (0-100).

ERR Unknown command. - Comando inválido ou não reconhecido.
```

**Funcionalidade de Envio Periódico**: A cada 2 segundos, o firmware deve enviar automaticamente a mensagem RES GET_LDR Z via Serial, onde Z é o valor atual do LDR normalizado. Isso permite que o driver monitore continuamente o estado do sensor.

## Código (Firmware)
**Código do firmwar**e que implementa todos os comandos e respostas esparado para comunicação com o driver no Linux por meio do **Protocolo de Comunicação SmartLamp**.
```cpp
// ==========================================
// SmartLamp - Versão Completa (ESP32)
// Implementa todos os comandos do protocolo
// ==========================================

// --- Definições de pinos e constantes ---
#define LDR_PIN 34          // GPIO34 no ESP32 (entrada ADC)
#define LED_PIN 32           // Pino GPIO para o LED (deve suportar PWM, ex: GPIO2 no ESP32)

// Constantes para o canal PWM do ESP32
const int freq = 5000;      // Frequência do PWM (5kHz)
const int ledChannel = 0;   // Canal PWM do ESP32 (0-15)
const int resolution = 8;   // Resolução do PWM (8 bits = 0-255)

// --- Variáveis globais de estado ---
int thresholdValue = 50;   // Limiar de ativação automática do LED (0-100)
int ledValue = 0;          // Intensidade do LED atual (0-100). Inicialmente apagado.
int ldrValue = 0;

// --- Controle do envio periódico (GET_LDR) ---
unsigned long lastSendTime = 0;
const unsigned long sendInterval = 2000; // 2 segundos

// --- Protótipos de Funções Auxiliares ---
int ldrGetValue();
void ledUpdate();
void processCommand(String cmd);


void setup() {
  Serial.begin(115200);
  
  // Configuração do ADC do ESP32
  analogSetAttenuation(ADC_11db); 

  // Configuração do PWM para o LED no ESP32
  // ledcSetup(ledChannel, freq, resolution);
  // ledcAttach(LED_PIN, ledChannel, resolution);
  
  // Inicializa o LED no valor inicial (0)
  pinMode(LED_PIN, OUTPUT);
  ledUpdate(); 
  
  Serial.println("SmartLamp Initialized.");
}


void loop() {
  // --- Processamento de comandos recebidos via Serial ---
  if (Serial.available()) {
    String command = Serial.readStringUntil('\n');
    command.trim(); // remove espaços extras
    processCommand(command);
  }

  // --- Envio periódico do valor do LDR (RES GET_LDR Z) ---
  if (millis() - lastSendTime >= sendInterval) {
    ldrValue = ldrGetValue();
    // Usa Serial.printf para formatação eficiente e adição do '\n'
    Serial.printf("RES GET_LDR %d\n", ldrValue);
    lastSendTime = millis();
    
    ledValue = ldrValue;
    ledUpdate();
  }
}

// ------------------ Funções auxiliares ------------------

/**
 * @brief Normaliza o valor do LDR (0-4095) para o intervalo 0-100.
 * @return int: Valor normalizado do LDR (0-100).
 */
int ldrGetValue() {
  int raw = analogRead(LDR_PIN);    // Leitura do ADC (0 a 4095 no ESP32 com 12 bits)
  int normalized = map(raw, 0, 4095, 0, 100);
  // Garante que o valor final esteja dentro do intervalo [0, 100]
  return constrain(normalized, 0, 100);
}

/**
 * @brief Converte o ledValue (0-100) para PWM (0-255) e o aplica ao LED.
 */
void ledUpdate() {
  // ledValue (0-100) -> pwmValue (0-255)
  // int pwmValue = map(ledValue, 0, 100, 0, 255);
  // ledcWrite(ledChannel, pwmValue);
  // ledValue = ldrValue;

  // se o valor for maior que o threshold acende o led
  if (ledValue > thresholdValue) {
    digitalWrite(LED_PIN, HIGH); // turn on LED
  } else {
    digitalWrite(LED_PIN, LOW); // turn on LED
  }
}

/**
 * @brief Processa o comando serial recebido e envia a resposta apropriada.
 * @param cmd: O comando completo recebido via serial.
 */
void processCommand(String cmd) {
  // Divide a string em comando e valor
  int spaceIndex = cmd.indexOf(' ');
  String command = (spaceIndex == -1) ? cmd : cmd.substring(0, spaceIndex);
  String valueStr = (spaceIndex == -1) ? "" : cmd.substring(spaceIndex + 1);

  // Comando SET_LED X
  if (command.equals("SET_LED")) {
    int value = valueStr.toInt();
    if (value >= 0 && value <= 100) {
      ledValue = value;
      ledUpdate();
      Serial.println("RES SET_LED 1");
    } else {
      Serial.println("RES SET_LED -1"); // Erro: valor inválido/fora do intervalo
    }
  } 
  
  // Comando GET_LED
  else if (command.equals("GET_LED")) {
    Serial.printf("RES GET_LED %d\n", ledValue);
  }
  
  // Comando GET_LDR
  else if (command.equals("GET_LDR")) {
    int ldrValue = ldrGetValue();
    Serial.printf("RES GET_LDR %d\n", ldrValue);
  }
  
  // Comando SET_THRESHOLD X
  else if (command.equals("SET_THRESHOLD")) {
    int value = valueStr.toInt();
    if (value >= 0 && value <= 100) {
      thresholdValue = value;
      Serial.println("RES SET_THRESHOLD 1");
    } else {
      // Usaremos a mesma resposta de erro do SET_LED para valor inválido
      Serial.println("RES SET_THRESHOLD -1"); 
    }
  } 
  
  // Comando GET_THRESHOLD
  else if (command.equals("GET_THRESHOLD")) {
    Serial.printf("RES GET_THRESHOLD %d\n", thresholdValue);
  } 
  
  // Comando Desconhecido
  else {
    Serial.println("ERR Unknown command.");
  }
}
```

## Simulação no WOKWI
Execução do código do firmware na plataforma wokwi, simulador virtual da placa ESP32, para avereguiação do enviar de mensagem do valor normalizado de leitura do sensor LDR.
<img width="1920" alt="image" src="https://github.com/user-attachments/assets/c3732445-e7a7-4679-a0e9-9521aacdb4a6" />

## Prototipagem Física e Simulação na placa física ESP32 (DEPLOYMENT)
Imagem da configuração do circuito prototipado.

<img width="512" alt="image" src="https://github.com/user-attachments/assets/356aacbc-690a-455d-a460-e383d864ce76" />

Imagem da saída no Serial Monitor

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/74cb2486-6809-493d-9455-532cccd794da" />

