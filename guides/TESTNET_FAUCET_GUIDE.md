# Acquiring Testnet ETH - Faucet Guide

## What is a Faucet?

A blockchain faucet is a service that distributes small amounts of testnet cryptocurrency for free. Think of it like getting free samples to try before buying the real product.

## Getting Testnet ETH for Sepolia

### Recommended Faucets (as of January 2026)

#### 1. Sepolia Faucet (Official)
**Website**: https://sepoliafaucet.com/
- **Frequency**: Can claim once every 24 hours
- **Amount**: 0.5 ETH
- **Minimum**: No minimum required
- **Process**: Simple form submission

#### 2. Alchemy Faucet
**Website**: https://www.alchemy.com/faucets/ethereum-sepolia
- **Frequency**: Once per 24 hours
- **Amount**: 0.5 ETH
- **Requirements**: Free Alchemy account recommended
- **Benefits**: Very reliable, web3 company

#### 3. LearnWeb3 Faucet
**Website**: https://learnweb3.io/faucets/sepolia/
- **Frequency**: Daily
- **Amount**: 0.1 ETH
- **Requirements**: No account needed
- **Process**: Copy address and submit

#### 4. QuickNode
**Website**: https://faucet.quicknode.com/ethereum/sepolia
- **Frequency**: Daily limit
- **Amount**: Varies
- **Requirements**: No account needed

### If One Faucet Doesn't Work
Faucets sometimes experience:
- Rate limiting (request too soon after previous claim)
- Server issues
- Network congestion
- Daily limits reached

**Solution**: Try another faucet from the list above

## Step-by-Step Process

### 1. Prepare Your Wallet Address
- Open MetaMask
- Ensure you're on **Sepolia** network
- Click on your account name to reveal full address
- Click copy icon next to address
- Address now in clipboard (format: 0x...)

### 2. Visit Faucet Website
- Choose one of the recommended faucets
- **Verify URL** before submitting address
- Example: https://sepoliafaucet.com (check for typos)

### 3. Submit Request
- Paste your wallet address into the form
- Solve CAPTCHA if required
- Click "Send Testnet ETH" or similar button
- Some faucets may ask to connect wallet (optional but safe)

### 4. Confirmation
- Faucet displays a **transaction hash** (starts with 0x)
- Example: `0x1234567890abcdef...`
- This proves transaction was submitted
- **Save this hash** for verification

### 5. Wait for Confirmation
- Check back in 1-5 minutes
- MetaMask may show "Pending" transaction
- Networks processes transaction
- Typically confirms within 1-2 minutes

### 6. Verify on Etherscan
- Go to https://sepolia.etherscan.io
- Paste transaction hash in search bar
- View complete transaction details:
  - **From**: Faucet's address
  - **To**: Your wallet address
  - **Value**: 0.5 ETH (or amount claimed)
  - **Status**: "Success" when confirmed
  - **Confirmations**: Number of blocks since transaction

### 7. Verify in MetaMask
- Open MetaMask
- Check balance increased to 0.5 ETH (or similar)
- Click on transaction in history to see details
- Status shows "Confirmed"

## Troubleshooting

### Balance Not Appearing
- **Wait longer**: Up to 5 minutes is normal
- **Refresh MetaMask**: Click F5 or close and reopen
- **Check Etherscan**: Use transaction hash to verify status
- **Wrong network?**: Ensure MetaMask is on Sepolia, not Mainnet

### "Request Failed" or Error Message
- **Rate limit**: Wait 24 hours before requesting again
- **Invalid address**: Verify address is correct format (0x...)
- **Server error**: Try different faucet
- **Network congestion**: Try again in a few minutes

### Faucet Says "Already Used"
- You've already requested in the last 24 hours
- Faucets prevent abuse with daily limits
- Try:
  - Different wallet address
  - Different faucet
  - Wait until 24-hour window expires

### Address Format Issues
MetaMask addresses must be:
- ✅ 42 characters long
- ✅ Start with "0x"
- ✅ Contain only letters A-F and numbers 0-9
- ❌ NOT containing spaces or special characters
- ❌ NOT shortened or partial addresses

## Using Etherscan to Track Transactions

### Accessing Block Explorer
- Go to https://sepolia.etherscan.io (note: sepolia, not mainnet)
- Paste transaction hash or wallet address

### Reading Transaction Details
**For Transaction Hash (Tx Hash)**:
- Shows complete details of single transaction
- Who sent it (From)
- Who received it (To)
- Amount sent (Value)
- Gas used and gas price
- Status (Success/Failed)
- Block number and confirmations

**For Wallet Address**:
- Shows all transactions to/from that address
- Complete transaction history
- Current balance
- Total ETH received/sent

### Confirmation Status
- **Pending**: Currently being processed
- **Success**: Completed and confirmed
- **Confirmations**: Higher number = more secure

## Important Reminders

⚠️ **TESTNET WARNINGS**:
- Testnet ETH has **zero value** - don't treat as real money
- Testnet can reset (called "resets"), losing all balances
- Never confuse testnet with mainnet
- Always verify you're on Sepolia before sending testnet ETH

✅ **BEST PRACTICES**:
- Save transaction hashes for documentation
- Use Etherscan to understand transaction flow
- Monitor gas fees (even though free, good learning)
- One faucet request per day per wallet usually sufficient

## Next Steps
- Proceed to connecting wallet to DApps
- Use acquired testnet ETH for Uniswap swap
- Document all transaction hashes and confirmations
