# 블록체인 용어 정리

- [ ] 확장성 문제 해결책
  - [ ] [라이트닝 네트워크 (Lightning Network)](https://lightning.network/)
    * 참고 자료
      * [블록미디어 용어 정리](https://www.blockmedia.co.kr/news/article_view/?gCode=AB200&idx=685&page=4&cate=IN100)
      * [라이트닝 네트워크 시각화 페이지](https://lnmainnet.gaben.win/)
  - [ ] [라이덴 네트워크 (Raiden Network)](https://raiden.network/)
    * 참고 자료
      * [Raiden Network in a Nutshell](https://youtu.be/R1tIy1XgdPw)
      * [Raiden Network - Basic Mechanics](https://youtu.be/1wAbCnD-M_I)
      * [블록미디어 용어 정리](https://www.blockmedia.co.kr/news/article_view/?gCode=AB200&idx=963&page=3&cate=IN100)
  - [ ] [플라즈마 (Plasma)](http://plasma.io/)
    * 참고 자료
      * [Plasma: Scalable Autonomous Smart Contracts](https://plasma.io/plasma.pdf)
      * [블록미디어 용어 정리](https://www.blockmedia.co.kr/news/article_view/?gCode=AB200&idx=926&page=3&cate=IN100)
      * [Ethereum Plasma MVP Overview](https://youtu.be/jTc_2tyT_lY)
      * [스케일링 해결책 - 4부 Side chain Solution - Ethereum - Plasma mvp
](https://steemit.com/coinkorea/@wansoon16/3-side-chain-solution-ethereum-plasma-mvp)
      * [Construction of a Plasma Chain 0x1](https://blog.omisego.network/construction-of-a-plasma-chain-0x1-614f6ebd1612)
      * [Plasma in 10 minutes](https://medium.com/chain-cloud-company-blog/plasma-in-10-minutes-c856da94e339)
      * [What is OmiseGO & The Plasma Protocol?](https://blockgeeks.com/guides/what-is-omisego-the-plasma-protocol/)
  - [ ] 샤딩 (Sharding)
    * 참고 자료
      * [블록미디어 용어 정리](https://www.blockmedia.co.kr/news/article_view/?gCode=AB200&idx=1494&page=1&cate=IN100)

- [x] 트랜잭션의 종류
  - [x] 온 체인 트랜잭션 (On-chain Transaction)
    * 단일(메인) 블록체인 네트워크 내에서 발생하는 트랜잭션
  - [x] [오프 체인 트랜잭션 (Off-chain Transaction)](https://en.bitcoin.it/wiki/Off-Chain_Transactions)
    * 메인 블록체인이 아닌 곳 (사이드 체인, 차일드 체인과 같은 메인 블록체인의 하위 블록체인 네트워크 일 수도 있고, 아예 블록체인이 아닌 네트워크 일수도 있다.)에서 발생하는 트랜잭션
    * 오프 체인 트랜잭션은 온 체인 트랜잭션의 문제점(속도, 프라이버시, 비용/확장성)을 보완하기 위해서 사용된다.
      * 속도 : 트랜잭션이 발생한 후 해당 트랜잭션이 네트워크에 전파되어 확정되는데 까지는 꽤 오랜 시간이 걸린다.
      * 프라이버시 : 블록체인에 올라가는 트랜잭션의 모든 내역은 공개 장부를 통해서 모든 사람들에게 공개된다.
      * 비용/확장성 : 트랜잭션 검증 시 채굴자에게 지불해야되는 비용이 발생. 초당 처리할 수 있는 트랜잭션의 수가 너무 적다.
    * 추가로 스마트 컨트랙트의 조건이 블록체인 상에서 해결할 수 없는 경우 (실제 환율, 경기 결과, 날씨 정보 등)에도 사용된다.
  * 참고 자료
    * [OFF-CHAIN TRANSACTIONS](http://rtwire.com/blog/2015/1/21/off-chain-transactions)
    * [What is an Off-chain Bitcoin Transaction?](https://themerkle.com/what-is-an-off-chain-bitcoin-transaction/)
    * [On Chain vs Off Chain](https://www.8wilson.com/blog/2018/1/12/on-chain-vs-off-chain)
    * [Understanding off-chain transactions in blockchain for fun and profit](https://medium.com/@liquidity.network/understanding-off-chain-transactions-in-blockchain-for-fun-and-profit-591e7e27ccc0)
    * [What is the difference between on-chain scaling and off-chain scaling?](https://bitcoin.stackexchange.com/questions/63375/what-is-the-difference-between-on-chain-scaling-and-off-chain-scaling)
- [ ] 오프 체인 트랜잭션 처리 방법
  - [ ] Payment Channels
    * 예 : 라이트닝 네트워크, 라이덴 네트워크
    * 참고 자료
      * [Micropayment Channel](https://bitcoin.org/en/developer-guide#micropayment-channel)
      * [What are State Channels?](https://blog.stephantual.com/what-are-state-channels-32a81f7accab)
      * [오프체인 트랜잭션 — 지불 채널](https://medium.com/@jjgjoojis/%EC%98%A4%ED%94%84%EC%B2%B4%EC%9D%B8-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%A7%80%EB%B6%88-%EC%B1%84%EB%84%90-11ac8cdfac8a)
      * [Understanding Payment Channels](https://blog.chainside.net/understanding-payment-channels-4ab018be79d4)
      * [Payment Channels Explained — What They Are & Why They’re Important
](https://blog.altcoin.io/payment-channels-explained-what-they-are-why-theyre-important-82d5046f073c)
  - [ ] [사이드 체인(Sidechains)](https://blockstream.com/technology/sidechains.pdf)
    * 예 : Loom Network's sidechains ([DAppChains](https://medium.com/loom-network/million-user-dapps-on-ethereum-an-introduction-to-application-specific-sidechains-c0fdc288c5e5), [ZombieChain](https://medium.com/loom-network/announcing-zombiechain-an-eos-like-dpos-sidechain-for-ethereum-dapps-e0eba6c244da))
    * 참고 자료
      * [DAppChains: 사이드체인을 통한 이더리움 DApp 확장](https://medium.com/loom-network-korean/dappchains-%EC%82%AC%EC%9D%B4%EB%93%9C%EC%B2%B4%EC%9D%B8%EC%9D%84-%ED%86%B5%ED%95%9C-%EC%9D%B4%EB%8D%94%EB%A6%AC%EC%9B%80-dapp-%ED%99%95%EC%9E%A5-f35f82b97aaa)
      * [사이드체인 (Sidechain)](http://www.seunghwanhan.com/2016/07/sidechain.html)
      * [Advancing the Art of Blockchain Technology](https://blockstream.com/technology/#sidechains)
      * [사이드 체인이란 무엇인가요](https://steemit.com/kr/@twinbraid/mdbfz)
      * [대안 체인과 사이드 체인은 뭘까](http://www.sciencetimes.co.kr/?news=%EB%8C%80%EC%95%88-%EC%B2%B4%EC%9D%B8%EA%B3%BC-%EC%82%AC%EC%9D%B4%EB%93%9C-%EC%B2%B4%EC%9D%B8%EC%9D%80-%EB%AD%98%EA%B9%8C)
      * [What are Sidechains?](https://hackernoon.com/what-are-sidechains-1c45ea2daf3)
      * [What exactly are sidechains?](https://www.quora.com/What-exactly-are-sidechains-blockchain)
      * [Explaining Side Chains, The Next Breakthrough In Blockchain](https://www.forbes.com/sites/shermanlee/2018/02/07/explaining-side-chains-the-next-breakthrough-in-blockchain/#731a319b52eb)
  - [ ] 인터 체인(Interchains)
    * 예 : COSMOS, ICON, AION
    * 참고 자료
      * [Chain Interoperability](https://static1.squarespace.com/static/55f73743e4b051cfcc0b02cf/t/5886800ecd0f68de303349b1/1485209617040/Chain+Interoperability.pdf) - Vitalik Buterin
      * [인터체인 프로젝트 비교](https://medium.com/@matthewminseokkim/%EC%9D%B8%ED%84%B0%EC%B2%B4%EC%9D%B8-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B9%84%EA%B5%90-2f1251163c1e)
  - [ ] 차일드 체인 (Childchains)
    * 예 : 플라즈마 (사이드 체인인 줄 알았는데, 플라즈마 논문에서 **Plasma is not a federated sidechain** 이라고 쓰여 있고 child blockchain, child chain 등의 단어를 사용한다.)
    * 참고 자료
      * [Child Chains and Side Chains](https://www.jelurida.com/child-chains-and-side-chains)
  - [ ] Credit-Based Solutions
    - [ ] Trusted Third Parties
    - [ ] Auditing
    - [ ] Proving Fraud

- [ ] 관련 기술
  - [ ] HTLC (Hashed Time Lock Contract)
    * [블록미디어 용어 정리](https://www.blockmedia.co.kr/news/article_view/?gCode=AB200&idx=375&page=5&cate=IN100)
  - [ ] 아토믹 스왑 (Atomic Swap)
    * [블록미디어 용어 정리](https://www.blockmedia.co.kr/news/article_view/?gCode=AB200&idx=683&page=4&cate=IN100)
  - [ ] 다중 서명 (Multi-signature)

- [ ] 포크 (Fork)
  - [ ] 우연한 포크 (Accidental fork)
  - [ ] 의도적 포크 (Intentional fork)
    - [ ] 소프트 포크 (Soft fork)
    - [ ] 하드 포크 (Hard fork)

- [ ] 합의 알고리즘 (Consensus algorithm) - [블록미디어 용어 정리](https://www.blockmedia.co.kr/news/article_view/?gCode=AB200&idx=230&page=7&cate=IN100)
  - [ ] 작업 증명, PoW (Proof of Work)
    * [블록 미디어 용어 정리](https://www.blockmedia.co.kr/news/article_view/?gCode=AB200&idx=234&page=7&cate=IN100)
  - [ ] 지분 증명, PoS (Proof of Stake)
    * [블록미디어 용어 정리](https://www.blockmedia.co.kr/news/article_view/?gCode=AB200&idx=386&page=5&cate=IN100)
  - [ ] 위임 지분 증명, DPos (Delegated Proof of Stake)
  - [ ] 소실 증명, PoB (Proof of Burn)
  
- [ ] 지갑 (Wallet)
  - [ ] 핫 월렛 (Hot wallet)
  - [ ] 콜드 월렛 (Cold wallet)
  - [ ] 종이 지갑 (Paper wallet)
  - [ ] 하드웨어 지갑 (H/W wallet)
  - [ ] 온라인 지갑 (Online wallet)
  - [ ] 거래소 지갑 (Exchange wallet)

- [ ] 오라클 문제
  - [ ] [오라클이란?](https://cointelegraph.com/explained/blockchain-oracles-explained)

- [ ] 기타
