<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
**Pré-requisitos**
- [X] Arduino IDE instalada com o suporte para placas ESP32.
- [X] Placa ESP32 e cabo USB.

<br>

**Ambientação**
- [X] Conectar a placa ESP32 ao computador via cabo USB.
- [X] Abrir a Arduino IDE, selecionar o modelo correto da placa ESP32 (Board) e a porta serial (Port) correspondente.
- [X] Escrever um sketch que inicializa a comunicação serial e imprime uma mensagem de sucesso na função setup().
- [X] Compilar e carregar o sketch para a placa.
- [X] Abrir o Monitor Serial (Ctrl+Shift+M) e verificar se a mensagem é exibida corretamente.

**Responsáveis e Contribuições**

- **`Carlos Bruno`** :: Implementação do código, simulação wokwi e relatório.
- **`Carlos Bruno, Tiago e Rayron`** :: Montagem da prototipação e simulação física.

## Configurações do Ambiente
### 1. **Instalação e seleção do modelo de ESP32 no Arduino IDE** 

Vá em <strong><code>Tool &rarr; Board</code></strong> clique em **`Boards Manager`**. Em seguinda, no campo de pesquisa escreva ESP32 e clique em instalar esp32 como ilustrado na figura abaixo.

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/d25a03a2-ab3e-4ce9-8cfd-4d414478b3ad" />

Para finalizar a configuração de compilação de placa do ambiente, vá novamente em <strong><code>Tool &rarr; Board &rarr; esp32 </code></strong> e selecione **`ESP32 Dev Module`**.

### 2. **Dar permissões de acesso a porta serial**

No linux, pode ser necessário adicionar permissões ao seu usuário para ter acesso a porta serial. <br>
Dessa forma, é necessário inserir o seu usuário ao grupo de dialout, grupo que concede permissões de leitura e escrita para dispositivos seriais no sistema. <br>
Para isso, abra um terminal e insirar esse comando: **`sudo usermod -a -G dialout $USER`**

### 3. **Removeção das restruições do módulo do kernel (driver) `cp210x`**
O **`cp210x`** é o nome do módulo do kernel do Linux que fornece o driver para as pontes USB para UART (Serial) da Silicon Labs CP210x. E, muitos modelos de placas ESP32 DevKit, bem como outros microcontroladores e adaptadores, utilizam chips da série CP210x (como o CP2102) para gerenciar a comunicação USB com a porta serial. No entanto, para alguns sistemas Linux esse módulo pode estar na lista negra (blacklist) implicando o não carregamento automático do driver no sistema. Dessa forma, se o módulo **`cp210x`** estiver na blacklist:
* Quando a placa ESP32 (que usa um chip CP210x) for conectada via **usb**, o kernel do Linux reconhece o dispositivo USB (use o comando **`lsusb`** para averiguar o reconhecimento do módulo Silicon Labs CP210x). No entanto, ele não carregará o driver cp210x correspondente.
* Sem o driver ativo, o kernel não consegue criar o dispositivo de porta serial virtual (`/dev/ttyUSB0`, `/dev/ttyUSB1`, etc.) que o IDE do Arduino precisa para se comunicar com o ESP32. 
<br>

**Solucionando o problema pela removendo da restrição na Blacklist** 

Abra o arquivo **`/etc/modprobe.d/blacklist.conf`** ou **`/etc/modprobe.d/nome_do_arquivo.conf`** com um editor de texto, e localize a linha

**`blacklist cp210x`**

e comente-a, como ilustrado a seguir: **`# blacklist cp210x`**. Por fim, salve o arquivo e feche o editor.

### 4. Configuração da porta serial de comunicação com placa no Arduino IDE
Vá em <strong><code>Tool &rarr; Port</code></strong> clique em **`/dev/ttyUSBX`** (**`X`** vai ser o número da porta usb em que placa estiver conectada).

## Código (Hello World)
### Arquivo: `smartlamp.ino`
```cpp
// Defina os pinos de LED e LDR
// Defina uma variável com valor máximo do LDR (4000)
// Defina uma variável para guardar o valor atual do LED (10)
// int ledPin;
// int ledValue;

// int ldrPin;
// Faça testes no sensor ldr para encontrar o valor maximo e atribua a variável ldrMax
// int ldrMax;

void setup() {
  // Serial.begin(9600) inicializa uma comunicação serial
  // @ parâmetro:
  //   - 9600, define a taxa de transmissão de dados (baud rate)
  //           para 9600 bits por segundo (bps)
  //   - 115200, podemos definir um velocidade mais alta para sincronizar
  //             como Monitor Serial e não aparecer lixo em caso que velocidade
  //             de transmissão é inferior.
  Serial.begin(9600);

  // pinMode(ledPin, OUTPUT);
  // pinMode(ldrPin, INPUT);

  // Serial.println("Hello, ESP32!") envia uma menssagem de texto pela porta serial
  // O método println imprime dados na porta serial em linha.
  Serial.println("Hello, ESP32!");
  // Serial.printf("SmartLamp Initialized.\n");
}

// Função loop será executada infinitamente pelo ESP32
void loop() {
  //Obtenha os comandos enviados pela serial
  //e processe-os com a função processCommand

  // delay(1000) função de pausa de execução, ou seja, solicita
  // que o programa espere o tempo solicitado para executar a próxima instrução
  delay(1000);  // 1000 milisegundos = 1 segundo
  Serial.println("DevTitans: SmartLamp Conectado!!");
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

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/71a2c305-9a94-4ae8-8581-934768a361ff" />

## Prototipagem e Simulação na placa física ESP32 (DEPLOYMENT)
Imagem da configuração da placa ESP32 prototipada.

Imagem que ilustra a placa ESP32 enviando pela porta serial usb uma messagem que é exibida no Serial Monitor.

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/8ca8b821-07ce-4c4d-9679-376abed48803" />





