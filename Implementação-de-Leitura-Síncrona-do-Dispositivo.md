Foi adicionado ao novo código apresentado na seção "Implementação da Escrita no Dispositivo via USB" o método "usb_write_read()" (o mesmo que está no repositório original, sem alterações):

```
// Lê uma linha completa da porta serial (até encontrar '\n')
// Retorna o valor numérico da resposta ou -1 em caso de erro
// Exemplo de resposta: "RES GET_LDR 450\n" -> retorna 450
// Exemplo de resposta: "RES SET_LED 1\n" -> retorna 1
static int usb_read_serial(void) {
    int ret, actual_size;
    int recv_size = 0;  // Quantidade de caracteres já recebidos em recv_line
    int i;
    int value = -1;

    printk(KERN_INFO "SmartLamp: Aguardando resposta do dispositivo...\n");

    // TASK 2.3: Implemente a leitura de dados da porta serial
    //
    // IMPORTANTE: Os dados podem chegar fragmentados (byte a byte ou em blocos)
    // Você deve acumular os dados em recv_line até encontrar o caractere '\n'
    //
    // Dicas:
    // - Use um loop para continuar lendo até encontrar '\n'
    // - Use usb_bulk_msg com usb_rcvbulkpipe para cada leitura
    // - Copie os dados de usb_in_buffer para recv_line
    // - Cuidado com buffer overflow: verifique recv_size < MAX_RECV_LINE
    // - Defina um timeout adequado (ex: 2000ms)
    // - Após receber a linha completa, extraia o valor numérico com sscanf

    memset(recv_line, 0, MAX_RECV_LINE); // Limpa o buffer de recepção

    // Tenta ler até encher o buffer ou encontrar um \n
    while (recv_size < MAX_RECV_LINE - 1) {
        // Timeout de 2000ms pois o firmware manda a cada 2 segs
        ret = usb_bulk_msg(smartlamp_device, usb_rcvbulkpipe(smartlamp_device, usb_in),
                           usb_in_buffer, min(usb_max_size, MAX_RECV_LINE - recv_size), 
                           &actual_size, 2000);
        
        if (ret) {
            printk(KERN_ERR "SmartLamp: Timeout ou erro na leitura (cod: %d)\n", ret);
            return -1;
        }

        // Acumula os bytes recebidos em recv_line
        for (i = 0; i < actual_size; i++) {
            recv_line[recv_size] = usb_in_buffer[i];
            
            if (recv_line[recv_size] == '\n') {
                recv_line[recv_size + 1] = '\0'; // Adiciona terminador nulo da string
                printk(KERN_INFO "SmartLamp: Mensagem recebida: %s", recv_line);
                
                // Extrai o valor de Z de "RES GET_LDR Z"
                if (sscanf(recv_line, "RES GET_LDR %d", &value) == 1) {
                    return value;
                }
                return -1; // Se a mensagem não tiver o formato numérico esperado
            }
            recv_size++;
        }
    }
```
Primeiramente, "sprintf()" formata dados do comando requisitado para uma única string (com "\n" no final para previnir a problemas do log no dmesg) que será enviada para o firmware através da função ¨usb_bulk_msg()", a qual pode ser utilizada para enviar e ler mensagens. Segundo a [documentação do kernel Linux](https://www.kernel.org/doc/html/v4.14/driver-api/usb/writing_usb_driver.html), os parâmetros possuem as seguintes funcões:

* **struct usb_device\* usb_dev**<br>
    Ponteiro para o dispositivo destinatório

* **unsigned int pipe**<br>
    Carrega dados sobre endpoints, como número, direção, tipo, e mais. 
* **void\* data**<br>
    Ponteiro para os dados a serem enviados. 
* **int len**<br>
    Tamanho em bytes dos dados a serem enviados.
* **int\* actual_length**<br>
    Ponteiro que aponta para o tamanho dos bytes a serem tranferidos.
* **int timeout**<br>
    Tempo em millisegundos para o qual a funcão irá esperar mensagens do dispositivo conectado (se timeout=0, a espera será infinita).

Por fim, caso usb_bulk_msg() falhe, um log aparecerá se estiver analisando o comando `dmesg -w`.

<img width="1000" height="500" alt="Screenshot from 2026-05-17 20-16-27" src="https://github.com/user-attachments/assets/588cd288-bdc9-4743-b70c-938ddbb56e73" />

# Onde a função é chamada?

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
Os comandos enviados em "usb_probe" têm os seguintes papéis:
* "SET_TRESHOLD 1" -> Por conta do "ldrTreshold = 100" no código introduzido durante as tarefas da subequipe "Firmware e Protótipo", esse comando foi adicionado para que os valores do LDR pudessem se sobressair e fazer o LED brilhar;
* "SET_LED 100" -> Aumenta a intensidade do LED para 100%.

# Contribuições
Contribuiu para as tasks 2.1, 2.2, 2.3 e 2.4 o membro de equipe Thiago Chaves.