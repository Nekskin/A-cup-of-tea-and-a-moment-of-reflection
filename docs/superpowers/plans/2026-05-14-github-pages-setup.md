# GitHub Pages 연동 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 로컬 Abyss 프로젝트를 GitHub 레포에 연결하고 GitHub Pages로 외부 공개 웹사이트를 만든다.

**Architecture:** 로컬 git 저장소를 초기화한 뒤 GitHub remote를 연결한다. Jekyll 설정 파일(`_config.yml`)과 메인 페이지(`index.md`)를 생성해 main 브랜치에 push하면 GitHub Pages가 자동으로 빌드·배포한다.

**Tech Stack:** Git, GitHub Pages, Jekyll (minima 테마), Markdown

---

### Task 1: Git 초기화 및 GitHub Remote 연결

**Files:**
- Create: `/Users/sangwoo/workspace/Abyss/.git/` (git init으로 생성)

- [ ] **Step 1: Git 초기화**

```bash
cd /Users/sangwoo/workspace/Abyss
git init
```

Expected output:
```
Initialized empty Git repository in /Users/sangwoo/workspace/Abyss/.git/
```

- [ ] **Step 2: 기본 브랜치를 main으로 설정**

```bash
git checkout -b main
```

Expected output:
```
Switched to a new branch 'main'
```

- [ ] **Step 3: GitHub Remote 추가**

```bash
git remote add origin https://github.com/Nekskin/A-cup-of-tea-and-a-moment-of-reflection.git
```

- [ ] **Step 4: Remote 연결 확인**

```bash
git remote -v
```

Expected output:
```
origin  https://github.com/Nekskin/A-cup-of-tea-and-a-moment-of-reflection.git (fetch)
origin  https://github.com/Nekskin/A-cup-of-tea-and-a-moment-of-reflection.git (push)
```

---

### Task 2: .gitignore 생성

**Files:**
- Create: `/Users/sangwoo/workspace/Abyss/.gitignore`

- [ ] **Step 1: .gitignore 파일 생성**

`/Users/sangwoo/workspace/Abyss/.gitignore` 파일을 생성하고 아래 내용 작성:

```
_site/
.sass-cache/
.jekyll-cache/
.jekyll-metadata
vendor/
.DS_Store
```

- [ ] **Step 2: 파일 확인**

```bash
cat /Users/sangwoo/workspace/Abyss/.gitignore
```

Expected: 위 내용이 출력됨

---

### Task 3: Jekyll 설정 파일 생성

**Files:**
- Create: `/Users/sangwoo/workspace/Abyss/_config.yml`

- [ ] **Step 1: _config.yml 생성**

`/Users/sangwoo/workspace/Abyss/_config.yml` 파일을 생성하고 아래 내용 작성:

```yaml
title: 심연
description: 심연 과제 포트폴리오
theme: minima
plugins:
  - jekyll-feed
```

- [ ] **Step 2: 파일 확인**

```bash
cat /Users/sangwoo/workspace/Abyss/_config.yml
```

Expected: 위 내용이 출력됨

---

### Task 4: 메인 페이지(index.md) 생성

**Files:**
- Create: `/Users/sangwoo/workspace/Abyss/index.md`

- [ ] **Step 1: index.md 생성**

`/Users/sangwoo/workspace/Abyss/index.md` 파일을 생성하고 아래 내용 작성:

```markdown
---
layout: home
title: 심연
---

# 심연

심연 과제 포트폴리오입니다.

## 소개

내용을 이곳에 작성하세요.
```

- [ ] **Step 2: 파일 확인**

```bash
cat /Users/sangwoo/workspace/Abyss/index.md
```

Expected: 위 내용이 출력됨

---

### Task 5: 첫 커밋 및 GitHub Push

**Files:**
- Modify: 모든 생성 파일 스테이징

- [ ] **Step 1: 모든 파일 스테이징**

```bash
cd /Users/sangwoo/workspace/Abyss
git add .gitignore _config.yml index.md docs/
```

- [ ] **Step 2: 스테이징 확인**

```bash
git status
```

Expected:
```
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   .gitignore
        new file:   _config.yml
        new file:   docs/superpowers/plans/2026-05-14-github-pages-setup.md
        new file:   docs/superpowers/specs/2026-05-14-github-pages-setup-design.md
        new file:   index.md
```

- [ ] **Step 3: 첫 커밋**

```bash
git commit -m "feat: 심연 과제 GitHub Pages 초기 설정

- Jekyll minima 테마 적용
- 메인 페이지(index.md) 추가
- .gitignore 추가"
```

- [ ] **Step 4: GitHub 원격 변경사항 병합 (README 등 있을 경우)**

GitHub 레포에 README 등이 있을 경우 push 전에 pull 필요:

```bash
git pull origin main --allow-unrelated-histories
```

충돌이 없으면 자동 병합됨. 충돌 시 파일을 열어 직접 해결 후 `git add .` → `git commit`.

- [ ] **Step 5: GitHub에 Push**

```bash
git push -u origin main
```

Expected: GitHub 인증 후 push 완료 메시지 출력

> **Note:** GitHub 인증이 필요할 수 있음. Personal Access Token(PAT) 또는 SSH 키가 설정되어 있어야 함. 없다면 GitHub → Settings → Developer settings → Personal access tokens에서 생성.

- [ ] **Step 6: Push 확인**

```bash
git log --oneline
```

Expected: 첫 커밋 해시와 메시지가 표시됨

---

### Task 6: GitHub Pages 활성화 (수동)

이 단계는 GitHub 웹사이트에서 직접 수행해야 합니다.

- [ ] **Step 1: 레포 Settings 이동**

https://github.com/Nekskin/A-cup-of-tea-and-a-moment-of-reflection/settings/pages 접속

- [ ] **Step 2: Pages 소스 설정**

- Source: `Deploy from a branch` 선택
- Branch: `main` 선택
- Folder: `/ (root)` 선택
- Save 클릭

- [ ] **Step 3: 배포 확인 (1~2분 대기)**

```
https://nekskin.github.io/A-cup-of-tea-and-a-moment-of-reflection/
```

위 URL에서 사이트가 보이면 완료.

---

## 완료 기준

- [ ] `git remote -v`에 origin이 올바르게 표시됨
- [ ] GitHub 레포에 파일이 push됨
- [ ] `https://nekskin.github.io/A-cup-of-tea-and-a-moment-of-reflection/` 접속 시 페이지가 표시됨
