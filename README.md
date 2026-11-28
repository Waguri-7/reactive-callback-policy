# Reactive Callbacks Should Re-Check Policy

Event-driven automation is powerful, but a callback should not blindly trust the event that triggered it.

In Allowance Guardian, a Reactive Contract watches ERC20 Approval events and requests a revoke callback when an approval looks dangerous. The important design choice is that the destination vault does not revoke just because the callback arrived. It re-checks live policy first: current allowance, trusted-spender status, and the safe limit.

That second check matters for three reasons.

First, state can change between the origin event and the callback. An approval that looked dangerous in the event may already be reduced, replaced, or made safe by the time the callback lands.

Second, policy can change. A spender may become trusted, or a safe limit may move. The destination contract should enforce the policy that is true at execution time, not only the policy that was true when the event fired.

Third, callback authentication is not the same as business-logic authorization. Proving that a callback came through the right proxy and sender is necessary, but the vault still needs to decide whether the requested action is valid now.

The proven loop is simple: a MAX approval was created, the Reactive Contract emitted its revoke request, the callback reached the vault, the vault re-checked policy, revoked the approval, and the final allowance returned to 0.

The lesson generalizes beyond approvals. Reactive systems should treat events as signals, not commands. The destination contract remains the final authority.

Links:
- Allowance Guardian: https://github.com/Waguri-7/allowance-guardian
- DoraHacks Build: https://dorahacks.io/build/52203
