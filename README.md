# Blockchain-Based Crowdfunding Platform

A decentralized crowdfunding platform concept built around **Solidity** and the **Ethereum blockchain**. The project explores how smart contracts can support transparent fundraising, contribution tracking, refund handling, and contributor participation in funding decisions.

> **Project status:** The supplied Solidity source is an initial, incomplete implementation. Several functions are unfinished, so the contract should not be described as production-ready or fully functional until it has been completed, compiled, and tested.

## Overview

Traditional crowdfunding platforms generally depend on a central organization to manage contributions and distribute funds. This project explores a decentralized alternative in which campaign rules and fund-management operations are intended to be handled by an Ethereum smart contract.

The planned workflow includes campaign setup, contributions, funding proposals, contributor voting, payments for approved proposals, and refunds where campaign conditions allow.

## Objectives

- Explore decentralized crowdfunding using Ethereum smart contracts.
- Record contributions and track funds held by the contract.
- Define a minimum contribution requirement.
- Provide a refund mechanism for eligible contributors.
- Allow funding proposals to be created and voted on.
- Make fund-management rules visible in the smart contract.

## Technologies and Tools

| Technology / Tool | Intended use |
| --- | --- |
| Solidity | Writing the Ethereum smart contract |
| Ethereum | Blockchain platform for contract deployment |
| Remix IDE | Editing, compiling, deploying, and testing Solidity contracts |
| MetaMask | Wallet interaction during suitable local or test-network workflows |

## Project Structure

```text
Crowdfunding-Blockchain-Project/
├── crowdfunding.sol
└── README.md
```

## Intended Workflow

1. **Campaign setup:** The contract owner deploys the contract with a funding target and campaign deadline.
2. **Contributions:** Participants send ETH to the campaign, subject to the rules implemented in the contract.
3. **Fund tracking:** The contract records contribution information and exposes the balance.
4. **Funding proposals:** The owner can propose a recipient, amount, and description for the use of funds.
5. **Voting:** Contributors can vote on proposals according to the contract's voting rules.
6. **Payment or refund:** The contract is intended to execute approved payments or process eligible refunds.

This describes the intended design, not a claim that every step is currently implemented in the supplied source.

## Contract Functions

The source file includes or begins to define the following functions:

| Function | Intended purpose |
| --- | --- |
| `getBalance()` | Return the ETH balance held by the contract. |
| `contribute()` | Accept and record a campaign contribution. |
| `refund()` | Return funds to eligible contributors. |
| `createRequest()` | Create a funding proposal. |
| `voteRequest()` | Record a contributor's vote on a proposal. |
| `makePayment()` | Execute payment for an approved proposal. |

Some of these functions are incomplete in the current source file.

## Getting Started

### Requirements

- A web browser and internet connection
- Remix IDE: <https://remix.ethereum.org/>
- Basic familiarity with Solidity and Ethereum
- MetaMask, if you later test wallet interaction on a supported network

### Open the source in Remix

1. Open <https://remix.ethereum.org/>.
2. Create a Solidity file named `crowdfunding.sol` in the Remix workspace.
3. Copy the contents of this repository's `crowdfunding.sol` into that file.
4. Check the Solidity compiler version required by the source's pragma statement and select a compatible compiler.
5. Compile the contract and review any errors.
6. Complete the unfinished functions before attempting deployment or treating the contract as operational.

### Deployment parameters

The constructor is intended to receive:

- `_target`: the campaign funding target, expressed in wei.
- `_deadline`: the campaign duration, expressed in seconds.

Confirm the exact constructor definition in `crowdfunding.sol` before deployment. Do not deploy the current incomplete source as a working crowdfunding application.

## Future Improvements

- Complete and validate contribution, refund, proposal, voting, and payment logic.
- Add input validation, access control, and protection against duplicate voting or re-entrancy where relevant.
- Write automated unit tests for successful and failed transaction scenarios.
- Add a frontend using React.
- Integrate MetaMask and a Web3 library for wallet connectivity.
- Display campaign progress, proposals, votes, and transaction history.
- Deploy to an Ethereum test network after testing and review.

## Learning Outcomes

This project provides an opportunity to learn about:

- Blockchain and decentralization
- Solidity smart-contract structure
- Ethereum accounts and transactions
- Contract state and access control
- ETH and wei
- Proposal-based voting and fund-management workflows

## Conclusion

The Blockchain-Based Crowdfunding Platform is an educational project exploring how Ethereum smart contracts could support transparent fundraising and contributor-led decisions. The repository currently contains an initial Solidity source file and project documentation; further implementation and testing are required to deliver a complete application.
