# Ethernaut Challenge 07 — Force

**Difficulty:** 7  
**Platform:** Ethernaut / OpenZeppelin

## Objective

The objective of this challenge is to send Ether to the `Force` contract, even though it does not have any payable functions or a mechanism to receive Ether.

* * *

## What Was Provided?

The challenge provided an almost empty contract:

```solidity
contract Force {
    /*
       MEOW ?
    */
}
```

The contract does not contain:
- A `receive()` function.
- A payable `fallback()` function.
- Any payable function to accept Ether.

Normally, sending Ether directly to this contract would fail.

* * *

## Approach

### 1. Understanding the Problem

I inspected the `Force` contract and noticed that it had no functions to receive Ether.

I needed another way to send Ether to the contract without calling a payable function on it.

### 2. Creating the Attacker Contract

I decided to use `selfdestruct()` to force Ether into the target contract.

I created the following attacker contract:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract forceattack {
    function force(address payable addr) public payable {
        selfdestruct(addr);
    }
}
```

### 3. Understanding `selfdestruct()`

The important line was:

```solidity
selfdestruct(addr);
```

The `selfdestruct()` operation transfers the remaining Ether balance of the calling contract to the specified address.

Unlike a normal Ether transfer, this mechanism does not require the receiving contract to implement a `receive()` or payable `fallback()` function.

### 4. Executing the Attack

I deployed the `forceattack` contract.

Then, through Remix IDE, I called the `force()` function by providing:

- The address of the Ethernaut `Force` contract.
- An Ether value to send along with the function call.

Since the function was payable, the Ether entered my attacker contract.

When `selfdestruct(addr)` executed, the Ether balance was transferred to the target `Force` contract.

### 5. Verifying the Balance

After executing the transaction, I checked the balance of the `Force` contract.

I verified that its balance had increased, even though it had no payable functions or receive mechanism.

* * *

## What I Learned

### 1. Understanding `selfdestruct()`

`selfdestruct()` is a Solidity operation that transfers the remaining Ether balance of a contract to a specified address.

It can transfer Ether even when the receiving contract does not have a `receive()` or payable `fallback()` function.

### 2. Ether Can Be Forced Into Contracts

A contract cannot assume that its balance will only increase through its own payable functions.

Ether can be transferred to a contract through mechanisms such as `selfdestruct()` without executing the receiving contract's code.

### 3. Why This Matters for Smart Contract Security

A contract should never assume that its Ether balance must match the amount recorded through its own deposit functions.

For example, relying on:

```solidity
require(address(this).balance == expectedBalance);
```

can be unsafe because Ether can arrive without going through the contract's normal deposit logic.

### 4. A Note About Modern Solidity

Since the Cancun upgrade, `selfdestruct()` generally no longer deletes a contract's code and storage when called on an existing contract. However, it still transfers the contract's remaining Ether balance to the specified address.

* * *

## Challenge Completed

Successfully forced Ether into the `Force` contract using `selfdestruct()` from an attacker contract, despite the target contract having no payable functions or receive mechanism.
