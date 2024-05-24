# initializing git repository

- 현재 작업 중인 폴더에 터미널을 열어서 `git init` 명령어 실행

- `.gitignore` 파일 생성 후 git 저장소에 올리지 않을 폴더/파일명 작성 다음과 같이 작성 (필요한 부분이 있으면 추가)

  * 주로 `node_modules`, `package-lock.json`, `build`, `dist` 파일 등을 git 저장소에 올리지 않음

```.gitignore
# .gitignore

node_modules/
*-lock.json
```

- 최초 커밋 (다음 명령어를 순서대로 실행)

```bash
git add -A
git commit -m "커밋 메시지"
```

- 원격 저장소에 푸시 (다음 명렁어 순서대로 실행)

```bash
git remote add origin https://github.com/[본인 github 계정]/your-project
git push origin master
```

- 최초 커밋 후 푸시할 때 또는 다음 커밋 후 푸시할 때 다음 명령어를 입력해야할 수도 있다.

```
git push --set-upstream origin master
```

### 참고 링크

- [git init 명령어로 Git 저장소 생성하기](https://www.daleseo.com/git-init/)
