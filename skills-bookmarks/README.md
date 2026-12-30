# 4️⃣ skills-bookmarks — 공개 AI 도구 북마크

공개(Public)로 검증된 저장소 목록과, 공개 스킬·코드를 쓰기 전에 확인할 보안 체크리스트입니다.

## 📌 확인한 공개 저장소

| 저장소 | 공개 여부 | 용도 / 한 줄 설명 |
| --- | --- | --- |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | Public | Hermes Agent 본체 — 셀프 개선 AI 에이전트 (텔레그램·디스코드·슬랙·왓츠앱·CLI 연동, MIT 라이선스) |
| [bittubuilds/hermes-agent-cloud](https://github.com/bittubuilds/hermes-agent-cloud) | Public | Codespaces에 Hermes 자동 세팅을 해 두는 저장소. Fork 없이 Codespaces에서 바로 열어 볼 수 있음(WhatsApp 연결) |
| [skappafrost/codespaces-hermes-server](https://github.com/skappafrost/codespaces-hermes-server) | Public | GitHub Codespaces + Tailscale VPN으로 Hermes를 24/7 돌리는 단계별 가이드(영어·베트남어) |
| [nesquena/hermes-webui](https://github.com/nesquena/hermes-webui) | Public | Hermes Agent를 웹·폰에서 쓰게 해 주는 WebUI (기본 브랜치 `master`) |
| [fathah/hermes-desktop](https://github.com/fathah/hermes-desktop) | Public | Hermes Agent 데스크톱 동반 앱(데스크톱 클라이언트) |

> 위 저장소는 모두 Public이며, 언제든 내용이 바뀔 수 있습니다. 저장소를 처음 쓸 때는 아래 체크리스트를 먼저 확인하세요.
> 각 저장소의 실제 설치 방법은 저장소 README를 기준으로 합니다. 이 노트는 사용법을 안내할 뿐, 코드를 실행해 두지 않습니다.

## ✅ 공개 스킬·코드 쓰기 전 보안 체크리스트 5가지

1. **출처 먼저** — 저장소 주인(소유자·조직)이 공식 계정인지, 별·포크·최근 커밋 이력이 있는지 확인합니다. 이름만 비슷한 가짜 저장소·복제본을 주의합니다.
2. **설치 전에 스크립트 읽기** — `curl ... | bash` 한 줄 설치는 바로 실행하지 말고, 파일로 받아(`-o install.sh`) 내용을 확인한 뒤 실행합니다. `sudo`, 파일 삭제, 밖으로 데이터를 보내는 명령, 인코딩된 블라인드 문자열이 있는지 봅니다.
3. **비밀 먼저 내주지 않기** — 설치 과정이 API 키·토큰·비밀번호·로그인을 화면에 찍거나 외부로 전송하게 하지 않는지 확인합니다. 민감 정보는 이 저장소·채팅·스크립트에 넣지 않습니다.
4. **권한 범위 최소로** — GitHub 연결·토큰·Codespaces에서는 꼭 필요한 저장소/권한만 주고, 목적이 끝나면 해제합니다. 무슨 권한을 요구하는지 모르는 앱은 설치하지 않습니다.
5. **실행 환경 격리·백업** — 낯선 코드는 Codespaces 같은 격리된 환경에서 먼저 실행하고, 개인 계정의 다른 파일·설정을 건드리지 않는지 확인합니다. 문제가 생기면 컨테이너를 바로 끄고(Stop/Delete) 해당 토큰을 폐기합니다.

## 🔗 관련 구역

- [../.devcontainer/README.md](../.devcontainer/README.md) — Codespaces 무료 사용과 안전 설치 명령
- [../README.md](../README.md) — 전체 목차
