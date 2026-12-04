# IAMGOUST QR — 웹페이지(GitHub Pages) & 안드로이드 전체화면 앱

웹사이트 주소(URL)나 텍스트를 입력하면 즉시 고해상도 QR 코드를 만들어 주는 **QR 코드 생성 웹페이지(`docs/`)** 와, 이를 상태바·내비게이션바 없이 꽉 찬 전체화면으로 띄워주는 **안드로이드 웹뷰 앱(`app/`)** 통합 저장소입니다.

<p align="center">
  <img src="./app_icon_512.png" width="150" alt="App Icon" />
</p>

- **웹사이트 주소 (GitHub Pages)**: `https://iamgoust-ybk.github.io/qr_android/`
- **안드로이드 앱**: 위 주소를 전체화면으로 띄우며, 갤러리 이미지 저장(`Pictures/IAMGOUST_QR`) 및 공유 창 연동을 지원합니다. (인터넷이 안 되거나 GitHub Pages 활성화 전에는 앱 내부에 내장된 동일한 QR 생성기가 자동으로 열립니다.)

---

## 1. GitHub Pages 무료 도메인 켜는 방법 (최초 1회)

1. `git push` 완료 후 아래 설정 링크로 이동합니다:  
   👉 https://github.com/iamgoust-ybk/qr_android/settings/pages
2. **Build and deployment** 항목에서:
   - **Source**: `Deploy from a branch` 유지
   - **Branch**: `None`을 클릭해 **`main`** 선택 → 옆 폴더를 **`/docs`** 로 선택 → **Save** 클릭
3. 약 1분 뒤 `https://iamgoust-ybk.github.io/qr_android/` 주소로 접속하면 일반 브라우저에서도 QR 생성 웹사이트가 열립니다.

---

## 2. 새로 빌드된 APK 다운로드 방법

1. GitHub 저장소 상단 **Actions** 탭에서 가장 위에 있는 초록색 체크(`✅`) 항목을 클릭합니다.
2. 화면 맨 아래 **Artifacts**에서 **`iamgoust-qr-release-apk`** 를 다운로드해 압축을 풀고 스마트폰에 설치합니다.
3. 이후 웹페이지 디자인이나 문구를 바꾸고 싶을 때는 [docs/index.html](./docs/index.html) 파일만 수정해 `git push` 하면 앱을 다시 설치하지 않아도 최신 화면이 반영됩니다.
