```
[kunohi@centos7-dev-docker src]$ ls web
web_wasm.go  webapi.go  webapi_test.go
[kunohi@centos7-dev-docker src]$ go run lisp_wasm_main.go 
# command-line-arguments
./lisp_wasm_main.go:19:2: undefined: web.StartWebAseembly
[kunohi@centos7-dev-docker src]$ 
```
以下で解決
```
[kunohi@centos7-dev-docker src]$ mv web/web_wasm.go web/wasm.go
[kunohi@centos7-dev-docker src]$ go run lisp_wasm_main.go 
2019/02/01 17:46:06 listening on ":9000"...
^Csignal: interrupt
[kunohi@centos7-dev-docker src]$ 
```