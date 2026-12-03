# Ethernaut Challenge 02 — Fallout

Difficulty: 2 Platform: Ethernaut / OpenZeppelin

## Objective

The objective of this challenge was to become the owner of the deployed smart contract.

* * *

## What Was Provided?

The challenge provided a deployed smart contract with several functions and properties, including:

```javascript
player
contract.owner()
contract.Fal1out()
contract.allocate()
contract.collectAllocations()
contract.allocatorBalance()
```

These functions helped me inspect the contract and understand how ownership was managed.

* * *

## Initial Inspection

First, I inspected the deployed contract and its available functions.

While going through the contract, I noticed something suspicious about the function named `Fal1out()`.

The function name looked similar to the contract's constructor name, but it contained the digit `1` instead of the letter `l`.

This naming mistake caught my attention.

* * *

## Approach

### Step 1 — Identify the Naming Mistake

In older versions of Solidity, constructors were defined using a function with the same name as the contract.

However, the contract had a naming mismatch.

The function was named:

```solidity
function Fal1out() public payable {
    owner = msg.sender;
}
```

Because of the naming mistake, Solidity treated `Fal1out()` as a normal public function instead of a constructor.

This meant that anyone could call it.

### Step 2 — Call Fal1out()

Since the function was publicly accessible, I directly called it through the Ethernaut console:

```javascript
await contract.Fal1out()
```

The function executed successfully and assigned ownership to my player address.

### Step 3 — Verify Ownership

I checked the owner again:

```javascript
await contract.owner()
```

The returned address matched my player address.

This confirmed that I had successfully become the owner of the contract.

* * *

## What I Learned

### 1. Constructor Naming Vulnerability

In older versions of Solidity, constructors were declared using a function with the same name as the contract.

For example:

```solidity
contract Fallout {
    function Fallout() public {
        owner = msg.sender;
    }
}
```

Here, `Fallout()` is treated as the constructor because its name matches the contract name.

However, in this challenge, the function was mistakenly named `Fal1out()` instead of `Fallout()`.

Because of this naming mistake, Solidity did not recognize it as a constructor. Instead, it treated it as a normal public function.

As a result, anyone could call this function and execute:

```solidity
owner = msg.sender;
```

This allowed me to become the owner of the contract.

### 2. Why Modern Solidity Uses `constructor()`

Modern Solidity uses the `constructor` keyword instead of the contract name to declare constructors.

For example:

```solidity
contract Fallout {
    constructor() {
        owner = msg.sender;
    }
}
```

This approach was introduced in Solidity 0.4.22.

The main reason for this change was to eliminate constructor naming mistakes.

With the older approach:

- The constructor name had to exactly match the contract name.
- A spelling mistake could turn the constructor into an ordinary function.
- That function could potentially be called by anyone if it was public.

With the modern approach:

- The `constructor` keyword clearly identifies the constructor.
- It is independent of the contract name.
- Renaming the contract does not require renaming the constructor.
- A naming mismatch cannot accidentally turn the constructor into a normal function.

### 3. Key Takeaway

A small naming mistake in a smart contract can create a serious security vulnerability.

Always use the modern `constructor()` syntax and carefully review ownership-related functions to ensure that unauthorized users cannot modify the contract's owner.

* * *

## Challenge Completed

The challenge was successfully completed by identifying the constructor naming mistake and directly calling the publicly accessible `Fal1out()` function.

Since the function assigned `msg.sender` as the owner without any access restriction, I was able to take ownership of the contract.
