# Copilot in VS Code

## 커밋 메시지 자동작성하기

- VS Code 내 extenstions 또는 [Marketplace](https://marketplace.visualstudio.com/vscode)에서 [Github Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) 과 [Github Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) 설치

- VS Code 좌측 하단 내 사람 모양 아이콘으로 Github 로그인해서 연동해야함. <br />
![image](https://github.com/user-attachments/assets/a9da68ad-4069-4983-8ae3-eed6cf72df8f)

- 연동 후 사람 모양 아이콘 클릭 후 `Manage Trusted Extension` 으로 이동해서 상단 중앙에 나오는 계정 클릭

- VS Code &gt; File &gt; Preferences &gt; Settings에 들어가서 Open Settings(JSON) 으로 이동 (아래 이미지 에서 두 번째 아이콘) <br />
![image](https://github.com/user-attachments/assets/bd5c1062-95d4-48ca-8488-37fa0b7e83f7)

```json
{
  "github.copilot.chat.testGeneration.instructions": [
    {
      "text": "Always use vitest for testing React components."
    },
    {
      "text": "Use Jest for testing JavaScript code."
    },
    {
      "file": "code-style.md" // import instructions from file `code-style.md`
    }
  ],
  "github.copilot.chat.commitMessageGeneration.instructions": [
    {
      "text": "Always generate in Korean." // example
    }
  ]
}
```

- 루트폴더 내에서 `.github/copilot-instructions.md` 폴더 및 파일 생성

- SOURCE CONTROL 에서 커밋 메시지 적는 곳 옆에 별 모양 아이콘을 누르면 AI가 메시지 생성해줌 <br />
![image](https://github.com/user-attachments/assets/4f1bac86-7c0d-45c5-b57d-6ce82c587a7d)



#### 참고 링크

- [copilot, copilot chat 설치](https://spartacodingclub.kr/blog/github_copoilot)
- [VS Code: copilot-customization](https://code.visualstudio.com/docs/copilot/copilot-customization#_use-settings)
- [Personal Blog: 커밋 메시지 자동 작성](https://developer0hye.tistory.com/829)