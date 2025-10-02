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

No linux, pode ser necessário adicionar permissões ao seu usuário para ter acesso a porta serial. <br>
Dessa forma, é necessário inserir o seu usuário ao grupo de dialout, grupo que concede permissões de leitura e escrita para dispositivos seriais no sistema. <br>
Para isso, abra um terminal e insirar esse comando: **`sudo usermod -a -G dialout $USER`**

### 3. **Remover restruições do módulo do kernel (driver) `cp210x`**
O **`cp210x`** é o nome do módulo do kernel do Linux que fornece o driver para as pontes USB para UART (Serial) da Silicon Labs CP210x. E, muitos modelos de placas ESP32 DevKit, bem como outros microcontroladores e adaptadores, utilizam chips da série CP210x (como o CP2102) para gerenciar a comunicação USB com a porta serial. No entanto, para alguns sistemas Linux esse módulo pode estar na lista negra (blacklist) implicando o não carregamento automático do driver no sistema. Dessa forma, se o módulo **`cp210x`** estiver na blacklist:
* Quando a placa ESP32 (que usa um chip CP210x) for conectada via **usb**, o kernel do Linux reconhece o dispositivo USB (use o comando **`lsusb`** para averiguar o reconhecimento do módulo Silicon Labs CP210x). No entanto, ele não carregará o driver cp210x correspondente.
* Sem o driver ativo, o kernel não consegue criar o dispositivo de porta serial virtual (`/dev/ttyUSB0`, `/dev/ttyUSB1`, etc.) que o IDE do Arduino precisa para se comunicar com o ESP32. 
<br>

**Solucionando o problema pela removendo da restrição na Blacklist** 

Abra o arquivo **`/etc/modprobe.d/blacklist.conf`** ou **`/etc/modprobe.d/nome_do_arquivo.conf`** com um editor de texto, e localize a linha

**`blacklist cp210x`**

e comente-a, como ilustrado a seguir: **`# blacklist cp210x`**. Por fim, salve o arquivo e feche o editor.






