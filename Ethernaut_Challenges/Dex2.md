# Ethernaut Challenge 23 — Dex Two

**Difficulty:** Medium  
**Platform:** Ethernaut

## Objective

The objective of this challenge is to drain all the Token 1 and Token 2 balances held by the DEX contract.

## What Was Provided?

The challenge provides a DEX contract that allows users to swap tokens.

Unlike the previous DEX challenge, this contract does not restrict the `from` and `to` token addresses to the two tokens originally provided by the challenge.

This means we can pass another ERC-20 token address to the `swap()` function.

The contract calculates the swap amount using:

```solidity
function getSwapAmount(
    address from,
    address to,
    uint256 amount
) public view returns (uint256) {
    return (
        amount * IERC20(to).balanceOf(address(this))
    ) / IERC20(from).balanceOf(address(this));
}
```

The formula is:

\[
\text{Amount Received} =
\frac{
\text{Amount Sent}\times\text{Destination Token Balance}
}{
\text{Source Token Balance}
}
\]

I identified that if I could manipulate the source token balance, I could manipulate the calculated swap amount.

## Approach

### 1. Understanding the Vulnerability

I noticed that the DEX does not verify whether the `from` and `to` addresses belong to the original Token 1 and Token 2 contracts.

Therefore, I could create my own ERC-20 token and use it as the source token in a swap.

I decided to create a third token, which I called Token 3 (T3).

### 2. Creating My Own Token

I created a new ERC-20 token with a total supply of 200 tokens.

I then transferred 1 T3 token to the DEX contract.

This was important because the swap calculation uses the token balance held by the DEX contract as the denominator.

At this point, the initial balances were:

| Token | DEX balance |
|---|---:|
| Token 1 | 100 |
| Token 2 | 100 |
| Token 3 | 1 |

### 3. Approving the DEX Contract

Next, I approved the DEX instance to spend up to 100 T3 tokens on my behalf.

This was necessary because the DEX uses `transferFrom()` to collect the source tokens during a swap.

### 4. My Initial Mistake

Initially, I missed two important steps:

- Transferring 1 T3 token to the DEX contract.
- Approving the DEX instance to spend my T3 tokens.

Because of this, my initial attempt did not work as expected.

I realised that the DEX needed to hold some T3 tokens for the price calculation and also needed approval to transfer T3 from my account.

I performed these two steps and continued with the attack.

### 5. Swapping Token 3 for Token 1

I called:

```javascript
await contract.swap(
    "YOUR_FAKE_TOKEN_ADDRESS",
    await contract.token1(),
    1
);
```

Here:

- Source token: T3
- Destination token: T1
- Amount sent: 1 T3

Before the swap, the DEX held:

- 1 T3
- 100 T1

The swap calculation was:

\[
\frac{1\times100}{1}=100
\]

Therefore, the DEX calculated that I should receive 100 T1 tokens.

After the swap:

| Token | DEX balance |
|---|---:|
| Token 1 | 0 |
| Token 2 | 100 |
| Token 3 | 2 |

The DEX transferred 1 additional T3 from my account and transferred all 100 T1 tokens to me.

### 6. Swapping Token 3 for Token 2

Next, I called:

```javascript
await contract.swap(
    "YOUR_FAKE_TOKEN_ADDRESS",
    await contract.token2(),
    2
);
```

Here:

- Source token: T3
- Destination token: T2
- Amount sent: 2 T3

After the previous swap, the DEX held:

- 2 T3
- 100 T2

The calculation was:

\[
\frac{2\times100}{2}=100
\]

Therefore, I received all 100 T2 tokens held by the DEX.

After this swap:

| Token | DEX balance |
|---|---:|
| Token 1 | 0 |
| Token 2 | 0 |
| Token 3 | 4 |

### 7. Final Result

After these two swaps, both original token balances of the DEX became zero.

| Token | Initial DEX balance | Final DEX balance |
|---|---:|---:|
| Token 1 | 100 | 0 |
| Token 2 | 100 | 0 |
| Token 3 | 1 | 4 |

**Solved!**

## What I Learned

- **Token address validation:** Contracts should validate token addresses instead of accepting arbitrary token contracts.
- **Price manipulation:** If a swap price depends on token balances, an attacker-controlled token can manipulate the calculation.
- **ERC-20 approvals:** `approve()` allows a spender contract to transfer tokens on behalf of the token owner through `transferFrom()`.
- **TransferFrom:** The DEX uses this function to collect the tokens being swapped from the caller.
- **Input validation:** Smart contracts must validate user-controlled addresses and inputs before using them in sensitive calculations.

## Challenge Completed

I successfully exploited the DEX's missing token-address validation by creating my own ERC-20 token, transferring it to the DEX, approving the DEX to spend it, and using it to drain all Token 1 and Token 2 balances.
