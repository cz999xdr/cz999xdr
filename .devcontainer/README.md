# ☁️ GitHub Codespaces 무료 실행 환경 설정

이 저장소는 `.devcontainer/devcontainer.json` 이 있어서, GitHub Codespaces에서 **버튼 한 번으로** Python 3.12 환경이 준비됩니다. PC에 아무것도 설치하지 않고 브라우저·폰에서 클라우드 컴퓨터를 쓰는 방식입니다.

> 공부 노트만 읽을 때는 Codespaces 없이 GitHub 웹·앱 또는 암기 웹앱([docs/index.html](../docs/index.html))을 그대로 쓰시면 됩니다. Codespaces는 AI 도구(Hermes Agent)를 직접 돌려 볼 때만 필요합니다.

## 🆓 GitHub Codespaces 무료 사용법 (월 약 60시간)

- GitHub **Free 계정**은 매월 **약 60시간(2코어 기준, 120 core-hours)** 의 Codespaces 사용 시간과 약 15GB 저장공간을 무료로 받습니다. *(한도·과금 기준은 GitHub 공식 요금 정책을 다시 확인하세요.)*
- 사용하지 않을 때는 Codespaces를 **Stop** 하면 시간이 차감되지 않습니다. 한 달에 다 쓰면 다음 달까지 기다려야 하고, **24시간 상시 가동은 아닙니다.**
- 카드 등록 없이 쓸 수 있습니다.

### 여는 방법 (3단계)

1. 이 저장소 페이지에서 초록색 **`<> Code`** 버튼을 누릅니다.
2. **`Codespaces`** 탭 → **`Create codespace on main`** 을 누릅니다. (3~5분 기다리면 환경이 준비됩니다.)
3. 터미널이 열리면 아래 명령으로 환경을 확인합니다.

```bash
python3 --version    # Python 3.12
git --version
```

### 포트

| 포트 | 용도 | 비고 |
| --- | --- | --- |
| `9119` | Hermes 게이트웨이(선택) | 자동 포워딩 · 알림 조용히 |
| `8787` | 웹 UI(선택) | 자동 포워딩 · 알림 조용히 |

## 🔧 Hermes Agent 수동 안전 설치

> ⚠️ 이 저장소의 `devcontainer.json` 은 **외부 스크립트를 자동으로 실행하지 않습니다.** 아래 명령을 직접 한 줄씩 확인하며 실행하세요.

공식 설치 안내(Linux/macOS/WSL2)는 `install.sh` 한 줄이지만, 안전을 위해 **스크립트를 먼저 내려받아 내용을 확인한 뒤** 실행하는 방법을 권합니다.

```bash
# 1) 설치 스크립트를 내려받기만 하기 (바로 bash로 넘기지 않기)
curl -fsSL https://hermesagent.com/install.sh -o install-hermes.sh

# 2) 어떤 내용인지 먼저 읽어 보기
less install-hermes.sh

# 3) 확인한 뒤에만 실행
bash install-hermes.sh

# 4) 셸 다시 읽기 → 실행
source ~/.bashrc
hermes
```

- 공식 저장소: https://github.com/NousResearch/hermes-agent
- 설치 문서: https://hermesagent.com/docs/
- 설치가 끝나면 `hermes` 명령으로 대화를 시작할 수 있습니다.
- 설치가 부담되면 아래 **북마크 목록**(`skills-bookmarks/README.md`)의 자동 세팅 저장소를 Codespaces에서 여는 방법도 있습니다.

## 🤖 Nous Portal 무료 모델 연결

1. 터미널에서 `hermes setup` 을 실행합니다.
2. 모델 제공자(provider)를 고를 때 **Nous Portal** 을 선택합니다.
3. 안내에 따라 브라우저에서 https://portal.nousresearch.com 에 로그인하고 연결을 승인합니다.
4. 무료 모델을 고르고, 언제든 `hermes model` 명령으로 모델을 바꿀 수 있습니다.

> 참고: 무료 모델·크레딧 한도는 Nous Portal 정책에 따라 달라질 수 있습니다. 유료 구독 없이 부담 없이 써 보는 용도로 시작하세요. 로그인 링크·인증 코드는 이 저장소에 저장하지 않습니다.

## 🛠️ 이 환경에서 할 수 있는 일

- `.md` 공부 노트(`fire-exam-notes/`) 읽고 고치기
- 요청서 템플릿(`ai-requests-prompts/`)에 새 버전 추가하기
- 위 Hermes Agent를 직접 설치해 AI 대화 도구로 쓰기 (선택)

## 안전 수칙

- 공개 저장소의 코드를 실행하기 전에는 꼭 [../skills-bookmarks/README.md](../skills-bookmarks/README.md)의 보안 체크리스트 5가지를 확인합니다.
- 비밀번호·인증 코드·카드번호를 저장소 파일이나 Codespaces 설정에 적지 않습니다.
- Codespaces를 다 쓰면 **Stop** 해서 무료 시간을 아낍니다.
