### Welcome to the Daisy ecosystem! 

Let's walk you through the process of getting started with Daisy and your potential next steps after completing this tutorial. 

[1. Upload an Example Program]()

[2. Make Some Sound]()

[3. Next Steps]()

### 1. Upload an Example Program
First we're going to upload an example program to your Daisy hardware using our [Web Programmer](https://electro-smith.github.io/Programmer/) tool. 

In order to use this tool you will need the following:
- [Google Chrome](https://www.google.com/chrome/?brand=CHBD&gclid=EAIaIQobChMIg8r2_d6W6gIVZRh9Ch1QQwC0EAAYASAAEgLw_vD_BwE&gclsrc=aw.ds) web browser (version 61 or newer)
- [Daisy Seed](https://www.electro-smith.com/daisy/daisy) development board
- Micro USB Cable

That's it!

**Here are the steps for uploading a program to the Daisy:**

- In a Chrome browser window, navigate to the [Electrosmith Web Programmer](https://electro-smith.github.io/Programmer/).

- Once there, connect the Daisy Seed to your computer using a micro USB cable.  

- Put your Daisy into flashable mode by holding down the BOOT button, and pressing the RESET button. Once you release the RESET button you can let go of the BOOT button (You'll know you performed the button combo correctly if the USER LED on your Daisy stops flashing). 

- Connect Daisy as a DFU device by clicking the "Connect" button at the top of the Web Programmer page. 

- In the dialog box that opens select, "DFU in FS Mode" and then "Connect".

- Use the "Platform" dropdown to choose the Daisy hardware that you will be using. For the bare Daisy development board, select "seed". 

- You can now browse the available examples for your chosen device using the "Example" dropdown. 

- Once an example program is selected, click "Program" on the right hand side of the screen to upload the program to your Daisy. 

Upon a successful flash you should see the following output:
```` 
Erasing DFU device memory
Copying data from browser to DFU device
Wrote 34016 bytes
Manifesting new firmware
Done!
````

The uploaded program will now be running on your Daisy!

### Make Some Sound



