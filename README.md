# 정다희 개인 포트폴리오

## 1. 프로젝트 소개

컴퓨터인공지능학부 25학번 정다희의 개인 소개 웹사이트입니다. 관심 분야와 학습 목표, 기술 역량 및 실제 활동을 정리하였습니다.

- 웹사이트 주소: https://jeongdahui731.github.io/MyProfile/
- 저장소 주소: https://github.com/jeongdahui731/MyProfile

## 2. 주요 기능

| 기능 | 설명 |
|---|---|
| 자기소개 | 이름과 소속 학과를 메인 화면에 표시 |
| 관심 분야 | 관심 분야와 관심을 갖게 된 계기 소개 |
| 학습 목표 | 학습 목표와 구체적인 실행 계획 소개 |
| 기술 역량 | 학습한 기술과 실제 활용 경험 소개 |
| 실제 활동 | 수행한 활동의 과정과 결과물 및 소스 코드 제공 |
| 반응형 웹 | 화면 크기에 따른 메뉴 및 콘텐츠 배치 조정 |
| 다크 모드 | 라이트 모드와 다크 모드 전환 |

## 3. 사용 기술

| 기술 | 활용 내용 |
|---|---|
| HTML | 웹페이지 구조 및 프로필 카드 작성 |
| CSS | 화면 스타일 및 레이아웃 조정 |
| Hugo | 정적 웹사이트 생성 |
| PaperMod | 웹사이트 기본 테마 적용 |
| Git | 소스 코드 버전 관리 |
| GitHub | 소스 코드 관리 및 공유 |
| GitHub Actions | 웹사이트 자동 빌드 및 배포 |
| GitHub Pages | 웹사이트 호스팅 |

## 4. 주요 구현 내용

본 프로젝트는 개인 프로젝트로 진행하였습니다.

- Hugo PaperMod 테마를 활용한 웹사이트 구성
- 메인 화면에 이름과 자기소개가 함께 표시되도록 수정
- 관심 분야, 학습 목표, 기술 역량 및 실제 활동 페이지 작성
- 직접 제작한 HTML 프로필 카드와 소스 코드 연결
- 데스크톱 및 모바일 환경에서 반응형 화면과 링크 동작 확인
- GitHub Actions를 통한 자동 배포 결과 확인

## 5. 실행 화면

![개인 포트폴리오 메인 화면](docs/images/main-screen.png)

## 6. 실행 방법

아래 주소를 통해 별도의 설치 없이 웹사이트를 실행할 수 있습니다.

- 웹사이트 주소: https://jeongdahui731.github.io/MyProfile/
- 배포 브랜치: `main`

### 6.1 설치와 도구 버전

이 저장소의 최상위 폴더에서 명령을 실행합니다. Hugo 사이트는 `site/` 폴더에 있으며, 빌드 결과는 `public/` 폴더에 생성됩니다.

| 도구 | 버전 | 설치 주소 |
|---|---|---|
| Git | 2.55.0.windows.5 | https://git-scm.com/downloads |
| Python | 3.12 | https://www.python.org/downloads/ |
| Hugo Extended | 0.167.0 | https://github.com/gohugoio/hugo/releases/tag/v0.167.0 |
| Go | 1.27.1 | https://go.dev/dl/ |

설치 후 터미널에서 다음 명령어를 통해 버전을 확인합니다.

```powershell
git --version
python --version
hugo version
go version
```

Hugo는 Extended 버전을 사용하며, 실행 결과에 `extended`가 포함되어 있는지 확인합니다.

### 6.2 저장소 받기와 로컬 실행

터미널에서 다음 명령어를 실행하여 저장소를 복제합니다.

```powershell
git clone https://github.com/jeongdahui731/MyProfile.git
cd MyProfile
```

다음 명령어를 실행하여 로컬 서버를 시작합니다.

```powershell
cd site
hugo server --config pages.json --baseURL http://localhost:1313/MyProfile/ --appendPort=false
```

브라우저에서 아래 주소에 접속하여 웹사이트를 확인합니다.

http://localhost:1313/MyProfile/

`Ctrl + C`로 서버를 종료한 후 저장소 최상위 폴더로 이동합니다.

```powershell
cd ..
```

### 6.3 운영 빌드와 확인

저장소 최상위 폴더에서 다음 명령어를 실행합니다.

```powershell
$env:HUGO_ENVIRONMENT = "production"
python .github/pages_build.py --build
```

빌드 완료 후 다음 명령어를 통해 주요 파일의 생성 여부를 확인합니다.

```powershell
Test-Path public/index.html
Test-Path public/posts/activities/index.html
Test-Path public/artifacts/profile-card/about-me.html
```

세 명령어의 실행 결과가 모두 `True`이면 해당 파일이 정상적으로 생성된 것입니다. 빌드 결과는 `public/` 폴더에 저장됩니다.

### 6.4 주요 파일 위치

| 수정 대상 | 파일 위치 |
|---|---|
| 사이트 제목 및 자기소개 | `site/pages.json` |
| 메인 화면 카드 구성 및 상세 페이지 연결 | `site/themes/template/layouts/list.html` |
| 자기소개 화면 구성 | `site/layouts/_partials/home_info.html` |
| Instagram 및 GitHub 링크 | `site/themes/template/layouts/_partials/header.html` |
| 상세 페이지 설정 | `site/content/posts/` |
| 관심 분야 | `site/layouts/shortcodes/interests-outline.html` |
| 학습 목표 | `site/layouts/shortcodes/learning-goals.html` |
| 기술 역량 | `site/layouts/shortcodes/skills-outline.html` |
| 실제 활동 | `site/layouts/shortcodes/activity-summary.html` |
| 화면 디자인 및 스타일 | `site/assets/css/` |
| 프로필 카드 및 이미지 | `site/static/artifacts/profile-card/` |
| 자동 배포 설정 | `.github/workflows/hugo-pages.yml` |

## 7. 출처와 제작 구분

| 자료 | 제작 구분 | 출처 및 활용 내용 |
|---|---|---|
| PaperMod 테마 | 외부 자료 | https://github.com/adityatelange/hugo-PaperMod |
| 준비 및 빌드 스크립트 | 수업 제공 자료 | `prepare_github_pages.py` v3.1 |
| HTML 프로필 카드 | 직접 제작 | HTML과 CSS를 활용하여 제작한 `about-me.html` |
| 토트넘 홋스퍼 로고 | 외부 이미지 | 네이버 이미지 검색을 통해 수집하여 HTML 프로필 카드에 사용 |
| 포트폴리오 콘텐츠 | 직접 작성 | 자기소개, 관심 분야, 학습 목표, 기술 역량 및 실제 활동 |
| 웹사이트 구성 및 수정 | AI 활용 | Codex를 활용한 코드 수정, 오류 분석 및 문서 작성 |

PaperMod 테마는 MIT 라이선스를 따르며, 원본 라이선스 파일을 유지하였습니다. 해당 라이선스는 외부 이미지에 적용되지 않습니다.

---
## PaperMod 원본 안내

# Hugo PaperMod

**A fast, clean, and responsive theme for [Hugo](https://gohugo.io/).**

[![hugo-papermod](https://img.shields.io/badge/Hugo--Themes-@PaperMod-blue)](https://themes.gohugo.io/themes/hugo-papermod/)
[![Minimum Hugo Version](https://img.shields.io/static/v1?label=Hugo&message=v0.158.0%2B&color=blue&logo=hugo)](https://github.com/gohugoio/hugo/releases/tag/v0.158.0)
[![Discord](https://img.shields.io/discord/971046860317921340?label=Discord&logo=discord)](https://discord.gg/ahpmTvhVmp)

> Based on [hugo-paper](https://github.com/nanxiaobei/hugo-paper/tree/4330c8b12aa48bfdecbcad6ad66145f679a430b3), with additional features and customization options.

<table>
	<tbody>
		<tr>
			<td>Live Demo</td>
			<td><a href="https://adityatelange.github.io/hugo-PaperMod/">adityatelange.github.io/hugo-PaperMod</a></td>
		</tr>
		<tr>
			<td>Documentation 📚</td>
			<td><a href="https://github.com/adityatelange/hugo-PaperMod/wiki">Github Wiki</a></td>
		</tr>
		<tr>
			<td>Example Site Source</td>
			<td><a href="https://github.com/adityatelange/hugo-PaperMod/tree/exampleSite">exampleSite branch</a></td>
		</tr>
		<tr>
			<td><a href="https://www.star-history.com/adityatelange/hugo-papermod"><img src="https://api.star-history.com/badge?repo=adityatelange/hugo-PaperMod&amp;theme=dark" alt="Star History Rank" /></a></td>
			<td><a href="https://ko-fi.com/H2H229ZWH"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="ko-fi" /></a></td>
		</tr>
	</tbody>
</table>


<p align="center">
  <img src="https://user-images.githubusercontent.com/21258296/114303440-bfc0ae80-9aeb-11eb-8cfa-48a4bb385a6d.png" alt="Mockup image" title="Mockup"/>
</p>

---

## Features 💥

`☄️ Fast | ☁️ Fluent | 🌙 Smooth | 📱 Responsive`

- **Asset pipeline** -- Hugo's built-in asset generator with fingerprinting, bundling, and minification.
- **Three layout modes** -- [Regular](https://github.com/adityatelange/hugo-PaperMod/wiki/Features#regular-mode-default-mode), [Home-Info](https://github.com/adityatelange/hugo-PaperMod/wiki/Features#home-info-mode), and [Profile](https://github.com/adityatelange/hugo-PaperMod/wiki/Features#profile-mode).
- **Light and dark themes** -- Automatic switching based on browser preference, plus a manual toggle.
- **Multilingual support** -- Includes a built-in language selector.
- **Search** -- Client-side search powered by Fuse.js.
- **SEO optimized** -- Open Graph, Twitter Cards, and Schema.org structured data out of the box.
- **Cover images** -- Per-post cover images with responsive image support.
- **Table of contents** -- Auto-generated from heading structure.
- **Multiple authors** -- Native support for multi-author sites.
- **Social icons and share buttons** -- Configurable social links and per-post sharing.
- **Breadcrumb navigation**
- **Post archives and taxonomies**
- **Code block copy buttons** -- One-click copying with Chroma syntax highlighting.
- **Related post suggestions**
- **Zero JS build dependencies** -- No webpack, Node.js, or other tooling required.

| Topic                                                                                             | Description                                     |
| ------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| **[Installation guide](https://github.com/adityatelange/hugo-PaperMod/wiki/Installation)**        | Detailed installation and update instructions   |
| **[Features wiki page](https://github.com/adityatelange/hugo-PaperMod/wiki/Features)**            | In-depth explanations of all features           |
| **[FAQ wiki](https://github.com/adityatelange/hugo-PaperMod/wiki/FAQs)**                          | Common questions and configuration walkthroughs |
| **[Icons wiki](https://github.com/adityatelange/hugo-PaperMod/wiki/Icons)**                       | Documentation for social icons and share icons  |
| **[Variables wiki](https://github.com/adityatelange/hugo-PaperMod/wiki/Variables)**               | List of all available template variables        |
| **[Overiding templates](https://github.com/adityatelange/hugo-PaperMod/wiki/Template_Overrides)** | Guide to customizing templates without forking  |
| **[Releases](https://github.com/adityatelange/hugo-PaperMod/releases)**                           | Detailed history of releases                    |

---

## Performance ☄️

PaperMod consistently scores near-perfect results on [Pagespeed Insights](https://pagespeed.web.dev/report?url=https://adityatelange.github.io/hugo-PaperMod/).

<img width="481" height="116" alt="image" src="https://github.com/user-attachments/assets/497d831b-d143-4a46-bc11-b1d7f8ef4a83" />

---

## Support 🫶

- Star this repository to show your support.
- Share PaperMod with others who might find it useful.
- Sponsor the project on [GitHub Sponsors](https://github.com/sponsors/adityatelange) or [Ko-Fi](https://ko-fi.com/adityatelange).

---

## Special Thanks 🌟

- [Highlight.js](https://github.com/highlightjs/highlight.js)
- [Fuse.js](https://github.com/krisk/fuse)
- [Feather Icons](https://github.com/feathericons/feather)
- [Simple Icons](https://github.com/simple-icons/simple-icons)
- All contributors and supporters
