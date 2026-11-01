---
title: "Bare metal STM32 programming with custom linker script"
date: 2026-10-22T01:00:00+05:30
images:
  - "display.jpg.jpeg"
draft: false
toc: true
categories: ["Development"]
description: "Lets make a LED Blink example fro STM32 black pill using bare metal register level programming and a custom linker script and startup code"
keywords: ["systems programming", "embedded programming", "embedded systems", "bare metal", "raw registers", "linker script", "startup code", "interrupt service routine vector table", "LED blink"]
---
Lets make a bare metal STM32 LED blink example with a custom linker script and startup code without any use of CubeIDE or CubeMX.

<!--more-->

## Introduction

Most embedded tutorials begin with the same ritual: open the vendor IDE, click "New Project," tick a few boxes, and watch a few thousand lines of generated code appear. A moment later, an LED blinks. It works, but you haven't learned how.

Who decided where your code lives in memory? What actually runs before `main()`? How does the chip know where to find its first instruction? In the generated-project workflow, the answers sit in files you never opened: a startup script, a linker script, a handful of HAL headers. You're standing on a foundation you've never looked at.

In this post I blink an LED with my **STM32 Black Pill** with none of that. There's no HAL, no CubeMX and no IDE. I wrote the **linker script** and the **startup code** myself and built it all with just the ARM GCC toolchain and a Makefile. It's the "hello world" of embedded systems, built from the ground up. Along the way we'll look at the vector table, the memory map, how `.text`, `.data` and `.bss` get placed in Flash and RAM, and what happens in the first few microseconds after reset.

**Why learn this?**

- **You'll finally understand what the toolchain is doing.** 
- **Debugging gets easier.** Hard faults, stack overflows, and corrupted globals are less scary when you know where everything lives and who initializes it.
- **It transfers everywhere.** Vendors and chips change, but the concepts (vector tables, reset handlers, section placement) are the same on any Cortex-M part, and the same ideas carry over to firmware work and reverse engineering.
- **You stay in control.** When a library misbehaves or your code doesn't fit in memory, you can fix it rather than guess.

If you've only ever used generated projects, this is a good way to see what's under the hood.
We will first make a bare metal blink code and then write the startup code and linker script to compile and flash our code.
### Hardware required
1. An STM32 black pill
2. 2 male to male jumper wires
3. an LED
4. a Breadtboard
5. a ST-link V2 debugger or a usb-c cable

### Documents mentioned
1. The STM32 F401 reference manual or `rm-0368`
2. The GNU linker manual

### further readings
1. [memfault's bare metal c](https://interrupt.memfault.com/blog/zero-to-main-1)
2. [memfault's demystifying firmware linker scripts](https://interrupt.memfault.com/blog/how-to-write-linker-scripts-for-firmware)
## Bare Metal Blink

To blink an external LED using bare metal programming on a STM32, You need to be able to do the following things
1. Enable the clock signal for the pin you want to power the LED with
2. Set the `GPIO` pin in output mode
3. Set and Reset the output of that pin continuously to make a blinking effect

The pin that we are going to use in this example to power our LED is **Port B Pin 13**. So lets discuss how can we do this

### Enabling clock signal

To enable the clock signal we use `RCC` (Reset and Clock Configuration). In the `rm0368` document, we can see that in the *section 6.3* there are many `RCC` registers. However the one we need is `RCC AHB1` peripheral clock enable register or the `RCC_AHB1ENR`register.
![1.jpg](1.jpg.jpeg)

In section 2.3 (Memory Map) we can find the base of `RCC` i.e `0x40023800`
![](2.jpg.jpeg)

And in the section 6.3.9 we can find that the offset of  `RCC_AHB1ENR` is `0x30`. In the same section we can find that *bit 1* is used to enable the IO port B.

So we can define the memory address of `RCC_AHB1ENR` using this C definition and can enable the clock signal for our pin by setting its bit to 1:
```c
#define RCC_AHB1ENR     (volatile uint32_t *)(0x40023800 + 0x30)
*RCC_AHB1ENR |= (1u << 1);
```


### Set the pin in output mode

In the same memory map section we can find that the base of `GPIOB` is `0x40020400`. To set `GPIOB` to output mode we will need the GPIO port mode register or `GPIOx_MODER`. In the section 8.4.1 we can see that its offset is `0x00` and that there are 2 bits assigned for each pin. So for our *pin 13*, we will need bits 26 and 27 (1 indexed). 
![](3.jpg.jpeg)

We will need to set the pin in General purpose output mode.

We can do this using a similar C definition and then first clear the bits to erase any previous configuration and then set them
```c
#define GPIOB_MODER     (volatile uint32_t *)(0x40020400)
*GPIOB_MODER &= ~(3u << 26);    // first clear it
*GPIOB_MODER |= (1u << 26);     // then set it
```


### Blink the LED

To Blink our LED we will need to continuously set and reset the power supply at port B pin 13 and to do this we will need GPIO port bit set/reset register or `GPIOx_BSRR` which is at the offset `0x18`

In section 8.4.7 we can see that bit 0 to bit 15 are used to set the pin and bit 16 to bit 31 is used to reset the bit.
![](4.jpg.jpeg)

We will continuously set and reset the bits followed by a small delay to blink our LED

We will again use a similar definition and then set and reset the bit in an infinite loop
```c
#define GPIOB_BSRR      (volatile uint32_t *)(0x40020400 + 0x18)
while (1) {
    *GPIOB_BSRR = (1u << (13 + 16));   // resets the pin
    delay();
    *GPIOB_BSRR = (1u << 13);          // sets the pin
    delay();
}
```

### whole blink code

This will be our combined C code:
```c
#include <stdint.h>

#define RCC_AHB1ENR     (volatile uint32_t *)(0x40023800 + 0x30)
#define GPIOB_MODER     (volatile uint32_t *)(0x40020400)
#define GPIOB_BSRR      (volatile uint32_t *)(0x40020400 + 0x18)

void delay() {
    for (int volatile i = 0; i < 500000; i++);
}

int main() {
    // enables the clock signal for port B
    *RCC_AHB1ENR |= (1u << 1);
    
    // set moder to output mode
    *GPIOB_MODER &= ~(3u << 26);    // first clear it
    *GPIOB_MODER |= (1u << 26);     // then set it

    while (1) {
        *GPIOB_BSRR = (1u << (13 + 16));   // resets the pin
        delay();
        *GPIOB_BSRR = (1u << 13);          // sets the pin
        
        delay();
    }
}
```


## Linker script and startup code

So we just wrote a bare metal LED blink code. But we need to compile this code and make sure that our `main()` and other data in the code are at the correct memory address that our `STM32` need them to be. And that the control is trasferred to our `main()` function correctly with all the sections initialised.

For this we need to make a linker script so that the linker links our code correctly at the correct memory address and a startup code that transfers control to our `main()` function.

Our linker script needs to these things:
1. Set the correct memory layout. what will be the address of our `SRAM` and what will be the address of our `FLASH` and what will be there lengths.
2. Set the entry point of our code (it will be used by debuggers as the hardware will use the vector table)
3. Decide the address and order for different sections of our code in the memory
4. Initialise some variables that will be used by our startup code

Our startup code's job are:
1. Initialise globals i.e. initialise the `.data` and `.bss` section
2. call `main()`
3. initialise the vector table which is the table of addresses of different interrupt handlers like `Reset`,  `NMI`, `HardFault`, etc. For more information see section 10 of `rm0368`

### Linker Script

![](5.jpg.jpeg)
In table 3 of section 2.4 we can see that the start address of `SRAM` is `0x2000 0000` and of `FLASH` is `0x08000000` and we can also find their sizes which are 64KB and 256KB respectively. So lets set them in our linker script.

```ld
MEMORY
{
    SRAM (RWX) : ORIGIN = 0x20000000, LENGTH = 64K
    FLASH (RX) : ORIGIN = 0x08000000, LENGTH = 256K
}
```

Now our linker script needs to set different sections of our compiled binary, which are:
1. `isr_vector`:  vector table for different interrupt handlers.
2. `.text`: code section of our compiled binary
3. `.data`: initialised global variables
4. `.bss`: uninitialised global variables

It also needs to initialise some variables that our startup code will need:
1. `_estack`: end of stack, from where our stack will grow
2. `_sidata`: start of `data` section in our compiled binary
3. `_sdata`: start of `data` section in `SRAM`
4. `_edata`: end of `data` section in `SRAM`
5. `_sbss`: start of `bss` section
6. `_ebss`: end of `bss` section

So lets complete our linker script
```ld
MEMORY
{
    SRAM (RWX) : ORIGIN = 0x20000000, LENGTH = 64K
    FLASH (RX) : ORIGIN = 0x08000000, LENGTH = 256K
}

ENTRY(Reset_Handler)
_estack = ORIGIN(SRAM) + LENGTH(SRAM);

SECTIONS
{
    .isr_vector : { KEEP(*(.isr_vector)) } > FLASH
    .text :
    {
        *(.text*)
        *(.rodata*)
        . = ALIGN(4);
    } > FLASH
    
    _sidata = LOADADDR(.data);
    
    .data :
    {
        _sdata = .;
        *(.data*)
        . = ALIGN(4);
        _edata = .;
    } > SRAM AT > FLASH

    .bss : 
    {
        _sbss = .;
        *(.bss*)
        *(COMMON)
        . = ALIGN(4);
        _ebss = .;
    } > SRAM
}
```

**Notes**
1. `KEEP` tells the linker's garbage collector to not discard the vector table for being "unreferenced"
2. `> SRAM AT > FLASH` sets the `VMA` (puts the section in `SRAM`) and the `LMA` so the initial values are stored in `FLASH` right after `.text`
3. `LOADADDR` works because it can refer to a section defined later in the script.

### Startup code

We first need to import the labels that the linker script creates:
```c
extern uint32_t _estack, _sidata, _sdata, _edata, _sbss, _ebss;
```

then we need to declare the `main()` function
```c
int main(void);
```

then we need to implement the `Reset_Handler()`, which will copy the `.data` section from `FLASH` to `SRAM` and then initialise the `.bss` section to 0. It will then call `main()`
```c
void Reset_Handler(void) {
    uint32_t *src = &_sidata, *dst = &_sdata;
    while (dst < &_edata) *dst++ = *src++;
    for (dst = &_sbss; dst < &_ebss; ) *dst++ = 0;
    main();
    while (1);
}
```

We will implement a `default_handler` which will be just an infinite loop
```c
void Default_Handler(void) { while (1); }
```

At last we will implement the vector table:
```c
__attribute__((section(".isr_vector"), used))
const void *vectors[] = {
    &_estack,          // initial SP
    Reset_Handler,     // reset
    Default_Handler,   // NMI
    Default_Handler,   // HardFault
    // add the rest as you go (see PM0214 / RM0383 vector table)
};
```
`__attribute__((section(".isr_vector"), used))` places it in the first section (`.isr_vector`) that the linker script creates.

This is our final startup code:
```c
#include <stdint.h>

extern uint32_t _estack, _sidata, _sdata, _edata, _sbss, _ebss;

int main(void);

void Reset_Handler(void) {
    uint32_t *src = &_sidata, *dst = &_sdata;
    while (dst < &_edata) *dst++ = *src++;
    for (dst = &_sbss; dst < &_ebss; ) *dst++ = 0;
    main();
    while (1);
}

void Default_Handler(void) { while (1); }

__attribute__((section(".isr_vector"), used))
const void *vectors[] = {
    &_estack,          // initial SP
    Reset_Handler,     // reset
    Default_Handler,   // NMI
    Default_Handler,   // HardFault
    // add the rest as you go (see PM0214 / RM0383 vector table)
};
```

## compiling and flashing

Right now we have 3 files:
1. main.c: bare metal blink code
2. startup.c: startup code that initialises globals and calls `main()`
3. linker_script.ld: linker script

Lets make a make file for compiling and flashing our code:
```Makefile
CFLAGS  = -mcpu=cortex-m4 -mthumb -O0 -g -Wall -ffreestanding
LDFLAGS = -T linker_script.ld -nostartfiles -nostdlib -Wl,-Map=blink.map

blink.elf: main.c startup.c
	arm-none-eabi-gcc $(CFLAGS) $^ $(LDFLAGS) -o $@

flash: blink.elf
	openocd -f interface/stlink.cfg -f target/stm32f4x.cfg \
	  -c "program blink.elf verify reset exit"
```

Now connect your `STM32` to your computer using `ST-link` debugger or `usb-c` and compile the project using `make` command and flash it using `make flash`.

Connect the Pin `B13` to the anode of the LED and Pin `GND` to cathode of LED and it will start blinking.