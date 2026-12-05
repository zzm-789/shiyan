#shiyan
## Algorithm

```math
\begin{aligned}
&\textbf{Input:}\ \eta>0,\ d>0,\ \beta>0,\ \lambda\geq 0\\
&\textbf{Initialize:}\ \theta_0,\ v_0\leftarrow 0,\ a_0\leftarrow 0,
\ \alpha_\beta\leftarrow e^{-d\beta}\\
&\textbf{for }t=1\textbf{ to }T\textbf{ do}\\
&\quad g_t\leftarrow\nabla_\theta L(\theta_{t-1})\\
&\quad u_t\leftarrow-g_t\\
&\quad \theta_{t-1}\leftarrow(1-\eta\lambda)\theta_{t-1}
\quad\text{(decoupled weight decay)}\\
&\quad A_t\leftarrow v_{t-1}-u_t\\
&\quad B_t\leftarrow a_{t-1}+dA_t\\
&\quad \alpha_\theta\leftarrow e^{-d\eta}\\
&\quad \theta_t\leftarrow\theta_{t-1}+\eta u_t
+\frac{1-\alpha_\theta}{d}A_t
+\frac{1-(1+d\eta)\alpha_\theta}{d^2}B_t\\
&\quad v_t\leftarrow u_t+\alpha_\beta(A_t+\beta B_t)\\
&\quad a_t\leftarrow\alpha_\beta(a_{t-1}-d\beta B_t)\\
&\textbf{end for}
\end{aligned}
```
