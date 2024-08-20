##  ParExMPC R20240820

### Improvements/changes:
* Introduced user-enabled trigger (attribute `par_flag`) for parallel computing. The default setting for parallel evaluation `par_flag` is `true` if MPC prediction horizon _N_ is larger or equal to 20. Otherwise, set `par_flag = true` and set the value of `par_threshold` for a user-defined preference. 

###  Fixed bugs:
* _none_

### Bugs and known limitations:
* _empty_


##  ParExMPC R20231203

### Improvements/changes:
* Introduced real-time close-to-optimal parallel explicit MPC design.
* Introduced interface for [Multiparametric Toolbox](https://www.mpt3.org/).

###  Fixed bugs:
* _Non-Applicable_

### Bugs and known limitations:
* _empty_