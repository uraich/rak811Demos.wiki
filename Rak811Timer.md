# Using Timers 
In Rak811Blink, the 2 LEDs blinking program used HAL_Delay to generate a 1 s delay between switching the LED on and off again. This code is run in the main while loop.

In this example we will use timer interrupts to switch the LEDs on and off. A 1 s timer is used to toggle the state of the LED1 while LED2 will be switched on in the timer interrupt callback and start a second timer which will switch it off 200 ms later.

Again we first have to configure the timers with STM32CubeMX In addition to the GPIO and UART configuration, which is the same as the other projects described before, here we have to configure the 2 timers in addition.

First the pin configuration: 

![Rak811TimerPins](images/Rak811TimerPins.png)

As we can see timer3 triggers continuously while timer 4 triggers only once. Then we have to set up the scalers in such a way that timer 3 triggers every second while timer 4 triggers 200ms after it has been started.

Here is the configuration for timer 3: 

![rak811TimerConfig](images/rak811TimerConfig.png)

Of course the counter period for timer 4 is set to 200. Finally we must enable timer interrupts in NVIC. 

![Rak811TimerIntEn](images/Rak811TimerIntEn.png)

### The interrupt callbacks 
When the timer triggers the interrupt service routine HAL_TIM_IRQHandler is called. This routine is part of stm32l1xx_hal_tim.c which you find in the Drivers directory. This routine resets the interrupt source and calls HAL_TIM_PeriodElapsedCallback(htim) which is declared "weak" and can therefore be overridden.

![Rak811TimInt](images/Rak811TimInt.png)

In our own HAL_TIM_PeriodElapsedCallback we can find out from the htim parameter which of the 2 timers is responsible for the interrupt and treat it correspondingly. 

![Rak811TimerCallback](images/Rak811TimerCallback.png)


