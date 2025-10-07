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