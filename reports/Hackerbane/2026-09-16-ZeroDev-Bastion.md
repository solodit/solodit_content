**Auditors**

[Hackerbane](https://hackerbane.com)

Source report: https://hackerbane.com/reports/hackerbane-HACK-AR-2026-zerodev-bastion.html

Published: 2026-09-16. Security audit report for ZeroDev Bastion EIP-7702 Session Wallet.

# Findings

## High Risk

### HIGH-01 / B01: checkSig permissionless replay refills allowance

bastion/src/BastionFactory.sol · checkSig

Picture Alice as the owner. She signs an Approval for 100 MOCK tokens and names Bob as the 20-byte operator. The factory recovers Alice, derives a session address from the same signature, stores Bob as the operator, and writes `allowance[Alice][session][MOCK] = 100`. Alice has also done a normal ERC-20 `approve(factory, 5000)`, the way the official test does it. Bob spends 10. The mapping should now be 90, and should stay 90.

`checkSig` has no caller gate and no memory that a digest was used. On every valid recover it assigns the signed amount again. Anyone who saw the Approval blob (mempool, logs, a helper who submitted the first call) can call `checkSig` with the same `(v, r, s)`. The row goes back to 100. Bob spends again. Repeat until the 5000 ERC-20 approve is gone.

The control is the same setup without a second `checkSig`. Spend stops at 100. The next 1-token pull reverts. Owner 9900, session 100, mapping 0. So the extra 4900 is the replay, not `consume` by itself.

**Why that is bad**


The product promise is one signed number. Alice thought she granted 100. The leftover 4900 on the token contract was slack, not a second grant. Replay turns that slack into a working spend path for the current operator.

**Why not Critical**


Spend still needs the current 20-byte operator (or owner / EntryPoint / the session calling itself). The 5000 slack is the official test setup, not free permissionless theft by a stranger who is not Bob.

**Recommended patch**


`require(allowance == 0)` is not enough. After a full consume the row is 0 and replay still works. Mark the EIP-712 digest used on first success. Use Solady `ECDSA.recover` so a high- `s` signature cannot be flipped into a second session. A mutated Approval is a different digest; that is HIGH-02, and it needs its own guard in the same change set.

```
error AlreadyUsed();
mapping(bytes32 digest => bool used) public usedDigest;

// inside checkSig, after recover:
require(!usedDigest[digest], AlreadyUsed());
usedDigest[digest] = true;
```

### HIGH-02 / B02: same (v,r,s) plus mutated Approval overwrites operator

bastion/src/Bastion.sol · initialize · BastionFactory.consume

The session address is a function of `(chainId, implementation, nonce=0, v, r, s)`. It does not depend on the Approval struct. A new struct under the old signature numbers still lands on the same session.

`initialize` has no once-flag. The factory is the only caller, but `checkSig` is open, so that is not a gate. A stranger reuses Alice’s published `(v, r, s)` with a new Approval: new salt, operator = attacker. Recovering the new digest yields some other address, not one the attacker picks. `initialize` overwrites the operator slot. The factory row `allowance[Alice][session][token]` is not deleted.

The new operator then calls `executeWithAllowance` with `_amount = 0` and a two-call batch: `factory.consume(Alice, token, leftover)`, then `token.transfer(attacker, leftover)`. `consume` keys the row by the `owner` argument, not by `bastion.owner()`. The leftover mapping still belongs to Alice.

On a leftover-100 row, Alice goes 10000 to 9900 and the attacker receives 100. After a 10-token seed pull, Alice goes 9990 to 9900 and the attacker receives 90. The 10 tokens already sitting on the session are not this ticket. The incumbent operator could already send those.

**Why that is bad**


Alice’s unused factory budget is still a live `transferFrom` against her wallet. Changing the operator on the session should not keep that budget pointed at her.

**Why not Critical**


Same bar as HIGH-01: leftover `approve(factory)` and a 20-byte operator path. Loss stays at or under the leftover mapping (100, or 90 after a seed), not the 5000 slack. The new storage owner is a random recover, not an attacker-chosen key.

**Recommended patch**


Make `initialize` one-shot. Same owner and operator may return without writing. A different config reverts. And stop `consume` from taking an `_owner` that is not `Bastion(msg.sender).owner()`.

```
error AlreadyInitialized();

function initialize(address _owner, bytes calldata _operator) external {
require(msg.sender == address(FACTORY), OnlyFactory());
require(_operator.length == 20 || _operator.length == 64, InvalidOperatorData());
if (owner != address(0)) {
require(owner == _owner, AlreadyInitialized());
require(keccak256(operator) == keccak256(_operator), AlreadyInitialized());
return;
}
owner = _owner;
operator = _operator;
}

function consume(address _owner, address _token, uint256 _amount) external {
require(_owner == Bastion(msg.sender).owner(), OnlyOwner());
allowance[_owner][msg.sender][_token] -= _amount;
ERC20(_token).transferFrom(_owner, msg.sender, _amount);
}
```



Rotate the operator with `changeOperator` (`OnlyOwner`). If you ever rotate through a new `checkSig`, delete the old row first.

## Medium Risk

### MED-01 / B07: caller-chosen _chainId writes a second spendable row

bastion/src/BastionFactory.sol · getBastionAddress

`_chainId` is an argument to `getBastionAddress`. It is not part of the EIP-712 digest the owner signed, and the factory does not require it to equal `block.chainid`. Passing the live chain id and passing `0` (the 7702 wildcard) therefore produce two different Ethereum addresses. Each address gets its own Bastion storage and its own factory budget row.

Same Approval, same `(v, r, s)`: `checkSig(block.chainid)` then `checkSig(0)` writes two factory rows of 100. Both accounts initialize with the signed owner and the signed 20-byte operator. That operator `executeWithAllowance`s both. Owner minus 200 against a signed 100. Factory ERC-20 leftover 4800. The official test always passes `block.chainid`, so this second row is not documented as intended.

A stranger can write the wildcard row. Only the signed operator can spend it. A stranger `executeWithAllowance` on either host reverts `OnlyOwnerOrOperator`. Direct `factory.consume` reverts.

**Why that is Medium**


This is one extra 100, not HIGH-01’s loop until the owner’s ERC-20 approve is empty. The spender is still the signed operator. Taking 200 after the owner signed 100 is still unauthorized under the same factory budget HIGH-01 uses, so this is not Info.

**Recommended patch**


Do not ship `require(_chainId == 0 || _chainId == block.chainid)`. Those two values are two Ethereum addresses, which is this bug. Always derive with `block.chainid`. If you keep the argument for a transition, reject every other value:

```
require(_chainId == block.chainid, WrongChainId());
address session = getBastionAddress(_chainId, v, r, s);
```



If you also need the type-4 wildcard (`chainId = 0`) for an off-chain `SET_CODE`, do that only in a view helper. Still write `allowance` against `getBastionAddress(block.chainid, v, r, s)`. Putting the chain id in the signed struct would also stop a relayer from swapping it. That changes the typehash, so bump the EIP-712 version string if you do it.

## Low Risk

### LOW-01 / B04: uncapped Call.value on the session host

bastion/src/Bastion.sol · executeWithAllowance

`Approval.amount` caps `FACTORY.consume` of the owner’s tokens. It does not cap `Call.value` on the derived host. The 20-byte operator runs the same `Call[]` surface as the owner. If ETH is already on the session (force-credited in tests with `vm.deal`, or sitting there before the type-4 attach), the operator can send all of it. The owner EOA’s ETH balance does not change. A normal `transfer` / `send` to a 7702 account after delegation often reverts, because the host has no `receive` / `fallback`.

Session ERC-20 already on the host is intended executor custody. Tokens parked there by an earlier `consume` can already be sent by the incumbent operator. This ticket is only the ETH `value` field.

**Recommended patch**


On the 20-byte operator path, revert if `Call.value != 0`, unless you add a signed native cap and debit it the way `consume` debits tokens. Owner and EntryPoint may still send value.

### LOW-02 / B05: validateUserOp ignores missingAccountFunds

bastion/src/Bastion.sol · validateUserOp

The EntryPoint tells the account how much ETH it still needs as a deposit for this UserOp (`missingAccountFunds`). The usual IAccount pattern is: if the signature is good, send that amount to `msg.sender` (the EntryPoint) and ignore the success flag. The EntryPoint checks its own deposit. Bastion never uses the argument. The first UserOp without a paymaster or a prior deposit can fail with AA21. Nothing moves to an attacker. The official test constructs the factory with `ep = address(0)` and never reaches this function on a real call.

**Recommended patch**


After a passing signature check, send `missingAccountFunds` to `msg.sender` with `gas: type(uint256).max`. Do not `transfer` / `send` (2300 gas). Do not require the call to succeed inside the account. A failed signature should not prefund.

## Informational

### INFO-01 / B03: native 7702 auth accepted as checkSig

`checkSig` only requires a successful recover. A type-4 authorization signature over `[chainId, impl, 0]` recovers the authority as the session. A relayer could then `checkSig` with an attacker-chosen operator. Raising this would need a product user who attaches this implementation from a funded EOA. The README never asks for that. The product path is EIP-712 Approval, then a derived session. Do not `SET_CODE` this implementation from an EOA you fund.

**Recommended patch**


After recover, require `signer != session` and reject `address(0)`. Use Solady `ECDSA.recover`. `usedDigest` (HIGH-01) does not fix this. The auth signature is a different hash than `getDigest(approval)`.

### INFO-02 / B06: RIP-7212 layout mismatch

The 64-byte operator path ABI-encodes `(hash, r, s, operator)`. That blob is 224 bytes. RIP-7212 / EIP-7951 want packed `hash || r || s || qx || qy` (160 bytes). A spec-length etch and a missing precompile both leave `validateUserOp` at 1, never 0. Fail-closed, so this stays Info. The comment in the source already calls the path a demo. Do not advertise the 224-byte encoding as RIP-7212.

**Recommended patch**


Pack 160 bytes. Copy storage `operator` into memory first; Solidity 0.8 cannot slice a storage `bytes`. Require signature length at least 64. Keep fail-closed on an empty return. If you do not want RIP-7212, delete the 64-byte branch.
