# Daemon SmartLamp Para Controle Automático de Brilho

## 1. Estrutura do Daemon de Controle de Brilho

Para implementar o controle real do brilho da tela via sysfs, as seguintes definições foram aplicadas ao arquivo `brightnessd_3_3.c`:

* **Arquivo monitorado**: `/sys/kernel/smartlamp/ldr` (mock ou driver real, mesma interface).
* **Backlight controlado**: `/sys/class/backlight/intel_backlight/brightness`.
* **Intervalo de leitura**: `DEFAULT_INTERVAL_MS = 1000` ms (1 leitura por segundo via `nanosleep()`).
* **Brilho mínimo**: `MIN_PERCENT = 10` para evitar que a tela fique completamente apagada.
* **Compilação**: `gcc -Wall -Wextra -O2 brightnessd_3_3.c -o smartlamp-brightnessd`.

## 2. Por que o Daemon Pode Usar Tanto o Mock Quanto o Driver Real

O daemon foi projetado para ser completamente independente da implementação do driver — ele apenas lê e escreve em arquivos sysfs, sem depender de USB ou hardware específico. Durante o desenvolvimento, utiliza-se o `test_driver.ko` (mock) para simular o hardware; na integração final, substitui-se pelo driver real `sysfs_2025.ko`. Como ambos expõem a mesma interface em `/sys/kernel/smartlamp/ldr`, o daemon não sabe (e não precisa saber) qual dos dois está ativo, o que permite desenvolvimento paralelo e testes controlados sem necessidade de hardware físico.

## 3. Implementação e Validação de Sucesso

As funções `write_int_file()` e `ldr_to_brightness()` foram implementadas, e `read_int_file()` foi reaproveitada da Tarefa 3.2:

```c
// Reaproveitada da Tarefa 3.2 - lê um inteiro de um arquivo sysfs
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

// Escreve um inteiro em um arquivo sysfs
static int write_int_file(const char *path, int value)
{
    FILE *file = fopen(path, "w");
    if (!file)
        return -errno;
    if (fprintf(file, "%d\n", value) < 0) {
        fclose(file);
        return -EIO;
    }
    fclose(file);
    return 0;
}

// Converte valor do LDR para a escala real de brilho do hardware
static int ldr_to_brightness(int ldr, int max_brightness)
{
    int percent = clamp(ldr, 0, 100);
    if (percent < MIN_PERCENT)
        percent = MIN_PERCENT;
    return (percent * max_brightness) / 100;
}
```

O daemon foi compilado, testado manualmente e instalado como serviço systemd com sucesso. Ao alterar o LDR pelo mock em um terminal, o brilho da tela era ajustado automaticamente pelo daemon rodando em outro terminal:

| Valor do LDR | Percentual | Brilho Calculado (max=1000) |
|---|---|---|
| 0 | 10% (MIN_PERCENT) | 100 |
| 5 | 10% (MIN_PERCENT) | 100 |
| 20 | 20% | 200 |
| 50 | 50% | 500 |
| 80 | 80% | 800 |
| 100 | 100% | 1000 |
| 150 | 100% (clamp) | 1000 |

<img width="964" height="995" alt="image" src="https://github.com/user-attachments/assets/6c411ea9-89c8-4270-a4f6-04ee58075fd6" />
* Status do serviço e alteração do Mock *



*(Inserir aqui print dos logs do systemd com `journalctl -u smartlamp-brightnessd -f` ou `systemctl status smartlamp-brightnessd`)*

## 4. Dificuldades e Soluções Aplicadas

**Problema: Permissão negada ao escrever em `brightness`**
* Causa: O arquivo `/sys/class/backlight/intel_backlight/brightness` exige privilégios de superusuário para escrita.
* Solução: Executar o daemon com `sudo` durante os testes manuais e configurar o serviço systemd para rodar com as permissões adequadas.

**Problema: Backlight não encontrado no caminho padrão**
* Causa: A máquina não usa `intel_backlight`; o nome do backlight varia conforme o hardware.
* Solução: Verificar o backlight disponível com `ls /sys/class/backlight` e ajustar o argumento `-b` e o campo `ExecStart` do arquivo `.service` com o nome correto.

**Problema: Serviço systemd não iniciava após reboot**
* Causa: O serviço foi iniciado com `systemctl start` mas não habilitado para inicialização automática.
* Solução: Usar `sudo systemctl enable --now smartlamp-brightnessd` para iniciar e habilitar simultaneamente.

## 5. Contribuições dos Integrantes

Thales José de Oliveira Assunção: Implementação das funções `write_int_file()` e `ldr_to_brightness()`, integração no loop principal, instalação e configuração do serviço systemd, e elaboração do relatório.