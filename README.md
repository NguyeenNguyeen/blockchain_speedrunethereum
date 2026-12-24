# SpeedRunEthereum — Challenges 0–5 

Tổng hợp bài làm cá nhân gồm 6 challenge (0–5) trên nền tảng [SpeedRunEthereum](https://speedrunethereum.com/), triển khai bằng **Scaffold-ETH 2 (Hardhat + Next.js)** trên mạng **Ethereum Sepolia Testnet** và xuất bản giao diện qua **Vercel**.

- **Họ và tên:** Đào Nguyễn Nguyên
- **MSSV:** 23120306
- **SpeedRunEthereum Profile:** [Xem hồ sơ Builder](https://speedrunethereum.com/builders/0x7CF4A4b70aD16bb42959Db4f17263A4DE9b441c1)

---

## Cấu trúc Repository

```text
.
├── challenge-tokenization/   # Challenge 0: Simple NFT
├── challenge-crowdfunding/   # Challenge 1: Crowdfunding
├── challenge-token-vendor/   # Challenge 2: Token Vendor
├── challenge-dice-game/      # Challenge 3: Dice Game
├── challenge-dex/            # Challenge 4: Build a DEX
├── challenge-oracles/        # Challenge 5: Oracles
├── .gitignore
└── README.md
```

---


## Tổng hợp kết quả các Challenge

| # | Challenge | Thư mục | Live Demo (Vercel) | Verified Contract (Sepolia) | Trạng thái |
| :-: | :--- | :--- | :--- | :--- | :-: |
| 0 | **Tokenization (Simple NFT)** | [`challenge-tokenization`](./challenge-tokenization) | [Demo](https://challenge-0-tokenization-eight.vercel.app/) | [YourCollectible](https://sepolia.etherscan.io/address/0x132dcfa8588fc0d356a30b1e0e71f45aceb936a0) | Accepted |
| 1 | **Decentralized Crowdfunding** | [`challenge-crowdfunding`](./challenge-crowdfunding) | [Demo](https://challenge-1-crowdfunding-rho.vercel.app/) | [CrowdFund](https://sepolia.etherscan.io/address/0x45061f607ba9d5c54203fabc67d8803067ca3364) | Accepted |
| 2 | **Token Vendor** | [`challenge-token-vendor`](./challenge-token-vendor) | [Demo](https://challenge-2-token-vendor-wine.vercel.app/) | [Vendor](https://sepolia.etherscan.io/address/0x2534b828e98a31323b9e8bc6d6b7a69e34beb280) | Accepted |
| 3 | **Dice Game (Weak Randomness)** | [`challenge-dice-game`](./challenge-dice-game) | [Demo](https://challenge-3-dice-game-eosin.vercel.app/) | [RiggedRoll](https://sepolia.etherscan.io/address/0x1ffc96e2a4af4fff3716bfa0107ae0dd6d81b9cb) | Accepted |
| 4 | **Build a DEX (AMM)** | [`challenge-dex`](./challenge-dex) | [Demo](https://challenge-4-dex-xi-ruddy.vercel.app/) | [DEX](https://sepolia.etherscan.io/address/0x0ceb26f786825d256839021680507df1728869d9) | Accepted |
| 5 | **Oracles** | [`challenge-oracles`](./challenge-oracles) | [Demo](https://challenge-5-oracles-seven.vercel.app/) | [OptimisticOracle](https://sepolia.etherscan.io/address/0xb064a9754a46ebe53b9070fe0f5887955cbd20ac) | Accepted |

---

## Tóm tắt kỹ thuật từng Challenge

- **Challenge 0 — Tokenization:** Triển khai NFT (`YourCollectible`), lưu metadata trên IPFS, mint và chuyển nhượng NFT trên Sepolia.
- **Challenge 1 — Crowdfunding:** Hợp đồng gọi vốn theo ngưỡng (`threshold`) và thời hạn (`deadline`).
- **Challenge 2 — Token Vendor:** Phát hành token ERC-20 (`YourToken`) và máy bán/mua lại tự động (`Vendor`).
- **Challenge 3 — Dice Game:** Khai thác lỗ hổng **Weak Randomness** (`blockhash`) bằng contract `RiggedRoll` dự đoán trước kết quả tung xúc xắc.
- **Challenge 4 — Build a DEX:** Xây dựng sàn AMM tối giản theo công thức tích hằng số `x . y = k`.
- **Challenge 5 — Oracles:** Cài đặt 3 kiến trúc Oracle: **Whitelist Oracle** (Factory + Median + lọc dữ liệu cũ), **Staking Oracle** (cơ chế stake ORA theo bucket, thưởng báo giá và slashing outlier) và **Optimistic Oracle** (assertion, proposal, dispute window, decider settlement).

---


