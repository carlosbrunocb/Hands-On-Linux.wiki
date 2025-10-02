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