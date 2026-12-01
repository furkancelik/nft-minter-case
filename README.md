# NFT Minter Case

**English** · [Türkçe](README.tr.md)

Unfinished NFT minter frontend from 2022: MetaMask connection and a mint form — React, web3-react, ethers.js.

> **Status:** Archived. Unfinished prototype from 2022, kept for reference; no longer maintained.

I started this in August 2022 (three commits on one day). The page connects a wallet with web3-react's injected connector and shows a form for name, description and image, but minting was never wired up:

- `mintNFT` in `src/utils/injected.js` has an empty body (an earlier Moralis attempt is commented out), so the "MINT NOW!" button does nothing.
- The WalletConnect option in the wallet modal only shows a "Not Active!!!" alert.
- `src/utils/pinata.js` has a helper for Pinata's `pinJSONToIPFS` endpoint, but nothing calls it.

The mint contract is not in this repo either. There are two ABIs (`src/contract-abi.json`, and `src/contract-abi2.json` with `mint(string)` and `mintPrice()`, which is the one in use) and an address in `src/utils/injected.js`; as of 2026 there is no contract at that address on Ethereum mainnet, Sepolia or BNB Chain (mainnet and testnet). I built a complete NFT minter two months later for the [Akbank Web3 Practicum final case](https://github.com/furkancelik/AkbankWeb3PracticumFinalCase).

## Features

- Connect and disconnect MetaMask with web3-react 6 (`InjectedConnector`); reconnects automatically if the site is already authorized
- Wallet modal with MetaMask and WalletConnect entries (WalletConnect not implemented)
- Mint form (name, description, file); the submit button is enabled only while a wallet is connected

## Tech stack

- React 18.2 with Create React App (react-scripts 5.0.0)
- web3-react 6, ethers 5.6
- axios 0.27 (Pinata helper)
- Tailwind CSS 3.1
- Moralis, Alchemy Web3 and web3.js are listed in `package.json` but not used by the code

## Running locally

```bash
cp .env.example .env   # Pinata keys are only needed if you wire up the upload
yarn install
yarn start
```

> Written for Create React App 5 and web3-react 6 in 2022; it will likely need updates to run on current versions.

## Related projects

- [AkbankWeb3PracticumFinalCase](https://github.com/furkancelik/AkbankWeb3PracticumFinalCase) — finished NFT minter dApp (Solidity, Hardhat, React) from October 2022
