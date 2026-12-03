# Ethernaut Challenge 08 — Vault

**Difficulty:** 8  
**Platform:** Ethernaut / OpenZeppelin

## Objective

The objective of this challenge is to unlock the Vault contract by retrieving its password.

The password variable is declared `private`, so it cannot be accessed through a normal Solidity getter. However, that does not mean its value is hidden from the blockchain.

* * *

## What Was Provided?

The challenge provided the following contract:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract Vault {
    bool public locked;
    bytes32 private password;

    constructor(bytes32 _password) {
        locked = true;
        password = _password;
    }

    function unlock(bytes32 _password) public {
        if (_password == password) {
            locked = false;
        }
    }
}
```

The important part was:

```solidity
bytes32 private password;
```

Although the variable was declared `private`, its value was still stored in the contract's blockchain storage.

* * *

## Approach

### 1. Understanding the Private Variable

Initially, I noticed that the `password` variable was declared `private`.

However, I understood that `private` only restricts access through Solidity's contract-level interface. It does not hide the variable's value from blockchain storage.

This meant I could retrieve the password directly from the contract's storage.

### 2. Understanding Storage Slots

Solidity stores state variables in storage slots.

Each storage slot is 32 bytes (256 bits) in size.

Storage slots are numbered starting from `0`.

For this contract, the storage layout is:

| Storage Slot | Variable | Data Type |
|---|---|---|
| 0 | `locked` | `bool` |
| 1 | `password` | `bytes32` |

Why?

Solidity assigns storage slots to state variables in the order they are declared.

The first variable, `locked`, is assigned slot `0`.

The second variable, `password`, is assigned slot `1`.

Since `bool` and `bytes32` fit within a single 32-byte slot, each variable occupies its own slot in this example.

### 3. Retrieving the Password

Since I knew that the password was stored in slot `1`, I used:

```javascript
await web3.eth.getStorageAt(contractAddress, 1);
```

This returned the raw 32-byte value stored in slot `1`.

I retrieved the password even though it was declared `private`.

### 4. Unlocking the Contract

After retrieving the password, I passed that value to the `unlock()` function.

```solidity
function unlock(bytes32 _password) public {
    if (_password == password) {
        locked = false;
    }
}
```

Since the supplied password matched the value stored in the contract, the condition evaluated to `true`.

As a result, `locked` was updated to `false`.

### 5. Verifying the Result

Finally, I checked the `locked` variable.

It returned `false`, confirming that the Vault had been successfully unlocked.

* * *

## What I Learned

### 1. Understanding `private`

In Solidity, declaring a variable as `private` does not make its value secret.

It only prevents other contracts from directly accessing that variable through Solidity's normal contract-level interface.

The underlying storage remains publicly observable.

### 2. Understanding Storage Slots

- Each storage slot contains 32 bytes.
- Storage slot numbering starts from `0`.
- Solidity generally assigns slots based on the declaration order of state variables.
- Multiple smaller variables can share a slot through storage packing.
- A `bytes32` variable occupies one complete storage slot.

### 3. Reading Contract Storage

We can retrieve raw storage values using:

```javascript
web3.eth.getStorageAt(contractAddress, slotNumber);
```

This allows us to inspect the values stored in individual storage slots without needing a public getter function.

### 4. Security Lesson

Sensitive information should never be stored directly in a smart contract with the assumption that declaring it `private` will protect it.

Blockchain storage is publicly observable, so private variables should never be treated as secret data.

* * *

## Challenge Completed

Successfully unlocked the Vault by retrieving the password directly from storage slot `1`, despite the variable being declared `private`.
