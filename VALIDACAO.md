# Validação — Trabalho C2

## Estado da verificação

Este material distingue **conferência técnica de arquivos e cálculos** de **testes que dependem da compilação AVR e da simulação no Wokwi**. Os cenários abaixo ainda não foram executados neste ambiente. Não registrar sucesso até obter evidência.

## Verificações automatizadas realizadas nesta elaboração

Os seguintes procedimentos **foram executados efetivamente fora do Wokwi**:

- **Inspeção estática com Python — aprovada:** `diagram.json` foi interpretado como JSON válido; foram conferidos 7 componentes, 11 conexões, identificadores únicos, pinos documentados de cada componente, conexões essenciais, presença dos registradores requisitados, ausência de chamadas proibidas no código após remoção dos comentários e consistência das fórmulas.
- **Compilação de sintaxe em C++ de computador — aprovada:** `g++ -std=c++11 -Wall -Wextra -Werror` compilou o arquivo `sketch.ino` com *cabeçalhos AVR simulados*. Esse resultado testa sintaxe e lógica genérica, **não equivale a compilação por `avr-g++` nem prova compatibilidade do binário com o ATmega328P**.
- **Teste de lógica com registradores simulados — aprovado:** verificações automatizadas confirmaram, nesse modelo de software, a mudança de brilho para ADC 0/512/1023, a alternância entre modos, a ausência de nova alternância com o botão mantido pressionado, transições de semiperíodo e a montagem de mensagens de exemplo como `modo=PISCA  adc=1023 v=5.00` e `modo=MANUAL adc=780 v=3.81`. Esse *mock* **não reproduz o periférico AVR, o repique físico nem o motor de simulação do Wokwi**.

**Continuam pendentes:** compilação AVR verdadeira, validação específica de registradores em execução, funcionamento visual e elétrico no Wokwi, medições temporais no simulador, teste do repique simulado e criação de links públicos.

## Plano de testes funcionais

| ID | Objetivo / procedimento | Resultado esperado | Observado | Situação |
|---|---|---|---|---|
| T01 | Iniciar o Wokwi e observar os LEDs | Modo MANUAL; LED de modo apagado; principal acompanha ADC | Pendente | Não executado |
| T02 | Potenciômetro em 0 | ADC próximo de 0; LED principal apagado; 0,00 V | Pendente | Não executado |
| T03 | Potenciômetro em ~512 | ADC ~512; PWM ~128; monitor ~2,50 V | Pendente | Não executado |
| T04 | Potenciômetro em 1023 | LED principal em máximo contínuo; monitor 5,00 V | Pendente | Não executado |
| T05 | Pressionar e soltar o botão, duas vezes | MANUAL → PISCA → MANUAL e LED de modo compatível | Pendente | Não executado |
| T06 | Pressionar com repique habilitado e manter apertado | Uma única alternância; sem novas alternâncias durante a pressão | Pendente | Não executado |
| T07 | No modo PISCA, observar 10 períodos | Ciclos ~500 ms; ligados e desligados ~250 ms | Pendente | Não executado |
| T08 | Alterar o potenciômetro durante PISCA e voltar ao MANUAL | PISCA independente; MANUAL recupera a posição atual | Pendente | Não executado |
| T09 | Manter a simulação por no mínimo 10 s e observar serial | Uma linha/segundo: modo, ADC, v com duas casas | Pendente | Não executado |
| T10 | Executar continuamente e alternar modos repetidamente | Sistema permanece responsivo, sem bloqueios | Pendente | Não executado |
| T11 | Compilar no Wokwi sem alterações | Compilação AVR sem erros | Pendente | Não executado |
| T12 | Confirmar transmissão pela USART sem `Serial.begin` | Monitor mostra caracteres corretos em 9600 baud | Pendente | Não executado |

### Como verificar temporalmente

O olho humano não é um instrumento preciso para certificar 250 ms. Para medir de maneira mais rigorosa, use um analisador lógico temporário do Wokwi ligado ao D3 e compare as bordas de início/fim dos semiperíodos no modo PISCA. Se utilizar o instrumento, documente que foi acrescentado **somente ao cenário de teste**. A saída de PWM do modo MANUAL deve apresentar frequência nominal aproximada de 490,2 Hz (período ~2,04 ms).

### Como testar debounce

O `wokwi-pushbutton` simula repique por padrão. Não habilite a propriedade `bounce: "0"`. Faça cliques curtos acima de ~30 ms, mantenha o botão pressionado, libere, aguarde pelo menos 30 ms e pressione novamente. Repita também acionamentos sucessivos. Teste a condição de início com botão segurado, se relevante.

## Verificações matemáticas independentes

- Timer1: `16.000.000 / (64 × (249+1)) = 1.000 interrupções/s` → 1 ms por tick.
- PWM Phase Correct de 8 bits: `16.000.000 / (64 × 510) ≈ 490,196 Hz`.
- Piscagem: `1 / 2 Hz = 500 ms` por ciclo; `250 + 250 = 500 ms`.
- USART: `16.000.000 / (16 × (103+1)) ≈ 9.615,385 baud`; erro frente a 9.600 baud de ~0,160%.
- ADC nominal: 512 gera `512 × 5/1023 ≈ 2,50244 V` → 2,50 V; 780 gera `≈ 3,81232 V` → 3,81 V.

## Revisão da rubric do professor

| Critério | Pontos | Evidência planejada | Status real |
|---|---:|---|---|
| GPIO por registradores | 1,5 | `configurarGPIO`, `PIND`, `PORTB`, `PORTD` | Código produzido; simulação pendente |
| INT0 e debounce | 2,0 | `configurarINT0`, `ISR(INT0_vect)`, `atualizarBotao` | Código produzido; teste pendente |
| Timer1 CTC | 2,0 | `configurarTimer1`, `ISR(TIMER1_COMPA_vect)` e cálculo no README | Código produzido; teste pendente |
| ADC e PWM | 2,0 | `configurarADC`, `atualizarADC`, `configurarTimer2PWM`, `aplicarPWM` | Código produzido; teste pendente |
| Organização | 1,5 | `setup`, `loop`, funções, `volatile`, `ATOMIC_BLOCK`; sem `delay` | Revisão estática; compilação pendente |
| README e vídeo | 1,0 | README gerado; vídeo gravado e link ainda necessários | Parcial |
| USART registradores (extra) | até 0,5 | `configurarUSART0`, `transmitirUSARTNaoBloqueante` | Código produzido; teste pendente |

A concessão de pontos é decisão exclusiva do professor. A soma da pontuação final é limitada a 10.

## Evidências recomendadas após execução

1. Captura do Wokwi com circuito e modo MANUAL ativo.
2. Captura da saída serial no mínimo e no meio do potenciômetro.
3. Captura do modo PISCA com LED de modo aceso.
4. Amostra de saída do analisador lógico, caso tenha sido utilizado para verificar os 250 ms.
5. Registro da compilação realizada, incluindo eventuais correções.
6. Links reais do Wokwi, GitHub e vídeo quando forem publicados.

**Não inclua capturas ou resultados que não tenham sido efetivamente obtidos.**
