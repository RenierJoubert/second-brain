
### What extra terms are in the PDE?

They only change the time ODE. The eigenfunctions stay the same.

| PDE | Time ODE | $T_n(t)$ |
|---|---|---|
| Plain: $u_{tt}=c^2u_{xx}$ | $T''+c^2\mu_n^2T=0$ | $A\cos c\mu_nt+B\sin c\mu_nt$ |
| Stiffness: $u_{tt}=c^2u_{xx}-\gamma u$ | $T''+(c^2\mu_n^2+\gamma)T=0$ | $A\cos\omega_nt+B\sin\omega_nt$, $\;\omega_n=\sqrt{c^2\mu_n^2+\gamma}$ |
| Damping: $u_{tt}+2\gamma u_t=c^2u_{xx}$ | $T''+2\gamma T'+c^2\mu_n^2T=0$ | $e^{-\gamma t}(A\cos\nu_nt+B\sin\nu_nt)$, $\;\nu_n=\sqrt{c^2\mu_n^2-\gamma^2}$ |
| Source: $\dots+S(x,t)$ | same left side $=S_n(t)$ | the above, plus a particular solution (for $e^{-2t}$, try $Ce^{-2t}$) |

### Can you read off the coefficients, or do you integrate?

If $f$, $g$ and $S$ are already made of your eigenfunctions, match terms. Only the modes that appear are nonzero, so you might solve just two ODEs. If something isn't on your list of eigenfunctions, integrate to get its coefficients. Exam questions are usually built so that you can match.


# The process

1. If you dont have homogenous B.C yet, make $u = w + v$ and find a $w = A(t)x + B(t)$ that takes care of the inhomogenous B.C's so $v$ is homogenous
2. Use separation of variables to find the eigen function and value for $X$

## Possible Eigen functions / values

| BCs on $X$                       | Physical setup                         | $\mu_n$                | $X_n$                           | $n$           |
| -------------------------------- | -------------------------------------- | ---------------------- | ------------------------------- | ------------- |
| $X(0) = X(L) = 0$                | both ends in ice (Dirichlet)           | $\frac{n\pi}{L}$       | $\sin\mu_nx$                    | $1, 2, \dots$ |
| $X'(0) = X'(L) = 0$              | both ends insulated (Neumann)          | $\frac{n\pi}{L}$       | $1$ and $\cos\mu_nx$            | $0, 1, \dots$ |
| $X(-L) = X(L)$, $X'(-L) = X'(L)$ | thin ring (periodic)                   | $\frac{n\pi}{L}$       | $1$, $\cos\mu_nx$, $\sin\mu_nx$ | $0, 1, \dots$ |
| $X(0) = 0$, $X'(L) = 0$          | ice at $0$, insulated at $L$ (mixed A) | $\frac{(2n-1)\pi}{2L}$ | $\sin\mu_nx$                    | $1, 2, \dots$ |
| $X'(0) = 0$, $X(L) = 0$          | insulated at $0$, ice at $L$ (mixed B) | $\frac{(2n-1)\pi}{2L}$ | $\cos\mu_nx$                    | $1, 2, \dots$ |

3. Write $u = \sum T_{n}(t)X_{n}(x)$ where $X_{n}$ is your eigenfunction, then get $u_{tt}, u_{x x}$ and the source $S(x, t)=\sum S_{n}(t)X_{n}(x)$ if applicable, and write them all under one sum and use linear independence to get an ODE in $T_{n}$. Now look at the source and initial conditions to see if there are any functions you need to satisfy, if you can coefficient match which would be ideal, look for the $n$ (modes) that you need to get those functions. Once you have those modes, write a table with what all your auxilliary functions need for values, ie $S_{n} = e^{-2t}$ or $T_{1}(0)=1$ etc. 
4. Put the $n$ for each mode into $\mu_{n}$ and solve the ODE in $T_{n}$ for every mode, if there is a source then one of the $T_{n}$ will need a complementary and particular solution. 
5. Pair the $u = \sum T_{n}(t)X_{n}(x)$ for every non-zero $T_{n}$ (should only be a few) to get something like $u = T_{3}(t)\sin\left( \frac{5x}{2} \right)+T_{2}(t)\sin\left( \frac{3x}{2} \right)$ etc after you solve for the coefficients $A, B$ and or maybe $C$ in each $T_{n}$ using the initial conditions

Note that $f=u(x, 0)$ and $g = u_{t}(x, 0)$ (position and velocity).

