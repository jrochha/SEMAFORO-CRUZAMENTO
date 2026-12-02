# Semáforo de Cruzamento com Arduino

Simulação de um cruzamento com dois semáforos de carros que alternam a passagem entre as duas vias, com fases de verde, amarelo e vermelho.

Foi um dos meus primeiros projetos de robótica educacional (2022), usado para ensinar saídas digitais, sequência de estados e temporização com `delay()`.

## Como funciona

O programa percorre um ciclo de fases de 2 segundos cada. Em cada fase, acende e apaga LEDs para que as duas vias nunca fiquem verdes ao mesmo tempo. Depois da última fase, todos os LEDs apagam e o ciclo recomeça.

## Ligações

| Pino | LED |
| --- | --- |
| D5, D6, D7 | Semáforo 1: vermelho, amarelo, verde |
| D8, D9, D10 | Semáforo 2: vermelho, amarelo, verde |
| D2, D3, D4 | LEDs vermelhos auxiliares |
| D11, D12, D13 | LEDs verdes auxiliares |

Cada LED com resistor de 220 Ω a 330 Ω. Placa: Arduino Uno. Não usa bibliotecas.

## Ideias para evoluir

- Trocar `delay()` por `millis()`, para que o Arduino possa ler um botão de pedestre durante o ciclo.
- Organizar as fases numa tabela (vetor) em vez de repetir `digitalWrite` em cada etapa.

## Autor

Thiago José da Rocha · [LinkedIn](https://www.linkedin.com/in/thiago-rocha-14a917125)
