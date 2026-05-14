# Relatório: Leitura de Luminosidade com LDR

Este documento detalha a implementação de um sensor de luz (LDR) utilizando conversão analógica-digital (ADC) para monitoramento de luminosidade ambiente.

## 1. O Divisor de Tensão

O LDR (*Light Dependent Resistor*) é um componente cuja resistência varia conforme a intensidade da luz. No entanto, o pino **ADC (Analog-to-Digital Converter)** do microcontrolador não mede resistência diretamente, mas sim **tensão (Volts)**.

Para transformar a variação de resistência em variação de tensão, montamos um **Divisor de Tensão**: sem o resistor de 10kΩ, o pino ADC leria sempre 3.3V (ou 0V), sem oscilação proporcional, como mostrado na figura abaixo:


**BOTA A FT DE QUANDO TA SEM RESISTR**

Com o resistor adicional, criamos um equilíbrio onde a tensão se divide entre o LDR e o resistor fixo. Conforme a luz muda, a "fatia" da tensão que fica no ponto de leitura (GPIO) muda proporcionalmente, permitindo que o código identifique o nível de claridade.

## 2. Resultados do Monitor Serial

Abaixo estão os registros das leituras obtidas durante os testes:

### Baixa Luminosidade (Sensor Coberto)
> Quando o sensor é coberto, a resistência do LDR aumenta, resultando em valores menores no ADC.
*   **Leitura média:** ` - `
*   *[Inserir Print do Monitor Serial aqui]*

### Alta Luminosidade (Luz Direta)
> Com incidência direta de luz, a resistência cai e o valor lido pelo ADC sobe.
*   **Leitura média:** `3200 - 4095`
*   *[Inserir Print do Monitor Serial aqui]*

## 3. Dificuldades Encontradas e Soluções

*   **Instabilidade no Pino GPIO 34:**
    *   **Problema:** Inicialmente, utilizamos a porta 34 como especificado, porém o pino não estava agindo como o esperado (apresentando leituras flutuantes ou nulas mesmo com o circuito correto).
    *   **Solução:** Após testes de continuidade, optamos por migrar a conexão para a **porta GPIO 32**. A troca resolveu o problema, e as leituras passaram a ser consistentes e precisas.
*   **Ruído na Leitura:**
    *   **Problema:** Os valores oscilavam muito rapidamente no monitor.
    *   **Solução:** Implementamos um `delay(500)` para estabilizar a visualização dos dados.