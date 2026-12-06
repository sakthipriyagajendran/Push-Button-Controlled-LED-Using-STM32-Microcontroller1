# Push-Button-Controlled-LED-Using-STM32-Microcontroller1
Aim
To interface a push button and an LED with an STM32 microcontroller and control the LED based on the status of the push button.

Apparatus Required
S. No.	Component	Quantity
1	STM32 development board	1
2	Push button	1
3	LED	1
4	220–330 Ω resistor	1
5	Breadboard	1
6	Jumper wires	As required
7	USB cable	1
Pin Configuration
Component	STM32 Pin	GPIO Mode
Push button	PA0	GPIO Input – Pull-down
LED	PB3	GPIO Output – Push-pull
Circuit Connections
Connect one terminal of the push button to 3.3 V and the other terminal to PA0.
Connect PB3 to the LED anode through a 220–330 Ω resistor.
Connect the LED cathode to GND.
Configure PA0 with an internal pull-down resistor.
Algorithm
Start the program.
Initialize the STM32 microcontroller and system clock.
Configure PA0 as a GPIO input pin with pull-down.
Configure PB3 as a GPIO output pin.
Read the status of the push button.
If the push button is pressed, turn ON the LED.
Otherwise, turn OFF the LED.
Repeat steps 5–7 continuously.
Program – Embedded C
while (1)
{
    /* USER CODE END WHILE */
	  if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
	      {
	          HAL_Delay(30);

	          if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
	          {
	              HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);

	              while (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == GPIO_PIN_RESET)
	              {
	              }

	              HAL_Delay(30);
	          }

}
Output
image
Result
Thus, a push button was successfully interfaced with the STM32 microcontroller, and the LED was controlled based on the status of the push button.
