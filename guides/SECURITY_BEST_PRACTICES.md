# Web3 Security and Best Practices Reference

## 🔒 Critical Security Principles

### The Golden Rules of Web3 Security

#### Rule #1: Your Seed Phrase is Your Everything
- **Seed phrase** = Master key to your wallet and all funds
- **One person should know it**: Only you
- **Physical storage only**: Paper in secure location
- **Recovery power**: Anyone with this can access your wallet forever

**What to do:**
✅ Write down on paper
✅ Store in safe, vault, or secure location
✅ Keep separate copies if desired
✅ Memorize if possible (extra security layer)

**What NOT to do:**
❌ Take screenshots
❌ Store in cloud (Google Drive, OneDrive, etc.)
❌ Email it to yourself
❌ Text it to anyone
❌ Type it into websites
❌ Store digitally anywhere

---

#### Rule #2: Your Private Key is Your Private Key
- **Private key** = Signed proof of ownership
- **Length**: 64 hexadecimal characters (256 bits)
- **Format**: Starts with 0x (sometimes)
- **Exposure risk**: Instant loss of funds if compromised

**Important distinction:**
- Private Key: Mathematically derives public address
- Seed phrase: Backup that can recreate private keys
- Public address: Safe to share, where people send you money

**When you need private key:**
- Advanced interactions with smart contracts
- Importing wallet into other applications
- **Usually NOT needed** for MetaMask basic usage

**When to be suspicious:**
- Website asking for private key
- DApp requesting private key
- Anyone asking you to provide it
- **MetaMask will NEVER ask for your private key**

---

#### Rule #3: Verify URLs Before Connecting Wallet
**Phishing attacks target Web3 users constantly.**

**Safe URL verification**:
1. **Look at address bar** (not just top of page)
2. **Check for lock icon** (green lock = secure)
3. **Verify domain name exactly**:
   - ✅ https://app.uniswap.org
   - ❌ https://app-uniswap.com (suspicious)
   - ❌ https://uniswap-app.io (fake)
4. **Know official URLs** before accessing:
   - Uniswap: https://app.uniswap.org
   - OpenSea: https://opensea.io
   - Etherscan: https://sepolia.etherscan.io (testnet)

**What attackers do:**
- Create lookalike sites (uniswap-app instead of uniswap.org)
- Misspell domains (uniswapp.org)
- Use expired URLs that look similar
- Send phishing emails with malicious links

**How to protect**:
1. Bookmark official sites
2. Always use bookmarks, never links from emails
3. Type URLs carefully
4. Use password manager with URL verification
5. Enable two-factor authentication where available

---

#### Rule #4: Understand What You're Signing
**Every transaction or approval has details you should review.**

**Before signing ANY transaction**, verify:
- ✅ **Recipient**: Where is this going? (correct contract address)
- ✅ **Amount**: How much am I sending/approving? (matches your intent)
- ✅ **Function**: What operation? (swap vs transfer vs approve)
- ✅ **Gas fee**: How much will this cost? (reasonable for operation)
- ✅ **Network**: Right chain? (Sepolia, not Mainnet)

**If something looks wrong**, STOP and:
1. Close the MetaMask popup (don't sign)
2. Check the website URL
3. Check amount and recipient again
4. Refresh page and try again

**Common scams**:
- Asking to approve token worth thousands when you meant to swap $10
- Approving unlimited token transfer instead of exact amount
- Transferring to wrong address (typo)
- Signing on wrong network (mainnet instead of testnet)

---

#### Rule #5: Use Official Downloads and Apps
**Malware disguised as crypto apps is common.**

**MetaMask safety**:
✅ Download from: https://metamask.io (only)
✅ Browser extension from official store (verified)
✅ Mobile app from Apple App Store or Google Play
❌ Never download from random websites
❌ Never use "MetaMask pro" or similar variations
❌ Be suspicious of extensions from unknown publishers

**Verify authenticity**:
- Check publisher name (Consensys)
- Check number of downloads (millions for MetaMask)
- Check ratings (high ratings on official stores)
- Check recent updates (actively maintained)

---

### Common Attack Vectors and Prevention

#### 1. Phishing Emails and Messages
**Attack**: Fake email looking like legitimate service
**Example**: "Your wallet is locked, click here to verify"

**Prevention**:
- Never click links in unexpected emails
- Go directly to official websites
- Check sender email address (scammers can fake names)
- Be suspicious of urgency ("Act now!" or "Limited time!")

#### 2. Fake Websites
**Attack**: Lookalike website with subtle domain difference

**Prevention**:
- Always type URL manually or use bookmark
- Pay close attention to domain name
- Check domain registration if suspicious
- Use official links from well-known sources

#### 3. Malicious Contracts
**Attack**: Smart contract designed to steal tokens or data

**Prevention**:
- Only interact with contracts you trust
- Verify contract address on Etherscan
- Check source code if available
- Ask community if contract is legitimate

#### 4. Wallet Drainers
**Attack**: Website that approves malicious transfer of all tokens

**Prevention**:
- Never approve unlimited token transfers
- Always set specific approval amounts
- Revoke approvals you no longer need
- Review approvals periodically on Etherscan

#### 5. Private Key Logging
**Attack**: Malware captures keystrokes or clipboard

**Prevention**:
- Use official MetaMask only
- Don't copy-paste private keys
- Never type private key except in MetaMask
- Keep computer clean (antivirus updated)

#### 6. Social Engineering
**Attack**: Fake person asking for help, builds trust, then requests seed phrase

**Prevention**:
- Real support never asks for seed phrase
- Real MetaMask won't DM you on Twitter
- Verify accounts carefully (check verified badges)
- If in doubt, never share sensitive information

---

## 🛡️ Wallet Recovery and Emergency Procedures

### If You Lose Access to Your Wallet

**You have your seed phrase:**
1. Install MetaMask on different browser
2. Click "Import existing wallet"
3. Enter your seed phrase
4. Create new password
5. Full wallet access restored

**You lost your seed phrase:**
- 🚨 **Funds cannot be recovered**
- Learn from this and improve security practices
- This is why cold storage and backups matter

### If You Suspect Your Wallet is Compromised

**Immediate actions**:
1. Move all funds to new wallet immediately
2. Create completely new wallet (new seed phrase)
3. Transfer all assets to new wallet
4. Never use compromised wallet again
5. Report to authorities if significant funds lost

**Investigation**:
- Check Etherscan for all transactions from your address
- Look for unauthorized approvals
- Check when compromise might have occurred
- Consider how it happened (educate yourself)

### Revoking Token Approvals

**Why revoke?**
- Remove permissions you no longer need
- Reduce attack surface if approval was to malicious contract

**How to revoke**:
1. Go to https://revoke.cash (testnet or mainnet)
2. Connect your wallet
3. See all token approvals
4. Revoke ones you don't need
5. Confirm transaction

---

## 🎯 Best Practices Checklist

### Before Doing ANYTHING in Web3

- [ ] Understand what operation you're performing
- [ ] Verify all contract addresses
- [ ] Check amount is correct
- [ ] Confirm network (testnet vs mainnet)
- [ ] Review gas fees are reasonable

### Daily/Weekly Habits

- [ ] Check wallet on Etherscan for unexpected transactions
- [ ] Review active token approvals
- [ ] Verify no unauthorized interactions
- [ ] Keep security practices strong
- [ ] Back up seed phrase securely

### When Interacting with New DApps

- [ ] Research DApp reputation
- [ ] Check community discussions
- [ ] Verify official website URLs
- [ ] Start with small amounts (test)
- [ ] Review source code if available
- [ ] Understand what permissions you're granting

### With Valuable Assets

- [ ] Use hardware wallet (cold storage)
- [ ] Never keep large amounts in hot wallets
- [ ] Use multi-signature wallets
- [ ] Enable additional security features
- [ ] Diversify storage locations

---

## 🚨 Red Flags - When to STOP

**Stop immediately if you see:**

🚩 Website asking for seed phrase
🚩 "MetaMask support" DM on Twitter/Discord
🚩 Urgent message about account being locked
🚩 Request to move funds for "security reasons"
🚩 Unexpected approval requests with huge limits
🚩 Domain similar but not exactly right
🚩 No HTTPS (no lock icon)
🚩 Promises of guaranteed returns
🚩 "Limited time opportunity" pressure
🚩 Contact asking you to verify wallet

**What to do:**
1. ✋ STOP - don't proceed
2. ❌ Reject - close website or MetaMask popup
3. ✔️ Verify - check official sources
4. 📝 Report - tell community or authorities

---

## 📚 Learning Resources

### For Deeper Understanding
- **Ethereum.org**: https://ethereum.org/en/developers/
- **OpenZeppelin**: Security best practices for smart contracts
- **MyCrypto**: Educational content on security
- **Revoke.cash**: Understanding token approvals

### Community Resources
- **Twitter/X**: Follow security researchers
- **Discord communities**: Ask questions in official servers
- **Reddit (r/ethereum)**: Community discussion
- **YouTube**: Educational channels on blockchain security

### Tools for Safety
- **Etherscan**: Verify transactions and contracts
- **Revoke.cash**: Manage token approvals
- **OpenChain**: Contract verification
- **MakerDAO**: Educational resources

---

## 🤝 Getting Help Safely

### Safe Ways to Get Support

**Official channels**:
- MetaMask official website and support
- DApp official Discord servers
- Ethereum official resources
- Established community forums

**How to ask safely**:
- Never share seed phrase or private key
- Share public address only
- Ask specific questions
- Get verification before trusting advice

### Red Flags in Support

❌ "Support person" sliding into DMs
❌ Asking for seed phrase to help
❌ Sending you links to click
❌ Requesting payment for support
❌ Unverified accounts offering help

---

## Key Principles Summary

1. **You control your keys = You control your funds**
2. **You lose your keys = You lose your funds**
3. **Verify everything before confirming**
4. **Trust nothing, verify everything**
5. **No one should ever ask for your seed phrase**
6. **If it seems too good to be true, it is**
7. **Security is an ongoing practice, not one-time setup**

---

**Remember**: In Web3, security is YOUR responsibility. There's no "forgot password" button or customer service to recover lost funds. Make it your priority from day one.
