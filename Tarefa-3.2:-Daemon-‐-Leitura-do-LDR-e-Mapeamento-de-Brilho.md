# Daemon de Brilho - Leitura do LDR

## 1. Estrutura do Daemon de Brilho

Para implementar a leitura periódica do sensor LDR via sysfs, as seguintes definições foram aplicadas ao arquivo `brightnessd_3_2.c`:

* **Arquivo monitorado**: `/sys/kernel/smartlamp/ldr` (fornecido pelo driver mock da Tarefa 3.1).
* **Intervalo de leitura**: `DEFAULT_INTERVAL_MS = 1000` ms (1 leitura por segundo via `nanosleep()`).
* **Brilho mínimo**: `MIN_PERCENT = 10` para evitar que a tela fique completamente apagada.
* **Compilação**: `gcc -Wall -Wextra -O2 brightnessd_3_2.c -o smartlamp-brightnessd-3-2`.

## 2. O que é um Daemon e seu Papel Aqui

Um daemon é um programa que roda em segundo plano no sistema operacional, sem interação direta com o usuário, responsável por tarefas contínuas como monitoramento de hardware e serviços do sistema. Nesta tarefa, o daemon de brilho monitora continuamente o sensor LDR via sysfs e calcula qual percentual de brilho deveria ser aplicado à tela — sem ainda alterá-la de fato, apenas imprimindo os valores calculados no terminal.

## 3. Implementação e Validação de Sucesso

As funções `read_int_file()` e `ldr_to_percent()` foram implementadas conforme abaixo:

```c
// Lê um inteiro de um arquivo sysfs
static int read_int_file(const char *path, int *value)
{
    FILE *file = fopen(path, "r");
    if (!file)
        return -errno;
    if (fscanf(file, "%d", value) != 1) {
        fclose(file);
        return -EIO;
    }
    fclose(file);
    return 0;
}

// Converte valor do LDR para percentual de brilho
static int ldr_to_percent(int ldr)
{
    int percent = clamp(ldr, 0, 100);
    if (percent < MIN_PERCENT)
        percent = MIN_PERCENT;
    return percent;
}
```

O daemon foi compilado e executado com sucesso. Em um terminal, o daemon imprimia os valores continuamente; em outro, o LDR era alterado via mock e o daemon reagia na leitura seguinte:

| Valor do LDR | Percentual Calculado | Motivo |
|---|---|---|
| 0 | 10 | Aplicado `MIN_PERCENT` |
| 5 | 10 | Aplicado `MIN_PERCENT` |
| 20 | 20 | Dentro do range 0–100 |
| 90 | 90 | Dentro do range 0–100 |
| 150 | 100 | Limitado pelo `clamp()` |



<img width="965" height="475" alt="image" src="https://github.com/user-attachments/assets/9b2104ce-c363-440a-862a-46777581de8f" />

*Daemon lendo LDR*

<img width="965" height="585" alt="image" src="https://github.com/user-attachments/assets/983b3054-54d6-41eb-b78e-5a02e25e0b61" />


*Alterando ldr pelo Mock*

## 4. Dificuldades e Soluções Aplicadas

**Problema: Saída do daemon não aparecia imediatamente no terminal**
* Causa: O buffer de saída padrão (`stdout`) não era descarregado a cada iteração do loop.
* Solução: Adicionar `fflush(stdout)` após cada `printf()`, forçando a impressão imediata dos valores.

**Problema: Daemon continuava rodando após fechar o terminal**
* Causa: O processo ficava orphan sem tratamento de sinal.
* Solução: Usar `Ctrl+C` no terminal onde o daemon está rodando para enviar `SIGINT` e encerrá-lo corretamente.

**Problema: Erro de leitura ao executar o daemon sem o mock carregado**
* Causa: O arquivo `/sys/kernel/smartlamp/ldr` não existia pois o módulo `test_driver.ko` não havia sido inserido.
* Solução: Garantir que o módulo mock esteja carregado com `sudo insmod test_driver.ko` antes de iniciar o daemon.

## 5. Contribuições dos Integrantes

Thales Assunção e Yago Campos: Implementação das funções `read_int_file()` e `ldr_to_percent()`, compilação e testes do daemon em conjunto com o driver mock da Tarefa 3.1, e elaboração do relatório.