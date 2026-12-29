**Auditors**

[Hackerbane](https://hackerbane.com)

Source report: https://hackerbane.com/reports/hackerbane-HACK-AR-2026-geth-eip-7928.html

Published: 2026-09-22. Security audit report for go-ethereum EIP-7928 Block-Level Access Lists.

# Findings

## High Risk

### [HACK-01] POST-EXECUTION SYSTEM CALLS RUN BEFORE WITHDRAWALS AT INDEX N+1

**Description**


EIP-7928 F-04 and EELS `apply_body` set `block_access_index = len(txs)+1`, process EIP-4895 withdrawals, then run the 7002, 7251, and 8282 system calls. Recipients are recorded with their final balance after that index's work (7928-60).

`StateProcessor.Process` calls `PostExecution` (those four system calls) then `Engine().Finalize`, still at `len(txs)+1`. `Beacon.Finalize` `AddBalance`s each withdrawal and writes `BalanceChange` / `AccountRead` into the already-merged list. A TODO at line 150 says to fold Finalize into PostExecution.

When a withdrawal credits a 7002/7251/8282 predeploy that then forwards `SELFBALANCE` in its dequeue call, EELS nets to the post-forward balance and geth records the post-withdrawal balance. The rebuilt BAL hash diverges. A geth builder seals the geth list; an EELS-conformant validator rejects it. The reverse also holds. Actor is the CL withdrawal recipient list. BVSS: AO:A/AC:L/AX:L/C:N/I:H/A:N/D:N/Y:N/R:N/S:U (7.5).

**Code location**


Listing 1: core/state_processor.go (Lines 138-151)

| 138 |  // The receipt trie is complete, let the pipeline finish it off while the |
| 139 |  // block is wrapped up. |
| 140 |  pipeline.close() |
| 141 |  requests, bal, err := PostExecution(ctx, config, block.Number(), block.Time(), allLogs, evm, uint32(len(block.Transactions())+1)) |
| 142 |  if err != nil { |
| 143 |  return nil, err |
| 144 |  } |
| 145 |  blockAccessList.Merge(bal) |
| 146 |  |
| 147 |  // Finalize the block, applying any consensus engine specific extras |
| 148 |  // (e.g. block rewards). |
| 149 |  // |
| 150 |  // TODO(rjl493456442) integrate it into the PostExecution. |
| 151 |  p.chain.Engine().Finalize(p.chain, header, tracingStateDB, block.Body(), uint32(len(block.Transactions())+1), blockAccessList) |

Listing 2: consensus/beacon/consensus.go (Lines 345-372)

| 345 | // Finalize implements consensus.Engine and processes withdrawals on top. |
| 346 | func (beacon *Beacon) Finalize(chain consensus.ChainHeaderReader, header *types.Header, state vm.StateDB, body *types.Body, blockAccessIndex uint32, bal *bal.ConstructionBlockAccessList) { |
| 347 |  if !beacon.IsPoSHeader(header) { |
| 348 |  beacon.ethone.Finalize(chain, header, state, body, blockAccessIndex, bal) |
| 349 |  return |
| 350 |  } |
| 351 |  // Withdrawals processing. |
| 352 |  for _, w := range body.Withdrawals { |
| 353 |  // Convert amount from gwei to wei. |
| 354 |  amount := new(uint256.Int).SetUint64(w.Amount) |
| 355 |  amount = amount.Mul(amount, uint256.NewInt(params.GWei)) |
| 356 |  prev := state.AddBalance(w.Address, amount, tracing.BalanceIncreaseWithdrawal) |
| 357 |  |
| 358 |  // Populate the block-level accessList if Amsterdam is enabled |
| 359 |  if chain.Config().IsAmsterdam(header.Number, header.Time) { |
| 360 |  if w.Amount == 0 { |
| 361 |  // Zero amount withdrawal, account is accessed potential |
| 362 |  // without state changes. |
| 363 |  bal.AccountRead(w.Address) |
| 364 |  } else { |
| 365 |  // Non-zero amount withdrawal, account is accessed with |
| 366 |  // a balance change. |
| 367 |  bal.BalanceChange(blockAccessIndex, w.Address, new(uint256.Int).Add(&prev, amount)) |
| 368 |  } |
| 369 |  } |
| 370 |  } |
| 371 |  // No block reward which is issued by consensus layer instead. |
| 372 | } |

**Proof of concept**

- Fill EEST `test_bal_withdrawals_and_dequeues_net_balance_at_last_index` from execution-specs `d4c28bfe7` (1 gwei withdrawal to each post-execution predeploy; predeploy code forwards all or half of `SELFBALANCE`).
- Run `geth-evm --verbosity 0 blocktest` 1.17.6-unstable-`5b5c9d06` on the filled JSON.
- `forward_all`: insertion fails `access list hash mismatch`, local `6defd017ed3e31cdd84eb9a6a040adc0f7655de4760c57cc6ef8e86ef4313a09`, remote `2c6102f38e8cf289ed058e25481e6cc8c1167b573c740e97134f61dfad8392b7`.
- `forward_half`: local `4f10ea221de548fe431b2a66fa34119ae6f191f29208516571e42f590e54d63e`, remote `04e2c676dac61dbfaa50c80cc37a38838f6dbcd27530042e4d9e08176c3a283d`.
- Same binary on 208 filled files: 1207 pass, 3 fail. The third fail is HACK-02. Logs: `audits/geth-eip-7928/audit/vectors/vultr-run/SUMMARY.txt`.

**BVSS**


AO:A/AC:L/AX:L/C:N/I:H/A:N/D:N/Y:N/R:N/S:U (7.5)

**Recommendation**


Match `apply_body`: withdrawals, then the four request system calls, one construction list for the index. Fold `Finalize` into `PostExecution` as the TODO at `state_processor.go:150` already names, with Finalize first. Re-run `test_bal_withdrawals_and_dequeues_net_balance_at_last_index`.

**References**


EELS `src/ethereum/forks/amsterdam/fork.py:835-845`. EEST `test_block_access_lists_cross_index.py` (withdrawals and dequeues). EIP-7928 F-04, 7928-58, 7928-60.

### [HACK-02] MERGE LAST-WRITE-WINS SAME-INDEX POST-EXECUTION WRITES

**Description**


EIP-7928-45: implementations MUST compare each write against the storage value as of immediately before the current `block_access_index`. Index n+1 holds several post-execution system calls. EELS keeps one builder for that index and nets all of them against the start of the index.

`processRequestsSystemCall` `Prepare`s a fresh `stateAccessList` per call, `Call`s, `Finalise`s, and `Merge`s into the block list. `Merge` on a colliding `(slot, txIdx)` keeps `other`'s value. `finalise` only sees dirtiness inside the current call, so a slot written then restored across two calls at n+1 is encoded as a write of the last post-value. EEST expects that slot in `storage_reads`.

A geth builder produces a different BAL hash than EELS for the same txs. Validators split. The EEST fixture substitutes 7002/7251 bytecode so both calls run the same body. Default production layouts were not shown to collide on one slot; the construction path is still last-write-wins on every Amsterdam block. BVSS: AO:A/AC:L/AX:L/C:N/I:H/A:N/D:N/Y:N/R:N/S:U (7.5).

**Code location**


Listing 3: core/state_processor.go (Lines 436-467)

| 436 | func processRequestsSystemCall(requests *[][]byte, rules params.Rules, evm *vm.EVM, requestType byte, addr common.Address, blockAccessIndex uint32, blockAccessList *bal.ConstructionBlockAccessList) error { |
| 437 |  if evm.StateDB.GetCodeSize(addr) == 0 { |
| 438 |  return fmt.Errorf("empty system contract: no code at %v", addr) |
| 439 |  } |
| 440 |  if tracer := evm.Config.Tracer; tracer != nil { |
| 441 |  onSystemCallStart(tracer, evm.GetVMContext()) |
| 442 |  if tracer.OnSystemCallEnd != nil { |
| 443 |  defer tracer.OnSystemCallEnd() |
| 444 |  } |
| 445 |  } |
| 446 |  gasLimit, gasBudget := systemCallGasBudget(evm) |
| 447 |  msg := &Message{ |
| 448 |  From: params.SystemAddress, |
| 449 |  GasLimit: gasLimit, |
| 450 |  GasPrice: uint256.NewInt(0), |
| 451 |  GasFeeCap: uint256.NewInt(0), |
| 452 |  GasTipCap: uint256.NewInt(0), |
| 453 |  To: &addr, |
| 454 |  } |
| 455 |  evm.SetTxContext(NewEVMTxContext(msg)) |
| 456 |  evm.StateDB.Prepare(evm.GetRules(), common.Address{}, common.Address{}, nil, nil, nil) |
| 457 |  evm.StateDB.SetTxContext(common.Hash{}, 0, blockAccessIndex) |
| 458 |  evm.StateDB.AddAddressToAccessList(addr) |
| 459 |  ret, _, err := evm.Call(msg.From, *msg.To, msg.Data, gasBudget, common.U2560) |
| 460 |  if evm.StateDB.AccessEvents() != nil { |
| 461 |  evm.StateDB.AccessEvents().Merge(evm.AccessEvents) |
| 462 |  } |
| 463 |  bal := evm.StateDB.Finalise(evm.GetRules()) |
| 464 |  if err != nil { |
| 465 |  return fmt.Errorf("system call failed to execute: %v", err) |
| 466 |  } |
| 467 |  blockAccessList.Merge(bal) |

Listing 4: core/types/bal/bal.go (Lines 158-194)

| 158 | func (b *ConstructionBlockAccessList) Merge(other *ConstructionBlockAccessList) { |
| 159 |  if other == nil { |
| 160 |  return |
| 161 |  } |
| 162 |  for addr, otherAcc := range other.Accounts { |
| 163 |  acc, ok := b.Accounts[addr] |
| 164 |  if !ok { |
| 165 |  b.Accounts[addr] = otherAcc |
| 166 |  continue |
| 167 |  } |
| 168 |  for key, writes := range otherAcc.StorageWrites { |
| 169 |  existing, ok := acc.StorageWrites[key] |
| 170 |  if !ok { |
| 171 |  acc.StorageWrites[key] = writes |
| 172 |  } else { |
| 173 |  for txIdx, value := range writes { |
| 174 |  existing[txIdx] = value |
| 175 |  } |
| 176 |  } |
| 177 |  delete(acc.StorageReads, key) |
| 178 |  } |
| 179 |  for key := range otherAcc.StorageReads { |
| 180 |  if _, ok := acc.StorageWrites[key]; ok { |
| 181 |  continue |
| 182 |  } |
| 183 |  acc.StorageReads[key] = struct{}{} |
| 184 |  } |
| 185 |  for txIdx, balance := range otherAcc.BalanceChanges { |
| 186 |  acc.BalanceChanges[txIdx] = balance |
| 187 |  } |
| 188 |  for txIdx, nonce := range otherAcc.NonceChanges { |
| 189 |  acc.NonceChanges[txIdx] = nonce |
| 190 |  } |
| 191 |  for txIdx, code := range otherAcc.CodeChange { |
| 192 |  acc.CodeChange[txIdx] = code |
| 193 |  } |
| 194 |  } |

**Proof of concept**

- Fill EEST `test_bal_post_execution_calls_net_storage_at_last_index` (no withdrawals; 7002 code invokes the consolidation body, then 7251 runs it again; toggle slot 1 returns to 0).
- Run `geth-evm --verbosity 0 blocktest` at `5b5c9d06`.
- Result: `access list hash mismatch`, local `e93e85d2e4de176bb4f4d689786bfd3f490a4ad08786c1f76dbe2477c5efcff8`, remote `1a51f556bbddb9252f36300cbe8c5f2da2270cdf261dba75205655d63e4e4dec`.
- Same batch: 1207 other cases pass. This fixture is one of the three fails (the other two are HACK-01).

**BVSS**


AO:A/AC:L/AX:L/C:N/I:H/A:N/D:N/Y:N/R:N/S:U (7.5)

**Recommendation**


Build one construction list for the whole of index n+1. Do not `Prepare` a fresh list per system call. After Merge, drop writes whose post-value equals the value at the start of the index. Re-run `test_bal_post_execution_calls_net_storage_at_last_index`.

**References**


EIP-7928-45. EELS `fork.py:835-845`. SPEC-02 in the sibling EIP-text assessment (netting defined per transaction while indices 0 and n+1 hold several calls).

## Low Risk

### [HACK-03] DECODERLP ALLOCATES THE FULL LIST BEFORE VALIDATESIZE

**Description**


EIP-7928 constrains item count by `block_gas_limit / ITEM_COST` (2000). Geth enforces that in `ValidateSize` after the list is in memory.

`BlockAccessList.DecodeRLP` loops `MoreDataInList` and `append`s with no item or byte cap. Engine `attachAccessList` is `rlp.DecodeBytes` then `WithAccessListUnsafe`. `ValidateBody` size-bounds the attached list after that decode. eth/71 is separately capped at 1024 lists / 2 MiB.

A CL can attach an oversized BAL to `engine_newPayloadV5`. The EL inflates it, then rejects. Measured on this pin, empty accounts only, `gasLimit=30_000_000` (bound 15000): 1.5e6 accounts = 40.5 MiB RLP, heapDelta ~19 MiB, then reject. No stall on that machine. BVSS: AO:A/AC:L/AX:L/C:N/I:N/A:L/D:N/Y:N/R:N/S:U (2.5).

**Code location**


Listing 5: core/types/bal/bal_encoding.go (Lines 59-76)

| 59 | // DecodeRLP implements rlp.Decoder. |
| 60 | func (e *BlockAccessList) DecodeRLP(s *rlp.Stream) error { |
| 61 |  if _, err := s.List(); err != nil { |
| 62 |  return err |
| 63 |  } |
| 64 |  var list BlockAccessList |
| 65 |  for s.MoreDataInList() { |
| 66 |  var a AccountAccess |
| 67 |  if err := a.DecodeRLP(s); err != nil { |
| 68 |  return err |
| 69 |  } |
| 70 |  list = append(list, a) |
| 71 |  } |
| 72 |  if err := s.ListEnd(); err != nil { |
| 73 |  return err |
| 74 |  } |
| 75 |  *e = list |
| 76 |  return nil |

Listing 6: beacon/engine/types.go (Lines 385-401)

| 385 | // attachAccessList decodes the block access list carried by the executable data |
| 386 | // and attaches it to the block. Payloads without an access list are returned |
| 387 | // unchanged. |
| 388 | // |
| 389 | // A present but empty access list field is not a valid RLP encoding (an empty |
| 390 | // list encodes as 0xc0) and is rejected like any other undecodable payload: |
| 391 | // the engine API requires such payloads to be answered with the INVALID status |
| 392 | // rather than an invalid params error. |
| 393 | func attachAccessList(block *types.Block, data ExecutableData) (*types.Block, error) { |
| 394 |  if data.BlockAccessList == nil { |
| 395 |  return block, nil |
| 396 |  } |
| 397 |  var accessList bal.BlockAccessList |
| 398 |  if err := rlp.DecodeBytes(data.BlockAccessList, &accessList); err != nil { |
| 399 |  return nil, fmt.Errorf("failed to decode BAL: %w", err) |
| 400 |  } |
| 401 |  return block.WithAccessListUnsafe(&accessList), nil |

**BVSS**


AO:A/AC:L/AX:L/C:N/I:N/A:L/D:N/Y:N/R:N/S:U (2.5)

**Recommendation**


Reject in `attachAccessList` (or `DecodeRLP` with a caller-supplied cap) when encoded length or `len(list)` exceeds `gasLimit / BALItemCost`, before allocating per-account objects. Keep `ValidateSize` as the consensus check.

## Informational

### [HACK-04] ASSEMBLEBLOCK WRITES THE BAL HASH WITHOUT VALIDATESIZE

**Description**


The producer must emit a BAL that validators will accept under the size constraint.

`AssembleBlock` calls `ToEncodingObj`, `Hash()`, writes `header.BlockAccessListHash`, and attaches with `WithAccessListUnsafe`. Grep of this pin: `ValidateSize` is only referenced from `Validate` and tests. No call from `miner/`.

`getPayload` can return a BAL that fails the size bound. Import then rejects the same node's block. No chain split. BVSS: AO:A/AC:L/AX:L/C:N/I:N/A:N/D:N/Y:N/R:N/S:U (0.0).

**Code location**


Listing 7: core/state_processor.go (Lines 511-523)

| 511 | func AssembleBlock(chain consensus.ChainHeaderReader, header *types.Header, state *state.StateDB, body *types.Body, receipts []*types.Receipt, blockAccessList *bal.ConstructionBlockAccessList) *types.Block { |
| 512 |  // Assign the post-transition state root |
| 513 |  rules := chain.Config().Rules(header.Number, header.Difficulty.Sign() == 0, header.Time) |
| 514 |  header.Root = state.IntermediateRoot(rules) |
| 515 |  |
| 516 |  if !rules.IsAmsterdam { |
| 517 |  return types.NewBlock(header, body, receipts, trie.NewStackTrie(nil)) |
| 518 |  } |
| 519 |  // Assign the BlockAccessListHash if Amsterdam has been enabled |
| 520 |  bal := blockAccessList.ToEncodingObj() |
| 521 |  balHash := bal.Hash() |
| 522 |  header.BlockAccessListHash = &balHash |
| 523 |  return types.NewBlock(header, body, receipts, trie.NewStackTrie(nil)).WithAccessListUnsafe(bal) |

**BVSS**


AO:A/AC:L/AX:L/C:N/I:N/A:N/D:N/Y:N/R:N/S:U (0.0)

**Recommendation**


Call `Validate` (or `ValidateSize`) in `AssembleBlock` before writing the header hash, and fail the seal until the bound holds.

### [HACK-05] HASH RETURNS THE ZERO HASH WHEN ENCODERLP FAILS

**Description**


`BlockAccessList.Hash` is keccak of the RLP. That hash is compared to the header field.

On `EncodeRLP` error the function returns `common.Hash{}` (32 zero bytes). `EmptyBlockAccessListHash` is keccak of `0xc0`. Header compare then uses the zero hash. A non-zero header hash mismatches and the block is rejected.

No vector on this pin makes `EncodeRLP` fail on a constructed list. Fail closed for any real header hash. BVSS: AO:A/AC:L/AX:L/C:N/I:N/A:N/D:N/Y:N/R:N/S:U (0.0).

**Code location**


Listing 8: core/types/bal/bal_encoding.go (Lines 122-131)

| 122 | // Hash computes the keccak256 hash of the access list |
| 123 | func (e *BlockAccessList) Hash() common.Hash { |
| 124 |  var enc bytes.Buffer |
| 125 |  if err := e.EncodeRLP(&enc); err != nil { |
| 126 |  // Errors here are related to BAL values exceeding maximum size defined |
| 127 |  // by the spec. Return empty hash because these cases are not expected |
| 128 |  // to be hit under reasonable conditions. |
| 129 |  return common.Hash{} |
| 130 |  } |
| 131 |  return crypto.Keccak256Hash(enc.Bytes()) |

**BVSS**


AO:A/AC:L/AX:L/C:N/I:N/A:N/D:N/Y:N/R:N/S:U (0.0)

**Recommendation**


Return `(common.Hash, error)` from `Hash()`, or fail the block on encode error. Do not treat the zero hash as a valid access-list hash.
