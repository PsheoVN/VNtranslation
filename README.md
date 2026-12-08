[README.md](https://github.com/user-attachments/files/36022831/README.md)
# 실시간 통역 자막 (베트남어 → 한국어)

회의 내내 켜 두고 쓰는 통역 자막 웹페이지입니다.

- 베트남어로 말하면 문장마다 한국어 자막이 크게 뜨고, 원문도 함께 보여요.
- 한국어·영어는 번역 없이 말한 그대로 기록돼요.
- 대화마다 따로 저장돼요. 기록은 이 브라우저에 남고, 파일(.txt)로 내려받을 수 있어요.

## GitHub Pages로 올리기

1. 이 폴더의 `index.html`을 저장소 맨 위(루트)에 올립니다.
2. 저장소의 **Settings → Pages**에서 Source를 `Deploy from a branch`로, Branch를 `main` / `/ (root)`로 고르고 저장합니다.
3. 1~2분 뒤 `https://<아이디>.github.io/<저장소이름>/`에서 열립니다.

마이크는 https에서만 동작하는데, GitHub Pages는 https로 열려요.

## 지원 브라우저

- 노트북 Chrome / Edge: 가장 안정적
- 안드로이드 Chrome: 가능
- 아이폰 Safari: 가능 (iOS 14.5 이상, 가끔 끊기면 다시 시작)
- Firefox: 음성 인식 미지원 (직접 입력만 가능)

## 번역 엔진

- 기본값: Google 번역. 무료이고 키가 필요 없지만, 공식 API가 아니어서 막힐 수 있어요.
- 선택: Claude API. **기록 · 설정**에서 Anthropic API 키를 넣으면 앞 문맥까지 반영해서 더 자연스럽게 번역해요. 키는 그 브라우저에만 저장돼요.

## 단축키

`1` 베트남어 · `2` 한국어 · `3` 영어
