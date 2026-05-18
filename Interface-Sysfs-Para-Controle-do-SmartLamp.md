# O que é o Sysfs?
Segundo a [documentacão do kernel](https://docs.kernel.org/filesystems/sysfs.html), sysfs é um sistema de arquivos baseado em RAM. No carregamento de um novo módulo pro kernel, uma pasta é criada no sysfs (com o nome /sys/) para armazenar e disponibilizar variáveis desse módulo para o espaco do usuário.

A última versão do driver smartlamp interage com o LDR, o LED e threshold do LDR através de arquivos armazenados em "/sys/kernel/smartlamp". Eles são:
* /sys/kernel/smartlamp/led
* /sys/kernel/smartlamp/ldr
* /sys/kernel/smartlamp/threshold

# Demonstracão
<img width="1000" height="500" alt="Screenshot from 2026-05-18 00-47-05" src="https://github.com/user-attachments/assets/3e2ffa4c-9783-46d5-b8e6-58db5754249a" />

# Dificuldades encontradas
A parte mais difícil de se lidar nesse trabalho foi quanto a bugs silenciosos, a instabilidade das mensagens do ESP32 (que às vezes simplesmente param de vir, e era igual no ESP32 da sala de aula) e ter que ficar alternando entre o meu driver e o driver padrão, sem ter um segundo computador. A parte da fragmentacão de mensagens. Também a imcompatibilidade dos 2 modelos de ESP32. Mas, no final, deu tudo certo, e aprendi bastante refazendo o que o time de Prototipacão fez, lendo a documentacão do Kernel, consultando várias informacões online (bote muita informacão nisso). Agradeco pelo trabalho.

E também eu verifiquei no meu código do repositório que coloquei "GET_THRESHOLD" e "SET_THRESHOLD" no meu código final, sysfs_2025.c, ao invés de "GET_TRESHOLD" e "SET_TRESHOLD" (sei que THRESHOLD é o gramaticalmente certo, mas o código do ESP32 que fizeram tem TRESHOLD). O código definitivo está abaixo.

# Código final
```
#include <linux/module.h>
#include <linux/usb.h>
#include <linux/slab.h>

MODULE_AUTHOR("DevTITANS <devtitans@icomp.ufam.edu.br>");
MODULE_DESCRIPTION("Driver de acesso ao SmartLamp (ESP32 com Chip Serial CP2102)");
MODULE_LICENSE("GPL");

#define MAX_RECV_LINE 100 // Tamanho máximo de uma linha de resposta do dispositivo USB

static char recv_line[MAX_RECV_LINE];              // Buffer para armazenar linha completa recebida
static struct usb_device *smartlamp_device;        // Referência para o dispositivo USB
static uint usb_in, usb_out;                       // Endereços das portas de entrada e saida da USB
static char *usb_in_buffer, *usb_out_buffer;       // Buffers de entrada e saída da USB
static int usb_max_size;                           // Tamanho máximo de uma mensagem USB

// AVISO: Para que este driver possa executar sobre a porta USB do ESP32, 
// é necessário colocar um dos seguintes drivers no /etc/modprobe.d/blacklist.conf,
// dependendo do modelo de ESP32 utilzado:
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

// Estrutura padrão CDC para configuração de porta serial
struct cdc_line_coding {
    __le32 dwDTERate;   // Baud rate
    __u8   bCharFormat; // Stop bits (0 = 1 stop bit)
    __u8   bParityType; // Paridade (0 = none)
    __u8   bDataBits;   // Data bits (8)
} __attribute__((packed));

static int  usb_probe(struct usb_interface *ifce, const struct usb_device_id *id); // Executado quando o dispositivo é conectado na USB
static void usb_disconnect(struct usb_interface *ifce);                            // Executado quando o dispositivo USB é desconectado da USB
static int  usb_write_serial(char *cmd, int param);                                // Executado para enviar um comando para o dispositivo
static int  usb_read_serial(char *cmd);                                            // Executado para ler a resposta esperada da porta serial

// Executado quando o arquivo /sys/kernel/smartlamp/{led, ldr, threshold} é lido
// Exemplo: cat /sys/kernel/smartlamp/led
static ssize_t attr_show(struct kobject *sys_obj, struct kobj_attribute *attr, char *buff);

// Executado quando o arquivo /sys/kernel/smartlamp/{led, ldr, threshold} é escrito
// Exemplo: echo "100" | sudo tee /sys/kernel/smartlamp/led
static ssize_t attr_store(struct kobject *sys_obj, struct kobj_attribute *attr, const char *buff, size_t count);

// Variáveis para criar os arquivos em /sys/kernel/smartlamp/{led, ldr, threshold}
static struct kobj_attribute  led_attribute       = __ATTR(led, S_IRUGO | S_IWUSR, attr_show, attr_store);
static struct kobj_attribute  ldr_attribute       = __ATTR(ldr, S_IRUGO | S_IWUSR, attr_show, attr_store);
static struct kobj_attribute  threshold_attribute = __ATTR(threshold, S_IRUGO | S_IWUSR, attr_show, attr_store);
static struct attribute      *attrs[]             = { &led_attribute.attr, &ldr_attribute.attr, &threshold_attribute.attr, NULL };
static struct attribute_group attr_group          = { .attrs = attrs };
static struct kobject        *sys_obj;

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

        // 3. Habilita DTR e RTS no CP2102 (Comando 0x07, Valor 0x0303)
        ret = usb_control_msg(dev, usb_sndctrlpipe(dev, 0),
                              0x07, 0x41, 0x0303, 0, NULL, 0, 1000);
        if (ret < 0) {
            printk(KERN_ERR "SmartLamp: Erro ao habilitar DTR/RTS no CP2102\n");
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

        // 4. Habilita DTR e RTS no CH340 (Comando 0x22, Valor 0x03)
        // bmRequestType 0x21, bRequest 0x22 (SET_CONTROL_LINE_STATE)
        ret = usb_control_msg(dev, usb_sndctrlpipe(dev, 0),
                              0x22, 0x21, 0x03, 0, NULL, 0, 1000);
        if (ret < 0) {
            printk(KERN_ERR "SmartLamp: Erro ao habilitar DTR/RTS no CH340\n");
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

    printk(KERN_INFO "SmartLamp: Dispositivo conectado ...\n");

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
    if (ret)
    {
        printk(KERN_ERR "SmartLamp: Falha na configuração da serial\n");
        kfree(usb_in_buffer);
        kfree(usb_out_buffer);
        return ret;
    }

    // Cria os arquivos /sys/kernel/smartlamp/led, /sys/kernel/smartlamp/ldr e /sys/kernel/smartlamp/threshold
    sys_obj = kobject_create_and_add("smartlamp", kernel_kobj);
    if (!sys_obj) {
        kfree(usb_in_buffer);
        kfree(usb_out_buffer);
        return -ENOMEM;
    }

    ret = sysfs_create_group(sys_obj, &attr_group);
    if (ret) {
        printk(KERN_ERR "SmartLamp: Erro ao criar arquivos no sysfs\n");
        kobject_put(sys_obj);
        kfree(usb_in_buffer);
        kfree(usb_out_buffer);
        return ret;
    }

    return 0;
}

// Executado quando o dispositivo USB é desconectado da USB
static void usb_disconnect(struct usb_interface *interface) {
    printk(KERN_INFO "SmartLamp: Dispositivo desconectado.\n");

    if (sys_obj) {
        sysfs_remove_group(sys_obj, &attr_group);
        kobject_put(sys_obj);
    }

    kfree(usb_in_buffer);                   // Desaloca buffers
    kfree(usb_out_buffer);
}

// Envia um comando para o dispositivo USB.
// Esta função deve reaproveitar a implementação feita na Tarefa 2.2.
// Em sysfs_2025.c, param >= 0 indica comando com parâmetro (ex: SET_LED 80)
// e param < 0 indica comando sem parâmetro (ex: GET_LDR).
// Exemplos de uso:
// - usb_write_serial("SET_LED", 80) deve enviar "SET_LED 80\n"
// - usb_write_serial("GET_LDR", -1) deve enviar "GET_LDR\n"
static int usb_write_serial(char *cmd, int param) {
    int ret, actual_size;

    printk(KERN_INFO "SmartLamp: Enviando comando: %s %d\n", cmd, param);

    // TASK 2.4: adapte aqui a solução da Tarefa 2.2.
    // Dica: quando param for negativo, envie apenas "COMANDO\n".
    // Quando param for 0 ou maior, envie "COMANDO PARAMETRO\n".
    // Depois, envie o buffer pela USB usando usb_bulk_msg.

    if (param < 0) { // Comando sem parâmetro (Ex: GET_LDR)
        sprintf(usb_out_buffer, "%s\n", cmd);
    } else {         // Comando com parâmetro (Ex: SET_LED 100)
        sprintf(usb_out_buffer, "%s %d\n", cmd, param);
    }

    ret = usb_bulk_msg(smartlamp_device, usb_sndbulkpipe(smartlamp_device, usb_out),
                       usb_out_buffer, strlen(usb_out_buffer), &actual_size, 1000);
    if (ret) {
        return -1;
    }

    return 0;
}

// Lê respostas da porta serial até encontrar uma resposta para o comando esperado.
// Esta função deve reaproveitar a implementação feita na Tarefa 2.3.
// O parâmetro cmd indica qual resposta deve ser aceita.
// Exemplos:
// - usb_read_serial("GET_LDR") deve aceitar "RES GET_LDR 45\n" e retornar 45.
// - usb_read_serial("SET_LED") deve aceitar "RES SET_LED 1\n" e retornar 1.
// Mensagens de outros comandos devem ser ignoradas.
static int usb_read_serial(char *cmd) {
    int ret, actual_size;
    int recv_size = 0;  // Quantidade de caracteres já recebidos em recv_lineContribuiu para as tasks 2.1, 2.2, 2.3 e 2.4 o membro de equipe Thiago Chaves.
    int i;
    int value = -1;
    char prefix[32];

    sprintf(prefix, "RES %s", cmd); // Monta o prefixo esperado (Ex: "RES GET_LDR")

    printk(KERN_INFO "SmartLamp: Aguardando resposta para %s...\n", cmd);

    // TASK 2.4: adapte aqui a solução da Tarefa 2.3.
    //
    // IMPORTANTE: Os dados podem chegar fragmentados (byte a byte ou em blocos)
    // Você deve acumular os dados em recv_line até encontrar o caractere '\n'
    // e processar apenas linhas que comecem com "RES <cmd>".
    //
    // Dicas:
    // - Use um loop para continuar lendo até encontrar '\n'
    // - Use usb_bulk_msg com usb_rcvbulkpipe para cada leitura
    // - Copie os dados de usb_in_buffer para recv_line
    // - Cuidado com buffer overflow: verifique recv_size < MAX_RECV_LINE
    // - Defina um timeout adequado (ex: 2000ms)
    // - Ignore linhas que não correspondem ao comando esperado
    // - Após receber a linha correta, extraia o valor numérico e retorne

    memset(recv_line, 0, MAX_RECV_LINE);

    while (recv_size < MAX_RECV_LINE - 1) {
        ret = usb_bulk_msg(smartlamp_device, usb_rcvbulkpipe(smartlamp_device, usb_in),
                           usb_in_buffer, min(usb_max_size, MAX_RECV_LINE - recv_size), 
                           &actual_size, 2000);
        if (ret) {
            return -1;
        }

        for (i = 0; i < actual_size; i++) {
            recv_line[recv_size] = usb_in_buffer[i];
            
            if (recv_line[recv_size] == '\n') {
                recv_line[recv_size + 1] = '\0';
                
                // Verifica se a resposta recebida corresponde ao comando esperado
                if (strncmp(recv_line, prefix, strlen(prefix)) == 0) {
                    // Pula o tamanho do prefixo para ler apenas o número retornado
                    sscanf(recv_line + strlen(prefix), " %d", &value);
                    return value;
                }
                
                // Se foi uma linha diferente (ex: ping de sensor lido fora de hora), zera e tenta de novo
                recv_size = 0;
                memset(recv_line, 0, MAX_RECV_LINE);
                break; // Quebra o for para realizar novo usb_bulk_msg no while
            } else {
                recv_size++;
            }
        }
    }

    return -1;
}


// Executado quando algum arquivo em /sys/kernel/smartlamp/{led, ldr, threshold} é lido.
// Parâmetros:
// - sys_obj: objeto do kernel que representa o diretório /sys/kernel/smartlamp.
// - attr: atributo que representa o arquivo acessado (led, ldr ou threshold).
// - buff: buffer onde a função deve escrever o texto que será retornado para o usuário.
// Retorno: quantidade de bytes escritos em buff.
static ssize_t attr_show(struct kobject *sys_obj, struct kobj_attribute *attr, char *buff) {
    int value = -1;
    // attr_name guarda o nome do arquivo sysfs acessado.
    // Exemplos: "led" quando o usuário roda cat /sys/kernel/smartlamp/led,
    // "ldr" quando lê /sys/kernel/smartlamp/ldr e "threshold" para threshold.
    const char *attr_name = attr->attr.name;

    printk(KERN_INFO "SmartLamp: Lendo %s ...\n", attr_name);

    // TASK 2.4: implemente a leitura via sysfs.
    // Use attr_name para identificar se o usuario leu led, ldr ou threshold.
    // Para cada arquivo, envie o comando GET correspondente ao firmware
    // e use usb_read_serial("GET_...") para obter o valor retornado em buff.

    if (strcmp(attr_name, "led") == 0) {
        usb_write_serial("GET_LED", -1);
        value = usb_read_serial("GET_LED");
    } else if (strcmp(attr_name, "ldr") == 0) {
        usb_write_serial("GET_LDR", -1);
        value = usb_read_serial("GET_LDR");
    } else if (strcmp(attr_name, "threshold") == 0) {
        usb_write_serial("GET_TRESHOLD", -1);
        value = usb_read_serial("GET_TRESHOLD");
    }

    sprintf(buff, "%d\n", value);
    return strlen(buff);
}

// Executado quando algum arquivo em /sys/kernel/smartlamp/{led, ldr, threshold} recebe escrita.
// Exemplo: echo 100 | sudo tee /sys/kernel/smartlamp/led
// Parâmetros:
// - sys_obj: objeto do kernel que representa o diretório /sys/kernel/smartlamp.
// - attr: atributo que representa o arquivo escrito (led, ldr ou threshold).
// - buff: buffer com o texto enviado pelo usuário.
// - count: quantidade de bytes recebidos em buff.
// Retorno: quantidade de bytes processados ou código de erro negativo.
static ssize_t attr_store(struct kobject *sys_obj, struct kobj_attribute *attr, const char *buff, size_t count) {
    long ret, value;
    // attr_name guarda o nome do arquivo sysfs que recebeu a escrita.
    // Use esse valor para decidir se o comando será SET_LED, SET_TRESHOLD
    // ou se a operação deve ser recusada porque ldr é somente leitura.
    const char *attr_name = attr->attr.name;

    // Impede a escrita no LDR
    if (strcmp(attr_name, "ldr") == 0) {
        printk(KERN_ALERT "SmartLamp: Permissão negada. ldr é somente leitura.\n");
        return -EACCES;
    }

    ret = kstrtol(buff, 10, &value);
    if (ret) {
        printk(KERN_ALERT "SmartLamp: valor de %s invalido.\n", attr_name);
        return -EACCES;
    }

    // TASK 2.4: implemente a escrita via sysfs.
    // Use attr_name para permitir escrita em led e threshold.
    // Para led, envie SET_LED com o valor recebido.
    // Para threshold, envie SET_TRESHOLD com o valor recebido.
    // Depois de enviar, leia a resposta do firmware com usb_read_serial("SET_...").
    // O arquivo ldr representa o sensor de luz e deve ser somente leitura.

    if (ret < 0) {
        printk(KERN_ALERT "SmartLamp: erro ao setar o valor do %s.\n", attr_name);
        return -EACCES;
    }

    printk(KERN_INFO "SmartLamp: Setando %s para %ld ...\n", attr_name, value);

    if (strcmp(attr_name, "led") == 0) {
        usb_write_serial("SET_LED", value);
        usb_read_serial("SET_LED"); // Lê a resposta 'RES SET_LED' para esvaziar o buffer
    } else if (strcmp(attr_name, "threshold") == 0) {
        usb_write_serial("SET_TRESHOLD", value);
        usb_read_serial("SET_TRESHOLD"); 
    }

    return count;
}
```

# Contribuições
Contribuiu para as tasks 2.1, 2.2, 2.3 e 2.4 o membro de equipe Thiago Chaves.



