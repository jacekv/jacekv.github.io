---
layout: post
title: "Writing an ERC-4337 Paymaster: Sponsoring Gas in ETH and ERC-20"
description: "What a paymaster is, what it does, and how to write one: a sponsoring paymaster that pays the gas in ETH and an ERC-20 paymaster that lets the user pay in tokens, built on EntryPoint v0.9 and tested with Foundry."
tags: Ethereum Solidity ERC-4337 Account-Abstraction Paymaster Foundry
---

# Writing an ERC-4337 Paymaster: Sponsoring Gas in ETH and ERC-20

In the [last post]({% post_url 2026-12-09-Inside-The-EntryPoint-Validation-Loop %})
we went through the validation loop of the EntryPoint, to understand what it does
with a paymaster's return values. Now it's time to actually write one. Two, in
fact:

* A **`SponsorPaymaster`**: it pays the gas for the user, in ETH. The user pays
  nothing.
* An **`ERC20Paymaster`**: it pays the gas in ETH too, but charges the user in an
  ERC-20 token, e.g. USDC.

Both only pay for UserOperations that our backend has approved with a signature,
so they share most of their code.

We'll build them on **EntryPoint v0.9**. The last post mostly used v0.7, but v0.9
adds a separate paymaster signature, which makes the signing flow a lot simpler.
We'll see why below. Everything is tested with Foundry: locally with the
`SimpleAccount` from the eth-infinitism repository, and on a Sepolia fork with a
Safe.

## Table of contents

1. [What Is a Paymaster?](#1-what-is-a-paymaster)
2. [Setting Up the Project](#2-setting-up-the-project)
3. [Designing paymasterAndData](#3-designing-paymasteranddata)
4. [The Shared Part: SignedPaymaster](#4-the-shared-part-signedpaymaster)
5. [Paymaster 1: SponsorPaymaster](#5-paymaster-1-sponsorpaymaster)
6. [Paymaster 2: ERC20Paymaster](#6-paymaster-2-erc20paymaster)
7. [The First UserOperation Can't Pay in Tokens](#7-the-first-useroperation-cant-pay-in-tokens)
8. [Testing With Foundry](#8-testing-with-foundry)
9. [Before Going Live: Deposit, Stake and Bundler Rules](#9-before-going-live-deposit-stake-and-bundler-rules)
10. [Conclusion](#conclusion)

## 1. What Is a Paymaster?

In ERC-4337, every UserOperation has to be paid for. The bundler pays the gas of
the `handleOps` transaction, and the EntryPoint makes sure it gets that money
back. By default, the money comes from the **account** itself: the EntryPoint
takes it from the account's deposit, and the account tops up that deposit
during `validateUserOp`.

That's a problem for new users. A freshly created account has no ETH, so it
can't pay for anything. Not even for its own deployment.

A **paymaster** is a contract that pays instead of the account. If a
UserOperation names a paymaster in `paymasterAndData`, the EntryPoint:

1. takes the maximum possible cost from the **paymaster's** deposit instead of the
   account's,
2. asks the paymaster whether it agrees to pay, by calling
   `validatePaymasterUserOp`,
3. executes the UserOperation,
4. calls the paymaster's `postOp` with the real cost, if the paymaster asked for
   it,
5. refunds whatever wasn't used to the paymaster's deposit.

```markdown
                    ┌───────────────────────────── EntryPoint.handleOps ───────────────────────────────┐
                    │                                                                                  │
UserOperation ────► │  Loop 1: validate                         Loop 2: execute                        │
                    │  ┌────────────────────────────────┐       ┌────────────────────────────────────┐ │
                    │  │ account.validateUserOp         │       │ account executes callData          │ │
                    │  │ charge paymaster deposit       │       │ paymaster.postOp(context, cost)    │ │
                    │  │ paymaster.validatePaymaster... │ ────► │   (only if context is not empty)   │ │
                    │  │   returns context, validation  │       │ refund unused gas to the deposit   │ │
                    │  └────────────────────────────────┘       └────────────────────────────────────┘ │
                    └──────────────────────────────────────────────────────────────────────────────────┘
```

So a paymaster is a contract with two functions:

```solidity
interface IPaymaster {
    function validatePaymasterUserOp(
        PackedUserOperation calldata userOp,
        bytes32 userOpHash,
        uint256 maxCost
    ) external returns (bytes memory context, uint256 validationData);

    function postOp(
        PostOpMode mode,
        bytes calldata context,
        uint256 actualGasCost,
        uint256 actualUserOpFeePerGas
    ) external;
}
```

* **`validatePaymasterUserOp`** decides whether to pay. It gets the
  UserOperation, its hash and `maxCost`, the amount that was just locked from
  the paymaster's deposit. It returns a `validationData` (signature result and
  time window) and a `context` for later.
* **`postOp`** runs after the UserOperation was executed, with the `context` and
  the actual gas cost. It's only called if `context` is not empty.

What the paymaster does in between is up to you. Some common types:

| Type | Who pays in the end | How it decides |
|---|---|---|
| **Sponsoring / verifying** | the paymaster's operator (an app, a wallet) | an off-chain service signs the UserOperations it wants to sponsor |
| **ERC-20** | the user, in a token | the user has enough tokens and approved the paymaster |
| **On-chain rules** | the operator | e.g. only calls to a specific contract, or N free UserOperations per account |

We'll build the first two. Both are **verifying** paymasters: they only pay if
our backend has signed the UserOperation. That gives the backend full control
(rate limits, KYC, which contracts can be called) without putting any of that
logic on-chain.

## 2. Setting Up the Project

A plain Foundry project, with the dependencies installed through Soldeer:

```shell
forge init paymaster_example
cd paymaster_example
forge soldeer init
forge soldeer install eth-infinitism-account-abstraction~0.9.0
forge soldeer install @openzeppelin-contracts~5.7.0
```

The eth-infinitism repository comes with a `BasePaymaster` that does the
boring parts for us:

```solidity
abstract contract BasePaymaster is IPaymaster, Stakeable {
    IEntryPoint internal immutable _entryPoint;

    constructor(IEntryPoint __entryPoint, address owner) Ownable(owner) {
        _validateEntryPointInterface(__entryPoint);
        _entryPoint = __entryPoint;
    }

    function validatePaymasterUserOp(
        PackedUserOperation calldata userOp,
        bytes32 userOpHash,
        uint256 maxCost
    ) external override returns (bytes memory context, uint256 validationData) {
        _requireFromEntryPoint();
        return _validatePaymasterUserOp(userOp, userOpHash, maxCost);
    }

    function postOp(...) external override {
        _requireFromEntryPoint();
        _postOp(mode, context, actualGasCost, actualUserOpFeePerGas);
    }

    function _postOp(...) internal virtual {
        // subclass must override this method if validatePaymasterUserOp returns a context
        revert MustOverride();
    }

    function deposit() public payable {
        entryPoint().depositTo{value: msg.value}(address(this));
    }

    function withdrawTo(address payable withdrawAddress, uint256 amount) public onlyOwner {
        entryPoint().withdrawTo(withdrawAddress, amount);
    }
    // ...
}
```

What we get:

* **Only the EntryPoint can call us.** Otherwise anyone could call `postOp` with
  a made-up context.
* **`deposit()` and `withdrawTo()`** for the paymaster's deposit at the EntryPoint,
  and **`addStake()`, `unlockStake()` and `withdrawStake()`** from `Stakeable`. All
  withdrawals are owner-only.
* **A version check.** The constructor asks the EntryPoint, via
  ERC-165,
  whether it supports the v0.9 `IEntryPoint` interface. So you can't
  accidentally deploy a v0.9 paymaster against a v0.7 EntryPoint (or against
  `address(0)`).

We only have to implement `_validatePaymasterUserOp`, and `_postOp` if we need
it.

## 3. Designing paymasterAndData

Before writing any code, we need to decide what goes into `paymasterAndData`.
The first 52 bytes are fixed by the EntryPoint: the paymaster's address and two
gas limits. Everything after that is ours.

Our paymasters need:

* a **time window** (`validUntil`, `validAfter`), so a signed approval can't be
  used forever,
* for the ERC-20 paymaster, a **quote**: which token, and at which exchange rate,
* the **signature** of our backend.

```text
 paymasterAndData
┌───────────┬─────────────────┬──────────────────┬────────────┬────────────┬───────────┬───────────┬────────────┬───────────┐
│ paymaster │ pmVerification  │ pmPostOp         │ validUntil │ validAfter │ quote     │ paymaster │ sigLength  │ magic     │
│ (20)      │ GasLimit (16)   │ GasLimit (16)    │ (6)        │ (6)        │ (0 or 52) │ signature │ (2)        │ (8)       │
└───────────┴─────────────────┴──────────────────┴────────────┴────────────┴───────────┴───────────┴────────────┴───────────┘
 └──────────── header, fixed by the EntryPoint ─┘ └──────── our data, signed ──────────┘ └──── v0.9 signature suffix ─────┘
```

### What does the backend sign?

The obvious choice is the **`userOpHash`**, the same hash the account signs. It
covers the sender, the nonce, the `callData`, all gas limits and fees, the
EntryPoint and the chain ID. And since it also covers `paymasterAndData`, it
covers our time window and our quote. If anyone changes anything after the
backend signed, the signature is invalid.

But there's a chicken-and-egg problem. If the hash covers `paymasterAndData`, it
covers the paymaster's signature as well. You can't put a signature into the
data it signs.

In **v0.7**, the usual way around it is a custom hash: the paymaster hashes all
UserOperation fields itself, but leaves out its own signature. The reference
`VerifyingPaymaster` has a `getHash` function for that. It works, but you need
to keep that function in sync with the UserOperation format, and the user has
to sign **after** the paymaster, because the user's hash includes the paymaster's
signature.

**v0.9** solves it in the EntryPoint. If `paymasterAndData` ends with the magic
value `0x22e325a297439656`, the EntryPoint reads the 2 bytes before it as the
signature's length, and **leaves the signature and its length out of the
`userOpHash`**. The magic itself is still hashed. So:

* the paymaster can sign the normal `userOpHash`,
* the user and the paymaster can sign in any order, or in parallel,
* the user's signature still commits to "a paymaster signature will be
  attached", because the magic is part of the hash.

That's why we're on v0.9.

## 4. The Shared Part: SignedPaymaster

Both paymasters check the same signature over the same layout. The only
difference is the length of the quote: 0 bytes for the sponsor, 52 bytes for the
ERC-20 paymaster. So the common part goes into an abstract contract:

```solidity
abstract contract SignedPaymaster is BasePaymaster {
    uint256 private constant VALID_UNTIL_OFFSET = PAYMASTER_DATA_OFFSET; // 52
    uint256 private constant VALID_AFTER_OFFSET = VALID_UNTIL_OFFSET + 6;
    uint256 private constant QUOTE_OFFSET = VALID_AFTER_OFFSET + 6;

    address public verifyingSigner;

    error ZeroAddress();
    error PaymasterDataTooShort(uint256 length);

    constructor(IEntryPoint _entryPoint, address _owner, address _verifyingSigner)
        BasePaymaster(_entryPoint, _owner)
    {
        if (_verifyingSigner == address(0)) revert ZeroAddress();
        verifyingSigner = _verifyingSigner;
    }

    function setVerifyingSigner(address _newVerifyingSigner) external onlyOwner {
        if (_newVerifyingSigner == address(0)) revert ZeroAddress();
        verifyingSigner = _newVerifyingSigner;
    }

    function _validateSignedData(bytes calldata paymasterAndData, bytes32 userOpHash, uint256 quoteLength)
        internal
        view
        returns (bytes calldata quote, uint256 validationData)
    {
        uint256 sigLength = UserOperationLib.getPaymasterSignatureLength(paymasterAndData);
        uint256 signedDataEnd = sigLength == 0
            ? paymasterAndData.length
            : paymasterAndData.length - sigLength - UserOperationLib.PAYMASTER_SUFFIX_LEN;
        uint256 quoteEnd = QUOTE_OFFSET + quoteLength;
        if (signedDataEnd < quoteEnd) {
            revert PaymasterDataTooShort(paymasterAndData.length);
        }

        uint48 validUntil = uint48(bytes6(paymasterAndData[VALID_UNTIL_OFFSET:VALID_AFTER_OFFSET]));
        uint48 validAfter = uint48(bytes6(paymasterAndData[VALID_AFTER_OFFSET:QUOTE_OFFSET]));
        quote = paymasterAndData[QUOTE_OFFSET:quoteEnd];
        // Empty if no suffix is present -> tryRecover fails -> sigFailed
        bytes calldata signature = UserOperationLib.getPaymasterSignatureWithLength(paymasterAndData, sigLength);

        // tryRecover: a malformed signature must yield sigFailed, not a revert (keeps gas estimation working)
        (address recoveredSigner, ECDSA.RecoverError err,) =
            ECDSA.tryRecoverCalldata(MessageHashUtils.toEthSignedMessageHash(userOpHash), signature);
        bool sigFailed = err != ECDSA.RecoverError.NoError || recoveredSigner != verifyingSigner;

        validationData = _packValidationData(sigFailed, validUntil, validAfter);
    }
}
```

Let's go through it.

1. **Find the signature.** `getPaymasterSignatureLength` from the library checks
   for the magic at the end and returns the signature's length, or `0` if
   there's no magic. That tells us where our signed data ends.
2. **Check the length.** If the data is too short for the timestamps and the
   quote, we revert with `PaymasterDataTooShort`. That's a malformed
   UserOperation, not a wrong signature, so a revert is fine here. The
   EntryPoint reports it as `AA33 reverted`.
3. **Read the fields.** Slicing `calldata` is cheap, and returning `quote` as
   `bytes calldata` means nothing is copied to memory.
4. **Recover the signer.** We sign the `userOpHash` with the `eth_sign` prefix
   (`toEthSignedMessageHash`). That way the backend can use any normal
   `personal_sign` or `signMessage` call, which is also what a KMS-based signer
   usually gives you.

There are two things worth looking at more closely.

### Don't revert on a bad signature

We use `tryRecover`, not `recover`. `recover` reverts on a malformed signature,
for example an empty one. `tryRecover` returns an error instead, and we turn any
failure into `sigFailed = true`.

The reason is **gas estimation**, as we saw in the last post. Wallets simulate a
UserOperation with a dummy signature to estimate its gas. If the paymaster
reverted on the dummy signature, the simulation would stop early and the
estimate would be wrong. So a wrong or missing signature is **returned**, and
the EntryPoint reverts with `AA34 signature error`.

### Don't check the time window yourself

We never compare `validUntil` with `block.timestamp`. We pack the window into
`validationData` with the library's `_packValidationData` and let the EntryPoint
check it. That's `AA32 paymaster expired or not due` if it's out of range. Reading
`block.timestamp` during validation is banned by the bundler rules anyway
(ERC-7562, rule `OP-011`).

## 5. Paymaster 1: SponsorPaymaster

With `SignedPaymaster` in place, the sponsoring paymaster is almost nothing:

```solidity
/// @notice Pays the full gas cost of any user operation the verifying signer has approved.
/// @dev paymasterAndData: header (52) | validUntil (6) | validAfter (6) | paymaster signature suffix
contract SponsorPaymaster is SignedPaymaster {
    constructor(IEntryPoint _entryPoint, address _owner, address _verifyingSigner)
        SignedPaymaster(_entryPoint, _owner, _verifyingSigner)
    {}

    function _validatePaymasterUserOp(PackedUserOperation calldata userOp, bytes32 userOpHash, uint256)
        internal
        view
        override
        returns (bytes memory context, uint256 validationData)
    {
        (, validationData) = _validateSignedData(userOp.paymasterAndData, userOpHash, 0);
        // Empty context: nothing to settle afterwards, so postOp is never called
        return ("", validationData);
    }
}
```

* **Quote length `0`**: there's nothing to quote. The backend only says "yes, we
  pay for this".
* **Empty `context`**: there is nothing to settle after execution, so `postOp`
  is never called. That saves gas, and it means `paymasterPostOpGasLimit` in
  `paymasterAndData` can be `0`.
* **`maxCost` is ignored.** The EntryPoint already locked `maxCost` from our
  deposit before calling us (or failed with `AA31 paymaster deposit too low`). If
  you want a cap per UserOperation, this is where you'd check it. Here, the
  backend decides.

That's the whole contract. In the test, a brand-new `SimpleAccount` with 0 ETH
gets deployed and makes a call in the same UserOperation, for 353,805 gas. All
of it paid from the paymaster's deposit.

## 6. Paymaster 2: ERC20Paymaster

The ERC-20 paymaster still pays the EntryPoint in ETH. But it gets paid back by
the user, in a token. That raises two questions: **at which price**, and **when
do we take the tokens?**

### Design choices

| Question | Picked | Alternative |
|---|---|---|
| Price | **Signed quote.** The backend puts `token` and `tokenPerEth` into `paymasterAndData` and signs it together with the time window. No oracle, deterministic tests. Users have to trust the backend's rate, but they see it before signing. | **On-chain oracle** (e.g. Chainlink). No backend needed, but reading another contract during validation needs a stake, and there are few feeds on testnets. |
| Charging | **Pre-charge and refund.** Take the maximum cost in tokens during validation, refund the unused part in `postOp`. The paymaster can never end up unpaid. | **Charge in `postOp` only.** The user could approve in the same UserOperation, but if their `callData` spends the tokens or revokes the approval, `postOp` fails and the paymaster has paid for nothing. |

The second one is the important one. Remember that the EntryPoint takes the gas
from the paymaster's deposit no matter what. If we only charged the user in
`postOp`, the user could empty their token balance in `callData`, and we would
pay for their UserOperation. Taking the tokens **during validation**, before
`callData` runs, closes that hole.

### The quote

The quote is 52 bytes: the token's address (20) and `tokenPerEth` (32).
`tokenPerEth` is the amount of **token base units per 1 ETH**. For USDC with 6
decimals and 1 ETH = 3,000 USDC, that's `3_000e6`. That way the contract doesn't
need to know the token's decimals at all. If you want a markup, put it into the
rate.

### Validation: pre-charge the maximum

```solidity
contract ERC20Paymaster is SignedPaymaster {
    using SafeERC20 for IERC20;
    using UserOperationLib for PackedUserOperation;

    uint256 private constant QUOTE_LENGTH = 52; // token (20) | tokenPerEth (32)
    uint256 private constant WEI_PER_ETH = 1 ether;

    function _validatePaymasterUserOp(PackedUserOperation calldata userOp, bytes32 userOpHash, uint256 maxCost)
        internal
        override
        returns (bytes memory context, uint256 validationData)
    {
        bytes calldata quote;
        (quote, validationData) = _validateSignedData(userOp.paymasterAndData, userOpHash, QUOTE_LENGTH);
        IERC20 token = IERC20(address(bytes20(quote[:20])));
        uint256 tokenPerEth = uint256(bytes32(quote[20:]));

        uint256 maxTokenCost = _convertToToken(maxCost, tokenPerEth);
        // Charged even if the signature check failed: the EntryPoint then rejects the whole operation anyway,
        // and doing the transfer keeps gas estimation with a dummy signature accurate.
        token.safeTransferFrom(userOp.sender, address(this), maxTokenCost);

        context = abi.encode(userOp.sender, token, tokenPerEth, maxTokenCost, userOp.unpackPostOpGasLimit());
    }

    /// @dev Rounds up, so the paymaster never charges less than the quoted rate.
    function _convertToToken(uint256 weiAmount, uint256 tokenPerEth) private pure returns (uint256) {
        return Math.mulDiv(weiAmount, tokenPerEth, WEI_PER_ETH, Math.Rounding.Ceil);
    }
}
```

1. **Check the signature and read the quote**, exactly like the sponsor, just
   with a quote length of 52.
2. **Convert `maxCost` to tokens.** `maxCost` is what the EntryPoint just locked
   from our deposit: all gas limits added up, times `maxFeePerGas`. The
   conversion rounds **up**, so rounding never works against the paymaster.
3. **Take the tokens.** `transferFrom` the account to the paymaster. This needs
   an approval from the account (more on that in
   [section 7](#7-the-first-useroperation-cant-pay-in-tokens)).
4. **Remember what `postOp` needs.** `postOp` doesn't get the UserOperation, only
   the `context`. So everything goes in there: who paid, which token, at which
   rate, how much was taken, and the `postOp` gas limit (we'll see why in a
   moment).

Notice that the tokens move **before** the EntryPoint looks at the signature
result. That's on purpose. If the signature is wrong, the EntryPoint reverts the
whole UserOperation anyway, including the transfer. And doing the transfer
either way keeps the gas estimate with a dummy signature accurate.

A side effect that confused me in the tests: if the account doesn't have enough
tokens, or didn't approve enough, the transfer reverts, and you get
`AA33 reverted`, not `AA34 signature error`. The transfer fails before the
EntryPoint gets to the signature.

### postOp: charge the real cost and refund the rest

```solidity
function _postOp(PostOpMode, bytes calldata context, uint256 actualGasCost, uint256 actualUserOpFeePerGas)
    internal
    override
{
    (address sender, IERC20 token, uint256 tokenPerEth, uint256 maxTokenCost, uint256 postOpGasLimit) =
        abi.decode(context, (address, IERC20, uint256, uint256, uint256));

    // actualGasCost doesn't include this postOp yet. Charging its whole gas limit covers the postOp, the
    // EntryPoint's penalty on its unused gas and the EntryPoint's own overhead, as long as the limit leaves
    // some headroom over what postOp uses.
    uint256 tokenCost = Math.min(
        _convertToToken(actualGasCost + postOpGasLimit * actualUserOpFeePerGas, tokenPerEth), maxTokenCost
    );
    if (tokenCost < maxTokenCost) {
        token.safeTransfer(sender, maxTokenCost - tokenCost);
    }
    emit GasPaidInToken(sender, token, tokenCost, tokenPerEth);
}
```

`postOp` gets the real cost and pays back the difference. We ignore the `mode`
on purpose: `postOp` is also called when the user's `callData` reverted
(`opReverted`), and in that case we paid the gas just the same. So the user pays
too.

The tricky part is **what `actualGasCost` contains**. It's the cost so far,
including the EntryPoint's 10% penalty on unused **call** gas. But it doesn't
include:

* the gas of `postOp` itself (it can't, `postOp` is still running),
* the 10% penalty on unused **postOp** gas,
* a bit of EntryPoint overhead around the `postOp` call.

All three are paid from our deposit afterwards. If we charged only
`actualGasCost`, we would lose a little on every UserOperation. So we charge
the **whole `postOpGasLimit`** on top. As long as the limit leaves some headroom
over what `postOp` really uses, that covers all three.

### The numbers

Here's the success test: 1 ETH = 3,000 tokens, a `postOpGasLimit` of 60,000, a
`maxFeePerGas` of 2 gwei. On the local chain the base fee is 0, so the effective
gas price is the 1 gwei priority fee.

| | Gas | Tokens |
|---|---|---|
| Pre-charged in validation (all gas limits x 2 gwei) | 1,460,000 | 8.76 |
| `actualGasCost` passed to `postOp` | 393,082 | |
| Charged to the account (+ 60,000 `postOpGasLimit`) | 453,082 | 1.359 |
| What the paymaster actually paid (`UserOperationEvent.actualGasCost`) | 410,434 | 1.231 |

`postOp` itself used about 10,600 gas. So charging the full 60,000 leaves the
paymaster about 10% above its real cost, and the account got 7.40 tokens back.

The first row deserves a second look: **the account needs more than six times
the real cost in its balance**, just for the pre-charge. The pre-charge assumes
every gas limit is used up at the maximum fee. Tight gas limits mean a smaller
pre-charge.

Finally, the paymaster collects tokens, so the owner needs a way to get them
out:

```solidity
function withdrawToken(IERC20 token, address to, uint256 amount) external onlyOwner {
    token.safeTransfer(to, amount);
}
```

## 7. The First UserOperation Can't Pay in Tokens

This one took me a while to see. The `ERC20Paymaster` needs an **approval** from
the account **before** validation runs. But:

* A **new account** doesn't exist yet. It can't approve anything.
* **Approving in the same UserOperation is too late.** The approval would be in
  `callData`, and `callData` runs in Loop 2, after validation.
* **EIP-2612 `permit` doesn't help either.** Many tokens (e.g. OpenZeppelin's
  `ERC20Permit`) only accept plain ECDSA signatures from EOAs. Tokens that do
  support smart accounts check the signature with ERC-1271 on the account, and
  the account doesn't exist yet.

So the first UserOperation of an account can't be paid in tokens. The natural
flow uses **both** paymasters:

```text
 UserOperation 1 (SponsorPaymaster)               UserOperation 2, 3, ... (ERC20Paymaster)
┌──────────────────────────────────────┐          ┌──────────────────────────────────────┐
│ initCode: deploy the account         │          │ validation: transferFrom max cost    │
│ callData: token.approve(erc20pm, ∞)  │  ─────►  │ callData:   whatever the user wants  │
│ gas: paid by us                      │          │ postOp:     refund unused tokens     │
└──────────────────────────────────────┘          └──────────────────────────────────────┘
```

Sponsoring one UserOperation per user is cheap, and after that the user pays for
themselves.

## 8. Testing With Foundry

The paymasters are small. Most of the work went into the tests. I wanted to run
the same scenarios against:

* two paymasters (`SponsorPaymaster`, `ERC20Paymaster`),
* two accounts (`SimpleAccount`, Safe),
* two environments (a local EntryPoint, the real v0.9 EntryPoint on a Sepolia fork).

### One base, three kinds of hooks

`PaymasterScenarios` is an abstract test contract that holds the shared tests
and the helpers to build, sign and send a UserOperation. Everything that
differs is an abstract hook:

```solidity
abstract contract PaymasterScenarios is Test {
    // Where the EntryPoint comes from
    function _setUpEntryPoint() internal virtual returns (IEntryPoint);

    // The account
    function _setUpAccount() internal virtual;
    function _accountAddress() internal view virtual returns (address);
    function _accountInitCode() internal view virtual returns (bytes memory);
    function _encodeAccountCall(address to, bytes memory data) internal view virtual returns (bytes memory);
    function _signAsAccountOwner(PackedUserOperation memory op) internal view virtual;

    // The paymaster
    function _deployPaymaster() internal virtual returns (SignedPaymaster);
    function _encodeQuote() internal view virtual returns (bytes memory);
    function _paymasterPostOpGasLimit() internal pure virtual returns (uint128);
    function _setUpPaymasterPayment() internal virtual;
    // ...
}
```

Each hook is implemented by exactly one small abstract contract, and a test is
just a combination of three:

```solidity
contract SponsorPaymasterSimpleAccountLocalTest is LocalEntryPoint, SimpleAccountScenarios, SponsorPaymasterScenarios {}

contract ERC20PaymasterSimpleAccountLocalTest is LocalEntryPoint, SimpleAccountScenarios, ERC20PaymasterScenarios {}

contract SponsorPaymasterSafeSepoliaTest is SepoliaFork, SafeAccountScenarios, SponsorPaymasterScenarios {}
```

The accounts sign differently, which is exactly what the hooks hide:

* **`SimpleAccount`** signs the raw `userOpHash`, without the `eth_sign` prefix.
* **Safe** (with Candide's `Safe4337MultiChainSignatureModule`, the Safe module
  for v0.9) signs its own EIP-712 `SafeOp` hash, which also leaves out the
  paymaster signature.
* **Our paymaster** signs the `userOpHash` with the `eth_sign` prefix.

One thing to watch out for: a hook must be implemented in **exactly one** base. If
you add a default body in `PaymasterScenarios` and override it in a subclass,
Solidity sees two implementations and the combined test contract doesn't
compile.

### Building and signing a UserOperation

```solidity
function _buildSignedUserOp(uint48 validUntil, uint48 validAfter)
    internal
    view
    returns (PackedUserOperation memory op)
{
    op = _buildUserOp(validUntil, validAfter);
    op.paymasterAndData = _encodePaymasterAndData(validUntil, validAfter, _signAsPaymaster(op, verifyingSignerKey));
    _signAsAccountOwner(op);
}
```

`_buildUserOp` puts a **placeholder** signature of 65 zero bytes into
`paymasterAndData`, with the length and the magic. Since v0.9 leaves the
signature out of the `userOpHash`, the hash is the same with the placeholder and
with the real signature. So we can compute the hash, sign it as the paymaster,
swap in the real signature, and the hash still matches. Then the account owner
signs.

The paymaster side of the signing is short:

```solidity
function _signAsPaymaster(PackedUserOperation memory op, uint256 signerKey) internal view returns (bytes memory) {
    bytes32 ethSignedHash = MessageHashUtils.toEthSignedMessageHash(entryPoint.getUserOpHash(op));
    (uint8 v, bytes32 r, bytes32 s) = vm.sign(signerKey, ethSignedHash);
    return abi.encodePacked(r, s, v);
}
```

And sending it:

```solidity
function _handleOp(PackedUserOperation memory op) internal {
    PackedUserOperation[] memory ops = new PackedUserOperation[](1);
    ops[0] = op;
    // handleOps only accepts calls straight from an EOA (tx.origin == msg.sender)
    vm.prank(bundler, bundler);
    entryPoint.handleOps(ops, bundler);
}
```

Note the two arguments to `vm.prank`. The second one sets `tx.origin`. The
EntryPoint only accepts `handleOps` from an EOA, so with a plain
`vm.prank(bundler)` it reverts.

### What the tests cover

Most tests are failure paths, each with the error the EntryPoint should give:

| Scenario | Expected |
|---|---|
| A brand-new account with 0 ETH is deployed and calls a contract | success, account still has 0 ETH |
| Signed by the wrong key | `AA34 signature error` |
| No paymaster signature at all | `AA34 signature error` |
| `callData` changed after the paymaster signed | `AA34 signature error` |
| `validUntil` changed after the paymaster signed | `AA34 signature error` |
| `validUntil` in the past / `validAfter` in the future | `AA32 paymaster expired or not due` |
| `paymasterAndData` without timestamps | `AA33 reverted` with `PaymasterDataTooShort` |
| Paymaster has no deposit | `AA31 paymaster deposit too low` |
| *ERC-20:* token or rate changed after the paymaster signed | `AA34 signature error` |
| *ERC-20:* quote missing | `AA33 reverted` with `PaymasterDataTooShort` |
| *ERC-20:* allowance or balance one unit too low | `AA33 reverted` with the token's error |
| *ERC-20:* charges at least what the paymaster paid, refunds the rest | success |

### Gotcha: never send anything from a counterfactual address

For the ERC-20 tests, the account needs to approve the paymaster before the
first UserOperation. My first attempt:

```solidity
// Don't do this
vm.prank(accountAddress);
token.approve(address(paymaster), type(uint256).max);
```

The result: `AA13 initCode failed or OOG`, and deep in the trace a
`CreateCollision`. The pranked call counts as a transaction from that address
and bumps its **nonce**. CREATE2 refuses to deploy to an address with a nonce, so
the account could never be created there. (On a real chain this can't happen,
since nobody has the key for that address. In Foundry it's one `prank` away.)

The fix is to write the allowance straight into the token's storage:

```solidity
tokenStorage.target(address(token))
    .sig(IERC20.allowance.selector)
    .with_key(_accountAddress())
    .with_key(address(paymaster))
    .checked_write(type(uint256).max);
```

### Running them

```shell
# local, also what CI runs
forge test --no-match-path "test/fork/*"

# Sepolia fork, against the canonical EntryPoint v0.9
SEPOLIA_RPC_URL=<url> forge test --match-path "test/fork/*" -vv
```

Safe only runs on the fork: deploying it locally would need the Safe and Candide
sources, and the module's fixed `pragma 0.8.28` doesn't go with the rest of the
project.

## 9. Before Going Live: Deposit, Stake and Bundler Rules

The tests call `handleOps` directly. A real bundler does more: before it accepts
a UserOperation, it simulates the validation and checks it against the
validation rules in [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562). The fork
tests don't apply these rules, so here is what they mean for our paymasters.

### Deposit

The paymaster needs ETH **deposited at the EntryPoint**, not sent to the
paymaster contract:

```solidity
paymaster.deposit{value: 1 ether}();
```

Without it, every UserOperation fails with `AA31 paymaster deposit too low`.

### Storage access

During validation, an **unstaked** entity may only touch the account's own
storage, and storage in other contracts that is "associated" with the account
(rules `STO-010`, `STO-021`, `STO-022`). Reading **its own** storage requires a
stake (`STO-031`).

Our `SignedPaymaster` reads `verifyingSigner`, a storage variable. So as written,
**even the `SponsorPaymaster` needs a stake**. There are two ways out:

* **Stake the paymaster** (see below).
* **Make the signer `immutable`.** Immutables are part of the bytecode, not
  storage, so reading them is always fine. That's what the reference
  `VerifyingPaymaster` (in the eth-infinitism v0.7 samples) does. The price: you
  can't rotate the signer without deploying a new paymaster.

### Context

ERC-7562 is even more direct about the ERC-20 paymaster: **an unstaked paymaster
may not return a context** (`EREP-050`). Our `ERC20Paymaster` returns one, so it
**must** be staked. Its `transferFrom` also writes the paymaster's own token
balance, which is storage associated with the paymaster, not with the account.
That needs a stake too (`STO-032`).

### Staking

`BasePaymaster` already has it:

```solidity
paymaster.addStake{value: stakeAmount}(unstakeDelaySec);
```

ERC-7562 defines a staked entity as one with at least `MIN_STAKE_VALUE` locked
and an unstake delay of at least `MIN_UNSTAKE_DELAY`, which is 1 day.
`MIN_STAKE_VALUE` is set per chain by the bundlers. The stake is never spent on
gas. It's collateral: in exchange, bundlers give a staked entity more freedom
during validation and track its reputation instead of limiting it up front. To
get it back: `unlockStake()`,
wait for the delay, then `withdrawStake()`.

| | Deposit | Stake |
|---|---|---|
| Needed by | both paymasters | `ERC20Paymaster` always; `SponsorPaymaster` while the signer is in storage |
| Added with | `deposit()` | `addStake(unstakeDelaySec)` |
| Spent on gas? | yes | never |

I haven't sent these paymasters through a real bundler yet. That's the next
step.

## Conclusion

Writing a paymaster turned out to be less about the paymaster and more about
understanding what happens around it:

* **A paymaster is two functions.** `validatePaymasterUserOp` decides whether to
  pay; `postOp` settles afterwards, and only runs if `context` is not empty.
  `BasePaymaster` takes care of the rest.
* **Let the backend decide, let the EntryPoint enforce.** Sign the `userOpHash`,
  return a bad signature instead of reverting, and put the time window into
  `validationData`.
* **v0.9's paymaster signature makes signing simple.** The paymaster signs the
  same `userOpHash` as the user, in any order.
* **An ERC-20 paymaster has to take the tokens before execution.** Pre-charge
  the maximum during validation and refund in `postOp`. And charge the whole
  `postOpGasLimit`, because `actualGasCost` doesn't include `postOp` yet.
* **The first UserOperation can't pay in tokens.** Sponsor it, approve in it,
  and let the user pay from then on.
* **The tests aren't the bundler.** Check the ERC-7562 rules: stake, or keep
  validation away from your own storage.

In the next post we'll take these paymasters to a real bundler on Sepolia, with
a small service that signs the sponsorship approvals.
