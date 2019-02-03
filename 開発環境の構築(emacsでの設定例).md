開発環境の構築方法
```
brew install go                                                                                                                   
export 'PATH=$PATH:/usr/local/opt/go/libexec/bin                                                                                  
export 'GOPATH=$HOME/go' >> ~/.bash_profile                                                                                       
go version                                                                                                                        
go get github.com/rogpeppe/godef                                                                                                  
go get -u github.com/nsf/gocode                                                                                                   
go get github.com/golang/lint/golint                                                                                              
go get github.com/kisielk/errcheck                                                                                                
brew install emacs                                                                                                                
brew install cask                                                                                                                 
cd ~/.emacs.d/                                                                                                                    
cask init                                                                                                                         
vi ~/.emacs.d/Cask                                                                                                                
cask install                                                                                                                      
vi ~/.emacs.d/init.el 
```
ビルドしたプログラムの実行方法
```
(setq scheme-program-name "~/bin/lisp")
```
