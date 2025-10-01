# **DevTitans Hands-on IoT (![Ícone do IoT](https://img.icons8.com/external-solidglyph-m-oki-orlando/32/external-iot-web-services-solid-solidglyph-m-oki-orlando.png) Desenvolvimento de Driver e Firmware)**

---

## ![](https://img.icons8.com/tiny-glyph/16/list.png) índice de conteúdos

> [Introdução](#Introdução)

> [Firmware](#Firmware)

> [Driver](#Driver)

> [Desenvolvedores](#desenvolvedores)

---

## Introdução
Repositório para o trabalho prático (hands-on) de Desenvolvimento em Internet das Coisas (IoT). O projeto compreende no desenvolvimento de habilidades em programação de microcontroladores interligando hardware com software. Para tais fins, é realizado inicialmente uma ambientação para o manuseio e desenvolvimento sobre a placa ESP32 usando a plataforma arduino por meio de pequenos projetos iniciais: **Teste de Conexão da Placa (Hello World)**,  **Teste do LED** e **Teste do LDR**. O projeto principal implicar em criar uma solução completa de hardware e software que integra um dispositivo ESP32 com um sistema Linux, tendo como objetivo, desenvolver um driver e firmware que **implemente um protocolo de comunicação Serial**.

---
## <a id="Firmware"></a>![](https://img.icons8.com/external-solidglyph-m-oki-orlando/32/external-firmware-mobile-app-development-solid-solidglyph-m-oki-orlando.png) Firmware

Software que incorporado a placa ESP32 para fornecer o controle em baixo nível de comunicação serial via USB com o Driver no Linux. Para o projeto será aplicado o protocolo da comunicação SmartLamp que utiliza comunicação serial via USB para receber comandos e enviar respostas, sendo que, todos os comandos e respostas devem terminar com '\n' (caractere de nova linha).

**Comandos Válidos (recebidos via Serial)**:

```
SET_LED X - Define a intensidade do LED (X entre 0-100). Valores fora desse intervalo devem ser ignorados e retornar erro.

GET_LED - Retorna a intensidade atual do LED.

GET_LDR - Retorna o valor da leitura atual do LDR (normalizado entre 0-100).

SET_THRESHOLD X - Define o limiar de ativação automática do LED (X entre 0-100). O LED acende automaticamente quando a leitura normalizada do LDR ultrapassar esse valor.

GET_THRESHOLD - Retorna o valor atual do threshold.
```

**Respostas Esperadas (enviadas via Serial)**:

```
RES SET_LED 1 - Comando SET_LED executado com sucesso (valor válido 0-100).

RES SET_LED -1 - Erro no comando SET_LED (valor inválido ou fora do intervalo).

RES GET_LED Y - Resposta ao comando GET_LED, onde Y é o valor atual do LED (0-100).

RES GET_LDR Z - Resposta ao comando GET_LDR, onde Z é o valor atual do LDR normalizado (0-100).

RES SET_THRESHOLD 1 - Comando SET_THRESHOLD executado com sucesso.

RES GET_THRESHOLD H - Resposta ao comando GET_THRESHOLD, onde H é o valor atual do threshold (0-100).

ERR Unknown command. - Comando inválido ou não reconhecido.
```

* **`Objetivo`**:
O firmware deve responder corretamente a todos os comandos via Serial e enviar automaticamente RES GET_LDR Z a cada 2 segundos. O LED deve acender/apagar conforme os comandos SET_LED, e os comandos GET devem retornar os valores corretos.

---

## <a id="Driver"></a>![](https://img.icons8.com/ios-filled/32/arduino-uno-board.png) Driver

É um App de gerenciamento de senha. Ele é composto por 4 Telas:

1. **Login Screen Composable**: Tela de Credenciamento de acesso.
2. **Preferencias ViewModel**: Tela de Preferência e Configuração do App.
3. **List Composable**: Tela para exibir uma lista de senhas cadastradas pelo usuário.
4. **EditList Composable**: Tela para o cadastro de senhas.

---

## <a id="desenvolvedores">![](https://img.icons8.com/ios-glyphs/24/conference--v1.png)  Desenvolvedores
Equipe de desenvolvedores, suas resposabilidades e contribuições.


<img width="64" height="64" src="https://img.icons8.com/color/64/badge.png" alt="badge"/>

### **Carlos Bruno Oliveira Lopes**

* _**[2.1 ‐ Login Screen Composable](https://github.com/ThiagoChaves517/DevTITANS-Hands-On-Android/wiki/2.1-%E2%80%90-Login-Screen-Composable)**_: Criar a função composable da tela de login.
  * Definir o layout do conteudo principal usando Column e Rows
  * Definir um preview para Tela de Login
* _**[2.2 - LoginScreen ViewModel](https://github.com/ThiagoChaves517/DevTITANS-Hands-On-Android/wiki/2.2-%E2%80%90-LoginScreen-ViewModel)**_: Criar um viewModel que salve os estados da LoginScreen.
  * Criar um data class que representa o estado da view e todos seus estados para as entradas de texto e botões
  * Definir funções na viewModel que alteram os estados
* _**[3.1 - Preferencias ViewModel](https://github.com/ThiagoChaves517/DevTITANS-Hands-On-Android/wiki/3.1-%E2%80%90-Preferencias-ViewModel)**_: Completar a implementação do viewModel que salve os estados de Preferences.
  * Criar um data class que representa o estado da view e todos seus estados para as entradas de texto e botões
  * Definir funções na viewModel que alteram os estados permitindo salvar os valores atuais de senha e altera-los
* _**[3.2 - Preferencias Navegação](https://github.com/ThiagoChaves517/DevTITANS-Hands-On-Android/wiki/3.2-%E2%80%90-Preferencias-Navega%C3%A7%C3%A3o)**_: Ajustar a grafo de navegação do NavHost para acessar a tela de Configurações (Preferências).
  * Adicionar as entradas correspondentes para a tela de Preferences no NavHost;  
  * Adicionar o objeto que representa o destino para Preferences na estrutura Screen (AppState);
  * Adicionar a função de navegação para o destino Preferences (AppState).
* _**[3.3 - Preferencias Composable](https://github.com/ThiagoChaves517/DevTITANS-Hands-On-Android/wiki/3.3-%E2%80%90-Preferencias-Composable)**_: Completar o composable com as chamadas ao viewModel para alterar login, senha e o switch preencha.
* _**[4 - Autenticação]()**_: Adicionar o recurso de login na Tela login e realizar a chamada da Tela Lista por meio da funções de navegação de telas.
  * Criar uma função no ViewModel que verifica as credenciais no momento que o botão "Enviar" é apertado
  * Exibir um Toast com a mensagem "Login/Senha invalidos" caso as credenciais não estejam certas
  * Chamar a função de navegação para a tela "List" caso as credenciais estejam certas
* _**5 - List Composable**_:  Suporte na implmentação da View List.

### **Thiago Pereira Lopes Chaves**

* _**[7 - EditList Composable](https://github.com/ThiagoChaves517/DevTITANS-Hands-On-Android/wiki/7-%E2%80%90-EditList-Composable)**_: 
  * Crie a tela que recebe os dados para editar uma senha ou inserir uma nova
* _**[6.2 - List Navegação](https://github.com/ThiagoChaves517/DevTITANS-Hands-On-Android/wiki/6.2-%E2%80%90-List-Navega%C3%A7%C3%A3o)**_: 
  * Adicione as entradas correspondentes para a tela List no NavHost.
  * Adicione o objeto que representa o destino para List na estrutura Screen (AppState)
  * Adicione a função de navegação para o destino List (AppState)

### **William dos Santos Gomes**

* _**7.1 - EditList Navegação**_: 
  * Adicionar as entradas correspondentes na EditList do NavHost;
  * Criar objeto que represente o destino do EditList na estrutura Screen;
  * Criar função de navegação para o EditList;
  * Criar botão Add + na EditList para adicionar uma novza senha, junto da mensagem "Adicionando nova senha"; 
  * Criar item em List que chame o EditList com a mensagem "Editar senha"

* _**5 - List Composable**_: 
  * Criar Scaffold para montar a estrutura da tela
  * Usar LazyColumn para exibir a lista
  * Usar a função AddButton para adicionar no campo floatingActionButton do Scaffold
  * Criar a função ListItem para exibir cada senha
.

### **Maicon Dequicy de Souza Costa**

* _**6 - Banco de Dados das Senhas**_: 
  * Criação da tabela "passwords"
  * Criação do DAO-Password
  * Criação do Model Password
  * Estruturação do repository DBStore e passagem dele como parâmetro do ListViewModel
  * Estruturação do DIDataModule 

* _**6.1 - List ViewModel**_: 
  * Preenchimento da Classe ListViewModel e chamadas dos métodos de obtenção de dados do banco local.
  * Atribuição do estado local utilizando o listViewState.

### **Desenvolvedor 05**

* _**Task 01**_: descriçao 01.
* _**Task 02**_: descriçao 02.

### **Desenvolvedor 06**

* _**Task 01**_: descriçao 01.
* _**Task 02**_: descriçao 02.
---

