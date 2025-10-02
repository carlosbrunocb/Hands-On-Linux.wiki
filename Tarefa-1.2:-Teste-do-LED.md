<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
**Pré-requisitos**
- [X] Tarefa 1.1 - Teste de Conexão da Placa.
- [X] Componentes: 1 LED, 1 Resistor, protoboard e jumpers.

<br>

**Ambientação**
- [X] Montar o Circuito: Conecte um pino GPIO de saída ao resistor. Conecte o outro lado do resistor ao terminal longo (anodo) do LED. Conecte o terminal curto (catodo) do LED ao pino GND da placa.
- [X] Escrever o Código "Blink": Crie um sketch que configure o pino do LED como OUTPUT no setup(). Na função loop(), use digitalWrite() para ligar o LED, espere 2 segundos com delay(2000), desligue o LED e espere mais 2 segundos.
- [X] Adicionar no código as instruções de que, após piscar algumas vezes, o LED permaneça desligado.
- [X] Carregar e Testar: Carregue o código na placa e observe se o LED pisca em intervalos de 2 segundos por um pré-derteminado número de ciclos.