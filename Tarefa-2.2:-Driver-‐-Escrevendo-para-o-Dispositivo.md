<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
**Pré-requisitos**
- [X] Tarefa 2.1 - Conexão e Configuração do Driver, completa e validada.
- [X] O LED no dispositivo SmartLamp deve iniciar desligado, conforme a Tarefa 1.2.
- [X] Firmware da Equipe ESP finalizado e carregado no dispositivo.

<br>

**Ambientação**
- [X] Implementar usb_write_serial. <br>
Na função usb_write_serial:
  - Formatar o comando no buffer `usb_out_buffer` no formato `"COMANDO PARAMETRO\n"` usando sprintf.
  - Enviar o buffer pela USB usando `usb_bulk_msg`.
  - Verifiquar o valor de retorno. Se diferente de 0, imprimir uma mensagem de erro e retorne -1. Se sucesso, retorne 0.
- [X] Ativar o Envio no usb_probe. Na função usb_probe, descomentar a linha que chama `usb_write_serial("SET_LED", 100)`.
- [X] Compilar e Testar. Executar make para compilar o driver. Com o SmartLamp conectado e firmware rodando, carregue o driver com sudo `insmod serial_write_2025.ko`.

**Responsáveis e Contribuições**

- **`Carlos Bruno e Poliana`** :: Relatório.
- **`Poliana`** :: Implementação do código, Montagem da prototipação e simulação física.

## Código (Driver - `serial_write_2025.c`)

