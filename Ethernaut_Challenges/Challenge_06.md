# Ethernaut Challenge 06 — Delegation

**Difficulty:** 6  
**Platform:** Ethernaut / OpenZeppelin

## Objective

The objective of this challenge is to become the owner of the `Delegation` contract by exploiting its fallback function and the use of `delegatecall`.

* * *

## What Was Provided?

The challenge provided two contracts:

- `Delegate`: Contains the `pwn()` function that changes the owner.
- `Delegation`: Contains a fallback function that uses `delegatecall` to execute code from the `Delegate` contract.

The important part of the `Delegation` contract was its fallback function:

```solidity
fallback() external {
    (bool result,) = delegate.delegatecall(msg.data);
    if (result) {
        this;
    } else {
        revert();
    }
}
```

* * *

## Approach

### 1. Understanding Function Selectors

I first understood how Solidity identifies functions using function selectors.

A function selector is the first 4 bytes of the Keccak-256 hash of a function's canonical signature.

For example, the function selector of:

```solidity
pwn()
```

is calculated using:

```solidity
bytes4(keccak256("pwn()"))
```

The first 4 bytes are enough for Solidity to identify the function.

### 2. Triggering the Fallback Function

The `Delegation` contract does not directly contain a `pwn()` function.

So, I created a transaction with calldata containing the first 4 bytes of the `pwn()` function selector.

Since the contract could not find a matching function, its fallback function was triggered.

### 3. Understanding the Delegate Call

Inside the fallback function, the contract executes:

```solidity
delegate.delegatecall(msg.data);
```

This forwards the calldata to the `Delegate` contract using `delegatecall`.

The `Delegate` contract contains:

```solidity
function pwn() public {
    owner = msg.sender;
}
```

Through `delegatecall`, the `pwn()` function executes using the storage context of the `Delegation` contract.

Therefore, the `owner` variable of the `Delegation` contract gets updated instead of the `Delegate` contract's owner variable.

### 4. Executing the Attack

I sent a transaction directly to the `Delegation` contract with the first 4 bytes of the `pwn()` function selector as calldata.

This triggered the fallback function, which forwarded the call to the `Delegate` contract using `delegatecall`.

As a result, `pwn()` executed in the storage context of the `Delegation` contract and changed its owner to my wallet address.

### 5. Verifying the Ownership

After executing the transaction, I called the `owner()` function of the `Delegation` contract.

I verified that my wallet address had become the new owner.

* * *

## What I Learned

### 1. Understanding Function Selectors

A function selector is the first 4 bytes of the Keccak-256 hash of a function's canonical signature.

It is used by Solidity to identify which function should be executed when a contract receives a call.

### 2. Understanding Fallback Functions

A fallback function is executed when a contract receives a call that does not match any existing function, or when calldata is empty and no receive function is present.

It is useful for handling unknown function calls and forwarding calls to other contracts.

### 3. Understanding `delegatecall`

`delegatecall` allows a contract to execute code from another contract while using its own storage context.

In this challenge:

- `Delegate` provides the code.
- `Delegation` provides the storage context.
- The `owner` variable is updated in the `Delegation` contract.

### 4. Why This Vulnerability Exists

The `Delegation` contract allows external input to be forwarded to another contract using `delegatecall`.

Since the delegated code can modify the calling contract's storage, an attacker can invoke functions that were not directly exposed by the calling contract.

This can lead to critical vulnerabilities, including unauthorized ownership changes.

* * *

## Challenge Completed

Successfully became the owner of the Delegation contract by triggering its fallback function with the `pwn()` function selector and exploiting `delegatecall`.
