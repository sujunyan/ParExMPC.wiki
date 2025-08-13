# ParExMPC

ParExMPC is an open-source toolbox for real-time close-to-optimal Model Predictive Control (MPC) design providing [MATLAB](https://www.mathworks.com/products/matlab.html)-based user interface and tailored C-code solver. 

## Table of Contents

- [What is ParExMPC](https://github.com/sujunyan/ParExMPC/wiki/What-is-ParExMPC)
- [Contact](https://github.com/sujunyan/ParExMPC/wiki/Contact)
- [License](https://github.com/sujunyan/ParExMPC/wiki/License)
- [Installation and maintenance](https://github.com/sujunyan/ParExMPC/wiki/Installation-and-maintenance)
- [How to use ParExMPC](https://github.com/sujunyan/ParExMPC/wiki/How-to-use-ParExMPC)
- [References](https://github.com/sujunyan/ParExMPC/wiki/References)

## What is ParExMPC
ParExMPC is an open-source C-code library centered around a real-time Model Predictive Control (MPC) algorithm tailored for managing large-scale, structured linear systems featuring polytopic state and control constraints. ParExMPC toolbox implements a parallel suboptimal MPC approach that takes the current state measurement as input and computes a suboptimal control by evaluating a finite number of piecewise affine functions. These functions correspond to the explicit solution maps of small-scale multi-parametric Quadratic Programming (QP) problems.
The designed feedback controller intentionally prioritizes suboptimal performance to meet real-time constraints within the allotted time frame. Furthermore, ParExMPC provides a lower bound for the fixed number of iterations within the algorithm, ensuring closed-loop asymptotic stability. 
Numerical simulations demonstrated the scalability of our toolbox to systems with a substantial number of decision variables and extended control horizons. These system sizes significantly surpass the capabilities of existing optimal Explicit MPC controllers. Moreover, the ParExMPC toolbox showcases superior runtime performance compared to state-of-the-art implementations of implicit MPC controllers (i.e., those using online optimization).

##  Contact
Questions and comments should be addressed to:
[Yuning Jiang](https://people.epfl.ch/yuning.jiang?lang=en), [Kristina Fedorova](https://www.uiam.sk/~oravec/?show_id=3&lang=en), [Junyan Su](https://sujunyan.github.io/), [Juraj Oravec](https://www.uiam.sk/~oravec/?show_id=3&lang=en), [Boris Houska](https://faculty.sist.shanghaitech.edu.cn/faculty/boris/), [Colin N. Jones](https://people.epfl.ch/colin.jones).

##  License 

Disclaimer: ParExMPC toolbox is licensed under the [MIT License](https://opensource.org/licenses/MIT). Please review the license before using the ParExMPC toolbox.

###  How to cite ParExMPC

ParExMPC is introduced in the paper: [Yuning Jiang - Kristína Fedorová - Junyan Su - Juraj Oravec - Boris Houska - Colin N. Jones: Fast and Lightweight: A Real-Time Parallelizable MPC for Embedded Systems, European Journal of Control, 2025](https://doi.org/10.1016/j.ejcon.2025.101217).

BibTex entry for use in Latex with:

    @article{ParExMPC,
    author = {Yuning Jiang and Kristina Fedorova and Junyan Su and Juraj Oravec and Boris Houska and Colin N. Jones},
    title = {Fast and Lightweight: A Real-Time Parallelizable MPC for Embedded Systems},
    journal = {European Journal of Control},
    publisher = {Elsevier},
    issn = {1099-1514},
    pages = {101217},
    volume = {83},
    year = {2024},
    doi = {https://doi.org/10.1016/j.ejcon.2025.101217},
    } 

## Installation and maintenance

* [Installation and maintenance](https://github.com/sujunyan/ParExMPC/wiki/Installation-and-maintenance)
* [Changelog](https://github.com/sujunyan/ParExMPC/wiki/Changelog)

## User Guide 

* [How to use ParExMPC](https://github.com/sujunyan/ParExMPC/wiki/How-to-use-ParExMPC)

## References

* [ALADIN references](https://github.com/sujunyan/ParExMPC/wiki/References)
* [Multi-Parametric Toolbox (MPT)](https://www.mpt3.org/)
