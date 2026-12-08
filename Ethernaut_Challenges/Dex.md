# Ethernaut Challenge 22 — Dex

**Difficulty:** Medium  
**Platform:** Ethernaut

## Objective

The objective of this challenge is to exploit the DEX's incorrect price calculation and drain all the tokens of at least one of the two tokens held by the contract.

## What Was Provided?

The challenge provides a DEX contract that allows users to swap between two ERC-20 tokens:

- Token 1 (`token1`)
- Token 2 (`token2`)

The initial balances are:

| Account | Token 1 | Token 2 |
|---|---:|---:|
| My account (`msg.sender`) | 10 | 10 |
| DEX contract | 100 | 100 |

The contract calculates the amount received using the following function:

```solidity
function getSwapPrice(
    address from,
    address to,
    uint256 amount
) public view returns (uint256) {
    return (
        amount * IERC20(to).balanceOf(address(this))
    ) / IERC20(from).balanceOf(address(this));
}
```

The important observation is that the exchange rate depends entirely on the current token balances of the DEX contract.

## Approach

### 1. Understanding the Swap Price

The DEX calculates the amount of tokens received using:

\[
\text{Amount received} =
\frac{\text{Amount sent}\times\text{Destination token balance}}
{\text{Source token balance}}
\]

Every swap changes the DEX's token balances.

As a result, the exchange rate for the next swap also changes.

I identified that repeatedly swapping between the two tokens could manipulate the exchange rate.

### 2. Performing the Swaps

I prepared a table to track:

- Swap direction
- Swap price
- Amount sent
- Amount received
- Token 1 and Token 2 balances of my account
- Token 1 and Token 2 balances of the DEX contract

I started by swapping Token 1 for Token 2 and then alternated between the two tokens.

### 3. Swap-by-Swap Calculation

**Initial balances**

| Account | Token 1 | Token 2 |
|---|---:|---:|
| My account | 10 | 10 |
| DEX contract | 100 | 100 |

**Swap 1 — Token 1 → Token 2**

Price:

\[
\frac{100}{100}=1
\]

Amount received:

\[
\frac{10\times100}{100}=10
\]

| Account | Token 1 | Token 2 |
|---|---:|---:|
| My account | 0 | 20 |
| DEX contract | 110 | 90 |

---

**Swap 2 — Token 2 → Token 1**

Price:

\[
\frac{110}{90}=1.2222
\]

Amount received:

\[
\frac{20\times110}{90}=24
\]

Solidity truncates the fractional part.

| Account | Token 1 | Token 2 |
|---|---:|---:|
| My account | 24 | 0 |
| DEX contract | 86 | 110 |

---

**Swap 3 — Token 1 → Token 2**

Price:

\[
\frac{110}{86}=1.2791
\]

Amount received:

\[
\frac{24\times110}{86}=30
\]

| Account | Token 1 | Token 2 |
|---|---:|---:|
| My account | 0 | 30 |
| DEX contract | 110 | 80 |

---

**Swap 4 — Token 2 → Token 1**

Price:

\[
\frac{110}{80}=1.375
\]

Amount received:

\[
\frac{30\times110}{80}=41
\]

| Account | Token 1 | Token 2 |
|---|---:|---:|
| My account | 41 | 0 |
| DEX contract | 69 | 110 |

---

**Swap 5 — Token 1 → Token 2**

Price:

\[
\frac{110}{69}=1.5942
\]

Amount received:

\[
\frac{41\times110}{69}=65
\]

| Account | Token 1 | Token 2 |
|---|---:|---:|
| My account | 0 | 65 |
| DEX contract | 110 | 45 |

---

**Swap 6 — Token 2 → Token 1**

Price:

\[
\frac{110}{45}=2.4444
\]

I sent 45 Token 2.

Amount received:

\[
\frac{45\times110}{45}=110
\]

| Account | Token 1 | Token 2 |
|---|---:|---:|
| My account | 110 | 20 |
| DEX contract | 0 | 90 |

### 4. Final Result

After the sixth swap, the DEX contract's Token 1 balance became zero.

I successfully drained all 110 Token 1 held by the DEX.

**Solved!**

## What I Learned

- **DEX pricing:** The exchange rate can be calculated using the token reserves held by the contract.
- **Price manipulation:** Repeated swaps can manipulate exchange rates when pricing depends directly on the contract's current reserves.
- **Integer division:** Solidity truncates fractional values during integer division. This affects the amount received during swaps.
- **Reserve-based pricing:** A DEX should not rely solely on its own reserves as an independent source of token prices.
- **Smart contract security:** Incorrect pricing mechanisms can allow attackers to drain liquidity from a contract.

## Challenge Completed

I successfully exploited the DEX's reserve-based pricing mechanism by alternating swaps between Token 1 and Token 2.

After six swaps, I drained the entire Token 1 balance of the DEX contract.
