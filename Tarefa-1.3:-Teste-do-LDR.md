<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
**Pré-requisitos**
- [X] Tarefa 1.1 - Teste de Conexão da Placa.
- [X] Componentes: 1 LDR, 1 Resistor (10kΩ), protoboard e jumpers.

<br>

**Ambientação**
- [X] Montar o Circuito: 
  * Monte um divisor de tensão: conecte o pino 3.3V a uma perna do LDR. 
  * Conecte a outra perna do LDR a um pino de ADC. 
  * No mesmo ponto de conexão, ligue o resistor de 10kΩ, e a outra ponta do resistor ao GND.
- [X] Escrever o Código de Leitura: Crie um sketch que, na função `loop()`, lê o valor do pino ADC com `analogRead()` e o imprime no Monitor Serial com `Serial.println()`.
- [X] Carregar e Testar: Carregue o código e abra o Monitor Serial. Cubra o LDR com a mão e aponte uma luz para ele, observando a variação dos valores lidos no monitor.

## Configurações do Circuito para teste na placa
### Esquema de configuração do circuito para a prototipação
Imagem do esquema de configuração do circuito para prototipação usando a placa ESP32 e o sensor LDR. Na prototipagem é utilizado o pino 34 (GPIO 34, _General Purpose Input/Output_ - Entrada/Saída de Propósito Geral). A alimentação de **`3.3V`** no pino **3V3** é usado para alimentar o sensor pela ligação VCC. O circuito é fechado pela ligação GND do ESP32 intermediada pelo resistor de 10kΩ com o pino GND do sensor LDR.
<img width="892" alt="image" src="https://github.com/user-attachments/assets/8ac9c4a4-b3eb-4154-a587-481b707fd3a3" />
