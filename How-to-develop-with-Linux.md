Install docker

```
user@localhost $ git clone https://github.com/metacoma/silverkey
user@localhost $ cd silverkey
user@localhost $ mkdir artifacts
# build first time
user@localhost $ docker run -v `pwd`/src:/go/src/silverkey-golang-client -w /go/src/silverkey-golang-client -v `pwd`/artifacts:/artifacts  --entrypoint /bin/sh -it --rm metacoma/silverkey-golang-client:latest -c 'GOOS=linux CC=clang CXX=clang++ go build -o /artifacts/silverkey_linux silverkey-client.go'
user@localhost $ ls -l artifacts/
total 14496
-rwxr-xr-x 1 user user 14842000 ### 31 23:18 silverkey_linux
# make changes
user@localhost $ vim src/silverkey-client.go
# build again
user@localhost $ docker run -v `pwd`/src:/go/src/silverkey-golang-client -w /go/src/silverkey-golang-client -v `pwd`/artifacts:/artifacts  --entrypoint /bin/sh -it --rm metacoma/silverkey-golang-client:latest -c 'GOOS=linux CC=clang CXX=clang++ go build -o /artifacts/silverkey_linux silverkey-client.go'
```