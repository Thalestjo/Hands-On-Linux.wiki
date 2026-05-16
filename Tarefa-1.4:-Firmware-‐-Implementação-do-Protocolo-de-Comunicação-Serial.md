# Implementação do Firmware e Protocolo de Comunicação - SmartLamp

Este documento descreve a implementação do firmware para o projeto **SmartLamp** utilizando a plataforma ESP32. O sistema é responsável por monitorar a luminosidade ambiente através de um sensor LDR e controlar a intensidade de um LED, respondendo a comandos via comunicação serial USB e executando rotinas automatizadas.

---

## 1. Código-Fonte Completo (`smartlamp.ino`)

Abaixo está o código-fonte final do firmware desenvolvido para o ESP32, estruturado para processar comandos de texto recebidos via Serial e executar tarefas em segundo plano usando temporização não-bloqueante (`millis()`).

```cpp
// SmartLamp Firmware - ESP32
// Protocolo Serial USB

// Defina os pinos de LED e LDR
int ledPin = 22;          // LED onboard (pode alterar conforme seu circuito)
int ldrPin = 34;         // Pino analógico do LDR (ADC ESP32)

// Valor atual do LED (0-100)
int ledValue = 10;

// Valor máximo do LDR (ajuste conforme testes reais)
int ldrMax = 4000;

// Threshold padrão
int thresholdValue = 50;

// Controle de envio periódico
unsigned long lastLdrSend = 0;
const unsigned long interval = 2000; // 2 segundos
int initialValue = 0;

void setup() {
    Serial.begin(9600);

    pinMode(ledPin, OUTPUT);
    pinMode(ldrPin, INPUT);

    analogWrite(ledPin, initialValue);

    Serial.printf("SmartLamp Initialized.\n");
}

// Função loop será executada infinitamente pelo ESP32
void loop() {
    // Processa comandos da serial
    if (Serial.available() > 0) {
        String command = Serial.readStringUntil('\n');
        command.trim(); // remove espaços e \r
        processCommand(command);
    }

    // Envio automático do LDR a cada 2 segundos
    if (millis() - lastLdrSend >= interval) {
        lastLdrSend = millis();

        int ldrValue = ldrGetValue();

        // Controle automático por threshold
        if (ldrValue < thresholdValue) {
            ledValue = 100;
        } else {
            ledValue = 0;
        }

        ledUpdate(ledValue);

        Serial.print("RES GET_LDR ");
        Serial.println(ldrValue);
    }
}

void processCommand(String command) {

    // SET_LED X
    if (command.startsWith("SET_LED ")) {
        int value = command.substring(8).toInt();

        if (value >= 0 && value <= 100) {
            ledValue = value;
            Serial.print("[DEBUG] ledValue: ");
            Serial.println(ledValue);
            ledUpdate(ledValue);

            Serial.println("RES SET_LED 1");
        } else {
            Serial.println("RES SET_LED -1");
        }
    }

    // GET_LED
    else if (command == "GET_LED") {
        Serial.print("RES GET_LED ");
        Serial.println(ledValue);
    }

    // GET_LDR
    else if (command == "GET_LDR") {
        int ldrValue = ldrGetValue();

        Serial.print("RES GET_LDR ");
        Serial.println(ldrValue);
    }

    // SET_THRESHOLD X
    else if (command.startsWith("SET_THRESHOLD ")) {
        int value = command.substring(14).toInt();

        if (value >= 0 && value <= 100) {
            thresholdValue = value;

            Serial.println("RES SET_THRESHOLD 1");
        } else {
            Serial.println("RES SET_THRESHOLD -1");
        }
    }

    // GET_THRESHOLD
    else if (command == "GET_THRESHOLD") {
        Serial.print("RES GET_THRESHOLD ");
        Serial.println(thresholdValue);
    }

    // Comando inválido
    else {
        Serial.println("ERR Unknown command.");
    }
}

// Função para atualizar o valor do LED
int ledUpdate(int ledValue) {
    // Converte de 0-100 para 0-255
    int pwmValue = map(ledValue, 0, 100, 0, 255);
    
    // Garante limites válidos
    pwmValue = constrain(pwmValue, 0, 255);

    Serial.print("[DEBUG] PWM Value: ");
    Serial.println(pwmValue);

    Serial.print("[DEBUG] ledPin: ");
    Serial.println(ledPin);

    analogWrite(ledPin, pwmValue);
    return 0;
}

// Função para ler o valor do LDR
int ldrGetValue() {
    // Leitura bruta do sensor
    int rawValue = analogRead(ldrPin);

    // Garante limite máximo
    rawValue = constrain(rawValue, 0, ldrMax);

    // Normaliza para 0-100
    int normalizedValue = map(rawValue, 0, ldrMax, 0, 100);

    return normalizedValue;
}

```

## 2. Evidências de Testes (Monitor Serial)

Aqui está a captura do fluxo de comunicação testados através do Monitor Serial da Arduino IDE:

<img width="400" height="291" alt="image" src="https://github.com/user-attachments/assets/85b73db4-ea42-4330-95af-ab55cb2934d3" />
<img width="450" height="291" alt="image" src="https://github.com/user-attachments/assets/f59edc1f-168d-46fd-90a7-0dbd40777859" />


--- 

<img width="400" height="291" alt="image" src="https://github.com/user-attachments/assets/59490bff-2479-4e1a-a63c-41f01ae27541" />
<img width="450" height="291" alt="image" src="https://github.com/user-attachments/assets/be163a83-fbf5-44d3-bb1b-699c7371e547" />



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