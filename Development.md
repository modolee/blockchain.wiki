# 개발 참고 자료

## Dapp 개발 환경
### 블록체인 노드
* [Geth](https://geth.ethereum.org/downloads/) - Public & Private Network
* [Parity](https://www.parity.io/) - Public & Private Network
* [Ganache](http://truffleframework.com/ganache/) - Virtual Network
  * [Smart Contract 개발을 위한 환경 세팅 (Remix, Ganache)](https://steemit.com/kr-dev/@modolee/ethereum-smart-contract-remix-ganache)
### Dapp 브라우저 & 지갑
* [Mist](https://github.com/ethereum/mist)
* [Ethereum Wallet](https://wallet.ethereum.org/)
  * [Mist랑 Ethereum Wallet이랑 무슨 차이인가?](https://ethereum.stackexchange.com/questions/21523/ethereum-wallet-vs-mist-vs-testnet-vs-mainnet?rq=1)
    * Mist, Ethereum Wallet 모두 wallet을 포함하고 있는 Dapp browser이다. 
    * Ethereum Wallet은 오직 the ethereum wallet Dapp만 돌릴 수 있다.
    * Mist = wallet + Dapp browser
    * Ethereum Wallet = wallet
  * [The Ethereum Wallet – May 2018 review](https://www.finder.com/ethereum-wallet-review)
* [MetaMask](https://metamask.io/)
  * [메타마스크 설명](https://medium.com/@weekly.teckle/%EB%A9%94%ED%83%80%EB%A7%88%EC%8A%A4%ED%81%AC-e7392e34c0be)
  * [One-click Login with Blockchain: A MetaMask Tutorial](https://www.toptal.com/ethereum/one-click-login-flows-a-metamask-tutorial)
### API
* [Web3.js](https://github.com/ethereum/web3.js/)
  * [0.2x.x](https://github.com/ethereum/wiki/wiki/JavaScript-API) - 현재 일반적으로 많이 사용 중
  * [1.0](http://web3js.readthedocs.io/en/1.0) - 크립토좀비에선 이 문법으로 알려주고 있다.(역시 앞서 나가는 Loom Network)
### 프레임워크 & 라이브러리
* [Truffle](http://truffleframework.com/)
  * [설치 및 사용 방법](https://github.com/modolee/blockchain/wiki/Truffle-installation)
  * [Truffle을 이용한 DApp 개발환경 구성](https://medium.com/@weekly.teckle/truffle%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-dapp-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1-14a98dc49db2)
* [OpenZeppelin](https://openzeppelin.org/)
### Online IDE
* [Remix](https://remix.ethereum.org)
  * [Remix — Solidity IDE](https://medium.com/@weekly.teckle/remix-solidity-ide-d16af87e597f)
* [EthFiddle](https://ethfiddle.com/)

### 개발 언어
* [Solidity](http://solidity.readthedocs.io)
  * [한글 번역 페이지](http://solidity-kr.readthedocs.io)
  * [Solidity Bits— storage vs. memory](https://medium.com/coinmonks/solidity-bits-storage-vs-memory-a54a650ea4ff)
  * [Solidity 코딩 스타일 가이드](https://solidity.readthedocs.io/en/latest/style-guide.html)
  * [Solidity 주석 표준](https://github.com/ethereum/wiki/wiki/Ethereum-Natural-Specification-Format)
  * [Github에 Solidity style 적용하기](https://delegatecall.com/questions/github-syntax-highlight-for-solidity-files-f446ecef-5c49-43d4-8eb0-120a439a0ee7)
    * github 저장소 최상단에 .gitattributes 파일을 만들고, `*.sol linguist-language=Solidity` 를 추가한다.
  * [Proxy Patterns](https://blog.zeppelinos.org/proxy-patterns/)

* [Vyper](https://vyper.readthedocs.io)
  * [Beginners Guide to the Vyper Smart Contract Language](https://www.coinbureau.com/smart-contracts/beginners-guide-vyper-language/)
  * [Understanding Vyper: The slick New Ethereum language](https://blockgeeks.com/guides/understanding-vyper/)

## EVM
* [OPCODE JUMP, JUMPDEST 차이를 확인할 수 있는 예제](https://github.com/androlo/solidity-workshop/blob/master/tutorials/2016-03-11-advanced-solidity-II.md)

## RLP
* [Data structure in Ethereum | Episode 1: Recursive Length Prefix (RLP) Encoding/Decoding](https://medium.com/coinmonks/data-structure-in-ethereum-episode-1-recursive-length-prefix-rlp-encoding-decoding-d1016832f919)

## 프라이빗 네트워크 구성
* [Puppeth를 이용해 AWS에 Private Ethereum Network 구성하기 (PoA)](https://medium.com/day34/puppeth%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%B4-aws%EC%97%90-private-ethereum-network-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0-poa-33b6b0a29b4e)
* [Setup your own private Proof-of-Authority Ethereum network with Geth](https://hackernoon.com/setup-your-own-private-proof-of-authority-ethereum-network-with-geth-9a0a3750cda8)
* [AWS와 Puppeth를 활용한 Ethereum Private Blockchain (POA) 구축하기](https://steemit.com/ethereum/@dlgusdn616/aws-puppeth-ethereum-private-blockchain-poa)
* [POA 합의 알고리즘으로 구현하는 Private Network](http://blockchaindev.kr/models/content/97)
* [eth-netstats - 이더리움 네트워크 상태 모니터링 툴 설치하기](http://blockchaindev.kr/models/content/98)
* 네이버 블로그 - 멍개
  * [[ethereum] docker를 활용한 이더리움 네트워크 구축 - 1편](https://blog.naver.com/PostView.nhn?blogId=pjt3591oo&logNo=221242573887)
  * [[ethereum] docker를 활용한 이더리움 네트워크 구축 - 2편](https://blog.naver.com/PostView.nhn?blogId=pjt3591oo&logNo=221263668241)

## 개발 튜토리얼
* [크립토 좀비](https://cryptozombies.io)
  * 크립토 키티의 아류작이 아닌 좀비 게임을 만드는 과정을 통해서 Solidity를 학습할 수 있는 서비스
  * [크립토좀비 요약 내용[1 ~ 6장]](http://javaexpert.tistory.com/927)
* [초보자들을 위한 이더리움 DApp 만들기](https://medium.com/@weekly.teckle/%EC%B4%88%EB%B3%B4%EC%9E%90%EB%93%A4%EC%9D%84-%EC%9C%84%ED%95%9C-%EC%9D%B4%EB%8D%94%EB%A6%AC%EC%9B%80-dapp-%EB%A7%8C%EB%93%A4%EA%B8%B0-c6ddb0c6651d) - Teckle
* [Ethereum Development Walkthrough](https://hackernoon.com/@dev_zl) - dev_zl
* [Solidity 튜토리얼](https://medium.com/@yoonjae) - Yoonjae Yoo
* [Truffle, Node.js, React.js를 이용한 dApp 개발](https://steemit.com/@dangen) - 손당근
* [Top Solidity Tutorials](https://medium.com/coinmonks/top-solidity-tutorials-4e7adcacced8) - Gaurav Agrawal
* Full Stack Hello World Voting Ethereum Dapp Tutorial
  * [Part1](https://medium.com/@mvmurthy/full-stack-hello-world-voting-ethereum-dapp-tutorial-part-1-40d2d0d807c2), [Part2](https://medium.com/@mvmurthy/full-stack-hello-world-voting-ethereum-dapp-tutorial-part-2-30b3d335aa1f), [Part3](https://medium.com/@mvmurthy/full-stack-hello-world-voting-ethereum-dapp-tutorial-part-3-331c2712c9df)
* Create your first Ethereum dAPP with Web3 and Vue.JS
  * [Part1](https://itnext.io/create-your-first-ethereum-dapp-with-web3-and-vue-js-c7221af1ed82), [Part2](https://itnext.io/create-your-first-ethereum-dapp-with-web3-and-vue-js-part-2-52248a74d58a), [Part3](https://itnext.io/create-your-first-ethereum-dapp-with-web3-and-vue-js-part-3-dc4f82fba4b4)
* CREATE YOUR BLOCKCHAIN DAPP WITH ETHEREUM AND VUEJS
  * [Intro](https://www.danielefavi.com/create-your-blockchain-dapp-with-ethereum-and-vuejs/), [Part1](https://www.danielefavi.com/create-your-blockchain-dapp-with-ethereum-and-vuejs-part-1/), [Part2](https://www.danielefavi.com/create-your-blockchain-dapp-with-ethereum-and-vuejs-tutorial-part-2/)
* [Zastrin 간단한 이더리움 기반 투표 무료 강의](https://kr.zastrin.com/courses/4/lessons/1-1)
* [블럭체인.데브](http://blockchaindev.kr/board/ethereum)
* [블록체인 해커톤에서 Dapp개발하기](https://cfile1.onoffmix.com/attach/JeJcOOSITddA5PHbajz7M8ciVRqXjCet)

## Smart Contract 보안
* [Ethernaut](https://ethernaut.zeppelin.solutions)
  * OpenZeppelin에서 만든 Solidity 취약점 공격 게임을 통해서 배우는 서비스
  * [Ethernaut 소개](https://steemit.com/kr-dev/@modolee/ethereum-ethernaut)
  * [Level 0.Hello Ethernaut 풀이](https://steemit.com/kr-dev/@modolee/ethereum-ethernaut-0-hello-ethenaut)
  * [Level 1.Fallback](https://steemit.com/kr-dev/@modolee/ethereum-ethernaut-1-fallback)
  * [Level 2.Fallout](https://steemit.com/kr-dev/@modolee/ethereum-ethernaut-2-fallout)
  * [Level 3.Coin Flip](https://steemit.com/kr-dev/@modolee/ethereum-ethernaut-3-coin-flip)
* [Haechi Labs](https://medium.com/haechi-labs)
  * [Parity Multisig Wallet 동결과 EIP999](https://medium.com/haechi-labs/parity-multisig-wallet-%EB%8F%99%EA%B2%B0%EA%B3%BC-eip999-4dc303cd8e27)
  * [SmartMesh(ERC20) 스마트 컨트랙트 취약점 분석](https://medium.com/haechi-labs/smartmesh-erc20-%EC%8A%A4%EB%A7%88%ED%8A%B8-%EC%BB%A8%ED%8A%B8%EB%9E%99%ED%8A%B8-%EC%B7%A8%EC%95%BD%EC%A0%90-%EB%B6%84%EC%84%9D-b84006c05dc9)
* 코인사이트 - 블록집착남
  * [[블록집착남] 이더리움 스마트 컨트랙트 취약점을 파헤친다(상)](https://youtu.be/KMaURu9FC-U) - 코인사이트
  * [[블록집착남] 이더리움 스마트 컨트랙트 취약점을 파헤친다(하)](https://youtu.be/A5mYsFsypms) - 코인사이트
* Hakernoon
  * [Smart Contract Security: Part 1 Reentrancy Attacks](https://hackernoon.com/smart-contract-security-part-1-reentrancy-attacks-ddb3b2429302) - The DAO 해킹의 원인 파악
* [Keyless Ether](https://blog.sigmaprime.io/solidity-security.html#keyless-eth) - Contract 주소는 deterministic하기 때문에 contract 생성 전에 미리 ether를 보내놓을 수 있고, 그로 인해 발생할 수 있는 취약점이 있다.

## 다양한 Dapp
* [크립토 키티](https://www.cryptokitties.co/)
  * 이더리움 네트워크에 엄청난 부하를 만들었던 최초의 성공(?)적인 게임
* [OpenSea](https://opensea.io/assets)
  * 크립토 키티와 같이 ERC721로 만들어진 게임 자산을 거래하는 마켓 플레이스
* [State of the DApps](https://www.stateofthedapps.com/)
  * 이더리움 네트워크에서 동작하고 있는 Dapp 리스트
* [DappRadar](https://dappradar.com/)
  * 이더리움 네트워크에서 인기 있는 Dapp 리스트