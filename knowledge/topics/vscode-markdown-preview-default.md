---
title: VS Code에서 Markdown 파일을 뷰어(프리뷰) 모드로 자동 열기
tags: [vscode, markdown, settings]
created: 2026-12-12
updated: 2026-12-12
---

# VS Code — Markdown 파일 열 때 자동으로 미리보기(뷰어) 모드로 열기

## 설정 방법

`settings.json`에 아래 한 줄을 추가한다.

```jsonc
// VS Code settings.json (Ctrl + Shift + P → "Preferences: Open User Settings (JSON)")
{
    "workbench.editorAssociations": {
        "*.md": "vscode.markdown.preview.editor"
    }
}
```

## 효과

| 설정 전 | 설정 후 |
|---------|---------|
| `.md` 파일 클릭 → 소스 코드(편집 모드) | `.md` 파일 클릭 → 렌더링된 미리보기(뷰어 모드) |

## 편집하고 싶을 때는?

미리보기 상태에서 우측 상단의 **연필 아이콘** (또는 파일 탭을 더블클릭)을 누르면 편집 모드로 전환된다.

## 다른 옵션: 나란히 보기 (Split)

미리보기와 편집을 동시에 보고 싶다면 위 설정 대신 단축키를 사용한다:

- `Ctrl + K V` — 오른쪽에 미리보기 패널 열기 (편집 + 미리보기 나란히)
- `Ctrl + Shift + V` — 현재 탭을 미리보기로 전환
