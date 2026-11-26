# Protótipo de Medidor Inteligente de Consumo Elétrico (kWh) com Arduino e ESP8266

Sistema embarcado de medição de tensão, corrente, potência instantânea (`W` / `kW`) e energia consumida (`kWh`) em cargas DC com **Arduino Uno**, **sensor de corrente de efeito Hall (ACS712)**, **divisor resistivo de tensão (`0–25 V`)**, controle de energização com **desligamento automático por ausência de corrente (*auto-cutoff*)** e comunicação serial bidirecional com **NodeMCU ESP8266** para liberação de sessão e telemetria.

[![MCU](https://img.shields.io/badge/MCU-Arduino_Uno_+_ESP8266-1F3A5F?style=flat-square)](#hardware-e-mapeamento-de-pinos)
[![Sensores](https://img.shields.io/badge/Sensores-ACS712_+_Divisor_0--25_V-2B4C7E?style=flat-square)](#modelo-matemático-de-medição-e-auto-cutoff)
[![Medição](https://img.shields.io/badge/Medição-Tensão,_Corrente,_W_e_kWh-334E68?style=flat-square)](#modelo-matemático-de-medição-e-auto-cutoff)
[![Proteção](https://img.shields.io/badge/Proteção-Auto--Cutoff_(0,30_A)-1B6B52?style=flat-square)](#modelo-matemático-de-medição-e-auto-cutoff)
[![Demonstração](https://img.shields.io/badge/Demonstração-Vídeo_no_YouTube-1F3A5F?style=flat-square)](https://www.youtube.com/watch?v=bNv0EchdO7Y)

<p align="center">
  <img src="./esquematico_medicao.jpeg" alt="Protótipo montado em gabinete impresso em 3D com Arduino Uno, NodeMCU ESP8266, leitor RFID, sensor de tensão 25 V, sensor de corrente ACS712, fonte AC-DC e conversor Buck DC-DC" width="760">
</p>

### Demonstração Funcional em Vídeo

Clique na miniatura abaixo ou acesse diretamente: [Assista à demonstração do Protótipo de Medição de Consumo no YouTube](https://www.youtube.com/watch?v=bNv0EchdO7Y).

<p align="center">
  <a href="https://www.youtube.com/watch?v=bNv0EchdO7Y">
    <img src="https://img.youtube.com/vi/bNv0EchdO7Y/maxresdefault.jpg" alt="Vídeo de demonstração do protótipo de medição de consumo em kWh no YouTube" width="640">
  </a>
</p>

---

## Sumário

1. [Objetivo](#objetivo)
2. [Justificativa Técnica](#justificativa-técnica)
3. [Cenários de Uso](#cenários-de-uso)
4. [Arquitetura do Protótipo](#arquitetura-do-protótipo)
5. [Hardware e Mapeamento de Pinos](#hardware-e-mapeamento-de-pinos)
6. [Modelo Matemático de Medição e Auto-Cutoff](#modelo-matemático-de-medição-e-auto-cutoff)
7. [Protocolo Serial com ESP8266 e Estrutura do Repositório](#protocolo-serial-com-esp8266-e-estrutura-do-repositório)
8. [Contato](#contato)
9. [Stack Técnica e Tecnologias Utilizadas](#stack-técnica-e-tecnologias-utilizadas)

---

## Objetivo

Construir e validar o firmware de aquisição energética e controle de carga de um protótipo de medidor inteligente de consumo (`kWh`), capaz de:

- Medir continuamente a **tensão DC** (até `25 V` via divisor resistivo `30 kΩ / 7,5 kΩ`) e a **corrente elétrica** (via sensor de efeito Hall `ACS712` com média de `1000` amostras por ciclo).
- Integrar a potência instantânea (`W` / `kW`) ao longo do intervalo efetivo de amostragem (`Δt ≈ 5 s`) para calcular o **consumo parcial e acumulado em `kWh`**.
- Liberar ou interromper a alimentação da carga (`pinoAtivarCorrente` — `D8`) mediante comandos recebidos do **NodeMCU ESP8266** via `SoftwareSerial` (`38400 bps`).
- Encerrar automaticamente a sessão e desenergizar a saída quando a corrente permanecer abaixo de **`0,30 A`** por **3 ciclos consecutivos** (`~15 s`), evitando permanência indevida de energia após a desconexão da carga.
- Transmitir quadros seriais compactos (`tensão*corrente#potenciaW@consumoAtual&`) para o módulo Wi-Fi encaminhar à plataforma de monitoramento ou cobrança.

---

## Justificativa Técnica

Medidores inteligentes de energia orientados a sessões de uso (como pontos de recarga compartilhados ou tomadas/saídas controladas) exigem simultaneamente **estabilidade na aquisição analógica**, **controle físico da saída** e **integração desacoplada com rede e autenticação**.

- **Arquitetura dual-MCU (Arduino Uno + NodeMCU ESP8266):** o ESP8266 dispõe de apenas uma entrada analógica (`A0` limitada a `1 V`/`3,3 V`), enquanto a medição simultânea de tensão e corrente demanda dois canais ADC dedicados com referência estável de `5 V` (`A0` e `A2` no Arduino Uno). Delegar a aquisição analógica e a integração de `kWh` ao Arduino e manter o ESP8266 focado na autenticação (leitor RFID montado no gabinete) e na conectividade Wi-Fi simplifica o circuito e evita interferências de rádio no ADC.
- **Filtragem por média de `1000` amostras na corrente:** sensores Hall `ACS712` apresentam ruído de alta frequência e pequenas flutuações de ponto médio. Realizar `1000` leituras espaçadas por `1 ms` (`1 s` de integração por ciclo) reduz drasticamente o ruído estatístico antes do cálculo da potência.
- **Alinhamento temporal da integração energética (`5 s`):** o laço principal aguarda `4000 ms` entre medições e a rotina `medir()` consome `~1000 ms` amostrando a corrente, resultando em um passo físico de `5 s` refletido diretamente na equação de energia (`P_kW × (1/3600) × 5`).
- **Segurança operacional por *auto-cutoff* (`< 0,30 A`):** detectar automaticamente o fim do consumo (por exemplo, quando uma bateria termina de carregar ou o equipamento é desconectado) e cortar `D8` após 3 confirmações consecutivas impede consumo residual indevido e fecha a sessão sem intervenção manual.

---

## Cenários de Uso

- **Estações de recarga DC controladas por RFID / IoT:** liberação de energia após autenticação de usuário no ESP8266 + leitor RFID, contabilização do consumo em `kWh` e corte automático ao finalizar a carga.
- **Bancadas de teste de fontes, baterias e cargas DC (`0–25 V`):** monitoramento em tempo real pelo Monitor Serial (`115200 bps`) de tensão, corrente, potência instantânea e energia total acumulada.
- **Submedição energética e prototipagem de *Smart Plugs*:** base didática e funcional para sistemas de telemetria energética embarcados com separação entre unidade metrológica (Arduino) e gateway IoT (ESP8266).

---

## Arquitetura do Protótipo

O protótipo físico montado em gabinete impresso em 3D integra alimentação AC-DC interna com conversor Buck DC-DC regulado, módulo NodeMCU ESP8266 acoplado a um leitor RFID e a unidade metrológica baseada em Arduino Uno (cujo firmware encontra-se neste repositório).

```mermaid
flowchart TB
    subgraph ALIM["Alimentação Interna (Gabinete 3D)"]
        ACDC["Fonte Chaveada AC-DC"] --> BUCK["Conversor Buck DC-DC Regulado"]
    end

    subgraph IOT["Camada de Acesso e Conectividade (Hardware do Protótipo)"]
        RFID["Leitor RFID (MFRC522)"]
        ESP["NodeMCU ESP8266 (Autorização / Telemetria Wi-Fi)"]
        RFID --> ESP
    end

    subgraph METRO["Unidade Metrológica (Arduino Uno - prototipo_medidor_consumo.ino)"]
        VSENS["Módulo Sensor Tensão DC 0-25 V (A2)"]
        CSENS["Sensor Corrente Hall ACS712 (A0)"]
        UNO["Arduino Uno (Média 1000 amostras + Integração kWh + Auto-Cutoff)"]
        ACT["Saída Controle de Carga (D8 - pinoAtivarCorrente)"]

        VSENS --> UNO
        CSENS --> UNO
        UNO --> ACT
    end

    ESP <-->|"SoftwareSerial 38400 bps (D11/D12)"| UNO
    BUCK -.-> UNO
    BUCK -.-> ESP
```

### Ciclo de Sessão, Medição e Corte Automático

```mermaid
sequenceDiagram
    participant ESP as NodeMCU ESP8266
    participant Arduino as Arduino Uno
    participant Carga as Circuito de Carga (D8)

    ESP->>Arduino: ativar$% (SoftwareSerial 38400 bps)
    Arduino->>Carga: pinoAtivarCorrente = HIGH (ativo = true)

    loop A cada ~5 s (4 s espera + 1 s amostragem)
        Arduino->>Arduino: Lê 1000 amostras ACS712 (A0) e tensão (A2)
        Arduino->>Arduino: Calcula W, kW, kWh parcial e kWh acumulado
        Arduino->>ESP: <V>*<I>#<W>@<kWh_parcial>&
        alt Corrente < 0,30 A por 3 ciclos seguidos (~15 s)
            Arduino->>Carga: Auto-Cutoff → pinoAtivarCorrente = LOW (ativo = false)
        end
    end

    opt Encerramento remoto
        ESP->>Arduino: stop#*
        Arduino->>Carga: pinoAtivarCorrente = LOW (ativo = false)
    end
```

---

## Hardware e Mapeamento de Pinos

### Mapeamento de I/O — Arduino Uno (`prototipo_medidor_consumo.ino`)

| Pino Arduino Uno | Identificador no Firmware | Direção | Periférico / Função |
| :--- | :--- | :--- | :--- |
| `A0` | `pinoCorrente` | Entrada Analógica | Saída analógica do sensor de corrente de efeito Hall **ACS712** |
| `A2` | `pinoTensao` | Entrada Analógica | Saída do módulo sensor de tensão DC `0–25 V` (divisor `30 kΩ` / `7,5 kΩ`) |
| `D8` | `pinoAtivarCorrente` | Saída Digital | Habilitação / corte da alimentação da carga (`0` no boot, `1` em sessão ativa) |
| `D11` (`RX`) | `mySerial` (`SoftwareSerial`) | Entrada UART | Recepção de comandos do NodeMCU ESP8266 (`38400 bps`) |
| `D12` (`TX`) | `mySerial` (`SoftwareSerial`) | Saída UART | Envio de quadros de telemetria (`V*I#W@kWh&`) ao ESP8266 (`38400 bps`) |
| `USB (TX0/RX0)` | `Serial` | UART | Console de diagnóstico detalhado e ponte manual para o ESP (`115200 bps`) |

### Componentes Visíveis na Montagem Física ([esquematico_medicao.jpeg](./esquematico_medicao.jpeg))

- **Microcontrolador metrológico:** Arduino Uno alimentado via conector P4.
- **Sensor de tensão DC (`VCC < 25 V`):** módulo divisor resistivo `5:1` (`R1 = 30 kΩ`, `R2 = 7,5 kΩ`).
- **Sensor de corrente:** módulo Hall **ACS712** com borne a parafuso em série com a carga.
- **Gateway e autenticação:** NodeMCU ESP8266 conectado ao leitor **RFID MFRC522** (`13,56 MHz`).
- **Estágio de alimentação:** fonte chaveada AC-DC interna + módulo conversor **Buck DC-DC** ajustável com dissipador térmico.
- **Invólucro:** gabinete personalizado fabricado em impressão 3D.

---

## Modelo Matemático de Medição e Auto-Cutoff

### 1. Medição de Tensão DC (`A2`)

A leitura ADC de 10 bits (`0–1023`, referência `5,0 V`) é convertida e corrigida pelo fator do divisor resistivo (`R1 = 30000 Ω`, `R2 = 7500 Ω`, relação `1/5`):

$$V_{\text{entrada}} = \frac{\text{ADC}_{A2} \cdot 5{,}0}{1023{,}0}$$

$$V_{\text{medida}} = \frac{V_{\text{entrada}}}{\frac{R_2}{R_1 + R_2}} = 5 \cdot V_{\text{entrada}}$$

### 2. Medição de Corrente (`A0` — `ACS712`)

São adquiridas `1000` amostras com intervalo de `1 ms` (`1 s` total), acumulando a média linear calibrada para a faixa do módulo (`0,044 × ADC - 3,78`, com fator empírico `/ 2` aplicado ao final; o sketch documenta também as constantes de referência para variantes `5 A`, `20 A` e `30 A`).

### 3. Potência Instantânea e Integração de Energia (`kWh`)

Considerando o período efetivo entre leituras de $\Delta t \approx 5\text{ s}$ (`4000 ms` de espera no `loop()` + `1000 ms` de amostragem em `medir()`) e a conversão de segundos para horas ($1/3600 \approx 0{,}000277778\text{ h/s}$):

$$P_W = V_{\text{medida}} \cdot I \qquad \Longrightarrow \qquad P_{kW} = \frac{P_W}{1000}$$

$$E_{\Delta t}\,(\text{kWh}) = P_{kW} \cdot 0{,}000277778 \cdot 5 \qquad \Longrightarrow \qquad E_{\text{total}} = \sum E_{\Delta t}$$

### 4. Regra de Corte Automático (*Auto-Cutoff*)

- Se $I < 0{,}30\text{ A}$, o contador `total_contagem_zero` é incrementado; caso contrário, é zerado.
- Ao atingir `total_contagem_zero > 2` (**3 ciclos consecutivos** sem corrente relevante, `~15 s`), o firmware encerra a medição (`ativo = false`) e desliga imediatamente `pinoAtivarCorrente` (`LOW`).

---

## Protocolo Serial com ESP8266 e Estrutura do Repositório

### Quadros Seriais (`SoftwareSerial` em `D11`/`D12` @ `38400 bps`)

| Direção | Formato / Padrão | Delimitadores | Ação Executada |
| :--- | :--- | :--- | :--- |
| `ESP8266 → Arduino` | `ativar$%` | `$` e `%` | Habilita a sessão (`ativo = true`) e aciona `pinoAtivarCorrente = HIGH` |
| `ESP8266 → Arduino` | `stop#*` | `#` e `*` | Interrompe a sessão (`ativo = false`) e desliga `pinoAtivarCorrente = LOW` |
| `Arduino → ESP8266` | `<V>*<I>#<W>@<kWh>&` | `*`, `#`, `@`, `&` | Envia tensão (`2` casas), corrente, potência (`W`) e consumo parcial (`5` casas em `kWh`) |
| `USB Serial → ESP8266` | Texto livre (`115200 bps`) | — | Encaminha diretamente para `mySerial` comandos digitados no Monitor Serial |

> [!NOTE]
> **Notas técnicas sobre o firmware:**
> 1. Este repositório versiona o firmware da **unidade de medição em Arduino Uno** ([prototipo_medidor_consumo.ino](./prototipo_medidor_consumo.ino)); o NodeMCU ESP8266 e o leitor RFID mostrados na foto compõem a camada de autorização/conectividade integrada ao protótipo físico.
> 2. Na análise dos comandos seriais (`compareTo(...)` nas linhas 84 e 88), lembre-se de que `String::compareTo()` retorna `0` em igualdade exata e diferente de zero quando há caracteres de quebra de linha (`\r\n`) anexados por `println()`; caso expanda o protocolo para múltiplos comandos, recomenda-se normalizar com `recebido.trim()` e comparar explicitamente com `recebido.equals(...)`.
> 3. Como o NodeMCU opera em `3,3 V` e o Arduino Uno em `5 V`, utilize divisor resistivo ou conversor de nível lógico na linha `Arduino D12 (TX) → ESP8266 RX` em montagens definitivas.

### Estrutura de Arquivos

| Arquivo | Descrição |
| :--- | :--- |
| [prototipo_medidor_consumo.ino](./prototipo_medidor_consumo.ino) | Firmware do Arduino Uno: leitura de tensão DC (`A2`) e corrente ACS712 (`A0`), integração em `kWh`, corte automático por corrente `< 0,30 A` e ponte serial com ESP8266 |
| [esquematico_medicao.jpeg](./esquematico_medicao.jpeg) | Registro fotográfico do protótipo completo montado em gabinete impresso em 3D |
| [README.md](./README.md) | Documentação técnica, modelo matemático, protocolo serial e registro audiovisual do protótipo |

---

## Contato

- **Autor:** Aislan Silva Costa
- **E-mail:** [comprasaislan@gmail.com](mailto:comprasaislan@gmail.com)
- **LinkedIn:** [linkedin.com/in/aislan-silva-costa-660814341](https://www.linkedin.com/in/aislan-silva-costa-660814341/)

---

## Stack Técnica e Tecnologias Utilizadas

| Categoria | Itens |
| :--- | :--- |
| **Hardware** | `Arduino Uno (ATmega328P)` `NodeMCU ESP8266` `Sensor de Corrente Hall ACS712` `Sensor de Tensão DC 0-25 V (Divisor 30 kOhm / 7,5 kOhm)` `Leitor RFID MFRC522` `Fonte AC-DC + Conversor Buck DC-DC` `Gabinete Impresso em 3D` |
| **Protocolos** | `UART (SoftwareSerial 38400 bps)` `Serial USB (115200 bps)` `Entrada Analógica ADC (10 bits)` `GPIO Digital` |
| **Tecnologias** | `C++ (Arduino)` `SoftwareSerial` `Medição de Energia (W / kWh)` `Filtragem por Média (1000 Amostras)` `Auto-Cutoff por Subcorrente` `Telemetria Embarcada` |
