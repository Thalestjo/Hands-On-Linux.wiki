# Relatório: Leitura de Luminosidade com LDR

Este documento detalha a implementação de um sensor de luz (LDR) utilizando conversão analógica-digital (ADC) para monitoramento de luminosidade ambiente.

## 1. O Divisor de Tensão

O LDR (*Light Dependent Resistor*) é um componente cuja resistência varia conforme a intensidade da luz. No entanto, o pino **ADC (Analog-to-Digital Converter)** do microcontrolador não mede resistência diretamente, mas sim **tensão (Volts)**.

Para transformar a variação de resistência em variação de tensão, montamos um **Divisor de Tensão**: sem o resistor de 10kΩ, o pino ADC leria sempre 3.3V (ou 0V), sem oscilação proporciona. Com o resistor adicional, criamos um equilíbrio onde a tensão se divide entre o LDR e o resistor fixo. Conforme a luz muda, a "fatia" da tensão que fica no ponto de leitura (GPIO) muda proporcionalmente, permitindo que o código identifique o nível de claridade.

## 2. Resultados do Monitor Serial

Abaixo estão os registros das leituras obtidas durante os testes:

### Baixa Luminosidade (Sensor Coberto)
Quando o sensor é coberto, a resistência do LDR aumenta, resultando em valores menores no ADC.
*   **Leitura média:** `612 - 929`
<img width="76" height="447" alt="brilho_baixo" src="https://github.com/user-attachments/assets/f427f610-7662-4326-a229-5abea2783231" />
<img width="300" height="447" alt="image" src="https://github.com/user-attachments/assets/72040b97-e310-4ffd-a06a-24dbddcfdaf0" />


### Alta Luminosidade (Luz Direta)
Com incidência direta de luz, a resistência cai e o valor lido pelo ADC sobe.
*   **Leitura média:** `3200 - 4095`
<img width="76" height="447" alt="valores_brilho_alto" src="https://github.com/user-attachments/assets/456368e6-c4a9-4b0e-bcaa-909b95970a2a" />
<img width="300" height="447" alt="image" src="https://github.com/user-attachments/assets/13c5cb24-6a49-43cb-b5a1-3010f524d99d" />


## 3. Dificuldades Encontradas e Soluções

*   **Instabilidade no Pino GPIO 34:**
    *   **Problema:** Inicialmente, utilizamos a porta 34 como especificado, porém o pino não estava agindo como o esperado (apresentando leituras flutuantes ou nulas mesmo com o circuito correto).
    *   **Solução:** Optamos por migrar a conexão para a **porta GPIO 32**. A troca resolveu o problema, e as leituras passaram a ser consistentes e precisas.

## 5. Contribuições dos Integrantes
Laura Belém e Dério Oliveira: Montagem do divisor de tensão e fiação física, Identificação da falha no pino 34 e remapeamento para o GPIO 32, Desenvolvimento do código de leitura e documentação na Wiki. |