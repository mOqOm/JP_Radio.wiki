## JP_Radioのバージョンについて

JP_RadioはVolumioのバージョンに合わせて命名しております。  
例えばVolumio 3用のJP_Radioの場合であれば「v3.x.x」と先頭にv3としています。

## Volumioでのインストール方法
### Volumio 3でインストールする場合
※以下Gitコマンドでは、ブランチをv3.2.0に指定していますので、使用になるブランチに切り替えてください。
```
git clone https://github.com/mOqOm/JP_Radio.git -b v3.2.0
cd ./JP_Radio
npm install
npm run build
mkdir -p /data/plugins/music_service/jp_radio
volumio plugin refresh
volumio vrestart
```

## 開発者向け情報

### Jestを使用したテストの実行方法について
プロジェクトをCloneし、ディレクトリに移動して以下コマンドを実行するとTestが実行されます。
```
npm test
```

### ログを取得する(JP_Radioプラグインだけに絞る)
```
volumio livelog | grep --color=always jp_radio
```