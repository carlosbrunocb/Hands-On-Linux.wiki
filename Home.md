# **![Ícone do IoT](https://img.icons8.com/external-solidglyph-m-oki-orlando/32/external-iot-web-services-solid-solidglyph-m-oki-orlando.png) DevTitans Hands-on IoT (Desenvolvimento de Driver e Firmware)**

---

## ![](https://img.icons8.com/tiny-glyph/16/list.png) índice de conteúdos

> [Introdução](#Introdução)

> [Firmware](#Firmware)

> [Driver](#Driver)

> [Desenvolvedores](#desenvolvedores)

---

## Introdução
Repositório para o trabalho prático (hands-on) de Desenvolvimento em Internet das Coisas (IoT). O projeto compreende no desenvolvimento de habilidades em programação de microcontroladores interligando hardware com software. Para tais fins, é realizado inicialmente uma ambientação para o manuseio e desenvolvimento sobre a placa ESP32 usando a plataforma arduino por meio de pequenos projetos iniciais: **Teste de Conexão da Placa (Hello World)**,  **Teste do LED** e **Teste do LDR**. O projeto principal implicar em criar uma solução completa de hardware e software que integra um dispositivo ESP32 com um sistema Linux, tendo como objetivo, desenvolver um driver e firmware que **implemente um protocolo de comunicação Serial**.

---
## <a id="Firmware"></a>![](https://img.icons8.com/external-solidglyph-m-oki-orlando/32/external-firmware-mobile-app-development-solid-solidglyph-m-oki-orlando.png) Firmware

Software que incorporado a placa ESP32 para fornecer o controle em baixo nível de comunicação serial via USB com o Driver no Linux. Para o projeto será aplicado o protocolo da comunicação SmartLamp que utiliza comunicação serial via USB para receber comandos e enviar respostas, sendo que, todos os comandos e respostas devem terminar com '\n' (caractere de nova linha).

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

* **`Objetivo`**:
O firmware deve responder corretamente a todos os comandos via Serial e enviar automaticamente RES GET_LDR Z a cada 2 segundos. O LED deve acender/apagar conforme os comandos SET_LED, e os comandos GET devem retornar os valores corretos.

---

## <a id="Driver"></a>![](https://img.icons8.com/ios-filled/32/arduino-uno-board.png) Driver

Software tradutor ou de interface de comunicação entre o sistema operacional e a placa ESP32 (hardware). Suas funcionalidaddes são:
* Identificar o Dispositivo conectando o SmartLamp por meio da VendorID e ProductID;
* Possibilitar o sue carregamento e verificação de atividade;
* Escrever no dispositivo, placa ESP32;
* Ler do dispositivo, placa ESP32;

**`Objetivo`**:
* O driver **`probe_2025.ko`** deve ser carregado sem erros, e as mensagens "SmartLamp: Dispositivo conectado", "SmartLamp: Configurando a porta serial..." e "SmartLamp: Baud rate configurado para 9600" devem aparecer no dmesg.

* Executar **`sudo insmod serial_write_2025.ko`** para ativar o LED do dispositivo que estará desligado, e, deve se acender imediatamente com intensidade máxima. O dmesg deve mostrar as mensagens de log confirmando a conexão, configuração serial e envio do comando.

* Carregando o driver, o dmesg deve exibir: Mensagens de conexão e configuração serial; Mensagem indicando que está aguardando resposta do dispositivo; Mensagem mostrando a resposta completa recebida automaticamente do firmware (ex: "RES GET_LDR 450");  Mensagem com o valor extraído do LDR (ex: "SmartLamp: Valor do LDR: 450"); 

* Receber automaticamente uma mensagem sem precisar enviar comando GET_LDR, pois, o firmware deve enviar dados a cada 2 segundos que será recebido pelo driver.

---

## <a id="desenvolvedores">![](https://img.icons8.com/ios-glyphs/24/conference--v1.png)  Desenvolvedores
Equipe de desenvolvedores, suas resposabilidades e contribuições.


<img width="64" height="64" src="https://img.icons8.com/color/64/badge.png" alt="badge"/>

### **Carlos Bruno Oliveira Lopes**

* [Tarefa 1.1](): Teste de Conexão da Placa (Hello World)
  * Conectar a placa ESP32 ao computador via cabo USB;
  * Abrir a Arduino IDE, selecionar o modelo correto da placa ESP32 (Board) e a porta serial (Port) correspondente;
  * Escrever um sketch que inicializa a comunicação serial e imprima uma mensagem de sucesso na função setup();
  * Compilar e carregar o sketch na placa ESP32.
  * E abrir o Monitor Serial (Ctrl+Shift+M) e verificar se a mensagem é exibida corretamente.

* [Tarefa 1.2](): Teste do LED 
  * Montar o Circuito no protoboard;
    * Conectar um pino GPIO de saída ao resistor.
    * Conectar o outro lado do resistor ao terminal longo (anodo) do LED.
    * Conectar o terminal curto (catodo) do LED ao pino GND da placa.
  * Escrever o Código "Blink". 
    * Criar um sketch que configure o pino do LED como OUTPUT no setup().
    * Na função loop(), usar digitalWrite() para ligar o LED com delay de 2 segundos, então, desliguar o LED e espersr mais 2 segundos.
  * Carregar e Testar. 
    * Carreguar o código na placa e observar se o LED pisca em intervalos de 2 segundos.
  * Finalizar em Estado Desligado. 
    * Codificar de formar que após piscar algumas vezes, o LED permaneça desligado. Isso é importante para a tarefa de escrita do driver.

* [Tarefa 1.3](): Teste do LDR

### **Tiago Dos Santos de Souza**

* _**Task 01**_: descriçao 01.
* _**Task 02**_: descriçao 02.


### **Rayron da Costa Magalhães**

* _**Task 01**_: atividade 2.1: Driver Driver - Conexão, Configuração e Carregamento.
comando no terminal lsusb
encontramos:
 
Bus 001 Device 005: ID 10c4:ea60 Silicon Labs CP210x UART Bridge

lsusb -v 
encontramos procurando pelo Bus 001 Device 005
  idVendor           0x10c4 Silicon Labs
  idProduct          0xea60 CP210x UART Bridge

O blacklist é usado para impedir que o driver genérico do Linux para o chip CP2102 (o cp210x) seja carregado automaticamente quando o dispositivo (ESP32) é conectado na USB.
Sem esse bloqueio, o sistema operacional carregaria o driver padrão do kernel (cp210x.ko) antes do nosso driver personalizado (probe_2025.ko), e o dispositivo já ficaria ocupado por ele.
Assim, o nosso módulo não conseguiria assumir o controle do SmartLamp, e a função usb_probe() nunca seria chamada.
<img width="1920" height="1080" alt="Screenshot_20251004_114108-1" src="https://github.com/user-attachments/assets/ffd0c2a6-5e29-455a-9635-d648794b1a4e" />

<html><head></head><body>
Etapa | Descrição | Comando
-- | -- | --
1. Compilar o driver | Compila o módulo do kernel a partir do arquivo probe_2025.c e gera o arquivo probe_2025.ko. | bash make
2. Carregar o módulo no kernel | Insere o driver compilado no kernel, tornando-o ativo. | bash sudo insmod probe_2025.ko
3. Verificar se o módulo está carregado | Lista os módulos atualmente carregados e filtra apenas o nosso driver. | bash lsmod \| grep probe_2025
4. Visualizar os logs do kernel | Exibe as mensagens geradas pelo driver (como “SmartLamp: Dispositivo conectado”). | bash sudo dmesg -w
5. Descarregar o módulo | Remove o driver do kernel, liberando o dispositivo USB para recarregar o módulo. | bash sudo rmmod probe_2025

</body></html>

* _**Task 02**_: descriçao 02.


### **Marcos André Araújo Costa**

* _**Task 01**_: descriçao 01.
* _**Task 02**_: descriçao 02.

### **Poliana Cavalcante Tomé**

* _**Task 01**_: descriçao 01.
* _**Task 02**_: descriçao 02.

### **Rafael Oliveira Moreira**

* _**Task 01**_: descriçao 01.
* _**Task 02**_: descriçao 02.


### **Desenvolvedor**

* _**Task 01**_: descriçao 01.
* _**Task 02**_: descriçao 02.
---

