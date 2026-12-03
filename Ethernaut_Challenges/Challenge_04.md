# Ethernaut Challenge 04 — Telephone

**Difficulty:** 4  
**Platform:** Ethernaut / OpenZeppelin

## Objective

The objective of this challenge is to become the owner of the `Telephone` contract.

The challenge involves understanding the difference between `tx.origin` and `msg.sender`.

* * *

## What Was Provided?

The challenge provided the `Telephone` contract.

The important part was the `changeOwner()` function:

```solidity
function changeOwner(address _owner) public {
    if (tx.origin != msg.sender) {
        owner = _owner;
    }
}
```

The owner can be changed only when `tx.origin` and `msg.sender` are different.

* * *

## Approach

### 1. Understanding `tx.origin` and `msg.sender`

Before creating the attacker contract, I understood the difference between these two variables:

- `tx.origin`: The externally owned account that originally initiated the transaction.
- `msg.sender`: The immediate account or contract that called the current function.

When a wallet directly calls another contract, both values are the same.

However, when a wallet calls an attacker contract, which then calls the Telephone contract, their values become different.

### 2. Creating the Attacker Contract

I created another contract named `counter` to interact with the original Telephone contract.

My attacker contract was:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract counter {
    Telephone tel;

    constructor(address addr) {
        tel = Telephone(addr);
        tel.changeOwner(msg.sender);
    }
}
```

### 3. Understanding How the Attack Works

I passed the address of the original Telephone contract to the attacker contract's constructor.

Inside the constructor:

```solidity
tel = Telephone(addr);
```

I created a reference to the original Telephone contract.

Then I called:

```solidity
tel.changeOwner(msg.sender);
```

This automatically called the `changeOwner()` function during deployment of my attacker contract.

The call flow was:

1. My wallet deployed the attacker contract.
2. The attacker contract called `changeOwner()` on the Telephone contract.
3. `tx.origin` remained my wallet address.
4. `msg.sender` became the attacker contract's address.

Therefore:

```solidity
tx.origin != msg.sender
```

evaluated to `true`.

The condition was satisfied, and the Telephone contract updated its owner to the address passed as `_owner`.

Since I passed `msg.sender` from the attacker's constructor, the new owner became my wallet address.

### 4. Verifying the Ownership

After deploying the attacker contract, I checked the `owner` variable of the original Telephone contract.

I successfully became the owner and completed the challenge.

* * *

## What I Learned

### 1. Difference Between `tx.origin` and `msg.sender`

- `tx.origin` always refers to the original externally owned account that initiated the transaction.
- `msg.sender` refers to the immediate caller of the current function.

Their values can be different when contracts interact with other contracts.

### 2. Why the Vulnerability Exists

The contract uses:

```solidity
if (tx.origin != msg.sender)
```

as an authorization condition.

This is unsafe because an attacker can create an intermediate contract to make the condition true and change the owner.

### 3. Why `tx.origin` Should Not Be Used for Authorization

Using `tx.origin` for authorization can expose contracts to phishing-style attacks.

A user might unknowingly interact with a malicious contract, which then calls another contract on the user's behalf.

The original contract may still see the user's wallet as `tx.origin`, even though the immediate caller is a different contract.

For authorization, `msg.sender` should generally be used with appropriate access-control checks.

* * *

## Challenge Completed

Successfully became the owner of the Telephone contract by exploiting the difference between `tx.origin` and `msg.sender` using an attacker contract.
