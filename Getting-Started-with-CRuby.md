
```console
$ curl -LO https://github.com/kateinoigakukun/ruby.wasm/releases/download/2022-03-28-a/ruby-head-wasm32-unknown-wasi-full.tar.gz
$ tar xfz ruby-head-wasm32-unknown-wasi-full.tar.gz
$ mv ruby-head-wasm32-unknown-wasi-full/usr/local/bin/ruby ruby.wasm
$ wasi-vfs pack ruby.wasm --mapdir /usr::ruby-head-wasm32-unknown-wasi-full/usr -o ruby.packed.wasm
```