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

## Código (Driver - Módulo `serial_write_2025.c`)
Módulo que implementa a escrita no dispositivo via USB para enviar uma messagem para placa ESP32 que acende o LED com intensidade máxima.
```cpp
#include <linux/module.h>
#include <linux/usb.h>
#include <linux/slab.h>

MODULE_AUTHOR("DevTITANS <devtitans@icomp.ufam.edu.br>");
MODULE_DESCRIPTION("Driver de acesso ao SmartLamp (ESP32 com Chip Serial CP2102)");
MODULE_LICENSE("GPL");


#define MAX_RECV_LINE 100 // Tamanho máximo de uma linha de resposta do dispositivo USB

static struct usb_device *smartlamp_device;        // Referência para o dispositivo USB
static uint usb_in, usb_out;                       // Endereços das portas de entrada e saida da USB
static char *usb_in_buffer, *usb_out_buffer;       // Buffers de entrada e saída da USB
static int usb_max_size;                           // Tamanho máximo de uma mensagem USB

#define VENDOR_ID   0x10c4    // Vendor ID do CP2102 (Silicon Labs)
#define PRODUCT_ID  0xea60    // Product ID do CP2102

static const struct usb_device_id id_table[] = { { USB_DEVICE(VENDOR_ID, PRODUCT_ID) }, {} };

static int  usb_probe(struct usb_interface *ifce, const struct usb_device_id *id); // Executado quando o dispositivo é conectado na USB
static void usb_disconnect(struct usb_interface *ifce);                            // Executado quando o dispositivo USB é desconectado da USB
static int  usb_write_serial(char *cmd, int param);                                // Executado para enviar um comando para o dispositivo

// Função para configurar os parâmetros seriais do CP2102 via Control-Messages
static int smartlamp_config_serial(struct usb_device *dev)
{
    int ret;
    u32 baudrate = 115200; // Defina o baud rate que seu ESP32 usa!

    printk(KERN_INFO "SmartLamp: Configurando a porta serial...\n");

    // 1. Habilita a interface UART do CP2102
    //    Comando específico do vendor Silicon Labs (CP210X_IFC_ENABLE)
    //    bmRequestType: 0x41 (Vendor, Host-to-Device, Interface)
    //    bRequest: 0x00 (CP210X_IFC_ENABLE)
    //    wValue: 0x0001 (UART Enable)
    ret = usb_control_msg(dev, usb_sndctrlpipe(dev, 0),
                          0x00, 0x41, 0x0001, 0, NULL, 0, 1000);
    if (ret)
    {
        printk(KERN_ERR "SmartLamp: Erro ao habilitar a UART (código %d)\n", ret);
        return ret;
    }

    // 2. Define o baud rate
    //    Comando específico do vendor Silicon Labs (CP210X_SET_BAUDRATE)
    //    bRequest: 0x1E (CP210X_SET_BAUDRATE)
    ret = usb_control_msg(dev, usb_sndctrlpipe(dev, 0),
                          0x1E, 0x41, 0, 0, &baudrate, sizeof(baudrate), 1000);
    if (ret < 0)
    {
        printk(KERN_ERR "SmartLamp: Erro ao configurar o baud rate (código %d)\n", ret);
        return ret;
    }

    printk(KERN_INFO "SmartLamp: Baud rate configurado para %d\n", baudrate);
    return 0;
}

MODULE_DEVICE_TABLE(usb, id_table);
bool ignore = true;

static struct usb_driver smartlamp_driver = {
    .name        = "smartlamp",     // Nome do driver
    .probe       = usb_probe,       // Executado quando o dispositivo é conectado na USB
    .disconnect  = usb_disconnect,  // Executado quando o dispositivo é desconectado na USB
    .id_table    = id_table,        // Tabela com o VendorID e ProductID do dispositivo
};

module_usb_driver(smartlamp_driver);

// Executado quando o dispositivo é conectado na USB
static int usb_probe(struct usb_interface *interface, const struct usb_device_id *id) {
    struct usb_endpoint_descriptor *usb_endpoint_in, *usb_endpoint_out;
    int ret;

    printk(KERN_INFO "SmartLamp: Dispositivo conectado ...\n");

    // Detecta portas e aloca buffers de entrada e saída de dados na USB
    smartlamp_device = interface_to_usbdev(interface);
    ignore =  usb_find_common_endpoints(interface->cur_altsetting, &usb_endpoint_in, &usb_endpoint_out, NULL, NULL);
    usb_max_size = usb_endpoint_maxp(usb_endpoint_in);
    usb_in = usb_endpoint_in->bEndpointAddress;
    usb_out = usb_endpoint_out->bEndpointAddress;
    usb_in_buffer = kmalloc(usb_max_size, GFP_KERNEL);
    usb_out_buffer = kmalloc(usb_max_size, GFP_KERNEL);

    // Chama a função para configurar a porta serial antes de usar
    ret = smartlamp_config_serial(smartlamp_device);
    if (ret)
    {
        printk(KERN_ERR "SmartLamp: Falha na configuração da serial\n");
        kfree(usb_in_buffer);
        kfree(usb_out_buffer);
        return ret;
    }

    // TASK 2.2: Chame a função usb_write_serial para enviar o comando SET_LED com valor 100
    // Descomente a linha abaixo e implemente a função usb_write_serial
    ret = usb_write_serial("SET_LED", 100);

    return 0;
}

// Executado quando o dispositivo USB é desconectado da USB
static void usb_disconnect(struct usb_interface *interface) {
    printk(KERN_INFO "SmartLamp: Dispositivo desconectado.\n");
    kfree(usb_in_buffer);                   // Desaloca buffers
    kfree(usb_out_buffer);
}

// Envia um comando para o dispositivo USB
// Exemplo de uso: usb_write_serial("SET_LED", 80);
// Exemplo de uso: usb_write_serial("GET_LDR", 0);
// Envia comando para o ESP32 via USB
static int usb_write_serial(char *cmd, int param)
{
    int ret, actual_length;

    printk(KERN_INFO "SmartLamp: Enviando comando: %s %d\n", cmd, param);

    snprintf(usb_out_buffer, usb_max_size, "%s %d\n", cmd, param);

    ret = usb_bulk_msg(smartlamp_device,
                       usb_sndbulkpipe(smartlamp_device, usb_out),
                       usb_out_buffer,
                       strlen(usb_out_buffer),
                       &actual_length,
                       1000); // Timeout: 1000ms

    if (ret != 0) {
        printk(KERN_ERR "SmartLamp: Erro ao enviar comando (ret = %d)\n", ret);
        return ret;
    }

    printk(KERN_INFO "SmartLamp: Comando enviado com sucesso (%d bytes).\n", actual_length);
    return 0;
}
```

## Prototipagem Física e Simulação na placa física ESP32 (DEPLOYMENT)
Imagem com configuração de prototipação e executando mensagem de envio **`SET_LED 100`** via Serial Monitor para acender o LED.

<img width="512" alt="image" src="https://github.com/user-attachments/assets/9beba4ac-bcf9-4d24-8031-395d9aa398b4" />


