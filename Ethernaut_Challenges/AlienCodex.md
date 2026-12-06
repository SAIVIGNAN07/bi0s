# Ethernaut Challenge — Alien Codex

**Difficulty:** Unknown  
**Platform:** Ethernaut

## Objective

The objective of this challenge is to become the owner of the `AlienCodex` contract by exploiting its storage layout and dynamic array behaviour.

## What Was Provided?

The challenge provides an `AlienCodex` contract that imports the `Ownable` contract.

I first went through the imported `Ownable` contract to understand how ownership was stored.

I also observed the following important characteristics:

- The contract uses Solidity `0.5.0`.
- `codex` is a dynamic array.
- SafeMath is not imported.
- The array length can be reduced using `retract()`.

These observations helped me identify a possible storage manipulation vulnerability.

## Approach

### 1. Understanding the Storage Layout

I first called `makeContact()` to make the `contacted` modifier pass.

Then I checked the storage of the contract using:

```javascript
await web3.eth.getStorageAt("instance address", 1)
```

I used slot `1` because:

- Slot `0` contains the `owner` variable inherited from `Ownable` and the `contact` variable.
- Slot `1` contains the length of the `codex` dynamic array.

The value stored in slot `1` was `0`, meaning the array was initially empty.

### 2. Exploiting Integer Underflow

Since the contract uses Solidity `0.5.0` and does not use SafeMath, reducing an unsigned integer below zero causes it to wrap around to its maximum possible value.

I called `retract()` once.

This reduced the array length from `0` to:

\[
2^{256}-1
\]

Now the dynamic array's length became the maximum possible `uint256` value.

### 3. Understanding the Dynamic Array Storage

For a dynamic array, the array elements are stored starting at:

\[
keccak256(1)
\]

Here, `1` is the storage slot where the array length is stored.

Since the array length was now \(2^{256}-1\), I could use an array index that wrapped around the storage layout and reached slot `0`.

My plan was to overwrite the owner stored in slot `0` using the `revise()` function.

### 4. Calculating the Index

I calculated the index required to access storage slot `0` using:

\[
\text{index} =
(2^{256}-1)
-
uint(keccak256(abi.encode(1)))
+1
\]

This calculation gives the index that makes the array element's storage position wrap around to slot `0`.

### 5. Overwriting the Owner

After calculating the index, I called `revise()` with the calculated index and the following value:

```solidity
bytes32(uint256(uint160(tx.origin)))
```

This converts my wallet address into the required `bytes32` format.

By using the calculated index, I overwrote the storage slot containing the owner address with my wallet address.

**Solved!**

## What I Learned

- **Storage layout:** Solidity stores state variables in storage slots. Understanding the storage layout is important when analysing smart contracts.
- **Dynamic arrays:** A dynamic array stores its length in a storage slot, while its elements begin at the slot calculated using `keccak256` of the length slot.
- **Integer underflow:** In Solidity versions before `0.8.0`, unsigned integer underflow can wrap around to the maximum possible value when SafeMath is not used.
- **Storage collision:** By manipulating the dynamic array length and calculating the correct index, an array element can overlap with another storage slot.
- **Type conversion:** `uint160`, `uint256`, and `bytes32` conversions allowed me to encode my wallet address into the format required by `revise()`.

## Challenge Completed

I successfully exploited the integer underflow in the dynamic array length, calculated the index corresponding to storage slot `0`, and overwrote the contract's owner address with my wallet address.
