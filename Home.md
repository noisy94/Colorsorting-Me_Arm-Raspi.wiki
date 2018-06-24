Welcome to the Farbsortier-Me_Arm-Raspi wiki!

[Wiki](https://pm.f1.htw-berlin.de/redmine/projects/project_nrss0555132/wiki)


{{toc}} 

h1. *_MeArm_*



h2. *Projektziel*

Der Me-Arm soll nach dem Einschalten des Raspi automatisch Objekte auf dem Sensor erkennen und dieses Objekt in die für die Farbe Vorbestimmten Positionen bringen.


h1. *Anforderungen*


h2. *Lastenheft*

1a. Der Me-Arm muss Objekte von einem bestimmten Ausgangspunkt in verschiedene Positionen gebracht werden. 
1b. Je nach Farbe des Objekts müssen Diese in die vorgesehene Position gebracht werden.

2a. Die Zahl der sortierten Elemente können auf einem Display ausgegeben werden. 
2b. Eine RGB-LED sollte je nach Farbe leuchten.

h2. *Pflichtenheft*

A1.   Der Me-Arm und der RGB-Sensor müssen auf einer Streifenrasterplatine montiert werden, dass das Projekt Reproduzierbar ist. 
A1.a. Ein Flachbandkabel muss zur einfacheren Reporduzierung richtig verknüpft werden. 
A2.   Der Raspi muss mit dem Betriebssystem Yocto laufen.
A3.   Taster Schaltet den Raspi an/aus und muss die Folgenden Anforderungen automatisch ausführen.
A4.   Ausgangspositon des Me-Arms wird kalibriert. 
A5.   Der Raspi soll die RGB-Sensor Daten erst nach Punkt A4 Objekte wieder erkennen.
A6.   Über den Raspi werden die Daten verarbeitet. 
A7.   Der Raspi übermitteln den Bewegungsablauf für die jeweilige Farbe bis er wieder bei der AUsgangsposition Endet mit seiner Bewegung.

B1.   Ein DOG-Display und eine RGB-LED sollten auf der Streifenrasterplatine  montiert sein.
B2.   Der Raspi soll die von ihm erfasste bewegung erkennen und übermittelt ein Anstieg in die Richtung gemachter Bewegungen. 
B2.a. Der Raspi soll diesen Wert auf dem DOG-Display als Zähler wiedergegeben.
B3.   Die RGB-LED soll je nach Farbe des Objekts, welches in Bewegung ist in dessen Farbe es aufleuchtet.

h2. *Bestellliste* 

|Name Besteller |Lieferant| Bestell Nr. | Stck. | kurze Beschreibung | Link | Gesamtpreis |
| Me Arm | Reichelt| H25SR500 | 1 | Streifenrasterplatine | https://www.reichelt.de/Streifenraster/H25SR500/3/index.html?ACTION=3&LA=2&ARTICLE=8281&GROUPID=7786&artnr=H25SR500&SEARCH=%252A        | 4,75 € |
| Me Arm | Reichelt| WSL 40G  | 1 | Wannenstecker         | https://www.reichelt.de/Pfosten-Wannenstecker/WSL-40G/3/index.html?ACTION=3&LA=517&ARTICLE=22834&GROUPID=7437&trstct=lsbght_sldr::14577 | 0,22 € |
|Me Arm |Reichelt|PFL 40 |1 | Pfostenbüchse |https://www.reichelt.de/?ARTICLE=14577&PROVID=2788&gclid=EAIaIQobChMIy-HYwu7F1wIVDGcbCh2CdQ1dEAQYAyABEgJfBfD_BwE | 0,25 €|
|Me Arm |Conrad|1050465 - 62 |1 |RGB LED|
https://www.conrad.de/de/led-mehrfarbig-rot-blau-gruen-rund-5-mm-300-mcd-700-mcd-1700-mcd-50-20-ma-195-v-33-v-33-v-kingbright-l-154a4su-1050465.html?sc.ref=Product%20Details|1,13 € |
|Me Arm |Conrad |1503748 - 62 |1 |RGB Sensor 3200 |
https://www.conrad.de/de/arduino-erweiterungs-platine-colorimeter-tcs3200-schwarz-1503748.html?gclid=EAIaIQobChMI66X4_dnF1wIVYSrTCh3oGwoeEAQYAiABEgI--fD_BwE&insert_kz=VQ&hk=SEM&WT.srch=1&WT.mc_id=google_pla&s_kwcid=AL!222!3!231682502090!!!g!!&ef_id=VeWaOwAAAQ76ohMB:20171117132220:s |9,99 € |
|Me Arm |Reichelt |AWG 28-40G 3M |1 |Flachbandkabel |
https://www.reichelt.de/Flachbandkabel/AWG-28-40G-3M/3/index.html?ACTION=3&LA=2&ARTICLE=47647&GROUPID=5030&artnr=AWG+28-40G+3M&SEARCH=%252A |6,99 € |



h1. *Dokumentation*

h2. *Hardware* 

Als Hardware haben wir die Oben genannten Bauteile verbaut, sowie einen Raspberry Pi und einen Me-Arm im nachhinein haben wir noch einen Binärcounter (CD4040) nachbestellt

h2. *Softwareentwicklung*

Bei der Softwareentwicklung haben wir zunächst online recherchiert nachdem wir zu nahezuhu allen Komponenten Python-Code gefunden haben, haben wir uns für diese Sprache entschieden

h1. Technisches Konzept / Testen 

Sehen sie bitte Testspezifikation.docx und ReqTraceability_template.xlsx

h1. *Architektur*

h2. *Me-Arm Steuerung*

!MeArmSteuerung.jpg!

h2. *RGB-Sensor*

!Sensor.jpg!
!SensorFunction.jpg!

h2. *DOG- Display*

!LCD_4_bit_mode.jpg!



h2. *Layout*

!Layout.jpg!

h2. *Detailspezifikation*

h3. *Me-Arm*

Beim Me Arm haben wir zunächst die einzelnen Servomotoren mit jeweils einen GPIO Pin belegt danach haben wir die ChangeDutyCycle funktion mit den Parametern befüllt das sie die gewünschten Bewegungen ausgeführt haben

h3. *RGB-LED*

Die RGB-LED wird je der 3 Farben auf 3 einzelne GPIO pins belegt so das man je nachdem wo man eine 1 sendet die entsprechende Farbe leuchtet

h3. *LCD-Display*

Der LCD- Display gibt mithilfe der send_a_character & show Funktion die ermittleten Farbintensitäten wieder

h3. *RGB-Sensor*

Der RGB-Sensor wird die Photodiode je nach high/low settings der S3 und S2 werte für Red Green Blue Clear ermittelt beim zutreffen wird über ein binärcounter der Wert für die Farbe hochgezählt 

h2. *Bedienungsanleitung*

Nach ausführung des Codes muss nur ein Objekt, welches sortiert werden soll, auf die "RGB-Sensor Anrichtung" gelegt werden.


h2. *Zusatzinformation*


https://circuitdigest.com/microcontroller-projects/arduino-color-sensor-tcs3200

https://circuitdigest.com/microcontroller-projects/raspberry-pi-lcd-display-tutorial

