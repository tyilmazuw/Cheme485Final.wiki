# Synthesis of Styrene from Methanol and Toluene
### Final Design Project: Planning Report
### CHEM E: 485 Process Design I

_Takuma Okamoto, Ziqi Jiang, Joanne Wong, & Taner Yilmaz_

Edited: Added Kinetics Data For Regrade

#
### Abstract:

Styrene is a precursor to many large copolymers and polystyrene. The polymers derived from styrene are then used in the manufacturing process to a plethora of plastics and resins used throughout industry. As such, the manufacturing of the styrene monomer itself has become a rather large topic in chemical engineering. New research has shown the ability to formulate styrene from methanol and toluene in a single catalyzed reaction step. Our group focuses on upscaling this process into a viable alternative to the current dehydrogenation of ethylbenzene into styrene.

#
### Background:

Styrene is currently produced from an endothermic process, alkylated benzene into ethylbenzene. Where the ethylbenzene is dehydrogenated via a catalyst into a styrene monomer with steam. However, high temperature and pressure steam can cause coking to occur on the catalyst, thus dilutions of the reactant composition must be made in order to improve the equilibrium. New research has shown the synthesis of styrene from toluene and methanol via a catalyst in a single reaction. With this in mind, an opportunity to develop a new process for such a reaction could enhance the efficiency and broaden the market for styrene manufacturing. 
<pre>
Desired Reaction:               Toluene + Methanol ⇋ Styrene + Water + Hydrogen
                                    <img src="https://latex.codecogs.com/gif.latex?C_7H_8&space;&plus;&space;CH_3OH&space;\rightleftharpoons&space;C_8H_8&plus;H_2O&plus;H_2" title="C_7H_8 + CH_3OH \rightleftharpoons C_8H_8+H_2O+H_2" />

Side Reaction:                      Toluene + Methanol ⇋ Ethylbenzene + Water
                                        <a href="https://www.codecogs.com/eqnedit.php?latex=C_7H_8&space;&plus;&space;CH_3OH&space;\rightleftharpoons&space;C_8H_10&plus;H_2O" target="_blank"><img src="https://latex.codecogs.com/gif.latex?C_7H_8&space;&plus;&space;CH_3OH&space;\rightleftharpoons&space;C_8H_10&plus;H_2O" title="C_7H_8 + CH_3OH \rightleftharpoons C_8H_10+H_2O" /></a>
</pre>

#
### Initial Kinetics Data:

From the AiChE 1985 Problem Statement the following kinetics experiments were performed:

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/Kinetics.PNG)

Figure 1: Kinetics Data from 1985 Problem Statement

We need to find a mode of the reaction rates that will fit this data provided in the table above. In ASPEN, the model we desire to use is an elementary rate model:

<a href="https://www.codecogs.com/eqnedit.php?latex=r&space;=&space;kP_{Toluene}P_{Methanol}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?r&space;=&space;kP_{Toluene}P_{Methanol}" title="r = kP_{Toluene}P_{Methanol}" /></a>

Where r is the rate of styrene formation (in the main reaction) or ethylbenzene formation (in the side reaction)
k is the rate constant and P is the partial pressures of the reactants.

k can be modeled from the Arrhenius equation:

<a href="https://www.codecogs.com/eqnedit.php?latex=k=Ae^{\frac{-E_a}{RT}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?k=Ae^{\frac{-E_a}{RT}}" title="k=Ae^{\frac{-E_a}{RT}}" /></a>

Where A is the Arrhenius constant and Ea is the activation energy for the reaction.

We fit this data to determine A and Ea (The needed aspen input values) via the following equations:

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/Kinetics2.PNG)

Figure 2: Overall Ea Calculation

This is the overall (main reaction + side reaction) activation energy. The activation energy for each reaction can be round by multiplying by the yield of the reaction:

Main Reaction:

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/Kinetics3.PNG)

Side Reaction:

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/Kinetics4.PNG)

Figures 3 & 4: Calculation of Ea for each reaction

And the Arrhenius constants are calculated:

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/Kinetics5.PNG)

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/Kinetics6.PNG)

Figures 5 & 6: Calculation of A for each reaction

#
### Thermodynamic Data:

Below is the reaction data regarding the catalyst at different operating conditions.


![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/PR1.PNG)

Figure 1: Operating condition data for the reaction of interest.

Relative thermodynamic properties of all species involved in the process is tabulated below. Since the relative species are organic and aqueous at high temperature and pressure, thermodynamic packages to be used are UNIFAC/UNIQUAC for the ASPEN simulation. 

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/PR2.PNG)

Figure 2: Thermodynamic Properties

_It is also important to note that toluene and methanol forms a liquid azeotrope at 87 mol %._

Notice that the relative volatility of styrene and ethylbenzene are relatively close to each other.

* Normal BP of Styrene: 276.8 ०F/ 136 ०C
* Normal BP of Ethylbenzene: 293 ०F/ 145 ०C

This suggests either a multistep distillation process or some type of absorption/stripper method is needed. 

Recycling excess methanol and toluene back into the feed should be considered. As such separating water from MeOH might become a priority since excess water can shift the reaction equilibrium to the left. Additionally, the cost of toluene is relatively high in comparison to our revenue from the styrene. 

* Normal BP of Methanol: 148.5 ०F/ 64 ०C
* Normal BP of Water: 212 ०F/100 ०C

Large volatility suggests either flash separation or trayed-distillation is needed between MeOH and water. Making this choice is dependent upon whichever is less energetically intensive and economically feasible. Additionally, separating the initial product stream after gassing off the hydrogen can be done by a stripper. That is, seperate the stream into two bulk streams of water + methanol and styrene + ethylbenzene. 

# 
### Block Flow Diagram:

As the problem statement asked for a proposed plant capacity of 300,000 metric tons of crude styrene produced per year, the material balance in the block flow diagram is based off of that. The following assumptions and statements were taken from the AIChE problem design data in order to complete the material balance:

1. Impurities in purchased methanol and toluene are negligible.
2. Water, ethylbenzene, and styrene recycled to the reactor feed are at small enough concentrations to pass through as inerts.
3. Solubility of hydrogen is negligible in liquid phases.
4. Except for methanol, negligible organics will partition in the liquid waste aqueous phase.
5. The partition coefficient for methanol is 1.40 (ratio of mole fraction in the organic phase to mole fraction in the aqueous phase).
6. Neglect water in the recycle methanol and neglect methanol losses.
7. Negligible water will partition into the organic phase. (Thus, only methanol will partition into both organic and aqueous phases)

Although the AIChE problem statement does mention aromatic phase separation specifications, they are not included in the BFD below as they are maximum wt % of undesired products in streams. Assume perfect separation for ethylbenzene. 

![](https://github.com/tyilmazuw/Cheme485Final/blob/master/Images/PR3.PNG)

Figure 3: Generic block flow diagram of the proposed process.

# 

### Order Of Magnitude Cost Analysis:

The costs of the species involved are as given in Table 8.4 of Turton:

* $0.672/kg for MeOH (Raw Material)
* $1.033/kg for Toluene (Raw Material)
* $1.598/kg for Styrene (Main Product)
* $1.268/kg for Ethylbenzene (Secondary Product)

<pre>Profit = Cost of Product - Cost of Raw Material = ($1.268/kg + $1.598/kg) - ($0.672/kg + $1.033/kg) = $1.161/kg 
                                              Profit = $1.161/kg
</pre>

Assuming 1000 kg/hr as a basis flowrate:

1.161  $/kg * (1000 kg/hr) * (24 hr/day) * (365 day/yr) = $10,170,360 / year

Starting raw materials are less than the desired products indicating that the process could be profitable if optimized correctly. Toluene is the limiting reactant which is desirable as it is the more expensive reactant. The plant will include a recycle stream to minimize the cost of wasted methanol. 

Additionally, the side reaction of toluene and methanol produces ethylbenzene. The ethylbenzene will have to be separated from the other non-polar organic product, styrene, to produce the high purity styrene product. The ethylbenzene product can be sold at $1.268/kg from Turton Table 8.4. 

The cost of the primary wastewater treatment is given in Turton Table 8.3 as $41/1000 m3. The estimation of waste treatment costs by CAPCOST will likely exceed the actual cost given that the wastewater produced has no solids, is non-hazardous, and can easily be processed. 

***

### References:

American Institute of Chemical Engineers Student Chapter, “Student Contest Problem: 1985”, American Institute of Chemical Engineers, 1985.


Richard T., Wallace B.W., Joseph A.S.,“Analysis, Synthesis, and Design of Chemical Processes”, Prentice Hall, 2012.








