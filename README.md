# 원통형 사다리타기 (Android APK)

HTML 사다리타기(`app/src/main/assets/index.html`)를 WebView로 감싼 안드로이드 앱입니다.

## 설치
- 바로 받기: [`release/sadari.apk`](release/sadari.apk)
- 또는 **Releases → latest** / **Actions → 최근 실행 → Artifacts** 에서 받기 (push 할 때마다 자동 빌드)
- 휴대폰에서 APK를 열 때 "출처를 알 수 없는 앱 설치"를 허용해야 합니다.

## 웹 버전과 다른 점
| 기능 | 웹 | 앱 |
|---|---|---|
| 공유 | 링크를 클립보드에 복사 | 안드로이드 공유창(카톡 등)으로 참가자·날짜·시드 + `sadari://` 링크 전송 |
| 이미지 저장 | 파일 다운로드 | 갤러리 `Pictures/사다리타기` 에 저장 |
| 공유 링크 열기 | `...#n=..&p=..&d=..` | `sadari://open#n=..&p=..&d=..` 를 누르면 앱이 열림 |

사다리 알고리즘(시드·결과)은 웹과 완전히 같아서, 같은 이름·날짜면 웹과 앱에서 똑같은 사다리가 나옵니다.

웹에도 올려 두었다면(예: GitHub Pages) `index.html` 의 `WEB_URL` 에 그 주소를 넣으면
앱에서 공유하는 링크가 웹 주소가 되어 앱이 없는 사람도 바로 열 수 있습니다.

## 직접 빌드
```bash
./gradlew assembleRelease   # → app/build/outputs/apk/release/app-release.apk
```
JDK 17+, Android SDK(platform 35) 필요. 별도 키 없이 debug 키로 서명됩니다.
