In this challenge the processor creates a simple salad with 2 ingredients - tomatoes and romaine lettuce.  The processor receives the cases of ingredients, transforms the ingredients into packages salads and then packs them into cases.  The processor challenge solution will create 3 events. Each solution should have an RFID tag or label that is created at one step and captured at another. Sensor data should be automatically captured during one of the event. Read the backstory [here.](https://github.com/jeanneduckett/AIMGlobal/wiki/Background-Information-for-Good-Processing-Salad-Challenge)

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
the food, you must maintain records containing the information specified in § 1.1330(a) or (c). [Link](https://www.federalregister.gov/documents/2020/09/23/2020-20100/requirements-for-additional-traceability-records-for-certain-foods)

***

Traceability lot code (TLC) means a descriptor, often alphanumeric, used to uniquely identify a traceability lot within the records of the firm that assigned the traceability lot code.  

You must assign a traceability lot code to a food on the Food Traceability List (FTL) when you do any of the following: initially pack a raw agricultural commodity (RAC) other than a food obtained from a fishing vessel; perform the first land-based receiving of a food obtained from a fishing vessel; or transform a food. If you receive an FTL food from an entity that is exempt from the final rule, you must assign a TLC if one has not already been assigned (unless you are a retail food establishment or restaurant). Otherwise, you must not establish a new TLC when you conduct other activities (e.g., shipping) for a food on the Food Traceability List. 

Once a food has been assigned a TLC, the records required at each Critical Tracking Event (CTE) must include that TLC. All of the Key Data Elements (KDEs), including the TLC, must be linked to the relevant traceability lot.