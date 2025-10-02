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

## Configurações do Ambiente
### 1. **Instalação e seleção do modelo de ESP32 no Arduino IDE** 

Vá em <strong><code>Tool &rarr; Board</code></strong> clique em **`Boards Manager`**. Em seguinda, no campo de pesquisa escreva ESP32 e clique em instalar esp32 como ilustrado na figura abaixo.

<img width="1028" alt="image" src="https://github.com/user-attachments/assets/d25a03a2-ab3e-4ce9-8cfd-4d414478b3ad" />

Para finalizar a configuração de compilação de placa do ambiente, vá novamente em <strong><code>Tool &rarr; Board &rarr; esp32 </code></strong> e selecione **`ESP32 Dev Module`**.

### 2. **Dar permissões de acesso a porta serial**

No linux, pode ser necessário adicionar permissões ao seu usuário para ter acesso a porta serial. Dessa forma, é necessário inserir o seu usuário ao grupo de dialout, grupo que concede permissões de leitura e escrita para dispositivos seriais no sistema. <br>
Para isso, abra um terminal e insirar esse comando: **`sudo usermod -a -G dialout $USER`**




