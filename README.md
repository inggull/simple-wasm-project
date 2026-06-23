# simple-wasm-project

러스트로 빌드한 웹어셈블리 라이브러리를 자바스크립트에 적용해보는 간단한 프로젝트입니다.

## Build

웹어셈블리 컴파일러를 설치한다.

```shell
rustup target add wasm32-unknown-unknown
```

`.cargo/config` 에서 빌드 타겟을 지정했다면,

```shell
cargo build
```

지정하지 않았다면, 빌드 시 직접 지정해야 한다.

```shell
cargo build --target wasm32-unknown-unknown
```
