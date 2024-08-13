# git command cheat sheet 

> github desktop, sourcetree 같은 관리 도구를 사용해서 형상 관리를 하면 편하긴 하지만, 가끔 이런 프로그램들이 오류가 발생할 때 git 커맨드를 이용하면 급할 때 유연하게 작업할 수 있다... 🫠

## setup & init

> github의 리포지토리(저장소)에 로컬에 있는 작업물을 최초로 연결 시키고 올릴 때 `git init`, `git clone` 명령어를 사용한다.

- [initializing git repository](https://github.com/choihayeong/choihayeong/wiki/initializing-git-repository)

## stage 

> 커밋하기 전 기본적인 프로세스는 add 명령어로 stage에 올리고 commit 명령어로 커밋 메시지를 작성하면 된다.

- 현재 작업 디렉토리 내 추가, 수정, 삭제된 파일을 보여주는 명령어

```bash
git status
```

- stage에 수정된 작업물을 추가할 때 쓰는 명령어

  * 수정된 전체 작업물을 stage에 추가할 땐 `-A`를 붙여주면 된다.

```bash
git add filename.md
git add foldername/filename.js
git add -A
```

- stage에 추가한 작업물을 다시 내리고 싶을 때(unstage) 쓰는 명령어

  * 전체 작업물을 내리고 싶을 땐 `git reset`만 입력하면 됨

```bash
git reset filename.md
git reset foldername/filename.js
git reset 
```

- stage에 올린 작업물을 commit(커밋)할 때 쓰는 명령어

```bash
git commit -m "커밋 메시지를 작성하세용"
```

## branch & merge

- 작업 중인 리포지토리 로컬 내 브랜치 확인

```bash
git branch
```

- 새로운 브랜치를 만들 때 `git branch [새로운 브랜치 이름]`

```bash
git branch new-branch-name
```

- 다른 브랜치로 이동(switch) `git branch [이동할 브랜치 이름]`

```bash
git switch migrated-branch
```

- 브랜치 체크아웃(checkout)

```bash
git checkout new-branch-name
git checkout main
```

- 로컬 브랜치 삭제

```bash
git branch -d old-branch-name
```

## push & pull

> stage 에서 add -> commit 이후에 저장소에 작업물을 올려야할 때 push 명령어를 사용한다. 작업물이 업데이트 되었다면 pull 명령어를 사용하여 받으면 된다.

- 저장소에 작업물 올리기

```bash
git push origin
```

- 업데이트 된 작업물 내려 받기(pull)

```bash
git pull
```

#### References

- [git command cheat sheet (pdf)](https://education.github.com/git-cheat-sheet-education.pdf)