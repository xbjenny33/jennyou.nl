---
title: "How Much Evidence Is Enough to Decide?"
date: 2026-12-31
lastmod: 2026-12-31
description: "The problem is not how much uncertainty remains, but whether reducing it further is worth the cost."
draft: false
---

## 01 Reality Is Imperfect

We often consider ourselves quite good at solving problems. Calculating, modelling, simulating, tuning, and optimising are familiar activities. But if the problem itself is incompletely understood, excellence in solving a formalised version of it may not translate into a good decision.

In Friedrich Hayek’s 1945 essay *The Use of Knowledge in Society*, he argues that knowledge in society is not concentrated in the hands of any single government, institution, or individual, but is dispersed across many people, each holding fragments of local knowledge. If this remains true in the age of artificial intelligence, no model or decision-maker can be assumed to possess the complete picture.

In this case, many real-world problems are not about finding an optimal solution using a complete body of information, but about allocating scarce resources among competing uses under incomplete information, uncertainty, and time pressure.

The challenge we face is not merely how to solve a problem, but how to make decisions before we fully understand it. Evidence can reduce uncertainty, but acquiring evidence consumes time, attention, money, and organisational capacity that could have been used elsewhere.

## 02 The Cost of Certainty

Decision-makers commonly treat greater confidence as better preparation for action. If information were free and instantaneous, waiting for more of it would rarely be harmful. In reality, evidence acquisition has direct costs and opportunity costs: delay, foregone alternatives, and the risk that the decision window closes while analysis continues.

Collecting more evidence should therefore not be treated as a neutral stage that precedes the decision. It is itself a decision, and it must compete with other uses of the same resources.

## 03 A Minimal Decision Model

Let \(\theta\) denote an unknown state of the world, \(A\) the feasible set of actions, and \(I\) the evidence currently available. For a given action \(a\), let \(U(a, \theta)\) denote its payoff when the state is \(\theta\). Given evidence \(I\), a decision-maker who maximises expected payoff chooses

\[a^*(I)=\arg\max_a E[U(a,\theta)\mid I]\]

New evidence matters only insofar as it can change the chosen action or improve the expected outcome enough to justify its cost. Evidence that leaves every relevant decision unchanged may reduce uncertainty, but it creates no decision value.

## 04 From Uncertainty to Value: VOI + MRAP

VOI, the value of information, asks how much better a decision becomes when additional evidence \(X\) is obtained before acting. Schematically,

\[\mathrm{VOI}(X)=E_{X\mid I}\left[\max_a E[U(a,\theta)\mid I,X]\right]-\max_a E[U(a,\theta)\mid I]\]

The first term is the expected value of deciding after seeing \(X\); the second is the value of deciding with current evidence \(I\). Their difference is the gross decision value of \(X\), before subtracting the cost of acquiring it.

MRAP asks a complementary question: given scarce resources, which use of the next unit of resource creates the greatest net marginal value? If \(j\) indexes competing uses and \(\mathrm{NMV}_j\) denotes the net marginal value of use \(j\), resources should flow toward

\[j^*=\arg\max_j \{\text{expected net marginal value of use } j\}\]

> The unifying point of VOI + MRAP: acquiring evidence is not preparation that occurs before resource allocation; it is itself a resource allocation. VOI measures the decision value created by spending resources on learning, while MRAP asks whether that value exceeds the best alternative use of the same resources.

## 05 The Node: MB = MC

If evidence acquisition is considered in isolation, the familiar marginal principle provides a natural stopping point. Let \(\mathrm{MB}_E\) be the marginal benefit of further evidence and \(\mathrm{MC}_E\) its direct marginal cost. As long as \(\mathrm{MB}_E > \mathrm{MC}_E\), another unit of evidence has positive net marginal value; at an interior optimum one may write \(\mathrm{MB}_E = \mathrm{MC}_E\).

\[\mathrm{MB}_E > \mathrm{MC}_E \to \text{continue}; \quad \mathrm{MB}_E = \mathrm{MC}_E \to \text{standalone marginal stopping point}\]

That condition is not sufficient for optimal allocation under scarce resources. Further research may still have positive net value while being dominated by another use of the same resource. If another hour of research is worth 10 units but immediate action elsewhere is worth 30 units, research is not worthless; it is simply no longer the best allocation.

Define the net marginal value of evidence as \(\mathrm{NMV}_E = \mathrm{MVOI}_E - \mathrm{MC}_E\), and that of each alternative activity \(i\) as \(\mathrm{NMV}_i\).

\[\text{Continue evidence acquisition while: } \mathrm{NMV}_E > \max_i \mathrm{NMV}_i\]

## 06 When Is Evidence Enough?

The title can now be answered directly. Evidence is not ‘enough’ because uncertainty has disappeared or because a conventional confidence level has been reached. It is enough when further evidence is no longer the best marginal use of resources.

> Evidence is enough when the next unit of resource is more valuable elsewhere than in acquiring further evidence.

\[\text{Stop when: } \mathrm{NMV}_E < \max_i \mathrm{NMV}_i\]

Direct incremental costs are included in each net marginal value; the opportunity cost of acquiring evidence is represented by comparison with the best alternative. Equality, \(\mathrm{NMV}_E = \max_i \mathrm{NMV}_i\), marks indifference at the margin rather than a universal confidence threshold.

## 07 Why This Criterion Is More General Than a Fixed Confidence Threshold

A universal threshold such as 70%, 80%, or 95% confidence cannot determine evidence sufficiency across problems. The same posterior confidence can justify action in a low-stakes, reversible decision and continued inquiry in a high-stakes, irreversible one. Conversely, different confidence levels can support the same stopping decision when costs and alternatives differ.

This is why residual uncertainty is not, by itself, a reason to keep researching. A system may remain uncertain in an absolute sense while additional evidence has low marginal decision value because it is unlikely to change the action, arrives too late, or costs more than the improvement it can produce.

## 08 The Boundary Is Not a Constant

The principle above defines a general condition without claiming a universal numerical threshold. This is a feature, not a defect: the boundary depends on stakes, loss asymmetry, reversibility, information cost, delay cost, feedback quality, and the value of alternative opportunities.

High error costs and low reversibility generally increase the value of avoiding a wrong choice and can justify more evidence. High information-acquisition costs or high delay costs move the stopping point earlier. When action is cheap, reversible, and produces rapid feedback, acting and learning may dominate continued passive research. When mistakes are largely irreversible and catastrophic, the marginal value of evidence may remain high over a much wider range.

Conceptually, the optimal evidence boundary may be represented as \(E^*=f(S,L,R,C_I,C_D,F,O,\ldots)\), where \(S\) denotes stakes, \(L\) the loss from error, \(R\) reversibility, \(C_I\) information cost, \(C_D\) delay cost, \(F\) the quality of feedback generated by action, and \(O\) the marginal value of alternative opportunities. This notation does not assert a universal functional form. It emphasizes that ‘how much evidence’ is a property of the system and its alternatives, not a context-free confidence percentage.

\[E^*=f(S,L,R,C_I,C_D,F,O,\ldots)\]

## 09 Action Is an Evidence-Generating Mechanism

The framework yields a further implication. A common picture of decision-making is Learn → Decide → Act. In many sequential problems, however, action itself generates evidence, making Act → Observe → Update → Act the more accurate structure.

A small, reversible action may create immediate payoff while also revealing the state of the system and improving later choices. Continued passive research and early action are therefore not simply ‘information’ versus ‘no information’; they are competing strategies for acquiring information and allocating resources.

Sometimes the fastest route to enough evidence is therefore to act: specifically, to choose an action whose downside is bounded, whose reversibility is high, and whose feedback is informative.

This marginal framework provides a local decision criterion. In sequential problems involving complementary information, path dependence, or changing system states, a globally optimal strategy may require dynamic optimisation.

## 10 Afterword

Inspired by the film *Pressure*, September 15, 2026.

A tribute to Dwight D. Eisenhower — to his independent judgment in the face of incomplete and asymmetric information, overwhelming noise, conflicting opinions, and immense pressure; and to his courage to go against the prevailing opinion and take responsibility for a decision whose outcome could not yet be known.

## References

Hayek, F. A. (1945). The Use of Knowledge in Society. *The American Economic Review*, *35*(4), 519–530. [https://www.jstor.org/stable/1809376](https://www.jstor.org/stable/1809376).

Howard, R. A. (1966). Information Value Theory. *IEEE Transactions on Systems Science and Cybernetics*, *2*(1), 22–26. [https://doi.org/10.1109/TSSC.1966.300074](https://doi.org/10.1109/TSSC.1966.300074).

Raiffa, H., & Schlaifer, R. (1961). *Applied Statistical Decision Theory*. Boston: Division of Research, Graduate School of Business Administration, Harvard University.
