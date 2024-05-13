# Prettier Setting 

> Prettier Setting for Developing Environment

## Installation

- 현재 진행중인 프로젝트의 폴더 내 터미널을 열어 다음과 같이 설치

```bash
npm install --save-dev --save-exact prettier
```

- root 폴더 내 `.prettierrc` 파일 생성 후 다음과 같이 작성 (api 문서를 보면서 본인이 원하는대로 커스텀 해도 됨)

```
{
  "tabWidth": 2,
  "useTabs": false,
  "singleQuote": false,
  "printWidth": 80
}
```

- `.prettierignore` 파일 생성 후 다음과 같이 작성

```ignore
# Ignore artifacts:
dist
public
```

- 다음 명령어로 formatting 한 번 시켜줌

```bash
npx prettier . --write
```

## git hooks

> git에 커밋 하고 푸시할 때 prettier formatting이 자동으로 적용되면서 저장소에 올라간다. (`husky`, `lint-staged` 설치)

- 다음 순서대로 터미널 커맨드 창에 입력

```bash
npm install --save-dev husky lint-staged
npx husky init
node --eval "fs.writeFileSync('.husky/pre-commit','npx lint-staged\n')"
```

- `package.json`에 다음을 추가

```json
{
  "lint-staged": {
    "**/*": "prettier --write --ignore-unknown"
  }
}
```

### 참고 링크
- [Prettier Official Site](https://prettier.io/docs/en/install.html)