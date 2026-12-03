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

This confirmed my understanding that a user could become the owner by contributing more than the current owner's contribution.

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

* * *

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

* * *

### Step 3 — Make a Small Contribution

First, I contributed a very small amount of Ether to the contract.

Amount contributed: `0.001 wei`

This registered my address in the contract's contributions mapping.

Now, my contribution was greater than zero, satisfying one of the conditions in the `receive()` function.

* * *

### Step 4 — Send Ether with Empty Call Data

Next, I sent another `0.001 wei` directly to the contract address.

I simply specified the Ether value and kept the call data empty (`0x`).

Since the transaction contained Ether and had empty call data, it automatically triggered the contract's `receive()` function.

* * *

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

* * *

## Challenge Completed

The challenge was successfully completed by first contributing a very small amount of Ether and then sending Ether directly to the contract with empty call data.

This triggered the `receive()` function, which transferred ownership to my address.

The important observation was that the `receive()` function did not enforce the same contribution comparison used in the `contribute()` function.

