Foi adicionado ao novo código apresentado na seção "Configuração e Carregamento Inicial do Driver SmartLamp" o método "usb_write_serial()" (o mesmo que está no repositório original):

```
// Envia um comando para o dispositivo USB
// Exemplo de uso: usb_write_serial("SET_LED", 80);
// Exemplo de uso: usb_write_serial("GET_LDR", 0);
static int usb_write_serial(char *cmd, int param) {
    int ret, actual_size;

    printk(KERN_INFO "SmartLamp: Enviando comando: %s %d\n", cmd, param);

    // TASK 2.2: Implemente o envio do comando para o dispositivo
    // Dica: Formate o comando no buffer usb_out_buffer e envie usando usb_bulk_msg
    // O formato esperado é: "COMANDO PARAMETRO\n"

    // Formata o comando no buffer de saída adicionando o \n exigido pelo protocolo
    sprintf(usb_out_buffer, "%s %d\n", cmd, param);

    // Envia o comando pela porta serial da USB
    ret = usb_bulk_msg(smartlamp_device, usb_sndbulkpipe(smartlamp_device, usb_out),
                       usb_out_buffer, strlen(usb_out_buffer), &actual_size, 1000);
    
    if (ret) {
        printk(KERN_ERR "SmartLamp: Erro ao enviar comando (código %d)\n", ret);
        return -1;
    }

    return 0;
}
```
Primeiramente, "sprintf()" formata dados do comando requisitado para uma única string que será enviada para o firmware através da função ¨usb_bulk_msg()", a qual pode ser utilizada para enviar e ler mensagens. Segundo a [documentacão do kernel Linux](https://www.kernel.org/doc/html/v4.14/driver-api/usb/writing_usb_driver.html), os parâmetros possuem as seguintes funcões:

* **struct usb_device\* usb_dev**<br>
    pointer to the usb device to send the message to
* **unsigned int pipe**<br>
    endpoint “pipe” to send the message to
* **void\* data**<br>
    pointer to the data to send
* **int len**<br>
    length in bytes of the data to send
* **int\* actual_length**<br>
    pointer to a location to put the actual length transferred in bytes
* **int timeout**<br>
    time in msecs to wait for the message to complete before timing out (if 0 the wait is forever)

A função "usb_write_serial()" é chamada ao final de "usb_prob()":
```
// Executado quando o dispositivo é conectado na USB
static int usb_probe(struct usb_interface *interface, const struct usb_device_id *id) {
    ...

    ret = smartlamp_config_serial(smartlamp_device);
    if (ret) {
        printk(KERN_ERR "SmartLamp: Falha na configuracao da serial\n");
        kfree(usb_in_buffer);
        kfree(usb_out_buffer);
        return ret;
    }

    printk(KERN_INFO "SmartLamp: Driver inicializado com sucesso!\n");

    // TASK 2.2: Chame a função usb_write_serial para enviar o comando SET_LED com valor 100
    // Descomente a linha abaixo e implemente a função usb_write_serial
    ret = usb_write_serial("SET_TRESHOLD", 1);
    ret = usb_write_serial("SET_LED", 100);
    
    return 0;
}
```
Os comandos enviados têm os seguintes papéis:
* "SET_TRESHOLD 1" -> Por conta do "ldrTreshold = 100" no código introduzido durante as tarefas da subequipe "Firmware e Protótipo", esse comando foi adicionado para que os valores do LDR pudessem se sobressair e fazer o LED brilhar;
* "SET_LED 100" -> Aumenta a intensidade do LED para 100%.