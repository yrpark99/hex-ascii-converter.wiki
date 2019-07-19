## 빌드 환경 구축
1. [Node.js 홈페이지](https://nodejs.org/ko/)에서 node.js를 다운받아서 설치한다.
2. 아래와 같이 vsce 패키지를 global로 설치한다.<br/>
   ```
   npm install -g vsce
   ```

## 소스 다운로드
```
git clone https://github.com/yrpark99/hex-ascii-converter/
```

## 소스 빌드 (결과로 vsix 패키지 파일이 생성됨)
```
cd hex-ascii-converter
npm install
vsce package
```

## VSCode에서 vsix 패키지 파일 설치
* Command Palette에서 `>Extensions: Install from VSIX...` 실행하여 빌드된 vsix 파일을 선택하면 설치된다.
* 또는 Marketplace에서 [hex-ascii-converter](https://marketplace.visualstudio.com/items?itemName=yrpark99.hex-ascii-converter) 설치


