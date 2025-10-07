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