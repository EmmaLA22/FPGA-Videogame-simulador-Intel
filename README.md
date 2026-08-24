# 🎮 Simulador de Videojuego sobre FPGA — PicoBlaze + Vivado + Processing

Sistema de control para un videojuego desarrollado en colaboración con **Intel**, donde un procesador embebido **PicoBlaze (KCPSM6)** implementado sobre una FPGA interpreta combinaciones de un control físico y transmite comandos de movimiento vía **UART** a una aplicación gráfica en **Processing**, logrando que tres entornos de programación distintos (assembly, VHDL/hardware y Java/Processing) funcionen de forma sincronizada en tiempo real.

**Equipo 4** · Tecnológico de Monterrey, en colaboración con Intel · Feb–Mar 2024

---
```
## 📽️ Demo

> *Agrega aquí un GIF o video del juego funcionando con el control físico*

---
```
## 🧠 ¿Cómo funciona?

El sistema tiene tres capas que se comunican en cadena:

```
Control físico (switches/botones)
        ↓
FPGA — Arty A7-35T
  ├─ Registro de entrada (mux_reg_entrada + registro_puerto_entrada)
  ├─ Microprocesador PicoBlaze (KCPSM6) — decide qué comando enviar
  └─ Módulo UART propio (modulo_uart.vhd) — transmite el comando
        ↓ (UART serial)
Processing (PC)
  └─ Interpreta los caracteres recibidos y mueve al personaje en pantalla
```

1. El jugador presiona combinaciones en un banco de switches/botones (hasta 4 bits → 16 combinaciones posibles)
2. El procesador **PicoBlaze**, programado en assembly (`your_program.psm`), lee el puerto de entrada, filtra el valor con una máscara de bits y decide, mediante una cadena de comparaciones, qué comando enviar
3. Combinaciones simples (ej. solo "A") y combinaciones dobles/triples (ej. "A+W", "A+W+S") están mapeadas a distintas secuencias de caracteres — permitiendo movimientos diagonales o acciones compuestas
4. Cada carácter (`W`, `A`, `S`, `D`) se transmite por el módulo UART propio hacia la PC
5. **Processing**, corriendo en la computadora, recibe los caracteres por el puerto serial y actualiza la posición/estado del personaje en el simulador gráfico en tiempo real

---

## 🛠️ Tech Stack

| Componente | Tecnología |
|---|---|
| FPGA | Digilent Arty A7-35T (Xilinx Artix-7) |
| Microprocesador embebido | PicoBlaze / KCPSM6 |
| Programación del procesador | Assembly PicoBlaze (.psm) |
| Lógica de hardware | VHDL |
| Herramienta de síntesis | Xilinx Vivado 2019.1 |
| Comunicación | UART (módulo propio, transmisión serial) |
| Visualización / juego | Processing |

---

## 📁 Estructura del repositorio

```
├── picoblaze_uart02/                        → Proyecto Vivado principal (control + UART)
│   ├── kcpsm6/your_program.psm              → Programa PicoBlaze: lee combinaciones y transmite comandos
│   └── picoblaze_uart02.srcs/sources_1/new/
│       ├── modulo_uart.vhd                  → Módulo UART propio (TX/RX, FSM de transmisión)
│       ├── picoblaze_uart.vhd               → Integración top-level (PicoBlaze + UART + registros)
│       └── mux_reg_entrada.vhd              → Multiplexor del registro de entrada
├── puerto_s02/                               → Proyecto preparatorio (multipuertos)
│   ├── kcpsm6/your_program.psm              → Programa base: lectura/suma/escritura de puertos
│   └── picoblaze_puertos02.srcs/sources_1/new/
│       ├── multipuertos.vhd                 → Top-level de E/S con switches y LEDs
│       └── puerto_salida_leds.vhd           → Control de salida a LEDs
├── Act. 5.1 Módulo UART -- Eq.4.docx        → Reporte del módulo UART
├── Act. 5.2 Módulo SPI - ADXL 345 -- Eq.4   → Actividad preparatoria con SPI (acelerómetro)
└── Reporte Reto - Eq.4.docx                 → Reporte final del proyecto
```

---

## ⚙️ Mapeo de comandos (PicoBlaze)

El procesador interpreta el valor de 4 bits leído del puerto de entrada y lo traduce a comandos de movimiento/acción enviados por UART:

| Entrada (bin) | Comando(s) enviados | Acción |
|---|---|---|
| `0001` | `S` | Disparo |
| `0010` | `D` | Movimiento derecha |
| `0011` | `D`, `S` | Derecha + disparo |
| `0100` | `W` | Movimiento arriba |
| `0101` | `W`, `S` | Arriba + disparo |
| `0110` | `W`, `D` | Arriba + derecha |
| `0111` | `W`, `D`, `S` | Arriba + derecha + disparo |
| `1000` | `A` | Movimiento izquierda |
| `1001` | `A`, `S` | Izquierda + disparo |
| `1100` | `A`, `W` | Izquierda + arriba |
| `1101` | `A`, `W`, `S` | Izquierda + arriba + disparo |

---

## 🔧 Módulo UART — detalle técnico

El módulo UART fue diseñado desde cero (`modulo_uart.vhd`), integrando:
- Generador de baud rate (`baud_rate_clock`)
- Transmisor serial (`uart_tx6`) con máquina de estados propia de 2 estados (espera de dato → escritura)
- Receptor serial (`uart_rx6`) con buffer de datos
- Mapeo de puertos I/O hacia PicoBlaze mediante constantes de puerto (`0x11` a `0x15`) para lectura de estado TX/RX y escritura/lectura de datos

```vhdl
constant LEE_TX_LISTO    : std_logic_vector(7 downto 0) := X"11";
constant ESCRIBE_DATO_TX : std_logic_vector(7 downto 0) := X"12";
constant LEE_DATO_RX     : std_logic_vector(7 downto 0) := X"13";
```

---

## 🚀 Cómo ejecutar

### Requisitos
- Xilinx Vivado 2019.1 o compatible
- FPGA Digilent Arty A7-35T (o adaptar el archivo `.xdc` a otra placa)
- Processing (IDE) instalado en la PC
- Cable USB-UART para la comunicación serial

### Pasos
1. Abre `picoblaze_uart02.xpr` en Vivado
2. Genera el bitstream y prográmalo en la FPGA
3. Conecta la FPGA a la PC vía el puerto serial (USB-UART)
4. Ejecuta el sketch de Processing configurado para leer el mismo puerto serial y baud rate
5. Usa el banco de switches/botones para controlar el personaje en pantalla

---

## 📚 Lo que aprendí

- Programación en **assembly PicoBlaze** para lógica de control embebida
- Diseño de un **módulo UART completo desde cero** en VHDL, incluyendo máquinas de estado para TX
- Integración de múltiples componentes VHDL (multiplexores, registros, microprocesador embebido) en un diseño top-level cohesivo
- Comunicación serial entre hardware (FPGA) y software de escritorio (Processing) en tiempo real
- Trabajo en equipo bajo modalidad remota y plazos ajustados, liderando la coordinación técnica del proyecto
- Como preparación, también trabajamos con protocolos **SPI** (lectura de un acelerómetro ADXL345) para reforzar fundamentos de comunicación serial antes de este proyecto

---

## 👨‍💻 Autores

**Emmanuel Lechuga Arreola** (Líder de equipo) — [LinkedIn](https://www.linkedin.com/in/emmanuel-lechuga-arreola-7189892bb/) · [GitHub](https://github.com/EmmaLA22)
**Equipo 4** — Tecnológico de Monterrey

Proyecto desarrollado en colaboración con **Intel**.
