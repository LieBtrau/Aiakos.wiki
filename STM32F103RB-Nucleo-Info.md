# Problems
## Nucleo runs at half speed
Found out when Nucleo was set to communicate at 115200baud, but PC had to be set to 57600 to make it work.
* STM32_PCLK1 = 36MHz (for APB1): USART2, USART3, USART4, TIM2, TIM3, TIM4
* STM32_PCLK2 = 72MHz (for APB2): USART1, TIM1
STM32 gets it external high speed clock from the ST-Link V2, signal MCO: 8MHz

## Serial communication to PC
For the virtual COM-port, use Serial2

# Links
* [Nucleo userguide (includes pinout + schematic)](http://www.st.com/st-web-ui/static/active/cn/resource/technical/document/data_brief/DM00105918.pdf)
* [STM32F103 datasheet](http://www.st.com/st-web-ui/static/active/cn/resource/technical/document/user_manual/DM00105823.pdf)
* [STM32F103 reference manual](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/reference_manual/CD00171190.pdf)