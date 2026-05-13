<img width="1920" height="1080" alt="Screenshot_20260513_183701" src="https://github.com/user-attachments/assets/b0d54adf-c21f-4dc1-b289-5178aa9d5091" /># Validação do Ambiente e Conexão da Placa
## 1. Configurações da Arduino IDE
Para estabelecer a comunicação entre o software e o hardware, as seguintes configurações foram aplicadas:
* Placa: ESP32 Dev Module (ou modelo correspondente).
* Porta Serial: /dev/ttyUSB0 (Identificada via sistema Linux).
* Velocidade de Transmissão: 9600 baud.
* Driver de Comunicação: CP210x USB to UART Bridge.

## 2. Validação de Sucesso
O firmware foi compilado e transferido com sucesso. Ao abrir o Monitor Serial na velocidade de 9600 baud, a mensagem de inicialização confirmou o funcionamento do hardware

## 3. Dificuldades e Soluções Aplicadas
Durante a configuração no ambiente Linux, foram encontrados obstáculos de hardware e permissão, resolvidos conforme a lista abaixo:

**Problema: Placa não listada em /dev**
* Causa: Driver do chip serial não carregado pelo sistema.
* Comando / Solução: sudo modprobe cp210x (Carrega o módulo do driver manualmente).

**Problema: Permissão negada na porta**
* Causa: O usuário atual não possui privilégios de escrita no arquivo de dispositivo ttyUSB0.
* Comando / Solução: sudo chmod 666 /dev/ttyUSB0 (Libera acesso total de leitura e escrita).

**Problema: Acesso negado persistente**
* Causa: O usuário não pertence ao grupo de comunicação serial do sistema.
* Comando / Solução: sudo usermod -a -G dialout $USER (Adiciona o usuário ao grupo dialout. Requer logoff para surtir efeito).

**Problema: Falha na detecção USB**
* Causa: Necessidade de validar se o hardware está sendo reconhecido fisicamente pelo barramento USB.
* Comando / Solução: Uso do comando lsusb para confirmar se o ID do dispositivo aparece na lista de periféricos conectados.

## 4. Contribuições dos Integrantes
Laura Belém e Dério Oliveira: Configuração do ambiente Linux (permissões e grupos), correção de erros de acesso e atualização da Wiki.