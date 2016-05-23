# Problems with LibMaple / STM32Duino
## Nucleo runs at half speed
Found out when Nucleo was set to communicate at 115200baud, but PC had to be set to 57600 to make it work.
* STM32_PCLK1 = 36MHz (for APB1): USART2, USART3, USART4, TIM2, TIM3, TIM4
* STM32_PCLK2 = 72MHz (for APB2): USART1, TIM1
The ST-Link V2, signal MCO (8MHz) is connected to the HSE input of the STM32.

Original Nucleo clock setup in Maple library(/libmaple/wirish/boards/nucleo/board.cpp): 
>    namespace wirish {  
>    namespace priv {  
>    static stm32f1_rcc_pll_data pll_data = {RCC_PLLMUL_9};  
>    rcc_clk w_board_pll_in_clk = RCC_CLK_HSI;  
>    rcc_pll_cfg w_board_pll_cfg = {RCC_PLLSRC_HSI_DIV_2, &pll_data};  
>    }  
>    }  

So according to this setup, the SYSCLK of the STM32 is HSI (internal 8MHz osc) / 2 * 9 = 36MHz.  So it runs only at half speed.  Probably the internal RC-oscillator is not very temperature stable and they want to limit the absolute frequency deviations.

mbed configuration:
>    RCC_CR: 0x03074d83  
>    RCC_CFG: 0x001d040a  

mbed uses the external clock from the the ST-Link V2, without dividing this frequency by two at the PLL entry.
Corrected source code for the STM32F103RB in the maple library:  
**Simply comment out the section from board.cpp that has been quoted above.**

## Serial communication to PC
For the virtual COM-port, use Serial2

# Links
* [Nucleo userguide (includes pinout + schematic)](http://www.st.com/st-web-ui/static/active/cn/resource/technical/document/user_manual/DM00105823.pdf)
* [STM32F103 datasheet](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/CD00161566.pdf)
* [STM32F103 reference manual](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/reference_manual/CD00171190.pdf)
![Arduino pinout](https://developer.mbed.org/media/uploads/bcostm/xnucleo64_revc_f103rb_mbed_pinout_v1_arduino.png.pagespeed.ic.Q6Xqt9U9XK.jpg)
![Morpho pinout](https://developer.mbed.org/media/uploads/bcostm/xnucleo64_revc_f103rb_mbed_pinout_v1_morpho.png.pagespeed.ic.asX-iY_TTV.png)

#Cheap development boards
* [AliExpress](http://www.aliexpress.com/item/STM32F103C8T6-ARM-STM32-Minimum-System-Development-Board-Module-For-Arduino/32326304541.html?spm=2114.01010208.3.56.kEnvBv&ws_ab_test=searchweb201556_8,searchweb201602_5_10037_10017_10034_10021_507_10022_10032_10020_10018_10019,searchweb201603_6&btsid=8083e7e2-93e0-42ef-8cb2-49138b239770)
* [AliExpress](http://www.aliexpress.com/item/STM32F103C8T6-ARM-STM32-Minimum-System-Development-Board-Module-ForArduin/32282374854.html?spm=2114.01010208.3.65.2dstn9&ws_ab_test=searchweb201556_8,searchweb201602_5_10037_10017_10034_10021_507_10022_10032_10020_10018_10019,searchweb201603_6&btsid=8083e7e2-93e0-42ef-8cb2-49138b239770)
* [Roger Clark info](http://www.rogerclark.net/stm32f103-and-maple-maple-mini-with-arduino-1-5-x-ide/)