# 코드 작성 규칙

<aside>
<img src="/icons/info-alternate_blue.svg" alt="/icons/info-alternate_blue.svg" width="40px" /> **컨벤션이 필요한 이유**

---

자바스크립트는 타 언어 대비 문법이 유연한 편이기 때문에 개발자 간 코드 작성 규칙이 없다면 협업 시 타인이 작성한 코드의 의도나 흐름을 파악하거나 오류의 원인을 찾기 어려워요.
그렇기 때문에 컨벤션을 규정하고 준수하여 가독성과 유지보수 용이성의 향상을 기대할 수 있어요.
여러 아티클을 참고하여 규칙을 확립하고 프로젝트를 진행해 보세요.

⎋ [[코딩 컨벤션 by TOAST UI](https://ui.toast.com/fe-guide/ko_CODING-CONVENTION#%EB%B0%B0%EC%97%B4%EA%B3%BC-%EA%B0%9D%EC%B2%B4)](https://ui.toast.com/fe-guide/ko_CODING-CONVENTION#%EB%B0%B0%EC%97%B4%EA%B3%BC-%EA%B0%9D%EC%B2%B4)

⎋ [[Airbnb JavaScript Style Guide by Airbnb](https://github.com/airbnb/javascript)](https://github.com/airbnb/javascript)

⎋ [[Google JavaScript Style Guide by Google](https://google.github.io/styleguide/jsguide.html)](https://google.github.io/styleguide/jsguide.html)

⎋ [[styleguide by banksalad](https://github.com/banksalad/styleguide)](https://github.com/banksalad/styleguide)

</aside>

## General Rules

- ESLint
    - 설정값(.eslintrc.js)
        
        ```jsx
        module.exports = {
          env: {
            browser: true,
            es2021: true,
          },
          extends: ["eslint:recommended", "plugin:react/recommended"],
          overrides: [
            {
              env: {
                node: true,
              },
              files: [".eslintrc.{js,cjs}"],
              parserOptions: {
                sourceType: "script",
              },
            },
          ],
          parserOptions: {
            ecmaVersion: "latest",
            sourceType: "module",
          },
          plugins: ["react"],
          rules: {
            "react/prop-types": "off",
            "react/react-in-jsx-scope": "off",
            "no-unused-vars": 0,
          },
        };
        ```
        
- baseURL 설정 ⇒ 절대경로
- Prettier
    - 설정값(.prettierrc)
        
        ```jsx
        {
          "printWidth": 100,
          "tabWidth": 2,
          "useTabs": false,
          "semi": false,
          "singleQuote": true,
          "trailingComma": "all",
        }
        ```
        

## Javascript Rules

- function 함수형, 화살표 함수형
    - 컴포넌트 선언에서는 `export default function MyPage () {}`
    - 그 외의 함수들은 다 화살표 함수 사용 `const myFunction = () => {}`
- `변수` 이름 규칙 : `카멜케이스`
    - `명사(전치사)명사`
        - e.g. 다리 위의 무게값 ⇒ weightOnBridge
    - boolean 값은 `is명사, has명사, can명사`
        - [[참고](https://dev.to/michi/tips-on-naming-boolean-variables-cleaner-code-35ig)](https://dev.to/michi/tips-on-naming-boolean-variables-cleaner-code-35ig)
    - `상수`는 대문자 스네이크 표기법 사용
        - ``SYMBOLIC_CONSTANTS``
- `함수` 이름 규칙 : `카멜케이스`
    - 함수 이름만 봐도 무슨 동작을 하는지 알 수 있게 합니다.
    - 함수의 이름은 **동사**로 시작합니다
        - ex. **`get**XXX, **convert**AtoBFormat..`
    - 함수가 하는 동작이 2개 이상일 경우, 가독성 및 디버깅 편의성을 위해 함수를 쪼개보기.
        - ex. map 하고 filter하는 함수를 → map 함수 1개, filter함수 1개로 나누기.
- URL, HTML 같은 범용적인 대문자 약어는 대문자 그대로 사용
- (지역 변수 or private 변수)명은 '_'로 시작
- 외부 모듈과 내부 모듈을 구분하여 사용
    - 외부 모듈과 내부 모듈을 변수 참조할 때, 선언 사이에 공백을 두면 가독성이 좋아진다.

```jsx
// 외부에서 가져온 모듈 (react, styled 등)
const lodash = require('lodash');
const $ = require(jquery);
const handlebars = require('handlebars');
const d3 = require('d3');

// 우리들이 만들어서 내부에서 가져온 모듈
const pluginFactory from '../../factories/pluginFactory';
const predicate from '../../helpers/predicate';
const raphaelRenderUtil from '../../plugins/raphaelRenderUtil';

// assets
```

## Reactjs Rules

- 컴포넌트 내부 함수 작성 순서
    1. custom hooks 셋업
    2. 상태(useState), 전역상태(useContext, useReducer, useEffect) 셋업
    3. swagger 요청 쿼리(API)
    4. 이벤트성 함수(`onXXX`로 작동하는 등록, 수정, 삭제..) 
        
        ```jsx
        const handle.. => () => {}
        ```
        

## CSS Rules

- CSS 작성 순서 : ****모질라 CSS Coding Convention

1. 레이아웃/위치 관련
2. 크기 관련
3. 색상 관련
4. 기타
참고 링크:**** [[https://velog.io/@leejpsd/NHN-코딩-컨벤션에-따른-CSS-선언순서-PostCSS-Sorting-이용하기](https://velog.io/@leejpsd/NHN-%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98%EC%97%90-%EB%94%B0%EB%A5%B8-CSS-%EC%84%A0%EC%96%B8%EC%88%9C%EC%84%9C-PostCSS-Sorting-%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0)](https://velog.io/@leejpsd/NHN-%EC%BD%94%EB%94%A9-%EC%BB%A8%EB%B2%A4%EC%85%98%EC%97%90-%EB%94%B0%EB%A5%B8-CSS-%EC%84%A0%EC%96%B8%EC%88%9C%EC%84%9C-PostCSS-Sorting-%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0)
1. display
    1. flex / grid
    2. justify-contents / align-items
2. position
3. width / height
4. padding / margin
5. border / background
6. color / font
7. text-decoration
8. text-align / vertical-align
9. white-space
10. other 

```css
.myClass {
 ├── 객체의 노출여부와 표현방식
 │   ├── display
 │   └── list-style
 │
 ├── 위치와 좌표
 │   ├── position
 │   ├── float
 │   └── clear
 │
 ├── 크기와 여백
 │   ├── width / height
 │   └── padding / margin
 │
 ├── 윤곽과 배경
 │   └── border / background
 │
 ├── 글자와 정렬
 │   ├── corlor / font
 │   ├── text-decoration
 │   ├── text-align / vertical-align
 │   └── white-space
 │
 └── 내용
     └── content
```

- 편한 방식대로 쭉쭉 써 내려가고나서 나중에 조금 수고를 들여 순서를 바꿔주는 것으로 충분
    - 위 속성 외에도 아직도 남아있는 속성들이 몇 가지 있습니다.
    - 나머지는 당신의 몫입니다.
    - 올바른 것도 없고 틀린 것도 없습니다.
- 반응형도 마찬가지로 위와 같은 순서로 작성합니다.

```jsx
export const SearchWrapper = styled.div`
	display: flex;
	justify-content: space-between;

	@media ${breakPoints.tablet} {
		flex-direction: column;
		justify-content: center;
		align-items: center;
	}

	@media ${breakPoints.mobile} {
		flex-direction: column;
		justify-content: center;
		align-items: center;
	}
`
```

- 미디어쿼리 파일

```jsx
export const breakPoints = {
  tablet: '(min-width: 768px) and (max-width: 1320px)',
  mobile: '(max-width: 767px)',
  tabletvertical: '(min-width:768) and (max-width:871px)',
}
```

## File Rules

- **components 안에서 사용할때는 reutrn문 먼저 ⇒ styled-components**

```jsx
├── public/
│   ├── index.html
│   ├── images/ <- 로고 같은 대표적인, 반복적인 이미지(절대경로로 사용할것들)
│   └── fonts/
├── src/
│   ├── common/utils/
│   ├── api/
│   ├── assets/
│   │   └── images <- .svg로!! (각 컴포넌트 안에쓰이는 자잘이들)
│   ├── components/
│   ├── pages/
│   └── App.js 
├── index.js
├── .eslintrc.js
├── .gitignore
├── .prettierrc
├── package-lock.json
├── package.json
└── README.md
```

## Git Rules

- **어느 정도 작업이 완료되면 Merge PR 올리기!!!**
    - PR은 각자 올려서 머지

- **브랜치 구조**
    - main
        - 최종본
    - backup 용 브랜치
        - `backup`
        - 매일 백업
    - 개발용 브랜치
        - `dev/post` `dev/landing`
        - 각 작업이 마무리되면, `dev` 브랜치에 머지
    
- 커밋 메세지
    - **Feat(signin.js)**: 로그인 페이지 로직 추가
        - 해당하는 파일 적기
    - **Design(signin.js)**: css 스타일만 수정
    - Fix(signin.js): 기능 수정
        - e.g. `FIX: 카카오맵 오타 수정`
    - Merge(signin.js): 브랜치 병합
    - Hotfix(signin.js): 버그난 거 수정
    - **Refactor(signin.js)**: 리팩토링