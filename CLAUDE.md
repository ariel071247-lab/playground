
# Claude Integration Guide

## 목적
Claude 기반 에이전트를 프로젝트에 안전하게 통합하기 위한 설정/사용 가이드입니다. 빠른 시작 예제와 시크릿, CI 연동, MCP 관련 참고를 포함합니다.

## 전제조건
- Python 3.9+ 권장
- Claude API 키(프로바이더에서 발급)
- Git 및 GitHub 접근 권한(원격 repo 사용 시)

## 파일/환경 개요
- `claude.md` : 이 문서
- `src/agent.py` : 에이전트 핵심 로직(클라이언트 래퍼 포함)
- `.env` 또는 시스템 환경변수: `CLAUDE_API_KEY`

## 설치 및 가상환경
```bash
python -m venv .venv
# Windows
.\.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate
pip install requests python-dotenv
```
(공식 Claude SDK가 있다면 그 패키지를 설치하세요 — 아래 예제는 HTTP 호출 기본 템플릿입니다.)

## 환경변수 설정
로컬 개발의 경우 `.env` 파일 사용 예:
```
CLAUDE_API_KEY=sk-xxxxxx
CLAUDE_BASE_URL=https://api.claude.example
```
프로덕션/GitHub Actions에서는 `Settings -> Secrets`에 `CLAUDE_API_KEY`를 저장하세요.

## 간단한 Python 예제 (HTTP 템플릿)
```python
import os
import requests
from dotenv import load_dotenv

load_dotenv()
API_KEY = os.getenv('CLAUDE_API_KEY')
BASE_URL = os.getenv('CLAUDE_BASE_URL', 'https://api.claude.example')

def call_claude(prompt: str):
		url = f"{BASE_URL}/v1/generate"
		headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}
		payload = {"prompt": prompt, "max_tokens": 500}
		resp = requests.post(url, json=payload, headers=headers, timeout=30)
		resp.raise_for_status()
		return resp.json()

if __name__ == '__main__':
		print(call_claude("Hello Claude, summarize this message."))
```
- 주의: 실제 엔드포인트, 파라미터, 응답 형식은 Claude 제공 문서에 따라 변경하세요.

## GitHub 연동
- 원격 저장소 생성 후 초기 푸시
- `Secrets`에 `CLAUDE_API_KEY` 추가
- GitHub Actions 워크플로우에서 비밀을 참조하여 테스트/배포 시 사용

예: `.github/workflows/ci.yml`에서 환경변수 사용 예
```yaml
env:
	CLAUDE_API_KEY: ${{ secrets.CLAUDE_API_KEY }}
```

## MCP(모델 컨텍스트 프로토콜) 연동 참고
- MCP 서버를 사용하면 모델과 에이전트 간 컨텍스트 관리를 중앙화할 수 있습니다.
- MCP 엔드포인트와 인증 정보를 `claude.md` 또는 운영 문서에 기록하세요.
- 로컬 개발에서는 MCP와의 통신 모듈을 `src/mcp_client.py`로 분리하면 관리가 편합니다.

## 보안 및 운영
- API 키는 절대 코드에 하드코딩하지 마세요.
- 요청/응답 로깅 시 민감 정보(PII, 키 등)는 마스킹합니다.
- 레이트 리밋과 재시도 전략(지수 백오프)을 구현하세요.

## 테스트
- 단위 테스트로 Claude 호출 래퍼를 모킹(mock)하세요.
- 통합 테스트는 실제 키가 필요하므로 CI에서 별도 스테이지로 분리하고, 제한된 호출 횟수를 사용하세요.

## 문제 해결
- 인증 오류: API 키 값 및 네트워크(프록시, 방화벽) 확인
- 타임아웃: 요청 타임아웃 증가 및 재시도 전략 검토
- 예상치 못한 응답: 응답 본문과 상태코드를 로깅하여 Claude 문서와 대조

## 추가 자료
- Claude 공식 문서(공급자 제공 링크 참조)
- 프로젝트 내부 `src/` 디렉토리의 `agent.py`, `mcp_client.py` 참고

---

원하시면 이 파일을 더 상세하게(예: 실제 SDK 예제, GitHub Actions 워크플로우 파일, `src/agent.py` 템플릿) 확장해 드리겠습니다.
