docker hubに登録していない場合はビルド
```
cd scheme
docker build --target=go-scheme -t hidekuno/go-scheme --file=../Dockerfile .
docker login
docker push hidekuno/go-scheme
docker logout
```