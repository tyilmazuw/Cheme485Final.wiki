### Introduction: 

Styrene is currently produced from an endothermic process, involving converting alkylated benzene into ethylbenzene. When ethylbenzene is dehydrogenated, the products are a styrene monomer and steam. However, high temperature and high pressure steam can cause coking to occur on the catalyst. Thus, dilutions of the reactant composition must be made in order to improve the equilibrium. In 1985, the American Institute of Chemical Engineers (AIChE) presented research showing the synthesis of styrene from toluene and methanol via a catalytic single reaction. AIChE developed this synthesis into a student contest problem, providing students with the following statements:

1. Synthesize the optimum flowsheet and material balance for the new styrene process. (Final purification of the crude styrene is beyond the scope of the assignment.)
2. Size and estimate the cost of the major pieces of equipment.
3. Estimate the installed equipment capital cost.
4. Estimate the manufacturing cost.
5. Using net present value as the economic indicator, estimate the after-tax profitability of the optimum process. Base the estimate on the following assumptions: 10 year life, 48% income tax, 7% inflation rate, 12% interest rate, and working capital as 20% of the manufacturing capital. Also assume the following sales values and product charges:

#

**Table 1.a:** Assumed product and manufacturing charges.

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table1aremake.PNG)

#

It is also assumed that the onstream time is 100% (8,760 hours per year).

The synthesis of styrene with the new reaction process is presented below.

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/IntroRxn.PNG)

Reaction data regarding the catalyst at different operating conditions was also provided in the 1985 AIChE problem statement. It is important to notice that the data given was conducted under stoichiometric equimolar feed of toluene and methanol. As such, the final design process is to reflect equimolar feeds to be consistent with the given data.

#

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Figure1.PNG)

**Figure 1.a:** Operating condition data for the reaction of interest.

#

Assuming that the reaction kinetics follows an Arrhenius power law dynamic as shown in Eq 1 and 2. The reaction kinetics were calculated by using the data shown in Figure 1. Below are the tabulated properties that were used for the reaction simulation in ASPEN. Calculations for these parameters can also be found in the Appendix sections A and B.

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Equations1%262.PNG)

Where ‘r’ is the rate of reaction, and ‘P’ is the partial pressure of the reactant species relative to the total pressure of the system assuming that the system obeys the ideal gas law. ‘k’ represents the rate constant which is proportional to the pre-exponential factor ‘A’. 

#

**Table 2.a:** Kinetic properties used for reaction modeling.

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Table2a.PNG)

#

Notice that the relative volatility of styrene and ethylbenzene are close to each other.

* Normal BP of Styrene: 276.8 ०F/ 136 ०C
* Normal BP of Ethylbenzene: 293 ०F/ 145 ०C

* Normal BP of Methanol: 148.5 ०F/ 64 ०C
* Normal BP of Water: 212 ०F/100 ०C

As such the general approach to this problem primarily focused upon properly employing separation methods in order to maximize product purity while keeping equipment costs low and physically realizable. A good separation between the desired product, styrene, and the unreacted ethylbenzene is key. The general block flow diagram below in Figure 2.a  laid out the foundational approach towards meeting a production goal of 300,000 metric tonnes of crude styrene product a year which was later subject to change throughout the development of the final process flow diagram by running a Level II process simulation via ASPEN.

#

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/FinalReport/Figure2a.PNG)

**Figure 2.a:** Generic block flow diagram of the proposed process.


#

It is important to note that the following assumptions provided by the original AIChE problems were made in order to develop our final process.

1. Impurities in purchased methanol and toluene are negligible.
2. Stoichiometric equimolar feeds of reactant methanol and toluene.
3. Water, ethylbenzene, and styrene recycled to the reactor feed are at small enough concentrations to pass through as inerts.
4. Solubility of hydrogen is negligible in liquid phases.
5. Except for methanol, negligible organics will partition in the liquid waste aqueous phase.
6. The partition coefficient for methanol is 1.40 (ratio of mole fraction in the organic phase to mole fraction in the aqueous phase).
7. Neglect water in the recycled methanol and neglect methanol losses.
8.Negligible water will partition into the organic phase. (Thus, only methanol will partition into both organic and aqueous phases)

