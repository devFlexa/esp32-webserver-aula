# ESP32 como servidor web — aula prática

Material para jovens de 14 a 16 anos, com diagramas, simulador de requisições HTTP, atividades e quiz.

## Comece pela aula

Baixe o repositório e abra `index.html` no navegador. A aula funciona offline e explica conceitos, montagem, programação e testes.

## Projeto da ESP32

Abra a pasta `aula_servidor_esp32` no VS Code com a extensão PlatformIO. O projeto usa ESP32 DevKit / ESP32-WROOM e framework Arduino.

1. Ligue GPIO 21 → resistor de 220 a 1000 Ω → ânodo do LED; cátodo → GND.
2. Execute **Upload** para gravar o firmware.
3. Execute **Upload Filesystem Image** para enviar a página.
4. Conecte-se à rede de laboratório usando a configuração local do firmware. Não reutilize credenciais pessoais.
5. Abra **http://192.168.4.1** no navegador.

Use o Monitor Serial em **115200 baud**. As instruções completas estão no README do projeto e na aula.

## Organização

- `index.html`: aula ilustrada e interativa.
- `aula_servidor_esp32/`: projeto PlatformIO do servidor e arquivos HTML, CSS e JavaScript.
- `exemplos/teste_gpio/`: projeto independente para testar entradas e saídas.

O firmware precisa ser compilado e testado em uma placa física. Não aplique 5 V aos GPIOs.

## GitHub Pages

Em Settings > Pages, escolha Deploy from a branch, selecione main e a pasta raiz. O arquivo index.html da raiz abre a aula offline. Essa página não substitui o servidor da placa.

## Como a interface conversa com a placa

```mermaid
sequenceDiagram
    participant B as Navegador
    participant E as ESP32
    participant L as LED
    B->>E: GET /
    E-->>B: Interface do SPIFFS
    B->>E: POST /api/led/on
    E->>L: GPIO 21 em nível alto
    E-->>B: JSON com ligado igual a true
    B->>E: GET /api/status
    E-->>B: Estado lógico atual
```

O [firmware](aula_servidor_esp32/src/main.cpp) usa WebServer na porta 80. A [interface](aula_servidor_esp32/data) reside no SPIFFS. O [PlatformIO](aula_servidor_esp32/platformio.ini) define a placa esp32dev e o framework Arduino. Não há variáveis de ambiente obrigatórias. Configure o ponto de acesso localmente e mantenha a bancada isolada.

## Verificação manual e limites

Com a placa ligada, consulte GET /api/status. Envie POST /api/led/on e depois POST /api/led/off. Confirme a mudança do campo booleano ligado e compare o resultado com o LED físico. O software informa o estado comandado, sem medir a luminosidade.

Se a página não abrir, confira o endereço no monitor serial e o envio da imagem SPIFFS. O simulador offline não testa o circuito. Não há suíte automatizada. Uma evolução possível é separar a configuração local da rede do código versionado.
