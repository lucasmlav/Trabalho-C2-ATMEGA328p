# Trabalho C2 — Controlador de luminosidade com ATmega328P

**Disciplina:** Microprocessadores e Microcontroladores (2026/2)  
**Enunciado:** *Periféricos e interrupções no ATmega328P, programando os registradores*  
**Professor:** Prof. D.Sc. Eng. Otávio Lube dos Santos  
**Plataforma:** Arduino Uno R3 / ATmega328P / Wokwi  
**Prazo indicado no enunciado:** 30/11/2026, às 23h59  
**Modalidade:** individual

> **Estado desta entrega:** arquivos-fonte e documentação preparados; foram realizados verificações estáticas, checagem de sintaxe em C++ de computador e testes de lógica com periféricos simulados. 

## 1. Objetivo e funcionamento

O projeto controla o brilho do LED principal por um potenciômetro conectado à entrada analógica A0. Um botão no pino D2 utiliza a interrupção externa INT0 para alternar entre os modos **MANUAL** e **PISCA**. Um LED separado no pino D8 indica a seleção do modo PISCA.

- **MANUAL:** a leitura do ADC (0 a 1023) é escalonada para o PWM de 8 bits (0 a 255). O brilho do LED principal acompanha o potenciômetro.
- **PISCA:** o LED principal permanece aceso por 250 ms e apagado por 250 ms, produzindo dois ciclos completos por segundo (2 Hz), independentemente do potenciômetro.
- **Serial:** a cada 1 segundo, o dispositivo transmite o modo atual, a leitura do ADC e a tensão nominal calculada, por USART0 configurada **diretamente por registradores**. Esta abordagem é opcional no enunciado e pode corresponder ao bônus de 0,5 ponto, limitado à nota máxima de 10.

A implementação não chama `pinMode`, `digitalWrite`, `digitalRead`, `analogRead`, `analogWrite`, `attachInterrupt` nem `delay`.

## 2. Componentes

| Quantidade | Componente | Uso |
|---:|---|---|
| 1 | Arduino Uno R3 (ATmega328P) | Controle do sistema |
| 1 | Potenciômetro | Entrada analógica |
| 1 | Botão momentâneo | Alternância de modo |
| 1 | LED vermelho | LED principal com PWM |
| 1 | LED verde | Indicador de modo |
| 2 | Resistores de 220 Ω | Limitação de corrente dos LEDs |
| Conforme necessário | Fios de conexão | Montagem |

Os resistores de 220 Ω estão em série com os LEDs para limitar corrente. A corrente real depende também da tensão direta de cada LED; no simulador, os modelos de componentes são simplificados.

## 3. Mapa de pinos e ligações

| Função | Pino Uno | ATmega328P | Direção | Registradores principais |
|---|---|---|---|---|
| Potenciômetro | A0 | PC0 / ADC0 | Entrada analógica | `DDRC`, `PORTC`, `ADMUX`, `ADCSRA` |
| Botão | D2 | PD2 / INT0 | Entrada com pull-up | `DDRD`, `PORTD`, `PIND`, `EICRA`, `EIMSK` |
| LED principal | D3 | PD3 / OC2B | Saída | `DDRD`, `PORTD`, `TCCR2A`, `TCCR2B`, `OCR2B` |
| LED de modo | D8 | PB0 | Saída | `DDRB`, `PORTB` |
| USART TX | D1 | PD1 / TXD0 | Saída serial | `UBRR0x`, `UCSR0x`, `UDR0` |

**Ligações:** potenciômetro `VCC → 5V`, `GND → GND`, `SIG → A0`; botão entre D2 e GND; D3 → resistor 220 Ω → ânodo do LED principal → cátodo ao GND; D8 → resistor 220 Ω → ânodo do LED indicador → cátodo ao GND. O botão usa pull-up **interno**, portanto dispensa resistor de pull-up externo.

No `diagram.json`, o botão utiliza os contatos `1.l` e `2.l`, que pertencem aos dois lados elétricos distintos do botão Wokwi. O repique (*bounce*) permanece habilitado (padrão do componente).

D2 é a atribuição obrigatória do enunciado para INT0; A0, D3 e D8 são escolhas de implementação.

## 4. Como executar no Wokwi

1. Acesse https://wokwi.com/projects/new/arduino-uno .
2. Substitua o conteúdo de `sketch.ino` pelo conteúdo integral do arquivo fornecido neste projeto.
3. Abra o arquivo `diagram.json` do projeto Wokwi e substitua-o pelo conteúdo integral do arquivo correspondente deste pacote.
4. Inicie a simulação no botão **Start Simulation**. O monitor serial foi configurado para exibição automática, com saída USART a **9600 baud**.
5. Observe o LED vermelho. Gire o potenciômetro e confira a variação de brilho.
6. Pressione e solte o botão azul ou use a tecla **B** quando o diagrama estiver em foco. O LED verde deverá acender e o LED vermelho deverá começar a piscar.
7. Mova o potenciômetro durante PISCA e confirme que a frequência e a intensidade dos estados ligado/desligado não mudam.
8. Pressione novamente para retornar ao modo MANUAL e confira que o brilho corresponde à posição atual do potenciômetro.
9. Observe as linhas do monitor serial em intervalos de aproximadamente um segundo.
10. Ao verificar o projeto, salve-o na sua conta Wokwi e registre a URL real do projeto no README abaixo.

**Link do projeto Wokwi:** PENDENTE — preencher somente depois de salvar/publicar o projeto de verdade.

Se houver falhas de compilação ou simulação, registre os erros reais e corrija-os antes de declarar o projeto funcional.

## 5. Estrutura do programa

O `sketch.ino` é separado em rotinas de configuração e atualização:

| Rotina | Responsabilidade |
|---|---|
| `configurarGPIO` | Entradas, saídas e pull-up |
| `configurarTimer1` | Temporização CTC de 1 ms |
| `configurarINT0` | Detecção por borda de descida |
| `configurarADC` | Referência AVcc e ADC0 |
| `configurarTimer2PWM` | PWM em OC2B/D3 |
| `configurarUSART0` | USART0 em 9600 baud, 8N1 |
| `lerTempoMs` | Cópia atômica do contador de 32 bits |
| `atualizarBotao` | Máquina de estados e debounce |
| `atualizarADC` | Início e conclusão de conversões |
| `atualizarPisca` | Alternância dos semiperíodos de 250 ms |
| `aplicarPWM` | PWM intermediário ou níveis fixos extremos |
| `atualizarSaidaLED` | Aplica o valor devido ao modo atual |
| `prepararLinhaSerial` | Gera uma linha por segundo sem `%f` |
| `transmitirUSARTNaoBloqueante` | Escreve um byte apenas quando `UDRE0` permite |

A função `loop()` consulta o tempo atual e chama essas atualizações em sequência; nenhuma contém esperas temporizadas.

## 6. GPIO por registradores

- `DDRx`: bit 0 configura entrada, bit 1 configura saída.
- `PORTx`: em saída, controla nível lógico; em entrada, pode ativar pull-up interno.
- `PINx`: fornece leitura do estado lógico.

O projeto usa `DDRD`/`PORTD` para D2 e D3, `DDRC`/`PORTC` para A0, `DDRB`/`PORTB` para D8 e `PIND` para confirmar fisicamente o estado do botão. As modificações são feitas com máscaras de bits, preservando outros pinos.

## 7. INT0 e debounce

`EICRA` é programado com `ISC01=1` e `ISC00=0`, selecionando **borda de descida**. `EIMSK` habilita `INT0` e `EIFR` limpa a flag pendente antes de rearmar.

A ISR `INT0_vect` faz somente duas ações: desabilita temporariamente INT0 e sinaliza `eventoINT0=1`. O processamento fica no laço principal, em quatro estados:

1. `BOTAO_ARMADO`: aguarda a interrupção.
2. `CONFIRMAR_PRESSAO`: aguarda 30 ms e verifica se D2 permanece em nível baixo.
3. `AGUARDAR_LIBERACAO`: não aceita outro evento enquanto o botão estiver pressionado.
4. `CONFIRMAR_LIBERACAO`: aguarda 30 ms de nível alto contínuo; limpa a flag pendente e reabilita INT0.

A máquina de estados visa impedir múltiplas alternâncias por repique e enquanto o botão permanece pressionado. A eficácia deve ser confirmada na simulação com o repique habilitado.

## 8. Timer1 em modo CTC

O Timer1 utiliza `TCCR1A`, `TCCR1B`, `TCNT1`, `OCR1A` e `TIMSK1`; a interrupção `TIMER1_COMPA_vect` incrementa `tempoMs` a cada comparação.

**Dados:** `F_CPU=16.000.000 Hz`, prescaler `N=64`, frequência da ISR `f=1.000 Hz`.

```text
OCR1A = F_CPU / (N × f) - 1
OCR1A = 16.000.000 / (64 × 1.000) - 1
OCR1A = 249
Ttick = 1 / 1.000 = 1 ms
```

Em `TCCR1B`, `WGM12=1` habilita CTC e `CS11=1`, `CS10=1` selecionam prescaler 64. `TIMSK1` habilita a comparação A via `OCIE1A`.

O contador de 32 bits `tempoMs` é compartilhado com o laço principal e, por isso, é `volatile`. A leitura é protegida com `ATOMIC_BLOCK`, pois o AVR é de 8 bits e uma leitura de 32 bits não é indivisível. A subtração entre valores não assinados preserva o funcionamento mesmo após a volta do contador, para intervalos curtos como os usados aqui.

O Timer1 fornece a base para debounce (30 ms), piscagem (250 ms por semiperíodo), amostragem ADC (10 ms) e comunicação serial (1.000 ms).

## 9. ADC: leitura e conversão

`ADMUX = REFS0` seleciona referência nominal `AVcc` (5 V no ambiente utilizado), resultado ajustado à direita e canal ADC0. `ADCSRA` habilita o ADC (`ADEN`) e seleciona prescaler de 128 (`ADPS2:0=111`).

```text
Clock ADC = 16.000.000 / 128 = 125.000 Hz
Leitura: 0 ... 1023 (10 bits)
```

Uma conversão é solicitada a cada 10 ms, e a conclusão é conferida pelo bit `ADSC`. Não há laço de espera: o resultado é lido apenas quando a conversão terminar. A leitura do registrador `ADC` respeita a ordem dos bytes de resultado necessária ao ATmega328P.

Para **apresentação** da tensão no monitor serial, adota-se a seguinte convenção nominal:

```text
V = ADC × 5,0 / 1023
```

Exemplos: `ADC=0 → 0,00 V`, `512 → 2,50 V`, `780 → 3,81 V`, `1023 → 5,00 V`.

Para evitar depender de suporte a ponto flutuante em `printf` no ambiente AVR, o programa calcula centivolts por aritmética inteira com arredondamento:

```text
centivolts = (ADC × 500 + 511) / 1023
```

Essa fórmula é uma escala de apresentação, não uma alegação de precisão elétrica absoluta do conversor.

## 10. Timer2: PWM do LED principal

O Timer2 foi escolhido para não interferir no Timer1 dedicado ao CTC. A saída OC2B do Timer2 está no pino D3 (PD3).

Configuração: `WGM22:0 = 001` (**Phase Correct PWM**, 8 bits), `COM2B1:0 = 10` para saída não invertida nos valores intermediários, prescaler 64 (`CS22=1`).

```text
fPWM = 16.000.000 / (64 × 510)
fPWM ≈ 490,20 Hz
PWM = ADC >> 2
```

Valores representativos: `ADC=0 → PWM=0`; `512 → 128`; `1023 → 255`.

Os extremos do PWM merecem atenção: `aplicarPWM(0)` desconecta o comparador OC2B e força PD3 em nível baixo; `aplicarPWM(255)` desconecta OC2B e força PD3 em nível alto. Para valores de 1 a 254, a saída volta ao hardware PWM. Isso assegura apagado completo e aceso contínuo durante o modo PISCA, evitando efeitos especiais de extremos da comparação PWM.

### 10.1. Piscagem de 2 Hz

```text
Período = 1/2 Hz = 0,5 s = 500 ms
Tempo ligado = 250 ms
Tempo desligado = 250 ms
```

Ao entrar no modo PISCA, o LED inicia aceso. A função `atualizarPisca` utiliza o contador do Timer1 para alternar os semiperíodos. A saída do LED independe do ADC nesse modo, mas o ADC continua sendo atualizado para o monitor serial e para o retorno ao MANUAL.

## 11. USART0 configurada por registradores (bônus opcional)

Nesta implementação **não se utiliza a biblioteca `Serial`**. Os registradores usados são `UBRR0H`, `UBRR0L`, `UCSR0A`, `UCSR0B`, `UCSR0C` e `UDR0`.

Configuração: modo assíncrono normal, `9600 baud`, `8N1`, somente transmissor habilitado (`TXEN0`).

```text
UBRR = F_CPU / (16 × baud) - 1
UBRR ≈ 16.000.000 / (16 × 9.600) - 1 = 103,17
UBRR adotado = 103
baud efetivo = 16.000.000 / [16 × (103 + 1)] ≈ 9615,38
erro ≈ +0,16%
```

A cada 1.000 ms, `prepararLinhaSerial` monta uma mensagem em memória RAM. `transmitirUSARTNaoBloqueante` verifica `UDRE0` e escreve **no máximo um byte por passagem** no laço principal; não fica esperando até a UART estar pronta. A próxima mensagem só substitui o buffer depois que os bytes anteriores forem encaminhados ao registrador de transmissão.

Formato:

```text
modo=MANUAL adc=512 v=2.50
modo=MANUAL adc=780 v=3.81
modo=PISCA  adc=780 v=3.81
```

São exemplos; os valores reais dependem do potenciômetro. O espaço duplo após `PISCA` decorre do alinhamento do campo `modo` em seis caracteres.

## 12. Concorrência e ausência de bloqueios

As únicas variáveis `volatile` próprias do projeto são `tempoMs` (escrita na ISR do Timer1) e `eventoINT0` (escrita na ISR da INT0). O contador de 32 bits é lido atomicamente. Os periféricos ADC, PWM e USART são atualizados a partir do `loop` sem espera pelo término de conversão, pela UART ou por um intervalo temporal.

Observação: o núcleo do Arduino pode manter inicializações e interrupções próprias, como as do Timer0, mas o programa não utiliza essas funções nem reconfigura o Timer0. A temporização solicitada é garantida pelo Timer1 configurado diretamente.

## 14. Histórico de desenvolvimento

O enunciado exige **histórico de commits feito ao longo do período**, não apenas um commit final, porém não me atentei a esse quesito, pois fiz o projeto em meu Visual Studio e so fui adicionar ao meu github no dia 16/11/2026. Com isso criei os commits no Github com as datas e alterações feitas nos respectivos dias, estão descritos nas descrições de cada commit. Segue os aqui tambem o historico:

### - Arquivo sketch.ino:
1. `Estrutura inicial ATmega328P: Introdução do projeto, iniciando a estrutura do projeto. -> `/11/2026`.`

### - Arquivo README.md:
1. `Adicionando o README: Adicionando um arquivo README com detalhes e instruções do projeto -> `/11/2026`.`

### - Arquivo diagram.json:
1. `Adicionados planos de testes para CPUlator ARMv7: Documentação do plano de testes para CPUlator ARMv7 / DE1-SoC, incluindo preparação, casos funcionais, sequência completa do modo 11, inspeção de sub-rotinas e critérios de aprovação -> `/11/2026`.`

### - Gravação do Vídeo:
1. `Gravação do Vídeo -> `/11/2026`.`

## 16. Declaração de utilização de inteligência artificial

A elaboração inicial do código, da estrutura do circuito `diagram.json`, do plano de testes, do README e dos materiais de apresentação contou com auxílio de inteligência artificial (ChatGPT). O auxílio envolveu propostas de configuração de registradores, organização de funções, cálculos de temporizadores e elaboração de documentação. A inspeção dos arquivos e de regras estáticas não substitui a compilação AVR ou a simulação no Wokwi. O estudante deverá revisar, compilar, executar, testar, corrigir quando necessário e compreender o código antes de apresentá-lo. Esta declaração deve ser atualizada para refletir com precisão o que o estudante efetivamente fizer nas etapas posteriores.

## 17. Referências técnicas

1. MICROCHIP. *ATmega328P Datasheet.* Disponível em: https://www.microchip.com/content/dam/mchp/documents/MCU08/ProductDocuments/DataSheets/Atmel-7810-Automotive-Microcontrollers-ATmega328P_Datasheet.pdf . Acesso em: 23 nov. 2026.
2. ARDUINO. *UNO R3*. Disponível em: https://docs.arduino.cc/hardware/uno-rev3/ . Acesso em: 23 nov. 2026.
3. WOKWI. *Arduino Uno Reference*. Disponível em: https://docs.wokwi.com/parts/wokwi-arduino-uno . Acesso em: 23 nov. 2026.
4. WOKWI. *diagram.json File Format*. Disponível em: https://docs.wokwi.com/diagram-format . Acesso em: 23 nov. 2026.
5. WOKWI. *Pushbutton Reference*. Disponível em: https://docs.wokwi.com/parts/wokwi-pushbutton . Acesso em: 23 nov. 2026.
6. WOKWI. *Potentiometer Reference*. Disponível em: https://docs.wokwi.com/parts/wokwi-potentiometer . Acesso em: 23 nov. 2026.
7. WOKWI. *LED Reference*. Disponível em: https://docs.wokwi.com/parts/wokwi-led . Acesso em: 23 nov. 2026.
8. WOKWI. *Resistor Reference*. Disponível em: https://docs.wokwi.com/parts/wokwi-resistor . Acesso em: 23 nov. 2026.
9. WOKWI. *Serial Monitor*. Disponível em: https://docs.wokwi.com/guides/serial-monitor . Acesso em: 23 nov. 2026.
