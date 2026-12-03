# Ethernaut Challenge 01 — Fallback

Difficulty: 1 Platform: Ethernaut / OpenZeppelin

## Objective

The objective of this challenge was to become the owner of the deployed smart contract and gain the ability to withdraw all the Ether stored in it.

* * *

## What Was Provided?

The challenge provided a deployed smart contract with several functions and properties, including:

```javascript
player
contract.owner()
contract.contribute()
contract.getContribution()
contract.withdraw()
contract.contributions()
```

The contract also contained a `receive()` function that could be triggered by sending Ether directly to the contract.

These functions helped me understand how contributions were tracked and how ownership was managed.

* * *

## Initial Inspection

First, I inspected the deployed contract and its available functions.

I observed that:

- The contract already had an owner.
- Users could contribute Ether using `contribute()`.
- The contract maintained a mapping to track individual contributions.
- The contract had a `receive()` function that also contained ownership-changing logic.

Initially, I thought that I could become the owner by contributing more Ether than the existing owner.

* * *

## Approach

### Step 1 — Check the Owner's Contribution

My initial thought was that if I contributed more Ether than the current owner, I would automatically become the new owner.

I inspected the `contribute()` function and found the following condition:

```solidity
if (contributions[msg.sender] > contributions[owner]) {
    owner = msg.sender;
}
```

Based on this condition, I understood that a user could become the owner by contributing more than the current owner's contribution.

However, when I checked the original owner's contribution, I found that it was **1000 ETH**.

This was initialized in the constructor:

```solidity
constructor() {
    owner = msg.sender;
    contributions[msg.sender] = 1000 * (1 ether);
}
```

Contributing more than 1000 ETH was not a practical approach.

Therefore, I decided to explore the other available functions.

### Step 2 — Inspect the `receive()` Function

While exploring the contract, I noticed that the `receive()` function also had the ability to change ownership.

The relevant code was:

```solidity
receive() external payable {
    require(msg.value > 0 && contributions[msg.sender] > 0);
    owner = msg.sender;
}
```

I observed that this function had only two conditions:

1. The Ether received must be greater than zero.
2. The sender must have made a contribution previously.

Unlike the `contribute()` function, it did not compare my contribution with the original owner's contribution.

This gave me another way to become the owner.

### Step 3 — Make a Small Contribution

First, I contributed a very small amount of Ether to the contract.

Amount contributed: `0.001 wei`

This registered my address in the contract's contributions mapping.

Now, my contribution was greater than zero, satisfying one of the conditions in the `receive()` function.

### Step 4 — Send Ether with Empty Call Data

Next, I sent another `0.001 wei` directly to the contract address.

I simply specified the Ether value and kept the call data empty (`0x`).

Since the transaction contained Ether and had empty call data, it automatically triggered the contract's `receive()` function.

### Step 5 — Become the Owner

The `receive()` function checked both conditions:

- My address had already contributed to the contract.
- The Ether sent to the contract was greater than zero.

Both conditions were satisfied.

The contract then executed:

```solidity
owner = msg.sender;
```

As a result, ownership was transferred to my player address.

I successfully became the owner of the contract.

### Step 6 — Verify Ownership

I checked the owner again:

```javascript
await contract.owner()
```

The returned address matched my player address.

This confirmed that I had successfully become the owner of the contract.

* * *

## What I Learned

### 1. What is a `receive()` Function?

The `receive()` function is a special function in Solidity used to handle incoming Ether transfers when a contract receives Ether with **empty call data**.

Syntax:

```solidity
receive() external payable {
    // Logic to execute when Ether is received
}
```

Important points:

- It must be declared `external`.
- It must be declared `payable`.
- It cannot have parameters or return values.
- It is triggered when a contract receives Ether with empty call data.

In this challenge, sending Ether with empty call data triggered the `receive()` function, allowing me to become the owner.

### 2. What is a `fallback()` Function?

The `fallback()` function is another special function in Solidity.

It is executed when a contract receives a call that does not match any existing function, or when a call has no data and the contract does not have a `receive()` function.

Syntax:

```solidity
fallback() external payable {
    // Logic to execute when fallback is triggered
}
```

Important points:

- It must be declared `external`.
- It can be declared `payable` if it needs to accept Ether.
- It can be used to handle unknown function calls.
- It can also receive Ether when no suitable `receive()` function exists.

### 3. Difference Between `receive()` and `fallback()`

| Condition | Function triggered |
|---|---|
| Empty call data and `receive()` exists | `receive()` |
| Empty call data and no `receive()` exists | `fallback()` |
| Non-empty call data that doesn't match any function | `fallback()` |
| Non-empty call data matching an existing function | Matching function |

A simple way to remember:

- `receive()` handles plain Ether transfers with empty call data.
- `fallback()` handles unmatched function calls and can also handle plain Ether transfers when `receive()` is absent.

### 4. How Are They Triggered?

Consider the following contract:

```solidity
contract Example {
    receive() external payable {
        // Executes for empty call data
    }

    fallback() external payable {
        // Executes for unmatched calls
    }
}
```

**Case 1 — Sending Ether with empty call data**

```javascript
await sendTransaction({
    from: player,
    to: contract.address,
    value: toWei("0.001", "ether"),
    data: "0x"
})
```

The `receive()` function is triggered.

**Case 2 — Calling a non-existent function**

If a transaction is sent with non-empty call data that does not match any function in the contract, the `fallback()` function is triggered.

For example:

```javascript
await sendTransaction({
    from: player,
    to: contract.address,
    value: toWei("0.001", "ether"),
    data: "0x12345678"
})
```

The `fallback()` function is triggered.

### 5. Understanding the Vulnerability

The vulnerability in this challenge was caused by inconsistent ownership checks.

Inside `contribute()`, the contract checked whether my contribution was greater than the owner's contribution:

```solidity
if (contributions[msg.sender] > contributions[owner]) {
    owner = msg.sender;
}
```

However, inside `receive()`, the contract only checked whether I had contributed something previously and was sending Ether.

```solidity
require(msg.value > 0 && contributions[msg.sender] > 0);
owner = msg.sender;
```

It did not compare my contribution with the owner's contribution.

Because of this, I could bypass the contribution-based ownership condition and become the owner by sending a very small amount of Ether.

### 6. Key Takeaway

- `receive()` handles incoming Ether transfers with empty call data.
- `fallback()` handles unmatched function calls and can also handle Ether transfers.
- Both functions can execute important contract logic.
- Ownership checks must be consistent across every function that can modify ownership.

A contract should never allow an unauthorized user to become the owner simply by sending Ether.

* * *

## Challenge Completed

The challenge was successfully completed by first contributing a very small amount of Ether and then sending Ether directly to the contract with empty call data.

This triggered the `receive()` function, which transferred ownership to my player address.

After becoming the owner, I successfully completed the challenge.
