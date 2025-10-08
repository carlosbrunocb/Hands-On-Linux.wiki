<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
**Pré-requisitos**
- [X] Tarefa 2.2 - Escrita no Dispositivo, completa e validada.
- [X] Tarefa 1.4 - Firmware implementado e enviando RES GET_LDR Z automaticamente a cada 2 segundos.

<br>

**Ambientação**
- [X] Verificar o Firmware antes de iniciar certificando-se de que o ele está rodando no ESP32 e enviando RES GET_LDR Z a cada 2 segundos. Usar o Monitor Serial da Arduino IDE para confirmar.
- [X] Entender o Código Base. Abra o arquivo serial_read_2025.c e observe:
  - A função `usb_write_serial` já está implementada (baseada na Tarefa 2.2)
  - A função `usb_read_serial` está declarada mas não implementada
  - Existe um buffer `recv_line` para acumular dados recebidos
  - A variável `recv_size` deve controlar quantos caracteres já foram acumulados.
- [X] Implementar `usb_read_serial`. Na função `usb_read_serial`:
  - Implemente um loop que continue lendo até encontrar o caractere '\n'
  - A cada iteração, use `usb_bulk_msg` com `usb_rcvbulkpipe` para ler dados em `usb_in_buffer`
  - Copie os dados recebidos para `recv_line`, acumulando byte a byte
  - Verifique se algum caractere recebido é '\n' para sair do loop
  - Após receber a linha completa, adicione '\0' ao final
  - Imprima a linha recebida com printk
  - Extraia o valor numérico da resposta e retorne-o.
- [X] Entender a Fragmentação. A mensagem pode chegar em pedaços devendo acumular tudo em `recv_line` e só processar quando receber '\n'. Por exemplo:
  - 1ª leitura: "RES GE"
  - 2ª leitura: "T_LDR"
  - 3ª leitura: " 450\n"
- [X] Ativar o Teste no `usb_probe`. Na função `usb_probe`, descomente as linhas comentadas. Note que diferente da Tarefa 2.2, aqui NÃO enviamos comando GET_LDR - apenas aguardamos receber as mensagens periódicas do firmware.
- [X] Compilar e Testar. Execute make para compilar. Carregue o driver com **`sudo insmod serial_read_2025.ko`** e verifique o dmesg.

**Responsáveis e Contribuições**

- **`Carlos Bruno e Tiago`** :: Implementação do código, simulação wokwi e relatório.
- **`Tiago`** :: Montagem da prototipação e simulação física.

## Mensagens de Logs enviando status de comunicação com placa ESP32
Imagem com ilustração de execução do driver para a placa ESP32
<img width="2050" alt="image" src="https://github.com/user-attachments/assets/843fb4e2-6318-4763-b5e7-b01bdd35a388" />

<img width="1234" height="1046" alt="image" src="https://github.com/user-attachments/assets/fe9dce7a-6e25-4698-b9da-4b647b5da37f" />

## Explique por que é necessário usar um buffer (recv_line) para acumular dados e não processar cada leitura individualmente.

É necessário acumular os dados lidos em um buffer (como o recv_line) e não processar cada leitura individualmente devido à natureza da comunicação de dados em bloco (Bulk Transfer) da USB. A comunicação serial USB (via usb_bulk_msg) não garante que uma mensagem completa enviada pelo ESP32 (ex: "RES GET_LDR 450\n") será entregue em uma única leitura. O driver do sistema operacional, ou mesmo o hardware USB, pode fragmentar (dividir) a mensagem em blocos menores.

Exemplo: A mensagem completa pode chegar em duas leituras:

Primeira leitura: "RES GET_LDR "

Segunda leitura: "450\n"

Se você processássemos a primeira leitura sozinha, ela seria incompleta e sem sentido. O buffer recv_line atua como um acumulador, reunindo esses fragmentos até que a mensagem completa possa ser reconhecida e interpretada.

## Descreva como você detecta o final de uma mensagem e por que o caractere '\n' é importante.
Dado que firmware no ESP32 esta programado para sempre adicionar este caractere ao final de suas respostas, podemos usar o '\n' como mecanismos de detecção de final de uma linha.

Mecanismo de Detecção: Na função usb_read_serial, após acumular novos dados, a linha p = strchr(recv_line, '\n'); procura por esse caractere no buffer.

Se o \n for encontrado (p != NULL), significa que todos os fragmentos da mensagem foram recebidos, e o processamento (extração do valor numérico) pode ser realizado.

Se não for encontrado, o loop continua chamando usb_bulk_msg para receber mais dados e acumular no recv_line.

## Inclua o trecho de código completo da função usb_read_serial implementada.

```c
static int usb_read_serial(void) {
    int ret, actual_size;
    int recv_size = 0;  // Quantidade de caracteres já recebidos em recv_line
    int i;
    int value = -1;     // Valor numérico a ser retornado
    char *p;

    printk(KERN_INFO "SmartLamp: Aguardando resposta do dispositivo...\n");

    // Loop para ler dados em blocos até encontrar '\n'
    while (recv_size < MAX_RECV_LINE - 1) { // -1 para garantir espaço para o '\0'
        // Tenta ler um bloco de dados da porta serial
        // O timeout de 2000ms (2s) é usado para aguardar a chegada dos dados
        ret = usb_bulk_msg(smartlamp_device, usb_rcvbulkpipe(smartlamp_device, usb_in),
                            usb_in_buffer, usb_max_size, &actual_size, 2100);

        if (ret) {
            // Se houver erro ou timeout (retorna !0)
            if (ret == -ETIMEDOUT) {
                printk(KERN_WARNING "SmartLamp: Timeout de leitura (%dms)\n", 2000);
            } else {
                printk(KERN_ERR "SmartLamp: Erro ao ler da serial (código %d)\n", ret);
            }
            return -1;
        }

        // Se actual_size for 0, não há dados, continua o loop
        if (actual_size == 0) {
            continue;
        }
        printk(KERN_INFO "SmartLamp: DEBUG -> read_buffer: %s\n", usb_in_buffer);

        // Copia os dados lidos (actual_size bytes) do usb_in_buffer para o recv_line
        // Deve-se garantir que não exceda o tamanho máximo do buffer
        int bytes_to_copy = min(actual_size, MAX_RECV_LINE - 1 - recv_size);
        memcpy(recv_line + recv_size, usb_in_buffer, bytes_to_copy);
        recv_size += bytes_to_copy;

        // Adiciona o terminador nulo temporariamente para busca
        recv_line[recv_size] = '\0';

        // Procura pelo caractere de nova linha ('\n') no buffer acumulado
        p = strchr(recv_line, '\n');
        if (p) {
            // Linha completa encontrada!
            // Remove o '\n' e substitui por '\0' para encerrar a string
            *p = '\0';

            printk(KERN_INFO "SmartLamp: Linha completa recebida: \"%s\"\n", recv_line);

            // Tenta extrair o valor numérico da resposta
            // O formato esperado é "RES CMD_NAME VALUE"
            // Por exemplo: "RES GET_LDR 450"
            if (sscanf(recv_line, "RES %*s %d", &value) == 1) {
                // Leitura bem-sucedida do valor
                return value;
            } else {
                // Formato de resposta inválido
                printk(KERN_ERR "SmartLamp: Formato de resposta inválido: \"%s\"\n", recv_line);
                return -1;
            }
        }
    }

    // Se o loop terminou por overflow de buffer
    if (recv_size >= MAX_RECV_LINE - 1) {
        printk(KERN_ERR "SmartLamp: Buffer Overflow na leitura serial. Linha muito longa.\n");
    }

    return -1; // Retorna -1 em caso de erro, timeout, ou linha muito longa
}
```

## Explique como você extraiu o valor numérico da string de resposta (ex: extrair 450 de "RES GET_LDR 450\n").
Após detectar o \n (e substituí-lo por \0 para terminar a string), o valor numérico é extraído da string de resposta usando a função sscanf.

A explicação do formato sscanf é:

- "RES ": Espera e consome a string literal "RES " no início da resposta.

- %*s: Espera e consome uma string (o nome do comando, ex: "GET_LDR" ou "SET_LED"), mas o asterisco (*) faz com que o sscanf descarte esse valor, ou seja, ele não é armazenado em nenhuma variável.

- %d: Espera e armazena um número inteiro (o valor da resposta, ex: 450) na variável de saída value.

- == 1: A função retorna o número de itens que foram lidos e atribuídos com sucesso. Ao verificar se o retorno é 1, garantimos que o valor numérico (%d) foi extraído corretamente.

## Listar as dificuldades encontradas (ex: timeouts, parsing do buffer, fragmentação) e as soluções aplicadas.
Tivemos dificuldade em carregar o driver na primeira vez pois os drivers do arduino ide, cp210x e usbserial, já estavam carregados. Tivemos que remover esses drivers para carregar os drivers implementados. Dessa forma, conseguimos executar com sucesso.


