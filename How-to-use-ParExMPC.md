## Table of Contents

- [Problem formulation](#Problem-formulation)
- [Getting Started](#Getting-Started)
- [Tutorial example](#tutorial-example)
- [Interface for MPT toolbox](#Interface-for-MPT-toolbox)
- [Embedded System DEMO](#Embedded-System-DEMO)

## Problem formulation
ParExMPC toolbox solves the MPC design problem of the following form:

<a href="[https://www.codecogs.com/eqnedit.php?latex=\begin{align*}&space;&\text{minimize}\;&&space;(x_N&space;-&space;x_{r})^T&space;P&space;(x_N&space;-&space;x_{r})&&space;&plus;&space;\sum_{k=0}^{N-1}&space;(x_k-x_r)^T&space;Q&space;(x_k-x_r)&space;&plus;&space;(u_k&space;-&space;u_r)^T&space;R&space;(u_k&space;-&space;u_r)&space;\\&space;&\text{subject&space;to}\;&&space;x_{k&plus;1}&space;&=&space;Ax_k&plus;Bx_k&&space;\\&space;&&y_{min}&space;&\leq&space;Cx_k&plus;Du_k&space;\leq&space;y_{max}&space;\\&space;&&u_{min}&space;&\leq&space;u_k\leq&space;u_{max}&space;\end{align*}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\begin{align*}&space;&\text{minimize}\;&&space;(x_N&space;-&space;x_{r})^T&space;P&space;(x_N&space;-&space;x_{r})&&space;&plus;&space;\sum_{k=0}^{N-1}&space;(x_k-x_r)^T&space;Q&space;(x_k-x_r)&space;&plus;&space;(u_k&space;-&space;u_r)^T&space;R&space;(u_k&space;-&space;u_r)&space;\\&space;&\text{subject&space;to}\;&&space;x_{k&plus;1}&space;&=&space;Ax_k&plus;Bx_k&&space;\\&space;&&y_{min}&space;&\leq&space;Cx_k&plus;Du_k&space;\leq&space;y_{max}&space;\\&space;&&u_{min}&space;&\leq&space;u_k\leq&space;u_{max}&space;\end{align*}" title="\begin{align*} &\text{minimize}\;& (x_N - x_{r})^T P (x_N - x_{r})& + \sum_{k=0}^{N-1} (x_k-x_r)^T Q (x_k-x_r) + (u_k - u_r)^T R (u_k - u_r) \\ &\text{subject to}\;& x_{k+1} &= Ax_k+Bx_k& \\ &&y_{min} &\leq Cx_k+Du_k \leq y_{max} \\ &&u_{min} &\leq u_k\leq u_{max} \end{align*}](https://latex.codecogs.com/svg.image?$$\begin{align*}&\text{minimize}\;&(x_N-x_{r})^T&space;P(x_N-x_{r})&&plus;\sum_{k=0}^{N-1}(x_k-x_r)^T&space;Q(x_k-x_r)&plus;(u_k-u_r)^T&space;R(u_k-u_r)\\&\text{subject&space;to}\;&x_{k&plus;1}&=Ax_k&plus;Bu_k&\\&&y_{min}&\leq&space;Cx_k&plus;Du_k\leq&space;y_{max}\\&&u_{min}&\leq&space;u_k\leq&space;u_{max}\end{align*}$$)" /></a>

<!---
$$
\begin{align*} 
&\text{minimize}\;& (x_N - x_{r})^T P (x_N - x_{r})& + 
    \sum_{k=0}^{N-1} (x_k-x_r)^T Q (x_k-x_r) + (u_k - u_r)^T R (u_k - u_r) \\
&\text{subject to}\;&  x_{k+1} &= Ax_k+Bu_k& \\
&&y_{min} &\leq Cx_k+Du_k \leq y_{max} \\
&&u_{min} &\leq u_k\leq u_{max}
\end{align*}
$$
--->

## Getting Started

One can construct an object of the class ``peMPC`` in MATLAB by calling:

```matlab
mpc0 = peMPC(A,B,Q,R,P,{optional inputs});
mpc0.init;
```

where $A$, $B$ are system dynamics and $Q$, $R$, and $P$ are cost parameters in a linear MPC design setting, respectively. 

To generate the ```C-code``` using ```MATLAB```, run:

```matlab
mpc0.getMPTfunc;
mpc0.toC;
mpc0.compile_c;
```

After compiling the ```MATLAB``` function ```compile_c.m```, the generated ```C-code``` is located in the folder ``@peMPC/c_code``. Then one can use the MEX function ```peMPC_controller_mex``` for MPC iteration. This function of the ```MATLAB``` API takes the initial point $x_0$, the initial primal $(x^1, u^1)$, and dual $\lambda^1$ as input. Then the MEX function returns the control decision $u_0$ and also the shifted primal and dual variables $z$ and $\lambda$:

```matlab
% Input:
%   x0: The initial state 
%   max_iter: The maximum iteration
%   tol: The tolerance for the algorithm to terminate
%   x:  initial guess of primal variable
%   lam: initial guess of dual variable
% Output:
%   x: The shifted primal variable for warm-start
%   lam: The shifted dual variable for warm-start
%   u0: The control input computed by the peMPC controller
[x,lam,u0] = peMPC_controller_mex(x0,max_iter,tol,x,lam)
```

Similar to its ```MATLAB``` counterpart, the high-level ```C-code``` function is declared in
the high-level ```C-code``` API:
```c
/**
* @brief  get the MPC control u0 
* @param  *x0:         nx x 1 vector, the initial state 
* @param  max_iter:    the max number of iteration
* @param  tol:         if norm(xi-y) < tol, terminate the process
* @param  *xin:        (N*(nx+nu)+nx)x1 vector: the initial guess of primal variable y 
* @param  *lam_in:     (N*nx+nx)x1 vector: the initial guess of dual variable lam 
* @retval *xout:       (N*(nx+nu)+nx)x1 vector: the shifted primal variable for warm-start in the next sampling time
* @retval *lam_out:    (N*nx+nx)x1 vector: the shifted dual variable for warm-start in the next sampling time
* @retval *u0:         the control input  
*/
void pempc_get_control(
const double *x0, size_t max_iter, double tol, 
const double *xin, const double *lam_in, 
double *xout, double *lam_out, double *u0);
```

For a quick start, check the example script `main_cmp_osqp.m`. 

For further support, check help in MATLAB:
```matlab
help peMPC
```

## Tutorial example

Consider the following MPC design problem as follows:

```matlab
% define the problem ------
A = [0.7115,-0.4345; 0.4345, 0.8853];
B = [0.2173;0.0573];
Q = [10,0;0,10];
R = 1;
[~,P] = dlqr(A,B,Q,R);
umin = -5; umax = 5;
N = 3;
x0 = [10;0];

% use the ParExMPC interface ------
% call help peMPC to see available optional parameters.
mpc0 = peMPC(A,B,Q,R,P,'umin',umin,'umax',umax,'N',N);
mpc0 = mpc0.build;

% start of MPC simulation ------
maxiter = 5;
nsim = 100;
[nx,nu] = size(B);
% the tolerance in the MPC iteration
tol = 1e-4;
X = [];
U = [];
for k = 1:nsim
    % solve the first problem with a large maximum iteration
    if (k == 1)
        lam = zeros((N+1)*nx,1);
        z = zeros(N*(nx+nu) + nx ,1);
        [z,lam,u0] = peMPC_controller_mex(x0,100,tol,z,lam);
    else
        [z,lam,u0] = peMPC_controller_mex(x0,maxiter,tol,z,lam);
    end
    % simulate one step of the system dynamics
    x0 = A*x0+B*u0;
    X = [X,x0];
    U = [U,u0];
end
% plot control profiles
figure (1), hold on, stairs([1:100],X(1,:)), stairs([1:100],X(2,:))
figure (2), stairs([1:100],U)
```


## How to enable/disable parallel computing 

To enable the parallel evaluation use the attribute ``par_flag``:

```matlab
mpc0 = peMPC(A,B,Q,R,P,'par_flag', true, 'par_threshold', 20);
```
Here, the parallel evaluation is enforced by option `par_flag` equal to `true` and the value of MPC prediction horizon _N_ is larger than the value of `par_threshold`. 

**Note**, the default setting for parallel evaluation `par_flag` is `true` if MPC prediction horizon _N_ is larger or equal to 20. 

## Interface for MPT toolbox

The users who are familiar with the MPT toolbox can benefit from the functions implemented in MPT interface (```mpt_interface```). Consider the following MPC design problem as follows:

```matlab
% define the problem ------
A = [0.7115,-0.4345; 0.4345, 0.8853];
B = [0.2173;0.0573];
Q = [10,0;0,10];
R = 1;
umin = -5; umax = 5;
N = 3;
x0 = [10;0];

% define the problem in MPT toolbox ------
model = LTISystem('A',A,'B',B);
model.u.min = umin;
model.u.max = umax;
model.x.penalty = QuadFunction(Q);
model.u.penalty = QuadFunction(R);
model.x.with('terminalPenalty');
model.x.terminalPenalty = model.LQRPenalty;
N = 5;
mpt_ctrl = MPCController(model, N);
mpt_ectrl = mpt_ctrl.toExplicit;
```

Then one can build the ParExMPC controller directly by using the function ```mpt2parexmpc```---either translating from the model object ```LTISystem``` by typing:

```matlab
mpc_ctrl = mpt2parexmpc( model, 'N', N );
```

or from the model stored in the object ```MPCController``` (```ExplicitMPCController```) by typing:

```matlab
mpc_ctrl = mpt2parexmpc( mpt_ctrl );  % for non-explicit MPC controller
mpc_ctrl = mpt2parexmpc( mpt_ectrl ); % for explicit MPC controller
```

The optional ParExMPC options are still available by typing:
```matlab
mpc_ctrl = mpt2parexmpc( mpt_ctrl, 'N', N, 'cons_mul',0.5,'mptSolver','mpqp' ); % for LTISytem
mpc_ctrl = mpt2parexmpc( mpt_ctrl, 'cons_mul',0.5,'mptSolver','mpqp' ); % for MPCController
```

One can also directly use the tailored functions. For translating from the model object ```LTISystem``` by typing:

```matlab
mpc_ctrl = model_mpt2parexmpc( model, N );
```

and for object ```MPCController``` (```ExplicitMPCController```) by typing:

```matlab
mpc_ctrl = controller_mpt2parexmpc( mpt_ctrl );
```

Finally, one can build the ParExMPC controller by typing:

```matlab
mpc_ctrl = mpc_ctrl.build;
```

For more technical details run DEMO in:
```matlab
run_toy_example_using_mpt
```



## Embedded System DEMO

To implement the generated C-code on the embedded system, check our _Arduino Example_ located in the folder: ```examples/arduino_example```.
