# Fetch–Decode–Execute Cycle Simulator

**English** | [Русский](README.ru.md)

Interactive step-by-step model of how a processor handles instructions — for the course *Introduction to Digital Technology*.

**Live demo:** https://pavelbui.github.io/FetchDecodeExecuteCycle/

## Features
- **CISC** accumulator processor (von Neumann): PC, MAR, MBR/MDR, CIR, ACC, SR, ALU, RAM and the address / data / control buses.
- **RISC (MIPS)** 5-stage processor (IF → ID → EX → MEM → WB), in single-instruction or **pipelined** mode with data-hazard stalls, branch flushes and a pipeline diagram.
- Build a program (up to 6 instructions) from a fixed instruction set, edit the data in memory, and step forward/back through the cycle.
- Animated highlighting of the active blocks and of the values moving along the wires; a bus monitor shows what travels between CPU and memory.
- English / Russian interface; numbers in DEC / HEX / BIN.

## Run locally
Open `index.html` in any modern browser — no installation or internet connection needed.

Keys: `→` step, `←` back, `Space` play/pause, `Home` reset.
