In this challenge the processor creates a simple salad with 2 ingredients - tomatoes and romaine lettice.  The processor receives the cases of ingredients, transforms the ingredients into packages salads and then packs them into cases.  The processor challenge solution will create 3 events. Each solution should have an rfid tag or label that is created at one step and capture at another. Sensor data should be automatically captured during one of the event. Read the backstory [here.](https://github.com/jeanneduckett/AIMGlobal/wiki/Background-information-for-Farmers-to-meet-FSMA-204-Farm-CTE-KDE's)

***
**Events**
1. Receive the ingredients at the processing line
2. Transform the ingredients into finished salad assigning the new traceability lot code 
3. Pack the salads into cases 


***

Transformation KDEs
FTL food(s) used as ingredient(s)
KDEs must be linked to the new traceability lot for the food
* Traceability lot code for the food 
* Product description for the food to which the traceability lot code applies
* For each traceability lot used, the quantity and unit of measure of the food used from that lot

Transformation KDEs
New food produced
KDEs must be linked to the new traceability lot for the food
* New traceability lot code for the food
* Location description for where you transformed the food (i.e., the traceability lot code source), and (if applicable)
the traceability lot code source reference
* Date transformation was completed
* Product description for the food
* Quantity and unit of measure of the food
* Reference document type and reference document number

For RACs (other than a food obtained from a fishing vessel) that were not initially packed prior to your transformation of
the food, you must maintain records containing the information specified in § 1.1330(a) or (c).