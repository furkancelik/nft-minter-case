# NFT Minter Case

[English](README.md) · **Türkçe**

2022'den kalma, bitmemiş bir NFT minter ön yüzü: MetaMask bağlantısı ve mint formu — React, web3-react, ethers.js.

> **Durum:** Arşivlendi. 2022 tarihli, bitmemiş prototip; kayıt için duruyor, artık geliştirilmiyor.

Ağustos 2022'de başladım (tek günde üç commit). Sayfa web3-react'in injected connector'ıyla cüzdan bağlıyor ve ad, açıklama, görsel için bir form gösteriyor; ama mint hiç bağlanmadı:

- `src/utils/injected.js`'teki `mintNFT` fonksiyonunun gövdesi boş (önceki Moralis denemesi yorum satırında), bu yüzden "MINT NOW!" düğmesi hiçbir şey yapmıyor.
- Cüzdan penceresindeki WalletConnect seçeneği yalnız "Not Active!!!" uyarısı gösteriyor.
- `src/utils/pinata.js`'te Pinata'nın `pinJSONToIPFS` uç noktası için bir yardımcı var, ama onu çağıran yok.

Mint sözleşmesi de repoda yok. İki ABI (`src/contract-abi.json` ve kullanılan, `mint(string)` ile `mintPrice()` içeren `src/contract-abi2.json`) ve `src/utils/injected.js`'te bir adres var; bu adreste bugün (2026) Ethereum ana ağında, Sepolia'da ve BNB Chain'de (ana ağ ve testnet) bir sözleşme yok. Tamamlanmış bir NFT minter'ı iki ay sonra [Akbank Web3 Practicum final case'i](https://github.com/furkancelik/AkbankWeb3PracticumFinalCase) için yazdım.

## Özellikler

- web3-react 6 (`InjectedConnector`) ile MetaMask bağlama ve bağlantıyı kesme; site önceden yetkilendirildiyse otomatik yeniden bağlanma
- MetaMask ve WalletConnect seçenekli cüzdan penceresi (WalletConnect yapılmadı)
- Mint formu (ad, açıklama, dosya); gönder düğmesi yalnız cüzdan bağlıyken etkin

## Kullanılan teknolojiler

- React 18.2, Create React App (react-scripts 5.0.0)
- web3-react 6, ethers 5.6
- axios 0.27 (Pinata yardımcısı)
- Tailwind CSS 3.1
- Moralis, Alchemy Web3 ve web3.js `package.json`'da var ama kodda kullanılmıyor

## Yerelde çalıştırma

```bash
cp .env.example .env   # Pinata anahtarları yalnız yüklemeyi bağlarsan gerekir
yarn install
yarn start
```

> 2022'de Create React App 5 ve web3-react 6 için yazıldı; güncel sürümlerde çalışması için büyük ihtimalle güncelleme gerekir.

## İlgili projeler

- [AkbankWeb3PracticumFinalCase](https://github.com/furkancelik/AkbankWeb3PracticumFinalCase) — Ekim 2022'den, tamamlanmış NFT minter dApp'i (Solidity, Hardhat, React)
