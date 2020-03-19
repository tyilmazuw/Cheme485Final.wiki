### Results:

A preliminary Level I process simulation originally required a two-step distillation method in order to successfully separate and recycle excess unreacted toluene. This was later disproved in the Level II analysis, since the estimated reaction kinetics in conjunction with a plug-flow reactor (PFR) resulted in surprisingly better yields. This eliminated the need for a recycle stream. Additionally, after optimizing the distillation column as a RADFRAC in ASPEN it was discovered that optimal separation could be achieved with a single distillation column if a 3-phase flash separator was employed prior. This was possible since hydrogen was the most volatile species being a gas at atmospheric pressure, while water and methanol created a separate aqueous phase from the remaining organics. As such, a 3-phase flash immediately proceeding the effluent stream from the reactor successfully conducted a liquid-liquid-gas separation.

Figure 2, below showcases the final process flow diagram followed by its correlating stream table calculated from a Level II ASPEN simulation. 

#

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Figure2.PNG)<br>
**Figure 2:** Final process flow diagram obtained after a Level II process simulation.

#

**Table 2:** Correlating stream table obtained for an ASPEN simulation.<br>

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table2-1-4.PNG)<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table2-5-8.PNG)<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table2-9-12.PNG)<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table2-13-15.PNG)<br>

#

#### Equipment Summary:

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Equiptment1.PNG)<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Equiptment2.PNG)<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Equiptment3.PNG)<br>

#

#### Economic Anaylsis

In the AIChE problem statement, the following manufacturing costs are given in addition to Table 1.a.


#

**Table 3:** Additional manufacturing costs given in the problem statement.<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table3.PNG) <br>
*Note that K = thousands and M = millions.<br>
**840 hrs/week total operating labor<br>

#

The cost of manufacturing (COMD) can be calculated by the sum of the direct manufacturing costs (DMC), the fixed manufacturing costs (FMC) and the general expenses (GE).

According to Turton, the cost of manufacturing (COMD) can be found if the following five costs are known:
1. Fixed capital investment (FCI): (CTM or CGR)
2. Cost of operation labor (COL)
3. Cost of utilities (CUT)
4. Cost of waste treatment (CWT)
5. Cost of raw materials (CRM)

Using the equation 8.2 from Turton[3], the cost of manufacturing can be calculated:
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Equation3.PNG)

The fixed capital investment (FCI) can be approximated with the total grass roots cost (CGR) found by Capcost. Screenshots of the Capcost spreadsheet and detailed calculations can be found in the Appendix Section E. Note that for Capcost, the CEPCI is 397. From Capcost, the FCI is found to be $8.82M.

The FCI is based on the equipment cost as the grass roots costs is a function of the total bare module cost. An itemized equipment purchasing table is provided in Table 4. 

#

**Table 4:** Equipment Purchasing Summary<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table4.PNG)

#

The cost of operation labor (COL) can be calculated by determining the number of operators per shift, determining the number of operators that is hired for each operator needed and assuming an hourly rate for an operator to be $19.00 (given in the problem statement). Detailed calculations can be found in the Appendix and it is found that the annual COL is $474K.

The cost of utilities (CUT) can be determined through Capcost by inputting the utilities and heat duty data. An itemized utilities summary is provided below in Table 5. The total annual utility cost is $4.48M.

#

**Table 5:** Utilities Summary<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table5.PNG)

#

The cost of raw materials (CRM) and waste treatment (CWT) can be determined by using the flow rates of the raw materials and waste and their prices. The product charges were given in the problem statement and listed again in Table 1.a while the cost of raw materials is given in Table 3 above. The itemized raw material and waste treatment costs are outlined in Table 6. The total raw material cost is $230M/yr and the total waste treatment cost is $644K/yr. The catalyst used in the PBR said to be non-fouling and non-deactivating in the problem statement, for this reason the catalyst was lumped into the equipment cost of the reactor because it is assumed to be a one-time purchase.

#

**Table 6:** Raw Materials and Waste Treatment Expenses Annually<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table6.PNG)

#

#### Yearly Revenue and Expenses:

The yearly revenue is the sum of all annual product sales. Styrene can be sold for $0.91/kg and Ethylbenzene can be sold for $0.57/kg as shown in Table 1.a. The expected annual revenue is shown below to be $413M/yr. Preliminarily speaking, it is good that the expected annual revenue exceeds the cost of material by a large margin. This will decrease the time necessary to recoup the initial investment. 


#

**Table 7:** Annual Revenue Breakdown<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table7.PNG)

#

The annual expenses are measured as cost of manufacturing (COMD) which is calculated as a function of FCI, operating labor, utilities, waste treatment, and raw material cost. The COMD comes out to $292M/yr as shown below.

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/COMD%20Equations.PNG)

#### Investment Summary:

Based on the Capcost analysis, the designed styrene plant is economically feasible. The largest contributor to the cost of manufacturing (COMD) by far is the cost of raw materials (CRM). CRM comes out to $230M/yr against a revenue of $413M/yr. This is consistent with industry data in which the CRM typically dominates the COMD. 

The cost of utilities (CUT) is low, suggesting efficient use of streams and equipment. The CUT is lowered by the use of the reactor product stream to heat up the reactor feed stream through use of a shell-and-tube heat exchanger. The additional cost of utilities incurred by performing reactor preparation using high-pressure steam is estimated at $3.2M/yr by Capcost. By using the hot product stream to heat the reactor feed, we are able to cut down considerably on utility costs. We not only spend less money on reactor feed preparation, but also eliminate the need for an additional piece of cooling equipment in order to lower the temperature of the reactor product stream to prepare for separation.

The cost of waste treatment (CWT) is also low, indicating a high degree of separation is reached for the waste streams. The data in the stream tables shows that water is the only component in the aqueous waste (Stream 11). The cost for purifying essentially pure water is extremely low at $3,580 based on a primary filtration cost estimate. The cost of treating the gaseous waste (stream 10) is significantly higher at $608,651. The off-gas contains a high composition of hydrogen, which if separated, could generate additional revenue. However, there remains a considerable amount of water left in the gaseous waste as well as smaller amounts of styrene and unreacted ethylbenzene. For the purposes of this design, the separation of the off-gas waste stream is neglected in the design of the styrene plant. The gaseous waste will be treated by a third-party facility, incurring some additional cost of waste treatment. 

Data for Calculations: 
* Cost of land = $1,250,000
* Annual interest rate = 0.10
* Working capital = $22,800,000
* FCI = $8,820,000
* Salvage value = $515,080
* Taxation rate = 0.42 

Over a 10 year period, assuming the estimated revenue and the estimated cost of manufacture are fixed at $412,899,937 and $292,275,465. 

In year 10: 
* Add back the capital cost + salvage

The yearly non-discounted cash flow is shown below, this is the first step to calculating after-tax net profitability. In year 0 the FCI and WC are subtracted, years 1-10 have the plant running with revenue from selling styrene and ethylbenzene. The manufacturing costs are subtracted from the revenue to get $120M annually. On year 10 we salvage the plant for land and plant value.

#

**Table 8:** Yearly Cash Flow and Revenue Breakdown.<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table8.PNG)

#

Graphing the data from the cash flow in Table below yields the cash flow diagram shown below.

#

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Figure3.PNG)<br>
**Figure 3:** Annual Revenue Over 10 Years

#

Using a P/F discount with 10% interest rate, and 48% income tax the discounted cash flow diagram is as shown below.

#

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Figure4.PNG)<br>
**Figure 4:** Annual Discounted Cash Flow Over 10 Years

#

Summing all of the cash flows to make a cumulative discounted cash flow diagram is shown below.

#

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Figure5.PNG)<br>
**Figure 5:** Cumulative Discounted Cash Flow Over 10 Years

#### Note the NPV at Year 0 comes out to be $406M from this figure.

#

The NPV is defined as the value of the last year's cumulative discounted cash flow value. The NPV after-tax profit is found to be $406M for this project. 

And for depreciation considerations: We used a MACRS 5-Year Depreciation model. The Table below shows the depriciation used in the calculation of the discounted cash flow.

#

**Table 9:** MACRS Depreciation<br>
![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table9.PNG)

#

Further, the DCFROR is calculated by finding the interest rate that sets the NPV = 0. This interest rate was found to be 2.4 as shown in the figure below.

#

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/DCFROR.PNG)
**Figure 6:** DCFROR Calculation

#