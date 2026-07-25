## JP_Radioのバージョンについて

JP_RadioはVolumioのバージョンに合わせて命名しております。
例えばVolumio 4用のJP_Radioの場合であれば「v4.x.x」と先頭をv4としています。

## Volumioでのインストール方法
### Volumio 4でインストールする場合(v4.1.0・最新版)
※以下Gitコマンドでは、ブランチをv4.1.0に指定していますので、使用するブランチ(バージョン)に切り替えてください。
```
git clone https://github.com/mOqOm/JP_Radio.git -b v4.1.0
cd ./JP_Radio
npm install
npm run build
volumio plugin refresh
volumio vrestart
```

### Volumio 4でインストールする場合(v4.0.1相当・安定版/main)
※v4.0.1はmainブランチにマージ済みのため、ブランチ指定は不要です。
```
git clone https://github.com/mOqOm/JP_Radio.git
cd ./JP_Radio
npm install
npm run build
volumio plugin refresh
volumio vrestart
```

## 開発者向け情報

### Jestを使用したテストの実行方法について
プロジェクトをCloneし、ディレクトリに移動して以下コマンドを実行するとTestが実行されます。
```
npm test
```

#### UnitTest毎のJestの実行
```
npm test radiko-xml.util.test.ts
```

### ログを取得する(JP_Radioプラグインだけに絞る)
```
volumio livelog | grep --color=always jp_radio
```
