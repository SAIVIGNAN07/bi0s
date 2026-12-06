# Ethernaut Challenge  recovery — Recovery

**Difficulty:** Unknown  
**Platform:** Ethernaut

## Objective

The objective of this challenge is to recover the Ether stored in a lost contract whose address is not directly available through the main contract's interface.

## What Was Provided?

The challenge provides a `Recovery` contract that creates new `SimpleToken` contracts.

The challenge involves finding a contract created by `Recovery` and recovering the Ether stored in it.

## Approach

### 1. Inspecting Transactions on Etherscan

I started by taking the address of my Ethernaut Recovery instance.

I opened the instance address on Etherscan and checked the transactions associated with it.

While inspecting the transactions, I searched for the `SimpleToken` contract that had been created.

### 2. Finding the SimpleToken Contract

I found the address of the `SimpleToken` contract on Etherscan.

I checked its balance and identified that it held **0.001 ETH**.

I copied that contract address.

### 3. Interacting Through Remix IDE

I opened Remix IDE and used the `SimpleToken` contract to interact with the contract at the address I had found on Etherscan.

I called the `destroy()` function and provided my MetaMask wallet address as the input.

### 4. Recovering the Ether

The `destroy()` function transferred the Ether held by the `SimpleToken` contract to the address I provided.

I used my MetaMask address as the destination.

**Solved!**

## What I Learned

- **Contract creation:** A contract can create another contract, and the newly created contract has its own address.
- **Transaction inspection:** Etherscan can be used to inspect transactions and identify contracts created by another contract.
- **Lost contract addresses:** Even when a contract address is not directly exposed through the main contract's interface, its creation can be traced through blockchain transactions.
- **Self-destruct:** The `selfdestruct()` operation can transfer the contract's remaining Ether to a specified address. Its contract-deletion behavior has changed on newer Ethereum networks.

## Challenge Completed

I successfully located the lost `SimpleToken` contract through Etherscan and recovered its 0.001 ETH using Remix IDE.
