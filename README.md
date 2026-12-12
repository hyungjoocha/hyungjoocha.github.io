# Hyungjoo Cha · AcademicPages

[AcademicPages](https://github.com/academicpages/academicpages.github.io)의 프로필과 내비게이션을 사용한 Jekyll 사이트입니다.

## 내용 수정

| 수정할 내용 | 파일 |
| --- | --- |
| 프로필 이름, 소속, 이메일, Google Scholar | `_config.yml` |
| 프로필 사진 | `images/profile.png` 또는 `_config.yml`의 `author.avatar` |
| 소개와 연구 관심 분야 | `_pages/about.md` |
| CV 본문 | `_pages/cv.md` |
| 상단 메뉴와 순서 | `_data/navigation.yml` |

CV PDF는 `files/cv.pdf`에 넣고 CV 본문에 `[Download CV (PDF)]({{ '/files/cv.pdf' | relative_url }})`를 추가합니다.

논문은 `_publications/`에, 발표는 `_talks/`에 항목별로 Markdown 파일을 하나씩 추가합니다. 파일 상단에 다음 형식으로 정보를 기입하면 해당 목록에 나타납니다.

```yaml
---
title: "Paper title"
category: journals
year: 2026
venue: "Journal name"
authors: "Author, A., and Cha, H."
paperurl: "https://doi.org/..."
---
```

발표에는 `title`, `year`, `venue`, `location`을 사용합니다. 논문 분류에는 `journals`, `conferences`, `domestic`, `other`를 사용할 수 있습니다.

## GitHub에서 편집

현재 저장소의 `_config.yml`, `_pages/about.md`, `_pages/cv.md`에서 프로필 및 본문을 바로 수정할 수 있습니다. 배포에 사용되는 나머지 기본 파일은 `hyungjoocha-pages-source.zip`에 있으며, 같은 경로에 별도 파일을 추가하면 저장소의 파일이 우선 적용됩니다. 작업할 때는 브라우저에서 파일을 편집한 뒤 `main`에 커밋하면 됩니다.

## 로컬 미리보기

```sh
bundle install
bundle exec jekyll serve
```

브라우저에서 `http://localhost:4000/`을 엽니다.

## GitHub Pages 배포

이 폴더의 소스를 사이트 저장소의 `main` 브랜치 루트에 두고 **Settings → Pages → Source**에서 **GitHub Actions**를 선택합니다. 저장소의 Actions에서 **Deploy AcademicPages**를 실행하면 첫 배포가 시작됩니다. 이후 `main`에 변경사항을 저장하면 자동으로 배포됩니다.
