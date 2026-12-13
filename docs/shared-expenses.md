# Shared expenses proposal

Track how much each participant owes for a shared purchase without counting reimbursements as a second purchase. This is a proposal for Treasury Kernel. It does not add a new ledger or change the database.

## First scenario

A pays 30.00 for a purchase split equally between A and B. B owes A 15.00. A repayment of 5.00 reduces that balance to 10.00. A final payment of 10.00 settles it. The original expense still totals 30.00.

## Acceptance checks

- Use the ledger’s existing money representation. Allocations must sum exactly to the purchase in its currency. For an uneven split, assign any remainder deterministically and show it before confirmation.
- Record repayments against the shared expense. Keep a visible audit trail when a participant corrects or reverses a settlement.
- Verify that retries never duplicate an expense or payment. Test partial repayments, invalid shares and rounding with synthetic participants.
- Keep this feature separate from paper trading. No transfer of funds or external account connection is required.

See [the ledger service](../Sources/TreasuryKernel/Services/LedgerService.swift) and [ledger tests](../Tests/TreasuryKernelTests/LedgerTests.swift).
