* **Why does the number of infected cases decreases instantly in SIR but not in SEIR?**

In our paper, the best possible scenarios are considered where the lockdown is instantaneous and complete. In the SIR model, it implies that the basic reproductive ratio is now less than 1 and the number of cases starts decreasing instantly. 

SEIR has an additional exposed class E. For some infections, including COVID-19, there is an incubation period during which individuals have been infected but are not yet infectious. SEIR accounts for this. In SEIR, the cases literally have to go from these stages S->E->I->R. Since E->I have a typical N_E-day scale, the infection case will increase in this window. For SIR, there is no such intermediate stage, and thus, the cases start to decline immediately.

* **What operation system is needed to install and run PyRoss**?
PyRoss runs on all operating systems once all [requirements](https://github.com/rajeshrinet/pyross#installation) are installed. For Microsoft windows, it may require some more work as described in [#14](https://github.com/rajeshrinet/pyross/issues/14).