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