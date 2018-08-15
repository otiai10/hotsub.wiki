もくじ

1. [hotsubコマンドの調達](#1-hotsub%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E8%AA%BF%E9%81%94)
2. [依存ソフトウェアの調達](#2-%E4%BE%9D%E5%AD%98%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E3%81%AE%E8%AA%BF%E9%81%94)
    1. docoker-machine
    2. aws cli （AWSを使う場合）
3. [ハローワールドしてみましょう！](#%E3%83%8F%E3%83%AD%E3%83%BC%E3%83%AF%E3%83%BC%E3%83%AB%E3%83%89)

# 1. hotsubコマンドの調達

この[リリースページ](https://github.com/otiai10/hotsub/releases)から、お使いのOS向けの最新のtarファイルをダウンロードし、解凍してください。実行ファイルが手に入るので、必要があればPATHを通してください。

**！確認！**

```
./hotsub --help
```

# 2. 依存ソフトウェアの調達

hotsubプロジェクトでは、なるべく依存ソフトウェアが無いように努力していますが、今の所以下のものが必要です。

ⅰ. `docker-machine`

ⅱ. （AWSを使う場合） awsのcredentialファイル

## 2-ⅰ. docker-machineコマンドの調達

[このページ](https://docs.docker.com/machine/install-machine/)に従って、`docker-machine`コマンドをインストールしてください。Docker Toolboxを入れた人であれば、すでに手元にあるはずです。

**！確認！**

```
docker-machine version
```

## 2-ⅱ. aws credentials ファイルの調達

**！注意！ このステップは、AWSを使わない場合はスキップできます。**

aws cli がインストールされているとかんたんに調達できます。

```sh
# awscli のインストール
% pip install awscli
# 認証情報の入力
% aws configure
```

# ハローワールド！

何も考えずに、以下の２つのファイルを作成してみましょう。

1. hello.sh
2. hello.csv

`hello.sh`

```sh
#!/bin/sh

echo "Hello! My name is ${NAME}!"
```

`hello.csv`

```csv
--env NAME
John
Diana
Jack
Mary
```

準備はおわりです。さっそく、hotsubで、上記のタスクを分散並列実行してみます。

```sh
./hotsub run --script ./hello.sh --tasks ./hello.csv -v
```

！注意！ もし、AWSを使わず、VirtualBoxで実行する場合、 `--provider local` を付け足してください。