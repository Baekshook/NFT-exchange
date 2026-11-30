# 🖼 NFT Marketplace — 나만의 NFT 거래소

<p align="center">
  <b>Solidity로 직접 작성한 ERC-721 컨트랙트 2개(MintNft · SaleNFT)와 MetaMask를 연결해, 민팅 → 소유 → 판매 승인 → 거래까지 이어지는 NFT 마켓플레이스 프론트엔드</b>
</p>

<p align="center">
  <a href="https://baekshook-marketplace.vercel.app"><img src="https://img.shields.io/badge/Live%20Demo-baekshook--marketplace.vercel.app-000000?style=flat-square&logo=vercel" alt="Live Demo"></a>
</p>

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)
![web3.js](https://img.shields.io/badge/web3.js-1.9-F16822?style=flat-square&logo=web3dotjs&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-0.8.19-363636?style=flat-square&logo=solidity&logoColor=white)
![Chakra UI](https://img.shields.io/badge/Chakra%20UI-2.6-319795?style=flat-square&logo=chakraui&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![IPFS](https://img.shields.io/badge/IPFS-Pinata-65C2CB?style=flat-square&logo=ipfs&logoColor=white)

---

## 📌 프로젝트 소개

OpenSea 같은 마켓플레이스가 내부에서 무슨 일을 하는지 직접 만들어 보기 위해 시작한 프로젝트입니다.
"민팅해서 내 지갑에 담고, 판매 승인을 주고, 다른 사람이 사 가는" 최소 흐름을 **컨트랙트 두 개로 나눠** 구현했습니다.

- **`MintNft`** — ERC-721 Enumerable. 발행 수량 제한(`totalNft`), 1개/다수 민팅, 소각, 소유자별 보유 토큰·가격 조회
- **`SaleNFT`** — 판매 등록/구매. 소유자만 등록 가능, 판매 중복 등록 차단, 판매 컨트랙트에 대한 `approve` 없으면 등록 거부, 구매 시 대금을 소유자에게 즉시 전송

두 컨트랙트를 분리한 덕분에 **발행 로직과 가격·정산 로직이 서로를 직접 건드리지 않고** `MintNft ↔ SaleNFT` 참조로만 연결됩니다.

## 🏗 구조

```
┌──────────────────────────── 브라우저 (React SPA) ────────────────────────────┐
│ Header(지갑 연결)                                                            │
│ Main(/)  ── NFT 카드 그리드 ──▶ Detail(/:tokenId)   Minting(/minting)        │
│ Mypage(/myPage) ── 내 NFT · 판매 승인                                        │
└───────────────┬───────────────────────────────┬─────────────────────────────┘
                │ web3.js (window.ethereum)     │ axios
                ▼                               ▼
     ┌──────────────────────┐        ┌──────────────────────────┐
     │ MintNft (ERC-721)    │◀──────▶│ SaleNFT                  │
     │ 0x79030E87…988f1     │        │ 0x76A721f9…D65f5         │
     └──────────────────────┘        └──────────────────────────┘
                │
                ▼  tokenURI = {REACT_APP_JSON_URL}/{tokenId}.json
        ┌──────────────────────────┐
        │ IPFS (Pinata) 메타데이터 │  name · description · image · attributes
        └──────────────────────────┘
```

## 🛠 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 프론트엔드 | React 18 (Create React App), react-router-dom 6 |
| 블록체인 연동 | web3.js 1.9, MetaMask(`window.ethereum`) |
| UI | Chakra UI 2.6, Tailwind CSS 3.3, react-icons, react-toastify |
| 데이터 | axios — IPFS 메타데이터 JSON 조회 |
| 컨트랙트 | Solidity 0.8.19, OpenZeppelin `ERC721Enumerable` |
| 스토리지 | IPFS (Pinata) — 이미지·메타데이터 |
| 배포 | Vercel |

## 🧾 컨트랙트

소스: `src/contracts/MintNFT.sol`, `src/contracts/SaleNFT.sol`
배포 주소와 ABI: `src/web3.config.js`

| 컨트랙트 | 주요 함수 | 설명 |
| --- | --- | --- |
| `MintNft` | `mintNft()` | 1개 민팅. `totalNft` 초과 시 revert |
| | `batchMint(amount)` | 여러 개 연속 민팅 |
| | `burnNFT(tokenId)` | 토큰 소유자만 소각 |
| | `getTokens(owner)` | 소유자의 `(tokenId, price)` 목록 |
| | `tokenURI(id)` | `metadataUri + "/" + id + ".json"` |
| `SaleNFT` | `setForSaleToken(tokenId, price)` | 판매 등록 — 소유자 확인, 가격>0, 중복 등록 차단, `isApprovedForAll` 확인 |
| | `purchaseToken(tokenId)` | 구매 — `msg.value ≥ price` 확인 후 소유자에게 전송, NFT 이전, 판매 목록에서 제거 |
| | `getTokenPrice(id)` | 등록 가격 조회 |

**등장하는 검증 조건** — 마켓플레이스에서 실제로 문제가 되는 지점을 컨트랙트 레벨에서 막았습니다.

```
require(tokenOwner == msg.sender, "Caller is not animal token owner.");
require(_price > 0, "Price is zero or lower.");
require(tokenPrices[_tokenId] == 0, "This animal token is already on sale.");
require(mintTokenAddress.isApprovedForAll(tokenOwner, address(this)), "… did not approve token.");
```

## ✨ 화면

| 라우트 | 화면 | 상태 |
| --- | --- | --- |
| `/` | 메인 — 발행된 NFT 카드 그리드, 지갑 연결 상태 표시 | 구현 |
| `/minting` | 민팅 — 수량 선택(0~5, 발행 현황 표시), 랜덤 미리보기, `batchMint` 호출 | 구현 |
| `/:tokenId` | 상세 — IPFS 메타데이터(이름·설명·이미지·attributes), 제안 현황 패널 | 구현(구매 버튼은 미연결) |
| `/myPage` | 마이페이지 — 내가 보유한 NFT, SaleNFT 판매 승인(`setApprovalForAll`) 토글 | 구현 |

- 지갑 연결 실패·네트워크 불일치·민팅 실패는 `react-toastify`와 `alert`로 안내합니다.
- 민팅 시 **현재 네트워크가 Mumbai(80001)인지 검사**하고, 다르면 중단합니다.

## 📁 폴더 구조

```
NFT-exchange/
├── src/
│   ├── web3.config.js          # 컨트랙트 주소 + ABI, web3 인스턴스
│   ├── contracts/
│   │   ├── MintNFT.sol         # ERC-721 발행 컨트랙트 (참고용 소스)
│   │   └── SaleNFT.sol         # 판매/구매 컨트랙트 (참고용 소스)
│   ├── contexts/ · hooks/      # AuthContext, useAuth
│   ├── pages/                  # Main · Minting · Detail · Mypage
│   ├── components/
│   │   ├── atoms/              # MintCount, OpenseaLogo
│   │   ├── molecules/          # WalletLogIn, NftTotals, CoinPrice, RandomImg
│   │   └── NftCard · MyNftCard · Nfts · Header · Modals
│   └── App.jsx                 # 라우팅
├── public/
│   └── phantom.png · logo192.png …
└── package.json
```

## 🚀 실행 방법

### 1. 의존성 설치

```bash
git clone https://github.com/Baekshook/NFT-exchange.git
cd NFT-exchange
npm install
```

### 2. 환경 변수

`.env.example`을 복사해 `.env`를 만들고, 사용하는 IPFS 게이트웨이 경로를 채웁니다.

```
REACT_APP_JSON_URL=https://<gateway>/ipfs/<metadata-cid>
REACT_APP_IMAGE_URL=https://<gateway>/ipfs/<image-cid>
```

> `.env`는 커밋하지 않습니다(`.gitignore`에 등록됨).

### 3. 실행

```bash
npm start        # http://localhost:3000
npm run build    # 프로덕션 빌드
```

브라우저에 MetaMask가 설치되어 있어야 지갑 연결·민팅이 동작합니다.

## ⚠️ 현재 상태와 한계

- **온체인 기능은 재배포가 필요합니다.** `src/web3.config.js`의 주소는 Polygon **Mumbai 테스트넷**에 배포했던 컨트랙트입니다. Mumbai 테스트넷이 종료되어, 현재 이 주소의 코드는 이더리움 메인넷·Polygon에서 조회되지 않습니다. 화면과 ABI는 그대로 두었으니, Sepolia 등 사용 가능한 테스트넷에 다시 배포하고 주소만 바꾸면 동작합니다.
- **구매 플로우는 UI까지입니다.** `SaleNFT.purchaseToken`은 ABI와 `saleContract` 인스턴스까지 준비되어 있으나, 상세 페이지의 "구매하기" 버튼은 아직 호출에 연결되어 있지 않습니다.
- **판매 등록 UI 없음.** 마이페이지에서 판매 승인(`setApprovalForAll`)까지만 수행합니다. 가격 입력·등록 화면은 미구현입니다.
- **Solidity 소스는 주석 처리된 참고본**입니다. 실제 배포는 같은 내용을 별도 컴파일해 진행했고, 저장소에는 학습용으로 소스를 남겨 두었습니다.

## 📄 라이선스

MIT
