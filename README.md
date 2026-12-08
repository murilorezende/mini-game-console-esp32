# Mini Console ESP32

Um console de bolso com 6 jogos, feito em MicroPython para ESP32. Usa uma tela TFT colorida de 2,0", um placar de 7 segmentos, dois botões e um buzzer.

Jogos: **Dino**, **Space Invaders**, **Snake**, **Enduro**, **Bow & Arrow** e **Bang Bang**.

Todo o código está em um único arquivo, o [main.py](main.py). Funciona em um ESP32 comum, sem PSRAM.

---

## Componentes

| Qtd | Componente | Observação |
|---|---|---|
| 1 | ESP32 DevKit (ESP32-WROOM-32, 4 MB de flash) | Qualquer placa ESP32 "genérica" serve |
| 1 | Display TFT 2,0" ST7789 240x320, SPI, 7 pinos | Testado com o modelo `2.0TFTSPI GMT020-02-7P VER:1.3` |
| 1 | Display de 7 segmentos com 4 dígitos e TM1637 | Mostra o placar |
| 2 | Push buttons 6x6 mm (4 pinos) | Botões A e B |
| 1 | Buzzer **passivo** | Um buzzer ativo funciona, mas toca sempre a mesma nota |
| — | Protoboard e jumpers | |

Não precisa de resistores: os botões usam o pull-up interno do ESP32.

---

## Pinagem

### Resumo

| GPIO | Ligado em | Função |
|---|---|---|
| **4**  | TFT `RST` | Reset do display |
| **18** | TM1637 `CLK` | Clock do placar |
| **19** | TM1637 `DIO` | Dados do placar |
| **21** | TFT `SDA` | MOSI do SPI (dados) |
| **22** | TFT `SCL` | SCK do SPI (clock) |
| **25** | Botão A | Entrada com pull-up interno |
| **26** | Botão B | Entrada com pull-up interno |
| **27** | Buzzer `+` | Som por PWM |
| **32** | TFT `DC` | Dado/comando |
| **33** | TFT `CS` | Chip select |
| 34 | (nada) | MISO do SPI, não usado; não ligue nada nele |
| 3V3 | VCC do TFT e do TM1637 | Alimentação |
| GND | GND de todos os módulos | Terra comum |

### Display TFT ST7789 (SPI)

| Pino do TFT | ESP32 |
|---|---|
| GND | GND |
| VCC | 3V3 |
| SCL | GPIO 22 |
| SDA | GPIO 21 |
| RST | GPIO 4 |
| DC  | GPIO 32 |
| CS  | GPIO 33 |

Apesar dos nomes SCL e SDA na plaquinha, a comunicação é **SPI**, não I2C.

A tela fica deitada (320x240). Os jogos são desenhados em 128x64 e ampliados 2,5 vezes (320x160), com faixas coloridas em cima e embaixo.

### Placar TM1637

| Pino do TM1637 | ESP32 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| CLK | GPIO 18 |
| DIO | GPIO 19 |

### Botões

| Botão | Um pino | Pino na diagonal |
|---|---|---|
| A | GPIO 25 | GND |
| B | GPIO 26 | GND |

Os 4 pinos do botão são ligados internamente em pares. Use sempre dois pinos **em diagonal**. No protoboard, encaixe o botão atravessando o canal do meio.

### Buzzer

| Buzzer | ESP32 |
|---|---|
| `+` | GPIO 27 |
| `-` | GND |

### Diagrama

```
                    ┌──────────────────────┐
                    │        ESP32         │
   TFT RST ─────────┤ GPIO 4               │
   TM1637 CLK ──────┤ GPIO 18              │
   TM1637 DIO ──────┤ GPIO 19              │
   TFT SDA ─────────┤ GPIO 21              │
   TFT SCL ─────────┤ GPIO 22              │
   Botão A ─────────┤ GPIO 25          3V3 ├──── VCC do TFT e do TM1637
   Botão B ─────────┤ GPIO 26          GND ├──── GND de tudo (TFT, TM1637,
   Buzzer + ────────┤ GPIO 27              │      botões, buzzer -)
   TFT DC ──────────┤ GPIO 32              │
   TFT CS ──────────┤ GPIO 33              │
                    └──────────────────────┘
```

Todos os GND precisam estar ligados ao GND do ESP32.

---

## Instalação

Há duas formas de instalar: pelo navegador, sem instalar nada no computador, ou pela linha de comando.

### Opção A: pelo navegador

Os dois sites abaixo usam a Web Serial do navegador e só funcionam no **Chrome** ou no **Edge** (desktop). Feche outros programas que estejam usando a porta do ESP32, como o Thonny ou o Arduino IDE.

#### 1. Grave o MicroPython com o ESPTool da Spacehuhn

1. Baixe o firmware **ESP32_GENERIC** em <https://micropython.org/download/ESP32_GENERIC/>. Use a versão 1.20 ou mais recente (o projeto foi testado com a **v1.29.0**).
2. Conecte o ESP32 por USB e abra <https://esptool.spacehuhn.com/>.
3. Clique em **Connect** e escolha a porta do ESP32. Se não conectar, segure o botão **BOOT** da placa enquanto conecta.
4. Clique em **Erase** para apagar a flash e espere terminar.
5. Selecione o arquivo do firmware e coloque o offset **`0x1000`**.
6. Clique em **Program** e espere terminar.
7. Desconecte no site e aperte o botão **EN/RST** da placa.

#### 2. Copie o jogo com o ViperIDE

1. Abra <https://viper-ide.org/> e conecte pela **USB**, escolhendo a porta do ESP32.
2. No gerenciador de arquivos do ESP32, crie um arquivo chamado **`main.py`** na raiz.
3. Cole nele todo o conteúdo do [main.py](main.py) deste repositório e salve.
4. Reinicie o ESP32 (botão **EN/RST**). O jogo abre sozinho.

O ViperIDE também mostra o terminal do MicroPython, o que ajuda a ver mensagens de erro se algo não funcionar.

### Opção B: pela linha de comando

#### 1. Instale as ferramentas no computador

```bash
pip install esptool mpremote
```

#### 2. Grave o MicroPython no ESP32

1. Baixe o firmware **ESP32_GENERIC** em <https://micropython.org/download/ESP32_GENERIC/>. Use a versão 1.20 ou mais recente (o projeto foi testado com a **v1.29.0**).
2. Conecte o ESP32 por USB e descubra a porta:
   - macOS: `/dev/cu.usbserial-*` ou `/dev/cu.SLAB_USBtoUART`
   - Linux: `/dev/ttyUSB0`
   - Windows: `COM3`, `COM4`…
3. Apague a flash e grave o firmware (troque `PORTA` e o nome do arquivo):

```bash
esptool.py --chip esp32 --port PORTA erase_flash
esptool.py --chip esp32 --port PORTA --baud 460800 write_flash -z 0x1000 ESP32_GENERIC-v1.29.0.bin
```

Se a gravação não começar, segure o botão **BOOT** da placa enquanto o comando tenta conectar.

#### 3. Copie o jogo

```bash
mpremote connect PORTA cp main.py :main.py
mpremote connect PORTA reset
```

O `main.py` roda sozinho toda vez que o ESP32 liga. Na primeira vez aparece o menu de jogos.

Também dá para copiar o arquivo pelo [Thonny](https://thonny.org/): abra o `main.py` e use *Arquivo → Salvar como… → Dispositivo MicroPython*, com o nome `main.py`.

---

## Controles

| Onde | Botão A | Botão B |
|---|---|---|
| Menu | Confirmar | Próximo jogo |
| Tela inicial / Game over | Jogar | Voltar ao menu |
| Dino | Pular | — |
| Space Invaders | Esquerda | Direita (o tiro é automático) |
| Snake | Virar à esquerda | Virar à direita |
| Enduro | Esquerda | Direita (o carro acelera sozinho) |
| Bow & Arrow | Atirar | Inverter a direção do arqueiro |
| Bang Bang | Travar o ângulo / disparar | Inverter o ângulo / voltar ao ângulo |

### Regras rápidas

- **Bow & Arrow:** o arqueiro sobe e desce sozinho. Cada acerto devolve a flecha; errar ou deixar um balão escapar custa uma. Sem flechas, o jogo acaba.
- **Bang Bang:** duelo de canhões contra o computador.
  1. O ângulo fica oscilando: **A** trava (B inverte o sentido).
  2. A força fica oscilando: **A** dispara (B volta para o ângulo).

  No topo da tela aparecem o ângulo, a barra de força (o risco marca a força do último tiro) e o vento (`<` ou `>`). Acertar o canhão inimigo vale 1 ponto e gera um cenário novo. Ser atingido encerra o jogo.

O jogo escolhido fica salvo e abre direto nos próximos boots. Para ver o menu de novo, **segure o botão B ao ligar** o ESP32.

---

## Ajustes do display

No começo do `main.py`:

```python
LCD_ROT180 = False       # True = gira a imagem 180 graus
LCD_INVERT = True        # painéis IPS normalmente precisam de inversão
LCD_BGR = False          # True se vermelho e azul saírem trocados
LCD_BAUD = 20_000_000    # baixe para 10_000_000 se aparecer chuvisco
```

Os pinos também ficam no começo do arquivo, se quiser trocar algum.

---

## Arquivos criados no ESP32

| Arquivo | Conteúdo |
|---|---|
| `game.txt` | Jogo escolhido no menu |
| `hs_dino.txt` | Recorde do Dino |
| `hs_inv.txt` | Recorde do Space Invaders |
| `hs_snake.txt` | Recorde do Snake |
| `hs_enduro.txt` | Recorde do Enduro |
| `hs_bow.txt` | Recorde do Bow & Arrow |
| `hs_bang.txt` | Recorde do Bang Bang |

Para zerar os recordes, apague esses arquivos (por exemplo, `mpremote connect PORTA rm :hs_dino.txt`).

---

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| Tela toda branca ou toda preta | Confira CS (33), DC (32) e RST (4), e se SCL e SDA não estão trocados. Se continuar, baixe `LCD_BAUD` para `10_000_000`. |
| Cores invertidas (fundo branco, desenho escuro) | Troque `LCD_INVERT` para `False`. |
| Vermelho e azul trocados | Troque `LCD_BGR` para `True`. |
| Imagem de cabeça para baixo ou espelhada | Troque `LCD_ROT180` para `True`. |
| Botão sempre "pressionado" | Os dois fios estão no mesmo par interno do botão. Use pinos em diagonal. |
| Placar TM1637 apagado | Confira CLK no GPIO 18, DIO no GPIO 19 e a alimentação. |
| Sem som, ou som sempre igual | Confira o buzzer no GPIO 27 e se ele é passivo. |

---

## Como funciona a tela

Um framebuffer colorido da tela inteira (320x240x2 bytes = 150 KB) não cabe na RAM de um ESP32 sem PSRAM. Por isso os jogos desenham num framebuffer monocromático de 128x64 (1 KB). A cada quadro, o `show()` compara com o quadro anterior e reenvia só as colunas que mudaram em cada faixa de 8 linhas. Essas colunas são ampliadas 2,5 vezes e coloridas na hora. As rotinas que fazem isso usam o emissor `@micropython.viper`, que gera código nativo, para ficarem rápidas.

---

## Link do Projeto no YouTube

Link do projeto pronto em: <https://youtu.be/gOpSlnFYQfc>
