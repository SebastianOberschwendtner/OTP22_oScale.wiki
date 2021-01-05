# Requirements for Timing
|Requirement| Timing|
|---|---:|
|Update Rate Display| 5 Hz |
|Get ADC Sample| 100 Hz |
|Read Input Switches| 5 Hz|

# Task Schedule:
Notes:
- The order in the table represents the task priority.

|Task Group|Task Name|Description|T<sub>avg</sub>|T<sub>max</sub>|Schedule|Rate|
|:---:|---|---|---:|---:|---:|---:|
|*n/a*<b><sup>1</sup></b>|Scheduler| Performs the scheduling for **3** tasks. |15.7 &mu;s|16.2 &mu;s| 200 &mu;s|5 kHz|
|*TASK0*|Task_Disp| Sends the content to the display.|1.8 &mu;s|1.8 &mu;s| 200 &mu;s|5 kHz|
|*TASK0*|Task_GUI| Generates the content for the display.|11.6 &mu;s|90.3 &mu;s| 200 &mu;s|5 kHz|
|*TASK1*|Task_ADC| Samples the ADC and filters the data.|138.9 &mu;s|140.5 &mu;s| 10000 &mu;s|100 Hz|
|*TASK2*|Task_SYS| Triggers the GUI, interacts with the user.|xx &mu;s|xx &mu;s| 200000 &mu;s|5 Hz|

<b><sup>1</sup></b>Is executed within an interrupt routine. This makes the schedule more consistent, when tasks take longer than their assigned schedule. &rarr; No tasks are falsely skipped.