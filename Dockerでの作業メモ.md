docker hubに登録していない場合はビルド
```
docker build --tag=go-scheme --file=Dockerfile .
```
している場合はリポジトリからpull
```
docker pull hidekuno/go-scheme
```
イメージが出来た後の手順
```
docker run -i --name go-scheme -e DISPLAY=172.16.43.12:0.0 hidekuno/go-scheme /root/go-scheme/src/lisp_draw_main
docker restart go-scheme
docker exec -it -e DISPLAY=172.16.43.12:0.0 go-scheme /root/go-scheme/src/lisp_draw_main
```

イメージが出来た後の手順(その2)
```
docker run -i --name go-scheme -e DISPLAY=172.16.43.12:0.0 hidekuno/go-scheme /root/go-scheme/src/lisp_draw_main
docker start go-scheme
```

サンプルプログラムの動かし方
```
(load-file "/root/go-scheme/examples/sicp/abstract-data.scm")
(load-file "/root/go-scheme/examples/sicp/painter.scm")
(load-file "/root/go-scheme/examples/sicp/wave.scm")
((square-limit wave 4) frame)
```

local build
```
docker build --target=go-scheme -t hidekuno/go-scheme --file=Dockerfile .
docker login
docker push hidekuno/go-scheme
docker logout
docker run -it --name go-scheme hidekuno/go-scheme /root/lisp_main
docker run -it --name go-scheme -e DISPLAY=172.16.43.12:0.0 hidekuno/go-scheme /root/lisp_draw_main
docker run -it --name go-scheme -e DISPLAY=docker.for.mac.localhost:0 hidekuno/go-scheme /root/lisp_draw_main
```