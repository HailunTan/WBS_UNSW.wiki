# WBS-UNSW IoT project #
## To be solved  ##
1. Our ST chipset STM32F411E is not supported in the Contiki yet (Only supports STM32L152RE). I contacted the ST Contiki developers and they provided a porting guide. (Email attached below)
2. Lora chip API command tests - Jing

##  Job in Progress ##
1. Porting STM32F411E to Contiki - Jun 
2. Setting up firmware flashing and debugging environment
3. UART API commands from Manthink company - Hailun 

Updates (on 6/7/2016): sample codes are available.  They are to be tested.



## Jobs completed ##
1. **Reliability and maximum range test using Windows tool** The transmission range is way better than 15.4. Above 90% PRR is acquired even between the ground and 5th floor of CSE building. (Longer transmission interval is required due to low bandwidth). Wen told me Walter already tested this in a 11 story building and it was good. (21/06/2016)

**test result:**

Same floor 5th of CSE.
20m without wall : 19/20, 18/20
40m with wall in the middle: 18/20, 18/20

Different floor 4th and 5th sending at my desk position
8m different floor : 18/20 (2 wrong packets) -> 16/20, 17/20 (1 wrong packet) -> 16/20.
20m (between Jun and Jin's desk) : 17/20 (2 wrong packets) -> 15/20, 17/20, 17/20

2.  **Order placed for extra miniUSB cables** for the STM test board hardware. They have arrived.

3.  **UART command API set from Manthink company** We better contact Walter to get the document from the company.
**The best way would be the source code of Windows application. Then we can copy/paste a huge part of the API.**

Update on 6/7/2016: we have got the document - UM801-introductionV1.0.pdf and a sample codes about the command formats on the Lora chip. In addition, we have got the APIs about how to send  and receive  the data  between Lora chip and STM32

## meeting summaries ##

7/7/2016: The followings are the meeting summary on 7/7. 


1. Efforts estimations on portings in Contiki for STM32F411E  (20 hours from Jun and 20 hours from Jin)

2. Efforts estimation on lora API portings (40 hours from Jin)

3. We have yet  to confirm if  the  codes in the following links are compatible with STM32F411E boards:

i.     osContiki6LP (i.e. Contiki packaged as Middleware of our STM32Cube environment)

http://www.st.com/content/st_com/en/products/embedded-software/wireless-connectivity-software/open-rf/osxcontiki6lp.html
(please note that the radio parameters in this package are different, I suggest to use the ones from the spirit1_appli.h file of github)
 
ii.     X-CUBE-SUBG1 (i.e. the low lever SPIRIT1 radio drivers)

http://www.st.com/content/st_com/en/products/embedded-software/mcus-embedded-software/stm32-embedded-software/stm32cube-expansion-software/x-cube-subg1.html 


For the 2nd one, we need to replace it with the related Lora driver in Contiki. 


4.  Document structure:

a. The command formats of Lora are specified in document UM801-introductionV1.0.pdf in "Lora" folder under "Lora Project" folder. 

b. The sample codes for the command format is WBS.c in "Manthink Lora" folder. 

c. The  manual for STM chipset in Contiki is Getting_Started_guide.pdf in "Contiki-STM32 "folder. 

d. The schematics for STM32F411EDOISCO is Discovery kit with STM32F411VE MCU en.DM00148985.pdf in "LoRa Project\STM32F411E\STM32F411VEDISCO" folder

e. Other STM related documents are located in the folder -"STM32F411E" from the OEM codes.


Regards

Hailun



## Email from ST Contiki maintainers. ##
Hello,
 
In the Contki tree (GitHub) we currently support the NUCLEO-STM32L152RE only (plus the X-NUCLEO-IKS01A1 expansion board for sensors), and obviously the SPIRTI1 for the radio.
 
Of course it is possible to port this solution to other cores, an example of Contiki running on the NUCLEO-F401RE is available through ST Website by merging (copying one on the other) the two following packages:
 
1)     osContiki6LP (i.e. Contiki packaged as Middleware of our STM32Cube environment)

http://www.st.com/content/st_com/en/products/embedded-software/wireless-connectivity-software/open-rf/osxcontiki6lp.html
(please note that the radio parameters in this package are different, I suggest to use the ones from the spirit1_appli.h file of github)
 
2)     X-CUBE-SUBG1 (i.e. the low lever SPIRIT1 radio drivers)

http://www.st.com/content/st_com/en/products/embedded-software/mcus-embedded-software/stm32-embedded-software/stm32cube-expansion-software/x-cube-subg1.html
 
Examples (udp sender / receiver and border router) are provided, both pre compiled binary and source code, projects for IAR, Keil and AC6 System Workbench, a free IDE specific for ST, based on Eclipse, available for Win, Mac and Linux.
You can check how the porting L1 -> F4 was done and derive how to adapt to your platform. But mind that if you want to use networking, you will need to connect with some wires a SPIRIT1 transceiver on it. So for this purpose a NUCLEO board plus X-NUCLEO-IDS01A4/5 would be quicker to set up and easier to debug.
 
Let us know and thank you for your interest in ST products!
 
Best regards,
Marco
