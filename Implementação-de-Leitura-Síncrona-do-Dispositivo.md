Foi adicionado ao novo código apresentado na seção "Implementação da Escrita no Dispositivo via USB" o método "usb_write_read()" (o mesmo que está no repositório original):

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
As mensagens lidas pelo "usb_bulk_msg()" podem a acabar vindo fragmentadas, cada uma sendo interpretada como uma mensagem diferente (aparecendo em linhas diferentes no log por conta do "\n"). É por isso que foi criado um laço de repetição para inserir emno buffer "recv_line" todos fragmentos pertencentes a uma mesma mensagem, resultando em uma única string.

<img width="1777" height="1042" alt="Screenshot from 2026-05-17 21-26-15" src="https://github.com/user-attachments/assets/98d35f34-234f-4395-b130-8cac7b51aa42" />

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

    // TASK 2.3: Leitura de dados periódicos enviados pelo firmware
    // O firmware envia RES GET_LDR Z automaticamente a cada 2 segundos
    // Descomente as linhas abaixo após implementar usb_read_serial
    ret = usb_read_serial();
    if (ret >= 0) {
        printk(KERN_INFO "SmartLamp: Valor do LDR recebido: %d\n", ret);
    }

    return 0;
}

```

# Contribuições
Contribuiu para as tasks 2.1, 2.2, 2.3 e 2.4 o membro de equipe Thiago Chaves.