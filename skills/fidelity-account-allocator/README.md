# fidelity-account-allocator

## Goal

Help a user decide where each incremental investing dollar should go across common account types such as employer retirement plans, Backdoor Roth IRA, HSA, cash reserve, and Fidelity taxable brokerage.

## Inputs

- age
- target retirement horizon
- employer match details
- current emergency fund status
- HSA eligibility
- annual savings capacity
- current contribution progress
- whether Backdoor Roth is being used

## Output

A priority order for contributions, plus a concise explanation of why each account comes earlier or later.

## Design principles

- prioritize tax-advantaged accounts when appropriate
- never ignore employer match
- preserve liquidity needs before forcing all dollars into investments
- prefer a simple contribution order over excessive optimization
