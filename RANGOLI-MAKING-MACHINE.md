# Rangoli Making Machine

|Sl no.|Questions|Answers|Objective|Function|Constraint|
|------|---------|-------|---------|--------|----------|
|1|What size do you want the size to be?|1.5 cubic feet|-|-| ✔ |
|2|Do you need any extra compartments ?|Yes| ✔|-|-|
|3|Do you need it to be manual or automatic ?|Semi-automatic| ✔|-|-|
|4|What is your budget for Rangoli Bot?|5000|-|-| ✔|
|5|Do you need any solar panel facility ?|No| ✔|-|-|
|6|Which color do yo prefer for your rangoli bot ?|White,Blue,Black| ✔|-|-|
|7|Which one do you need charging battery or cells system or both?|Battery|-| ✔|-|
|8|Do you require bluetooth operated system?|No|-| ✔|-|
|9|Should it be water resistant ?|Yes| ✔|-|-|
|10|What is the working hours of your rangoli bot?|1 hour|-|-| ✔|
|11|How much Rangoli it can store at once?|1-2 kgs|-|-| ✔|
|12|Which material is used to make the Rangoli bot ?|Plastic| ✔|-|-|
|13|How much time required to make to make each design ?|30 mins|-| ✔|-|
|14|Should it be aesthetically attractive ?|Yes|-| ✔|-|
|15|Number of Operations|Machine should work fine for atleast 3-4 attempts|-|-| ✔|
|16|Number of designs at a time |One selected design at a time|-|-| ✔|
|17|How much should the weight of the bot be ?|2-3 kgs|-|-| ✔|
|18|Portable or Stationary ?|Portable| ✔|-|-|
|19|What other features do you like introduce in yor machine ?|It should have a indicator to signal completion|-| ✔|-|
|20|Within how many days do you want the machine to be ready?|15 days|-|-| ✔|

# Problem Definition

### Design a semi-automatic rangoli making machine which is able to draw accurate designs and it should be portable and user friendly with a size of 1.5 cubic feet and be able to draw one design at a time . Budget should not exceed Rs.5000 . Once we start the machine , it should work fine for atleast 3-4 attempts



# Establishing functions
|TEAMS|Functions from User Perspective|Functions from Designer's Perspective|
|-----|-------------------------------|-------------------------------------|
|1| Draw Rangoli|It should sense the Rangoli|
|2|Consume Less Power|It identifies the Designs|
|3|Proper and Easy Movement|Proper dispensing of Rangoli|
|4|No leakages|Ability to move|
|5|-|Charging Ability|
|6|-|Sensing the color of Rangoli|
|7|-|It must have wheel movement|
|8|-|Indication of charging|
|9|-|Storing Rangoli|
|10|-|Sharp needle like system for dispensing |

# Function Tree
![image](https://user-images.githubusercontent.com/120151934/209168184-e71b67f9-ad98-420e-99f5-3153e02085d5.png)

# Morphological Chart
|Sl no.|Sub functions|Means 1|Means 2|Means 3|Means 4|
|------|-------------|-------|-------|-------|-------|
|1|ON/OFF|![image](https://user-images.githubusercontent.com/120151934/209168808-6fb74e24-d21d-4710-9484-99c6f1a9c139.png)  Click Button|![image](https://user-images.githubusercontent.com/120151934/209168930-55ea1d42-aeb2-42e6-a663-c03d8f6a684d.png)  Round Button|![image](https://user-images.githubusercontent.com/120151934/209169012-10d86921-1667-4a0a-bfd6-d8428c22fa04.png)  Circular Button|![image](https://user-images.githubusercontent.com/120151934/209169103-22a5f921-44f5-4c50-a25e-fae24e240d8c.png)   Slide Button|
|2|Storage of Rangoli and Dispensing|![image](https://user-images.githubusercontent.com/120151934/209170337-d0ddc812-7107-49bd-9973-03b4ba44f57b.png)   Pen Type Dispenser|![image](https://user-images.githubusercontent.com/120151934/209170416-53131266-f047-4dae-be94-7e71fb388778.png)   Rangoli Roller|![image](https://user-images.githubusercontent.com/120151934/209170500-b2573f77-82e3-43ba-9e73-97830174bcd0.png)   Dispenser with five openings|![image](https://user-images.githubusercontent.com/120151934/209173170-b2bfcd88-b66f-4dfc-b9de-5cf83b6da50c.png)   Sharp Dispenser for thin Rangoli|
|3|Movement|![image](https://user-images.githubusercontent.com/120151934/209171331-7721b641-6b18-43f3-8283-1275ef2443ed.png)   Gears|![image](https://user-images.githubusercontent.com/120151934/209171398-fe2aa165-32e6-4978-9a87-4055650b0602.png)  X-Y plotter|![image](https://user-images.githubusercontent.com/120151934/209171461-48fc07a9-2644-4dab-97b1-e87ccce9f931.png)   Conveyer Belt|![image](https://user-images.githubusercontent.com/120151934/209171536-64c62ecc-2ee1-436b-89a3-3ad200594c07.png)   Wheels|
|4|Notifying After Completion|![image](https://user-images.githubusercontent.com/120151934/209172272-e76ce399-cb63-4973-a814-7ebee24f8a06.png)   By Bulbs|![image](https://user-images.githubusercontent.com/120151934/209172347-b03e78d8-563f-4da6-8a6c-ad18e9019392.png)  Small Speaker|![image](https://user-images.githubusercontent.com/120151934/209172420-3f7150e5-dfe4-40b9-bda1-a47909f36235.png)  Buzzer|![image](https://user-images.githubusercontent.com/120151934/209172537-35743cc3-a5de-40ea-aff7-1969f75c3eb4.png)  Knob|

# Selection of means for each concepts
|Sl no.|Sub functions|Concept 1|Concept 2|Concept 3|Concept 4|
|------|-------------|---------|---------|---------|---------|
|1|ON/OFF System|Click Button|Round Button|Circular Button|Slide Button|
|2|Charging the machine|By Battery|By Cells|By Solar Panel|-|
|3|Moving Ability|By Gears|By Conveyer Belt|By X-Y plotter|By Wheels|
|4|Dispensing Rangoli|By Sharp Needle with Hole|Width Adjustment|Lid to Close|Indicate After Completion|





















