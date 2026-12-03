# Ethernaut Challenge 05 — Token

**Difficulty:** 5
**Platform:** Ethernaut / OpenZeppelin

## Objective

The objective of this challenge is to obtain more tokens than the initial balance by exploiting a vulnerability in the contract.

---

## What Was Provided?

The challenge provided a `Token` contract written using Solidity 0.6.0.

The important logic was the `transfer()` function, which subtracts the transferred amount from the sender's balance.

The contract did not use SafeMath to protect its arithmetic operations.

---

## Approach

### 1. Understanding the Initial Balance

My account initially had a balance of 20 tokens.

I inspected the transfer functionality and noticed that it allowed me to specify a recipient address and the number of tokens to transfer.

### 2. Exploiting Integer Underflow

Instead of transferring an amount within my available balance, I decided to transfer **21 tokens** to an arbitrary address.

The subtraction performed by the contract was effectively:

```solidity
balances[msg.sender] -= _value;
```

Since my initial balance was 20, the calculation became:

[
20-21=-1
]

However, the balance variable was of type `uint256`, which cannot store negative numbers.

In Solidity 0.6.0, arithmetic underflow was not automatically checked.

Therefore, the subtraction wrapped around according to unsigned integer arithmetic:

[
20-21 \equiv 2^{256}-1 \pmod{2^{256}}
]

As a result, my balance became the maximum possible value of `uint256`.

### 3. Verifying the Balance

After calling `transfer()` with an arbitrary recipient address and `21` as the value through Remix IDE, I used the `balanceOf()` function to check my balance.

I verified that my balance had increased to:

[
2^{256}-1
]

This confirmed that the integer underflow vulnerability had been successfully exploited.

---

## What I Learned

### 1. Understanding Integer Underflow

Integer underflow occurs when an arithmetic operation produces a value smaller than the minimum value that a data type can represent.

For example:

[
20-21=-1
]

But an unsigned integer cannot represent negative values.

### 2. Understanding `uint256` Wrapping

A `uint256` can store values from:

[
0 \text{ to } 2^{256}-1
]

In Solidity 0.6.0, when an unsigned integer subtraction went below zero, it wrapped around to the maximum value.

Therefore:

[
0-1=2^{256}-1
]

### 3. Why SafeMath Was Important

Before Solidity 0.8.0, arithmetic operations did not automatically check for overflow and underflow.

Libraries such as SafeMath were commonly used to detect these conditions and revert transactions when they occurred.

Starting with Solidity 0.8.0, arithmetic overflow and underflow checks became enabled by default.

---

## Challenge Completed

Successfully exploited an integer underflow vulnerability in the Token contract by transferring 21 tokens despite having an initial balance of only 20.

Verified the resulting maximum `uint256` balance using the `balanceOf()` function.
