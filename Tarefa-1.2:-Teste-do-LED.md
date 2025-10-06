<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
**Pré-requisitos**
- [X] Tarefa 1.1 - Teste de Conexão da Placa.
- [X] Componentes: 1 LED, 1 Resistor, protoboard e jumpers.

<br>

**Ambientação**
- [X] Montar o Circuito: Conecte um pino GPIO de saída ao resistor. Conecte o outro lado do resistor ao terminal longo (anodo) do LED. Conecte o terminal curto (catodo) do LED ao pino GND da placa.
- [X] Escrever o Código "Blink": Crie um sketch que configure o pino do LED como **OUTPUT** no `setup()`. Na função `loop()`, use `digitalWrite()` para ligar o LED, espere 2 segundos com `delay(2000)`, desligue o LED e espere mais 2 segundos.
- [X] Adicionar no código as instruções de que, após piscar algumas vezes, o LED permaneça desligado.
- [X] Carregar e Testar: Carregue o código na placa e observe se o LED pisca em intervalos de 2 segundos por um pré-derteminado número de ciclos.

**Responsáveis e Contribuições**

- **`Carlos Bruno`** :: Implementação do código, simulação wokwi e relatório.
- **`Carlos Bruno, Tiago e Rayron`** :: Montagem da prototipação e simulação física.

## Configurações do Circuito para teste na placa
### Pinangem (PINOUT) da placa EPS32
Imagem da placa EPS32 modelo **NodeMCU-32S** com os PINOUT para prototipação.
<img width="1030" alt="image" src="https://github.com/user-attachments/assets/877a1c92-c44d-45d0-b416-a3a83c058dda" />
### Esquema de configuração do circuito para a prototipação
Imagem do esquema de configuração do circuito para prototipação usando a placa ESP32. Na prototipagem é utilizado o pino 32 (GPIO 32, _General Purpose Input/Output_ - Entrada/Saída de Propósito Geral). Esse é um pino digital de entrada e saída (I/O) com funções básicas de:
* **`Digital Output`**: permite o uso do método `digitalWrite` que possibilita habilitar e desabilitar LEDs, relés, transistores, etc.
* **`Digital Input`**: permite o uso do método `digitalRead` que permite ler o estado de botões, switches ou sensores digitais.
* **`PWM -  Pulse Width Modulation (Modulação por Largura de Pulso)`**: permite controlar o brilho do LED (dimming) ou a velocidade de motores.
<img width="868" alt="image" src="https://github.com/user-attachments/assets/a903b846-8ba0-48ba-82a6-301025c79d10" />

## Código (LED Blinking)

```cpp
#define LED_BLINKS_CYCLES 10 // Ciclo de vezes que o LED vai piscar
#define LED_DELAY_TIME 2000  // Tempo de duração do delay (2s)

// Defina os pinos de LED e LDR
// Defina uma variável com valor máximo do LDR (4000)
// Defina uma variável para guardar o valor atual do LED (10)
const int ledPin = 32;
// int ledValue;

// int ldrPin;
// Faça testes no sensor ldr para encontrar o valor maximo e atribua a variável ldrMax
// int ldrMax;

int blinkCycloCount = 0;

void setup() {
  // Serial.begin(9600) inicializa uma comunicação serial
  // @ parâmetro:
  //   - 9600, define a taxa de transmissão de dados (baud rate)
  //           para 9600 bits por segundo (bps)
  //   - 115200, podemos definir um velocidade mais alta para sincronizar
  //             como Monitor Serial e não aparecer lixo em caso que velocidade
  //             de transmissão é inferior.
  Serial.begin(9600);

  // pinMode: função que define o modo de operação do pino digital
  // Define o pino do LED como saída digital.
  pinMode(ledPin, OUTPUT);
  // pinMode(ldrPin, INPUT);

  // Serial.println("Hello, ESP32!") envia uma menssagem de texto pela porta serial
  // O método println imprime dados na porta serial em linha.
  Serial.printf("SmartLamp Initialized.\n");
  
}

// Função loop será executada infinitamente pelo ESP32
void loop() {
  //Obtenha os comandos enviados pela serial
  //e processe-os com a função processCommand

  // Liga e desliga o LED por um quantidade de ciclos definido em LED_BLINKS_CYCLES
  if(blinkCycloCount++ < LED_BLINKS_CYCLES) {

    // digitalWrite: função que define o nível de tensão de um pino de saída digital
    // delay: função de pausa de execução, ou seja, solicita
    // que o programa espere o tempo solicitado para executar a próxima instrução
    digitalWrite(ledPin, HIGH); // Aplica nível lógico baixo (3.3V ou 5V), ligando o LED.
    delay(LED_DELAY_TIME);
    digitalWrite(ledPin, LOW);  // Aplica nível lógico baixo (0V), desligando o LED.
    delay(LED_DELAY_TIME);

    Serial.printf("%dº ciclo\n", blinkCycloCount);
  }
}


void processCommand(String command) {
  // compare o comando com os comandos possíveis e execute a ação correspondente
}

// Função para atualizar o valor do LED
void ledUpdate() {
  // Valor deve convertar o valor recebido pelo comando SET_LED para 0 e 255
  // Normalize o valor do LED antes de enviar para a porta correspondente
}

// Função para ler o valor do LDR
int ldrGetValue() {
  // Leia o sensor LDR e retorne o valor normalizado entre 0 e 100
  // faça testes para encontrar o valor maximo do ldr (exemplo: aponte a lanterna do celular para o sensor)
  // Atribua o valor para a variável ldrMax e utilize esse valor para a normalização
}
```

## Simulação no WOKWI
<img width="1920" alt="image" src="https://github.com/user-attachments/assets/9ed5bb2e-de64-4dc4-9cfe-040404b0c3e5" />

## Prototipagem e Simulação na placa física ESP32 (DEPLOYMENT)
Imagem do circuito prototipado rodando a simulação do **LED Blinking**.

<img width="512" alt="image" src="https://github.com/user-attachments/assets/d3bf48c9-405c-44c1-984c-0ccee79dd3f9" />


