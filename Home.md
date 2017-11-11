# ALIS ICOコントラクト
[![ALIS](https://alismedia.jp/img/logo.png)](https://alismedia.jp)  
このリポジトリは、[ALISプロジェクト](https://alismedia.jp)でICOを行うために作成したスマートコントラクトを管理しています。  

## このドキュメントの目的
日本でICOを実施するチーム・個人のエンジニアに、実績のあるコードをベースに日本語で技術情報を提供し日本でのICOを盛り上げることです。

## このコントラクトの概要
- このコントラクトには、約4億円(約13,180ETH)の調達実績があります。ALISが2017年09月に、日本をベースにICOを実施いたしました。
- EthereumベースのICOを想定しており、[Solidity](https://solidity.readthedocs.io/en/develop/)、[Truffle](http://truffleframework.com/)、[zeppelin-solidity](https://github.com/OpenZeppelin/zeppelin-solidity)、[Gnosis:MultiSigWallet ](https://github.com/gnosis/MultiSigWallet)を使用しています。
- ベスト・プラクティスに基づき、独自実装の部分を最小限に抑えライブラリを利用できる箇所はすべてライブラリへ寄せています。
- 独自実装部分にはすべてテストを書き、セキュリティには徹底的にこだわっています。

## 機能
このコントラクトは以下の機能を持ちます。

- 独自ERC20トークンの作成
  - burn
  - minting
- クラウドセール(ICO)
  - 交換レート変更
  - 上限設定
  - リファンド(下限値を下回ったときにEtherを返却)
  - プレセール(ホワイトリスト制御)
- マルチシグウォレット
- テスティング

## 今後のメンテナンス
ICOの実施を考える方が利用できるよう、ライブラリや使用ツール等の更新を行ってゆく予定です。  
コード改善のためのプルリクエストは大歓迎です、お気軽に投げてください。