### Exact schedulability test for Global EDF on Multiprocessors

An exact schedulability test for Global EDF (GEDF) multiprocessor scheduling. Applies to real-time **sporadic** tasks with constrained deadlines. In fact, it is well known that on multiprocessor, the periodic release **is not** the worst-case for sporadic tasks. Implemented in C++.

By default, the deadlines are assumed to be implicit (that is $D_i = P_i$).

This code implements the algorithm and pruning rule described in the paper

> Artem Burmyakov, Enrico Bini. "Improving the Efficiency of Global EDF Exact Schedulability Test", IEEE Transactions on Computers 75(11):3759-3772, November 2026. DOI: [10.1109/TC.2026.3717057](https://doi.org/10.1109/TC.2026.3717057)
