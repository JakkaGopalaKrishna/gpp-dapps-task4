# DApp Interaction Guide - Uniswap Example

## What is a DApp?

A Decentralized Application (DApp) is a web application that:
- Runs on a blockchain network
- Uses smart contracts for backend logic
- Allows users to interact directly without intermediaries
- Requires wallet connection for authentication and transactions

## Prerequisites
- MetaMask installed and configured for Sepolia
- Testnet ETH in your wallet (at least 0.1 ETH)
- Understand wallet approval prompts

## Uniswap: A Decentralized Exchange (DEX)

### What is Uniswap?
- Protocol for swapping ERC-20 tokens
- Automated Market Maker (AMM) model
- No central authority controls trades
- Allows trustless token swaps
- Has testnet version for practice

### Why Uniswap for This Task?
- ✅ User-friendly interface
- ✅ Works on Sepolia testnet
- ✅ Multiple testnet tokens available
- ✅ Clear transaction approval flow
- ✅ Good learning experience

## Step-by-Step: Connecting Wallet to Uniswap

### Step 1: Access Uniswap Testnet

**Critical**: Must use testnet version, not mainnet

1. Navigate to: https://app.uniswap.org
2. **Verify URL**: Check for "https://app.uniswap.org" in address bar
3. Look for network selector (usually top right)
4. If you see "Connected to Sepolia", you're ready
5. If not, MetaMask will prompt you to switch networks

### Step 2: Connect Your Wallet

1. Click "Connect Wallet" button (usually top right)
2. Choose "MetaMask" from available wallet options
3. MetaMask popup appears asking to connect
4. **Review permissions**:
   - Usually just "see your addresses"
   - Safe to approve
5. Click "Connect" in MetaMask popup
6. Uniswap now displays:
   - Your connected address (truncated)
   - Your testnet ETH balance
   - Network you're on (should show Sepolia)

### Step 3: Verify Network is Correct

- Check MetaMask shows "Sepolia" network
- Uniswap interface should show Sepolia in network selector
- Your balance should show testnet ETH amount
- **Never proceed if on Mainnet** - would use real money!

## Executing a Swap Transaction

### Understanding the Trade Pairs

**Token Pair**: You're swapping FROM one token TO another

**Common Testnet Tokens**:
- **ETH**: Native currency on Sepolia
- **USDC**: Stablecoin (USD value)
- **DAI**: Another stablecoin
- **WETH**: Wrapped ETH (ERC-20 version of ETH)

### Performing Your First Swap

#### Swap Scenario: ETH → USDC
(You can use different tokens, but this is most straightforward)

### Step 1: Set Input (What You're Sending)

1. In "From" field, select ETH (usually default)
2. Enter amount to swap (e.g., 0.05 ETH)
3. **Start small**: Good practice for first transaction

### Step 2: Set Output (What You're Receiving)

1. Click "To" field dropdown
2. Search for "USDC" or "DAI"
3. Select from available options
4. Uniswap automatically calculates received amount
5. Shows estimated output (may vary by 0.5% slippage)

### Step 3: Review Swap Details

Before approving, review:
- **You send**: Amount and token type
- **You receive**: Estimated amount
- **Price impact**: How much price moves for this swap
- **Minimum received**: Protection against slippage
- **Gas fee**: Cost to execute (usually in USD equivalent)

### Step 4: Approve Transaction (First Time Only)

**First swap requires TWO transactions**:

**Transaction 1: Approval**
1. Click "Approve USDC" (or whichever token you're receiving)
2. MetaMask shows approval popup:
   - Shows contract you're approving
   - Shows amount being approved
   - Shows estimated gas fee
3. **Review**: Verify it's Uniswap's official contract
4. Click "Confirm" in MetaMask
5. **Wait**: Transaction submitted to network
6. Uniswap shows "Pending" while approving

**Transaction 2: Swap Execution**
1. Once approved (usually 30 seconds to 2 minutes)
2. "Swap" button becomes active
3. Click "Swap"
4. MetaMask shows swap transaction details:
   - From amount (ETH)
   - To amount (USDC)
   - Gas fees
   - Smart contract address
5. Click "Confirm" in MetaMask
6. Transaction submitted to network

### Step 5: Monitor Transaction

#### In MetaMask
1. Click on transaction in activity list
2. Shows "Pending" status
3. Displays transaction hash (starts with 0x)
4. **Save this hash** for Etherscan verification

#### Wait for Confirmation
- Usually 1-2 minutes on Sepolia
- Can take up to 5 minutes with network congestion
- **Do NOT close MetaMask** or Uniswap

#### Status Updates
- "Pending": Being processed by network
- "Confirmed": Successfully included in a block
- Balance updates automatically once confirmed

### Step 6: Verify on Etherscan

1. Go to https://sepolia.etherscan.io
2. Paste transaction hash in search bar
3. View complete transaction details:
   - **From**: Your wallet address
   - **To**: Uniswap smart contract address
   - **Value**: Amount sent in ETH
   - **Transaction Fee**: Gas cost paid
   - **Status**: Should show "Success"
   - **Input Data**: Encoded function call (technical details)
   - **Logs**: Events triggered by contract

### Step 7: Verify in Wallet

1. Open MetaMask
2. Check your balance updated:
   - ETH reduced by swap amount + gas
   - New token (USDC) added to balance
3. Click on token dropdown to see all assets
4. New token should be listed

## Understanding the Gas Fee

### What Happened to Your ETH?

Your balance decreased by:
- **Swap amount**: 0.05 ETH (now USDC)
- **Gas fee**: ~0.002 ETH (varies by transaction complexity)

### Gas Fee Components
- **Gas used**: Computational work required
- **Gas price**: ETH paid per unit of gas (measured in Gwei)
- **Total fee**: Gas used × Gas price

### Why Different Fees?
- **Simple transfer**: Lower gas
- **Token swap**: Higher gas (more computation)
- **Network congestion**: Higher gas prices during busy times

### On Testnets
- Gas fees are real (testnet ETH costs nothing)
- Helps understand mainnet cost implications
- Good practice for efficient code

## Common Issues During Swap

### MetaMask Prompts Appear
- **"This is a suspicious contract"**: Uniswap warning (normal for DEX)
- **Approve**: Only if contract address is official Uniswap
- **Deny**: If URL doesn't match https://app.uniswap.org

### "Insufficient Liquidity"
- Not enough of the token you want to buy
- Try swapping different amount
- Or swap for different token

### "Slippage Too High"
- Token price moved between approval and execution
- Try again or increase slippage tolerance
- Common during network congestion

### Transaction Fails
- Check balance has enough ETH for gas + swap
- Verify you're on Sepolia network
- Wait for network to settle and retry

### MetaMask Shows Wrong Network
- Click network selector in MetaMask
- Switch to Sepolia
- Try swap again

## Key Learning Points

✅ **What You're Experiencing**:
- Wallet signature and approval flow
- Smart contract interaction
- Transaction broadcasting
- Mining/validation process
- Block confirmation
- On-chain data verification

✅ **Observations to Document**:
- How long approval took
- How long swap execution took
- Total time from click to confirmation
- Gas fee amount and how it's calculated
- Etherscan data showing transaction details

## Next Steps

1. Complete at least one swap successfully
2. Document transaction hash and confirmation
3. Take screenshots of:
   - Connected wallet in Uniswap
   - Swap confirmation in MetaMask
   - Uniswap transaction success message
   - Etherscan transaction details
4. Proceed to final documentation and reflection
