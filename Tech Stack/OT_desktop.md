# 데스크톱 앱 기술 스택

데스크톱 앱을 만들 때 자주 비교하는 두 가지 프레임워크, **Electron**과 **Tauri**를 정리합니다.

---

## Electron

Electron은 웹 기술로 데스크톱 애플리케이션을 만들 수 있는 오픈소스 프레임워크입니다. Chromium과 Node.js를 함께 제공해 운영체제에 관계없이 일관된 개발 환경을 구성할 수 있습니다.

### 핵심 아키텍처: Chromium + Node.js

| 구성 요소 | 역할 |
| --- | --- |
| **Chromium** | 앱 안에 포함된 브라우저 엔진으로 HTML, CSS, JavaScript UI를 렌더링합니다. |
| **Node.js** | 브라우저 밖에서 JavaScript가 파일 시스템 등 운영체제 기능과 연동할 수 있도록 합니다. |

덕분에 웹페이지를 보여주는 데 그치지 않고, 설치해 사용하는 데스크톱 프로그램을 만들 수 있습니다.

### 프로세스 구조

1. **메인 프로세스**
   - Node.js 환경에서 실행됩니다.
   - 앱의 생명주기, 네이티브 메뉴, 트레이 아이콘, 운영체제 API 연동 등을 관리합니다.
   - 앱마다 하나씩 실행됩니다.
2. **렌더러 프로세스**
   - Chromium을 기반으로 화면을 렌더링합니다.
   - HTML, CSS, JavaScript로 사용자 인터페이스를 그립니다.
   - 창 구성에 따라 여러 개가 실행될 수 있습니다.

### 사용 사례

- Visual Studio Code (VS Code)
- Discord
- Notion
- Figma

---

## Tauri

Tauri는 운영체제에 내장된 WebView를 사용하고, 백엔드 로직은 주로 Rust로 작성하는 데스크톱 앱 프레임워크입니다. 앱에 브라우저 엔진을 함께 포함하지 않아 배포 파일 크기와 메모리 사용량을 줄이는 데 유리할 수 있습니다.

### 핵심 아키텍처: Rust 백엔드 + OS 내장 WebView

| 구성 요소 | 역할 |
| --- | --- |
| **OS 내장 WebView** | 별도의 브라우저 엔진 대신 운영체제가 제공하는 웹 렌더링 엔진을 사용합니다. |
| **Rust** | 시스템 기능과 앱의 백엔드 로직을 담당합니다. |

운영체제별 WebView 예시는 다음과 같습니다.

| 운영체제 | WebView |
| --- | --- |
| Windows | Microsoft Edge WebView2 (Chromium 기반) |
| macOS / iOS | WKWebView (WebKit 기반) |
| Linux | WebKitGTK |
| Android | Android System WebView |

운영체제의 WebView를 사용하므로, 렌더링 환경과 기능은 플랫폼에 따라 달라질 수 있습니다.

### 사용 사례

- Warp
- Yaak
- 암호화폐 지갑 앱

---

## Electron vs Tauri

| 비교 항목 | Electron | Tauri |
| --- | --- | --- |
| 렌더링 엔진 | 앱에 Chromium 포함 | OS 내장 WebView 사용 |
| 백엔드 | Node.js | 주로 Rust |
| 배포 크기·메모리 | 상대적으로 큰 편 | 상대적으로 작게 구성 가능 |
| 렌더링 일관성 | 플랫폼 간 일관성이 높은 편 | OS별 WebView 차이가 있을 수 있음 |

### Electron을 선택하기 좋은 경우

- JavaScript / TypeScript 생태계와 익숙한 개발 도구를 활용하고 싶을 때
- 빠른 개발과 출시가 우선일 때
- 다양한 Node.js 패키지나 네이티브 모듈이 필요할 때
- 플랫폼 간 일관된 렌더링 환경이 중요할 때

### Tauri를 선택하기 좋은 경우

- 배포 파일 크기와 메모리 사용량을 줄이는 것이 중요할 때
- Rust를 활용하고 싶을 때
- 운영체제의 WebView를 사용하는 방식이 요구사항에 맞을 때
- 데스크톱 외에 모바일 앱까지 같은 기술 기반으로 개발하려 할 때

> **한 줄 요약:** 생태계와 일관성이 중요하면 **Electron**, 가벼운 배포와 Rust 활용이 중요하면 **Tauri**를 고려할 수 있습니다.
