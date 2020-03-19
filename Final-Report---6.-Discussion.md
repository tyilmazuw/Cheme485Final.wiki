"Now you go into more detail. This section is for the reader who still wants more information and is willing to read still further. Here you discuss the reasons for making choices and the reasons for discarding alternatives. This is where you discuss any optimization that was done. You might also discuss non routine or unique computational aspects."

Maybe talk about why no recycle, why we chose reactor temp, and using nonlinear regression to caclulate kinetics

Talk about thermodynamics package. Talk about simulation -- view rubric for deatials on what to talk about

### Discussion:

There are several design decisions we made throughout the project that require some additional explanation.

One major decision was that we did not include a recycle stream to recycle methanol & toluene. To include this recycle the process would need a compressor (to bring the recycle stream up to temperature) and additional utilities costs on the compressor and H-101 since there will be a greater material flow rate to heat up to the reaction temperature. The capital cost of the compressor and additional utilities costs provided a lower income than not having a recycle. This is because the single pass conversion of the reactor is so high that the cost of additional raw materials is cheaper than paying for the extra equipment and utilities costs to include a recycle stream. 

Another decision we made was how to calculate the reaction kinetics given Figure 1.a in the problem statement. We decided to perform a simple 2 point fit by using 2 data points to calculate activation energy and the Arrhenius pre-exponential constant. Using this method we verified that this Arrhenius model fits all data points within 5% of experimental values. We opted for this method over non-linear regression because this method will provide a closer fit to the 2 data points we chose to calculate the kinetics. Since we already decided that our reaction will take place at 495C, we wanted our kinetics fit closely to experiments near temperatures of 495C. Non linear regression would provide a fit optimal across the entire data set, but we were more focused on the 495C range which lead us to opt against non-linear regression.

We decided on 495C as the reaction temperature since the problem statement intends us to build a plant with a capacity of 300K tonnes styrene per year. 495C gets us closest to that number at a capacity of 320K tonnes per year. The other temperatures provided in the problem statement were more than 50% off the target production goal with 480C only providing 160K tonnes per year, and 510C providing 550K tonnes per year based off brief ASPEN simulations. Even though using higher reactions temperatures with higher reaction rates can be profitable with high recycle rates, we opted to stick to the demand given in the problem statement of 300K tonnes styrene per year.

UNIFAC was used a the thermodynamics package in our ASPEN simulation. UNIFAC was a result of following the decision tree shown in [4]