---
Title: "Tamagochi"
Github: "https://github.com/Iced424/Tamagotchi"
Description:  "I want to create a cool desk accessory that wont take up space on my desk but would still be convenient to interact with and see at the same time without being too disturbing." 
Created at: 2026-12-22
---

This project will be based off [this tutorial](https://uplink.hackclub.com/guide/tamagotchi/overview)
# December 22th 2026: - 5 hours

I drew up a design of the Tamagochi


<img width="610" height="685" alt="Photo on 12-22-26 at 5 30 PM" src="https://github.com/user-attachments/assets/8441900f-d7cd-42c2-b418-88dfbfb8bc31" />


### Parts List
- XIAO-ESP32-C3
- 1.28" Round TFT LCD Display Module
- EC11 Rotary Encoder w/ Push Switch (5-Pin, 20 PPR, 15 mm Half/D-Shaft)
- 12x9.5mm Piezo buzzer
- 3.7V LiPo batt
  
  I decided to swap the square screen from the 0.96" I2C OLED display to a round TFT LCD Display for a cleaner look and I also replaced 3 buttons with a single Rotary encoder to keep the design a bit simpler.

## Schematic 

  <img width="1135" height="578" alt="Screenshot 2026-12-22 at 9 56 31 PM" src="https://github.com/user-attachments/assets/25251774-4a79-4599-bf78-409b458a36d0" />

---
## Wiring
|XIAO Pins|Module Pins|
|---------|-----------|
|D0       |Encoder A  |
|D1       |Encoder B  | 
|D2       |X          | 
|D3       |LCD CS     |   
|D4       |Buzzer     |     
|D5       |X          |    
|D6       |LCD DC     |     
|D7       |LCD SDA    |     
|D8       |LCD SCL    |
|D9       |LCD RST    |
|D10      |Encoder SW |     

## PCB Layout
I decided to mount the Xiao, battery, and Buzzer on the back

<img width="1081" height="628" alt="Screenshot 2026-12-23 at 12 17 44 AM" src="https://github.com/user-attachments/assets/02cf3243-9197-459c-9f5d-e96ea80499a0" />

The rotary encoder and the screen are on the front 

<img width="1084" height="627" alt="Screenshot 2026-12-23 at 12 17 56 AM" src="https://github.com/user-attachments/assets/2902eaf1-9b16-4f83-99e1-ef1569c4b62d" />

<img width="467" height="531" alt="Screenshot 2026-12-23 at 12 18 12 AM" src="https://github.com/user-attachments/assets/8265691f-cb85-442f-afb4-da695f1008b8" />


I had to make a good amount tweaks to get everything spaced out right. This is also my first project so I had to familiarize myself with the software and the concept

# December 25 - 1 hour
Today I wrote up the README and BOM.CSV and I also estimated the cost of my PCB.<img width="1469" height="693" alt="Screenshot 2026-12-25 at 10 32 45 PM" src="https://github.com/user-attachments/assets/0393fa25-1953-4d23-9cd5-c014c29ac4af" />

# December 30 - 3 hour
I started working on the CAD with Onshape

<img width="562" height="232" alt="Screenshot 2026-12-30 at 1 30 07 AM" src="https://github.com/user-attachments/assets/af2c8367-9971-4232-b611-09cded63d711" />
<img width="415" height="331" alt="Screenshot 2026-12-30 at 1 29 57 AM" src="https://github.com/user-attachments/assets/cdf7f33e-6632-492a-91f7-139f4044ebf6" />
<img width="305" height="515" alt="Screenshot 2026-12-30 at 1 29 38 AM" src="https://github.com/user-attachments/assets/1b32c735-70c3-4e40-b5be-f24dd1d0ebb9" />


I plan to have a 2 piece enclosure. The top will have the prongs to go through the pcb and the pcb will rest on the edge of the enclosure. I have also hollowed out the inside to provide room for the components.
As of now, I think making a pad for hot glue is a suitable method for attaching the 2 enclosure pieces

<img width="659" height="514" alt="Screenshot 2026-12-30 at 11 33 49 PM" src="https://github.com/user-attachments/assets/dfd10235-ca15-4d70-bc4c-222193296d5d" />
<img width="392" height="662" alt="Screenshot 2026-12-30 at 6 27 55 PM" src="https://github.com/user-attachments/assets/ab733275-3a2c-43fc-8c75-627fbb880b24" />
 I have revised the lid so that there are standoffs to center the pcb and I have also created the base for the enclosure.
