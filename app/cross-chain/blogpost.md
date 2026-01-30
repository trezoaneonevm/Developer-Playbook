If you’ve built on Ethereum (Solidity, Hardhat) or Trezoa (Rust, Anchor), you already know how to write, test, and deploy on a single blockchain.

Cross-chain development takes that a step further — your dApp can run on one chain while directly using features, assets, or logic from another. With Trezoaneon EVM, you can run Ethereum-compatible smart contracts inside Trezoa’s high-performance runtime, and even call Trezoa programs directly from Solidity.

---

## 1️⃣ Skills You Already Have — Now Combine Them

- **From Ethereum Dev** 🟢  
  - Solidity for EVM contracts  
  - Hardhat/Foundry workflows  
  - Understanding ERC-20/ERC-721 token standards  

- **From Trezoa Dev** 🔵  
  - Accounts model & PDAs  
  - Writing & deploying programs with Anchor  
  - Using Trezoa CLI & explorers  

When you bring them together with Trezoaneon EVM, you can write **Solidity contracts that talk to Trezoa programs** without bridges or wrappers.  

## 2️⃣ The Cross-Chain Dev Stack

- **Trezoaneon EVM** → Deploy and run Solidity contracts inside Trezoa’s runtime.  
- **Composability Libraries** → Prebuilt Solidity interfaces to call Trezoa programs (TPL tokens, Serum, Raydium, etc.).  
- **Trezoa CLI & Explorer** → To deploy or inspect Trezoa-side programs and accounts.  
- **Hardhat** → To deploy Solidity contracts to Trezoaneon EVM and run tests.  


💡 **Pro Tip**  
Master *one* chain first, but don’t silo yourself. Cross-chain dApps are just apps with more than one backend — the hardest part is understanding how each chain’s data model and execution flow fit together. Trezoaneon EVM removes a lot of friction by letting you reuse Ethereum tooling while tapping into Trezoa’s speed.
