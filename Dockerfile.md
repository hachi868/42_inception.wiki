## FROM
```
FROM ubuntu:latest
```
Dockerfileのド頭で指定する必要がある  
OSやバージョン、セットアップ済みのイメージファイルを指定  
タグを省略するとlatestになる。

## RUN
```
RUN apt-get update && apt-get install -y nginx
```
イメージに変更を加える  
リモートリソースのDLなど

RUNの数が増えるだけレイヤー数が増えるのでなるべく&& \でつなぐ

## ADD
```
ADD index.html /var/www.html
```
ADD [ローカルpath] [コンテナ内path]  
ローカルpathのファイルをコンテナ内pathにコピーする  
圧縮ファイルは自動で展開される

## COPY
ADDの展開しないやつ。

セキュリティ、ファイルサイズの観点よりCOPYの方が望ましいとされている？

DockerfileにてなぜADDよりCOPYが望ましいのか  
https://qiita.com/momotaro98/items/bf34eef176cc2bdb6892

## CMD
```
CMD ["nginx", "-g", "daemon off;"]
```
コンテナ実行時に自動実行   
デフォルトの実行引数をしておく。ただしコマンドライン引数で上書きできる。

## ENTRYPOINT
コンテナの起動時に実行される実行可能ファイルを設定  
**CMDのコマンド実行時の上書き不可なやつ。**  
実行プロセス自体を指定する。  
**PID1に使う。**

## ENV
環境変数

## EXPOSE
ポート指定。
あくまで初期値、期待する番号を指定しておくためのもの。拘束しない？

## LABEL
ラベル指定

## USER
実行ユーザー名指定

## VOLUME
指定されたファイル、ディレクトリがボリュームであることを宣言。