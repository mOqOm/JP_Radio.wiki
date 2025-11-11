## JP_Radioのバージョンについて

JP_RadioはVolumioのバージョンに合わせて命名しております。  
例えばVolumio 3用のJP_Radioの場合であれば「v3.x.x」と先頭をv3としています。

## Volumioでのインストール方法
### Volumio 3でインストールする場合
※以下Gitコマンドでは、ブランチをv3.2.0に指定していますので、使用するブランチ(バージョン)に切り替えてください。
```
git clone https://github.com/mOqOm/JP_Radio.git -b v3.2.0
cd ./JP_Radio
npm install
npm run build
volumio plugin refresh
volumio vrestart
```

### Volumio 3でインストールする場合(master)
```
git clone https://github.com/mOqOm/JP_Radio.git
cd ./JP_Radio
npm install
mkdir -p /data/plugins/music_service/jp_radio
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