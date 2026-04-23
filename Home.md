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

Lo instalamos con el comando `pip install apio`. La última versión es la `1.3.0`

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

Entramos en el directorio `Develop/apio-test` y bajamos el ejemplo `alhambra-ii/ledon`:

```bash
(apio) obijuan@JANEL:~$ cd Develop/apio-test/
(apio) obijuan@JANEL:~/Develop/apio-test$ mkdir ledon
(apio) obijuan@JANEL:~/Develop/apio-test$ cd ledon/
(apio) obijuan@JANEL:~/Develop/apio-test/ledon$ apio examples fetch alhambra-ii/ledon
Copying alhambra-ii/ledon example files.
Example 'alhambra-ii/ledon' fetched successfully.
(apio) obijuan@JANEL:~/Develop/apio-test/ledon$ ls
apio.ini  ledon_tb.gtkw  ledon_tb.v  ledon.v  pinout.pcf
(apio) obijuan@JANEL:~/Develop/apio-test/ledon$ 
```

Simamos directamente con `apio sim`, y cargamos en la Alhambra II con `apio upload`

```bash
(apio) obijuan@JANEL:~/Develop/apio-test/ledon$ apio upload
Using env default (alhambra-ii)
Setting shell vars.
Scanning for a USB device:
- FILTER [VID=0403, PID=6010, REGEX="^Alhambra II.*"]
- DEVICE [0403:6010] [1:9] [AlhambraBits] [Alhambra II v1.0A - B09-174] []
------------------------------------------------------------------------------------------
yosys -p "synth_ice40 -top leds -json _build/default/hardware.json" -q -DSYNTHESIZE ledon.v
nextpnr-ice40 --hx8k --package tq144:4k --json _build/default/hardware.json --asc _build/default/hardware.asc --report _build/default/hardware.pnr --pcf pinout.pcf -q
icepack _build/default/hardware.asc _build/default/hardware.bin
openFPGALoader --verify -b ice40_generic --vid 0403 --pid 6010 --busdev-num 1:9 _build/default/hardware.bin
empty
Cable VID overridden
Cable PID overridden
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file DONE
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 00030000
Erasing: [==================================================] 100.00%

Done
Writing: [===============                                   ] 29.75%
Writing: [==================================================] 100.00%

Done
Verifying write (May take time)
Reading: [==================================================] 100.00%

Done
Reset and Wait for CDONE:
Done
============================== [SUCCESS] Took 2.80 seconds ===============================
(apio) obijuan@JANEL:~/Develop/apio-test/ledon$
```

Listo... ya está todo controlado!

# Miércoles, 25-Marzo-2026

Voy a empezar por la simulación de un hola mundo en system verilog

Este es el hola mundo en system verilog:

* **Fichero**: ledon.sv
```systemverilog
//-- Modulo ledon.sv
//-- Encender el LED0

module ledon(
    output logic led0
);

assign led0 = 1;

endmodule
```

Es similar al verilog, pero en vez del tipo wire, se usa el tipo `logic`

Este es el banco de pruebas:

* **Fichero**: ledon_tb.sv
```systemverilog
`timescale 1ms / 1us  // Unidad de tiempo: 1ms, Precisión: 1us
//-- ledon: Ejemplo hola mundo
//-- Encender el LED0
module ledon_tb;

    //-- Señal de conexion
    logic led;

    //-- Instanciar modulo
    ledon UUT (
        .led0(led)
    );

    //-- Proceso de simulacion
    initial begin
        //-- Generacion del volcado de ondas
        $dumpfile("ledon_sim.vcd");
        $dumpvars(0, ledon_tb);

        //-- Indicar comienzo simmulacion
        $display("Inicio: %t", $time);

        //-- Esperar 1 unidad de tiempo
        #1ms

        //-- Indicar fin simulacion
        $display("Fin: %t", $time);
        $display("Valor del LED: %b", led);
        $finish();
    end

endmodule
```

El banco de pruebas es similar al de verilog normal. Lo único es que la señal conectada es de tipo `logic` en vez de `wire`

Para simularlo he creado el script `sim.sh`:

```bash
#!/usr/bin/env bash

iverilog -g2012 -o ledon ledon.sv ledon_tb.sv
vvp ledon
```

Para visualizar se usa el script `show.sh`:

```bash
#!/usr/bin/env bash

gtkwave --rcvar "splash_disable on" ledon_sim.vcd ledon_sim.gtw
```

Este es el resultado de la simulación:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-03-25-img01-gtkwave.png)  

Nos fijamos que las señales salen de tipo `wire`. Es decir, de verilog. Si bien icarus verilog puede simular system verilog, en el .vcd no se generan señales de tipo `logic`

Este es el fichero `ledon_sim.vcd`:

```
$date
        Wed Mar 25 13:01:11 2026
$end
$version
        Icarus Verilog
$end
$timescale
        1us
$end
$scope module ledon_tb $end
$var wire 1 ! led $end
$scope module UUT $end
$var wire 1 ! led0 $end
$upscope $end
$upscope $end
$enddefinitions $end
$comment Show the parameter values. $end
$dumpall
$end
#0
$dumpvars
1!
$end
#1000
```

No es un impedimento muy gordo, pero sé que el gtkwave sí que puede procesar señales de system verilog porque las veo en el curso de HADES-V. Claro, que el simulador que se utiliza es **verilator**

Así que la siguiente misión es poner en marcha verilator y conseguir simuladorlo para ver la señal `logic`

Para simularlo ejecutamos este comando:

```bash
verilator --binary  --trace ledon_tb.sv ledon.sv
```

Y la simulación se ejecuta así:

```bash
./obj_dir/Vledon_tb
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon$ ./obj_dir/Vledon_tb 
Inicio:                    0
Fin:                 1000
Valor del LED: 1
- ledon_tb.sv:29: Verilog $finish
obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon$
```

Se genera el fichero .vcd. Así se ve en el GTKWAVE:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-03-25-img02-gtkwave-verilator.png)  

Sigue sin verse el tipo logic... sin embargo desde HADES sí que se ve... tengo que investigarlo, porque debe ser que hay que añadir algún parámetro...

Bueno, parece que medio he dado con la tecla. Hay que usar el volcado .fst:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-03-25-img03-gtkwave-verilator.png)  

Si nos metemos dentro de UUT, sigue saliendo wire... pero algo es algo

# Jueves, 25-Marzo-2026

Voy probar este hola mundo verilog dentro del proyecto HADES, a ver si consigo simular, y ver qué sale
OK... Las entradas y las salidas de los módulos las pone siempre como wire... puedo vivir con eso

# Viernes, 3-Abril-2026

El ejemplo del LED ya está listo. Recopilo las instrucciones aquí:

* Las simulaciones las hacemos con scripts shells, mientras que la síntesis es con apio

1. Entramos en el entorno virtual ```source $HOME/venv/apio/bin/activate```

```bash
obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon$ source $HOME/venv/apio/bin/activate
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon$
```

2. Simulamos con ```./sim.sh```
```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon$ ./sim.sh 
make: Entering directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon/obj_dir'
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated.o /usr/share/verilator/include/verilated.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated_fst_c.o /usr/share/verilator/include/verilated_fst_c.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated_timing.o /usr/share/verilator/include/verilated_timing.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated_threads.o /usr/share/verilator/include/verilated_threads.cpp
/usr/bin/python3 /usr/share/verilator/bin/verilator_includer -DVL_INCLUDE_OPT=include Vledon_tb.cpp Vledon_tb___024root__DepSet_h40fc982c__0.cpp Vledon_tb___024root__DepSet_h534104c2__0.cpp Vledon_tb__main.cpp Vledon_tb__Trace__0.cpp Vledon_tb___024root__Slow.cpp Vledon_tb___024root__DepSet_h534104c2__0__Slow.cpp Vledon_tb__Syms.cpp Vledon_tb__Trace__0__Slow.cpp Vledon_tb__TraceDecls__0__Slow.cpp > Vledon_tb__ALL.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o Vledon_tb__ALL.o Vledon_tb__ALL.cpp
echo "" > Vledon_tb__ALL.verilator_deplist.tmp
Archive ar -rcs Vledon_tb__ALL.a Vledon_tb__ALL.o
g++     verilated.o verilated_fst_c.o verilated_timing.o verilated_threads.o Vledon_tb__ALL.a   -lz  -pthread -lpthread -latomic   -o Vledon_tb
rm Vledon_tb__ALL.verilator_deplist.tmp
make: Leaving directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon/obj_dir'
Inicio:                    0
Fin:           1000000000
Valor del LED: 1
- ledon_tb.sv:29: Verilog $finish
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon$
```

3. Se muestra la simulación con ```./show.sh```

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon$ ./show.sh 

GTKWave Analyzer v3.3.116 (w)1999-2023 BSI

RCVAR   | 'splash_disable on' FOUND
FSTLOAD | Processing 2 facs.
FSTLOAD | Built 1 signal and 1 alias.
FSTLOAD | Building facility hierarchy tree.
FSTLOAD | Sorting facility hierarchy tree.
```

4. Limpiamos con ```./clean.sh```

5. Se sintetiza y carga en la placa con: ```apio upload```

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon$ apio upload
Using env default (alhambra-ii)
Setting shell vars.
Scanning for a USB device:
- FILTER [VID=0403, PID=6010, REGEX="^Alhambra II.*"]
- DEVICE [0403:6010] [1:6] [AlhambraBits] [Alhambra II v1.0A - B09-174] []
------------------------------------------------------------------------------------------------------------
openFPGALoader --verify -b ice40_generic --vid 0403 --pid 6010 --busdev-num 1:6 _build/default/hardware.bin
empty
Cable VID overridden
Cable PID overridden
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file DONE
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 00030000
Erasing: [==================================================] 100.00%

Done
Writing: [=================                                 ] 33.54%
Writing: [==================================================] 100.00%

Done
Verifying write (May take time)
Reading: [==================================================] 100.00%

Done
Reset and Wait for CDONE:
Done
======================================= [SUCCESS] Took 2.40 seconds ========================================
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/01-ledon$
```

Lo siguiente que voy a probar es la memoria ROM de JADES-V, primero sin el wishbone y luego con él... aunque a lo mejor empiezo primero haciendo un LED como periférico wishbone... voy a ver el código y luego veremos...

Sí, voy a empezar por los periféricos. Primero por los LEDs. La placa basys3 tiene 16 LEDs. En la alhambra tenemos también 16, contando con los de la placa AP-LED8. Así que la idea es adaptar este periférico a la alhambra, primero sin wishbone

# Domingo, 5-Abril-2026

Ahora vamos a encender LEDs utilizando un registro

* **Fichero**: leds_port.sv

```systemverilog
//-- Modulo leds_port.sv
//-- Puerto de salida de 8 leds

module leds_port(
    input logic clk,
    input logic rst,

    input logic [7:0] data_in,
    input logic wen,

    output logic [7:0] led
);

    //-- Registro para almacenar el valor de los leds
    always_ff @(posedge clk) begin
        if (rst) begin
            led <= 8'b0;
        end else if (wen) begin
            led <= data_in;
        end
    end

endmodule
```

Este es el **top** para probar el registro. Simplemente se coloca un valor a la entrada, para que se capture y se muestre en los LEDs

```systemverilog
module top(
    input logic CLK,
    input logic SW1,

    output logic LED7,
    output logic LED6,
    output logic LED5,
    output logic LED4,
    output logic LED3,
    output logic LED2,
    output logic LED1,
    output logic LED0
);

logic [7:0] led;

assign {LED7, LED6, LED5, LED4, 
        LED3, LED2, LED1, LED0} = led[7:0];

leds_port u1(
    .clk(CLK),
    .rst(SW1),

    .data_in(8'b10101010),
    .wen(1'b1),

    .led(led)
);


endmodule
```

Se sintetiza y se carga con `apio upload`

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/02-leds-port$ apio upload
Using env default (alhambra-ii)
Setting shell vars.
Scanning for a USB device:
- FILTER [VID=0403, PID=6010, REGEX="^Alhambra II.*"]
- DEVICE [0403:6010] [1:12] [AlhambraBits] [Alhambra II v1.0A - B09-174] []
--------------------------------------------------------------------------------
yosys -p "synth_ice40 -top top -json _build/default/hardware.json" -q -DSYNTHESIZE leds_port.sv top.sv
nextpnr-ice40 --hx8k --package tq144:4k --json _build/default/hardware.json --asc _build/default/hardware.asc --report _build/default/hardware.pnr --pcf pinout.pcf -q
icepack _build/default/hardware.asc _build/default/hardware.bin
openFPGALoader --verify -b ice40_generic --vid 0403 --pid 6010 --busdev-num 1:12 _build/default/hardware.bin
empty
Cable VID overridden
Cable PID overridden
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file DONE
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 00030000
Erasing: [==================================================] 100.00%

Done
Writing: [================                                  ] 31.83%
Writing: [==================================================] 100.00%

Done
Verifying write (May take time)
Reading: [==================================================] 100.00%

Done
Reset and Wait for CDONE:
Done
========================= [SUCCESS] Took 2.71 seconds ==========================
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/02-leds-port$
```

En los LEDs verdes vemos la secuencia alternada de LEDs: `01010101`

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-05-img01-alhambra-ii.png)  

Para la simulacińo se utiliza este test-bench:

* **Fichero**: leds_port_tb.sv
```systemverilog
module TB;

//-- Parametros del reloj
localparam real SYS_CLK_FREQ_MHZ = 12;
localparam real SYS_CLK_PERIOD_PS = (1 / SYS_CLK_FREQ_MHZ)*1000*1000;
localparam int  SIM_CLK_PERIOD = int'(SYS_CLK_PERIOD_PS);

//-- Proceso de reloj
logic clk;
initial begin
    clk = 1;
    forever begin
        #(SIM_CLK_PERIOD / 2);
        clk = ~clk;
    end
end

//-- Proceso de reset
logic rst;
initial begin
    rst = 1;
    @(posedge clk);
    #(SIM_CLK_PERIOD/8);
    rst = 0;
end

logic [7:0] data;
logic [7:0] led;
logic wen;

//-- Instanciar el modulo a probar
leds_port UUT(
    .clk(clk),
    .rst(rst),

    .data_in(data),
    .wen(wen),

    .led(led)
);




//-- Proceso de simulacion
initial begin
    //-- Generacion del volcado de ondas
    $dumpfile("sim.fst");
    $dumpvars;

    //-- Indicar comienzo simmulacion
    $display("Inicio: %t", $time);

    //-- Esperar 2 ciclos de reloj
    @(negedge clk);
    @(negedge clk);

    data = 8'h1;
    wen = 1;
    @(negedge clk);

    data = 8'hAA;
    @(negedge clk);

    data = 8'h55;
    @(negedge clk);



    @(posedge clk);
    @(posedge clk);
    @(posedge clk);

    //-- Indicar fin simulacion
    $display("Fin: %t", $time);
    $display("Valor de los LEDs: %b", led);
    $finish();
end

endmodule
```

La simulación se realiza con el comando `./sim.sh && ./show.sh`

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/02-leds-port$ ./sim.sh && ./show.sh 
make: Entering directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/02-leds-port/obj_dir'
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated.o /usr/share/verilator/include/verilated.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated_fst_c.o /usr/share/verilator/include/verilated_fst_c.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated_timing.o /usr/share/verilator/include/verilated_timing.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated_threads.o /usr/share/verilator/include/verilated_threads.cpp
/usr/bin/python3 /usr/share/verilator/bin/verilator_includer -DVL_INCLUDE_OPT=include VTB.cpp VTB___024root__DepSet_hcffdaf63__0.cpp VTB___024root__DepSet_h6ccf83aa__0.cpp VTB__main.cpp VTB__Trace__0.cpp VTB___024root__Slow.cpp VTB___024root__DepSet_h6ccf83aa__0__Slow.cpp VTB__Syms.cpp VTB__Trace__0__Slow.cpp VTB__TraceDecls__0__Slow.cpp > VTB__ALL.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o VTB__ALL.o VTB__ALL.cpp
echo "" > VTB__ALL.verilator_deplist.tmp
Archive ar -rcs VTB__ALL.a VTB__ALL.o
g++     verilated.o verilated_fst_c.o verilated_timing.o verilated_threads.o VTB__ALL.a   -lz  -pthread -lpthread -latomic   -o VTB
rm VTB__ALL.verilator_deplist.tmp
make: Leaving directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/02-leds-port/obj_dir'
Inicio:                    0
Fin:               583324
Valor de los LEDs: 01010101
- leds_port_tb.sv:77: Verilog $finish

GTKWave Analyzer v3.3.116 (w)1999-2023 BSI

RCVAR   | 'splash_disable on' FOUND
FSTLOAD | Processing 13 facs.
FSTLOAD | Built 8 signals and 5 aliases.
FSTLOAD | Building facility hierarchy tree.
FSTLOAD | Sorting facility hierarchy tree.
```
Esta es lo que se muestra en el gtkwave:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-05-img02-sim.png)  

# Lunes, 6-Abril-2026

Lo siguiente es probar cómo se comporta yosys con system verilog. Quiero probar los interfaces. No tengo claro si la sintesis funciona con ellos o no. Voy a hacer un hola mundo lo más sencillo posible

Primero vamos a hacer que el ejemplo hola mundo funcione perfectamente en simulación, para asegurarme que la sintaxis es correcta. Luego, lo pasamos por yosys a ver qué pasa

## 03-simple-bus

Comenzamos con este ejemplo de simulación de un bus MUY SIMPLE, en el que hay un MASTER y un ESCLAVO. Primero vamos a verlo SOLO EN SIMULACION, y comprobar si podemos ver las señales bien desde el gtkwave

Este es el interfaz: sólo hay dos cables: una para datos: 32-bits. Y otro para validar estos datos. Lo que cambia entre un master y un esclavo es la dirección. El máster usa esta interfaz, pero todas las señales son de salida. El esclavo también usa estas señales, pero son entradas

Este ejemplo hola mundo lo he generado con IA (Gemini) porque todavía no se suficiente system verilog

La intefaz se define así:

* **Fichero**: interfaz.sv

```systemverilog
interface simple_bus;
    logic [31:0] data;
    logic        valid;

    // El Maestro ENVÍA datos y señal de validez
    modport master (output data, valid);

    // El Esclavo RECIBE datos y señal de validez
    modport slave  (input  data, valid);
endinterface
```

Creamos dos módulos, uno que es el maestro y otro el esclavo, dentro del mismo fichero

* **Fichero**: simple_bus.sv

```systemverilog
// Módulo Maestro: Pone un valor en el bus
module master_mod (simple_bus.master bus_if);
    initial begin
        #10;
        bus_if.data  = 32'hDEADBEEF;
        bus_if.valid = 1'b1;
    end
endmodule

// Módulo Esclavo: Solo mira lo que llega
module slave_mod (simple_bus.slave bus_if);
    always_comb begin
        if (bus_if.valid)
            $display("Esclavo recibió: %h", bus_if.data);
    end
endmodule
```
Lo interesante es que NO hay que especificar qué pines son de salida y cuáles de entrada. Simplemente se define el puerto bus_if y se indica si es el master o el esclavo. Y listo!

El banco de trabajo instancia estos dos módulos a través de la interfaz definida. Esta interfaz se **instancia** como un elemento de tipo **simple_bus**:

* **Fichero**: simple_bus_tb.sv

```systemverilog
module TB;
    // 1. Instanciamos la interfaz "física"
    simple_bus mi_bus();

    // 2. Conectamos Maestro y Esclavo al mismo bus
    master_mod u_maestro (.bus_if(mi_bus));
    slave_mod  u_esclavo (.bus_if(mi_bus));

    initial begin
        $dumpfile("sim.fst");
        $dumpvars;
        #20 $finish;
    end
endmodule
```

Lo simulamos con `./sim.sh`:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/03-ledon-interface$ ./sim.sh 
make: Entering directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/03-simple-bus/obj_dir'
[...]
[...]
make: Leaving directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/03-simple-bus/obj_dir'
Esclavo recibió: deadbeef
Esclavo recibió: deadbeef
- simple_bus_tb.sv:12: Verilog $finish
Esclavo recibió: deadbeef
Esclavo recibió: deadbeef
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/03-ledon-interface$ 
```

Lo visualizamos con `./show.sh`

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-06-img01-sim.png)  

Vemos el TestBench con sus 3 elementos instanciados: La interfaz **mi_bus**, el maestro y el esclavo. Dentro de cada bloque (maestro y esclavo) también vemos que tiene su propio interfaz **bus_if**

También vemos la información que se transmite por ese bus. Inicialmente está a 0 y luego pasa a tener los valores dados

Comprobamos que se trata de un ejemplo que funciona, que es sintácticamente correcto

## 04-simple-bus2

Ahora modificamos este ejemplo para que sea sintetizable. El maestro asigna valores constantes, y el esclavo captura el valor recibido por el bus y lo muestra en los LEDs. La interfaz la modificamos para trabajar con un bus de datos de 8 bits, en vez de 32

* **Fichero**: interface.sv

```systemaverilog
interface simple_bus;
    logic [7:0] data;
    logic       valid;

    // El Maestro ENVÍA datos y señal de validez
    modport master (
        output data, 
        output valid);

    // El Esclavo RECIBE datos y señal de validez
    modport slave  (
        input data, 
        input valid);
endinterface
```

* **Fichero**: simple_bus.sv

```systemverilog
// Módulo Maestro: Pone un valor en el bus
module master_mod (
    simple_bus.master bus_if
);
    assign bus_if.data = 8'hF1;
    assign bus_if.valid = 1'b1;
endmodule

// Módulo Esclavo: Saca lo que llega por los LEDs
module slave_mod (
    input logic clk,
    simple_bus.slave bus_if,
    output logic [7:0] led

);
    always_ff @( posedge clk ) begin 
        if (bus_if.valid)
            led <= bus_if.data;
    end
        
endmodule
```

Y este es el **top**:

* **Fichero**: top.sv

```systemverilog
module top(
    input logic CLK,
    input logic SW1,

    output logic LED7,
    output logic LED6,
    output logic LED5,
    output logic LED4,
    output logic LED3,
    output logic LED2,
    output logic LED1,
    output logic LED0
);

logic [7:0] led;


//-- Instanciar el interfaz
simple_bus mi_bus();

//-- Mostrar en los LEDs
assign {LED7, LED6, LED5, LED4, 
        LED3, LED2, LED1, LED0} = led[7:0];

//-- Interconectar el maestro y el esclavo a través del bus
master_mod u_maestro (
    .bus_if(mi_bus)
);

logic [7:0] led;
slave_mod  u_esclavo (
    .clk(CLK),
    .bus_if(mi_bus),
    .led(led)
);

endmodule
```

Lo simulamos, y funciona bien. El valor 0xF1 se manda a los LEDs:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-06-img02-sim.png)  


# Martes, 7-Abril-2026

Sigo con el ejemplo 04-simple-bus2. Cuando lo sintetizamos, efectivamente en los LEDs se muestra el valor 0xF1, PERO aparecen unos warnings inquietantes... como si realmente no estuviese funcionando las interfaces de system verilog

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/04-simple-bus2$ apio build
Using env default (alhambra-ii)
Setting shell vars.
---------------------------------------------------------------------------------------------------------------------
yosys -p "synth_ice40 -top top -json _build/default/hardware.json" -q -DSYNTHESIZE interface.sv simple_bus.sv top.sv
simple_bus.sv:19: Warning: Identifier `\bus_if.valid' is implicitly declared.
simple_bus.sv:20: Warning: Identifier `\bus_if.data' is implicitly declared.
Warning: Could not find interface instance for `mi_bus' in `top'
nextpnr-ice40 --hx8k --package tq144:4k --json _build/default/hardware.json --asc _build/default/hardware.asc --report _build/default/hardware.pnr --pcf pinout.pcf -q
icepack _build/default/hardware.asc _build/default/hardware.bin
============================================ [SUCCESS] Took 0.64 seconds ============================================
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/04-simple-bus2$
```

Tengo que conseguir solucionarlo.

En la documentación de Yosys indican que sí se soporta system verilog. En concreto las interfaces:

https://yosyshq.readthedocs.io/projects/yosys/en/v0.48/yosys_internals/verilog.html

Esta es la version de yosys que viene con apio 1.3.0:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/04-simple-bus2$ apio raw -- yosys --version
Yosys 0.61+112 (git sha1 ac427a79b, clang++ 18.1.8 -fPIC -O3)
```

En el repositorio de yosys hay ejemplos de interfaces: https://github.com/YosysHQ/yosys/tree/main/tests/svinterfaces

Voy a probar alguno de esos ejemplos, a ver si saco algo en claro

He encontrado un post muy interesante aquí, que hay que leer: https://medium.com/@gerardohuerta1705/my-workflow-for-systemverilog-synthesize-069a110b5885

Para no modificar este ejemplo, voy a crear otro igual, pero en el que meto todo en un único fichero. Este ejemplo está pensado sólo para la síntesis

## 05-simple-bus3

Meto todos los módulos y la interfaz en un único fichero, para simplificar. En este ejemplo sólo me centro en la síntesis:

* **Fichero**: top.sv

```systemverilog
interface simple_bus;
    logic [7:0] data;
    logic       valid;

    // El Maestro ENVÍA datos y señal de validez
    modport master (
        output data, 
        output valid);

    // El Esclavo RECIBE datos y señal de validez
    modport slave  (
        input data, 
        input valid);
endinterface


module top(
    input logic CLK,
    input logic SW1,

    output logic LED7,
    output logic LED6,
    output logic LED5,
    output logic LED4,
    output logic LED3,
    output logic LED2,
    output logic LED1,
    output logic LED0
);

logic [7:0] led;


//-- Instanciar el interfaz
simple_bus mi_bus();

//-- Mostrar en los LEDs
assign {LED7, LED6, LED5, LED4, 
        LED3, LED2, LED1, LED0} = led[7:0];

//-- Interconectar el maestro y el esclavo a través del bus
master_mod u_maestro (
    .bus_if(mi_bus)
);

slave_mod  u_esclavo (
    .clk(CLK),
    .bus_if(mi_bus),
    .led(led)
);


endmodule



// Módulo Maestro: Pone un valor en el bus
module master_mod (
    simple_bus.master bus_if
);
    assign bus_if.data = 8'hF1;
    assign bus_if.valid = 1'b1;
endmodule


// Módulo Esclavo: Saca lo que llega por los LEDs
module slave_mod (
    input logic clk,
    simple_bus.slave bus_if,
    output logic [7:0] led

);
    always_ff @( posedge clk ) begin 
        if (bus_if.valid)
            led <= bus_if.data;
    end
        
endmodule
```

Si lo sintetizamos directamente con apio, obtenemos los mismos errores que antes:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$ apio build
Using env default (alhambra-ii)
Setting shell vars.
--------------------------------------------------------------------------------------------------
yosys -p "synth_ice40 -top top -json _build/default/hardware.json" -q -DSYNTHESIZE top.sv
top.sv:75: Warning: Identifier `\bus_if.valid' is implicitly declared.
top.sv:76: Warning: Identifier `\bus_if.data' is implicitly declared.
Warning: Could not find interface instance for `mi_bus' in `top'
nextpnr-ice40 --hx8k --package tq144:4k --json _build/default/hardware.json --asc _build/default/hardware.asc --report _build/default/hardware.pnr --pcf pinout.pcf -q
icepack _build/default/hardware.asc _build/default/hardware.bin
================================== [SUCCESS] Took 0.71 seconds ===================================
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$ 
```

La carga funciona, pero yo creo que de pura casualidad. Lo pongo aquí como referencia para tener a mano todos los comandos usados:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$ apio upload
Using env default (alhambra-ii)
Setting shell vars.
Scanning for a USB device:
- FILTER [VID=0403, PID=6010, REGEX="^Alhambra II.*"]
- DEVICE [0403:6010] [1:5] [AlhambraBits] [Alhambra II v1.0A - B09-174] []
--------------------------------------------------------------------------------------------------
yosys -p "synth_ice40 -top top -json _build/default/hardware.json" -q -DSYNTHESIZE top.sv
top.sv:75: Warning: Identifier `\bus_if.valid' is implicitly declared.
top.sv:76: Warning: Identifier `\bus_if.data' is implicitly declared.
Warning: Could not find interface instance for `mi_bus' in `top'
nextpnr-ice40 --hx8k --package tq144:4k --json _build/default/hardware.json --asc _build/default/hardware.asc --report _build/default/hardware.pnr --pcf pinout.pcf -q
icepack _build/default/hardware.asc _build/default/hardware.bin
openFPGALoader --verify -b ice40_generic --vid 0403 --pid 6010 --busdev-num 1:5 _build/default/hardware.bin
empty
Cable VID overridden
Cable PID overridden
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file DONE
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 00030000
Erasing: [==================================================] 100.00%

Done
Writing: [================                                  ] 30.89%
Writing: [==================================================] 100.00%

Done
Verifying write (May take time)
Reading: [==================================================] 100.00%

Done
Reset and Wait for CDONE:
Done
================================== [SUCCESS] Took 2.63 seconds ===================================
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$
```

Voy a probar a sintetizar utilizando los comandos mencionados en el blog: https://medium.com/@gerardohuerta1705/my-workflow-for-systemverilog-synthesize-069a110b5885

Haciéndolo manualmente funciona, y no salen los warnings:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$ apio raw -- yosys -m slang -p "read_slang top.sv; synth_ice40 -top top -json hardware.json" -q -DSYNTHESIZE
Top level design units:
    top

Build succeeded: 0 errors, 0 warnings
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$ apio raw -- nextpnr-ice40 --hx8k --package tq144:4k --json hardware.json --asc hardware.asc --report hardware.pnr --pcf pinout.pcf -q
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$ apio raw -- icepack hardware.asc hardware.bin
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$ apio raw -- openFPGALoader --verify -b ice40_generic --vid 0403 --pid 6010 --busdev-num 1:5 hardware.bin
empty
Cable VID overridden
Cable PID overridden
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file DONE
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 00030000
Erasing: [==================================================] 100.00%
Done
Writing: [==================================================] 100.00%
Done
Verifying write (May take time)
Reading: [==================================================] 100.00%
Done
Reset and Wait for CDONE:
Done
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$ 
```

La cuestión ahora es cómo integrarlo en apio, sin tener que utilizar el comando `apio raw`

No encuentro la forma de hacerlo fácil, así que lo meto todo en los scripts `build.sh` y `upload.sh` que son los equivalentes a `apio build` y `apio upload`

* **Fichero**: build.sh

```bash
#!/usr/bin/env bash

#-- Crear directorio de construccion de apio, si no lo está ya
mkdir -p _build/default

#-- Sintesis con Yosys
apio raw -- yosys -m slang -p "read_slang top.sv; \
synth_ice40 -top top -json _build/default/hardware.json" -q -DSYNTHESIZE

#-- Place and Route con nextpnr
apio raw -- nextpnr-ice40 --hx8k --package tq144:4k \
--json _build/default/hardware.json \
 --asc _build/default/hardware.asc --report _build/default/hardware.pnr \
 --pcf pinout.pcf -q

apio raw -- icepack _build/default/hardware.asc _build/default/hardware.bin
```

* **Fichero**: upload.sh

```bash
#!/usr/bin/env bash

apio raw -- openFPGALoader --verify -b ice40_generic \
--vid 0403 --pid 6010 --busdev-num 1:5 _build/default/hardware.bin
```

Este es el volcado completo en la consola:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$ ./build.sh 
Top level design units:
    top

Build succeeded: 0 errors, 0 warnings
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$ ./upload.sh 
empty
Cable VID overridden
Cable PID overridden
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file DONE
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 00030000
Erasing: [==================================================] 100.00%
Done
Writing: [==================================================] 100.00%
Done
Verifying write (May take time)
Reading: [==================================================] 100.00%
Done
Reset and Wait for CDONE:
Done
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/05-simple-bus3$
```

En los LEDs se ve el valor correcto

## 06-simple-bus4

En esta versión retomamos el ejemplo 04-simple-bus2. A ver si conseguimos sintetizarlo utilizando diferentes ficheros

SIIII!  Ya lo tengo. En este ejemplo se puede simular con `sim.sh`, se sintetiza con `synth.sh` y se carga con `upload.sh`

## 07-wishbone-led

He utilizado el wishbone_led.sv del HADES-V, modificado ligeramente para trabajar con 8 bits. ¡Y ha funcionado! El código está en el repositorio, no lo reproduzco aquí.

En la simulación envío dos valores, uno a la dirección incorrecta, que genera que se active el error del wishbone, y otro a la dirección correcta. Se simula con `./sim.sh`:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/07-wishbone-led$ ./sim.sh 
make: Entering directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/07-wishbone-led/obj_dir'
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated.o /usr/share/verilator/include/verilated.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated_fst_c.o /usr/share/verilator/include/verilated_fst_c.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated_timing.o /usr/share/verilator/include/verilated_timing.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o verilated_threads.o /usr/share/verilator/include/verilated_threads.cpp
/usr/bin/python3 /usr/share/verilator/bin/verilator_includer -DVL_INCLUDE_OPT=include VTB.cpp VTB___024root__DepSet_hcffdaf63__0.cpp VTB___024root__DepSet_h6ccf83aa__0.cpp VTB_wishbone_interface__DepSet_hfe7cc63c__0.cpp VTB__main.cpp VTB__Trace__0.cpp VTB___024root__Slow.cpp VTB___024root__DepSet_h6ccf83aa__0__Slow.cpp VTB_wishbone_interface__Slow.cpp VTB_wishbone_interface__DepSet_hfe7cc63c__0__Slow.cpp VTB__Syms.cpp VTB__Trace__0__Slow.cpp VTB__TraceDecls__0__Slow.cpp > VTB__ALL.cpp
g++ -Os  -I.  -MMD -I/usr/share/verilator/include -I/usr/share/verilator/include/vltstd -DVM_COVERAGE=0 -DVM_SC=0 -DVM_TRACE=1 -DVM_TRACE_FST=1 -DVM_TRACE_VCD=0 -faligned-new -fcf-protection=none -Wno-bool-operation -Wno-overloaded-virtual -Wno-shadow -Wno-sign-compare -Wno-uninitialized -Wno-unused-but-set-parameter -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-unused-variable     -DVL_TIME_CONTEXT   -fcoroutines -c -o VTB__ALL.o VTB__ALL.cpp
echo "" > VTB__ALL.verilator_deplist.tmp
Archive ar -rcs VTB__ALL.a VTB__ALL.o
g++     verilated.o verilated_fst_c.o verilated_timing.o verilated_threads.o VTB__ALL.a   -lz  -pthread -lpthread -latomic   -o VTB
rm VTB__ALL.verilator_deplist.tmp
make: Leaving directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/07-wishbone-led/obj_dir'
Inicio:                    0
Fin:               583324
- wishbone_leds_tb.sv:81: Verilog $finish
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/07-wishbone-led$
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-07-img01-sim.png)  

El circuito top que se sintetiza es este:

```systemverilog
module top(
    input logic CLK,
    input logic SW1,
    input logic SW2,

    output logic LED7,
    output logic LED6,
    output logic LED5,
    output logic LED4,
    output logic LED3,
    output logic LED2,
    output logic LED1,
    output logic LED0
);

logic [7:0] led;

assign {LED7, LED6, LED5, LED4, 
        LED3, LED2, LED1, LED0} = led[7:0];

//-- Instanciar interfaz
wishbone_interface wb_if();

//-- Instanciar los LEDs
wishbone_leds #(
    .ADDRESS(32'h0008_0000),
    .SIZE(1)
) u_wishbone_leds (
    .clk(CLK),
    .rst(SW1), 
    .leds(led),
    .wishbone(wb_if)
);

//-- Escribir un valor en los LEDs
assign wb_if.adr = 32'h0008_0000;
assign wb_if.cyc = 1;
assign wb_if.we  = 1;
assign wb_if.sel = 4'b0001;
//assign wb_if.dat_mosi = 32'h0000_00F3;
assign wb_if.stb = 1;

always_comb begin : blockName
    if (SW2)
        wb_if.dat_mosi = 32'h0000_00AA;
    else 
        wb_if.dat_mosi = 32'h0000_0055;
end

endmodule
```

Pulsando el botón `SW2` cambiamos el valor a escribir en el LED. Se sintetiza con `./build.sh`

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/07-wishbone-led$ ./build.sh 
Top level design units:
    top

Build succeeded: 0 errors, 0 warnings
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/07-wishbone-led$
```

Lo cargamos con `./upload.sh`:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/07-wishbone-led$ ./upload.sh 
empty
Cable VID overridden
Cable PID overridden
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file DONE
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 00030000
Erasing: [==================================================] 100.00%
Done
Writing: [==================================================] 100.00%
Done
Verifying write (May take time)
Reading: [==================================================] 100.00%
Done
Reset and Wait for CDONE:
Done
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/07-wishbone-led$
```

Funciona perfectamente sin dar ningún warning!!! VAAAAAMOS!!

## 08-wishbone-leds

En este ejemplo vamos a instanciar 2 puertos de LEDs, en las direcciones 0x8000 y 0x8001
Lo he hecho utilizando directamente el wishbone_interconnect.sv del hades-v... ¡Simula perfectamente!

Este es el testbench:

* **Fichero**: wishbone_leds_tb.sv

```systemverilog
module TB;

//-- Parametros del reloj
localparam real SYS_CLK_FREQ_MHZ = 12;
localparam real SYS_CLK_PERIOD_PS = (1 / SYS_CLK_FREQ_MHZ)*1000*1000;
localparam int  SIM_CLK_PERIOD = int'(SYS_CLK_PERIOD_PS);

//-- Proceso de reloj
logic clk;
initial begin
    clk = 1;
    forever begin
        #(SIM_CLK_PERIOD / 2);
        clk = ~clk;
    end
end

//-- Proceso de reset
logic rst;
initial begin
    rst = 1;
    @(posedge clk);
    #(SIM_CLK_PERIOD/8);
    rst = 0;
end


//----------- Conexion de perifericos a traves del wishbone

//-- Bus de acceso a perifericos
wishbone_interface mem_bus();

//------------- PERIFERICOS

//-- Dos puertos de leds de 8 bits
wishbone_interface mem_bus_slaves[2]();

localparam bit [31:0] LEDS0_START = 32'h0008_0000;
localparam bit [31:0] LEDS1_START = 32'h0008_0001;
localparam bit [31:0] LEDS_SIZE  = 32'h0000_0001;

wishbone_interconnect #(
        .NUM_SLAVES(2),
        .SLAVE_ADDRESS({
            LEDS0_START,
            LEDS1_START
        }),
        .SLAVE_SIZE({
            LEDS_SIZE,
            LEDS_SIZE
        })
    ) peripheral_bus_interconnect (
        .clk(clk),
        .rst(rst),
        .master(mem_bus),
        .slaves(mem_bus_slaves)
    );

//-- Instanciar los perifericos de LEDs
logic [7:0] leds0;  //-- Puerto 0
logic [7:0] leds1;  //-- Puerto 1

//-- Instanciar modulo de LEDs
wishbone_leds #(
    .ADDRESS(LEDS0_START),
    .SIZE(LEDS_SIZE)
) u_wishbone_leds0 (
    .clk(clk),
    .rst(rst),

    .leds(leds0),

    .wishbone(mem_bus_slaves[0])
);

//-- Instanciar modulo de LEDs
wishbone_leds #(
    .ADDRESS(LEDS1_START),
    .SIZE(LEDS_SIZE)
) u_wishbone_leds1 (
    .clk(clk),
    .rst(rst),

    .leds(leds1),

    .wishbone(mem_bus_slaves[1])
);

//-- Proceso de simulacion
initial begin
    //-- Generacion del volcado de ondas
    $dumpfile("sim.fst");
    $dumpvars;

    //-- Indicar comienzo simmulacion
    $display("Inicio: %t", $time);

    //-- Esperar 2 ciclos de reloj
    @(negedge clk);
    @(negedge clk);

    mem_bus.cyc = 1;
    mem_bus.adr = 32'h0008_0000;  
    mem_bus.we  = 1;
    mem_bus.sel = 4'b0001;
    mem_bus.dat_mosi = 32'h0000_00aa;
    mem_bus.stb = 1;
    @(negedge clk);

    mem_bus.adr = 32'h0008_0001;  
    mem_bus.dat_mosi = 32'h0000_00bb;
    @(negedge clk);

    mem_bus.adr = 32'h0000_0001; //-- Incorrect
    @(negedge clk);



    @(posedge clk);
    @(posedge clk);
    @(posedge clk);

    //-- Indicar fin simulacion
    $display("Fin: %t", $time);
    //$display("Valor de los LEDs: %b", led);
    $finish();
end

endmodule
```

Se saca el valor 0xAA por el puerto de leds 0, luego el 0xBB por el puerto 1 y finalmente se accede a una dirección incorrecta
Esto es lo que vemos en la simulación:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-08-img01-sim.png)  

La síntesis funciona perfecta!!!! En el circuito top se escribe en los puertos de leds los diferentes valores según que SW2 esté pulsado o no. Con SW1 se selecciona el puerto (combinacionalmente).

Funciona perfecto!!! vaaaaamos!!! Esto es un gran avance...

Tengo que seguir añadiendo periféricos wishbone... Pero voy a seguir haciendo pruebas con los leds. Quiero asegurarme que la lectura de los leds también se realiza correctamente (la escritura hemos visto que funciona perfecto)

## 09-wishbone-leds-counter

En este ejemplo se leen los leds, y se incrementan. La idea es probar que se pueden leer. Y funciona tanto en simulación como en síntesis. Aunque, hay que tener cuidado con los rebotes. Pero se aprecia perfectamente que los leds (de ambos puertos) se incrementan. No pongo el código ni la simulación, pero funciona muy bien

Ya tengo la certeza de que los puertos de leds funcionan perfectamente, tanto en lectura como escritura, y que puedo poner todos los que quiera

## 10-wishbone-leds-learn

Ahora es el momento de profundizar un poco en el sistema de interconexión de los periféricos wishbone, para aprenderlo mejor. La idea es que la CPU, o en general el máster (puede ser otro circuito diferente a la cpu) se conecta al bloque de interconexión wishbone, y este es el que se conecta a los diferentes periféricos. Lo vemos en este dibujo

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-08-img02-wishbone-diagram1.svg)  

Este es el esquema que se usa en el código HDL. Sin embargo, está todo "condensado" en un bus bidireccional. Dentor de este bus, algunas señales van del sentido maestro-esclavo, y otras a la inversa. En este otro diagrama se han separado. Las señales del maestro al esclavo son azules, mientras que las de los esclavos al maestro son verdes. Para conectar todas las señales verdes y que lleguen por un único bus hay que añadir elementos de selección (multiplexores) en la unidad de interconexión

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-08-img03-wishbone-diagram2.svg) 

Tengo que entender perfectamente este modelo, para luego hacer uno para icestudio, y buscar una arquitectura que permita la fácil conexión de periféricos

Para entenderlo voy a re-hacer el wishbone-interconect pero sólo para los 2 leds, quitando los bucles de conexión genéricos y sustituyéndolos por conexiones cableadas

El resultado tiene que ser el mismo que los ejemplos anteriores. Voy a partir primero del ejemplo **08-wishbone-leds**

Ya tengo el ejemplo funcionando eliminando los genéricos. Ahora sólo se pueden conectar 2 periféricos. El código es este (en bruto):

```systemverilog
module wishbone_interconnect #(
    parameter bit [63:0] SLAVE_ADDRESS,
    parameter bit [63:0] SLAVE_SIZE
) (
    input logic clk,
    input logic rst,

    wishbone_interface.slave master,
    wishbone_interface.master slaves [2]
);
    // Signals to master
    logic [31:0] dat_miso;
    logic ack, err;

    //--------------- Address decoding
    //-- Esclavo actual esta seleccionado
    logic [1:0] select;
    logic invalid_address;

    //-- slave = 1
    assign select[1] = master.cyc &&
                       master.adr >= SLAVE_ADDRESS[31:0] &&
                       master.adr < SLAVE_ADDRESS[31:0] + SLAVE_SIZE[31:0];

    //-- slave = 0
    assign select[0] = master.cyc &&
                       master.adr >= SLAVE_ADDRESS[63:32] &&
                       master.adr <  SLAVE_ADDRESS[63:32] + SLAVE_SIZE[63:32];

    assign invalid_address = master.cyc && master.stb && select == 0;

    // Bus monitor (timeout)
    logic [7:0] count;
    logic timeout;
    always_ff @(posedge clk) begin
        if (rst) begin
            count <= 0;
        end
        else begin
            if (ack || err) begin 
                count <= 0;        
            end
            else if (master.cyc && master.stb && count < 255) begin 
                count <= count + 1; 
            end
            else begin 
                count <= 0;         
            end
        end
    end

    assign timeout = (count == 255);
    



    //------------- Signals from slave
    logic [1:0] masked_ack, masked_err;
    logic [1:0] [31:0] masked_dat_miso;


    //-- slave = 0
    assign masked_dat_miso[0] = 
                 select[0] ? slaves[0].dat_miso : 0;
    assign masked_ack[0] = select[0] && slaves[0].ack;
    assign masked_err[0] = select[0] && slaves[0].err;


    //-- slave = 1
    assign masked_dat_miso[1] = 
                 select[1] ? slaves[1].dat_miso : 0;
    assign masked_ack[1] = select[1] && slaves[1].ack;
    assign masked_err[1] = select[1] && slaves[1].err;




    //------------ Signals to master
    assign dat_miso = masked_dat_miso[0] | masked_dat_miso[1];

    assign ack = |masked_ack;
    assign err = |masked_err || invalid_address || timeout;

    assign master.dat_miso = dat_miso;
    assign master.ack = ack;
    assign master.err = err;





    //------- Signals from master to slave
    //-- Puerto 0
    assign slaves[0].cyc = master.cyc;
    assign slaves[0].stb = master.stb && select[0];
    assign slaves[0].adr = master.adr;
    assign slaves[0].sel = master.sel;
    assign slaves[0].we = master.we;
    assign slaves[0].dat_mosi = master.dat_mosi;

    //-- Puerto 1
    assign slaves[1].cyc = master.cyc;
    assign slaves[1].stb = master.stb && select[1];
    assign slaves[1].adr = master.adr;
    assign slaves[1].sel = master.sel;
    assign slaves[1].we = master.we;
    assign slaves[1].dat_mosi = master.dat_mosi;
endmodule
```

Este es el módulo de conexión de 2 esclavos, con todos los genéricos eliminados, y también con todos los `arrays`

```systemverilog
module wishbone_interconnect2 #(
    //-- Esclavo 0
    parameter bit [31:0] SLAVE0_ADDRESS,
    parameter bit [31:0] SLAVE0_SIZE,

    //-- Esclavo 1
    parameter bit [31:0] SLAVE1_ADDRESS,
    parameter bit [31:0] SLAVE1_SIZE
) (
    input logic clk,
    input logic rst,

    wishbone_interface.slave master,
    wishbone_interface.master slaves0,
    wishbone_interface.master slaves1
);
    // Signals to master
    logic [31:0] dat_miso;
    logic ack, err;

    //--------------- Address decoding
    //-- Esclavo actual esta seleccionado
    //logic [1:0] select;
    logic select1;
    logic select0;
    logic invalid_address;

    //-- slave = 1
    assign select1 = master.cyc &&
                       master.adr >= SLAVE0_ADDRESS &&
                       master.adr < SLAVE0_ADDRESS + SLAVE0_SIZE;

    //-- slave = 0
    assign select0 = master.cyc &&
                       master.adr >= SLAVE1_ADDRESS &&
                       master.adr <  SLAVE1_ADDRESS + SLAVE1_SIZE;

    assign invalid_address = master.cyc && master.stb && 
                            (select1 == 0) && (select0 == 0);

    // Bus monitor (timeout)
    logic [7:0] count;
    logic timeout;
    always_ff @(posedge clk) begin
        if (rst) begin
            count <= 0;
        end
        else begin
            if (ack || err) begin 
                count <= 0;        
            end
            else if (master.cyc && master.stb && count < 255) begin 
                count <= count + 1; 
            end
            else begin 
                count <= 0;         
            end
        end
    end

    assign timeout = (count == 255);
    



    //------------- Signals from slave
    //logic [1:0] masked_ack, masked_err;
    logic [31:0] masked_dat_miso0;
    logic [31:0] masked_dat_miso1;
    logic masked_ack0;
    logic masked_ack1;
    logic masked_err0;
    logic masked_err1;


    //-- slave = 0
    assign masked_dat_miso0 = 
                 select0 ? slaves0.dat_miso : 0;
    assign masked_ack0 = select0 && slaves0.ack;
    assign masked_err0 = select0 && slaves0.err;


    //-- slave = 1
    assign masked_dat_miso1 = 
                 select1 ? slaves1.dat_miso : 0;
    assign masked_ack1 = select1 && slaves1.ack;
    assign masked_err1 = select1 && slaves1.err;




    //------------ Signals to master
    assign dat_miso = masked_dat_miso0 | masked_dat_miso1;

    assign ack = masked_ack0 | masked_ack1;
    assign err = (masked_err0 | masked_err1) || invalid_address || timeout;

    assign master.dat_miso = dat_miso;
    assign master.ack = ack;
    assign master.err = err;





    //------- Signals from master to slave
    //-- Puerto 0
    assign slaves0.cyc = master.cyc;
    assign slaves0.stb = master.stb && select0;
    assign slaves0.adr = master.adr;
    assign slaves0.sel = master.sel;
    assign slaves0.we = master.we;
    assign slaves0.dat_mosi = master.dat_mosi;

    //-- Puerto 1
    assign slaves1.cyc = master.cyc;
    assign slaves1.stb = master.stb && select1;
    assign slaves1.adr = master.adr;
    assign slaves1.sel = master.sel;
    assign slaves1.we = master.we;
    assign slaves1.dat_mosi = master.dat_mosi;


endmodule
```

El dibujo anterior del wishbone lo podemos poner de otra forma, que es compatible con Icestudio. La parte de interconexión se lleva a la derecha y los esclavos a la izquierda

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-08-img04-wishbone-diagram3.svg)  

A partir del código de la conexión de los 2 LEDs se obtiene el detalle del circuito de interconexión del bus, que se detalla en este diagrama:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-08-img05-wishbone-diagram4.svg)  

## 11-wishbone-buttons

Lo siguiente que voy a hacer es un módulo wishbone para la lectura de los pulsadores. En el HADES hay 5 pulsadores. Yo voy a hacer la maqueta con los pulsadores integrados de la Alhambra

# Jueves,7-Abril-2026

## 11-wishbone-buttons

El primer paso es poner en marcha el wishbone de los botones para la Alhambra-II. Quiero aprovechar para hacer un **autómata** que lea los pulsadores y que escriba ese valor en los LEDs. Este comportamiento que se repita indefinidamente

En la simulación no hace falta crear la máquina de estados. En el proceso principal de simulación se puede hacer todo el proceso, activando las señales correspondiente en los ciclos que toda. Esto es lo obtenido: primero se leen los pulsadores (0x03) y luego se escriben en los leds

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-09-img01-sim.png)  

Voy a implementar el autómata en simulación, y luego lo llevo a la síntesis. El autómata lo voy a hacer de manera similar a como lo hago en Icestudio, siguiente las instrucciones de este cuaderno técnico:  [CT19: Autómatas](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/Aut%C3%B3matas)  

Este es el autómata automatizado. El primero que he hecho tenía 4 estados, que luego he reducido a dos

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-09-img02-automata.svg)  

El tránsito de un estado a otro se produce cuando ack se pone a 1, que indica que la transacción con el wishbone ha finalizado. La primera operación se realiza en el estado inicial: la lectura de los pulsadores. En la transición (T01) ack está a 1 y por tanto el dato está listo. Se almacena en un registro intermedio. Luego en el estado E1 se actualizan las señales para realizar la escritura en los LEDs. Cuando se produce la transición significa que esta escritura ya ha finalizado

Este es el circuito que lo implementa:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-09-img03-automata-cto.svg)  

Este es el fichero que lo implementa:

```systemverilog
module top(
    input logic CLK,

    //-- LEDs
    output logic LED7,
    output logic LED6,
    output logic LED5,
    output logic LED4,
    output logic LED3,
    output logic LED2,
    output logic LED1,
    output logic LED0,

    //-- Pulsadores
    input logic SW1,
    input logic SW2
);

logic [7:0] leds;

assign {LED7, LED6, LED5, LED4, 
        LED3, LED2, LED1, LED0} = leds;

logic [4:0] buttons;
assign buttons = {3'b0, SW1, SW2};

//-- Reloj del sistema
logic clk;
assign clk = CLK;

//-- Pulsador de reset
logic rst;
assign rst = 0;

//----------- Conexion de perifericos a traves del wishbone

//-- Bus de acceso a perifericos
wishbone_interface mem_bus();

//------------- PERIFERICOS

//-- Dos puertos
wishbone_interface mem_bus_slaves[2]();

//-- Puerto de LEDs
localparam bit [31:0] LEDS_START = 32'h0008_0000;
localparam bit [31:0] LEDS_SIZE  = 32'h0000_0001;

//-- Puerto de pulsadores
localparam bit [31:0] BUTTONS_START = 32'h0008_1000;
localparam bit [31:0] BUTTONS_SIZE = 32'h0000_0001;

wishbone_interconnect #(
        .NUM_SLAVES(2),
        .SLAVE_ADDRESS({
            LEDS_START,
            BUTTONS_START
        }),
        .SLAVE_SIZE({
            LEDS_SIZE,
            BUTTONS_SIZE
        })
    ) peripheral_bus_interconnect (
        .clk(clk),
        .rst(rst),
        .master(mem_bus),
        .slaves(mem_bus_slaves)
    );

//-- Instanciar modulo de LEDs
wishbone_leds #(
    .ADDRESS(LEDS_START),
    .SIZE(LEDS_SIZE)
) u_wishbone_leds (
    .clk(clk),
    .rst(rst),

    .leds(leds),

    .wishbone(mem_bus_slaves[0])
);

//-- Instanciar modulo de LEDs
wishbone_buttons #(
    .ADDRESS(BUTTONS_START),
    .SIZE(BUTTONS_SIZE)
) u_wishbone_buttons (
    .clk(clk),
    .rst(rst),

    .buttons(buttons),

    .wishbone(mem_bus_slaves[1])
);


//----------------------------------------------------------------------
//------- AUTOMATA para leer pulsadores y mostrar su valor en los LEDs
//----------------------------------------------------------------------
//-- ESTADOS
logic E0 = 1;  //-- Estado inicial: Lectura botones
logic E1 = 0;  //-- Escritura en LEDs

//-- TRANSICIONES
logic T01;
assign T01 = E0 && mem_bus.ack;

logic T12;
assign T12 = E1 && mem_bus.ack;

//-- Logica para pasar al siguiente estado
logic next;
assign next = T01 || T12;


//-- Registro intermedio con el valor de los botones
logic [4:0] btn_reg;
logic capture;
always_ff @( posedge clk ) begin 
    if (T01)
        btn_reg <= mem_bus.dat_miso[4:0];
end

//-- BIESTABLES DE ESTADO
always_ff @( posedge clk ) begin 
    if (next) begin
        E0 <= E1;
        E1 <= E0;
    end
end


//-- SALIDAS: Valor de las señales en cada estado
always_comb begin

    //-- Valor por defecto de las señales
    mem_bus.cyc = 0;
    mem_bus.sel = 4'b0;
    mem_bus.stb = 0;
    mem_bus.adr = 32'h0;
    mem_bus.dat_mosi = 32'h0;
    mem_bus.we = 0;

    //-- Lectura de botones
    if (E0) begin
        mem_bus.cyc = 1;
        mem_bus.sel = 4'b0001;
        mem_bus.stb = 1;
        mem_bus.adr = BUTTONS_START;
        mem_bus.we = 0;
        //-- Se leen en la transicion en el 
        //-- registro btn_reg
    end

    //-- Escritura en LEDs
    else if (E1) begin
        mem_bus.cyc = 1;
        mem_bus.sel = 4'b0001;
        mem_bus.stb = 1;
        mem_bus.adr = LEDS_START;
        mem_bus.we = 1;
        mem_bus.dat_mosi = {27'b0, btn_reg};
    end
end

endmodule
```

La síntesis funciona perfectamente. Al apretar los pulsadores de la Alhambra-II, se encienden los leds correspondientes. Pero todo esto a través del wishbone!!! Vaaaaamos!!!!

# Viernes,10-Abril-2026

Voy a meter el sincronizador en el ejemplo 11... Listo! Es importante tenerlo para la UART!

## 12-wishbone-switches

Voy a meter el wishbone de switches. Primero en simulación: todo lo que se lee de los switches se envía al wishbone de leds
LISTA LA SIMULACION! He modificado el autómata para leer los pulsador, los switches, mezclarlos y escribirlos en los LEDs

Vamos a por la síntesis! Listo! Funciona fenomanal! A la primera! He probado con 2 switches impresos, y con una pmod de 8 switches. Todo ok. NO he tenido que configurar los pull-ups

## 13-wishbone-uart-tx

Vamos a por el transmisor de la UART. Esta parte es MUY MUY crítica! Es de lo más importante!

El parámetro SYS_CLK_FREQUENCY_MHZ es 50. Es decir, que la frecuencia del procesador es de 50Mhz
El parámetro UART_BAUD_RATE es 0032DCD5, que no se a qué velocidad se corresponde...

He mirado en el top.sv de la síntesis, y el parámetro que se le pasa es de 115200 baudios
En principio tenemos: Freq. de 50Mhz (periodo de 20ns) y 115200 baudios

OK, he encontrado el parámetro: CLKS_PER_BIT. Indica cuántos ciclos hay entre dos bits consecutivos. Se calcula con esta operación:

CLKS_PER_BIT = FREQ(HZ) / BAUD_RATE

Para la placa basys3 este valor es de: CLKS_PER_BIT: 50_000_000 / 115200 = 434 aprox
Para la Alhambra II tenemos: 12_000_000 / 115200 = 104 aprox

Vamos a probar primero el módulo `uart_tx` que envía un dato por el puerto serie directamente, sin wishbone ni nada. Lo probamos primero en simulación. Solo hay que instanciar uart_tx, poner un valor en la entrada y enviar un pulso de arranque. Si se le envía '1' constante entonces está transmitiendo todo el rato... Es lo que voy a probar

LISTO! En la simulación funciona perfectamente! Este es el código:

* **Fichero**: top_tb.sv

```systemverilog
module TB;

//-- Parametros del reloj
localparam real SYS_CLK_FREQ_MHZ = 12;
localparam real SYS_CLK_PERIOD_PS = (1 / SYS_CLK_FREQ_MHZ)*1000*1000;
localparam int  SIM_CLK_PERIOD = int'(SYS_CLK_PERIOD_PS);
localparam real CLK_FREQUENCY_MHZ = SYS_CLK_FREQ_MHZ;

//-- Parametros para la UART
localparam int BAUD_RATE = 115200;
localparam int CLKS_PER_BIT =int'(CLK_FREQUENCY_MHZ*1_000_000.0/BAUD_RATE);

//-- Proceso de reloj
logic clk;
initial begin
    clk = 1;
    forever begin
        #(SIM_CLK_PERIOD / 2);
        clk = ~clk;
    end
end

//-- Proceso de reset
logic rst;
initial begin
    rst = 1;
    @(posedge clk);
    #(SIM_CLK_PERIOD/8);
    rst = 0;
end


//----------- Conexion de perifericos a traves del wishbone

//-- Bus de acceso a perifericos
wishbone_interface mem_bus();

//------------- PERIFERICOS

//-- Buses para los esclavos
wishbone_interface mem_bus_slaves[3]();

//-- Puerto de LEDs
localparam bit [31:0] LEDS_START = 32'h0008_0000;
localparam bit [31:0] LEDS_SIZE  = 32'h0000_0001;

//-- Puerto de pulsadores
localparam bit [31:0] BUTTONS_START = 32'h0008_1000;
localparam bit [31:0] BUTTONS_SIZE = 32'h0000_0001;

//-- Puerto de switches
localparam bit [31:0] SWITCHES_START = 32'h0008_2000;
localparam bit [31:0] SWITCHES_SIZE = 32'h0000_0001;

wishbone_interconnect #(
        .NUM_SLAVES(3),
        .SLAVE_ADDRESS({
            LEDS_START,
            BUTTONS_START,
            SWITCHES_START
        }),
        .SLAVE_SIZE({
            LEDS_SIZE,
            BUTTONS_SIZE,
            SWITCHES_SIZE
        })
    ) peripheral_bus_interconnect (
        .clk(clk),
        .rst(rst),
        .master(mem_bus),
        .slaves(mem_bus_slaves)
);

//-- Instanciar los perifericos de LEDs
logic [7:0] leds;
logic [4:0] buttons;
logic [7:0] switches;


//-- Instanciar modulo de LEDs
wishbone_leds #(
    .ADDRESS(LEDS_START),
    .SIZE(LEDS_SIZE)
) u_wishbone_leds (
    .clk(clk),
    .rst(rst),

    .leds(leds),

    .wishbone(mem_bus_slaves[0])
);

//-- Instanciar modulo de pulsadores
wishbone_buttons #(
    .ADDRESS(BUTTONS_START),
    .SIZE(BUTTONS_SIZE)
) u_wishbone_buttons (
    .clk(clk),
    .rst(rst),

    .buttons(buttons),

    .wishbone(mem_bus_slaves[1])
);

//-- Instanciar modulo de switches
wishbone_switches #(
    .ADDRESS(SWITCHES_START),
    .SIZE(SWITCHES_SIZE)
) u_wishbone_switches (
    .clk(clk),
    .rst(rst),

    .switches(switches),

    .wishbone(mem_bus_slaves[2])
);


//------------ Instanciar el transmisor de la UART
logic tx_start;
logic [7:0] tx_byte;
logic tx_serial_out;
logic tx_done;
logic tx_active;

uart_tx #(
   .CLKS_PER_BIT(CLKS_PER_BIT)
) u_tx (
    .clk(clk),
    .rst(rst),

    // Input signals
    .tx_start_in(tx_start),
    .tx_byte_in(tx_byte),

    // Output signals
    .tx_serial_out(tx_serial_out),
    .tx_done_out(tx_done),
    .tx_active_out(tx_active)
);


//-- Pruebas de transmisión
assign tx_byte = 8'hAA;
assign tx_start = 1;


//-- Proceso de simulacion
initial begin
    //-- Generacion del volcado de ondas
    $dumpfile("sim.fst");
    $dumpvars;

    //-- Indicar comienzo simmulacion
    $display("Inicio: %t", $time);

    buttons = 5'b00001;
    switches = 8'h1;

    //-- Esperar muchos ciclos...
    repeat (1100) @(posedge clk);

    //-- Indicar fin simulacion
    $display("Fin: %t", $time);
    //$display("Valor de los pulsadores: %b", buttons);
    $finish();
end

endmodule
```

Los periféricos wishbone están instanciados, aunque no se usan. Este es el resultado de la simulación:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-10-img01-sim.png)  

Se pueden ver perfectametne todos los bits transmitido, así como el de start y stop

SIIIII!!! Funciona!!! en el top de la síntesis he dejado lo del ejemplo anterior: Mostrar en los wishbone leds los wishbones botones y switches. Además, se realiza el envío continuo del carácter 'A', a la velocidad de 115200 baudios. Se puede ver perfectamente al abrir el GTKTERM:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-10-img02-gtkterm.png)  

Siiiii!!! Vaaaaamos!!!!

## 14-wishbone-uart-rx

Repetimos lo mismo, pero con el receptor de la uart. Hay que echarlo a andar, primero sin el wishbone. Como siempre, empezamos en simulación, para tenerlo todo controlado

Listo!  La recepción funciona en simulación!!! Envío el bit de start y luego dejo la línea a 1 para recibir 0xFF

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-10-img03-sim-rx.png)  

Es muy interesante ver que los tipos enumerados se muestran en la simulación, en vez de números. Está de puta madre!!!

Vamos a por la síntesis! Voy a hacer un primer ejemplo en el que se muestre el carácter recibido en los leds

SIIIIII!!! VAAAAAMOS!!! se recibe que te cagas!!! Listos para pasar a la siguiente fase: mapear la uart en el wishbone!!!

## 15-wishbone-uart

Llega el momento de integrar el transmisor y receptor en el wishbone, y ponerlo en marcha. Además quiero mantener los wishbones anteriores, para ir viendo cómo crecen los recursos consumidos

En este ejemplo se espera a recibir un caracter por la uart (a través del wishbone) y se vuelve a enviar al pc (eco), también a través del wishbone. Además se este valor recibido se escribe en los leds (a través del wishbone). Para mantener los wishbons de botones y switches antes de volver a comenzar se leen y se guardan en los registros read_buttons y read_switches

El autómata tiene ahora 8 estados. Este es el diagrama:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-11-img01-automata.svg)  

Los estados E0 y E4 son de espera: Se lee el estado de la UART (de transmisión y recepción) y en función de los bits leidos se vuelve al estado anterior o se avanza. La primera espera es hasta que llega un carácter. La segunda es hasta que se transmite el eco

No voy a dibujar el circuito completo, sólo el que hay entre los estados E0 y E1. Es necesario utilizar un demultiplexor para separar los caminos: uno hacia atrás y otro hacia adelante:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-11-img02-cto.svg)  

Lista la simulación!! FUNCIONA!!

Pasamos a la síntesis y también funciona!!!!!

Estos son los recursos consumidos:

```
Info: Device utilisation:
Info:            ICESTORM_LC:     378/   7680     4%
Info:           ICESTORM_RAM:       0/     32     0%
Info:                  SB_IO:      23/    256     8%
Info:                  SB_GB:       2/      8    25%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Los bloques lógicos están al 4%!!! Vaaaaamos!!!

Este es el resultado en el gtkterm. ¡Tenemos eco!!!

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-11-img03-gtkwave.png)  

En los LEDS (por wishbone) se ve el carácter recibido (del que se hace eco). Los butones y switches se cadan por la placa AP-LED8 directamente (sin wishbone). Esta actualización no se realiza continuamente, sino sólo cuando se recibe un carácter

## 16-wishbone-ram

Esta es otra parte crítica: la memoria RAM. Vamos a echar un vistazo. Primero lo interesante sería sintetizar la ram tal cual, sin wishbone, y luego con los puertos wishbone (fetch y datos). Vamos a estudiarla!

Veo que la memoria está integrada directamente en el wishbone, así que la vamos a probar junto con el wishbone. Pero de momento sólo vamos a probar un puerto y ver qué ocurre. Para probarla la vamos a inicializar con valores conocidos y leerlos secuencialmente

La memoria está implementada en flanco de subida, como cualquier otro circuito, sin embargo, a la hora de instanciarla se usa el negado de clk, para que funcione en flanco de baja

La memoria se inicializa a partir del archivo `init.mem`. Lo he generado a partir del programa `ops.s` y me he quedado sólo con las primeras instrucciones:

* **Fichero**: init.mem

```
@00000000
00100313 00000393 00480E37 00041EB7 
00000013 00000013 00000013 00000013 
00000013 000E0E13 C60E8E93 00100393 
000002B7 00128293 400282B3 005032B3 
```

En la primera prueba de simulación se lee el primer valor correctamente: **0x00100313**

Este es el resultado de la simulación:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-11-img04-sim.png)  

Vemos que la primera instrucción se lee perfectamente (cuando ack se pone a 1)

La clave está ahora en la síntesis... ¿se puede reproducir esto en síntesis? Es la clave!!!!

He logrado que se realice la síntesis: se lo traga sin warnings. Pero no funciona. Analizando lo que ocurre, vemos que NO se crean recursos de memoria:

```
Info: Device utilisation:
Info:            ICESTORM_LC:     365/   7680     4%
Info:           ICESTORM_RAM:       0/     32     0%
Info:                  SB_IO:      23/    256     8%
Info:                  SB_GB:       2/      8    25%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Lo primero que voy a hacer es modificar la simulación para leer la memoria mediante un autómata. NO vaya a ser que la memoria sí funcione pero que sea el bus mosi el que se queda a 0 (y es el miso el que estamos llevando a los leds)

OK. Ya tengo una versión de simulación con un autómata, que lee la primera dirección y la guarda en un registro. Y no hace nada más

Vamos a probar esta versión en síntesis, para ir descartando problemas

La siguiente hipótesis es que NO se esté inicializando la memoria desde el fichero (en síntesis). Tal vez porque no esté soportado... y por eso la memoria se sustituye por algo a 0. Voy a intentar inicializar la memoria sin lectura de fichero....

SIIIIII!  Ya lo  tengo. Por un lado he conseguido que se cree la memoria inicializando a pelo:

```systemverilog
    // Inicialización
    initial begin
        for (int i = 0; i < 100; i++) begin
            memory[i] = 'hF3 + i;
        end
    end
```
Al sintetizar ahora se obtiene esto:

```
Info: Device utilisation:
Info:            ICESTORM_LC:     385/   7680     5%
Info:           ICESTORM_RAM:       4/     32    12%
Info:                  SB_IO:      23/    256     8%
Info:                  SB_GB:       3/      8    37%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Ahora ya sí que se sintetiza memoria. ¡Bien!

Por otro lado recuero el bug de las FPGAs ICE que cuando arranca el sistema, hasta que no pasan 32 ciclos de reloj la memoria NO está disponible. Por eso al cargar la primera vez no funciona. Si luego se da al reset sí que vemos el valor. Hay que añadir un código para tener la FPGA en hold durante 32 ciclos, y luego que arranque. Lo voy a probar....

OK... en simulación ya lo tengo. El reset permanece a 1 y cuando pasan 32 ciclos se pone a 0, por lo que todo empieza a funcionar. Se supone que la memoria ya está inicializada en ese ciclo. Lo voy a probar en síntesis. Si fuese necesario lo aumento un poco más (64 ciclos)

cojonudo! En síntesis ya funciona al 100%. Cambio el valor de la primera posicion de memoria, lo cargo y se ve. Estoy pensando que este retraso de 32 ciclos es sólo tras la carga del bitstream desde el ordenador. Pero en cualquier caso mejor dejarlo así: con retraso de 32 ciclos

El siguiente paso es lograr que se inicialice desde el fichero...
NO lo consigo... tengo que mirar en los diseños donde sí lo tengo funcionando... Lo voy a mirar en el riscv que tengo en icestudio
Mierda... no lo consigo.... no se inicializa desde el puto fichero!!!

He buscado en google, y a este usuario le ha pasado lo mismo:

https://www.reddit.com/r/FPGA/comments/1qpolx1/populating_a_rom_with_readmemh_appears_not_to/?tl=es-419

Es un bug de yosys. Están trabajando en un pull-request que se ha enviado hace dos semanas. Pero en el post comentan algunas soluciones... a ver si las consigo implementar...

Este es el usuario que ha encontrado el workarround: https://github.com/RiltonF/Thermal_camera_ulx3s/tree/master  
Voy a investigar ese repo...

No llego a tener clara la solución. PERO parece que el problema está en que hay que leer los modulos de memoria con `-p "read -sv memory.sv"` 
Porque ahí sí que se rellenan... NO con read_slang... Así que lo voy a intentar separar en dos modulos diferentes... a ver qué pasa

La cosa se complica... así que lo dejo funcionando con inicialización explícita (sin fichero) y comienzo un ejemplo nuevo donde vamos a crear una ROM e intentar instanciarla en el wishbone...

## 17-wishbone-ram2

El ejemplo 16 funciona muy bien, y por tanto se puede utilizar para seguir avanzando. En este ejemplo voy a intentar crear una memoria separada, en un fichero separado, para poder inicializarlo desde fichero. La idea es instanciar esta memoria dentro del wishbone. A ver si así conseguimos que funcione

La funcionalidad va a ser la misma que la del ejemplo 16: Mostrar en los leds el primer elemento de la memoria

Se utilizan recursos de memoria de la fpga cuando la memoria tiene al menos 128 palabras (512 bytes). He modificado el fichero init.list para tenga un tamaño como ese

JODER! SI!!!!! Ahora sí que está funcionando!!! VAAAAAAMOS! La memoria se rellena desde el fichero. He tenido que modificar el fichero build.sh:

```bash
#!/usr/bin/env bash

#-- Crear directorio de construccion de apio, si no lo está ya
mkdir -p _build/default

#-- Sintesis con Yosys
apio raw -- yosys -m slang \
    -p "read -sv memory.sv" \
    -p "read_slang --ignore-unknown-modules wishbone_interface.sv \
        wishbone_interconnect.sv wishbone_leds.sv wishbone_buttons.sv top.sv \
        synchronizer.sv wishbone_switches.sv uart_tx.sv uart_rx.sv \
        wishbone_uart.sv wishbone_ram.sv" \
    -p "synth_ice40 -top top -json _build/default/hardware.json"  \
    -DSYNTHESIZE -q #> log_yosys.txt

#-- Place and Route con nextpnr
apio raw -- nextpnr-ice40 --hx8k --package tq144:4k \
--json _build/default/hardware.json \
 --asc _build/default/hardware.asc --report _build/default/hardware.pnr \
 --pcf pinout.pcf   #2> log_next.txt

apio raw -- icepack _build/default/hardware.asc _build/default/hardware.bin
```

Ahora me tengo que asegurar que cumple bien con el interface wishbone... este ejemplo no lo voy a cambiar, porque funciona... lo dejo para el siguiente. Prefiero ir paso a paso...

## 18-wishbone-ram3

Vamos a implementar un ejemplo de leer la memoria y sacarlas por los leds (directamente, sin wishbone), pero integrado en el bucle principal que tengo que accede a todos los wishbones. En cada vuelta se incrementa un contador con la dirección de forma que se muestren en los leds el byte de menor peso de cada posicion de memoria (se puede hacer también que se muestren los otros butes con los switches, para estar seguros 100% que se se leen todos los bytes (switches sin wishbone)

Ya lo tengo funcionando en la simulación... pero en la síntesis no funciona... Estoy en el infierno de la FPGA! La memoria sí que se ha sintetizado. Ese no es el problema...

OK... solucionado. Había una errata en el fichero de síntesis (y difería del de la simulación). Del estado 7 se pasaba al 0, aunque el estado 8 se activaba. Ya esta soluciona. La memoria la he hecho del tamaño máximo: 2**14 palabras = 16K palabras. La memoria del hades tiene menos, así que de puta madre...

De momento la dejo así al máximo

# Domingo, 12-Abril-2026

## 18-wishbone-ram3

Voy a cambiar la ocupación de la memoria al 50%, por si en la síntesis del resto se necesita un poco más...

```
Info: Device utilisation:
Info:            ICESTORM_LC:     482/   7680     6%
Info:           ICESTORM_RAM:      16/     32    50%
Info:                  SB_IO:      23/    256     8%
Info:                  SB_GB:       5/      8    62%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

OK... ya lo tengo funcionando... no me salían resultados coherentes... y lo que pasaba es el el LED D5 de la AP-LEDS está fundido!! Estoy usando el pmod de digilent y todo va ok ahora... pfffff menos mal. Ese bug era complicado!

## 19-wishbone-ram4

Lo siguiente es convertir la memoria en una de doble puerto. Un puerto de lectura (fetch) y el otro de lectura/escritura. En este primer ejemplo solo voy a hacer la lectura de la memoria a través del nuevo puerto. La escritura la dejamos para el próximo ejemplo

La simulación ya funciona!!! Vamos a la síntesis...

NO, la simulación no funciona del todo... la síntesis me ha chivado que hay una señal sin conectar (port_b.sel)... al conectarla se jode todo

Solucionado. La lectura era correcta, el problema estaba en que se escribía. En la escritura no se comprobaba en qué dirección se hacía... Ya está arreglado. Vamos a probar ahora en la síntesis...

NO me ha funcionado... pero esto ya me ha pasado antes. Tengo que hacer que tanto la síntesis como la simulación sea casi iguales. Voy a refactorizar...

Ya lo tengo. Ahora vuelvo a probar con la síntesis. SIIII! Funciona en la simulación

Lo siguiente es pensar en una pruebas de escritura, pero eso lo haré en el siguiente ejemplo

## 20-wishbone-ram5

Estoy leyendo en paralelo la memoria a través del bus de fetch. En simulación funciona pero en síntesis se va todo a la porra... Antes de empezar con la escritura tengo que encontrar este problema, no vaya a ser que haya algo mal en la memoria...

ok... he encontrado un problema que he solucionado, y ahora sale un error en la síntesis:

```
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/20-wishbone-ram5$ ./build.sh 
Top level design units:
    top

Build succeeded: 0 errors, 0 warnings
ERROR: Unable to place cell 'u_whisbone_ram.u_mem.mem.0.61_RAM', no BELs remaining to implement cell type 'ICESTORM_RAM'
0 warnings, 1 error
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/20-wishbone-ram5$ 
```

Al activar el log aparece esto:

```
Info: Device utilisation:
Info:            ICESTORM_LC:     722/   7680     9%
Info:           ICESTORM_RAM:      40/     32   125%
Info:                  SB_IO:      23/    256     8%
Info:                  SB_GB:       4/      8    50%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Por alguna extraña razón se usa más memoria, y no hay suficiente. Lo voy a slucionar de momento bajando el tamaño de la memoria...

Ahora ya sintetiza, y la memoria está al 62%

```
Info: Device utilisation:
Info:            ICESTORM_LC:     671/   7680     8%
Info:           ICESTORM_RAM:      20/     32    62%
Info:                  SB_IO:      23/    256     8%
Info:                  SB_GB:       4/      8    50%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Y funciona!!. Para probar la escritura voy a pasar al siguiente ejemplo

## 21-wishbone-ram6

Ya lo tengo funcionando en simulación y síntesis... ¡Ya está la memoria al 100%!. Ya está todo listo para empezar con la síntesis de las etapas del RISCV!! Ahora es cuando empieza lo importante!!!

# Lunes, 13-Abril-2026

## 22-Fetch

Vamos con la etapa de fetch. Ya tengo la versión en simulación funcionando. En el gtkwave se ve el contador de programa y las instrucciones en código máquina

La síntesis, como es normal, ha dado más guerra y ya tengo una versión que se sintetiza sin warnings. Me he asegurado que se genere la ram. Esta es la salida:

```
Info: Device utilisation:
Info:            ICESTORM_LC:      76/   7680     0%
Info:           ICESTORM_RAM:       8/     32    25%
Info:                  SB_IO:      17/    256     6%
Info:                  SB_GB:       4/      8    50%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

El contador de programa y las instrucciones (solo las partes bajas) se sacan por los LEDs. Sin embargo, en la síntesis no se ve nada... ni siquiera se iluminan un poco los leds. Así que toda depurar... tengo que encontrar una forma creativa de averiguar qué es lo que está pasando...

Voy a utilizar la señal de reset negada, la que llega del bit 5 del contador para alimentar un contador unario que a su salida hace que se capture el valor del PC

Este método ha funcionado, y he podido ver los 4 primeros valores de las instrucciones: OK!!!! La etapa de fetch en principio la tengo funcionando!!!

Antes de avanzar a otras etapas, voy a preparar el entorno para que las pruebas en síntesis sean más fáciles. Lo ideal sería que se ejecute una instrucción cada vez que se apriete el pulsador. Así se puede probar la síntesis de puta madre. Pero para tenerlo disponible tengo que hacer muchas cosas: preparar los antirrebotes, detectores de flancos etc. Todos ellos los tengo en icestudio, pero tengo que rehacerlos en system verilog para estas pruebas. Iré poco a poco

Otra cosa importante es unificar la simulación con la síntesis, para no tener que estar haciendo copy&paste de un fichero a otro. Por experiencia he visto que esto causa mucho problemas. Voy a empezar por aquí

## 23-Fetch-mcu

La idea es meter en el fichero mcu.sv el diseño actual (o las pruebas), pero el código que vale tanto para simular como para síntesis. Luego se hacen 2 entidades top que instancian mcu. Una es solo para simulacion y la otra para síntesis. Normalmente yo trabajaré dentro de mcu, por lo que los cambios aplicarán a ambos ecosistemas. Este es el proposito del ejemplo 23

OK... ya lo tengo todo metido en mcu: el mismo ejemplo que el anterior. Funciona en simulación y en síntesis. Como voy paso a paso, lo dejo así y pasamos al siguiente ejemplo donde intentamos ejecutar paso a paso

## 24-Fetch-mcu2

El objetivo es que se ejecute una instrucción cada vez que se pulse SW1. Esto permite estar 100% seguros que la etapa fetch funciona, y además dejo la infraestructura lista para facilitar las pruebas del resto de etapas

OK... ya tengo hecha la sincronización de sw1 y sw2. Me encanta que sea el mismo código para síntesis y simulación. Vamos a por los antirrebotes. En simulación es complicado, pero bueno...

Listo! Ya tengo el antirrebotes y el detector de flancos de subida tanto en simulación como en síntesis. Me ha quedado bastante bien, la verdad. Como ejemplo he hecho un contador que se muestra por los leds, además de verse el código máquina capturado en un ciclo fijo

Voy a pasar al siguiente ejemplo, para intentar hacer el fetch paso a paso

## 25-Fetch-step

LISTO!!! Joder... me ha quedado de puta madre. He hecho un autómata de dos estados para pasar del estado READY a STALL. De esta forma arranca fetch y se muestran en los leds la instrucción y el pc, y se queda esperando a que se aprieta el pulsador. Con cada pulsación se pasa a la siguiente instrucción! Funciona muy muy bien!!!! vaaaaamos!! La fase de fetch está funcionando de puta madre!!!! Tanto en simulación como en síntesis

```
Info: Device utilisation:
Info:            ICESTORM_LC:     109/   7680     1%
Info:           ICESTORM_RAM:       8/     32    25%
Info:                  SB_IO:      19/    256     7%
Info:                  SB_GB:       5/      8    62%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```
## 26-Decode

Vamos a por la decodificación. Lo primero es ponerla en marcha en la simulación. Ya la tengo PERO he encontrado una discrepancia con la simulación del HADES. La señal de salida `instruction_reg_out` es de tipo wire pero en HADES usa su tipo correcto. Tengo que encontrar qué debo añadir para que se añada más información.... Tengo que revisar los parámetros de compilación en la simulación...

ok, ya está solucionado. Tenía que añadir el flag `--trace-structs`. Ahora sí que puedo ver todas las estructuras

La simulación ya está funcionando. Se puede adaptar mejor para la síntesis, pero creo voy a sintetizar primero, que es lo complicado y luego lo mejoro para garantizar que la decodificación funciona...

¡Ya lo he conseguido sintetizar! Todavía no lo he probado, pero al menos ya sintetiza! Este es el resultado

```
Info: Device utilisation:
Info:            ICESTORM_LC:     204/   7680     2%
Info:           ICESTORM_RAM:      20/     32    62%
Info:                  SB_IO:      19/    256     7%
Info:                  SB_GB:       6/      8    75%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```
SIIIII! Ha funcionado! Tengo que comprobarlo mejor y hacer más pruebas, pero a primera vista va bien!!  
Lo siguiente que tengo que hacer es que salga el código de la instrucción al principio, y no tras la pulsación de sw1 dos veces. Además de meter un programa con más instrucciones para vericar el funcionamiento

# Martes, 14-Abril-2026

Para probar la etapa de decodificación en síntesis he hecho este programa:

* **Fichero**: test-synth-01-decode.s

```asm
#-- Punto de entrada del programa de prueba
.global __reset
__reset:
    #-- Se pone primero para ver algo en los leds (op=1)
    auipc x2, 0x41  #-- op=1
    lui x1, 0x40    #-- op=0
    jal x3, etiq1   #-- op=2

etiq1:
    jalr x4, x5       #-- op=3
    beq x6, x7, etiq2 #-- op=4

etiq2:
    bne x8, x9, etiq3 #-- op=5

etiq3:
    blt x10, x11, etiq4 #-- op=6
    bge x12, x13, etiq5 #-- op=7

etiq4:
    bltu x14, x15, etiq6 #-- op=8

etiq5:
    bgeu x16, x17, etiq7 #-- op=9

etiq6:
etiq7:
    lb x18, 0x42(x19)  #-- op=10
    lh x20, 0x44(x21)  #-- op=11
    lw x22, 0x50(x23)  #-- op=12
    lbu x24, 0x60(x25) #-- op=13
    lhu x26, 0x70(x27) #-- op=14
    sb x28, 0x80(x29)  #-- op=15
    sh x30, 0x90(x31)  #-- op=16
    sw x31, 0xA0(x0)   #-- op=17
    addi x1, x2, 0xA1  #-- op=18
    slti x3, x4, 0xA2  #-- op=19
    sltiu x5, x6, 0xA3 #-- op=20
    xori x7, x8, 0xA4  #-- op=21
    ori x9, x10, 0xA5  #-- op=22
    andi x11, x12, 0xA6 #-- op=23
    slli x13, x14, 0x01 #-- op=24
    srli x15, x16, 0x02 #-- op=25
    srai x17, x18, 0x03 #-- op=26
    add x19, x20, x21   #-- op=27
    sub x22, x23, x24   #-- op=28
    sll x25, x26, x27   #-- op=29
    slt x28, x29, x30   #-- op=30
    sltu x31, x31, x0   #-- op=31
    xor x1, x2, x3      #-- op=32
    srl x4, x5, x6      #-- op=33
    sra x7, x8, x9      #-- op=34
    or x10, x11, x12    #-- op=35
    and x13, x14, x15   #-- op=36
    fence               #-- op=37
    fence.i             #-- op=38
    ecall               #-- op=39
    ebreak              #-- op=40
    csrrw x16, mscratch, x17  #-- op=41
    csrrs x18, mscratch, x19  #-- op=42
    csrrc x20, mscratch, x21  #-- op=43
    csrrwi x22, mscratch, 0x10 #-- op=44
    csrrsi x23, mscratch, 0x11 #-- op=45
    csrrci x24, mscratch, 0x12 #-- op=46
    mret                       #-- op=47
    wfi                        #-- op=48

inf: j inf
```

Tiene la particularidad de que las instrucciones están ordenadas por su código en la decodificación. Salvo el primero, que en vez de la instrucción con código 0 se empieza por la que tiene código 1 para ver algo en los leds

Al probarlo en síntesis se puede ver en los leds cómo aparecen los códigos ordenados en los leds (salvo el primero). Es como un contador. Con esto verificamos que la etapa ha sintetizado bien y que está funcionando

Para ensamblar ejecutamos: `./asm.sh test-synth-01-decode`

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/26-decode$ ./asm.sh test-synth-01-decode

• Ensamblando:
/opt/riscv32i/lib/gcc/riscv32-unknown-elf/12.2.0/../../../../riscv32-unknown-elf/bin/ld: warning: test-synth-01-decode.elf has a LOAD segment with RWX permissions

• Desensamblado: test-synth-01-decode.dis
• Ejecutable binario: test-synth-01-decode.bin
• Ejecutable verilog: test-synth-01-decode.mem

(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/26-decode$ 
```

Esto genera el fichero final **test-synth-01-decode.mem** que contiene las instrucciones en código máquina:

```verilog
@00000000
00041117 000400B7 004001EF 00028267 
00730263 00941263 00B54463 00D65463 
00F76463 01187263 04298903 044A9A03 
050BAB03 060CCC03 070DDD03 09CE8023 
09EF9823 0BF02023 0A110093 0A222193 
0A333293 0A444393 0A556493 0A667593 
00171693 00285793 40395893 015A09B3 
418B8B33 01BD1CB3 01EEAE33 000FBFB3 
003140B3 0062D233 409453B3 00C5E533 
00F776B3 0FF0000F 0000100F 00000073 
00100073 34089873 3409A973 340ABA73 
34085B73 3408EBF3 34097C73 30200073 
10500073 0000006F 
```
También se genera el fichero ejecutable binario, que se puede ver con `hd`:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/26-decode$ hd test-synth-01-decode.bin 
00000000  17 11 04 00 b7 00 04 00  ef 01 40 00 67 82 02 00  |..........@.g...|
00000010  63 02 73 00 63 12 94 00  63 44 b5 00 63 54 d6 00  |c.s.c...cD..cT..|
00000020  63 64 f7 00 63 72 18 01  03 89 29 04 03 9a 4a 04  |cd..cr....)...J.|
00000030  03 ab 0b 05 03 cc 0c 06  03 dd 0d 07 23 80 ce 09  |............#...|
00000040  23 98 ef 09 23 20 f0 0b  93 00 11 0a 93 21 22 0a  |#...# .......!".|
00000050  93 32 33 0a 93 43 44 0a  93 64 55 0a 93 75 66 0a  |.23..CD..dU..uf.|
00000060  93 16 17 00 93 57 28 00  93 58 39 40 b3 09 5a 01  |.....W(..X9@..Z.|
00000070  33 8b 8b 41 b3 1c bd 01  33 ae ee 01 b3 bf 0f 00  |3..A....3.......|
00000080  b3 40 31 00 33 d2 62 00  b3 53 94 40 33 e5 c5 00  |.@1.3.b..S.@3...|
00000090  b3 76 f7 00 0f 00 f0 0f  0f 10 00 00 73 00 00 00  |.v..........s...|
000000a0  73 00 10 00 73 98 08 34  73 a9 09 34 73 ba 0a 34  |s...s..4s..4s..4|
000000b0  73 5b 08 34 f3 eb 08 34  73 7c 09 34 73 00 20 30  |s[.4...4s|.4s. 0|
000000c0  73 00 50 10 6f 00 00 00                           |s.P.o...|
000000c8
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/26-decode$ 
```

Y también se genera el fichero desensamblado:

```asm
test-synth-01-decode.elf:     file format elf32-littleriscv

SYMBOL TABLE:
00047000 l    d  .boot	00000000 .boot
000400c8 l    d  .rodata	00000000 .rodata
000400c8 l    d  .sbss	00000000 .sbss
00040000 l    d  .reset	00000000 .reset
00040000 l    d  .text	00000000 .text
000400c8 l    d  .data	00000000 .data
000400c8 l    d  .sdata	00000000 .sdata
000400c8 l    d  .bss	00000000 .bss
00047000 l    d  .reserved	00000000 .reserved
00000000 l    d  .riscv.attributes	00000000 .riscv.attributes
00000000 l    df *ABS*	00000000 ccqciqyV.o
0004000c l       .text	00000000 etiq1
00040014 l       .text	00000000 etiq2
00040018 l       .text	00000000 etiq3
00040020 l       .text	00000000 etiq4
00040024 l       .text	00000000 etiq5
00040028 l       .text	00000000 etiq6
00040028 l       .text	00000000 etiq7
000400c4 l       .text	00000000 inf
00047000 g       .boot	00000000 __boot_end
00040000 g       *ABS*	00000000 __ram_start
000408c8 g       *ABS*	00000000 __global_pointer$
00048000 g       *ABS*	00000000 __ram_end
00040000 g       .text	00000000 __reset
00047000 g       .boot	00000000 __boot_start
00040000 g       *ABS*	00000000 __boot_load



Disassembly of section .text:

00040000 <__reset>:
   40000:	00041117          	auipc	sp,0x41
   40004:	000400b7          	lui	ra,0x40
   40008:	004001ef          	jal	gp,4000c <etiq1>

0004000c <etiq1>:
   4000c:	00028267          	jalr	tp,t0
   40010:	00730263          	beq	t1,t2,40014 <etiq2>

00040014 <etiq2>:
   40014:	00941263          	bne	s0,s1,40018 <etiq3>

00040018 <etiq3>:
   40018:	00b54463          	blt	a0,a1,40020 <etiq4>
   4001c:	00d65463          	bge	a2,a3,40024 <etiq5>

00040020 <etiq4>:
   40020:	00f76463          	bltu	a4,a5,40028 <etiq6>

00040024 <etiq5>:
   40024:	01187263          	bgeu	a6,a7,40028 <etiq6>

00040028 <etiq6>:
   40028:	04298903          	lb	s2,66(s3)
   4002c:	044a9a03          	lh	s4,68(s5)
   40030:	050bab03          	lw	s6,80(s7)
   40034:	060ccc03          	lbu	s8,96(s9)
   40038:	070ddd03          	lhu	s10,112(s11)
   4003c:	09ce8023          	sb	t3,128(t4)
   40040:	09ef9823          	sh	t5,144(t6)
   40044:	0bf02023          	sw	t6,160(zero) # a0 <__reset-0x3ff60>
   40048:	0a110093          	addi	ra,sp,161 # 810a1 <__ram_end+0x390a1>
   4004c:	0a222193          	slti	gp,tp,162
   40050:	0a333293          	sltiu	t0,t1,163
   40054:	0a444393          	xori	t2,s0,164
   40058:	0a556493          	ori	s1,a0,165
   4005c:	0a667593          	andi	a1,a2,166
   40060:	00171693          	slli	a3,a4,0x1
   40064:	00285793          	srli	a5,a6,0x2
   40068:	40395893          	srai	a7,s2,0x3
   4006c:	015a09b3          	add	s3,s4,s5
   40070:	418b8b33          	sub	s6,s7,s8
   40074:	01bd1cb3          	sll	s9,s10,s11
   40078:	01eeae33          	slt	t3,t4,t5
   4007c:	000fbfb3          	sltu	t6,t6,zero
   40080:	003140b3          	xor	ra,sp,gp
   40084:	0062d233          	srl	tp,t0,t1
   40088:	409453b3          	sra	t2,s0,s1
   4008c:	00c5e533          	or	a0,a1,a2
   40090:	00f776b3          	and	a3,a4,a5
   40094:	0ff0000f          	fence
   40098:	0000100f          	fence.i
   4009c:	00000073          	ecall
   400a0:	00100073          	ebreak
   400a4:	34089873          	csrrw	a6,mscratch,a7
   400a8:	3409a973          	csrrs	s2,mscratch,s3
   400ac:	340aba73          	csrrc	s4,mscratch,s5
   400b0:	34085b73          	csrrwi	s6,mscratch,16
   400b4:	3408ebf3          	csrrsi	s7,mscratch,17
   400b8:	34097c73          	csrrci	s8,mscratch,18
   400bc:	30200073          	mret
   400c0:	10500073          	wfi

000400c4 <inf>:
   400c4:	0000006f          	j	400c4 <inf>
```

Voy a intentar modificar el circuito de pruebas para que en los leds aparezca la primera instrucción, ya que inicialmente sale el valor 0x12. Tras apretar el botón ya sale el 0x1

SIIIII!!! Lo tengo!!!! Comienza mostrando la primera instrucción! Basta con mirar la señal de status_forwards_in que llega de fetch. Cuando es válid estonces ya podemos pasar al estado E0 del autómata para parar el pipeline y mostrarlo en los leds. Funciona muy bien. Etapa de decodificación sintetizada!!

## 27-Exe

Vamos a por la etapa de ejecución!!! Para comprobar que funciona en síntesis voy a comprobar la salida **rd_data_out** que contiene el resultado de la operación aritmética hecha. Puede ser un valor o una dirección (caso de instrucciones load). Necesito un programa de prueba sencillo, que haga diferentes operaciones (y sin riesgos de datos)

Ya tengo una primera simulación, similar a la de decode: se muestra en los leds virtuales el contador de programa de el codigo de la operación. Se comporta igual que la prueba anterior, pero ahora aplicado a la ejecución. Simulación ok!

Ha sintetizado!!!! vaaaamoss!! Pero se nota que ya le cueta un poco... tarda más... y los recursos consumidos han aumentado considerablemente:

```
Info: Device utilisation:
Info:            ICESTORM_LC:    1693/   7680    22%
Info:           ICESTORM_RAM:      25/     32    78%
Info:                  SB_IO:      19/    256     7%
Info:                  SB_GB:       7/      8    87%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Y esta primera prueba en síntesis ha funcionado! He visto los códigos de operación correctos. Voy a repetir el experimento pero mostrando los resultados de las operaciones

SIIII! Funciona!!! Perfecto!!! Vamos a por la siguiente fase: Memoria!!!

## 28-Mem

Esta fase es muy importante porque me permite conectar la cpu a la memoria wishbone, en un bus en condiciones... Además, en esta fase ya se puede hacer store... aunque no tengo claro si la escritura se retrasa al writeback o se hace ahí... si se hace, entonces ya se podría acceder a los leds, aunque para enviar un valor tengo que usar riesgo de datos (porque todavía no se puede guardar nada en los registros)

Ya empiezan los problemas. En simulación ya lo tengo: la primera versión...

Sin embargo en síntesis se me ha puesto al 200% de memoria... su puta madre...

```
Info: Device utilisation:
Info:            ICESTORM_LC:    2453/   7680    31%
Info:           ICESTORM_RAM:      64/     32   200%
Info:                  SB_IO:      19/    256     7%
Info:                  SB_GB:       8/      8   100%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```
Por la razón que sea, está usando mucha memoria para sintetizar partes... Voy a reducir la memoria...

He conseguido que sintetice, pero ahora el tamaño de ram es de 11bits: 2**11 = 2048K instrucciones

```
Info: Device utilisation:
Info:            ICESTORM_LC:    2389/   7680    31%
Info:           ICESTORM_RAM:      32/     32   100%
Info:                  SB_IO:      19/    256     7%
Info:                  SB_GB:       8/      8   100%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

OK... FUNCIONA!! pero estoy ya muy al limite... en fin.... no se si entrará la siguiente etapa
Voy a intentar solucionar el problema que hay, que empieza la instrucción en la dirección 04, en vez de 0x00... a ver si lo consigo "alinear"

Bueno, doy por validada la etapa de memoria. Pero voy a seguir haciendo pruebas. La siguiente es mostrar el valor del registro destino, igual que con el ejemplo anterior. Se debería mostrar sin problemas. Vamos a comprobarlo. OK!! Funciona! Tanto en síntesis como en simulación

Es el momento de hacer una prueba de load y store!

He hecho una prueba con el load. Este es el programa:

* **Fichero**: test-synth-03-exe-load.s

```asm
#-- Punto de entrada del programa de prueba
.global __reset
__reset:

    #-- Pruebas de load
    #-- Se lee el valor de la direccion 0x4_0000 (que es la
    #-- primera instrucción)
    #-- El objetivo es confirmar que la etapa mem lee correctamente
    #-- de la memoria
                       #-- Res
    lui x1, 0x40       #-- x1 = 0x4_0000
    lw x2, 0(x1)       #-- x2 = 000400b7


inf: j inf
```

En la síntesis, cuando se llega al pc=0x4_0004, se lee correctamente 0x0004_00B7 (en los leds se muestra el B7)

Ahora voy a probar el store. En sumulación funciona. Guardo el valor 0x4_00A0 en la dirección 0x4_00A0. Luego se lee. En simulación funciona. Voy a probar en síntesis....Si. Funciona. La cosa concuerda

Este es el programa probado:

* **Fichero**: test-synth-04-mem-store.s

```asm
.global __reset
__reset:

    #-- Pruebas de store
    #-- Se almacena el valor 0x40A0 en la direccion 0x40A0
                       #-- Res
    lui x1, 0x40       #-- x1 = 0x4_0000
    addi x2, x1, 0xA0  #-- x2 = 0x4_00A0
    sw x2, 0(x2)       #-- x2 = 000400b7

    nop
    nop

    lui x1, 0x40       #-- x1 = 0x4_0000
    addi x2, x1, 0xA0  #-- x2 = 0x4_00A0
    lw x3, 0(x2)       #-- x3 = 0x4_00A0


inf: j inf

```

Es el momento de hacer un store en los leds... a ver qué pasa... Los leds se encuentran en la dirección 0x8_0000. Lo primero es instanciar el wishbone de leds. Luego para realizar las pruebas tengo que modificar ese wishbone porque sólo puedo, de momento, escribir el valor 0x8000. Puedo hacer que los leds estén encendidos por defecto y que se apaguen con el estore

En la simulación está funcionando... Los leds se apagan!! Vamos a la síntesis... Si... parece que ha funcionado aunque hay cosas que no entiendo... bueno.. Creo que lo mejor será terminar el micro, y luego hacer las pruebas

## 29-Writeback

Vamos a por la última etapa...

# Viernes, 17-Abril-2026

## 29-Writeback

Seguimos con la simulación de la etapa de writeback... Simulación lista!!!
Este es el programa de prueba que estoy usando: Enviar el valor 0xAA al puerto de leds:

* **Fichero**: test-synth-06-wb-led.s

```asm
.global __reset
__reset:

    #-- Escritura en los LEDs
    #-- Estan en la direccion 0x20_0000  (que es la 0x8_0000) de palabra
    #-- Se escribe el valor 0xAA
    lui x1, 0x200
    addi x2, x0, 0xAA
    sw x2, 0(x1)

inf: j inf
```

Este es el resultado de la simulación:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-17-img01-sim.png)  

Podemos comprobar cómo aparece el valor 0xAA en el puerto de los leds (leds0)  
Ahora llega el momento de la verdad... pasamos a la síntesis...

Tras arreglar algunos errores debido fundamentalmente a que se usan cables antes de declararlos, ya pasa la síntesis:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ ./build.sh 
Top level design units:
    posedge_detector
    top

Build succeeded: 0 errors, 0 warnings
```

Sin embargo salen warnings en el place&route, y la síntesis se hace de manera incorrecta: Se eliminan muchos recursos y NO hay memoria...

Esto son los recursos que salen:

```
Info: Device utilisation:
Info:            ICESTORM_LC:       2/   7680     0%
Info:           ICESTORM_RAM:       0/     32     0%
Info:                  SB_IO:      19/    256     7%
Info:                  SB_GB:       0/      8     0%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Estos son algunos de los warnings que aparecen:

```
Warning: Wire top.\D7 is used but has no driver.
Warning: Wire top.\D6 is used but has no driver.
Warning: Wire top.\D5 is used but has no driver.
Warning: Wire top.\D4 is used but has no driver.
Warning: Wire top.\D3 is used but has no driver.
Warning: Wire top.\D2 is used but has no driver.
Warning: Wire top.\D1 is used but has no driver.
Warning: Wire top.\D0 is used but has no driver.
Warning: Wire top.\u_mcu.u_writeback.is_ebreak is used but has no driver.
Warning: Wire top.\u_mcu.u_writeback.is_ecall is used but has no driver.
Warning: Wire top.\u_mcu.u_writeback.is_store_fault is used but has no driver.
Warning: Wire top.\u_mcu.u_writeback.is_store_misaligned is used but has no driver.
Warning: Wire top.\u_mcu.u_writeback.is_load_fault is used but has no driver
```

Cuando ocurren estas cosas estamos ante algo problemático... ¡El infierno de las FPGAs! En la simulación la cosa funciona... pero luego en la síntesis no. Lo que voy a intentar es primero localizar estos warnings y eliminarlos. Y en función de lo que salga ya veremos cómo proceder

SIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII!!! VAMOS!!!!!!!
Joder...... ahora sí!!!!!!!! Ya ha sintetizado y se han encendido los LEDS!!!!!!!! Brutal!!!!!!

Estos son los recursos utilizados:

```
Info: Device utilisation:
Info:            ICESTORM_LC:    6919/   7680    90%
Info:           ICESTORM_RAM:      32/     32   100%
Info:                  SB_IO:      19/    256     7%
Info:                  SB_GB:       8/      8   100%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

La síntesis ha tardado bastante más tiempo... claro, ahora el rutado se complica. Y como estamos al 90%... Lo que me preocupa es que posiblemente no haya espacio para la uart ni el timer... Pero una vez que me funcione todo y tenga los programas de test, comenzamos la optimización, que yo creo que hay mucho que se puede optimizar

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ time ./build.sh 
Top level design units:
    top

Build succeeded: 0 errors, 0 warnings
Info: constrained 'LED0' to bel 'X12/Y0/io1'
Info: constrained 'LED1' to bel 'X12/Y0/io0'
Info: constrained 'LED2' to bel 'X11/Y0/io1'

[...]

Info: Program finished normally.

real    1m38.903s
user    1m40.224s
sys     0m0.527s
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$
```

Tarda casi 2 minutos en completar todo el proceso

Resumen:

* Ocupación: 90%
* Frecuencia máxima: 28.38 MHz
* Tiempo síntesis: 1m y 40s

Voy a empezar a preparar programas para probar el RISCV. Empezamos por un programa para encender un LED, que es la versión simplificada del envío del patrón 0xAA

```asm
#-- Direccion de los LEDs
.equ LEDS, 0x200000

.global __reset
__reset:

    #-- s0: Direccion de los LEDs
    li s0, LEDS

    #-- Encender led
    li t0, 1
    sw t0, (s0)

    #-- STOP!
inf: j inf
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-17-img02-ledon-alhambra-ii.png)  

Un simple led encendido. Un insignificante led verde... 

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-17-img05-ledon-iceberg.png)  

...pero tras este inocente led hay un RISCV RV32I segmentado, con interrupciones y registro de control implementados. Un total de 49 instrucciones

El efecto iceberg!!!

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-17-img03-ledon-iceberg.svg)  

En este segundo ejemplo de prueba el LED se enciende durante un segundo aproximadamente y luego se apaga:

```asm
#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Valores para las pausas
.equ _200ms, 0xC3500
.equ _250ms, 0xF4240
.equ _500ms, _250ms * 2
.equ _1s, _250ms * 4

.global __reset
__reset:

    #-- s0: Direccion de los LEDs
    li s0, LEDS

    #-- Encender led
    li t0, 1
    sw t0, (s0)

    #-- Realizar una pausa
    li t1, _1s
loop:
    beq t1,zero, cont
    addi t1, t1, -1
    j loop


    #-- Apagar LED
cont:
    sw zero, (s0)

    #-- STOP!
inf: j inf
```

Los valores mágicos para realizar la pausa se han calculado así. El tiempo que tarda el bucle (N iteracciones) es igual al número de ciclos en cada iteración dividido por la frecuencia (en hz):

$$Tiempo = (CiclosPorIteracion * N) / 12Mhz$$

El número de ciclos por iteración es aproximadamente de 3 ciclos, suponiendo 1 ciclo por instrucción. No es cierto, por hay burbujas. El tiempo exacto lo calcularemos más adelante, cuando esté validado el procesador con más ejemplos. De momentos nos vale con algo aproximado. Como en el bucle hay 3 intrucciones, tenemos que la ecuación queda así:

$$Tiempo = 3N / 12000000$$

De aquí despejamos N (El número de iteracciones):

$$N = Tiempo(s)*12000000(hz)/3 $$

Así, para tener un retardo de 250ms, tenemos que:

$$N = 0.250 * 12000000 / 3 = 1000000 = 0xf4240$$

El programa lo sintetizamos y funciona perfectamente! ¡El micro va funcionando!

## Blinky

Es el momento de hacer el blinky!!!!

He probado varios, y funcionan muy bien! Me quedo con el tiene un periodo de 200ms (semi-periodo de 100ms) porque va más rápida y da más sensación de velocidad en el procesador

```asm
#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Valores para las pausas
#-- Valores magicos calculados a partir de esta ecuacion
#--  Tiempo = ( CiclosPorIteracion ∗ Iteraciones ) / 12 Mhz
#-- La rutina usada tarda 3 ciclos por iteracción y tiene N iteraciones
#-- Tiempo = (3 * N)/12 Mhz --> N = (12_000_000*Tiempo)/3 
.equ _100ms, 0x61a80
.equ _200ms, _100ms * 2
.equ _250ms, 0xF4240
.equ _500ms, _250ms * 2
.equ _1s, _250ms * 4

#----------------------------
#-- LED PARPADEANTE
#----------------------------
#-- Pausa a realizar
.equ PAUSA, _100ms

.global __reset
__reset:

    #-- s0: Direccion de los LEDs
    li s0, LEDS

loop:
    #-- Encender led
    li t0, 1
    sw t0, (s0)

    #-- Pausa
    li a0, PAUSA
    jal delay

    #-- Apagar led
    sw zero, (s0)

    #-- Pausa de 1seg
    li a0, PAUSA
    jal delay

    j loop

#--------------------------
#-- Subrutina de delay
#-- Espera de 1seg
#--------------------------
delay:

    #-- Loop
1:
    beq a0,zero, 2f
    addi a0, a0, -1
    j 1b

    #-- Condicion de salida
2:
    ret
```

Con este programa tenemos nuestra primera rutina! y funciona!! jal/ret validados!!!

## Pila

Voy a poner en marcha la pila...   
Estoy teniendo problemas!!! las subrutinas hoja funcionan... PERO cuando meto la pila la cosa deja de funcionar...

Este es el programa que estoy usando:

```asm
#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Valores para las pausas
#-- Valores magicos calculados a partir de esta ecuacion
#--  Tiempo = ( CiclosPorIteracion ∗ Iteraciones ) / 12 Mhz
#-- La rutina usada tarda 3 ciclos por iteracción y tiene N iteraciones
#-- Tiempo = (3 * N)/12 Mhz --> N = (12_000_000*Tiempo)/3 
.equ _100ms, 0x61a80
.equ _200ms, _100ms * 2
.equ _250ms, 0xF4240
.equ _500ms, _250ms * 2
.equ _1s, _250ms * 4

#----------------------------
#-- LED PARPADEANTE
#----------------------------
#-- Pausa a realizar
.equ PAUSA, _100ms

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40400

    #-- s0: Direccion de los LEDs
    li s0, LEDS

    #-- LEDs = 1
    li t0, 1
    sw t0, (s0)

    #-- Llamar al nivel 1
    jal nivel1

    #-- Imprmir valor final
    li t0, 0x1F
    sw t0, (s0)

inf:    j inf


 nivel1:
    addi sp, sp, -16
    sw ra, 12(sp)

    li t0, 3
    sw t0, (s0)

    jal nivel2

    li t0, 0x0F
    sw t0, (s0)

    lw ra, 12(sp)
    #addi sp, sp, 16
    ret

 nivel2:
    li t0, 7
    sw t0, (s0)
    ret
```

Por las pruebas que he hecho, parece que el programa se queda en la instrucción `lw ra, 12(sp)`. O bien el sw en la RAM NO ha funcionado, o bien el lw.... Así que voy a empezar a hacer programas de prueba para comprobar load y store de manera aislada

## test-05-lw.s

Vamos a probar la lectura de variables en memoria. Este programa lee una variable de 8 bits y la manda a los leds:

```asm
.macro halt
    j .
.endm


#-- Direccion de los LEDs
.equ LEDS, 0x200000

.global __reset
__reset:

   #-- S0 -> Direccion de los leds
   li s0, LEDS

   #-- Leer variable
   la s1, var
   lw t0, (s1)  

   #-- Enviar variable a los leds
   sw t0, (s0)

   #-- STOP
   halt



   .align 4
var:
    .word 0xC3
```

Ha funcionado perfectamente. Por tanto, la lectura de variables, al menos de 8 bits, parece que funciona bien... Voy a visualizar en los leds un número de 32 bits, mostrando sus 4 bytes separados por 1 segundo. A ver qué pasa...

## test-06-show32-leds.s

El objetivo ahora es leer una variable de 32 bits y mostrarla en los leds, byte a byte, para garantizar que el lw funciona perfectamente

```asm
.macro halt
    j .
.endm


#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Valores para las pausas
#-- Valores magicos calculados a partir de esta ecuacion
#--  Tiempo = ( CiclosPorIteracion ∗ Iteraciones ) / 12 Mhz
#-- La rutina usada tarda 3 ciclos por iteracción y tiene N iteraciones
#-- Tiempo = (3 * N)/12 Mhz --> N = (12_000_000*Tiempo)/3 
.equ _100ms, 0x61a80
.equ _200ms, _100ms * 2
.equ _250ms, 0xF4240
.equ _500ms, _250ms * 2
.equ _1s, _250ms * 4

#-- Pausa a realizar
.equ PAUSA, _1s


.global __reset
__reset:

   #-- S0 -> Direccion de los leds
   li s0, LEDS

 loop:
   #-- Leer variable
   la s1, var
   lw t0, (s1)  

   #-- Enviar byte bajo de la variable a los leds
   sw t0, (s0)

   #-- Pausa
   li a0, PAUSA
   jal delay

   #-- Obtener el siguiente byte
   srli t0, t0, 8
   sw t0, (s0)

   #-- Pausa
   li a0, PAUSA
   jal delay

   #-- Mostrar byte 3
   srli t0, t0, 8
   sw t0, (s0)

   #-- Pausa
   li a0, PAUSA
   jal delay

   #-- Mostrar byte 4
   srli t0, t0, 8
   sw t0, (s0)

   #-- Pausa
   li a0, PAUSA
   jal delay

   #-- Repetir
   j loop

   #-- STOP
   halt

#--------------------------
#-- Subrutina de delay
#-- Espera de 1seg
#--------------------------
delay:

    #-- Loop
 1:
    beq a0,zero, 2f
    addi a0, a0, -1
    j 1b

    #-- Condicion de salida
 2:
    ret



   .align 4
var:
    .word 0xAA55FF01
```

¡Funciona perfectamente! Por los leds vemos los 4 bytes. Asi que confirmado. El lw funciona perfectamente!!!

## test-07-sw.s

Vamos a probar la instrucción sw en memoria. Voy a modificar el ejemplo anterior para sacar por los leds otra secuencia. La idea es escribir con sw un valor de 32-bits en la variable. Luego se lee y se muestra en los leds. Es la prueba de que el store ha funcionado...

Estoy probando con este ejemplo...

```asm
.macro halt
    j .
.endm


#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Valores para las pausas
#-- Valores magicos calculados a partir de esta ecuacion
#--  Tiempo = ( CiclosPorIteracion ∗ Iteraciones ) / 12 Mhz
#-- La rutina usada tarda 3 ciclos por iteracción y tiene N iteraciones
#-- Tiempo = (3 * N)/12 Mhz --> N = (12_000_000*Tiempo)/3 
.equ _100ms, 0x61a80
.equ _200ms, _100ms * 2
.equ _250ms, 0xF4240
.equ _500ms, _250ms * 2
.equ _1s, _250ms * 4

#-- Pausa a realizar
.equ PAUSA, _1s


.global __reset
__reset:

   #-- S0 -> Direccion de los leds
   li s0, LEDS

   #-- Escribir un valor en la variable
   la s1, var
   li t0, 0xC0300C03
   sw t0, (s1)

 loop:
   #-- Leer variable
   la s1, var
   lw t0, (s1)  

   #-- Enviar byte bajo de la variable a los leds
   sw t0, (s0)

   #-- Pausa
   li a0, PAUSA
   jal delay

   #-- Obtener el siguiente byte
   srli t0, t0, 8
   sw t0, (s0)

   #-- Pausa
   li a0, PAUSA
   jal delay

   #-- Mostrar byte 3
   srli t0, t0, 8
   sw t0, (s0)

   #-- Pausa
   li a0, PAUSA
   jal delay

   #-- Mostrar byte 4
   srli t0, t0, 8
   sw t0, (s0)

   #-- Pausa
   li a0, PAUSA
   jal delay

   #-- Repetir
   j loop

   #-- STOP
   halt

#--------------------------
#-- Subrutina de delay
#-- Espera de 1seg
#--------------------------
delay:

    #-- Loop
 1:
    beq a0,zero, 2f
    addi a0, a0, -1
    j 1b

    #-- Condicion de salida
 2:
    ret

   .align 4
var:
    .word 0xAA55FE02
```

Lo he probado 2 veces, con diferentes valores de la variable... y parece que el SW NO FUNCIONA!

Voy a simplificar el ejemplo, a ver qué pasa...

## test-08-sw.s

Este ejemplo de store NO funciona:

```asm
.macro halt
    j .
.endm


#-- Direccion de los LEDs
.equ LEDS, 0x200000

.global __reset
__reset:

   #-- S0 -> Direccion de los leds
   li s0, LEDS

   #-- S1 -> Direccion de la variable
   la s1, var

   #-- Escribir valor en variable
   li t0, 0x01
   sw t0, (s1)

   #-- Leer variable
   lw t1, (s1)  

   #-- Mostrar variable en los leds
   sw t1, (s0)

   #-- STOP
   halt

   .align 4
var:
    .word 0xFF
```

El valor 0x01 se escribe en var. Luego se lee var y se manda a los LEDs. El resultado esperado es que se encienda sólo 1 led, pero lo que ocurre es que se encienden todos (es el valor que tiene la variable sin modificar). Conclusión: ¡El store en memoria NO funciona!. 

Tenemos el bug localizado en la instrucción sw: En concreto en el módulo de acceso a memoria: whishbone_ram.sv y memory.sv. Lo tenemos cercado, pero hay que localizarlo!

# Sábado, 18-Abril-2026

## En busca del bug en sw

Primero vamos a ver qué ocurre en la simulación... y vemos que tampoco funciona. Esto son muy buenas noticias!!! Significa que de momento NO estamos en el infierno de las FPGAs!

Para que sea más fácil encontrar el error moy a modificar el programa anterior para usar registros hardware, en vez de los de la abi:

* **Fichero**: test-09-sw.s

```asm
.macro halt
    j .
.endm


#-- Direccion de los LEDs
.equ LEDS, 0x200000

.global __reset
__reset:

   #-- x1 -> Direccion de los leds
   li x1, LEDS

   #-- x2 -> Direccion de la variable
   la x2, var

   #-- Escribir valor en variable
   li x3, 0x01
   xori x0, x0, 0
   ori x0, x0, 0
   andi x0, x0, 0
   sw x3, (x2)

   xori x0, x0, 0
   ori x0, x0, 0
   andi x0, x0, 0

   #-- Leer variable
   lw x4, (x2)  

   #-- Mostrar variable en los leds
   sw x4, (x1)

   #-- STOP
   halt

   .align 4
var:
    .word 0xFF
```

Utiliza las instrucciones xori, ori y andi sin operandos para separar partes importantes de la simulación, y asegurarme que no hay riesgos de datos ni otros efectos colaterales que puedan afectar...

VAAAAAAAAMOS!!!!! Este ejemplo ya funciona!!! Es posible que tenga efectos secundarios, por lo que ahora tengo que volver a probar los ejemplos anteriores, pero el sw ya funciona tanto en simulación como en síntesis!!!

El problema estaba en la escritura en la memoria, que estaba medio ciclo retrasada. La señal wen se ponía a uno a la vez que se hacia la escritura. Esto es porque usan relojes diferentes

Voy a ir para a trás probando los ejemplos anteriores para asegurarme que no se ha jodido nada...

* ✅Test-09-sw.s
* ✅Test-08-sw.s
* ✅test-07-sw.s
* ✅test-01-ledon.s
* ✅test-02-ledoff-delay.s
* ✅test-03-blinky.s
* ✅test-05-lw.s
* ✅test-06-show32-leds.s

## Pila

Volvemos ahora al programa original que ha destapado este bug: La pila. Reproduzco de nuevo aquí el programa:

* **Fichero**: test-04-stack.s

```asm
#-- Direccion de los LEDs
.equ LEDS, 0x200000

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40400

    #-- s0: Direccion de los LEDs
    li s0, LEDS

    #-- LEDs = 1
    li t0, 1
    sw t0, (s0)

    #-- Llamar al nivel 1
    jal nivel1

    #-- Imprmir valor final
    li t0, 0x1F
    sw t0, (s0)

inf:    j inf


 nivel1:
    addi sp, sp, -16
    sw ra, 12(sp)

    li t0, 3
    sw t0, (s0)

    jal nivel2

    li t0, 0x0F
    sw t0, (s0)

    lw ra, 12(sp)
    addi sp, sp, 16
    ret

 nivel2:
    li t0, 7
    sw t0, (s0)
    ret
```

SIIIIIIIIIIIIIIIIIIIIII!!! Ahora ya funciona!!!!!! YA TENEMOS PILA!!!!!

## Probando icebram

La herramienta icebram permite "inyectar" el contenido de las memorias directamente en el bitstream, evitando el tener que re-sintetizar todo el diseño cada vez que se cambia el firmware. Es muy rápido!

Yo conocía icebram pero hasta ahora NO lo había utilizado. Lo acabo de poner en marcha y estoy muy impresionado!

Para ponerlo en marcha primero hay que generar un fichero de memoria con valores aleatorios. Es lo que utilizará icebram para detectar dónde se encuentra la memoria en el bitstream. Ejecutamos este comando:

```bash
apio raw -- icebram -g  32 2048 > init.mem
```
El 32 indica que la memoria tiene anchura de 32 bits, y que consta de 2048 palabras (de 32-bits)

Ahora sintetizamos el procesador. Este es el proceso largo, que tarda casi 2 minutos:

```bash 
./build.sh
```

Esto nos genera el fichero hardware.asc con el bitstream (en ascii). Está en el directorio _build/default

Ahora es cuando viene el nuevo flujo de trabajo (El antiguo se puede seguir usando igual: ./asm.sh, ./build.sh y ./upload.sh)

* Cargamos el Blinky:
```bash
./asm2.sh test-03-blinky
./build2.sh 
./upload2.sh
```

¡Y listo! En unos pocos segundos ya lo tenemos!!!!!

Voy a cargar todos los ejemplos que tengo hasta ahora para verificar que funciona perfectamente este nuevo flujo

LISTO!!! WOW!! ES MUY RAPIDO!!!!!!!!

## test-10-seq1

Este programa genera una secuencia en los leds, usando la subrutina play_seq. Es la comprobación definitiva de que la pila funciona!. Esta secuencia (u otra generada con la misma funcion) es la que utilizaré para indicar que se han pasado todos los tests unitarios...

## test-11-seq2

Esta es otra secuencia... PERO se ha refactorizado para tener todo en fichero .h y .s que se incluyen. No se hace linkado, de momento. El programa queda así:

```asm
.include "so.h"
.include "stack.h"
.include "delay.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000


.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- s0 -> Direccion de los leds
    li s0, LEDS

    li a0, 0x5555AAAA  #-- Secuencia
    li a1, _100ms      #-- Pausa
    li a2, 3           #-- Repeticiones
    jal play_seq

    li t0, 0xFF
    sw t0, (s0)

    #-- STOP
    halt


#----- Dependencias
.include "delay.s"
.include "seq.s"
```

Recuerdo el flujo de trabajo para su generación:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ ./asm2.sh test-11-seq2.s 

• Ensamblando:
/opt/riscv32i/lib/gcc/riscv32-unknown-elf/12.2.0/../../../../riscv32-unknown-elf/bin/ld: warning: test-11-seq2.elf has a LOAD segment with RWX permissions

• Desensamblado: test-11-seq2.dis
• Ejecutable binario: test-11-seq2.bin
• Ejecutable verilog: test-11-seq2.mem

(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ ./build2.sh && ./upload2.sh 
Exito!

empty
Board default cable overridden with ft2232
Can't read iSerialNumber field from FTDI: considered as empty string
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Parse file DONE
JEDEC ID: 0xef4016
Detected: Winbond W25Q32 64 sectors size: 32Mb
00000000 00000000 00000000 00
start addr: 00000000, end_addr: 00030000
Erasing: [==================================================] 100.00%
Done
Writing: [==================================================] 100.00%
Done
Verifying write (May take time)
Reading: [==================================================] 100.00%
Done
Reset and Wait for CDONE:
Done
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$
```

## test-12-assert

Es el momento de empezar con las pruebas unitarias. Voy a reuitilizar las funciones que ya tenía hechas para el laboratorio de arquitectura, disponibles en esta sesión: https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L16:-Practica-6%E2%80%904

Ya tenemos la macro ASSERT_EQUAL para comprobar si un registro tiene el valor correcto. Si es así, se pasa al siguiente test. Cuando se terminan todos con éxito se muestra una secuencia en los leds

PERO si un test falla, se indica su número en los leds y se entra en un bucle infinito

```asm
.include "so.h"
.include "stack.h"
.include "delay.h"
.include "assert.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000


.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- s0 -> Direccion de los leds
    li gp, LEDS

    #-- Prueba de assert
    #-- Si falla se muestra 1 en los leds (numero de test fallado)
    li t0, 0xAA
    ASSERT_EQUAL t0, 0xAA, 1


    #-- Test pasado con exito
    #-- Mostrar una secuencia
    li a0, 0x5555AAAA  #-- Secuencia
    li a1, _100ms      #-- Pausa
    li a2, 10           #-- Repeticiones
    jal play_seq

    #-- Terminar con todos los leds encendidos
    li t0, 0xFF
    sw t0, (gp)

    #-- STOP
    halt


#----- Dependencias
.include "assert.s"
.include "delay.s"
.include "seq.s"
```

He cambiado el encendido de los leds... Ahora se usa el registro gp en vez de s0. Esto rompe los ejemplos anteriores... ¡Cuidado!

## test-13-ops.s

Es el momento de portar el programa de test ops.s del Hades, usado en simulación, para la síntesis...
Para ver cuánto ocupa se usa este comando:

```
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ /opt/riscv32i/bin/riscv32-unknown-elf-size -x test-13-ops.elf 
   text    data     bss     dec     hex filename
  0x2ec     0x0  0x1000    4844    12ec test-13-ops.elf
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$
```

Sigo implementando los tests... uno a uno... de momento los pasa todos!! :-)

He llegado hasta los tests de la ALU. Luego me quedo ya sin memoria:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ /opt/riscv32i/bin/riscv32-unknown-elf-size -x test-13-ops.elf
   text    data     bss     dec     hex filename
  0x704     0x0  0x1000    5892    1704 test-13-ops.elf
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$
```

El resto de pruebas las pongo en otro fichero

## test-14-ops2

Pasa todos los test!! Los únicos que no se ha probado son los de las interrupciones externas, porque no tengo ningún periférico, todavía, que genere estas interrupciones. Tendría que meter el periférico de `test`, pero de momento como hay poco espacio no lo pongo

## test-15-forwarding

Vamos a migrar ahora los tests de forwarding: los que se encuentran en el fichero forwarding.s

Listo! He creado los programas test-16-forwarding2, test-17-forwarding3 y test-18-forwarding4
## test-19-trap

Funcionan todas las trap! Salvo las interrupciones del temporizador y externas, que no se han probado

## Test unitarios en simulación

La idea ahora es estudiar el wishbone-test para ver cómo se hacen los tests en simulación en el hades-v, y hacer que también funcionen en la síntesis

# Domingo, 19-Abril-2026

## Test unitarios en simulación

Ya tengo implementado en el testbench (top_tb.sv) la detección de si pasan los tests o no. Cuando se produce un error en los leds se escribe el número de test. Esto se detecta en el test bench y se muestra en rojo. Si el número que se escribe es mayor a 0x40, entonces se supone que se han pasado todos los tests ok, y se escribe un mensaje en verde

Para probarlo tenemos el test-20 que falla. Hay que ejecutar esto:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ ./asm.sh test-20-test.s

• Ensamblando:
/opt/riscv32i/lib/gcc/riscv32-unknown-elf/12.2.0/../../../../riscv32-unknown-elf/bin/ld: warning: test-20-test.elf has a LOAD segment with RWX permissions

• Desensamblado: test-20-test.dis
• Ejecutable binario: test-20-test.bin
• Ejecutable verilog: test-20-test.mem

(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$
```

Y ahora lo simulamos:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ ./sim.sh 
make: Entering directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback/obj_dir'
make: Nothing to be done for 'default'.
make: Leaving directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback/obj_dir'


* Error! Falla Test  3
- top_tb.sv:78: Verilog $finish

(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ 
```

Con el script `test-sim.sh` se pasan todos los tests

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ ./test-sim.sh
─────────────────────────────────────────────────────
➡️  Probando: test-12-assert.s
─────────────────────────────────────────────────────

• Ensamblando:
/opt/riscv32i/lib/gcc/riscv32-unknown-elf/12.2.0/../../../../riscv32-unknown-elf/bin/ld: warning: test-12-assert.elf has a LOAD segment with RWX permissions

• Desensamblado: test-12-assert.dis
• Ejecutable binario: test-12-assert.bin
• Ejecutable verilog: test-12-assert.mem

make: Entering directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback/obj_dir'
make: Nothing to be done for 'default'.
make: Leaving directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback/obj_dir'


Todos los tests pasados
================================
=========== EXITO! =============
================================
- top_tb.sv:78: Verilog $finish

[...]

─────────────────────────────────────────────────────
➡️  Probando: test-19-trap.s
─────────────────────────────────────────────────────

• Ensamblando:
/opt/riscv32i/lib/gcc/riscv32-unknown-elf/12.2.0/../../../../riscv32-unknown-elf/bin/ld: warning: test-19-trap.elf has a LOAD segment with RWX permissions

• Desensamblado: test-19-trap.dis
• Ejecutable binario: test-19-trap.bin
• Ejecutable verilog: test-19-trap.mem

make: Entering directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback/obj_dir'
make: Nothing to be done for 'default'.
make: Leaving directory '/home/obijuan/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback/obj_dir'


Todos los tests pasados
================================
=========== EXITO! =============
================================
- top_tb.sv:78: Verilog $finish
```

## Puerto serie

Es el momento de meter el puerto serie wishbone, a ver si cabe... ojalá! Porque con el puerto serie ya se pueden hacer muchísimas cosas...

En simulación ya está listo, aunque no se ha probado todavía. Vamos a por lo importante: la síntesis!

De momento parece que la cosa va... Estos son los recursos ocupados:

```
Info: Device utilisation:
Info:            ICESTORM_LC:    7266/   7680    94%
Info:           ICESTORM_RAM:      32/     32   100%
Info:                  SB_IO:      21/    256     8%
Info:                  SB_GB:       8/      8   100%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Ha tardado más tiempo en el rutado, pero ¡se ha conseguido! Voy a preparlos para funcionar con icebram.... resintetizo!

Se hace con estos comandos:

```bash
cp icebram.mem init.mem
time ./build.sh
```

El primero es para meter los valores aleatorios en la memoria, y que icebram los pueda localizar. Una vez que se sintetice ya puedo inyectar los ejemplos directamente en el bitstream para hacer pruebas rápidas

```
real    3m16.985s
user    3m19.721s
sys     0m0.784s
```
La dirección de palabra de la uart, en el whishbone es 0x8_4000. La desplazamos dos bits a la izquierda y obtenemos la dirección de byte de la uart, que es: 0x21_0000

Este es el ejemplo a probar. Envía una 'A' al arrancar y luego muestra en los leds la secuencia de éxito usada en las pruebas anteriores

* **Fichero**: test-21-uart-tx.s
```asm
.include "so.h"
.include "stack.h"
.include "delay.h"
.include "assert.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Direccion de la UART
.equ UART, 0x210000


.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- tp -> Direccion de la UART
    li tp, UART

    #-- Envio de un byte a la UART
    li t0, 'A'
    sw t0, (tp)


#------------------------------------
#-- TESTs pasado con exito
#------------------------------------

    #-- Mostrar una secuencia
    li a0, 0x5555AAAA  #-- Secuencia
    li a1, _100ms      #-- Pausa
    li a2, 20           #-- Repeticiones
    jal play_seq

    #-- Terminar con todos los leds encendidos
    li t0, 0xFF
    sw t0, (gp)

    #-- STOP
    halt

#----- Dependencias
.include "assert.s"
.include "delay.s"
.include "seq.s"
```

¡¡FUNCIONA!! Cada vez que se aprieta el botón de reset se envía el carácter `A`.... ¡VAAAAAAMOS!!!

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-19-img01-gtkterm.png)  

## test-23-uart-putchar.s

En este ejemplo se crea la función `putchar` encapsulada en el fichero `io-uart.s` y se imprime la palabra "HOLA" carácter a carácter

```asm
.include "so.h"
.include "stack.h"
.include "delay.h"
.include "assert.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Direccion de la UART
.equ UART, 0x210000

#<--------- TX STATUS ---------> <-------- RX STATUS ---------> 
#|           31...24           |||          23...16           ||
#| 31-27|   26   |  25 |  24   ||| 23-19|   18  |  17 |  16   ||
#| xxxxx|TX_EMPTY|TX_IE|TX_ERR ||| xxxxx|RX_FULL|RX_IE|RX_ERR ||

#<----------> <- BUFFER ->
#|  15...8  |||  7...0   |
#| 15-----8 ||| 7------0 |
#| xxxxxxxx |||  BUFFER  |

#-- Máscaras de acceso a los bits
#-- Bit Ready del transmisor
.equ TX_EMPTY, 0x04000000  

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- tp -> Direccion de la UART
    li tp, UART


    #----- Enviar caracteres individuales
	li a0, 'H'
	jal putchar
	
	li a0, 'O'
	jal putchar
	
	li a0, 'L'
	jal putchar
	
	li a0, 'A'
	jal putchar

#------------------------------------
#-- TESTs pasado con exito
#------------------------------------

    #-- Mostrar una secuencia
    li a0, 0x5555AAAA  #-- Secuencia
    li a1, _100ms      #-- Pausa
    li a2, 20           #-- Repeticiones
    jal play_seq

    #-- Terminar con todos los leds encendidos
    li t0, 0xFF
    sw t0, (gp)

    #-- STOP
    halt


#----- Dependencias
.include "io-uart.s"
.include "assert.s"
.include "delay.s"
.include "seq.s"
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-19-img02-gtkterm.png)  

## test-24-uart-puts

Utilizamos la función `puts` de la biblioteca stdio creada en este curso: https://github.com/myTeachingURJC/2019-20-LAB-AO/wiki/L17:-Practica-6%E2%80%905

```asm
.include "so.h"
.include "stack.h"
.include "delay.h"
.include "assert.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Direccion de la UART
.equ UART, 0x210000

#<--------- TX STATUS ---------> <-------- RX STATUS ---------> 
#|           31...24           |||          23...16           ||
#| 31-27|   26   |  25 |  24   ||| 23-19|   18  |  17 |  16   ||
#| xxxxx|TX_EMPTY|TX_IE|TX_ERR ||| xxxxx|RX_FULL|RX_IE|RX_ERR ||

#<----------> <- BUFFER ->
#|  15...8  |||  7...0   |
#| 15-----8 ||| 7------0 |
#| xxxxxxxx |||  BUFFER  |

#-- Máscaras de acceso a los bits
#-- Bit Ready del transmisor
.equ TX_EMPTY, 0x04000000  

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- tp -> Direccion de la UART
    li tp, UART

    #-- Imprimir una cadena
	la a0, msg1
	jal puts
    

#------------------------------------
#-- TESTs pasado con exito
#------------------------------------

    #-- Mostrar una secuencia
    li a0, 0x5555AAAA  #-- Secuencia
    li a1, _100ms      #-- Pausa
    li a2, 20           #-- Repeticiones
    jal play_seq

    #-- Terminar con todos los leds encendidos
    li t0, 0xFF
    sw t0, (gp)

    #-- STOP
    halt




#----- Dependencias
.include "io-uart.s"
.include "stdio.s"
.include "assert.s"
.include "delay.s"
.include "seq.s"


    .data
msg1:  .string "Hola Mundo!\n"
```
Este es el resultado:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-19-img03-gtkterm.png)  

## test-25-puts-error

Este ejemplo NO FUNCIONA. Se imprimen dos cadenas seguidas... y por la razón que sea sólo se imprime la primera... No se encienden tampoco los leds... parece que "PETA" por alguna razón que hay que investigar...

```asm
.include "so.h"
.include "stack.h"
.include "delay.h"
.include "assert.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Direccion de la UART
.equ UART, 0x210000

#<--------- TX STATUS ---------> <-------- RX STATUS ---------> 
#|           31...24           |||          23...16           ||
#| 31-27|   26   |  25 |  24   ||| 23-19|   18  |  17 |  16   ||
#| xxxxx|TX_EMPTY|TX_IE|TX_ERR ||| xxxxx|RX_FULL|RX_IE|RX_ERR ||

#<----------> <- BUFFER ->
#|  15...8  |||  7...0   |
#| 15-----8 ||| 7------0 |
#| xxxxxxxx |||  BUFFER  |

#-- Máscaras de acceso a los bits
#-- Bit Ready del transmisor
.equ TX_EMPTY, 0x04000000  

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- tp -> Direccion de la UART
    li tp, UART

    #-- Imprimir una cadena
	la a0, msg1
	jal puts

    #-- Imprimir otra cadena
    la a0, msg2
    jal puts
    

#------------------------------------
#-- TESTs pasado con exito
#------------------------------------

    #-- Mostrar una secuencia
    li a0, 0x5555AAAA  #-- Secuencia
    li a1, _100ms      #-- Pausa
    li a2, 20           #-- Repeticiones
    jal play_seq

    #-- Terminar con todos los leds encendidos
    li t0, 0xFF
    sw t0, (gp)

    #-- STOP
    halt




#----- Dependencias
.include "io-uart.s"
.include "stdio.s"
.include "assert.s"
.include "delay.s"
.include "seq.s"


    .data
msg1:  .string "Hola Mundo!\n"
msg2:  .string "Test...\n"
```

Mi sospecha es que se produce una excepción... tengo que investigarlo...

# Lunes, 20-Abril-2026

## test-26-wait-rx

Seguimos poniendo en marcha el puerto serie. Vamos a por la recepción. Nos quedamos a que se reciba un carácter, y cuando ocurre incrementamos un contador que se muestra en los leds

```asm
.include "so.h"
.include "stack.h"
.include "delay.h"
.include "assert.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Direccion de la UART
.equ UART, 0x210000

#<--------- TX STATUS ---------> <-------- RX STATUS ---------> 
#|           31...24           |||          23...16           ||
#| 31-27|   26   |  25 |  24   ||| 23-19|   18  |  17 |  16   ||
#| xxxxx|TX_EMPTY|TX_IE|TX_ERR ||| xxxxx|RX_FULL|RX_IE|RX_ERR ||

#<----------> <- BUFFER ->
#|  15...8  |||  7...0   |
#| 15-----8 ||| 7------0 |
#| xxxxxxxx |||  BUFFER  |

#-- Máscaras de acceso a los bits
#-- Bit Ready del transmisor
.equ TX_EMPTY, 0x04000000  
.equ RX_FULL,  0x00040000

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- tp -> Direccion de la UART
    li tp, UART

    #-- s0: Contador de caracteres recibidos
    li s0, 1

 wait_rx:
	#-- Leer el registro de estado del receptor
	lw t0, (tp)
	
	#-- Aislar el bit RX_FULL
    li t1, RX_FULL
	and t0, t0, t1
	
	#-- Si el bit es 0, no se ha recibido ningun caracter
	#-- (el receptor NO está listo)
	#-- repetimos la accion hasta que se ponga a 1
	beq t0, zero, wait_rx
    
    #-- Incrementar contador de caracteres recibidos
    addi s0, s0, 1

    #-- Mostrar el contador en los leds
    sw s0, (gp)

    j wait_rx
```

Este ejemplo funciona perfectamente. Se puede cómo el contador de los leds se incrementa con cada pulsación en el terminal

## test-27-rx-char

Ahora vamos a hacer lo mismo, pero leyendo el carácter recibido y mostrándolo en los leds.... PERO... aquí es donde empiezan los problemas........ no se muestra el carácter en los leds... están todos apagados... algo no estoy haciendo bien, o algo no funciona...

He añadido un bit alternante en el bit de mayor peso del carácter recibido, para comprobar que hay actividad y que no se ha producido una excepción. Con los caracteres recibidos este bit cambia. Hay actividad, pero NO se lee el carácter recibido....

Tengo que comprobar primero en simulación, a ver qué pasa... En simulación tampoco funciona... esto es un alivio porque de momento NO estamos en el infierno de las FPGAs... Parece que el problema es que lo estoy leyendo todo de golpe: el registro de estatus y el carácter. Al leerlo el buffer se pone a cero de nuevo y el flag también. Voy a leer mediante bytes...

Haciendo lectura de bytes sí que funciona en simulación. Se lee el carácter 0xFF y se ve en los leds... vamos a probar en la síntesis... SIIIIIIIIII FUNCIONA!!!! BUG SOLUCIONADO!!!!!

Dejo el ejemplo aquí como referencia:

```asm
.include "so.h"
.include "stack.h"
.include "delay.h"
.include "assert.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Direccion base de la UART
.equ UART_BASE, 0x210000

#-- Offset de los registros de la UART
.equ UART_DATA, 0x0
.equ UART_RXSTATUS, 0x2
.equ UART_TXSTATUS, 0x3

#-- Registro de status del receptor
#<-------- RX STATUS ---------> 
#|          23...16           ||
#| 23-19|   18  |  17 |  16   ||
#| xxxxx|RX_FULL|RX_IE|RX_ERR ||
.equ RX_FULL, 0x4
.equ RX_IE, 0x2
.equ RX_ERR, 0x1

#-- Registro de status del transmisor
#<--------- TX STATUS ---------> 
#|           31...24           ||
#| 31-27|   26   |  25 |  24   ||
#| xxxxx|TX_EMPTY|TX_IE|TX_ERR ||
.equ TX_EMPTY, 0x40
.equ TX_IE, 0x20
.equ TX_ERR, 0x10


.global __reset
__reset:

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- tp -> Direccion de la UART
    li tp, UART_BASE

 wait_rx:
	#-- Leer el registro de estado del receptor
	lb t0, UART_RXSTATUS(tp)
	
	#-- Aislar el bit RX_FULL
	andi t0, t0, RX_FULL
	
	#-- Si el bit es 0, no se ha recibido ningun caracter
	#-- (el receptor NO está listo)
	#-- repetimos la accion hasta que se ponga a 1
	beq t0, zero, wait_rx
    
    #-- Leer el caracter recibido
    lb t1, UART_DATA(tp)

    #-- Mostrar caracter recibido en los leds
    sw t1, (gp)

    j wait_rx
```

## test-28-uart-echo

Es el momento de hacer el típico ejemplo del eco para juntar la transmisión con la recepción. Aprovecho para refactorizar y llevarme las funciones a io-uart.s

```asm
.include "so.h"
.include "stack.h"
.include "delay.h"
.include "assert.h"
.include "io-uart.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000


.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- tp -> Direccion de la UART
    li tp, UART_BASE


    #-- Imprimir mensaje
    li a0, 'O'
    jal putchar

    li a0, 'K'
    jal putchar

    li a0, '\n'
    jal putchar

loop:

    #-- Esperar a que se reciba un caracter
    jal getchar

    #-- Mostrar caracter recibido en los leds
    sb a0, (gp)

    #-- Hacer eco!
    jal putchar

    j loop


#--- Dependencias
.include "io-uart.s"
```

Funciona perfectamente!! vaaaamos!!!! Lo estoy probando con el terminal serie de visual estudio

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-20-img01-vscode-serial.png)  

## test-29-stdio

Vamos a poner en marcha la biblioteca stdio para imprimir y leer cadenas. Sin embargo sigue existiendo ese bug que hace que no pueda imprimir dos cadenas seguidas. Este programa falla:

```asm
.include "so.h"
.include "stack.h"
.include "delay.h"
.include "assert.h"
.include "io-uart.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000


.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- tp -> Direccion de la UART
    li tp, UART_BASE


    #-- Imprimir mensaje
    la a0, msg1
    jal puts

    la a0, msg2
    jal puts
    

loop:

    #-- Esperar a que se reciba un caracter
    jal getchar

    #-- Mostrar caracter recibido en los leds
    sb a0, (gp)

    #-- Hacer eco!
    jal putchar

    j loop


#--- Dependencias
.include "io-uart.s"
.include "stdio.s"

.data
msg1: .string "OK!\n"
msg2: .string "Test...\n"
```

En la consola se imprimie OK! y el salto de linea, pero luego ya no hace nada más. Intuyo que se produce una excepción, pero no lo tengo claro. Vamos a descubrir qué está pasando...

Primero vemos el tamaño del programa, por si estuviese desbordando o algo:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ ./size.sh test-29-stdio.elf 

• Calculando tamaño:
   text    data     bss     dec     hex filename
   0xc8    0x10  0x1000    4312    10d8 test-29-stdio.elf

(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$
```
De tamaño está bien. El segmento de datos tiene 16 bytes. Las cadenas ocupan 14 bytes (incluyendo los 0s...) Voy a visualizar los datos en el fichero ejecutable

Los datos los puedo ver en el ejecutable:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$ hd test-29-stdio.bin 
00000000  37 11 04 00 13 01 01 80  b7 01 20 00 37 02 21 00  |7......... .7.!.|
00000010  17 05 00 00 13 05 85 0b  ef 00 c0 07 13 85 51 80  |..............Q.|
00000020  ef 00 40 07 ef 00 40 05  23 80 a1 00 ef 00 80 02  |..@...@.#.......|
00000030  6f f0 5f ff 83 02 32 00  93 f2 42 00 e3 8c 02 fe  |o._...2...B.....|
00000040  67 80 00 00 83 02 22 00  93 f2 42 00 e3 8c 02 fe  |g....."...B.....|
00000050  67 80 00 00 13 01 01 ff  23 26 11 00 23 20 a1 00  |g.......#&..# ..|
00000060  ef f0 5f fd 03 25 01 00  23 00 a2 00 83 20 c1 00  |.._..%..#.... ..|
00000070  13 01 01 01 67 80 00 00  13 01 01 ff 23 26 11 00  |....g.......#&..|
00000080  ef f0 5f fc 03 05 02 00  83 20 c1 00 13 01 01 01  |.._...... ......|
00000090  67 80 00 00 13 01 01 ff  23 26 11 00 23 20 81 00  |g.......#&..# ..|
000000a0  13 04 05 00 03 05 04 00  63 08 05 00 ef f0 9f fa  |........c.......|
000000b0  13 04 14 00 6f f0 1f ff  03 24 01 00 83 20 c1 00  |....o....$... ..|
000000c0  13 01 01 01 67 80 00 00  4f 4b 21 0a 00 54 65 73  |....g...OK!..Tes|
000000d0  74 2e 2e 2e 0a 00 00 00                           |t.......|
000000d8
(apio) obijuan@JANEL:~/Develop/Learn-System-Verilog/wiki/log/examples/29-writeback$
```

Según veo en el fichero desensamblado las etiquetas se corresponden con estas direcciones:

```asm
000400c8 l       .data	00000000 msg1
000400cd l       .data	00000000 msg2
```

La dirección de msg2 no está alineada. Eso no debería influir para nada. Pero lo voy a probar para descartarlo. ok. Probado y descartado. Se sigue produciendo el problema

He reducido el programa al mínimo, y parece que NO está relacionado con la uart. Este programa falla. Debería sacar por los leds 0xFF, pero NO llega. Muere antes:

```asm
.include "so.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

.global __reset
__reset:

    #-- gp -> Direccion de los leds
    li gp, LEDS

    li t0, 1
    sb t0, (gp) #-- Encender el led 0

    #-- Obtener direccion mensaje
    la a0, msg2
    lb t0, (a0)  #-- PETA!
   
    li t0, 0xFF
    sb t0, (gp)

    halt


.data
msg1: .string "OK!\n"

.align 4
msg2: .string "Test...\n"
```

BUG ENCONTRADO!!!!!  wow!! Este era compliado!!!

Lo que he hecho ha sido reducir el código al mínimo:

```asm
.include "so.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

.global __reset
__reset:

    la a0, msg2
    lb t0, (a0) 
   
    #-- gp -> Direccion de los leds
    li gp, LEDS

    li t0, 0xFF
    sb t0, (gp)

    halt


.data
msg1: .string "OK!\n"

.align 4
msg2: .string "Test...\n"
```

Este código NO funciona. He mirado el código desensamblado: `test-29-stdio.dis`:

```asm
test-29-stdio.elf:     file format elf32-littleriscv

SYMBOL TABLE:
00047000 l    d  .boot	00000000 .boot
00040018 l    d  .rodata	00000000 .rodata
0004003c l    d  .sbss	00000000 .sbss
00040000 l    d  .reset	00000000 .reset
00040000 l    d  .text	00000000 .text
00040020 l    d  .data	00000000 .data
0004003c l    d  .sdata	00000000 .sdata
0004003c l    d  .bss	00000000 .bss
00047000 l    d  .reserved	00000000 .reserved
00000000 l    d  .riscv.attributes	00000000 .riscv.attributes
00000000 l    df *ABS*	00000000 ccwBBrhW.o
00200000 l       *ABS*	00000000 LEDS
00040030 l       .data	00000000 msg2
00040020 l       .data	00000000 msg1
00047000 g       .boot	00000000 __boot_end
00040000 g       *ABS*	00000000 __ram_start
00040818 g       *ABS*	00000000 __global_pointer$
00048000 g       *ABS*	00000000 __ram_end
00040000 g       .text	00000000 __reset
00047000 g       .boot	00000000 __boot_start
00040000 g       *ABS*	00000000 __boot_load



Disassembly of section .text:

00040000 <__reset>:
   40000:	81818513          	addi	a0,gp,-2024 # 40030 <msg2>
   40004:	00050283          	lb	t0,0(a0)
   40008:	002001b7          	lui	gp,0x200
   4000c:	0ff00293          	li	t0,255
   40010:	00518023          	sb	t0,0(gp) # 200000 <LEDS>
   40014:	0000006f          	j	40014 <__reset+0x14>
```

Ahí he visto la primera intrucción:  `addi a0,gp,-2024`, que **usa el registro gp!!!**. Es un registro que NO está inicializado. Le he preguntado a la IA y me ha dicho que la inicialización se hace en el ctr.s (que YO no estoy usando). Existe un modo de compilación, que se llama **relaxation** en el que se usa el registro gp como base para acceder a todas las variables. Así es más rápido. Pero como estoy a muy bajo nivel, yo NO quiero eso, sino que quiero tener el control total yo.  Para eliminar ese modo y que NO se usa el registro gp, hay que compilar con el flag  `-mno-relax`. Lo añado al script de compilación y... ¡FUNCIONA!

Este es el código nuevo que se genera:

```asm
Disassembly of section .text:

00040000 <__reset>:
   40000:	00000517          	auipc	a0,0x0
   40004:	03050513          	addi	a0,a0,48 # 40030 <msg2>
   40008:	00050283          	lb	t0,0(a0)
   4000c:	002001b7          	lui	gp,0x200
   40010:	0ff00293          	li	t0,255
   40014:	00518023          	sb	t0,0(gp) # 200000 <LEDS>
   40018:	0000006f          	j	40018 <__reset+0x18>
```

¡Ahora ya no se usa el gp en la primera instrucción! Lo uso yo más adelante para acceder al led, pero no lo pose automáticamente el compilador!!!

Ahora probamos el programa original que NO funcionaba... y ahora SIIIII!!!! Ya salen los dos mensajes en la consola, y luego se entra en el modo eco, donde se puede escribir. Este es el resultado:

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-20-img02-vscode-serial.png)  

## test-30-csr-mscratch

Vamos a trabajar ahora con los CSRs. Aprovechamos para probarlos y de paso aprender bien su funcionamiento y las instrucciones utilizadas. En este primer ejemplo se escribe un valor en mscratch y luego se lee. En los registros t1 y t2 tenemos las dos lecturas conesecutvas del mscratch. La primera es 0, y la según 0xAA, que es el valor que le hemos metido. Estos valores se muestran por los leds alternativamente

```asm
.include "so.h"
.include "delay.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000


.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    # -- Valor a escribir en mscratch	
	li t0, 0xAA
	
	#-- Ejecucion de la transaccion atomica
	csrrw t1, mscratch, t0

    #-- Ahora t1 = 0 (que es lo que tenia mscratch inicialmente)
	
	#-- Ahora volvemos a leer, en t2, y 
	#-- escribimos el valor 00 usando el registro zero (x0)
	
	csrrw t2, mscratch, zero

    #-- t2 = 0xAA

    #--- Mostrar alternativamente en los leds los valores de t1 y t2

loop:
    #-- Mostrar t1 en los leds
    sb t1, (gp)

    li a0, _1s  #-- Esperar 1 segundo
    jal delay

    #-- Mostrar t2 en los leds
    sb t2, (gp)
    li a0, _1s  #-- Esperar 1 segundo
    jal delay

    #-- Repetir
    j loop

#-- Dependencias
.include "delay.s"
```
## test-31-csr-mscratch2

Este es un ejemplo de escritura y lectura del registro mscratch usando las pseudoinstrucciones csrw and csrr:

```asm
.include "so.h"
.include "delay.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000


#-- Ejemplo de uso de la instruccion csrw 

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    # -- Escribir valor en mscratch
	li t0, 0xC3
	csrw mscratch, t0

loop:
    #-- Leer valor de mscratch en t1
    csrr t1, mscratch

    #-- Mostrar valor leido en los leds
    sb t1, (gp)

    j loop

#-- Dependencias
.include "delay.s"
```

## test-32-mcycle.s

Vamos a probar ahora el registro mcycle. Este es el programa de pruebas:

```asm
.include "so.h"
.include "delay.h"
.include "leds.h"

.global __reset
__reset:

    # -- Leer los ciclos iniciales en t0
	#-- (0 ciclos)
	csrr t0, mcycle
    nop
    csrr t1, mcycle
    nop
    csrr t2, mcycle

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

loop:
    #-- Mostrar ciclos en los leds
    LEDSR t0
    DELAY1S

    LEDSR t1
    DELAY1S

    LEDSR t2
    DELAY1S

    j loop

    halt

#-- Dependencias
.include "delay.s"
```

El valor inicial, tras la ejecución de la primera instrucción son 5 ciclos. Claro, es lo que tarda cada una de las fases de la instrucción. Los siguientes valores son 6 y 7: un ciclo por instrucción. Esto cuadra perfectamente... transcurrida la latencia inicial (5 ciclos) el resto de instrucciones se realizan en 1 ciclo (la mayoría)

## test-33-mcycle-chrono

Ejemplo de uso del registro mcycle para cronometrar. Este bucle tarda exactamente 39 ciclos

```asm
.include "so.h"
.include "delay.h"
.include "leds.h"

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- Leer ciclos iniciales
    csrr t0, mcycle

    #-- Realizar un bucle
	li a0, 10
wait:
	addi a0, a0, -1
	bgt a0, zero, wait
	
	#-- Leer ciclos finales
	csrr t1, mcycle

    #-- Calcular ciclos transcurridos
    sub t2, t1, t0
	
	#-- Mostrar valor en los leds
    sb t2, 0(gp)

    halt

#-- Dependencias
.include "delay.s"
```

## test-34-exception.s

Vamos a empezar a probar las excepciones, y aprovechamos para aprender sobre el tema. Este programa genera una excepción, y como no se atiende, deja de funcionar. Los leds nunca se encienden...

```asm
.include "so.h"
.include "delay.h"
.include "leds.h"

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- Generamos una excepcion
	#-- Lectura de lectura NO alineada
	#-- Runtime exception at 0x00400000: 
	#-- Load address not aligned to word boundary 0x00000001
	lw zero, 1(zero)
	
    #-- Los leds NUNCA se encienden...
	LEDSI 0xFF

    halt

#-- Dependencias
.include "delay.s"
```

## test-35-exception-led.s

Este es un ejemplo de manejo de las excepciones. Se cambia el vector de interrupción y se fuerza una excepción. En su rutina de atención enviamos el valor 1 a los leds y paramos

Si no se generase la excepción, se encenderían todos los leds

```asm
.include "so.h"
.include "delay.h"
.include "leds.h"

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

   	#--- Configuracion de la rutina de atencion
	#--- a la interrupcion
	la t0, servicio
	csrw mtvec, t0
			
	#-- Generamos una excepcion
	#-- El programa salta a ejecutar servicio
	lw zero, 1(zero)
	
    #-- Los leds NUNCA se encienden...
	LEDSI 0xFF

	halt
	
#------------------------------------------
#-- Rutina de atencion a la interrupcion
#------------------------------------------
servicio:

    #-- Encender el led0
	li t0, 1
    sb t0, 0(gp)

    #-- Nunca terminar
    halt

#-- Dependencias
.include "delay.s"
```

Al ejecutarlo vemos cómo se enciende el led0. Sabemos que la excepción se ha producido

## test-36-exception-mret

Este código genera la excepcion, pone un valor en los leds durante un segundo y luego retorna de la excepción a la instrucción siguiente a la que lo causo, donde se muestra otro patrón en los leds y se confirma que ha retornado

El registro mepc contiene la dirección de la instrucción que ha causado la excepción. Por ello se incrementa para apuntar a la siguiente. La instrucción mret salta a la dirección indicada por mepc, y sale de la excepción

```asm
.include "so.h"
.include "delay.h"
.include "leds.h"

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

   	#--- Configuracion de la rutina de atencion
	#--- a la interrupcion
	la t0, servicio
	csrw mtvec, t0
			
	#-- Generamos una excepcion
	#-- El programa salta a ejecutar servicio
	lw zero, 1(zero)
	
    #-- Secuencia final... hemos retornado de la excepcion
	LEDSI 0xFF

	halt
	
#------------------------------------------
#-- Rutina de atencion a la interrupcion
#------------------------------------------
servicio:

    #-- Encender el led0
	li t0, 3
    sb t0, 0(gp)

    #-- Esperar un segundo
    DELAY1S

    #-- mepc apunta a la instruccion que genero la excepcion
    csrr t0, mepc

    #-- Apuntar a la siguiente instruccion a la que genero la excepcion
    addi t0, t0, 4

    #-- Guardar valor en mepc
    csrw mepc, t0

    #-- Retornar
    mret

#-- Dependencias
.include "delay.s"
```

## test-37-exception-mux

En este ejemplo se divide la rutina de atención a la interrupción entre excepciones e interrupciones. La de interrupciones se deja para el próximo apartado. En este, cuando llega la excepción se muestra su código en los leds y se hace parpadear el bit de mayor peso, para indicar que estamos en una excepción. Se queda en bucle infinito

```asm
.include "so.h"
.include "delay.h"
.include "leds.h"

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

   	#--- Configuracion de la rutina de atencion
	#--- a la interrupcion
	la t0, servicio
	csrw mtvec, t0
			
	#-- Generamos una excepcion
	#-- El programa salta a ejecutar servicio
	lw zero, 1(zero)
	
    #-- Secuencia final... hemos retornado de la excepcion
	LEDSI 0xFF

	halt
	
#------------------------------------------
#-- Rutina de atencion a la interrupcion
#------------------------------------------
servicio:

    #-- Determinar la causa de la trap
    #-- 1o: Leer la causa de la trap
    csrr t0, mcause

    #-- Si bit 31 es 1, es una interrupcion. 
    #-- Si bit 31 es 0, es una excepcion
    blt t0, zero, servicio_interrupt

    #-- Es una excepcion!!!
    #-- NO guardamos s0 en pila porque nunca se retorna...
    mv s0, t0
    
    #-- Mostrar la causa en los leds
    sb s0, 0(gp)

loop:
    #-- Hacemos parpadear el led de mayor peso para indicar que 
    #-- ha ocurrido una excepcion
    DELAY100ms

    #-- Cambiar de estado el bit de mayor peso
    xori s0, s0, 0x80
    sb s0, 0(gp)  #-- LEDs!

    #-- Repetir....
    j loop


#--------------------------------------------
#-- Rutina de atencion a las interrupciones
#--------------------------------------------
servicio_interrupt:

    #-- Mostrar la causa en los leds
    sb t0, 0(gp)

    halt


#-- Dependencias
.include "delay.s"
```

El código que se muestra en los leds es el 4, que se corresponde con Direccion no alineada en instruccion Load, que efectivamente es el caso

## test-38-int-button

Vamos a probar las interrupciones externas. Por hardware tengo de momento conectadas a la externa la int. de la uart y el pulsador SW1. Voy a usar ese pulsador para comprobar si la interrupción llega

```asm
.include "so.h"
.include "delay.h"
.include "leds.h"

#--- Registro MIE: INTERRUPT ENABLE
.equ MIE_MEIE, 11  #-- Bit: Machine External Interrupt Enable
.equ MIE_MEIE_MASK, (1 << MIE_MEIE)  #-- Mascara para activa el bit

#--- Registre MSTATUS
.equ MSTATUS_MIE, 3  #-- Bit: Machine Interrupt Enable
.equ MSTATUS_MIE_MASK, (1 << MSTATUS_MIE)  #-- Mascara para activa el bit

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- Valor inicial a mostrar en leds
    li t0, 0xaa
    sb t0, 0(gp)  #-- LEDs!

   	#--- Configuracion de la rutina de atencion
	#--- a la interrupcion
	la t0, servicio
	csrw mtvec, t0

    #-- Habilitar las interrupciones externas
    li t0, MIE_MEIE_MASK
    csrs mie, t0

    #-- Habilitar las interrupciones a nivel global
    li t0, MSTATUS_MIE_MASK
    csrs mstatus, t0

    #-- Esperar a que ocurra la interrupcion
    halt

	
#------------------------------------------
#-- Rutina de atencion a la interrupcion
#------------------------------------------
servicio:

    #-- Determinar la causa de la trap
    #-- 1o: Leer la causa de la trap
    csrr t0, mcause

    #-- Si bit 31 es 1, es una interrupcion. 
    #-- Si bit 31 es 0, es una excepcion
    blt t0, zero, servicio_interrupt


#-------------------------------------------------
#-- Rutina de atencion a las excepciones
#-------------------------------------------------
servicio_excepcion:
    #-- Es una excepcion!!!
    #-- NO guardamos s0 en pila porque nunca se retorna...
    mv s0, t0
    
    #-- Mostrar la causa en los leds
    sb s0, 0(gp)

loop:
    #-- Hacemos parpadear el led de mayor peso para indicar que 
    #-- ha ocurrido una excepcion
    DELAY100ms

    #-- Cambiar de estado el bit de mayor peso
    xori s0, s0, 0x80
    sb s0, 0(gp)  #-- LEDs!

    #-- Repetir....
    j loop


#--------------------------------------------
#-- Rutina de atencion a las interrupciones
#--------------------------------------------
servicio_interrupt:

    #-- Mostrar la causa en los leds
    sb t0, 0(gp)

    halt


#-- Dependencias
.include "delay.s"
```
¡Funciona perfecto! Inicialmente en los leds sale el patrón 0xAA. Al apretar SW1 se produce la interrupción y se salta a la rutina de atención. Detecta que es debido a la int y no una excepción y salta al modulo correspondiente. Ahí se escribe el código en los leds. El código es el 11, que se corresponde precisamente con una interrupción externa. ¡Vaaaamos!!

## test-39-int-uart-rx

Interrupción de carácter recibido. Cada vez que se recibe un carácter se lanza la interrupción. El flag de interrupción se quita al leer el carácter del receptor

```asm
.include "so.h"
.include "delay.h"
.include "leds.h"
.include "io-uart.h"

#--- Registro MIE: INTERRUPT ENABLE
.equ MIE_MEIE, 11  #-- Bit: Machine External Interrupt Enable
.equ MIE_MEIE_MASK, (1 << MIE_MEIE)  #-- Mascara para activa el bit

#--- Registre MSTATUS
.equ MSTATUS_MIE, 3  #-- Bit: Machine Interrupt Enable
.equ MSTATUS_MIE_MASK, (1 << MSTATUS_MIE)  #-- Mascara para activa el bit

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- tp -> Direccion base de la UART
    li tp, UART_BASE

    #-- Valor inicial a mostrar en leds
    li t0, 0xaa
    sb t0, 0(gp)  #-- LEDs!

   	#--- Configuracion de la rutina de atencion
	#--- a la interrupcion
	la t0, servicio
	csrw mtvec, t0

    #-- Habilitar las interrupciones del receptor de la UART
    li t0, RX_IE
    sb t0, UART_RXSTATUS(tp)

    #-- Habilitar las interrupciones externas
    li t0, MIE_MEIE_MASK
    csrs mie, t0

    #-- Habilitar las interrupciones a nivel global
    li t0, MSTATUS_MIE_MASK
    csrs mstatus, t0

    #-- Inicializar contador de interrupciones externas
    li s0, 0

    #-- Esperar a que ocurra la interrupcion
    halt

	
#------------------------------------------
#-- Rutina de atencion a la interrupcion
#------------------------------------------
servicio:

    #-- Determinar la causa de la trap
    #-- 1o: Leer la causa de la trap
    csrr t0, mcause

    #-- Si bit 31 es 1, es una interrupcion. 
    #-- Si bit 31 es 0, es una excepcion
    blt t0, zero, servicio_interrupt


#-------------------------------------------------
#-- Rutina de atencion a las excepciones
#-------------------------------------------------
servicio_excepcion:
    #-- Es una excepcion!!!
    #-- NO guardamos s0 en pila porque nunca se retorna...
    mv s0, t0
    
    #-- Mostrar la causa en los leds
    sb s0, 0(gp)

loop:
    #-- Hacemos parpadear el led de mayor peso para indicar que 
    #-- ha ocurrido una excepcion
    DELAY100ms

    #-- Cambiar de estado el bit de mayor peso
    xori s0, s0, 0x80
    sb s0, 0(gp)  #-- LEDs!

    #-- Repetir....
    j loop


#--------------------------------------------
#-- Rutina de atencion a las interrupciones
#--------------------------------------------
servicio_interrupt:

    #-- Incrementar contador de interrupciones
    addi s0, s0, 1

    #-- Mostrar contador en los leds
    sb s0, 0(gp)

    #-- Leer el dato recibido
    #-- Esto borra el flag de interrupcion
    lb t0, UART_DATA(tp)

    #-- Retornar
    mret


#-- Dependencias
.include "delay.s"
```

## test-40-int-uart-tx

Interrupciones de transmisor vacío. Se envía un carácter, y cuando finaliza su transmisión se genera una interrupción. En la rutina de atención a la interrupción se vuelve a enviar el siguiente carácter. Se muestra un contador en los leds (y se hace una pausa)

```asm
.include "so.h"
.include "delay.h"
.include "leds.h"
.include "io-uart.h"
.include "stack.h"

#--- Registro MIE: INTERRUPT ENABLE
.equ MIE_MEIE, 11  #-- Bit: Machine External Interrupt Enable
.equ MIE_MEIE_MASK, (1 << MIE_MEIE)  #-- Mascara para activa el bit

#--- Registre MSTATUS
.equ MSTATUS_MIE, 3  #-- Bit: Machine Interrupt Enable
.equ MSTATUS_MIE_MASK, (1 << MSTATUS_MIE)  #-- Mascara para activa el bit

.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- tp -> Direccion base de la UART
    li tp, UART_BASE

    #-- Valor inicial a mostrar en leds
    li t0, 0xaa
    sb t0, 0(gp)  #-- LEDs!

   	#--- Configuracion de la rutina de atencion
	#--- a la interrupcion
	la t0, servicio
	csrw mtvec, t0

    #-- Habilitar las interrupciones del transmisor de la UART
    li t0, TX_IE
    sb t0, UART_TXSTATUS(tp)

    #-- Habilitar las interrupciones externas
    li t0, MIE_MEIE_MASK
    csrs mie, t0

    #-- Habilitar las interrupciones a nivel global
    li t0, MSTATUS_MIE_MASK
    csrs mstatus, t0

    #-- Inicializar contador de interrupciones externas
    li s0, 0

    #-- Transmitir un caracter para generar la interrupcion
    PUTCHARI 'A'

    #-- Esperar a que ocurra la interrupcion
    halt

	
#------------------------------------------
#-- Rutina de atencion a la interrupcion
#------------------------------------------
servicio:

    #-- Determinar la causa de la trap
    #-- 1o: Leer la causa de la trap
    csrr t0, mcause

    #-- Si bit 31 es 1, es una interrupcion. 
    #-- Si bit 31 es 0, es una excepcion
    blt t0, zero, servicio_interrupt


#-------------------------------------------------
#-- Rutina de atencion a las excepciones
#-------------------------------------------------
servicio_excepcion:
    #-- Es una excepcion!!!
    #-- NO guardamos s0 en pila porque nunca se retorna...
    mv s0, t0
    
    #-- Mostrar la causa en los leds
    sb s0, 0(gp)

loop:
    #-- Hacemos parpadear el led de mayor peso para indicar que 
    #-- ha ocurrido una excepcion
    DELAY100ms

    #-- Cambiar de estado el bit de mayor peso
    xori s0, s0, 0x80
    sb s0, 0(gp)  #-- LEDs!

    #-- Repetir....
    j loop


#--------------------------------------------
#-- Rutina de atencion a las interrupciones
#--------------------------------------------
servicio_interrupt:

    #-- Incrementar contador de interrupciones
    addi s0, s0, 1

    #-- Mostrar contador en los leds
    sb s0, 0(gp)

    #-- Enviar un nuevo caracter para borrar el flag de interrupcion
    PUTCHARI 'A'

    DELAY1S

    #-- Retornar
    mret


#-- Dependencias
.include "delay.s"
.include "io-uart.s"
```

¡Funciona! Ya tengo la uart al 100%. Funciona todo! Es el momento de pasar a lo siguiente

## Timer

Es el momento de implementar el temporizador (si cabe). La hora de la verdad...

oooooooohhhhhh! No cabe :-(

```
Info: Device utilisation:
Info:            ICESTORM_LC:    7776/   7680   101%
Info:           ICESTORM_RAM:      32/     32   100%
Info:                  SB_IO:      21/    256     8%
Info:                  SB_GB:       8/      8   100%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Ocupa el 101%... así que no hay más remedio que multiplexar recursos... De momento quiero incluir el temporizador para probarlo, y comprobar que funciona ok

He quitado el temporizador, y al sintetizar algo ha fallado y no he podido cargar programas. Así que he ido para atrás en el repo y ya lo tengo en marcha. Así que el siguiente paso, dado que ya funciona todo bastante bien, es encapsular todas las fases en la cpu... La voy a meter en un directorio nuevo, y empiezo desde nuevo... Cuando lo tenga todo encapsulado y probado, vuelvo a la carga con el timer

## CPU

Ya tengo la cpu lista. Estoy añadiendo programas de prueba:

* ledon.s
* blinky.s
* echo.s
* menu.s
* interrupt-echo-blinky.s

# Martes, 21-Abril-2026

## Buttons

He añadido el wishbone de los botones, y en principio ha sintetizado ok

```
Info: Device utilisation:
Info:            ICESTORM_LC:    7328/   7680    95%
Info:           ICESTORM_RAM:      32/     32   100%
Info:                  SB_IO:      21/    256     8%
Info:                  SB_GB:       8/      8   100%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```
Aunque tarda mucho más en sintetizar (no lo he cronometrado)

FUNCIONA!!!

Lo he probado con este programa:

* **Fichero**: buttons-leds.s

```asm
.include "so.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Direccion de los pulsadores
.equ BUTTONS,0x204000

.global __reset
__reset:

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- s0 -> Direccion de los pulsadores
    li s0, BUTTONS

    #-- Bucle principal
 loop:

    #-- Leer los pulsadores
    lb t0, (s0)

    #-- Enviar estado pulsadores a los leds
    sb t0, (gp)

    #-- Repetir
    j loop

    halt
```

En el bucle principal lee los pulsadores y los muestra en los leds

## Timer

Es el momento de probar el timer. Quitamos la uart y metemos el timer en su posicion. Esta es la configuración 1: mcu1. Tenemos un timer, leds y los pulsadores (además de la ram, claro)

De momento está sintetizando, y el diseño cabe!!

```
Info: Device utilisation:
Info:            ICESTORM_LC:    7386/   7680    96%
Info:           ICESTORM_RAM:      32/     32   100%
Info:                  SB_IO:      21/    256     8%
Info:                  SB_GB:       8/      8   100%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Ahora está con el rutado... siii! Ha sintetizado! Estoy repitiendo el proceso con el contenido aleatorio de la memoria, y además aprovecho para cronometrarlo

He hecho una primera prueba de lectura del registro de status que contiene el valor 0x53 (83): Son los ns que dura un ciclo. Lo he sintetizado y sale ese número correctamente en los leds!

Este es el ejemplo que muestra en los leds el temporizador (se descartan los 18 bits de menor peso, para poder verlo en acción)

```asm
.include "so.h"
.include "timer.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

.global __reset
__reset:

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- Direccion basel del timer
    li s0, TIMER

 loop:
    #-- Leer temporizador
    lw t0, MTIME(s0)

    #-- Eliminar los 18 bits de menor peso
    srli t0, t0, 18

    #-- Observar los bits del 18 al 25
    sw t0, (gp)

    #-- Repetir
    j loop
```

¡¡Funciona!!

El siguiente ejemplo es usar las interrupciones. El ejemplo es `timer-int.s`. Mediante interrupciones se muestra en los LEDs un contador de 6 bits, que se incrementa cada 100ms. El bucle principal muestra en los 2 LEDs de mayor peso el estado de los pulsadores SW1 y SW2. Todo concurrentemente. ¡¡Funciona!!

# Miércoles, 22-Abril-2026

## Display de 7 segmentos

Voy a poner en marcha el wishbone-segments, adaptado a controlar 2 displays de 7 segmentos

La simulación ya funciona. Vamos a por la síntesis:

```
Info: Device utilisation:
Info:            ICESTORM_LC:    7133/   7680    92%
Info:           ICESTORM_RAM:      32/     32   100%
Info:                  SB_IO:      21/    256     8%
Info:                  SB_GB:       8/      8   100%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Listo!!! Ya lo tengo funcionando

* **Fichero**: disp7-test1.s

```asm
.include "so.h"

#-- Direccion de los displays de 7 segmentos
.equ DISPLAY, 0x20c000

#-- Constantes para sacar los digitos en el display
.equ CERO,   0x3F
.equ UNO,    0x06
.equ DOS,    0x5B
.equ TRES,   0x4F
.equ CUATRO, 0x66
.equ CINCO,  0x6D
.equ SEIS,   0x7D
.equ SIETE,  0x07
.equ OCHO,   0x7F
.equ NUEVE,  0x6F

.global __reset
__reset:

    #-- s0 -> Dirección de los displays de 7 segmentos
    li s0, DISPLAY

    #-- Enviar digitos a los displays
    li t0, TRES  #-- Digito para el display derecho
    li t1, SIETE  #-- Digito para el display izquierda

    #-- Colocar en el byte de mayor peso
    slli t1, t1, 8

    #-- Construir media palabra con los 2 digitos a enviar
    add t0, t0, t1

    #-- Mostrar digitos en los displays
    sw t0, (s0)

    halt
```

Muestra perfectamente el número 73 en el display! moooola!!!!!

![](https://github.com/Obijuan/Learn-System-Verilog/blob/main/wiki/log/images/2026-04-22-img01-display-7-seg.png)  

En el fichero `disp7-counter.s` tengo implementado un contador (no tiempo real). Funciona muy bien!!

```asm
.include "so.h"
.include "stack.h"
.include "delay.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Direccion de los displays de 7 segmentos
.equ DISPLAY, 0x20c000

#-- Constantes para sacar los digitos en el display


.global __reset
__reset:

    #-- Inicializar la pila
    li sp, 0x40800

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- s0 -> Dirección de los displays de 7 segmentos
    li s0, DISPLAY

    #-- Contador BCD de 2 digitos
    li s1, 0x99

    #-- Test
    li t0, 0xaa

loop:
    
    #-- Incrementar contador BCD
    mv a0, s1
    jal inc_bcd2
    mv s1, a0

    #-- Convertir de BCD a 7 segmentos
    jal bcd2seg

    #-- Mostrar digitos bcd en display
    sw a0, (s0)

    #-- Esperar
    DELAY100ms

    #-- Repetir
    j loop


#------------------------------------------------------------
#-- inc_bcd2
#--
#--  Incrementar el contador bcd de 2 digitos
#--
#--  ENTRADAS:
#--    -a0: Contador bcd
#--
#--  SALIDAS:
#--    -a0: Contador bcd incrementado
#------------------------------------------------------------
inc_bcd2:

    #-- Obtener bcd 0
    and t0, a0, 0x0F

    #-- Obtener bcd 1
    and t1, a0, 0xF0
    srli t1, t1, 4

    #---- Incrementar bcd 0
    addi t0, t0, 1

    #--- Comprobar si hemos llegado a 10
    li t2, 10
    blt t0, t2, inc_bcd2_end

    #--- Digito 0 vuelve a 0
    mv t0, zero

    #---- Incrementar bcd 1
    addi t1, t1, 1

    #-- Comprobar si ha llegado a 10
    blt t1, t2, inc_bcd2_end

    #-- Digito 1 vuelve a 0
    mv t1, zero

inc_bcd2_end:
    #-- Mergear los dos digitos bcd
    slli t1, t1, 4
    or a0, t1, t0
    ret

#-------------------------------------------------------------------------
#-- bcd2seg: Convertir un numero bcd de 2 digitos a su representacion
#-- en un display de 7 segmetnos
#--
#-- Entradas:
#--   a0: 2 Digitos BCD
#--
#-- Salida:
#--   a0: Salida para el display
#-------------------------------------------------------------------------
    #-- Tabla de conversion BCD --> 7 seg
    .data
tabla:
    .byte 0x3F  #-- Digito 0
    .byte 0x06  #-- Digito 1
    .byte 0x5B  #-- Digito 2
    .byte 0x4F  #-- Digito 3
    .byte 0x66  #-- Digito 4
    .byte 0x6D  #-- Digito 5
    .byte 0x7D  #-- Digito 6
    .byte 0x07  #-- Digito 7
    .byte 0x7F  #-- Digito 8
    .byte 0x6F  #-- Digito 9

    .text
bcd2seg:

    #-- Direccion base de la tabla
    la t0, tabla

    #-- a1: Digito BCD 1
    andi a1, a0, 0xF0  #-- Obtener bcd 1
    srli a1, a1, 4

    #-- a0: Digito BCD 0
    andi a0, a0, 0xF

    #-- Codificar digito 0
    add t1, t0, a0
    lb a0, 0(t1)

    #-- Codificar digito 1
    add t1, t0, a1
    lb a1, 0(t1)

    #-- Combinar a1 y a0
    slli a1, a1, 8
    or a0, a1, a0

    ret

#----- Dependencias
.include "delay.s"
```

## Switches

Voy a meter el último periférico por el wishbone: los switches

Listo! Ya lo tengo tanto en simulación como en síntesis:

```asm
Info: Device utilisation:
Info:            ICESTORM_LC:    7144/   7680    93%
Info:           ICESTORM_RAM:      32/     32   100%
Info:                  SB_IO:      21/    256     8%
Info:                  SB_GB:       8/      8   100%
Info:           ICESTORM_PLL:       0/      2     0%
Info:            SB_WARMBOOT:       0/      1     0%
```

Este es el programa de pruebas: el estado de los switches se envía a los leds

* **Fichero**: switches-leds.s

```asm
.include "so.h"

#-- Direccion de los LEDs
.equ LEDS, 0x200000

#-- Direccion de los switches
.equ SWITCHES, 0x208000


.global __reset
__reset:

    #-- gp -> Direccion de los leds
    li gp, LEDS

    #-- s0 -> Direccion de los switches
    li s0, SWITCHES

    #-- Bucle principal
 loop:

    #-- Leer los switches
    lb t0, (s0)

    #-- Enviar estado switches a los leds
    sb t0, (gp)

    #-- Repetir
    j loop

    halt
```

Funciona perfecto!!!

Este es el tiempo que ha tardado la síntesis:

```
real    2m33.336s
user    2m34.520s
sys     0m0.743s
```

# Jueves, 23-Abril-2026

## Siguientes pasos

La síntesis para la Alhambra-II (Ice40) la doy por terminada. Hay que pasar a lo siguiente. Tenía pensado meterme con el bootloade, pero en la Alhambra-II tengo muy poca memoria, y el bootloader la verdad es que no es necesario porque las 2KB de memoria se insertan muy bien en el propio bitstream (y muy rápido!), por lo que no merece la pena

Ahora voy a mergear los resultdos en el repo de hades-v para que los evalúe persephone. Y continuaré en ese repo para poner en marcha la síntesis con vivado y hacer pruebas en la basys-3, dado que para la medalla de oro son las herramientas que vamos a utilizar


## TODO
* Mergear los ficheros .sv del hades-v en el repo de hades-v para que los evalue persephone
* Bootloader!
* Conseguir tarjeta basys-3
* Instalar vivado
* Poner en marcha el sistema completo en la basis-3
* Programas de ejemplo...
* Probar herramientas libres con la basys-3
* Sintetizar hades-v con herramientas libres
* Pruebas de hades-v en la ecp5 (radiona)




