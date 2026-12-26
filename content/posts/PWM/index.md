---
title: "Generating PWM output on STM32 using bare metal register level programming"
date: 2026-12-26T18:00:00+05:30
images:
  - "logic.jpg.jpeg"
draft: false
toc: true
categories: ["Development"]
description: "lets generate PWM output on STM32 to control a LED's brighness or DC fan speed using bare metal register level programming"
keywords: ["systems programming", "embedded programming", "embedded systems", "bare metal", "raw registers", "Timers", "PWM", "LED", "DC fan", "logic analyzer", "logic"]
---
lets generate PWM output on STM32 to control a LED's brighness or DC fan speed using bare metal register level programming.

<!--more-->


## Introduction

In this post We will learn about how to generate `PWM` output on `STM32` using bare metal programming to control the LED brightness or speed of a dc fan.

### Docs required
1. Datasheet (DS_stm32f401cc)
2. Reference Manual (RM0368)

### Hardware required
1. a breadboard
2. jumper wires
3. a DIP switch
4. a logic analyzer
5. st link v2 debugger
6. STM32F401 MCU
7. a led and 330 ohms resistor for LED brightness control
8. a dc motor, fan blades, 1N4007 diode, 2N2222/PN2222 transistor, 10K ohms resistor, 330 ohms resistor and a 4.5 volts power supply for dc fan speed control

## Theory

We can change the dc fan speed or LED brightness by using `PWM`. `PWM` switches the power output on or off very fast (decided by the frequency we program). If we choose a 1KHz (1000 times a second) frequency then the fan can't start and stop 1000 times a second so it runs on 1 slow or fast speed. Whereas an LED does switch on and off 1000 times a second but to our eyes it only seems a continuous low or high intensity brightness.

Now to set the frequency for our PWM setup, 


\[
f_{\text{PWM}} =
\frac{f_{\text{timer}}}
{(\text{PSC}+1)\times(\text{ARR}+1)}
\]


On reset the clock of `STM32f401` runs on the frequency of 16MHz. So according to the formulae to get frequency of 1KHz, we will set **prescalar (`PSC`) to 15 and Auto Reload Register (`ARR`) to 999**.

The pulse remains high until the timer counts upto the `CCR` value after that the pulse is low.

In table 9 of the datasheet we can see that `PA0` has alternate function of `TIM2`. So we will generate the `pwm` output on `PA0`

![[AF_table.jpg.jpeg]](AF_table.jpg.jpeg)

What we want to do:
1. Generate a `pwm` output at pin `PA0` using `TIM2`.
2. Use a DIP switch to take input on pins `PB12`-`PB15` for our 4 different duty cycle.
## Bare metal PWM init

The first step in a bare metal code is to enable the clock signal for the peripheral we want to use. 
![[block_diagram.jpg.jpeg]](block_diagram.jpg.jpeg)
In the datasheet (figure 3), we can see that which bus powers which peripheral and since we want to use `PA0` and `TIM2` we need to enable their clock.
```c
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
RCC->APB1ENR |= RCC_APB1ENR_TIM2EN;
```

Now we need to set the mode of pin `PA0` to alternate function and then set the alternate function to `TIM2`. 
```c
/* set PA0 to alternate mode */
GPIOA->MODER &= ~(GPIO_MODER_MODE0_Msk);
GPIOA->MODER |= 2u;
   
/* set the alternate function to TIM2 for PA0*/
GPIOA->AFR[0] &= ~15u;
GPIOA->AFR[0] |= 1;
```

Now set the `PSC` and `ARR`
```c
TIM2->PSC = 15u;
TIM2->ARR = 999u;
```

Now to set the `TIM2 channel 1` to output mode, and set the output to `pwm mode` and enable output compare 1 preload so that Read/Write operations access the preload
register. And`TIMx_CCR1` preload value is loaded in the active register at each update event.

In the reference manual's section 13.4.7 (reference for TIMx capture/compare mode register). We can see what bits we need to set to make this setting.
![[CCMR.jpg.jpeg]](CCMR.jpg.jpeg)

so lets code this
```c
TIM2->CCMR1 &= ~(TIM_CCMR1_CC1S | TIM_CCMR1_OC1PE | TIM_CCMR1_OC1M);
TIM2->CCMR1 |= (0u | (1u << 3u) | (6u << 4u));
```

Now lets enable output using TIMx capture/compare enable register (section 13.4.9)
![[CCER.jpg.jpeg]](CCER.jpg.jpeg)

We also need to enable `ARR` preload so that when we change the duty cycle, we edit the preload register and don't corrupt the `pwm` generation. We need to force an update event so that our `PSC`, `ARR` and `CCR` values get loaded into the hardware register before pwm start. And at last we need to start the timer.
```c
TIM2->CCER |= 1;
 
/* ARR preload enable and set upcounting mode */
TIM2->CR1 |= (1u << 7u) | (0u << 4u);

/* forces a update event it resets the counter */
TIM2->EGR |= 1u;

/* set the CEN to enable the pwm */
TIM2->CR1 |= 1u;
```

## DIP switch init

In the block diagram we can see that `GPIOB` is powered by `AHB1` so lets enable its clock signal.
```c
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;
```

Now we need to set the pins in input mode and set them in **pull-up** mode so that by default the pins read high and when we switch it on it sorts to `GND` and we read low.
```c
/* set the pins to input mode */
GPIOB->MODER &= ~(GPIO_MODER_MODE12 | GPIO_MODER_MODE13 | GPIO_MODER_MODE14 | GPIO_MODER_MODE15);

/* set the pins to pull up mode */
GPIOB->PUPDR &= ~(GPIO_PUPDR_PUPD12 | GPIO_PUPDR_PUPD13 | GPIO_PUPDR_PUPD14 | GPIO_PUPDR_PUPD15);
GPIOB->PUPDR |= (GPIO_PUPDR_PUPD12_0 | GPIO_PUPDR_PUPD13_0 | GPIO_PUPDR_PUPD14_0 | GPIO_PUPDR_PUPD15_0);
```

## Finished code
Now in our `main()` call these init functions and then read the switch input and set the capture/compare register accordingly.

```c
#include "stm32f4xx.h"

void dip_init(void) {
    /* DIP switch is connected to PB12, PB13, PB14 and PB15 */
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;

    /* set the pins to input mode */
    GPIOB->MODER &= ~(GPIO_MODER_MODE12 | GPIO_MODER_MODE13 | GPIO_MODER_MODE14 | GPIO_MODER_MODE15);

    /* set the pins to pull up mode */
    GPIOB->PUPDR &= ~(GPIO_PUPDR_PUPD12 | GPIO_PUPDR_PUPD13 | GPIO_PUPDR_PUPD14 | GPIO_PUPDR_PUPD15);
    GPIOB->PUPDR |= (GPIO_PUPDR_PUPD12_0 | GPIO_PUPDR_PUPD13_0 | GPIO_PUPDR_PUPD14_0 | GPIO_PUPDR_PUPD15_0);
}

/* TIM2_CH1 running on PA0: AF01 */
void pwm_init(void) {
    /* enable clock signal for GPIOA and TIM2 */
    RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;
    RCC->APB1ENR |= RCC_APB1ENR_TIM2EN;

    /* set PA0 to alternate mode */
    GPIOA->MODER &= ~(GPIO_MODER_MODE0_Msk);
    GPIOA->MODER |= 2u;
    
    /* set the alternate function to TIM2 for PA0*/
    GPIOA->AFR[0] &= ~15u;
    GPIOA->AFR[0] |= 1;

    /* PSC to 15 so that it ticks on 1mhz as 16mhz/16 = 1mhz */
    TIM2->PSC = 15u;

    /* ARR to 999 to get 1khz of frequency */
    TIM2->ARR = 999u;

    /* set tim2 to pwm mode 1 and enable output compare preload and set the 
     * channel to output mode 
     */
    TIM2->CCMR1 &= ~(TIM_CCMR1_CC1S | TIM_CCMR1_OC1PE | TIM_CCMR1_OC1M);
    TIM2->CCMR1 |= (0u | (1u << 3u) | (6u << 4u));

    /* output signal reaches the corresponding pin */
    TIM2->CCER |= 1;

    /* ARR preload enable and set upcounting mode */
    TIM2->CR1 |= (1u << 7u) | (0u << 4u);

    /* forces a update event it resets the counter */
    TIM2->EGR |= 1u;

    /* set the CEN to enable the pwm */
    TIM2->CR1 |= 1u;
}

void set_speed_level(unsigned int value) {
    TIM2->CCR1 = value;
}

int main(void) {
    dip_init();
    pwm_init();

    unsigned int level1 = 0, level2 = 0, level3 = 0, level4 = 0;

    while (1) {
        unsigned int input = GPIOB->IDR;
        level1 = input & GPIO_IDR_ID12_Msk;
        level2 = input & GPIO_IDR_ID13_Msk;
        level3 = input & GPIO_IDR_ID14_Msk;
        level4 = input & GPIO_IDR_ID15_Msk;

        if (!level4) set_speed_level(1000u);
        else if (!level3) set_speed_level(750u);
        else if (!level2) set_speed_level(500u);
        else if (!level1) set_speed_level(250u);
        else set_speed_level(0u);
    }
}
```

We can see the `PWM` output using a logic analyzer and salaea logic 2 software. Connect the `PA0` to channel 1 of logic analyzer and `GND` of STM32 to `GND` of logic analyzer. And run the capture in logic 2.
![[logic.jpg.jpeg]](logic.jpg.jpeg)
## Circuit

**DIP switch**: Connect the four pins of switch on one side to `GND` and other side pins to pins `PB12`-`PB15` of `STM32`

**For LED brightness control**: Connect longer pin of LED to `PA0` of `STM32` through a 330 ohms resistor and the shorter pin of LED to GND.

**For DC fan speed control**:
![[motor_circuit_4.5V.png]](motor_circuit_4.5V.png)

Connect the dc fan in this circuit using a `2N2222/PN2222` transitor and `1N4007` diode and 330 ohms and 10K ohms resistor. Note that the fan may not even run on 250 duty cycle.