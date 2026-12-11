# 🎟️ Foundry Smart Contract Lottery

这是一个基于 **Foundry** 框架开发、使用 **Chainlink VRF (v2.5)** 获取可验证随机数，并通过 **Chainlink Automation** 实现全自动开奖的去中心化抽奖智能合约。

## 🔗 链上部署信息 (Sepolia Testnet)

- **Raffle Contract**: [0xd745bddF5a1b033264ed98e934CAC4fEe37Bf7D3](https://sepolia.etherscan.io/address/0xd745bddF5a1b033264ed98e934CAC4fEe37Bf7D3)
- **Etherscan 源码验证**: ✅ [Verified Contract](https://sepolia.etherscan.io/address/0xd745bddF5a1b033264ed98e934CAC4fEe37Bf7D3#code) 
- **Chainlink VRF Subscription**: `30171911452079100190944608258584643660184920376431293885861089751981274740573` 

## 🛠️ 技术栈与核心机制

- **Solidity** (`^0.8.19`)
- **Foundry** (Forge, Cast, Anvil)
- **Chainlink VRF v2.5**: 用于生成防篡改的链上随机数，确保抽奖绝对公平。
- **Chainlink Automation**: 定时监控合约状态，满足条件时自动触发开奖，无需人工干预。

## ⚙️ 合约核心逻辑

1. **用户参与 (`enterRaffle`)**: 用户支付 `entranceFee` 入场费，加入玩家池。
2. **自动检查 (`checkUpkeep`)**: Chainlink 节点定期检查是否满足 4 个条件：时间到了、状态为 OPEN、有人参与、奖池有钱。
3. **请求随机数 (`performUpkeep`)**: 条件满足时，合约将状态锁定为 `CALCULATING`，并向 Chainlink VRF 发起随机数请求。
4. **开奖发钱 (`fulfillRandomWords`)**: VRF 回调随机数，合约选出赢家，并通过底层 `call` 将全部奖金发送给赢家，随后重置状态准备下一轮。

## 💻 本地运行与测试指南

### 1. 克隆并安装依赖
```bash
git clone https://github.com/fangyudannie/foundry-smart-contract-lottery.git
cd foundry-smart-contract-lottery
forge install