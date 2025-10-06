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

## Protocolo de Comunicação SmartLamp
O protocolo da comunicação SmartLamp é o protocolo implementado para o software de comunicação do firmware a ser executado no ESP32 para comunicar-se via usb com o driver de controle no Linux. Ele utiliza a comunicação serial via USB para receber comandos e enviar respostas, sendo que, todos os comandos e respostas na aplicação devem terminar com '\n' (caractere de nova linha). <br>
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


Software que incorporado a placa ESP32 para fornecer o controle em baixo nível de comunicação serial via USB com o Driver no Linux. Para o projeto será aplicado o protocolo da comunicação SmartLamp que utiliza comunicação serial via USB para receber comandos e enviar respostas, sendo que, todos os comandos e respostas devem terminar com '\n' (caractere de nova linha).