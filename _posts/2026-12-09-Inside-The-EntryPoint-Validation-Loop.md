---
layout: post
title: "Inside the ERC-4337 EntryPoint: The Validation Loop (v0.7 and v0.9)"
description: "A walkthrough of the validation phase of the ERC-4337 EntryPoint: prefunds, 2D nonces, gas guards, the paymaster call, validationData and context, with the differences between v0.7 and v0.9."
tags: Ethereum Solidity ERC-4337 Account-Abstraction Safe Paymaster
math: true
---

# Inside the ERC-4337 EntryPoint: The Validation Loop (v0.7 and v0.9)

In the last two posts we looked at [how Safe works]({% post_url 2026-11-19-Safe-Smart-Account %})
and [how to use it from Python]({% post_url 2026-11-20-Safe-In-Practice-With-Python %}).
The next thing I wanted to build was a **paymaster**: a contract that pays the
gas for the transactions of a Safe, so the owners don't need any ETH.

The interface looks simple enough. You implement `validatePaymasterUserOp`, return
some `context` and a `validationData`, and optionally implement `postOp`. But
when I started writing it, I realized I had no idea what the EntryPoint actually
does with these return values. What is `validationData` and why is it a single
`uint256`? When is my deposit charged? Should I check timestamps myself?

So before writing the paymaster, let's look at the contract that calls it: the
**EntryPoint**. In this post we go through the first half of `handleOps`, the
**validation loop**, step by step, with the actual code.

## Which version?

The EntryPoint is developed in the
[eth-infinitism/account-abstraction](https://github.com/eth-infinitism/account-abstraction)
repository, and there are several versions deployed. Two of them are
interesting for us:

* **v0.7** is the one you'll find almost everywhere. On OP Stack chains it's even
  a **preinstall**, part of the genesis state of every chain. So if you followed
  my post on [setting up your own OP Stack chain]({% post_url 2026-07-10-Setting-Up-An-Optimism-Chain %}),
  your chain has had an EntryPoint since block 0:

  | Contract | Address |
  |---|---|
  | EntryPoint v0.6.0 | `0x5FF137D4b0FDCD49DcA30c7CF57E578a026d2789` |
  | EntryPoint v0.7.0 | `0x0000000071727De22E5E9d8BAf0edAc6f37da032` |

* **v0.9** is the newest release. It's not preinstalled, but it changes a few
  things that matter when writing a paymaster.

There is also a v0.8 in between, which introduced a lot of what's "new" in v0.9.
So in this post the main walkthrough uses **v0.7**, and wherever something is
different in a later version, there is a note saying in which version it changed.
All code snippets are from the `v0.7.0`, `v0.8.0` and `v0.9.0` tags of the
repository, slightly shortened.

## Table of contents

1. [A Quick Recap: The UserOperation](#1-a-quick-recap-the-useroperation)
2. [Two Loops, Not One](#2-two-loops-not-one)
3. [Step 1: Hashing the UserOperation](#3-step-1-hashing-the-useroperation)
4. [Step 2: Gas Limits and the Required Prefund](#4-step-2-gas-limits-and-the-required-prefund)
5. [Step 3: Validating the Account](#5-step-3-validating-the-account)
6. [Step 4: 2D Nonces](#6-step-4-2d-nonces)
7. [Step 5: The Gas Guard](#7-step-5-the-gas-guard)
8. [Step 6: Validating the Paymaster](#8-step-6-validating-the-paymaster)
9. [Step 7: Checking validationData](#9-step-7-checking-validationdata)
10. [The context: From Loop 1 to Loop 2](#10-the-context-from-loop-1-to-loop-2)
11. [What Loop 2 Does With All This](#11-what-loop-2-does-with-all-this)
12. [Error Code Cheat Sheet](#12-error-code-cheat-sheet)
13. [All Differences Between v0.7 and v0.9](#13-all-differences-between-v07-and-v09)
14. [Conclusion](#conclusion)

## 1. A Quick Recap: The UserOperation

I covered the basics of ERC-4337 in my post on
[account abstraction]({% post_url 2024-10-17-Account-Abstraction %}). Here is the
short version:

* A user doesn't send a normal transaction. They sign a **UserOperation** and
  send it to a separate mempool.
* A **bundler** collects UserOperations and submits them in a single transaction
  to the **EntryPoint** by calling `handleOps`.
* The EntryPoint asks the **account** (e.g. a Safe) whether the UserOperation is
  valid, and then executes it.
* Optionally, a **paymaster** pays for the gas instead of the account.
* If the account doesn't exist yet, a **factory** deploys it first.

In v0.7, a UserOperation looks like this (it's called `PackedUserOperation`,
because several gas values are packed into single `bytes32` fields):

```solidity
struct PackedUserOperation {
    address sender;              // the account
    uint256 nonce;
    bytes initCode;              // factory address + calldata, to deploy the account
    bytes callData;              // what the account should execute
    bytes32 accountGasLimits;    // verificationGasLimit (16 bytes) | callGasLimit (16 bytes)
    uint256 preVerificationGas;  // gas the bundler spends that the EntryPoint can't measure
    bytes32 gasFees;             // maxPriorityFeePerGas (16 bytes) | maxFeePerGas (16 bytes)
    bytes paymasterAndData;      // paymaster (20) | pmVerificationGasLimit (16) | pmPostOpGasLimit (16) | paymasterData
    bytes signature;
}
```

Keep `paymasterAndData` in mind. If it's empty, there's no paymaster. If it's
not empty, the first 20 bytes are the paymaster's address, followed by two gas
limits and whatever data the paymaster wants.

## 2. Two Loops, Not One

Here is `handleOps` in v0.7:

```solidity
function handleOps(
    PackedUserOperation[] calldata ops,
    address payable beneficiary
) public nonReentrant {
    uint256 opslen = ops.length;
    UserOpInfo[] memory opInfos = new UserOpInfo[](opslen);

    unchecked {
        // Loop 1: validate every UserOperation
        for (uint256 i = 0; i < opslen; i++) {
            UserOpInfo memory opInfo = opInfos[i];
            (
                uint256 validationData,
                uint256 pmValidationData
            ) = _validatePrepayment(i, ops[i], opInfo);
            _validateAccountAndPaymasterValidationData(
                i,
                validationData,
                pmValidationData,
                address(0)
            );
        }

        uint256 collected = 0;
        emit BeforeExecution();

        // Loop 2: execute every UserOperation
        for (uint256 i = 0; i < opslen; i++) {
            collected += _executeUserOp(i, ops[i], opInfos[i]);
        }

        // pay the bundler
        _compensate(beneficiary, collected);
    }
}
```

The interesting part is that the EntryPoint never validates and executes a
UserOperation in one go. There are two separate loops:

1. **Loop 1, validation:** For **every** UserOperation in the bundle, check the
   account and the paymaster, check the nonce, and take the maximum possible gas
   cost from a deposit upfront.
2. **Loop 2, execution:** For every UserOperation, execute it, call the
   paymaster's `postOp` if needed, calculate the real gas cost, and refund the
   rest.

Only after both loops does the bundler get paid, with `_compensate`.

Why split it up? Two reasons:

* **The bundler always gets paid.** The bundler pays the gas for the whole
  `handleOps` transaction. If a UserOperation's execution fails in Loop 2, the
  bundler would lose money, unless the money was already taken in Loop 1. And
  it was: after Loop 1, every UserOperation has its maximum cost locked in.
* **Execution can't break validation.** Bundlers simulate the validation of each
  UserOperation before putting it into a bundle. If validation and execution
  were mixed, the execution of the first UserOperation could change some state
  that makes the second one invalid, and the bundler would pay for a failing
  transaction. With two loops, all validations run first, exactly as they were
  simulated.

Everything that follows happens inside `_validatePrepayment`, i.e., in Loop 1.

> **v0.8 / v0.9:** The first loop was moved into its own function,
> `_iterateValidationPhase`, but it does the same thing.

## 3. Step 1: Hashing the UserOperation

`_validatePrepayment` starts by copying the UserOperation into memory and
calculating its hash:

```solidity
function _validatePrepayment(
    uint256 opIndex,
    PackedUserOperation calldata userOp,
    UserOpInfo memory outOpInfo
) internal returns (uint256 validationData, uint256 paymasterValidationData) {
    uint256 preGas = gasleft();
    MemoryUserOp memory mUserOp = outOpInfo.mUserOp;
    _copyUserOpToMemory(userOp, mUserOp);
    outOpInfo.userOpHash = getUserOpHash(userOp);
    // ...
}
```

Note the `preGas = gasleft()` at the beginning. We'll need it in
[step 5](#7-step-5-the-gas-guard).

`_copyUserOpToMemory` unpacks the packed gas values and reads the paymaster's
address from the first 20 bytes of `paymasterAndData`. If `paymasterAndData` is
not empty but shorter than 52 bytes (address + two gas limits), it reverts with
`AA93 invalid paymasterAndData`.

The hash is what the account and the paymaster sign. In v0.7 it's simple:

```solidity
function getUserOpHash(
    PackedUserOperation calldata userOp
) public view returns (bytes32) {
    return keccak256(abi.encode(userOp.hash(), address(this), block.chainid));
}
```

`userOp.hash()` hashes all fields except the `signature`. Then the EntryPoint's
address and the chain ID are added, so a signature can't be replayed on another
EntryPoint or another chain.

> **v0.8:** The hash became an **EIP-712** typed data hash
> (`MessageHashUtils.toTypedDataHash(getDomainSeparatorV4(), ...)`), so wallets
> can show the user what they are signing. v0.8 also added support for
> **EIP-7702** accounts: the `initCode` can point to a 7702 delegate. And since
> calculating the hash allocates temporary memory, the EntryPoint now saves the
> free memory pointer before and restores it after (`_getFreePtr()` /
> `_restoreFreePtr()`), so that memory can be reused instead of growing.
>
> **v0.9:** Same as v0.8, plus a separate paymaster signature (see
> [step 6](#8-step-6-validating-the-paymaster)) that is **not** part of the hash.

## 4. Step 2: Gas Limits and the Required Prefund

Next, the EntryPoint checks that none of the gas values are absurdly large:

```solidity
uint256 verificationGasLimit = mUserOp.verificationGasLimit;
uint256 maxGasValues = mUserOp.preVerificationGas |
    verificationGasLimit |
    mUserOp.callGasLimit |
    mUserOp.paymasterVerificationGasLimit |
    mUserOp.paymasterPostOpGasLimit |
    mUserOp.maxFeePerGas |
    mUserOp.maxPriorityFeePerGas;
require(maxGasValues <= type(uint120).max, "AA94 gas values overflow");
```

ORing all values together is a cheap trick: the result is larger than
`type(uint120).max` if **any** of the values is. Keeping all values below 120 bits
means the EntryPoint can add and multiply them later in `unchecked` blocks
without ever overflowing a `uint256`.

Then it calculates how much this UserOperation could cost at most:

```solidity
function _getRequiredPrefund(
    MemoryUserOp memory mUserOp
) internal pure returns (uint256 requiredPrefund) {
    unchecked {
        uint256 requiredGas = mUserOp.verificationGasLimit +
            mUserOp.callGasLimit +
            mUserOp.paymasterVerificationGasLimit +
            mUserOp.paymasterPostOpGasLimit +
            mUserOp.preVerificationGas;

        requiredPrefund = requiredGas * mUserOp.maxFeePerGas;
    }
}
```

So the required prefund is simply **all gas limits added up, times the maximum
gas price**. That's the worst case. Whoever pays, the account or the paymaster,
has to have this amount available before anything is executed. The real cost is
calculated in Loop 2, and the difference is refunded.

## 5. Step 3: Validating the Account

Now the account itself:

```solidity
function _validateAccountPrepayment(
    uint256 opIndex,
    PackedUserOperation calldata op,
    UserOpInfo memory opInfo,
    uint256 requiredPrefund,
    uint256 verificationGasLimit
) internal returns (uint256 validationData) {
    unchecked {
        MemoryUserOp memory mUserOp = opInfo.mUserOp;
        address sender = mUserOp.sender;
        _createSenderIfNeeded(opIndex, opInfo, op.initCode);
        address paymaster = mUserOp.paymaster;
        uint256 missingAccountFunds = 0;
        if (paymaster == address(0)) {
            uint256 bal = balanceOf(sender);
            missingAccountFunds = bal > requiredPrefund
                ? 0
                : requiredPrefund - bal;
        }
        try
            IAccount(sender).validateUserOp{
                gas: verificationGasLimit
            }(op, opInfo.userOpHash, missingAccountFunds)
        returns (uint256 _validationData) {
            validationData = _validationData;
        } catch {
            revert FailedOpWithRevert(opIndex, "AA23 reverted", Exec.getReturnData(REVERT_REASON_MAX_LEN));
        }
        if (paymaster == address(0)) {
            DepositInfo storage senderInfo = deposits[sender];
            uint256 deposit = senderInfo.deposit;
            if (requiredPrefund > deposit) {
                revert FailedOp(opIndex, "AA21 didn't pay prefund");
            }
            senderInfo.deposit = deposit - requiredPrefund;
        }
    }
}
```

Let's go through it.

### Deploying the account

If `initCode` is not empty, `_createSenderIfNeeded` deploys the account first. It
calls the factory through a helper contract, the `SenderCreator`, and checks the
result:

* `AA10 sender already constructed`: there is already code at the sender's address.
* `AA13 initCode failed or OOG`: the factory call failed or ran out of gas.
* `AA14 initCode must return sender`: the factory deployed something at a
  different address than `sender`.
* `AA15 initCode must create sender`: the factory returned the right address, but
  there's no code there.

The deployment gets the full `verificationGasLimit` as gas limit. Note that this
gas also counts against the gas guard in [step 5](#7-step-5-the-gas-guard).

> **v0.9:** `AA10` is gone. If the account already exists, the `initCode` is
> simply ignored and an `IgnoredInitCode` event is emitted. That makes it
> harmless to send the `initCode` along with the first few UserOperations, in
> case the first one hasn't been included yet.
>
> **v0.8:** `AA99 initCode too small` was added for an `initCode` shorter than
> the 20-byte factory address.

### Who pays?

This is the part that confused me the most. Who actually pays the prefund, and
does the user have to send ETH to the EntryPoint first?

#### Two different balances

The key is that there are **two different balances** for every account:

1. **The account's own ETH balance.** The ETH sitting in the Safe, like on any
   other address.
2. **The account's deposit at the EntryPoint.** ETH that the EntryPoint holds on
   behalf of the account. It's stored in `deposits[account]` and can be read with
   `balanceOf(account)`.

```text
            Safe                                     EntryPoint
┌──────────────────────────┐            ┌──────────────────────────────────┐
│ ETH balance: 1 ETH       │  sends ETH │ deposits[safe]:      0.01 ETH    │
│                          │ ─────────► │ deposits[paymaster]: 5 ETH       │
│ (the EntryPoint can't    │            │                                  │
│  take this by itself)    │            │ prefunds are only ever taken     │
└──────────────────────────┘            │ from these deposits              │
                                        └──────────────────────────────────┘
```

The EntryPoint can only take the prefund from a **deposit**. It can't pull ETH out
of the Safe. So if the account's deposit is too small, the account has to send
the missing ETH to the EntryPoint itself. And the EntryPoint tells it exactly how
much is missing, through the `missingAccountFunds` parameter of `validateUserOp`.

#### Without a paymaster: the account tops up automatically

The user doesn't have to deposit anything up front. It happens automatically,
during validation. Let's go through it with numbers. The Safe holds 1 ETH, its
deposit at the EntryPoint is 0, and the UserOperation's required prefund (all gas
limits times `maxFeePerGas`, see [step 2](#4-step-2-gas-limits-and-the-required-prefund))
is 0.01 ETH:

1. **The EntryPoint calculates what's missing.** The deposit is 0, the prefund is
   0.01 ETH, so `missingAccountFunds = 0.01 ETH`. It calls
   `validateUserOp(userOp, userOpHash, 0.01 ETH)`.
2. **The account pays.** After checking the signatures, the account sends
   0.01 ETH to the EntryPoint. (We'll see below how a Safe does that.)
3. **The EntryPoint credits the deposit.** Sending ETH to the EntryPoint triggers
   its `receive()` function, which calls `depositTo(msg.sender)`. The Safe's
   deposit is now 0.01 ETH.
4. **The EntryPoint takes the prefund.** Back in `_validateAccountPrepayment`, the
   deposit covers the prefund, so the EntryPoint subtracts it. The deposit is
   back to 0, and the 0.01 ETH is locked for this UserOperation. If the account
   had sent too little: `AA21 didn't pay prefund`.
5. **Loop 2 refunds the rest.** Say the UserOperation actually cost 0.003 ETH.
   The remaining 0.007 ETH is **added back to the Safe's deposit**. It's not sent
   back to the Safe.

On the next UserOperation, the deposit already holds 0.007 ETH. With the same
prefund, `missingAccountFunds` is only 0.003 ETH. So the leftovers from one
UserOperation are used for the next one:

| UserOperation | Deposit before | Prefund | `missingAccountFunds` | Real cost | Deposit after |
|---|---|---|---|---|---|
| 1st | 0 | 0.01 | 0.01 | 0.003 | 0.007 |
| 2nd | 0.007 | 0.01 | 0.003 | 0.003 | 0.007 |

Depositing actively is still possible: anyone can call
`entryPoint.depositTo{value: x}(account)`. If the deposit already covers the
prefund, `missingAccountFunds` is `0` and the account doesn't need to send
anything during validation. But it's optional; most accounts just let it happen
automatically. And the account can get its deposit back with
`withdrawTo`.

#### With a paymaster: the account pays nothing

If the UserOperation has a paymaster, `missingAccountFunds` is always `0`, and the
account's deposit isn't checked at all. The account isn't asked for a single wei.
The prefund comes from the **paymaster's** deposit instead, as we'll see in
[step 6](#8-step-6-validating-the-paymaster).

There's one important difference, though: the EntryPoint never asks the paymaster
to top up during validation. So unlike an account, **a paymaster has to deposit
actively**, with `depositTo`, before it can sponsor anything.

That's how a Safe with 0 ETH can be deployed and used in the same UserOperation:
the factory deploys it, `validateUserOp` checks the signatures, and the
paymaster's deposit pays for everything.

### What a Safe does in validateUserOp

A Safe doesn't have a `validateUserOp` function. Remember the
[fallback handler]({% post_url 2026-11-19-Safe-Smart-Account %}#11-the-fallback-handler)
from the first Safe post? For ERC-4337, the **Safe4337Module** is set as the
fallback handler **and** enabled as a module. The EntryPoint's call lands in the
Safe's fallback and is forwarded to the module:

```solidity
function validateUserOp(
    PackedUserOperation calldata userOp,
    bytes32,
    uint256 missingAccountFunds
) external onlySupportedEntryPoint returns (uint256 validationData) {
    address payable safeAddress = payable(userOp.sender);
    if (safeAddress != msg.sender) {
        revert InvalidCaller();
    }
    // ...
    validationData = _validateSignatures(userOp);

    if (missingAccountFunds != 0) {
        ISafe(safeAddress).execTransactionFromModule(SUPPORTED_ENTRYPOINT, missingAccountFunds, "", 0);
    }
}
```

Both features from the Safe posts show up here:

* `msg.sender` is the Safe, because the fallback handler is called by the Safe.
  The module checks that this is the Safe from the UserOperation.
* To pay the prefund, the module uses its **module** power:
  `execTransactionFromModule` sends `missingAccountFunds` from the Safe to the
  EntryPoint, without any owner signatures.

With a paymaster, `missingAccountFunds` is `0`, so this transfer never happens.

> **v0.8 / v0.9:** `validateUserOp` is called with a low-level `call` instead of
> `try`/`catch`. If it fails and the sender has no code at all, you now get
> `AA20 account not deployed` instead of the more confusing `AA23 reverted`. The
> deposit is taken with a small helper, `_tryDecrementDeposit`, but the logic is
> the same.

## 6. Step 4: 2D Nonces

After `validateUserOp`, the EntryPoint checks and increments the nonce:

```solidity
if (!_validateAndUpdateNonce(mUserOp.sender, mUserOp.nonce)) {
    revert FailedOp(opIndex, "AA25 invalid account nonce");
}
```

Interesting detail: this happens **after** the account's validation. So an account
can't assume that the nonce was already checked when `validateUserOp` runs. (The
Safe module even says so in a comment: "The userOp nonce is validated in the
entry point".)

Nonces in ERC-4337 are not simple counters. The EntryPoint's `NonceManager`
splits the 256-bit nonce in two parts:

```solidity
mapping(address => mapping(uint192 => uint256)) public nonceSequenceNumber;

function _validateAndUpdateNonce(address sender, uint256 nonce) internal returns (bool) {
    uint192 key = uint192(nonce >> 64);
    uint64 seq = uint64(nonce);
    return nonceSequenceNumber[sender][key]++ == seq;
}
```

```text
 nonce (256 bits)
┌───────────────────────────────────────────────┬─────────────────────────┐
│ key (upper 192 bits)                          │ seq (lower 64 bits)     │
│ which "queue"                                 │ position in that queue  │
└───────────────────────────────────────────────┴─────────────────────────┘
```

* The **key** selects a queue. Every key has its own counter.
* The **sequence number** has to match that queue's counter exactly, and is then
  incremented.

Why 64 bits for the sequence? $2^{64} - 1$ is about 18.4 quintillion. At 1,000
UserOperations per second, a single queue would last about 584 million years.

And why the key? With a normal Ethereum account, all transactions are in one
queue: if transaction 5 is stuck because its gas price is too low, transactions
6, 7 and 8 are stuck too. With keys, an account can have independent queues. For
example, key `0` for manual transfers, key `1` for an automated DCA bot, and key
`2` for a session key in a game. A stuck UserOperation in one queue doesn't block
the others.

`getNonce(sender, key)` returns the next valid nonce for a queue, already
combined into the 256-bit format.

> **v0.8 / v0.9:** No change in the nonce logic.

## 7. Step 5: The Gas Guard

Right after the nonce check:

```solidity
unchecked {
    if (preGas - gasleft() > verificationGasLimit) {
        revert FailedOp(opIndex, "AA26 over verificationGasLimit");
    }
}
```

Remember `preGas` from step 1? Everything since then counts: hashing, the account
deployment, `validateUserOp` and the nonce update. If all that used more than the
`verificationGasLimit` the UserOperation promised, it's rejected.

The bundler calculated the bundle's gas based on the UserOperation's limits. An
account that promises 100,000 gas for validation but then burns 5 million would
make the bundler pay for gas that the prefund doesn't cover. `AA26` makes sure the
promise is kept.

## 8. Step 6: Validating the Paymaster

If there is a paymaster, it's validated next:

```solidity
function _validatePaymasterPrepayment(
    uint256 opIndex,
    PackedUserOperation calldata op,
    UserOpInfo memory opInfo,
    uint256 requiredPreFund
) internal returns (bytes memory context, uint256 validationData) {
    unchecked {
        uint256 preGas = gasleft();
        MemoryUserOp memory mUserOp = opInfo.mUserOp;
        address paymaster = mUserOp.paymaster;
        DepositInfo storage paymasterInfo = deposits[paymaster];
        uint256 deposit = paymasterInfo.deposit;
        if (deposit < requiredPreFund) {
            revert FailedOp(opIndex, "AA31 paymaster deposit too low");
        }
        paymasterInfo.deposit = deposit - requiredPreFund;
        uint256 pmVerificationGasLimit = mUserOp.paymasterVerificationGasLimit;
        try
            IPaymaster(paymaster).validatePaymasterUserOp{gas: pmVerificationGasLimit}(
                op,
                opInfo.userOpHash,
                requiredPreFund
            )
        returns (bytes memory _context, uint256 _validationData) {
            context = _context;
            validationData = _validationData;
        } catch {
            revert FailedOpWithRevert(opIndex, "AA33 reverted", Exec.getReturnData(REVERT_REASON_MAX_LEN));
        }
        if (preGas - gasleft() > pmVerificationGasLimit) {
            revert FailedOp(opIndex, "AA36 over paymasterVerificationGasLimit");
        }
    }
}
```

The order is worth noticing:

1. **The deposit is checked and charged first.** If the paymaster's deposit at
   the EntryPoint can't cover the prefund, the paymaster isn't even called:
   `AA31 paymaster deposit too low`. So as a paymaster, you don't need to check
   whether you can afford the UserOperation. The EntryPoint already did.
2. **Then `validatePaymasterUserOp` is called**, with the full `requiredPreFund`
   as the `maxCost` parameter. That's the amount that was just locked from your
   deposit. If the paymaster reverts: `AA33 reverted`.
3. **Then the paymaster's own gas guard:** if validation used more than
   `paymasterVerificationGasLimit`: `AA36`. Just like `AA26` for the account.

This also explains why a paymaster needs a deposit at the EntryPoint before it
can sponsor anything. Sending ETH to the paymaster contract itself doesn't help.
The EntryPoint only looks at the deposit.

#### How the paymaster's deposit works

The deposit works like a **prepaid card**. It is not paid per UserOperation:

1. **Top up, whenever you like.** The paymaster's operator sends a normal,
   separate transaction, e.g. `entryPoint.depositTo{value: 5 ether}(paymaster)`.
   Now `balanceOf(paymaster)` is 5 ETH. This has nothing to do with any specific
   UserOperation.
2. **Each UserOperation draws from it.** In Loop 1, the EntryPoint locks the
   UserOperation's prefund from the deposit (or reverts with `AA31` if the deposit
   is too low). In Loop 2, it adds back whatever wasn't used. So in the end, each
   UserOperation only reduces the deposit by its real gas cost.
3. **Top up again when it runs low.** In practice, operators watch
   `balanceOf(paymaster)` and refill the deposit automatically.

A few details:

* **Anyone can call `depositTo`** for any address. It doesn't have to come from
  the paymaster contract. Many paymasters also have a small helper, e.g. a
  `deposit()` function that forwards `msg.value` to
  `entryPoint.depositTo(address(this))`.
* **Only the paymaster itself can withdraw.** `entryPoint.withdrawTo(to, amount)`
  withdraws from the deposit of `msg.sender`. So the paymaster contract needs its
  own function (usually owner-only) that calls `withdrawTo` on the EntryPoint.
* **The deposit is not the stake.** The EntryPoint also has `addStake`. A **stake**
  is ETH locked as collateral, with an unlock delay. It's never used to pay for
  gas. Bundlers use it to trust an entity more: for example, ERC-7562 requires a
  stake for paymasters that return a `context` (see
  [section 10](#10-the-context-from-loop-1-to-loop-2)). The **deposit** is what
  pays for gas.

| | Deposit | Stake |
|---|---|---|
| Added with | `depositTo` | `addStake(unstakeDelaySec)` |
| Used for | paying the prefund / gas | collateral, reputation with bundlers |
| Spent on gas? | yes | never |
| Withdraw with | `withdrawTo`, any time | `unlockStake`, wait for the delay, then `withdrawStake` |

> **v0.8:** The paymaster is called with a low-level `call` instead of
> `try`/`catch`, and the return data is decoded by hand. The reason: in Solidity,
> if decoding the return value of a `try` call fails, the error is **not**
> caught by the `catch` block. So in v0.7, a paymaster returning garbage would
> make the whole `handleOps` revert instead of failing just its UserOperation. In
> v0.8, malformed return data is reported as `AA33 reverted`.
>
> **v0.9:** Malformed return data gets its own error,
> `AA35 malformed paymaster data`, and `AA36` was shortened to
> `AA36 over pmVerificationGasLimit`.
>
> **v0.9** also added a **paymaster signature** that is not part of the
> UserOperation hash. It's appended at the end of `paymasterAndData`:
>
> ```text
> paymasterAndData = paymaster | pmVerificationGasLimit | pmPostOpGasLimit | paymasterData | paymasterSignature | signatureLength (2 bytes) | magic (8 bytes)
> ```
>
> The magic value `0x22e325a297439656` (the first 8 bytes of
> `keccak("PaymasterSignature")`) tells the EntryPoint that a paymaster signature
> is present. Since it's excluded from the hash, the user and the paymaster can
> sign in parallel. In v0.7, the paymaster's signature is part of
> `paymasterAndData`, which is part of the hash, so the paymaster has to sign
> first and the user second.

## 9. Step 7: Checking validationData

Back in `handleOps`, right after `_validatePrepayment` returns, both return values
are checked:

```solidity
function _validateAccountAndPaymasterValidationData(
    uint256 opIndex,
    uint256 validationData,
    uint256 paymasterValidationData,
    address expectedAggregator
) internal view {
    (address aggregator, bool outOfTimeRange) = _getValidationData(validationData);
    if (expectedAggregator != aggregator) {
        revert FailedOp(opIndex, "AA24 signature error");
    }
    if (outOfTimeRange) {
        revert FailedOp(opIndex, "AA22 expired or not due");
    }
    address pmAggregator;
    (pmAggregator, outOfTimeRange) = _getValidationData(paymasterValidationData);
    if (pmAggregator != address(0)) {
        revert FailedOp(opIndex, "AA34 signature error");
    }
    if (outOfTimeRange) {
        revert FailedOp(opIndex, "AA32 paymaster expired or not due");
    }
}
```

So what's in a `validationData`? Instead of returning several values, ERC-4337
packs three of them into one `uint256`:

```text
 validationData (256 bits)
┌──────────────────────┬──────────────────────┬──────────────────────────────────────────┐
│ validAfter           │ validUntil           │ aggregator / signature result            │
│ bits 208..255 (48)   │ bits 160..207 (48)   │ bits 0..159 (160)                        │
└──────────────────────┴──────────────────────┴──────────────────────────────────────────┘
```

And it's parsed like this:

```solidity
function _parseValidationData(
    uint256 validationData
) pure returns (ValidationData memory data) {
    address aggregator = address(uint160(validationData));
    uint48 validUntil = uint48(validationData >> 160);
    if (validUntil == 0) {
        validUntil = type(uint48).max;
    }
    uint48 validAfter = uint48(validationData >> (48 + 160));
    return ValidationData(aggregator, validAfter, validUntil);
}
```

* **The lower 160 bits** are an address. `0` means the signature is valid, `1`
  (`SIG_VALIDATION_FAILED`) means it's invalid. For accounts, it can also be the
  address of a signature **aggregator**, an advanced feature where many
  signatures are checked at once. For paymasters there are no aggregators, so
  anything other than `0` is `AA34 signature error`.
* **`validUntil`** is the last timestamp at which the UserOperation is valid.
  `0` means "forever"; the parser turns it into `type(uint48).max`.
* **`validAfter`** is the first timestamp at which it's valid.

Notice that an invalid signature doesn't revert inside `validateUserOp` or
`validatePaymasterUserOp`. It's **returned** as `1`, and the EntryPoint reverts.
Why? Gas estimation. Wallets simulate the validation with a dummy signature to
estimate gas. If the account reverted on an invalid signature, the simulation
would stop early and the estimate would be wrong. The Safe module mentions this
too: it pays the prefund "even if the signature is not valid, else the simulation
function of the entry point will not work".

Here are the time checks:

```solidity
function _getValidationData(
    uint256 validationData
) internal view returns (address aggregator, bool outOfTimeRange) {
    if (validationData == 0) {
        return (address(0), false);
    }
    ValidationData memory data = _parseValidationData(validationData);
    outOfTimeRange = block.timestamp > data.validUntil || block.timestamp < data.validAfter;
    aggregator = data.aggregator;
}
```

A `validationData` of `0` is the common case (valid signature, no time limits),
so it's handled first, without parsing.

### Don't check timestamps yourself

When I first wrote my paymaster, I did something like this:

```solidity
// Don't do this
if (block.timestamp > validUntil) revert Expired();
```

That's a mistake, for three reasons:

1. **Bundlers will reject it.** ERC-7562, the rule set for validation, blocks
   the `TIMESTAMP` and `NUMBER` opcodes during validation (rule `OP-011`). A
   result that depends on the current time could pass during simulation and fail
   when the bundle is mined. So bundlers won't accept a UserOperation whose
   validation reads `block.timestamp`.
2. **Bundlers need to know the time window.** They read `validAfter` and
   `validUntil` from the returned `validationData`, so they know when a
   UserOperation can go into a bundle, and when to drop it.
3. **`0` means "forever".** A manual comparison would treat `validUntil = 0` as
   "expired at the beginning of time".

So: return the time window in `validationData` and let the EntryPoint check it.
The Safe module does exactly that: it reads `validAfter` and `validUntil` from the
signature, packs them into `validationData`, and the comment says "The
timestamps are validated by the entry point, therefore we will not check them
again".

> **v0.8:** The `validAfter` check became strict: `block.timestamp <= validAfter`
> is now out of range. In v0.7, a UserOperation is already valid **at**
> `validAfter`; from v0.8 on, it's only valid **after** it.
>
> **v0.9:** Validity can also be a **block range** instead of a time range. If
> the top bit (bit 47) is set in **both** `validAfter` and `validUntil`, the
> remaining 47 bits are block numbers, and `block.number` is checked instead of
> `block.timestamp`. Out of range gives `AA27 outside valid block range` for the
> account and `AA37 paymaster inval block range` for the paymaster. Since your
> contract can't use the `NUMBER` opcode during validation, this is the only way
> to make a UserOperation valid for specific blocks.

## 10. The context: From Loop 1 to Loop 2

The other value `validatePaymasterUserOp` returns is `context`, a `bytes` array.
The EntryPoint doesn't look at its content. It keeps it in memory (via
`outOpInfo.contextOffset`) and, in Loop 2, hands it back to the paymaster's
`postOp`:

```solidity
function postOp(
    PostOpMode mode,              // opSucceeded or opReverted
    bytes calldata context,       // exactly what validatePaymasterUserOp returned
    uint256 actualGasCost,        // what the UserOperation cost so far
    uint256 actualUserOpFeePerGas // the gas price that was used
) external;
```

There is one important rule: **`postOp` is only called if `context` is not
empty.** So:

* **A pure sponsoring paymaster** ("we pay, no questions asked") returns an empty
  `context`. `postOp` is never called, which saves gas.
* **An ERC-20 paymaster** (the user pays the paymaster in USDC, the paymaster pays
  the EntryPoint in ETH) needs `postOp` to charge the user once the real cost is
  known. But `postOp` doesn't receive the UserOperation. So the paymaster has to
  remember everything it needs in `context`, e.g.
  `abi.encode(sender, token, exchangeRate)`.

`context` is the bridge between Loop 1 and Loop 2.

There are limits, though. ERC-7562 says an **unstaked paymaster may not return a
context** (rule `EREP-050`), and a context may be at most 2,048 bytes
(`MAX_CONTEXT_SIZE`). If your paymaster needs `postOp`, it has to stake ETH at
the EntryPoint.

## 11. What Loop 2 Does With All This

Loop 2 deserves its own post, but here is how it uses what Loop 1 prepared:

1. **Execute:** The EntryPoint calls the account with `callData`. If it reverts,
   the UserOperation fails, but the nonce is already used and the gas is still
   paid. That's the point of Loop 1.
2. **`postOp`:** If there's a paymaster and the `context` isn't empty, `postOp` is
   called with the `context` from Loop 1.
3. **Settle:** The EntryPoint calculates the real gas cost. To discourage huge gas
   limits that are never used, it adds a **10% penalty** on unused execution gas
   (`callGasLimit` + `paymasterPostOpGasLimit`). The difference between the
   prefund and the real cost is added back to the **deposit** of the account or
   the paymaster, not sent as ETH. (Since **v0.8**, the penalty only applies if
   more than 40,000 gas is left unused, `PENALTY_GAS_THRESHOLD`.)
4. **Pay the bundler:** After all UserOperations, `_compensate` sends the
   collected fees to the bundler's `beneficiary` address.

## 12. Error Code Cheat Sheet

The error codes follow a pattern: `AA1x` is about creating the account, `AA2x` is
about the account, `AA3x` is the same thing for the paymaster, and `AA9x` is
everything else. The account and paymaster errors mirror each other:

| Problem | Account | Paymaster |
|---|---|---|
| Not enough prefund | `AA21 didn't pay prefund` | `AA31 paymaster deposit too low` |
| Outside the time range | `AA22 expired or not due` | `AA32 paymaster expired or not due` |
| Validation reverted | `AA23 reverted` | `AA33 reverted` |
| Invalid signature | `AA24 signature error` | `AA34 signature error` |
| Used too much gas | `AA26 over verificationGasLimit` | `AA36 over paymasterVerificationGasLimit` (v0.9: `over pmVerificationGasLimit`) |
| Outside the block range | `AA27 outside valid block range` (v0.9) | `AA37 paymaster inval block range` (v0.9) |

And the rest of the ones you'll meet during validation:

| Code | Meaning | Versions |
|---|---|---|
| `AA10 sender already constructed` | `initCode` given, but the account already exists | v0.7, v0.8 |
| `AA13 initCode failed or OOG` | the factory call failed | all |
| `AA14 initCode must return sender` | the factory deployed to a different address | all |
| `AA15 initCode must create sender` | no code at the sender's address after deployment | all |
| `AA20 account not deployed` | no `initCode`, and no code at the sender's address | v0.8, v0.9 |
| `AA25 invalid account nonce` | wrong nonce for that key | all |
| `AA35 malformed paymaster data` | the paymaster's return data can't be decoded | v0.9 |
| `AA93 invalid paymasterAndData` | `paymasterAndData` shorter than 52 bytes | v0.7, v0.8 (v0.9: custom error `InvalidPaymasterData`) |
| `AA94 gas values overflow` | a gas value is above 120 bits | all |
| `AA99 initCode too small` | `initCode` shorter than an address | v0.8, v0.9 |

## 13. All Differences Between v0.7 and v0.9

Here are all the differences in the validation loop we came across, and the
version that introduced them:

| Change | Since |
|---|---|
| `getUserOpHash` is an EIP-712 hash | v0.8 |
| EIP-7702 accounts supported in `initCode` | v0.8 |
| Free memory pointer saved and restored around temporary allocations | v0.8 |
| `validateUserOp` and `validatePaymasterUserOp` called with low-level `call` | v0.8 |
| Malformed paymaster return data no longer reverts the whole bundle (`AA33`) | v0.8 |
| `AA20 account not deployed`, `AA99 initCode too small` | v0.8 |
| `validAfter` is exclusive (`<=` instead of `<`) | v0.8 |
| No unused-gas penalty below 40,000 unused gas (Loop 2) | v0.8 |
| `AA10` removed, existing accounts ignore `initCode` (`IgnoredInitCode` event) | v0.9 |
| Paymaster signature outside the UserOperation hash | v0.9 |
| Block-number validity ranges (`AA27`, `AA37`) | v0.9 |
| `AA35 malformed paymaster data` | v0.9 |
| Some string errors replaced by custom errors (e.g. `InvalidPaymasterData`) | v0.9 |

What did **not** change: the two-loop design, the prefund calculation, how
`missingAccountFunds` works, the 2D nonces, the gas guards, the layout of
`validationData`, and how `context` and `postOp` work.

## Conclusion

With that, I finally understand what the EntryPoint does with my paymaster's
return values:

* **The money is taken before my code runs.** The EntryPoint checks and charges
  my deposit for the worst-case cost, and then calls `validatePaymasterUserOp`.
  Whatever isn't used is refunded to my deposit in Loop 2.
* **`validationData` is three values in one.** A signature result and a time
  window. Invalid signatures are returned, not reverted, and the time window is
  checked by the EntryPoint, not by me.
* **`context` decides whether `postOp` is called.** Empty means no `postOp`. If I
  need `postOp`, I have to put everything it needs into `context`, and I need to
  be staked.
* **v0.7 vs v0.9 matters for paymasters.** Especially the separate paymaster
  signature and the block ranges in v0.9.

In the next post we'll put this into practice: a `SponsorPaymaster` in Solidity,
tested with Foundry, and a small Python service that signs sponsorship approvals
for our Safe's UserOperations.
