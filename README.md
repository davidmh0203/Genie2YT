# Genie2YT — 지니 재생목록 변환 초기 실험

**지니뮤직 곡 목록을 읽고 Google 인증으로 YouTube 검색을 연결하려는 Flask 프로토타입입니다.**

## 해결하려는 문제와 접근

| 문제 | 구현 방식 |
| --- | --- |
| 음악 서비스를 옮기면 곡을 다시 검색해야 함 | 지니 재생목록에서 곡 정보를 추출하고 YouTube에서 검색 |
| 사용자 계정으로 외부 API에 접근하기 | Google OAuth 인증 후 토큰을 Flask 세션에 보관 |

## 기술 스택

Python · Flask · Authlib · BeautifulSoup · requests · YouTube Data API · Google OAuth

## 주요 기능과 코드

- `main.py`: 로그인·인증 콜백·변환 요청
- `utils/get_genie_playlist.py`: HTML에서 곡 제목 추출 및 수집 통계
- `utils/YouTubeClient.py`: YouTube 검색과 dry-run
- `templates/`: 변환 화면 실험

이후 발전시킨 버전은 [genie2yt-enhanced](https://github.com/davidmh0203/genie2yt-enhanced)입니다.

## 실행 방법

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install authlib
python main.py
```

`.env`에 `FLASK_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`을 설정합니다. 기본 포트는 5001이고 OAuth 콜백 경로는 `/authorize`입니다. 실행 전에 아래 연결 문제를 확인해야 합니다.

## 현재 구현 범위

현재 main.py는 import한 파서·클라이언트 모듈을 함수·클래스처럼 호출하는 불일치가 있습니다. 파서 함수명과 반환 형식, OAuth 토큰의 Credentials 변환도 맞춰야 합니다. `/convert`에는 검색 결과 반환만 있으며 재생목록 생성 호출은 없습니다. Authlib가 requirements.txt에서 빠져 있습니다. 동작을 검증한 완성본으로 표시하지 않습니다.
