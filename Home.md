# LOG

## Introducción

Notas y experimentos sobre System Verilog. Para implementar el procesador HADES-V del curso del RISC-V:   
https://community.riscv.org/events/details/risc-v-international-risc-v-academy-presents-community-challenge-with-hades-v/

estamos usando System Verilog... Es el momento de profundizar más sobre ello, sobre todo en su síntesis

# Martes, 24-Marzo-2026

El primer paso es ponerme al día con apio. La última que he utilizado es la `apio, version 0.9.5`. Pero voy a pasar a la última, que es la que tiene las últimas herramientas

Para instalar el nuevo apio primero creamos un entorno virtual

```bash
python -m venv $HOME/venv/apio
```
Entramos en el entorno virtual `source $HOME/venv/apio/bin/activate`

```bash
obijuan@JANEL:~$ source $HOME/venv/apio/bin/activate
(apio) obijuan@JANEL:~$
```

Lo instalamos con el comando `pip install apio`

```bash
(apio) obijuan@JANEL:~$ pip install apio
Collecting apio
  Downloading apio-1.3.0-py3-none-any.whl.metadata (10 kB)
Collecting click==8.2.1 (from apio)
[...]
(apio) obijuan@JANEL:~$ apio --version
Apio CLI version 1.3.0 (generic-pypi-2026-02-25)
(apio) obijuan@JANEL:~$
```

