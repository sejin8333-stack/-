# 전도체크앱 - PWA로 만들어서 폰에 설치하기

## 1. 만들어드린 파일
- `index_pwa.html` → **GitHub에 올릴 때 파일명을 `index.html`로 바꿔서** 업로드하세요.
- `manifest.json` → 앱 이름, 아이콘, 색상 설정
- `service-worker.js` → 오프라인에서도 열리게 해주는 캐시 스크립트
- `icon-192.png`, `icon-512.png` → 앱 아이콘 (필요하면 직접 만든 이미지로 교체 가능)

## 2. GitHub Pages에 올리기
1. https://github.com 접속 → 로그인 (계정 없으면 가입)
2. 우측 상단 `+` → `New repository` 클릭
3. Repository name 입력 (예: `jeondo-check`), `Public`으로 설정 → `Create repository`
4. 생성된 저장소 화면에서 `uploading an existing file` 클릭
5. 위 5개 파일을 모두 드래그해서 업로드
   - 이때 `index_pwa.html`은 업로드 후 파일명을 클릭해서 `index.html`로 변경 (또는 업로드 전에 파일명을 미리 바꿔서 올려도 됩니다)
6. 하단 `Commit changes` 클릭
7. 저장소 메뉴에서 `Settings` → 좌측 `Pages` 클릭
8. `Build and deployment` > `Source`를 `Deploy from a branch`로, Branch를 `main` / `/(root)`로 선택 → `Save`
9. 1~2분 후 페이지 상단에 뜨는 주소 (예: `https://아이디.github.io/jeondo-check/`) 로 접속

## 3. 폰에서 앱처럼 설치하기
**Android (Chrome)**
- 위 주소 접속 → 우측 상단 메뉴(⋮) → `홈 화면에 추가` 또는 `앱 설치` 선택

**iPhone (Safari)**
- 위 주소 접속 → 하단 공유 버튼(□↑) → `홈 화면에 추가`

설치 후 홈 화면에 아이콘이 생기고, 탭하면 주소창 없이 앱처럼 실행됩니다.

## 4. 참고
- Apps Script 동기화 기능은 그대로 작동합니다 (AppsScript_Code.gs 안내대로 설정).
- 코드를 수정한 뒤에는 GitHub 저장소에서 해당 파일을 다시 업로드(덮어쓰기)하면 폰에 설치된 앱도 자동으로 최신 버전으로 업데이트됩니다 (서비스워커가 새 버전을 감지해서 받아옵니다. 안 바뀌면 앱을 완전히 종료 후 재실행).
