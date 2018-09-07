## 트랜잭션 전송 과정
1. 트랜잭션 내용 작성<br>
A가 B한테 1 ETH를 보내겠다.
2. 개인키로 서명<br>
이 트랜잭션은 A가 생성한 트랜잭션이 맞다.
3. 서명 된 트랜잭션 내용을 블록체인 네트워크에 전송<br>
Parity, MyEtherWallet, MetaMask 등등

### 핫 월렛 vs 콜드 월렛
* 핫 월렛
  * 1, 2, 3번 과정을 모두 온라인 상태에서 진행
  * 해킹으로 데이터가 유출되면 개인키도 같이 유출 될 위험이 있음.
* 콜드 월렛
  * 1, 2번 과정은 오프라인 상태에서 진행하고 3번 과정만 온라인 상태에서 진행
  * 해킹으로 인해 개인키가 유출 될 위험이 없음.

## 데이터
* 핫 데이터<br>
자주 사용하는 데이터
* 콜드 데이터<br>
자주 사용되지 않지만 보관이 필요한 데이터

## 스토리지
**데이터 저장소**
* 핫 스토리지<br>
핫 데이터를 저장하는 저장소. 빠르게 접근할 수 있어야 한다. (속도 > 용량)
* 콜드 스토리지<br>
콜드 데이터를 저장하는 저장소. 많은 데이터를 저장할 수 있어야 한다. (속도 < 용량)

## 월렛
**단순히 개인키를 저장하는 것 이 외의 더 많은 기능을 제공**
* 새로운 계정 생성
* 서명 생성
* 트랜잭션 생성
* 추가 적인 보안 설정 (패턴, 지문, 안면 인식 등)

### 핫 월렛
**온라인에 연결 된 핫 스토리지에 프라이빗키를 저장하고 있어서 바로 출금이 가능한 지갑**
* 종류
  * 온라인 지갑 (MetaMask, Jaxx)
  * 거래소 지갑
* 보안
  * 2FA(Two-Factor Authentication) : 지문, OTP, PIN

### 콜드 월렛
**온라인에 연결되어 있지 않는 콜드 스토리지에 프라이빗키를 저장하고 있어서 바로 출금이 불가능한 지갑**
* 종류
  * USB 메모리
  * 종이 지갑
  * 머리 속에 기억
  * 하드웨어 월렛 (Trezor, Nano Ledger S)

## 거래소의 월렛 운영방식
* 핫 월렛을 사용하지만 콜드월렛에 대부분 자산을 저장해두면서 안전하게 보호함
* 은행의 지급 준비율처럼 당장 필요로 하는 만큼만 핫 월렛에 저장해서 사용
* 거래소에서 일어나는 거래들은 실시간으로 블록체인에 기록되지 않는다.
* 중앙화 된 서버의 데이터베이스 상에서만 기록을 하고 일정 주기를 두고 블록체인에 기록한다.
* [거래소별 콜드월렛 비율 문의 결과](https://steemit.com/kr/@hozaebox/64gsz1)

## 멀티 시그 월렛
* M of N : N개의 개인키 중에서 M개의 키에 의해 출금 서명이 되어야지만 출금이 이루어지는 지갑
* 자산을 1인이 단독으로는 출금하지 못하고 2인 이상의 동의가 있어야 출금할 수 있는 형태
* 스마트 컨트랙트 형태로 구현되어 있는 일종의 dApp

### 예시
* 에스크로 : 구매자, 판매자, 중개자의 2 of 3
  * 정상적인 구매/판매가 이뤄진 경우 3명 모두 서명
  * 구매자가 정당한 사유로 환불 요청한 경우 : 구매자, 중개자 만 서명하면 환불 가능
  * 판매자가 정당한 사유로 판매를 철회 한 경우 : 판매자, 중개자 만 서명하면 철회 가능
* 자녀양육비 : 부, 모, 자녀의 2 of 3 (3 of 3???)
  * 자녀는 부모 양측의 승인을 받아야 돈을 쓸 수 있음
  * 부모는 양측이 동의하지 않는 이상 자녀에게서 돈을 가져올 수 없음

# 참고자료
* [콜드 스토리지 - 나무위키](https://namu.wiki/w/%EC%BD%9C%EB%93%9C%20%EC%8A%A4%ED%86%A0%EB%A6%AC%EC%A7%80)
* [클라우드 스토리지와 핫•콜드 데이터](http://blog.directcloud.net/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EC%8A%A4%ED%86%A0%EB%A6%AC%EC%A7%80%EC%99%80-%ED%95%AB%E2%80%A2%EC%BD%9C%EB%93%9C-%EB%8D%B0%EC%9D%B4%ED%84%B0/)
* [[코인기본 #8] 핫월렛과 콜드월렛을 구분하는건](https://steemit.com/coinkorea/@browniebear/3drnwm-8)
* [[블록집착남] 핫월렛(Hot wallet), 콜드월렛(Cold wallet), 멀티시그월렛(Multi-Sig wallet)! 지갑에도 종류가 있다](https://steemit.com/kr/@coinsight/hot-wallet-cold-wallet-multi-sig-wallet)
* [[쫄불] 쫄지마 블록체인 #40회: 핫월렛과 콜드월렛의 개념 hot & cold wallet](https://steemit.com/kr/@powerguy/40-hot-and-cold-wallet)
* [The Top 10 Best Ethereum Wallets (2018 Edition)](https://coinsutra.com/best-etherum-wallets/)
* [Best Ethereum Wallet (2018 Update) – 5 Options Reviewed](https://99bitcoins.com/best-ethereum-wallet-review/)
* [[Info] 암호화폐 월렛(Crypto Wallets)](https://m.blog.naver.com/po8korea/221329379366)