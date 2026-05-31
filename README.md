# Practica13_UART_Timers — PWM con Timers y Monitoreo UART

Proyecto STM32CubeIDE para STM32F0 Discovery. Combina tres timers (TIM2, TIM3, TIM14) para generación de PWM y reporta el ciclo de trabajo (`duty`) en tiempo real por USART1 usando `printf`.

## Funcionamiento

- **TIM2 / TIM3 / TIM14**: generan señales PWM con diferentes configuraciones.
- **USART1 + printf**: redirige `stdout` a la UART para enviar valores de `duty` y `TxCounter`.
- `_io_putchar()` reemplaza la función de bajo nivel de la libc para redirigir `printf` a UART.

## Periféricos usados

| Periférico | Función |
|------------|---------|
| TIM2 | PWM / temporización |
| TIM3 | PWM / temporización |
| TIM14 | PWM / temporización |
| USART1 | Monitoreo serie |

## Herramientas

- STM32CubeIDE
- HAL Library (STM32F0xx) — TIM, USART
- Microcontrolador: STM32F051 (Discovery board)
