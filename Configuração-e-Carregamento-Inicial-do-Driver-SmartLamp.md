# LEIA ESTE AVISO
Apesar do código ter sido terminado e entregue nessa sexta-feira (15/05/2026), este relatório teve início no dia 16/05/2026. Isso significa que - enquanto os relatórios das tasks 2.1, 2.2, 2.3 e 2.4 eram escritos -, estive sem acesso à protoboard do SmartLamp, que fica guardada na sala de aula.

Mas que fique claro: o código disponível no repositório (segundo testes realizados) funciona corretamente, e foi desenvolvido pelo aluno Thiago Chaves entre os dias 13/05 e 15/05.

Dito isso, para poder registrar as fotos e listar os comandos solicitados pelas tarefas do Hands-On-Linux, percebi que só havia uma única saída clara: comprar os meus próprios ESP32, jumpers, resitores, LEDs, protoboard, LDR e cabo de alimentação. 

Tendo os itens em mãos, repliquei o mesmo circuito da subequipe "Firmware e Protótipo" (1.1, 1.2, 1.3, 1.4). No entanto, por falta de recursos, utilizei o ESP32 modelo QinHeng Electronics CH340 (ao invés do ESP32 Silicon Labs CP2102, que é usado em sala) e não pude colocar um LDR na protoboard (que ainda assim pude testar, pois o pino 32 pôde detectar variações no ambiente e mostrar números aleatórios entre 0 e 50). O código utilizado para o firmware continua sendo o mesmo feito pela equipe anterior, porém com "ldrPin = 32".

## Comparação entre os circuitos
Segue uma foto para garantir ao professor que, na prática, o circuito aqui feito é o mesmo montado pela subequipe "Firmware e Protótipo": 

* Circuito construído pela subequipe "Driver Smartlamp": 
<img width="400" height="300" alt="20260517_153225" src="https://github.com/user-attachments/assets/18b7db63-4639-40c5-9608-a0392c6d035c" />

* Circuito construído pela subequipe "Firmware e Protótipo" (veja a seção "Prototipação e Teste do LED"): 
<img width="273" height="163" alt="590775219-a5a4bd49-1663-42ed-a96c-a142f8d8cc88" src="https://github.com/user-attachments/assets/cb502603-dd0e-45bf-b8cb-bf6641f7aed9" />

## ESP32 QinHeng Electronics CH340 x ESP32 Silicon Labs CP2102
Dado que o ESP32 que consegui comprar não era da Silicon Labs, foi configurado:
* `blacklist cdc_acm` em "/etc/modprobe.d/blacklist.conf" (ao invés de `blacklist cp210x`);
* VENDOR_ID=0x1a86 (ao invés de 0x10C4);
* PRODUCT_ID=0x55d4 (ao invés de 0xEA60).

Além disso, para testes, esta equipe reconfigurou o código para funcionar tanto no modelo CH340 quanto no modelo CP2102. O processamento do código teve que ser alterado porque as mensagens de controle do CP2102 (0x41, 0x0001, 0x1E) não servem para o CH340. E também porque esse segue o padrão CDC-ACM (Communication Device Class - Abstract Control Model), o que significa que o ESP32 da QinHeng Electronics possui duas interfaces, e os endpoints de dados estão presentes apenas na segunda.

Segue o código utilizado para o relatório: 

```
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

// AVISO: Para que este driver possa executar sobre a porta USB do ESP32, 
// é necessário colocar um dos seguintes drivers no /etc/modprobe.d/blacklist.conf,
// dependendo do modelo de ESP32 utilizado:
//  -> ESP32 CP2102:
//      "blacklist cp210x"
//  -> ESP32 CH340:
//      "blacklist cdc_acm"

#define VENDOR_CP2102  0x10C4
#define PRODUCT_CP2102 0xEA60

#define VENDOR_CH340   0x1a86
#define PRODUCT_CH340  0x55d4

static const struct usb_device_id id_table[] = { 
    { USB_DEVICE(VENDOR_CP2102, PRODUCT_CP2102) }, 
    { USB_DEVICE(VENDOR_CH340, PRODUCT_CH340) }, 
    {} /* Fim da lista de ESP32s */
};

static int  usb_probe(struct usb_interface *ifce, const struct usb_device_id *id); // Executado quando o dispositivo é conectado na USB
static void usb_disconnect(struct usb_interface *ifce);

// Estrutura padrão CDC para configuração de porta serial
struct cdc_line_coding {
    __le32 dwDTERate;   // Baud rate
    __u8   bCharFormat; // Stop bits (0 = 1 stop bit)
    __u8   bParityType; // Paridade (0 = none)
    __u8   bDataBits;   // Data bits (8)
} __attribute__((packed));

// Função para configurar os parâmetros seriais do CP2102 e do CH340 via Control-Messages
static int smartlamp_config_serial(struct usb_device *dev)
{
    int ret;
    u16 vendor = le16_to_cpu(dev->descriptor.idVendor);

    if (vendor == VENDOR_CP2102) {
        // ==========================================
        // Lógica para o CP2102 (Silicon Labs)
        // ==========================================
        u32 *baudrate;
        printk(KERN_INFO "SmartLamp: Configurando CP2102...\n");

        // 1. Habilita UART
        ret = usb_control_msg(dev, usb_sndctrlpipe(dev, 0),
                              0x00, 0x41, 0x0001, 0, NULL, 0, 1000);

        if (ret < 0) {
            return ret;
        }

        // 2. Define Baud Rate
        baudrate = kmalloc(sizeof(u32), GFP_KERNEL);
        if (!baudrate) return -ENOMEM;
        
        *baudrate = 9600;

        ret = usb_control_msg(dev, usb_sndctrlpipe(dev, 0),
                              0x1E, 0x41, 0, 0, baudrate, sizeof(u32), 1000);

        kfree(baudrate);

        if (ret < 0) {
            return ret;
        }

        printk(KERN_INFO "SmartLamp: Baud rate CP2102 configurado.\n");
        return 0;

    } else if (vendor == VENDOR_CH340) {
        // ==========================================
        // Lógica para o CH340 (CDC ACM)
        // ==========================================
        struct cdc_line_coding *line_coding;
        printk(KERN_INFO "SmartLamp: Configurando CH340 (CDC ACM)...\n");

        line_coding = kmalloc(sizeof(struct cdc_line_coding), GFP_KERNEL);
        if (!line_coding) return -ENOMEM;

        line_coding->dwDTERate = cpu_to_le32(9600);
        line_coding->bCharFormat = 0; 
        line_coding->bParityType = 0;
        line_coding->bDataBits = 8;

        ret = usb_control_msg(dev, usb_sndctrlpipe(dev, 0),
                              0x20, 0x21, 0, 0, 
                              line_coding, sizeof(struct cdc_line_coding), 1000);
        
        kfree(line_coding);
        if (ret < 0) {
            return ret;
        }
        
        printk(KERN_INFO "SmartLamp: Baud rate CH340 configurado.\n");
        return 0;
    }

    printk(KERN_ERR "SmartLamp: Dispositivo desconhecido.\n");
    return -ENODEV;
}

MODULE_DEVICE_TABLE(usb, id_table);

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
    int err, ret;
    u16 vendor;

    smartlamp_device = interface_to_usbdev(interface);
    vendor = le16_to_cpu(smartlamp_device->descriptor.idVendor);

    // Regra exclusiva para o CH340: Ignorar a interface de controle (0)
    if (vendor == VENDOR_CH340 && interface->cur_altsetting->desc.bInterfaceNumber != 1) {
        printk(KERN_INFO "SmartLamp: Ignorando interface de controle do CH340\n");
        return -ENODEV; 
    }

    printk(KERN_INFO "SmartLamp: Dispositivo de dados conectado...\n");

    // 1. Procura os endpoints com segurança
    err = usb_find_common_endpoints(interface->cur_altsetting, &usb_endpoint_in, &usb_endpoint_out, NULL, NULL);
    if (err) {
        printk(KERN_ERR "SmartLamp: Endpoints IN/OUT nao encontrados (erro %d)\n", err);
        return err; // Impede o Kernel Panic
    }

    // 2. Aloca buffers
    usb_max_size = usb_endpoint_maxp(usb_endpoint_in);
    usb_in = usb_endpoint_in->bEndpointAddress;
    usb_out = usb_endpoint_out->bEndpointAddress;
    
    usb_in_buffer = kmalloc(usb_max_size, GFP_KERNEL);
    if (!usb_in_buffer) return -ENOMEM;
    
    usb_out_buffer = kmalloc(usb_max_size, GFP_KERNEL);
    if (!usb_out_buffer) {
        kfree(usb_in_buffer);
        return -ENOMEM;
    }

    // 3. Configura a porta serial chamando a função smartlamp_config_serial()
    ret = smartlamp_config_serial(smartlamp_device);
    if (ret) {
        printk(KERN_ERR "SmartLamp: Falha na configuracao da serial\n");
        kfree(usb_in_buffer);
        kfree(usb_out_buffer);
        return ret;
    }

    printk(KERN_INFO "SmartLamp: Driver inicializado com sucesso!\n");
    return 0;
}

// Executado quando o dispositivo USB é desconectado da USB
static void usb_disconnect(struct usb_interface *interface) {
    printk(KERN_INFO "SmartLamp: Dispositivo desconectado.\n");
    kfree(usb_in_buffer);                   // Desaloca buffers
    kfree(usb_out_buffer);
}
```

# Identificacão do ESP32 entre os dispositivos USB 
Para que o driver pudesse identificar o dispositivo ESP32, foi utilizado o comando `lsusb` para verificar o vendor ID e o product ID.
<img width="808" height="188" alt="lsusb2026" src="https://github.com/user-attachments/assets/5ce8e397-6281-4f15-b604-6773d5d7157f" />

# Instalação do módulo probe_2025
Para instalar o módulo, foram seguidos os seguintes comandos:
```
sudo nano /etc/modprobe.d/blacklist.conf
make
sudo insmod probe_2025.ko
make clean
```
O comando sudo nano /etc/modprobe.d/blacklist.conf` serve para incluir em uma espécie de "lista negra" o driver padrão responsável por fazer o Linux se conectar ao ESP32 CH340, de nome "cdc_acm". Caso não haja esse passo, o driver padrão irá tomar para si o ESP32 antes que o probe_2025 consiga, impedindo que o probe_2025 possa fazer qualquer coisa com o circuito. Segue como deve estar no arquivo "blacklist.conf":
```
#Substituting the USB driver for a custom one from Devtitans' Hands-On-Linux
blacklist cdc_acm
```
Em um segundo terminal, foi utilizado o comando `dmesg -w para visualizar os outputs dos drivers em tempo real. Com o ESP32 no conectado ao USB e então enviando o comando "sudo insmod probe_2025.ko", o seguinte output aparece: 
 
<img width="841" height="174" alt="Sucesso1-1" src="https://github.com/user-attachments/assets/80159d4b-e5d7-4baf-aaae-bc13fd5df53d" />

Para verificar se o módulo tinha sido realmente carregado, usou-se o comando `lsmod | grep probe`. Para descarregar o módulo, usou-se `sudo rmmod probe_2025`.

# Contribuições
Contribuiu para as tasks 2.1, 2.2, 2.3 e 2.4 o membro de equipe Thiago Chaves.
