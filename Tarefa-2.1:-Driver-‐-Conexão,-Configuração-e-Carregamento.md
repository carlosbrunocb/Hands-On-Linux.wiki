<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
**Pré-requisitos**
- [X] Ambiente Linux com kernel headers e build-essential instalados.
- [X] Firmware da Equipe ESP finalizado e carregado no dispositivo.

<br>

**Ambientação**
- [X] Identificar o Dispositivo: Conecte o SmartLamp e use lsusb para encontrar o VendorID e ProductID.
- [X] Atualizar o Código-Fonte: Em `probe_2025.c`, substitua os placeholders **SUBSTITUA_PELO_VENDORID** e **SUBSTITUA_PELO_PRODUCTID** pelos valores encontrados (em formato hexadecimal, ex: 0x10C4).
- [X] Configurar o Blacklist: Edite **`/etc/modprobe.d/blacklist.conf`** como sudo e adicione a linha blacklist cp210x para impedir que o driver padrão cp210x seja carregado automaticamente.
- [X] Compilar o Driver: Execute make para gerar o arquivo `probe_2025.ko`.
- [X] Carregar e Verificar: Com o SmartLamp conectado, carregue o driver com sudo insmod `probe_2025.ko` e verifique os logs com dmesg.

**Responsáveis e Contribuições**

- **`Carlos Bruno e Rayron`** :: Relatório.
- **`Rayron`** :: Implementação do código, Montagem da prototipação e simulação física.

## Identificação do `VendorID` e `ProductID`
Com a placa ESP32 conectada a uma porta ubs do computador com o sistema operacional Linux, execute o comando **`lsusb`** no terminal para identificar o módulo (driver) padrão de controle que conecta e se comunica com placa ESP32, sendo identificado:

**Bus 001 Device 005: ID 10c4:ea60 Silicon Labs CP210x UART Bridge**

Identificado o módulo, execute o comando **`lsusb -v`** para encontrar `VendorID` e `ProductID` informado pelo módulo conectado no **`Bus 001 Device 005`**, sendo encontrado:

<code>  idVendor           0x10c4 Silicon Labs</code> <br>
<code>  idProduct          0xea60 CP210x UART Bridge</code>

## Edição da Blacklist
O **`cp210x`** é o nome do módulo do kernel do Linux que fornece o driver para as pontes USB para UART (Serial) da Silicon Labs CP210x. E, muitos modelos de placas ESP32 DevKit, bem como outros microcontroladores e adaptadores, utilizam chips da série CP210x (como o CP2102) para gerenciar a comunicação USB com a porta serial. Quando a placa ESP32 (que usa um chip CP210x) for conectada via **usb**, o kernel do Linux reconhece o dispositivo USB (use o comando **`lsusb`** para averiguar o reconhecimento do módulo Silicon Labs CP210x) carregando automaticamente o driver genérico do Linux para o chip CP2102 (o cp210x) criando um dispositivo de porta serial virtual (`/dev/ttyUSB0`, `/dev/ttyUSB1`, etc.) necessário para se comunicar com o ESP32. Dessa forma, para impedir que o **driver padrão `cp210x`** seja carregado automaticamente, é necessário editar a Blacklist para bloqueá-lo.

O Blacklist é uma arquivo de configuração no Linux, **`blacklist.conf`**, usado para impedir que determinados módulos do kernel (drivers) sejam carregados automaticamente durante a inicialização do sistema. Logo, para podermos resolver o conflito de drivers entre o novo driver desenvolvido e driver padrão existente devemos editar o **`blacklist.conf`** seguindos os passos:
- Abra o arquivo **`/etc/modprobe.d/blacklist.conf`** ou **`/etc/modprobe.d/nome_do_arquivo.conf`** com um editor de texto;
- Localize a linha **`# blacklist cp210x`** e descomente para **` blacklist cp210x`**. Caso essa linha não exista no arquivo, adicione esse linha no final dele. Por fim, salve o arquivo e feche o editor.
Com essa configuração, o sistema operacional não carregará o driver padrão do kernel (`cp210x.ko`) antes do driver personalizado (`probe_2025.ko`) que foi desenvolvido. 

O blacklist é usado para impedir que o driver genérico do Linux para o chip CP2102 (o cp210x) seja carregado automaticamente quando o dispositivo (ESP32) é conectado na USB.
Sem esse bloqueio, o sistema operacional carregaria o driver padrão do kernel (cp210x.ko) antes do nosso driver personalizado (probe_2025.ko), e o dispositivo já ficaria ocupado por ele.
Assim, o nosso módulo não conseguiria assumir o controle do SmartLamp, e a função usb_probe() nunca seria chamada.

<img width="534" height="145" alt="Screenshot_20251004_115911-1" src="https://github.com/user-attachments/assets/b9edc130-3f3a-4b88-a5da-8057bcff70bd" />

comandos utilizados para compilar, carregar e descarregar o driver
1. Compilar o driver 
Compila o módulo do kernel a partir do arquivo probe_2025.c e gera o arquivo probe_2025.ko.
comando : bash make

2. Carregar o módulo no kernel
Insere o driver compilado no kernel, tornando-o ativo.
bash sudo insmod probe_2025.ko

3. Verificar se o módulo está carregado
Lista os módulos atualmente carregados e filtra apenas o nosso driver.
bash lsmod | grep probe_2025

4. Visualizar os logs do kernel 
Exibe as mensagens geradas pelo driver (como “SmartLamp: Dispositivo conectado”).
bash sudo dmesg -w

5. Descarregar o módulo
Remove o driver do kernel, liberando o dispositivo USB para recarregar o módulo.
bash sudo rmmod probe_2025