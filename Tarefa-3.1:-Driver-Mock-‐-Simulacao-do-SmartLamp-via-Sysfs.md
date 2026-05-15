## 1. Estrutura do Módulo Mock

Para simular a interface sysfs do SmartLamp sem depender de hardware, as seguintes definições foram aplicadas ao módulo `test_driver.c`:

* **Variáveis mock**: `mock_led = 0`, `mock_ldr = 50`, `mock_threshold = 50` (valores iniciais).
* **Arquivos sysfs criados**: `/sys/kernel/smartlamp/led`, `/sys/kernel/smartlamp/ldr`, `/sys/kernel/smartlamp/threshold`.
* **Diferencial do mock**: o arquivo `ldr` aceita escrita, ao contrário do driver real, permitindo simular diferentes valores de luminosidade.
* **Makefile atualizado**: linha alterada para `obj-m += test_driver.o`.

## 2. Implementação e Validação de Sucesso

As funções `attr_show()` e `attr_store()` foram implementadas utilizando `strcmp()` para identificar qual arquivo sysfs foi acessado e `kstrtol()` para converter a string recebida em número. A função `clamp_percent()` garante que todos os valores permaneçam entre 0 e 100.

```c
// attr_show() - leitura
if (strcmp(attr_name, "led") == 0) {
    value = mock_led;
} else if (strcmp(attr_name, "ldr") == 0) {
    value = mock_ldr;
} else if (strcmp(attr_name, "threshold") == 0) {
    value = mock_threshold;
}

// attr_store() - escrita
if (strcmp(attr_name, "led") == 0) {
    mock_led = clamp_percent(value);
} else if (strcmp(attr_name, "ldr") == 0) {
    mock_ldr = clamp_percent(value);
} else if (strcmp(attr_name, "threshold") == 0) {
    mock_threshold = clamp_percent(value);
}
```

O módulo foi compilado e carregado com sucesso. Os testes de escrita e leitura confirmaram o funcionamento correto da interface sysfs:

> *(Inserir aqui print da escrita em `/sys/kernel/smartlamp/ldr`)*

> *(Inserir aqui print da leitura de `/sys/kernel/smartlamp/ldr`)*

## 3. Dificuldades e Soluções Aplicadas

Durante a implementação e testes do módulo mock, foram encontrados os seguintes obstáculos:

**Problema: Módulo já carregado ao tentar recompilar**
* Causa: O `test_driver.ko` anterior ainda estava ativo no kernel ao executar `make` novamente.
* Solução: Executar `sudo rmmod test_driver` seguido de `make clean` antes de recompilar.

**Problema: Permissão negada ao escrever nos arquivos sysfs**
* Causa: Os arquivos em `/sys/kernel/smartlamp/` exigem privilégios de superusuário para escrita.
* Solução: Utilizar `echo 75 | sudo tee /sys/kernel/smartlamp/ldr` em vez de redirecionamento direto com `>`.

**Problema: Valor escrito não persistia entre leituras**
* Causa: Ausência de atribuição correta da variável global dentro de `attr_store()`.
* Solução: Garantir que a variável `mock_ldr` (ou correspondente) receba o valor convertido e limitado por `clamp_percent()`.

## 4. Contribuições dos Integrantes

Thales Assunção e Yago Campos: Implementação das funções `attr_show()` e `attr_store()`, atualização do Makefile, testes de carga/remoção do módulo e elaboração do relatório.