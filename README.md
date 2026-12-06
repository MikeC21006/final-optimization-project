# Banking Fraud Detection Optimization Project

## Project Overview

This project explores how optimization techniques can help a banking organization balance fraud prevention with customer experience.

The project uses a synthetic dataset of 100 banking fraud scenarios to evaluate different fraud detection sensitivity and manual review capacity settings.

The two main objectives are:

- Minimize estimated fraud-related and manual review losses.
- Maximize legitimate transaction approval rates.

The project was developed in two phases. Phase 1 focuses on Pareto optimization, while Phase 2 develops a constraint-aware decision agent to recommend strategies based on business priorities.

## Phase 1: Pareto Optimization

Phase 1 involved creating and analyzing a synthetic banking fraud dataset containing 100 scenarios.

The dataset includes:
- Fraud detection sensitivity
- Manual review capacity
- Effective fraud detection rate
- False positive rate
- Legitimate transaction approval rate
- Estimated residual fraud loss
- Estimated manual review cost
- Estimated total loss

### Phase 1 Results

- Total scenarios evaluated: 100
- Pareto-efficient scenarios: 10
- Dominated scenarios: 90

The Pareto analysis demonstrated the tradeoff between reducing estimated fraud losses and maintaining legitimate transaction approvals.

## Phase 2: Constraint-Aware Decision Agent

Phase 2 expanded the project by creating a DecisionAgent class that evaluates feasible solutions and selects recommendations based on business priorities.

### Business Constraints

Four hypothetical business constraints were applied:

1. Estimated total loss cannot exceed $150,000.
2. Legitimate transaction approval must remain at or above 95%.
3. False positive rate cannot exceed 5%.
4. Manual review capacity cannot exceed 1%.

After applying these constraints:

- Original Pareto solutions: 10
- Feasible solutions: 7
- Infeasible solutions: 3

### Decision Agent Features

The Decision Agent supports four strategies:

- Loss Priority: Selects the solution with the lowest estimated total loss.
- Approval Priority: Selects the solution with the highest legitimate transaction approval rate.
- Balanced: Considers both objectives using normalized scores.
- Equity: Selects the solution with the closest normalized objective scores.

The agent also provides explanations, tests different business scenarios, generates executive summaries, and performs what-if analysis.

### Scenario Testing Results

Three business scenarios were evaluated:

| Scenario | Estimated Total Loss | Approval Rate |
|---|---:|---:|
| Increased Fraud Risk | $24,249.60 | 95.35% |
| Customer Experience Focus | $141,467.40 | 98.46% |
| Normal Operations | $63,322.20 | 96.39% |

The results demonstrate how recommendations change depending on whether the business prioritizes fraud reduction, customer experience, or a balance between both objectives.

## Final Recommendation

The project recommends the Balanced strategy for the hypothetical JPMorgan Chase business scenario.

Recommended settings:

- Fraud Detection Sensitivity: 0.827
- Manual Review Capacity: 0.50%
- Estimated Total Loss: $63,322.20
- Legitimate Transaction Approval: 96.39%

This strategy provides a middle ground between reducing estimated fraud losses and maintaining a high legitimate transaction approval rate. It also satisfies all four hypothetical business constraints.