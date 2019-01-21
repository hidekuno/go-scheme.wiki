X11サーバへのアクセスを許可する
```
xhost + 127.0.0.1
```
コンテナのbashを起動する
```
docker exec -it go-scheme bash
```
dockerコンテナ→Xquatzへ接続するためDISPLAY変数を設定
```
export DISPLAY=docker.for.mac.localhost:0
```