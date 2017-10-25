Version 1 was a bunch of my ideas, thrown together on eagle, and it was a very rough first attempt. 

This <a href="https://docs.google.com/spreadsheets/d/130s6b4G9Hr4In_pA4tbbqJ6GTCE45ugEaySTq_DvyGw/edit?usp=sharing">Parts List</a> is a google sheet with the parts used and an estimate of the total cost of making 1 or 3 boards.

I used <a href="https://oshpark.com">OSH Park</a> to fabricate the board.

* Bluetooth
    - To exchange data with my phone wirelessly
* Screen
    - To view notifications from my phone
* Menus 
    - To make the experience intuitive and easy to use
* Buttons
    - Navigation of menus
* SOS Feature
    - In the case of an emergency this feature would let me easily send a text message with my phone's GPS coordinates to contact to tell them I'm in trouble.

After roughly brainstorming a few more ideas I started looking for parts:


### Screen
I had used OLED screens before and I though they might be a good and simple screen to design the watch with:
<a href="https://www.mouser.com/ProductDetail/Visionox/M0039F/?qs=sGAEpiMZZMup8ZLti7BNC6W2NJfoWrkotJ2zQGVtIv0%3d">Similar OLED</a>

I bought some similar OLEDs to the one above from Ebay because they were cheaper, but I can't find the same exact one I used, more importantly the driver inside the OLED I used was the SSD1306. This is important because there are some libraries available that work well with this driver.

### Bluetooth
I did research on various modules, and resolved that I would focus on getting basic features like the screen and time to work before I added bluetooth and complicated the design

### Buttons
I started with SMT buttons: 
<a href="https://www.mouser.com/Search/ProductDetail.aspx?R=KSS221GLFSvirtualkey61170000virtualkey611-KSS221GLFS">Button Used</a>

I noticed that these button took up a lot of space and easily charred when I used hot air near them. The buttons also warped inside their casing because of the heat and it stopped them from being pressed and releasing properly.

### Microcontroller
I looked at the Atmega 32u4 because it seemed to have a good amount of flash, various IO ports, I2C bus, and an SPI bus.
<a href="http://www.atmel.com/Images/Atmel-7766-8-bit-AVR-ATmega16U4-32U4_Datasheet.pdf"> Datasheet</a>
 
For the images below, right-click -> "open image in a new tab" , will give you a better view of the image
### Finished Product Pic:
### Schematic screenshot:
<img src="https://user-images.githubusercontent.com/13021723/31726946-5221909a-b3f6-11e7-8c5b-b34913d95f46.PNG" width="240" height="240">

### Board screenshot:
<img src="https://user-images.githubusercontent.com/13021723/31726945-520eac00-b3f6-11e7-91d8-e3986ba66b93.PNG" width="240" height="240">