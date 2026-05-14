# GitHub Pages 연동 설계

**날짜:** 2026-05-14  
**프로젝트:** 심연 과제 (Abyss)  
**레포:** https://github.com/Nekskin/A-cup-of-tea-and-a-moment-of-reflection

---

## 목표

로컬 `/Users/sangwoo/workspace/Abyss` 디렉토리를 GitHub 레포에 연결하고, GitHub Pages를 통해 외부에서 접근 가능한 웹사이트로 공개한다.

---

## 아키텍처

- **로컬 → GitHub:** git을 통해 `main` 브랜치에 push
- **빌드:** GitHub Pages가 Jekyll을 사용해 자동 빌드 (별도 CI/CD 불필요)
- **공개 URL:** `https://nekskin.github.io/A-cup-of-tea-and-a-moment-of-reflection/`

---

## 폴더 구조

```
Abyss/
├── _config.yml       # Jekyll 설정 (사이트 제목, 테마: minima)
├── index.md          # 메인 페이지
└── docs/             # 추가 문서 페이지 (필요시)
```

---

## 구성 요소

| 파일 | 역할 |
|------|------|
| `_config.yml` | Jekyll 테마(minima), 사이트 제목·설명 설정 |
| `index.md` | 과제 메인 페이지 |
| `.gitignore` | `_site/` 등 로컬 빌드 산출물 제외 |

---

## 배포 흐름

1. 로컬에서 `.md` 파일 작성/편집
2. `git add` + `git commit`
3. `git push origin main`
4. GitHub Pages가 자동으로 Jekyll 빌드 실행 (약 1~2분)
5. 공개 URL에서 확인

---

## GitHub Pages 활성화 방법

레포 → Settings → Pages → Source: `Deploy from a branch` → Branch: `main`, folder: `/ (root)`

---

## 제약사항

- Jekyll 빌드는 GitHub 서버에서 실행되므로 로컬 미리보기를 원하면 Ruby + Jekyll 설치 필요 (선택사항)
- 레포가 public이어야 GitHub Pages 무료 사용 가능
