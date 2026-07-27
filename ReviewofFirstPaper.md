SUBMISSION: 3199
TITLE: Modeling Zero-Day Attacks on Financial Critical Infrastructure Using Interval-Valued Semiring Attack-Defense Trees

----------------------- REVIEW 1 ---------------------
SUBMISSION: 3199
TITLE: Modeling Zero-Day Attacks on Financial Critical Infrastructure Using Interval-Valued Semiring Attack-Defense Trees

----------- Overall evaluation -----------
SCORE: 0 (borderline paper)
----- TEXT:
This paper proposes an interval-valued semiring framework for Attack-Defense Trees 
to model zero-day attacks on financial critical infrastructure. 
The theoretical contributions including distinguishing between resource-constrained and 
resource-unbounded attackers, preserving non-dominated attack 
options through Pareto interval sets, introducing Interval-Weighted AttackRank for prioritization, 
and supporting budget-constrained defense portfolio optimization. 
The mathematical foundation is rigorous.
Nevertheless, there is room for improvement in the empirical validation. The current numerical examples are based on illustrative data; 
the results would be more convincing if they were combined with real or calibrated threat intelligence. In addition, a quantitative 
comparison with existing scalar-based approaches is currently missing, and the practical method for obtaining interval bounds 
in operational settings also deserves further discussion.Overall, the proposed approach is innovative to a certain extent.
I suggest that the revision strengthen the experimental support and comparative analysis to enhance credibility.

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
----------------------- REVIEW 2 ---------------------
SUBMISSION: 3199
TITLE: Modeling Zero-Day Attacks on Financial Critical Infrastructure Using Interval-Valued Semiring Attack-Defense Trees
----------- Overall evaluation -----------
SCORE: -1 (weak reject)
----- TEXT:
Summary:
The paper proposes an interval-valued semiring attack-defense tree (ADT) for modeling zero-day attacks 
on financial critical infrastructure, which aims to address two issues: 
(a) parameter-uncertain zero-day attacks in ADT analysis, 
(b) modeling both resource-constrained and resource-unbounded adversaries.
The authors propose utilizing an interval  to model adversarial ability to better preserve uncertainty 
and risk at objective and sub-system levels.
Strength:
* The research question of an uncertainty-preserving ADT is well articulated and important for risk/attack analysis.
* The paper is well-written and easy to follow.

Weakness:
* While the ADT modeling is interesting and informative for post-hoc analysis, 
it does not seem to offer any insight for defenders of such a system: the authors offer only generic advices, e.g., 
"increasing the cost associated with low-cost credential-theft attacks and eliminating 
the unbounded financial-objective branch when sufficient defensive resources are available.
" (Sec. 5.4, p.15) HOW? Further, the intervals themselves are assigned manually with no clear scale or metric, 
and does not fully address the motivation for attribute uncertainty.
(Taking this point to its logical conclusion, even modeling the threat as a continuous distribution on R^+ calls into question the criteria.)
* The treatment of resource-constrained and resource-unbounded adversaries as two separate trees feels counterproductive: 
modeling different threats/attacks through different trees risks degrading the tree 
into a forest with all different (sub-)objectives all as separate trees. 
This is perhaps connected to the sensitivity analysis in Sec. 5.4 (p.15), 
in which root-level evaluation is dominated by one objective rather than all possible threats.
* The paper offer little to none experimental analysis of the proposed system, 
compared to other literature on ADTs (for an example, see: https://arxiv.org/pdf/2504.12748).

Comments:

* The motivation for the paper, a "financial critical infrastructure (FCI)", 
is hardly relevant other than a setting for the ransomware tree 
(Fig. 1). Perhaps a better framing is to specify how and why FCI is different 
from a "typical" setting for ADTs, e.g., objective-level threat are non-negligible, 
risk factor attracts more capable/complex adversaries, etc., and how the ADT is affected.



+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

----------------------- REVIEW 3 ---------------------
SUBMISSION: 3199
TITLE: Modeling Zero-Day Attacks on Financial Critical Infrastructure Using Interval-Valued Semiring Attack-Defense Trees
----------- Overall evaluation -----------
SCORE: -2 (reject)
----- TEXT:
This paper investigates how to model zero-day attacks in financial critical infrastructures. The proposed method is an interval-valued semiring for attack-defense trees, where the attacker’s effort are represented
by both bounded and unbounded cost intervals. More specifically, the paper identifies a genuine formal defect in quantitative attack-defense-tree analysis: scalar attributes fake precision under zero-day uncertainty, and merging overlapping cost intervals at OR gates yields intervals whose endpoints belong to different attack paths. Its fix, a Pareto interval-set semiring that preserves nondominated alternatives and adds unbounded [l, infinity) elements for budget-unconstrained adversaries, is a modest but real extension of Copae et al. [5] and Fila and Widel [6], and the demonstration that root-level summaries can conceal a still-feasible APT objective is practically useful.

Strengths:
+ The OR-gate incomparability argument, that merging [2,10] and [5,8] into [2,8] attaches bounds from different attack paths, 
is precise and convincing, and the set-of-nondominated-intervals construction is the right shape of solution; 
Proposition 1's semiring properties give order-independent, compositional evaluation, which matters for any tool implementation.

+ The bounded [l,u] versus unbounded [l, infinity) distinction gives formal content to the deterrence-versus-elimination 
decision defenders actually
face with opportunistic criminals versus APTs, and Definitions 9-10 extend it into a coherent budget-constrained portfolio dominance 
criterion rather than leaving it as narrative.


Weaknesses:

- The paper does not justify why and how the study is geared towards financial critical infrastructures.

- The paper makes questionable but fundamental (to the study) statement without due justification, 
especially: "In FCI protection, defenders concurrently confront resource-constrained attackers (e.g., opportunistic cybercriminals) 
operating under strict budgets and resource-unbounded attackers (e.g., state-sponsored APTs and ransomware syndicates) 
with virtually infinite operational ceilings capable of conducting attack actions with virtually unbounded costs."

- The execution undercuts the idea. The sole evaluation is a ten-node toy with self-declared illustrative numbers, 
no AND gate is ever exercised, there is no implementation, complexity analysis, or scalar-baseline comparison, 
and the running example contradicts itself about whether endpoint protection is cost-imposing or fully blocking (Sections 3.3, 4.1, 4.3, and 5.4 disagree).

- The zero-day and financial framing is cosmetic.

- Endpoint protection is introduced as "a preventive blocking control" (Section 3.3), 
formalized as cost-imposing with mu = 1 (Table 2, Section 4.1, Eq. 8), listed in Table 5 as simultaneously 
"Full-blocking control" and "Cost imposing," evaluated as {[70, infinity)} under deployment 
(Eq. 35), and then declared later in Section 5.4 to yield the empty set and act as "a branch-removal control"; 
Section 3.1 also labels the unbounded adversary "resource-bounded." 
These contradictions sit inside the paper's only worked analysis and must be reconciled, 
since the reader cannot currently determine which conclusion the model actually supports.

- All parameters are admitted to be illustrative, the example never exercises 
an AND gate although AND semantics are a claimed contribution, and there is no implementation, 
no analysis of nondominated-set growth or computational complexity, and no comparison demonstrating 
that the interval framework changes any decision a scalar Pareto semiring (Copae et al.) would reach. 
A realistic case study, for example a payment-switch or SWIFT-adjacent tree with conjunctive steps, 
plus a scalar-baseline decision comparison, is the needed experiment.

- Nothing in the formalism is specific to zero-days or finance, so the title and abstract overreach; 
the Interval-Weighted AttackRank borrows the name of Singh et al.'s network-centrality metric but is merely
an exploitability-times-1/(1+cost) product per leaf with no justification or validation, 
and its CVSS-inspired calibration mixes a CVSS 4.0 metric (Attack Requirements) with a cited 3.1 specification. 
Frequent grammar errors ("we threat attacker effort") reinforce that the paper needs a careful revision pass. 
Repositioning as a general uncertainty-aware ADT framework with one grounded domain instantiation would be more honest and more useful.







