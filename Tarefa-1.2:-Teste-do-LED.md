## 1. Descrição da Atividade
O objetivo foi conectar um LED a um pino GPIO e criar um programa para testar o funcionamento básico de saída digital, garantindo que o hardware e o software estejam comunicando corretamente.

## 2. Circuito Montado
A montagem seguiu os seguintes passos:
* **Pino GPIO 22:** obs: sem resistor para melhor brilho do LED
* **GND:** Conectado ao catodo (terminal curto) do LED.

<img width="3000" height="4000" alt="20260513_195817" src="https://github.com/user-attachments/assets/bc0d9ba5-89cb-4e46-9c6c-9fa733a05ddd" />
<img width="3000" height="4000" alt="20260513_195815" src="https://github.com/user-attachments/assets/33284d53-1ce3-49cf-9809-0e49b9f439e6" />


## 3. Código-Fonte 
O código abaixo foi configurado para piscar o LED 5 vezes e depois permanecer desligado, conforme solicitado nos requisitos de teste.
<img width="506" height="535" alt="Screenshot_20260513_195625" src="https://github.com/user-attachments/assets/2c0248f3-6c1b-4202-8169-565383be4d0a" />


## 4. Dificuldades Encontradas e Soluções

Durante o desenvolvimento desta atividade, o grupo enfrentou dois desafios principais:

*   **Erro de Mapeamento de Pinos:**
    *   **Problema:** Durante a codificação inicial, o pino configurado no código foi o `2`, enquanto o hardware estava conectado fisicamente ao pino `22`. Como resultado, o LED não acendia, apesar de o código ser carregado sem erros.
    *   **Solução:** Foi realizada uma revisão do esquema elétrico da placa e do código-fonte, corrigindo a constante `LED_PIN` para o valor correto (**GPIO 22**).

*   **Controle do Estado Final do LED:**
    *   **Problema:** O LED continuava a piscar indefinidamente, pois a lógica de piscar estava inserida no `void loop()`. O requisito do projeto pedia que o LED parasse em estado desligado após alguns ciclos.
    *   **Solução:** Implementamos um laço de repetição `for` dentro da função `void setup()`. Como o `setup` é executado apenas uma vez ao iniciar a placa, o LED executa os ciclos programados e para. O `void loop()` foi deixado vazio para garantir que o sistema permaneça em repouso com o LED desligado.

## 5. Contribuições dos Integrantes

A divisão de tarefas para a execução desta atividade foi organizada da seguinte forma:

Laura Belém e Dério Oliveira: Montagem física do circuito na protoboard e desenvolvimento do código-fonte inicial e correção do bug de mapeamento do pino 22, Implementação da lógica de finalização (laço no setup) e documentação técnica na Wiki. |