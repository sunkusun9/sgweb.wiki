요즘 Front-end 개발 체계는 Node.js 에서 비롯되는 것으로 보입니다.

물론 Back-end까지도 Node.js를 사용하지만, 먼저 Front-end 개발 관점에서 Node.js를 리서치하고자 합니다.

# NodeJS Introduction

- Google Chrome에 탑재된 V8 javascipt 엔진을 바탕으로 만들어졌습니다.

- NodeJS는 비동기 IO를 효과적으로 처리하기 위한 기능을 기본적으로 제공을 해줍니다. 

## 설치

[Node.js 설치](https://nodejs.org/en/download)

[WSL에서 nodejs 구성 방법](https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-wsl)

## 개발 환경

VSCode를 통한 개발 환경을 구축해봅니다. 

Windows에서 wsl를 사용하면 편집과 디버깅을 모두 지원받을 수 있다고 합니다.

1. Remote Development Extension을 설치합니다.


## 실행

커맨드 라인에서, 
```
node
```
를 실행시키면 python 처럼 interpreter 환경으로 진입할 수 있습니다. 

Ctrl + C로도 빠져나올 수도 있지만, 
```
process.exit()
```
로 빠져 나올 수 있습니다.

Node.js 튜토리얼을 보면 cjs와 mjs로 구분하여 코드를 제공하고 있는데, 이것의 의미는 다음과 같습니다.

cjs vs. mjs: 모듈을 불러오고 내보내는 체계

CommonJS (cjs): Node.js 초기에 도입된 모듈 시스템입니다. require() 함수를 사용하여 모듈을 가져오고, module.exports나 exports를 사용하여 모듈을 내보냅니다. 

```
// 모듈 가져오기
const myModule = require('./myModule');

// 모듈 내보내기
module.exports = { foo: 'bar' };

```
ES Module (mjs): ECMAScript 모듈 시스템을 나타냅니다. ECMAScript 6(ECMAScript 2015)부터 도입되었으며, import와 export 키워드를 사용하여 모듈을 가져오고 내보냅니다. 
```
// 모듈 가져오기
import myModule from './myModule.js';

// 모듈 내보내기
export const foo = 'bar';

```

Node.js에서는 일반적으로 .js 확장자를 사용하여 CommonJS를 사용하는 파일과 ECMAScript 모듈을 사용하는 파일을 구분합니다. 그러나 ECMAScript 모듈을 사용하려면 .mjs 확장자를 사용해야 합니다. 

Node.js 12버전 이후로는 .js 파일에서도 ECMAScript 모듈을 사용할 수 있지만, package.json 파일에 "type": "module"을 설정해주어야 합니다.