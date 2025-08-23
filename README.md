# Safe Multi-Signature Wallet — Exam Submission

This repository documents the deployment and operation of a **Safe (multi-sig) wallet** as required by the first exam.

## ✅ Deliverables
- **Network:** Sepolia (testnet)
- **Safe Address:** `0x5374Db0DD724Dbb06a291a4a0E9D964BBd93EfBe`
- **Owners (signers):**
  - Owner 1 — _Your EOA_ (Metamask #1)
  - Owner 2 — _Second EOA_ (Metamask #2 or a burner)
- **Threshold:** `2 of 2`

> Rationale: 2/2 ensures no single key can move funds; both owners must approve.

## 🧪 Setup steps (finish multi-sig)
1) Fund the Safe: send ~0.01 Sepolia ETH to the Safe.
2) Add second owner: Settings → Owners → Add new owner → set new threshold = 2 → submit + execute.
3) Proof: perform a 0.0001 ETH transfer requiring **2/2** confirmations (create → confirm → execute).

## Proof to include
- Screenshot: Owners page (2 owners + threshold 2).
- Screenshot: Transaction with **2/2 confirmations**.
- Explorer link: executed tx on Sepolia.

## 📁 Structure
.
├── README.md
├── screenshots/ # add proof images here
└── SAFE_DETAILS.md # owners & tx hashes

### SAFE_DETAILS.md template
Network: Sepolia (testnet)
Safe: 0x5374Db0DD724Dbb06a291a4a0E9D964BBd93EfBe
