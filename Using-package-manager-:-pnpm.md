## Using package manager : pnpm

- (Win) 에러 발생시 관리자 권한으로 powershell 실행

```bash
corepack enable
corepack prepare pnpm@latest --activate
```

- 패키지 설치
```bash
pnpm install
```

<hr />

#### Reference
- [Stackoverflow](https://stackoverflow.com/questions/70577085/nodejs-will-not-enable-corepack-operation-not-permitted)