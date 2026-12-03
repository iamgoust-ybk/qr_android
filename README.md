# IAMGOUST QR — 안드로이드 전체화면 웹뷰 앱

`https://iamgoust.kr/qr` 페이지를 상태바·내비게이션바 없이 꽉 찬 **몰입형 전체화면(Immersive Fullscreen)** 으로 보여주는 안드로이드 앱 프로젝트입니다.  
로컬 PC에 **Android Studio가 없어도 GitHub Actions에서 자동으로 APK를 빌드**할 수 있도록 모든 설정이 완료되어 있습니다.

<p align="center">
  <img src="./app_icon_512.png" width="160" alt="App Icon" />
</p>

---

## 주요 기능

- **완전한 전체화면(Immersive Sticky 모드)**: 상단 상태 표시줄과 하단 내비게이션 바를 숨기고 노치/펀치홀 영역까지 화면을 확장합니다.
- **웹뷰 최적화**: JavaScript, DOM Storage, 쿠키 유지, 새 창(`target="_blank"`), 파일 첨부, 외부 앱 실행(`intent://`, `tel:`, `mailto:` 등) 지원.
- **카메라(WebRTC) 권한 연동**: 웹페이지에서 QR 스캔을 위해 카메라 접근을 요청할 경우 안드로이드 런타임 권한 창을 자동으로 연결합니다.
- **오프라인 안내 화면**: 네트워크 연결이 끊겼을 때 기본 에러 화면 대신 깔끔한 다크 테마 재시도 화면을 표시합니다.
- **실수 방지 뒤로가기**: 웹 히스토리가 있으면 이전 페이지로 이동하고, 첫 화면에서는 뒤로가기를 연속 두 번 눌러야 종료됩니다.

---

## 안드로이드 스튜디오 없이 APK 빌드하는 방법 (GitHub Actions)

### 1단계: GitHub에 새 저장소(Repository) 만들기
1. [GitHub](https://github.com/new)에 접속해 새 저장소를 생성합니다 (예: `iamgoust-qr-android`).
   - **Add a README file** 체크박스는 **비워둔 상태**로 생성하세요.

### 2단계: 현재 폴더를 GitHub에 업로드(Push)하기
이 폴더에서 **PowerShell** 또는 **터미널**을 열고 아래 명령어를 순서대로 실행합니다 (`<본인계정>`과 `<저장소이름>`만 바꿔 주세요).

```powershell
git remote add origin https://github.com/<본인계정>/<저장소이름>.git
git branch -M main
git push -u origin main
```

### 3단계: 빌드된 APK 다운로드하기
1. GitHub 저장소 상단의 **Actions** 탭을 클릭합니다.
2. **Android APK Build** 워크플로우가 자동으로 실행됩니다 (약 2~4분 소요).
3. 초록색 체크 표시(완료)가 뜨면 해당 항목을 클릭한 뒤, 화면 하단 **Artifacts** 영역에서 원하는 파일을 다운로드합니다.
   - `iamgoust-qr-release-apk` (**권장**: 서명 완료된 배포용 `iamgoust-qr-release.apk` 포함)
   - `iamgoust-qr-debug-apk` (테스트용 `iamgoust-qr-debug.apk` 포함)
4. 다운로드한 `.zip` 파일의 압축을 풀면 나오는 `.apk` 파일을 안드로이드 스마트폰으로 옮겨 바로 설치할 수 있습니다.

> **참고**: `v1.0.0` 형태의 태그를 푸시하면(`git tag v1.0.0` → `git push origin v1.0.0`) GitHub 저장소 우측 **Releases** 탭에도 APK 파일이 자동으로 등록됩니다.

---

## 앱 이름 또는 접속 URL 변경 방법

코드 수정이 필요할 때는 메모장이나 GitHub 웹 편집기에서 [strings.xml](./app/src/main/res/values/strings.xml) 파일만 수정한 뒤 저장(Commit)하면 다시 자동으로 APK가 빌드됩니다.

```xml
<resources>
    <string name="app_name">IAMGOUST QR</string>
    <string name="target_url">https://iamgoust.kr/qr</string>
    ...
</resources>
```
