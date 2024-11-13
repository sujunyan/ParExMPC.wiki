_**ALADIN magic lamp enlightens the darkness through deeper knowledge**_, a.k.a.: learn more on how to design the real-time MPC using ALADIN.

## Core references on real-time MPC design using the ALADIN method:

* [B. Houska - J. Frasch - M. Diehl: An augmented Lagrangian based algorithm for distributed nonconvex optimization. SIAM Journal on Optimization, vol. 26, pp. 1101-1127, 2016.](https://epubs.siam.org/doi/abs/10.1137/140975991?journalCode=sjope8) - core paper introducing the ALADIN method.
* [Y. Jiang - J. Oravec - B. Houska - M. Kvasnica: Parallel MPC for Linear Systems with Input Constraints. IEEE Transactions on Automatic Control, vol. 66, pp. 3401-3408, 2021.](https://ieeexplore.ieee.org/document/9184106) - core reference for theoretical backgrounds of ParExMPC toolbox implementation.
* Y. Jiang - K. Fedorova - J. Su - J. Oravec - B. Houska - C.N. Jones: Fast and Lightweight: A Real-Time Parallelizable MPC for Embedded Systems. European Journal of Control, 2024 (under review).

## Overview of ALADIN-based MPC design:

* [B. Houska - Y. Jiang: Distributed Optimization and Control with ALADIN. In: Recent Advances in Model Predictive Control. Lecture Notes in Control and Information Sciences, vol. 485, pp. 135-163, Springer, Cham., 2021.](https://link.springer.com/chapter/10.1007/978-3-030-63281-6_6) - overview of distributed optimization and control algorithms based on the ALADIN method.
* [B. Houska - J. Shi: Distributed MPC with ALADIN--A Tutorial. Preprints of the American Control Conference (ACC), Atlanta, GA, USA, pp. 358-363, 2022.](https://ieeexplore.ieee.org/document/9867182) - a tutorial paper introducing ALADIN and its application to distributed MPC design.
* [B. Houska - D. Kouzoupis - Y. Jiang - M. Diehl: Convex optimization with ALADIN. Optimization Online preprint, 2017.](https://optimization-online.org/2017/01/5827/) - convergence results for the ALADIN method in the context of distributed convex optimization.

## Theoretical backgrounds on ALADIN-based MPC design:

* [D. Kouzoupis - R. Quirynen - B. Houska - M. Diehl: A block based ALADIN scheme for highly parallelizable direct optimal control. American Control Conference (ACC), pp. 1124-1129, 2016.](https://ieeexplore.ieee.org/document/7525066) - an early paper introducing the ALADIN method for distributed nonlinear MPC design.
* [J. Oravec - Y. Jiang - B. Houska - M. Kvasnica: Parallel Explicit MPC for Hardware with Limited Memory. Preprints of the 20th IFAC World Congress, Toulouse, France, vol. 20, pp. 3356-3361, 2017.](https://www.sciencedirect.com/science/article/pii/S2405896317308741) - original paper introducing parallel explicit MPC design with fixed complexity.
* [J. Shi - Y. Jiang - J. Oravec - B. Houska: Parallel MPC for Linear Systems with State and Input Constraints. IEEE Control Systems Letters, vol. 7, pp. 229-234, 2022.](https://ieeexplore.ieee.org/document/9815081) - introducing the guaranteed state constraint satisfaction.
* [K. Wang - Y. Jiang - J. Oravec - M. Villanueva - B. Houska: Parallel Explicit Tube Model Predictive Control. 58th IEEE Conference on Decision and Control, Nice, France, pp. 7696-7701, 2019.](https://ieeexplore.ieee.org/document/9029177) - extending ALADIN-based parallel MPC design toward uncertain systems.

## Further reading on general ALADIN methods and implementation

* [A. Engelmann - Y. Jiang - H. Benner - R. Ou, B. Houska - T. Faulwasser: ALADIN-alpha -- An open-source MATLAB toolbox for distributed non-convex optimization. Optimal Control Applications and Methods, pp. 4-22, 2021.](https://onlinelibrary.wiley.com/doi/full/10.1002/oca.2811) - introduces a generalized ALADIN-based distributed and decentralized non-convex solver.
* [A. Engelmann - Y. Jiang - B. Houska - T. Faulwasser: Decomposition of nonconvex optimization via bi-level distributed ALADIN. IEEE Transactions on Control of Network Systems 7 (4), pp. 1848-1858, 2020.](https://ieeexplore.ieee.org/document/9126263) - decentralized non-convex optimization via bi-level distribution of the ALADIN method with decentralized variants of conjugate gradient and ADMM employed at the inner level.
* [D. Burk - A. Völz - K. Graichen: Distributed Optimization with ALADIN for Non-convex Optimal Control Problems. 59th IEEE Conference on Decision and Control (CDC), Jeju, Korea (South), pp. 4387-4392, 2020.](https://ieeexplore.ieee.org/document/9304459) - introducing the ALADIN method towards control of the nonlinear systems in the continuous-time domain.

## Tailored applications and case studies of the ALADIN method
* [A. Engelmann - T. Mühlpfordt - Y. Jiang - B. Houska - T. Faulwasser: Distributed AC optimal power flow using ALADIN. IFAC-PapersOnLine, vol. 50, pp. 5536-5541, 2017.](https://www.sciencedirect.com/science/article/pii/S2405896317315823) - application of the ALADIN method to AC optimal power flow problem.
* [A. Engelmann - Y. Jiang - T. Mühlpfordt - B. Houska - T. Faulwasser: Toward distributed OPF using ALADIN. IEEE Transactions on Power Systems 34 (1), pp. 584-594, 2018.](https://ieeexplore.ieee.org/document/8450020) - application of the ALADIN method to non-convex AC optimal power flow problems in a distributed fashion.
* [Y. Jiang - P. Sauerteig - B. Houska - K. Worthmann: Distributed optimization using ALADIN for MPC in smart grids. IEEE Transactions on Control Systems Technology 29 (5), pp. 2142-2152, 2020.](https://ieeexplore.ieee.org/document/9248021) - the ALADIN method tailored to solve optimization problems arising in smart grids.
* [X. Du - A. Engelmann - Y. Jiang - T. Faulwasser - B. Houska: Distributed state estimation for AC power systems using Gauss-Newton ALADIN. IEEE 58th Conference on Decision and Control (CDC), pp. 1919-1924, 2019.](https://ieeexplore.ieee.org/document/9028966) - application of the ALADIN method to the AC power system state estimation problem
* [S.O. Muhanji - A.M. Farid: Distributed Economic Model Predictive Control of an Electric Power System Using ALADIN. 22nd IEEE International Conference on Industrial Technology (ICIT), Valencia, Spain, pp. 593-598, 2021.](https://ieeexplore.ieee.org/document/9453627) - introducing the ALADIN method toward the distributed economic
MPC for the electric power distribution system
* [G. Sun - G. Li - S. Xia - M. Shahidehpour - X. Lu - K. W. Chan: ALADIN-Based Coordinated Operation of Power Distribution and Traffic Networks With Electric Vehicles. IEEE Transactions on Industry Applications, vol. 56, pp. 5944-5954, 2020.](https://ieeexplore.ieee.org/document/9079677) - application of the ALADIN method for modeling the power distribution and traffic networks with electric vehicles
* [J. Zhai - X. Dai  - Y. Jiang  - Y. Xue  - V. Hagenmeyer  - C.N. Jones - X.P. Zhang: Distributed Optimal Power Flow for VSC-MTDC Meshed AC/DC Grids Using ALADIN. IEEE Transactions on Power Systems, vol. 37, pp. 4861-4873, 2022.](https://ieeexplore.ieee.org/document/9726913) - ALADIN method tailored to solve the non-convex AC/DC OPF problem for emerging voltage source converter-based multiterminal high voltage direct current meshed AC/DC hybrid systems
* [Y. Lei - X. Yang - D. Xiao - J. Han: Maximal Renewable Power Penetration Computation with Augmented Lagrangian Alternative Direction Inexact Newton Method. 4th International Conference on Power and Energy Technology (ICPET), Beijing, China, pp. 705-708, 2022.](https://ieeexplore.ieee.org/document/9918223) - application of the ALADIN method for estimating the maximal power penetration of renewable energy formulated as an optimal power flow problem
* [P. Chanfreut - J. M. Maestre - D. Krishnamoorthy - E. F. Camacho: ALADIN-Based Distributed Model Predictive Control with Dynamic Partitioning: An Application to Solar Parabolic Trough Plants. 62nd Conference on Decision and Control (CDC), Singapore, pp. 8376-8381, 2024.](https://ieeexplore.ieee.org/document/10383426) - application of the ALADIN method for distributed MPC design of temperature control of a heat transfer fluid in a set of solar parabolic collectors



