Obriareus ships with eight algorithms for your convience:

* **e-first:** This algorithm uniformly selects from the set of arms, performing unordered sweeps of each arm before beginning again, until its exploration budget is exhausted (not enough remains to pull even the minimum cost arm). At the end of the exploration phase, the arms are sorted by the ratio of their estimated mean reward to pulling cost. During exploitation, the best-ranking arm, which we refer to as the active arm, is pulled until it cannot be afforded in the remainder of the budget. This process is repeated with the best of the remaining affordable arms until the budget is exhausted. Note that this algorithm, along with all algorithms included by default, is "online," meaning that if an arm other than the active arm becomes the best-ranking arm, the active arm will switch to the new best-arm. Syntax: `com.samvbeckmann.obriareus.EFirst, <epsilon>`

* **Greedy:** A specific case of the e-first algorithm, greedy pulls each arm exactly once in the exploration phase, 
              and thereafter always pulls the arm with the highest observed average payoff. Syntax: `com.samvbeckmann.obriareus.Greedy`

* **fKUBE:** The Fractional Knapsack-based
             Upper Confidence Bound Exploration and Exploitation
             (fKUBE) [Tran-Thanh et al., 2010], is based on a class of
             upper-confidence bound (UCB) based algorithms originally
             developed for the MAB problem without budget constraints.
             This algorithm has a minimal exploration phase, pulling each
             arm exactly once, and thereafter uses a confidence bound
             based on the reward-cost ratio of the arms to determine
             which arm should be pulled at time t + 1. Syntax: `com.samvbeckmann.obriareus.FKUBE`

* **fKDE:** The Fractional Knapsack-based Decreasing Epsilon algorithm (fKDE) [Long Tran–Thanh], uses an epsilon value
            to assign each arm (whose cost <= budget) a probability of being pulled. The arm with the best reward/cost
            ratio is given a probability of (1 - epsilon), all other feasible arms are assigned a probability of
            epsilon/K, where K is the number of feasible arms. An arm is selected based on those probabilities to be
            pulled. As the time increases, the epsilon decreases. Syntax: `com.samvbeckmann.obriareus.FKDE, <tuning factor>`

* **UCB-BV1:** An upper confidence-bound (UCB) algorithm, UCB-BV1 [Wenkui Ding et al., 2013] explores by pulling each
               arm once, then calculating a "d value" for each arm. The arm with the highest d value is then pulled on
               each pass. Syntax: `com.samvbeckmann.obriareus.UCBBV1`

* **l-split:** l-split drops a proportion of the available arms. The drop fraction is given by a passed l-value.
               After each iteration, the drop fraction of the remaining arms is dropped, only the arms with the best
               cost/reward ratio making it to the next iteration. Syntax: `com.samvbeckmann.obriareus.Lsplit, <lambda>`

* **e-progressive:** A special version of the l-split algorithm, e-progressive has a well-defined exploration phase
                     determined by an epsilon passed to the algorithm. The l-value is generated such that the algorithm
                     gets down to one arm at the end of the exploration phase. Syntax: `com.samvbeckmann.obriareus.Eprogressive, <epsilon>`

* **SOAAv:** Survival of the Above Averge (SOAAv), successively narrows down the set of active arms by eliminating
             underperforming arms. But rather than eliminating a fixed number of arms after each pass, it eliminates
             arms whose estimate reward-cost ratio is below (1 + x) times the average of such ratios of the arms in the
             last pass. Setting x = 0 means only above average individuals survive from one pass of the arms to the
             next. Note again that this is an online-exploration approach where a previously eliminated arm can come
             back into the active set if estimates of other active arms drop. Syntax: `com.samvbeckmann.obriareus.SOAAv, <x>`