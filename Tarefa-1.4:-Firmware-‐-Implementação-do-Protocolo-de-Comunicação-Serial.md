# Implementação do Firmware e Protocolo de Comunicação - SmartLamp

Este documento descreve a implementação do firmware para o projeto **SmartLamp** utilizando a plataforma ESP32. O sistema é responsável por monitorar a luminosidade ambiente através de um sensor LDR e controlar a intensidade de um LED, respondendo a comandos via comunicação serial USB e executando rotinas automatizadas.

---

## 1. Código-Fonte Completo (`smartlamp.ino`)

Abaixo está o código-fonte final do firmware desenvolvido para o ESP32, estruturado para processar comandos de texto recebidos via Serial e executar tarefas em segundo plano usando temporização não-bloqueante (`millis()`).

```cpp
// SmartLamp Firmware - ESP32
// Protocolo Serial USB

// Definição dos pinos de LED e LDR
const int ledPin = 22;   // Pino digital com suporte a PWM para o LED
const int ldrPin = 34;   // Pino analógico conectado ao LDR (ADC1_CH6 do ESP32)

// Variáveis de controle de estado
int ledValue = 10;       // Valor atual da intensidade do LED (0-100)
int ldrMax = 4000;       // Limite superior calibrado do ADC para o LDR (0-4095)
int thresholdValue = 50; // Limiar de ativação automática do LED (0-100)

// Controle de tempo para envio periódico (Não-bloqueante)
unsigned long lastLdrSend = 0;
const unsigned long interval = 2000; // Intervalo de 2 segundos (2000ms)

void setup() {
    // Inicialização da comunicação serial a 9600 bps
    Serial.begin(9600);

    // Configuração dos modos dos pinos
    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);

    // Aplica o estado inicial do LED
    ledUpdate();

    // Mensagem de inicialização do sistema
    Serial.printf("SmartLamp Initialized.\n");
}

void loop() {
    // Passo 2: Captura e processamento de comandos via Serial
    if (Serial.available() > 0) {
        String command = Serial.readStringUntil('\n');
        command.trim(); // Remove espaços extras, \r ou caracteres invisíveis
        
        if (command.length() > 0) {
            processCommand(command);
        }
    }

    // Passo 6: Envio automático do LDR e controle por threshold a cada 2 segundos
    if (millis() - lastLdrSend >= interval) {
        lastLdrSend = millis();

        int currentLdr = ldrGetValue();

        // Lógica de controle automático baseado no limiar (Threshold)
        if (currentLdr > thresholdValue) {
            ledValue = 100;
        } else {
            ledValue = 0;
        }
        ledUpdate();

        // Transmissão periódica obrigatória pelo protocolo
        Serial.print("RES GET_LDR ");
        Serial.println(currentLdr);
    }
}

// Passo 3: Processador de strings de comando
void processCommand(String command) {
    
    // Comando: SET_LED X
    if (command.startsWith("SET_LED ")) {
        int value = command.substring(8).toInt();

        if (value >= 0 && value <= 100) {
            ledValue = value;
            ledUpdate();
            Serial.println("RES SET_LED 1");
        } else {
            Serial.println("RES SET_LED -1");
        }
    }

    // Comando: GET_LED
    else if (command == "GET_LED") {
        Serial.print("RES GET_LED ");
        Serial.println(ledValue);
    }

    // Comando: GET_LDR
    else if (command == "GET_LDR") {
        int currentLdr = ldrGetValue();
        Serial.print("RES GET_LDR ");
        Serial.println(currentLdr);
    }

    // Comando: SET_THRESHOLD X
    else if (command.startsWith("SET_THRESHOLD ")) {
        int value = command.substring(14).toInt();

        if (value >= 0 && value <= 100) {
            thresholdValue = value;
            Serial.println("RES SET_THRESHOLD 1");
        } else {
            Serial.println("RES SET_THRESHOLD -1");
        }
    }

    // Comando: GET_THRESHOLD
    else if (command == "GET_THRESHOLD") {
        Serial.print("RES GET_THRESHOLD ");
        Serial.println(thresholdValue);
    }

    // Tratamento de comandos inválidos
    else {
        Serial.println("ERR Unknown command.");
    }
}

// Passo 4: Atualização física do LED usando PWM
void ledUpdate() {
    // Normalização/Conversão de escala (0-100 para 0-255)
    int pwmValue = map(ledValue, 0, 100, 0, 255);
    
    // Proteção de saturação de bordas
    pwmValue = constrain(pwmValue, 0, 255);

    // Escrita analógica simulada por PWM no ESP32
    analogWrite(ledPin, pwmValue);
}

// Passo 5: Leitura e normalização do LDR
int ldrGetValue() {
    // Coleta do dado analógico bruto (ADC de 12 bits do ESP32: 0 a 4095)
    int rawValue = analogRead(ldrPin);

    // Garante que a leitura não ultrapasse o teto calibrado em testes
    rawValue = constrain(rawValue, 0, ldrMax);

    // Normalização matemática para escala percentual (0 a 100)
    int normalizedValue = map(rawValue, 0, ldrMax, 0, 100);

    return normalizedValue;
}

```

## 2. Evidências de Testes (Monitor Serial)

Aqui está a captura do fluxo de comunicação testados através do Monitor Serial da Arduino IDE:

<img width="400" height="291" alt="image" src="https://github.com/user-attachments/assets/85b73db4-ea42-4330-95af-ab55cb2934d3" />
<img width="450" height="291" alt="image" src="https://github.com/user-attachments/assets/be163a83-fbf5-44d3-bb1b-699c7371e547" />

--- 

<img width="400" height="291" alt="image" src="https://github.com/user-attachments/assets/59490bff-2479-4e1a-a63c-41f01ae27541" />
<img width="450" height="291" alt="image" src="https://github.com/user-attachments/assets/f59edc1f-168d-46fd-90a7-0dbd40777859" />




## 3. Explicação sobre a Normalização de Dados

Para garantir a interoperabilidade do protocolo (escala unificada de 0-100), o firmware realiza a conversão matemática de entrada e saída em duas frentes:

### LED (Escala de Saída: 0-100 para 0-255)
O protocolo requisita valores de intensidade de 0% a 100%. No entanto, o hardware do ESP32 processa o sinal de modulação por largura de pulso (PWM) através da função `analogWrite()` com uma resolução padrão de 8 bits (valores discretos entre 0 e 255). 

A conversão foi feita utilizando a função nativa `map(ledValue, 0, 100, 0, 255)`, que aplica uma regra de três simples para mapear linearmente as faixas.

### LDR (Escala de Entrada: 0-4095 para 0-100)
O Conversor Analógico-Digital (ADC) do ESP32 possui resolução de 12 bits, o que gera leituras brutas de 0 a 4095. Como o ambiente prático de testes definiu o limite máximo de saturação da luz em 4000 (`ldrMax`), aplicou-se a função `constrain()` para cortar ruídos superiores, seguida da função `map(rawValue, 0, ldrMax, 0, 100)`. Isso transforma o valor bruto em uma porcentagem limpa de luminosidade captada.

---

## 4. Dificuldades Encontradas e Soluções Aplicadas

* **Problema na pinagem do LDR (Troca de portas):** Durante o desenvolvimento, o sensor LDR foi inicialmente conectado à porta `32` do ESP32. No entanto, devido a incompatibilidades ou instabilidades na leitura analógica durante os testes práticos, foi necessário alterar o sensor para a porta `34`. Essa mudança exigiu uma revisão no código e na fiação para garantir que o ADC1 fizesse a leitura correta.
* **Solução:** O pino foi redefinido no firmware (`int ldrPin = 34;`) e o circuito físico foi corrigido, reestabelecendo a consistência e a precisão das leituras.
---

## 5. Contribuição dos Integrantes

* **Laura Belém e Dério Oliveira** :Configuração do hardware,código e escrita do relatório da Wiki.