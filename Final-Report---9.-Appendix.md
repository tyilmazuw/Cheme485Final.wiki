
***

## Appendix Contents:

A. Activation Energy Calculations <br>
B. Reaction Rate Pre-exponential Factor Calculations <br>
C. ASPEN Flowsheet <br>
D. ASPEN Stream Table <br>
E. CAPCOST Spreadsheet <br>
F. Cost of Operation Labor (COL) Calculation <br>

#


***

### A. Activation Energy Calculations

From Figure 1, choose two different operating conditions and use their reaction rates, respective temperatures and respective pressures to calculate total activation energy. The following data was used for the below calculations:

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/A1.PNG)

The problem statement assumes an equimolar feed mixture of methanol and toluene to the reactor - therefore their partial pressures should also be equivalent to 200 kPa. 

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/A2.PNG)<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/A3.PNG)

#

### B. Reaction Rate Pre-exponential Factor Calculations

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/B1.PNG)

#

### C. ASPEN Flowsheet

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/C1.PNG)

#

### D. ASPEN Stream Table

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/D1.PNG) <br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/D2.PNG) <br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/D3.PNG) <br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/D4.PNG) <br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/D5.PNG) <br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/D6.PNG) <br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/D7.PNG) <br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/D8.PNG) <br>

#

### E. CAPCOST Spreadsheet

The CAPCOST Spreadsheet is attached to the master branch as CAPCOST_2012.xlsx

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/E1.PNG) <br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/E2.PNG) <br>

#

### F. Cost of Operation Labor (COL) Calculation

To calculate the cost of operation labor (COL), it is first necessary to calculate the number of operators that are needed for a 8,320 hour work year. Using equation 8.3 from Turton, the number of operators per shift can be calculated:

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/F1.PNG) <br>

P’ is the number of processing steps involving the handling of particulate solids while ‘Nnp’ is the number of nonparticulate processing steps and includes compression, heating, cooling, mixing and reaction. Pumps and vessels are not counted when evaluating ‘Nnp’. For this process, P = 0 while Nnp = 7. Therefore, the number of operators required per shift is 2.81. 

According to Turton, the number of operators that need to be hired for one operator position can be calculated by the following assumptions:
* An operator works 49 weeks a year with 3 weeks of vacation / sick leave
* Each operator works 40 hours in a week in 8 hour shifts yielding 5 shifts per week

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/F2.PNG) <br>

Operating labor can be calculated by multiplying the number of operators per shift by the number of operators hired for each operator needed which is approximately 12 operators. According to Table 3, the hourly rate of an operator is $19.00 which corresponds to $39,520 for a 2080 hour year. Therefore, the COL annually is $474,240.

