---
title: "Non-Ergodicity and the Finitude of Time"
date: 2026-12-31T13:47:00+01:00
lastmod: 2026-12-31T13:47:00+01:00
description: "How do we explore an uncertain world when our time is finite and our choices can be irreversible?"
draft: false
---

Human decision making contains a structural difficulty that cannot be removed: much of the information needed to make a good decision becomes available only after we have already acted. We must choose before we fully understand ourselves, the environment, or the consequences of our choices.

Life is not a laboratory where experiments can be repeated indefinitely. Time, health, capital, and relationships are consumed by the experiment itself. Every attempt alters the conditions under which the next attempt will be made.

## 01 The Basic Object: A Finite-Horizon Stochastic Dynamical System

Let \(t=0,1,\dots,T\). Let \(S_t\) denote the agent’s state, let \(a_t\in A(S_t)\) denote an action, let \(\theta\) denote unknown parameters of the person and environment, let \(B_t(\theta)\) denote the current belief distribution, and let \(\varepsilon_t\) denote unanticipated shocks.

\[R_t = r(S_t, a_t, \theta) + \varepsilon_t\]

\[S_{t+1} = F(S_t, a_t, \theta, \varepsilon_t)\]

The first equation generates an outcome; the second emphasizes that action changes the future agent. Human life is not repeated sampling from a fixed distribution: sampling changes the sampler.

\[B_{t+1}(\theta) \propto P(R_t, S_{t+1} \mid S_t, a_t, \theta) \cdot B_t(\theta)\]

This is the normative Bayesian structure Prior \(\to\) Evidence \(\to\) Posterior.

## 02 Why Independent Attempts Reduce the Dominance of Luck

If \(X_1,\dots,X_N\) are i.i.d., \(E|X_i|<\infty\), and \(E[X_i]=\mu\), then:

\[\bar X_N = \frac1N\sum_{i=1}^N X_i \to \mu \text{ as } N\to\infty\]

This does not say that more attempts produce better outcomes. It says that under stable conditions, repeated independent attempts make the sample average less dominated by idiosyncratic luck.

\[N_{\mathrm{eff}} \approx N / [1 + 2\sum_{k\ge1}\rho(k)]\]

This familiar time-series approximation is used here as an analogy: highly correlated repetitions contain less independent information than their raw count suggests.

## 03 Time Averages, Ensemble Averages, and Ergodicity

\[\bar f_T = \frac1T\int_0^T f(X_t)\,dt\]

\[\langle f\rangle_\mu = \int_\Omega f(x)\,d\mu(x)\]

If the system is ergodic, the long-run time average equals the ensemble average for almost every trajectory:

\[\lim_{T\to\infty} \bar f_T = \langle f\rangle_\mu \quad \text{a.s.}\]

If it is not, what happens to one person over time need not resemble the average across many possible people or parallel lives.

## 04 Whether It Converges Is Different from How Fast

Ergodicity is an asymptotic property. A finite life also needs a convergence rate: mixing time describes how long dependence on the initial condition remains material. Schematically,

\[d(P^t(x,\cdot), \pi) \le C\rho^t, \quad 0<\rho<1\]

A mathematically ergodic system can still be practically non-ergodic over the horizon available to a person. Sampling frequency is a separate issue. Nyquist–Shannon requires \(f_s>2f_{\mathrm{max}}\), or \(\Delta t<1/(2f_{\mathrm{max}})\), to avoid aliasing. Sampling asks how often we observe; ergodicity asks whether long-run time statistics represent the ensemble; mixing asks how long stabilization takes.

## 05 Breadth of Exploration and Effective Operating Time

The number of attempts \(N\) and the duration \(T\) are not interchangeable. Breadth explores distinct hypotheses; duration allows delayed effects, learning curves, and compounding to appear. Effective operating time can be written as

\[T_{\mathrm{eff}} = \int_0^{T_{\mathrm{life}}} a(t)\,dt, \quad 0\le a(t)\le1\]

where \(a(t)\) is the fraction of time, attention, and health actually available for deliberate action. Calendar time therefore overstates the horizon over which exploration can operate.

## 06 Why We Must Act While Learning What Is Worth Doing

In a multi-armed bandit, each action produces reward and information about an unknown payoff distribution. A policy \(\pi\) maps history into action. Two familiar objectives are

\[\max E\left[\sum_{t=1}^T R_t\right]\]

\[\mathrm{Regret}(T) = T\mu^* - E\left[\sum_{t=1}^T R_t\right]\]

Exploration sacrifices some current reward to gain information; exploitation uses current evidence.

\[\mathrm{UCB}_i(t) = \hat\mu_i(t) + c\sqrt{\ln t / N_i(t)}\]

UCB illustrates the structure: a choice can be attractive both because its estimated payoff is high and because its uncertainty leaves room for upside. The exploration–exploitation dilemma is unavoidable when the horizon is finite: information is valuable only if enough time remains to use it, while exploitation without information can lock in an inferior path.

## 07 Action Can Purchase Knowledge

\[Q_t(a) \approx V_{\mathrm{payoff}} + \lambda_t V_{\mathrm{info}} + \kappa_t V_{\mathrm{learning}} + \gamma_t V_{\mathrm{option}} - \rho_t V_{\mathrm{ruin}}\] 

Immediate payoff is only one component. Information value reduces uncertainty; learning value changes the agent; option value preserves future choices; ruin risk can destroy them.

\[\mathrm{IG}_t(a) = E[D_{\mathrm{KL}}(B_{t+1} \parallel B_t) \mid a_t=a]\]

Information gain measures belief change. Value of Information (VOI) is different: it is the expected improvement in future decisions because of that change. An experiment can reduce uncertainty about an irrelevant parameter and still have little decision value. Conversely, a coarse signal that separates two consequential paths can be extremely valuable.

## 08 The Agent Has No Fixed \(\mu\)

\[X_t = \mu_t + \varepsilon_t\]

\[\mu_{t+1} = \mu_t + L(S_t, a_t, \mathrm{feedback}_t)\]

An action both measures the present \(\mu_t\) and may alter future \(\mu_{t+1}\). A coin does not learn from ten tosses; a person may become a different decision maker because of ten attempts. Skills, preferences, identity, reputation, and constraints are state variables, not fixed parameters. This endogeneity is one reason life cannot be treated as repeated sampling from a fixed distribution: sampling changes the sampler.

## 09 Mediocristan, Extremistan, and When Averages Mislead

Taleb’s distinction between Mediocristan and Extremistan separates domains in which individual observations are bounded and averages stabilize quickly from domains in which rare events dominate and the sample mean can remain fragile for a long time. More important are absorbing states: ruin, severe injury, irreversible reputational damage, or loss of the ability to continue. Once absorbed, later averages are irrelevant because the process has stopped.

## 10 Non-Ergodicity, Multiplicative Processes, and Ruin

When losses change the capital available for future rounds, or when an absorbing exit state exists, ensemble averages can look attractive while the typical trajectory fails. If each attempt carries an independent ruin probability \(p\), then

\[P(\text{ruin by }n) = 1 - (1-p)^n\]

\[P_\pi(\tau_{\mathrm{ruin}}\le T) \le \delta\]

Repeated experimentation is safest when failure does not destroy the ability to continue experimenting. Position size, reversibility, and downside protection therefore belong inside the exploration policy, not outside it.

## 11 A Unified Finite-Life Optimization Problem

\[\pi^* = \arg\max_\pi E_\pi\left[\sum_{t=0}^{T-1} \beta^t u(S_t, a_t, R_t) + \beta^T U(S_T)\right]\]

The objective should allow payoff, information, learning, and option value while respecting a ruin constraint. A useful reduced-form exploration intensity is

\[\alpha_t = f(H_t, U_t, C_t, \mathrm{Rev}_t, \Delta E_t)\]

\(H_t\) is remaining horizon, \(U_t\) uncertainty, \(C_t\) trial cost, \(\mathrm{Rev}_t\) reversibility, and \(\Delta E_t\) environmental change. Exploration should generally fall as the remaining horizon shrinks, trial cost rises, or reversibility falls; it should rise when uncertainty is decision-relevant and the environment is changing.

## 12 Afterword

The difficulty of life is not merely that time is finite. It is that the order of action and knowledge is reversed: we must act in order to learn, but action consumes the time in which learning could be used. Much of the knowledge we need is generated by action. Waiting for certainty therefore sacrifices information, while blind experimentation wastes scarce resources and can expose us to irreversible loss.

The law of large numbers explains why independent evidence can suppress idiosyncratic noise. Ergodic theory warns that ensemble averages need not describe an individual trajectory. Mixing and convergence remind us that asymptotic truths may be invisible within a finite life. Bandit theory gives exploration an opportunity cost. Bayesian learning and VOI show that information is valuable insofar as it improves future action. Extremistan and ruin show that some risks cannot be averaged away by trying more often. Dynamic learning shows that action does not merely reveal who we are; it changes who we can become.

**High-quality life exploration is not about maximizing the number of attempts, but about generating valuable and diverse evidence, developing capabilities, and expanding future opportunities, while limiting the risk of ruin and allowing sufficient time for compounding.**

The mature principle is therefore neither “try everything forever” nor “find the one path as early as possible.” It is to create high-quality evidence under bounded downside, compound when evidence becomes strong, reopen exploration when the world or the self changes, and preserve the ability to participate in the next round. We do not first discover the road and then begin life. Part of the road becomes visible only by walking it, and walking changes the person who is doing the seeing.

## References

[1] Robbins, H. (1952). Some Aspects of the Sequential Design of Experiments. *Bulletin of the American Mathematical Society*, 58(5), 527–535.

[2] Gittins, J. C. (1979). Bandit Processes and Dynamic Allocation Indices. *Journal of the Royal Statistical Society: Series B*, 41(2), 148–164.

[3] Sutton, R. S., & Barto, A. G. (2018). *Reinforcement Learning: An Introduction* (2nd ed.). MIT Press.

[4] Bernardo, J. M., & Smith, A. F. M. (1994). *Bayesian Theory*. Wiley.

[5] Birkhoff, G. D. (1931). Proof of the Ergodic Theorem. *Proceedings of the National Academy of Sciences*, 17(12), 656–660.

[6] Peters, O. (2019). The Ergodicity Problem in Economics. *Nature Physics*, 15, 1216–1221.

[7] Cover, T. M., & Thomas, J. A. (2006). *Elements of Information Theory* (2nd ed.). Wiley.

[8] Bellman, R. (1957). *Dynamic Programming*. Princeton University Press.

[9] Shannon, C. E. (1949). Communication in the Presence of Noise. *Proceedings of the IRE*, 37(1), 10–21.

[10] Taleb, N. N. (2007). *The Black Swan*; (2012). *Antifragile*; (2018). *Skin in the Game*.

[11] Page, S. E. (2018). *The Model Thinker*. Basic Books.
