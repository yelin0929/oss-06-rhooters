# oss-06-rhooters

> 📣 한양대학교 응원단 루터스(RHooters) 소개 사이트 · 오픈소스개발과 활용 6조 팀 프로젝트

한양대학교 공식 응원단 **루터스(RHooters)**를 소개하는 웹사이트입니다.
루터스가 어떤 응원단인지, 어떤 활동을 하는지, 어떻게 가입할 수 있는지를 한곳에서 볼 수 있도록 만들었습니다.

🔗 **사이트 주소**: [루터스 사이트](https://yelin0929.github.io/oss-06-rhooters/)

---

## 👥 팀원과 역할

| 역할 | 이름 (GitHub) | 담당 페이지 | 추가 업무 |
|---|---|---|---|
| 팀장 | 김예린 (@yelin0929) | 가입 안내 `join.html` | 저장소·일정 관리, 팀원 초대, 브랜치 보호 규칙 설정 |
| 문서 담당 | 정보영 (@jby0628) | 루터스 소개 `about.html` | README·회의록 작성, 이미지 출처·AI 활용 내역 정리, 발표 자료 취합 |
| 디자인 담당 | 김은서 (@kesdmstjo7-bot) | 활동 1 `activities1.html` | 공통 CSS 제작, 색상·글꼴·레이아웃 통일, 와이어프레임 정리 |
| 품질 담당 | 유현서 (@HyseoE) | 활동 2 `activities2.html` | 링크·이미지 오류 확인, PC·모바일 화면 점검, 리뷰 누락 PR 확인 |

공통 홈(`index.html`)은 팀장이 기본 뼈대를 만들고 팀원 모두가 검토했습니다.

---

## 🗂️ 페이지 구성

| 페이지 | 파일 | 내용 |
|---|---|---|
| 홈 | `index.html` | 대표 사진, 짧은 소개, 각 페이지 바로가기 |
| 루터스 소개 | `pages/about.html` | 응원단 소개, 역사, 이름과 상징, 임기, 조직과 부서, 특징, 응원가 |
| 활동 1 | `pages/activities1.html` | 훈련, 응원제전, 입학식·새로배움터 |
| 활동 2 | `pages/activities2.html` | 카니발, The Lion Match 등 학교 공식 행사와 외부 행사 |
| 가입 안내 | `pages/join.html` | 지원 자격, 모집 기간, 지원 방법, 선발 과정, 문의 (2026년 모집 기준) |
| 응원곡 | `pages/cheer-songs.html` | 곡별 재생 링크와 대표 응원곡 소개 |
| 단복 소개 | `pages/uniforms.html` | 단복 사진, 구성, 착용 및 관리 수칙 |

> 처음 계획은 '활동 일정' 페이지였으나, 활동 내용이 많아 '활동 1·2' 두 페이지로 나누었습니다.

---

## 📁 폴더 구조

```
oss-06-rhooters/
├── index.html          ← 공통 홈
├── pages/
│   ├── about.html      ← 루터스 소개
│   ├── activities1.html← 활동 1
│   ├── activities2.html← 활동 2
│   └── join.html       ← 가입 안내
├── css/
│   └── common.css      ← 공통 스타일
├── images/             ← 사이트에 쓰인 이미지
└── README.md
```

---

## 🛠️ 사용 기술

- HTML5 (시맨틱 태그: header, nav, main, section, article, footer)
- CSS3 (공통 스타일 `common.css`, Flexbox, 반응형 `@media`)
- GitHub (이슈, 브랜치, Pull Request, 코드 리뷰, Projects, GitHub Pages)

JavaScript와 외부 프레임워크·템플릿은 사용하지 않았습니다.

---

## 🤝 협업 규칙

**작업 흐름**: 이슈 등록 → 브랜치 생성 → 커밋 → Pull Request → 리뷰(승인 1명 이상) → 병합

**브랜치 이름**: `종류/내용-이슈번호`
- 예: `feat/about-page-7`, `docs/readme-12`

**커밋 메시지**: `종류: 내용 (#이슈번호)`

| 종류 | 언제 |
|---|---|
| `feat` | 새 내용·기능 추가 |
| `fix` | 오류·잘못된 내용 수정 |
| `style` | 디자인(CSS) 변경 |
| `docs` | README 등 문서 작업 |

**표기 규칙**
- 응원단 이름: 첫 등장은 "루터스(RHooters)", 이후 "루터스"
- 캠퍼스: "서울캠퍼스", "ERICA캠퍼스"
- 문체: "~합니다"체
- 파일 이름: 영문 소문자, 숫자, 하이픈(-)만 사용

---

## 🖼️ 이미지 출처

| 파일 | 사용 페이지 | 출처 | 비고 |
|---|---|---|---|
| `images/rhooters-group.png` | 가입 안내 | (출처 작성) | (사용 허락 여부) |
| | | | |

---

## 📚 참고 자료

- 한대신문, 「하나의 한양을 응원하는 이름, RHooters」(2025.05.26) — https://www.hynews.ac.kr/news/articleView.html?idxno=13296
- 뉴스H, 「응원단 '루터스(RHooters)', 활동 영역을 넓혀가다」 — https://www.newshyu.com/news/articleView.html?idxno=1003002
- 한양대학교 응원단 루터스 네이버 블로그, [2025] 11월 활동 요약본 — https://blog.naver.com/PostView.naver?blogId=rhooters1976&logNo=224131033602
- 한양대학교 응원단 루터스 공식 인스타그램 — https://www.instagram.com/hanyang_rhooters/

---

## 🤖 AI 활용 내역

| 팀원 | 도구 | 용도 |
|---|---|---|
| 정보영 | Claude | GitHub 사용법 질문, 소개 페이지 자료 조사와
리뷰 문구 다듬기 |
| 김예린 | ChatGPT | 홈·가입 안내·응원곡·단복 소개 페이지의 HTML/CSS 초안 작성 및 화면 배치 수정, 응원곡 재생 링크 정리, GitHub 이슈·PR 작성과 병합·배포 방법 확인 |
| 김은서 | Claude | 활동1 페이지의 HTML/CSS 초안 작성 및 공통 CSS 변수 기반 스타일과 반응형 배치 수정, 팀장 리뷰 내역인 중복된 파일 수정, PR base 변경 방법 확인, 팀원 페이지의 공통 CSS 미적용 원인 분석 |
| 유현서 | Claude | GitHub 기초적인 사용법 질문, 이슈·PR 문구 정리, 초안 작성과 오류 점검 |

AI가 만든 초안은 팀원이 직접 내용을 확인하고 수정했으며, 모든 코드는 작성자가 설명할 수 있습니다.

## 라이선스

사이트 코드는 [MIT License](LICENSE)를 따릅니다.

