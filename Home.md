Welcome to the Colorsorting-Me_Arm-Raspi wiki!

[Wiki](https://pm.f1.htw-berlin.de/redmine/projects/project_nrss0555132/wiki)



## **Materials:**


RaspberryPi 3,
Me Arm,
DOG-Display,
Binärcounter (CD4040)

RGB LED: 	

https://www.conrad.de/de/led-mehrfarbig-rot-blau-gruen-rund-5-mm-300-mcd-700-mcd-1700-mcd-50-20-ma-195-v-33-v-33-v-kingbright-l-154a4su-1050465.html?sc.ref=Product%20Details

RGB Sensor 3200: 	

https://www.conrad.de/de/arduino-erweiterungs-platine-colorimeter-tcs3200-schwarz-1503748.html?gclid=EAIaIQobChMI66X4_dnF1wIVYSrTCh3oGwoeEAQYAiABEgI--fD_BwE&insert_kz=VQ&hk=SEM&WT.srch=1&WT.mc_id=google_pla&s_kwcid=AL!222!3!231682502090!!!g!!&ef_id=VeWaOwAAAQ76ohMB:20171117132220:s




## **Architecture**:


Me-Arm controlling:

https://pm.f1.htw-berlin.de/redmine/attachments/download/8467/MeArmSteuerung.jpg

RGB-Sensor:

https://pm.f1.htw-berlin.de/redmine/attachments/download/8420/Sensor.jpg

RGB-Sensor 3200 info:

https://pm.f1.htw-berlin.de/redmine/attachments/download/8468/SensorFunction.jpg

DOG- Display:

https://pm.f1.htw-berlin.de/redmine/attachments/download/8419/LCD_4_bit_mode.jpg

Layout:

https://pm.f1.htw-berlin.de/redmine/attachments/download/8418/Layout.jpg



## **Detail specification:**

**Me-Arm**:

At the Me arm we first occupied the single servomotors with one GPIO pin each. After that we filled the ChangeDutyCycle function with the parameters that you have performed the desired movements.

**RGB-LED**:

The RGB LED is each of the 3 colors on 3 individual GPIO pins occupied so that depending on where you send a 1 sends the corresponding color.

**LCD-Display**:

The LCD display uses the send_a_character & show function to return the detected color intensities.

**RGB-Sensor**:

The RGB sensor detects the photodiode according to the high / low settings of the S3 and S2 values for Red Green Blue Clear. If so, the value for the color is counted up via a binary counter.



## **Operation manual**:

After executing the code, only one object to be sorted has to be placed on the "RGB sensor setup".
