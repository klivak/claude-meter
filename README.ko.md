# ⚡ ClaudeMeter

> [English](README.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Українська](README.uk.md) · [日本語](README.ja.md) · **한국어** · [简体中文](README.zh-CN.md)

**Windows와 macOS를 위한 실시간 Claude AI 사용량 모니터.** 작업 표시줄이나 메뉴 막대에서 구독 한도를 바로 확인하세요.

ClaudeMeter는 초경량 Rust 애플리케이션입니다. 브라우저를 열지 않고도 5시간 세션, 주간 한도, Sonnet 및 Opus 할당량을 보여 줍니다.

[프로젝트 웹사이트](https://klivak.github.io/claude-meter/) · [다운로드](https://github.com/klivak/claudemeter/releases/latest) · [소스 코드](https://github.com/klivak/claudemeter)

![ClaudeMeter 라이트 테마 대시보드](screenshots/dashboard-light-v5.1.png)

## 빠른 시작

1. [Claude Code](https://claude.ai/download)를 설치하고 `claude`로 한 번 로그인합니다.
2. [릴리스 페이지](https://github.com/klivak/claudemeter/releases/latest)에서 ClaudeMeter를 다운로드합니다.
3. Windows에서는 `claudemeter.exe`를 실행하고, macOS에서는 `ClaudeMeter-macos-arm64.app.zip`의 압축을 푼 뒤 앱을 `/Applications`로 옮깁니다.
4. Windows 알림 영역이나 macOS 메뉴 막대에서 아이콘을 찾습니다.

별도 설정은 필요 없습니다. 플랜이 자동으로 감지되고 모니터링이 바로 시작됩니다.

## 기능

- 5시간 세션, 주간, Sonnet, Opus는 물론 앞으로 추가될 항목까지 Claude 한도를 표시합니다.
- `~/.codex`의 로컬 로그를 읽는 선택형 Codex 섹션.
- 동적 트레이 아이콘: 퍼센트, 링, 바, 원형 그래프 중에서 고를 수 있으며 사용량에 따라 색상이 바뀝니다.
- 최소, 표준, 상세 대시보드 레이아웃과 24시간, 7일, 30일 사용 기록.
- 테마: 자동, 라이트, 다크, 미드나이트, 선셋.
- 세부 설정이 가능한 알림, 자동 시작, CSV/JSON 내보내기, 플로팅 미니 위젯.
- 40개 언어로 제공되는 인터페이스.

## 개인정보 보호와 로그인

ClaudeMeter는 비밀번호나 API 키를 요구하지 않습니다. Claude Code가 이미 로컬에 저장해 둔 OAuth 토큰을 사용하며, 사용량 데이터를 가져올 때 `api.anthropic.com`에만 연결합니다. 텔레메트리는 전혀 없습니다.

토큰은 `~/.claude/.credentials.json`, Windows 자격 증명 관리자 또는 macOS 키체인에서 찾습니다. 이 자격 증명은 절대 수정하지 않습니다.

## 플랫폼

| 플랫폼 | 권장 배포 형식 |
|---|---|
| Windows 10/11 | 포터블 `claudemeter.exe` |
| macOS 12+ (Apple Silicon) | `ClaudeMeter-macos-arm64.app.zip` |

네이티브 앱이며 Electron, .NET, Java, Python, Node.js를 포함하지 않습니다. 일반적인 메모리 사용량은 3–8 MB입니다.

## 다운로드 검증

서명되지 않은 Rust 바이너리는 백신 프로그램의 휴리스틱 검사에서 오탐지될 수 있습니다. [GitHub Releases](https://github.com/klivak/claudemeter/releases/latest)에서만 다운로드하고, SHA-256 값을 바이너리와 함께 게시된 `.sha256` 파일과 비교하세요.

```powershell
Get-FileHash .\claudemeter.exe -Algorithm SHA256
Get-Content .\claudemeter.exe.sha256
```

## 소스에서 빌드

```bash
git clone https://github.com/klivak/claudemeter.git
cd claudemeter
cargo build --release
```

macOS에서는 `sh scripts/build-macos-app.sh`로 앱 번들을 만들 수 있습니다. 전체 기술 문서, 설정, FAQ는 [영문 README](README.md)에서 확인하세요.

## 라이선스

[MIT](LICENSE) – 개인 및 상업적 용도로 자유롭게 사용할 수 있습니다.

Claude는 Anthropic의 상표입니다. ChatGPT는 OpenAI의 상표입니다. ClaudeMeter는 독립적인 오픈 소스 프로젝트이며 이들 회사와 공식적인 관련이 없습니다.
