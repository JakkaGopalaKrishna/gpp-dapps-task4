# MetaMask Setup and Configuration Guide

## Step 1: Download MetaMask

### ⚠️ Security First
- **ONLY download from official website**: https://metamask.io
- **Verify the URL**: Look for the lock icon and "metamask.io" in address bar
- **Check for HTTPS**: Green lock indicates secure connection
- **Avoid**: Third-party app stores or unofficial links

### Installation Steps
1. Visit https://metamask.io
2. Click "Install MetaMask for [Your Browser]"
3. Confirm browser requirements (Chrome, Firefox, Edge, Brave, etc.)
4. Click "Add to Browser" or similar in browser's extension store
5. Confirm the installation popup
6. MetaMask icon should appear in browser extensions bar

## Step 2: Create a New Wallet

### Initial Setup
1. Click MetaMask extension icon
2. Click "Create a Wallet"
3. Accept terms and data collection preferences
4. **Create a strong password** (12+ characters, mix of upper/lower/numbers/symbols)
5. **Re-enter password** to confirm
6. Check "I understand" about MetaMask not being able to recover lost passwords
7. Click "Create"

### 🔐 Backup Seed Phrase (MOST CRITICAL STEP)

**What is a seed phrase?**
- 12 or 24 random words that can recreate your wallet
- Equivalent to your account's master password
- Anyone with this phrase can access your funds

**Security Best Practices:**
1. MetaMask will display your seed phrase
2. **WRITE IT DOWN PHYSICALLY** on paper (not digital)
3. **Store securely**:
   - Safe or vault
   - Separate from computer
   - Consider multiple copies in different locations
4. **NEVER**:
   - Take screenshots
   - Store digitally (no cloud storage, email, USB)
   - Share with anyone
   - Type into websites (MetaMask will never ask)
5. **Verify**: MetaMask may ask you to re-enter words in order

### Completion
- After confirming seed phrase, wallet is created
- You now have a public address (your Web3 username)
- Ready to configure for testnet

## Step 3: Configure for Ethereum Testnet

### Why Testnets?
- Free test ETH (no real money)
- Risk-free experimentation
- Same as mainnet but separate network
- **Recommended**: Sepolia (more actively maintained than Goerli)

### Add Sepolia Network to MetaMask

**Option A: Manual Add**
1. Click MetaMask icon
2. Click network dropdown (currently shows "Ethereum Mainnet")
3. Click "Add a custom network"
4. Fill in these details:
   - **Network name**: Sepolia
   - **RPC URL**: https://rpc.sepolia.org
   - **Chain ID**: 11155111
   - **Currency symbol**: ETH
   - **Block explorer URL**: https://sepolia.etherscan.io
5. Click "Save"
6. MetaMask should switch to Sepolia network

**Option B: Auto-add (Easier)**
1. Visit https://chainlist.org
2. Search for "Sepolia"
3. Click "Add to MetaMask"
4. Approve in MetaMask popup
5. Network is automatically added and activated

### Verify Configuration
- MetaMask shows "Sepolia" in network dropdown
- Your account balance shows "0 ETH" (normal for new testnet account)
- Account address visible and copyable

## Step 4: Understand Your Wallet Interface

### Main Elements
- **Network selector**: Top left dropdown, currently "Sepolia"
- **Account name**: Top center, click to see full address
- **Balance**: Large number showing testnet ETH holdings
- **Send/Receive buttons**: For transferring funds
- **Transaction history**: Shows past transactions
- **Settings**: Gear icon for advanced configuration

### Viewing Your Public Address
1. Click on account name/icon
2. Your full address is displayed and can be copied
3. Share this publicly to receive funds
4. **This is NOT your private key** - safe to share

### Important: Never Access Private Key
- In Settings → Security & Privacy → "Show Private Key" is available
- **NEVER share or screenshot your private key**
- Only need for advanced interactions (usually not required)

## Step 5: Security Checklist

✅ Downloaded from official metamask.io only
✅ Created strong, unique password
✅ Wrote down seed phrase on paper
✅ Stored seed phrase in secure location
✅ Configured Sepolia testnet
✅ Verified network switching works
✅ Understand not to share seed phrase or private key

## Next Steps
- Proceed to acquire testnet ETH from faucet
- Document wallet address for faucet requests
- Keep security practices in mind at all times

## Emergency Reference
- **Lost password?** Use your seed phrase to recover (Settings → Security)
- **Lost seed phrase?** Unfortunately, funds cannot be recovered
- **Hacked?** Move assets immediately if you still have access
- **Phishing attempt?** Never connect wallet to suspicious URLs
