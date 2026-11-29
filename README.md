# CoupleReels | 두 사람이 취향을 공유하는 Android 앱

상대가 좋아할 릴스를 발견해도 개인 보관함의 모든 원본을 보여주고 싶지는 않습니다. CoupleReels는 먼저 저장하고, 원본을 상대에게 보여줄지 정하는 방식으로 이 문제를 다룹니다. 지원자는 서비스 아이디어, 추천 방식, UI/UX와 브랜드 콘셉트를 정하고 AI 코딩 도구를 활용해 Android 프로토타입과 APK를 제작했습니다. 이 저장소의 기본 브랜치는 P0-8 구현(`feature/p0-8-library-20261119`)입니다.

## 소개 사이트

서비스 소개와 앱 화면을 볼 수 있는 데모 사이트입니다. [CoupleReels 소개 사이트 열기](https://couplereels-jimin.exactparakeet1.chatgpt.site/)

## 실제 앱 화면

보관함에서 저장 항목을 관리하고 공유 화면에서 범위를 선택합니다. 소개 웹의 앱 화면 폴더에서 해당 캡처를 볼 수 있습니다. [보관함 화면](https://github.com/jimnnieo-svg/couplereels-android/blob/df2da0d32784c87da61e61dbb93e827a7431598b/public/screens/library.webp) · [공유 화면](https://github.com/jimnnieo-svg/couplereels-android/blob/df2da0d32784c87da61e61dbb93e827a7431598b/public/screens/share.webp)

## 구현과 검증을 버전별로 보기

| 버전 | 구현과 설계 판단 | 확인 근거와 한계 |
|---|---|---|
| P0-3 교차 추천 MVP | 취향 태그에 따라 피드 순서를 정하고 공유 링크의 정규화·중복 처리·비공개 원본 제외를 검증했습니다. Kotlin·Compose 화면, 테스트용 저장소, Firebase 연동 코드가 있습니다. | 저장된 JUnit XML 8개의 합계는 44건, 실패·오류·스킵 각 0건입니다. QA 문서에 Debug APK 빌드와 서명 확인이 기록돼 있습니다. 실제 두 휴대폰의 서버 동기화와 Instagram 영상 재생은 별도 검증 대상입니다. [테스트 원본](https://github.com/jimnnieo-svg/couplereels-android/tree/82ee4e8f24f7696f681bce355e8aff35a274b24f/reports/p0-3) · [QA 표](https://github.com/jimnnieo-svg/couplereels-android/blob/82ee4e8f24f7696f681bce355e8aff35a274b24f/docs/P0-3-QA.md) |
| P0-8 로컬 보관함 | 두 로컬 프로필을 분리하고 직접 공유한 원본만 상대 화면에 전달합니다. 캡션 키워드로 규칙 분류하며 링크만 있으면 미분류로 둡니다. 유사 콘텐츠 공급자는 아직 연결되지 않았습니다. | 이 브랜치에는 단위 테스트 10개 파일에 `@Test` 77건, 계측 테스트 2건이 정의되어 있습니다. 실행 결과가 저장된 것은 P0-3의 44건이며, P0-8 테스트의 실행·통과 기록은 이 저장소에 없습니다. [LocalLibraryTest](https://github.com/jimnnieo-svg/couplereels-android/blob/4e465863ff08556467dc090af72d28d9980a1d4f/mvp/src/test/java/com/couplereels/app/LocalLibraryTest.kt) · [UI 테스트](https://github.com/jimnnieo-svg/couplereels-android/blob/4e465863ff08556467dc090af72d28d9980a1d4f/mvp/src/androidTest/java/com/couplereels/app/P08LibraryUiTest.kt) |

## AI 활용 개발과 문제 해결

지원자는 원본 공유와 취향 공유를 다른 사용자 선택으로 설계했습니다. AI 코딩 도구를 활용해 구현을 반복하면서, 원본 비공개 상태에서 상대 UI에 URL·캡션·썸네일이 전달되는지를 확인할 수 있도록 테스트 범위를 정리했습니다.

또 하나의 문제는 분류가 끝나기 전에 앱이 종료되는 경우였습니다. P0-8은 저장을 먼저 완료한 뒤 분류 작업을 별도로 수행합니다. 대기 중인 항목은 다음 기동 시 재시도하고, 사용자가 직접 수정하거나 삭제한 결과를 우선합니다. [P0-8 구현 기록](https://github.com/jimnnieo-svg/couplereels-android/blob/4e465863ff08556467dc090af72d28d9980a1d4f/docs/P0-8-IMPLEMENTATION.txt) · [보관함 코드](https://github.com/jimnnieo-svg/couplereels-android/blob/4e465863ff08556467dc090af72d28d9980a1d4f/mvp/src/main/java/com/couplereels/app/LocalLibrary.kt)

## 설치와 실행

P0-8 브랜치의 루트에서 JDK 17 이상, Android SDK Platform 35와 Build Tools 35.0.0을 준비합니다. Android Studio에서 SDK 경로(`local.properties`)를 지정한 뒤 단위 테스트와 Debug APK를 빌드합니다.

```sh
./gradlew :app:testDebugUnitTest :mvp:testDebugUnitTest :app:assembleDebug :mvp:assembleDebug
```

같은 과정과 Firestore 규칙 게이트 테스트를 한 번에 돌리는 스크립트도 있습니다.

```sh
bash qa/run-local.sh
```

기기 UI 확인은 전용 테스트 기기에서만 실행합니다. 앱 데이터를 지우거나 기존 앱을 삭제하는 절차는 포함하지 않습니다.

```sh
python qa/device-smoke.py --serial SERIAL --apk APK --output OUTPUT
```

## 아직 안 되는 것

- **운영 Firebase 동기화**: 두 사람이 다른 기기에서 같은 데이터를 보는 기능은 아직 없습니다. P0-8은 한 기기 안의 로컬 두 프로필(ME/PARTNER)로 체험하는 단계입니다.
- **Instagram 실제 재생**: 공식 임베드를 시도하고 외부 앱으로 넘기지만, 실제 영상 재생 성공은 기기·계정 조건에 따라 미검증입니다. 페이지 로드 완료를 재생 성공으로 기록하지 않습니다.
- **유사 콘텐츠 추천**: 공급자가 연결되지 않아 `SIMILAR` 항목은 "준비 안 됨" 상태로 표시됩니다.
- **Firestore 규칙 배포**: 규칙 원본과 Emulator용 테스트 스크립트는 있으나, 운영 프로젝트 배포·검증 기록은 없습니다.
- **P0-8 실행 기록**: 위 77건의 테스트 결과 XML·로그는 저장되어 있지 않습니다.

다음 개선은 실제 공유 시트에서 저장까지 이어지는 경로와 두 기기 간 전달을 각각 검증하고, 사용한 빌드와 기기를 결과에 함께 기록하는 것입니다. [브랜치 실행 안내](https://github.com/jimnnieo-svg/couplereels-android/blob/4e465863ff08556467dc090af72d28d9980a1d4f/README.md)

---

<details>
<summary>기존 프로젝트 문서와 실행 안내</summary>

# CoupleReels Android MVP

최신 개발: P0-3 / 2026-11-09. Kotlin + Compose + Firebase.

현재 통합 결과: `docs/P0-3-QA.md`, 실기기 시연: `docs/P0-3-DEVICE-DEMO.md`.
기존29개 포함 총44개 자동 테스트 통과. 실제 Firebase/실기기 재생 검증과 규칙 Emulator 검증은 BLOCKED/미검증입니다.
Firebase 운영 배포 및 외부 업로드는 수행하지 않았습니다.

- `app`: P0-1 WebView 검증 모듈. 기존 소스 변경 없음. `com.couplereels.app`.
- `mvp`: P0-2/3 모듈. `com.couplereels.mvp`. P0-1 화면을 공유 소스로 포함하며 두 APK 동시 설치 가능.
- `firebase`: 보안 규칙, Emulator 테스트. 배포 전 테스트/검토 필요.

JDK 17 이상 및 Android SDK 35를 설치하고 local.properties에 SDK 경로를 지정합니다.

```sh
./gradlew -PprobeOnly=true :app:testDebugUnitTest :app:assembleDebug
./gradlew :mvp:testDebugUnitTest :mvp:assembleDebug
```

APK 위치: `app/build/outputs/apk/debug/app-debug.apk`, `mvp/build/outputs/apk/debug/mvp-debug.apk`.
Firebase 설정 없는 mvp 빌드도 가능하며 로컬 Fake 모드로 시작합니다.
설정이 있으면 Firebase 모드로 시작하며 화면에서 Fake 모드로 전환할 수 있습니다.
Fake 모드는 테스트용이며 폰 간 동기화가 되지 않습니다. 실제 비밀번호를 사용하지 마세요.

P0-2 설정·시연·제한: `docs/MVP.md`, 검증 결과: `docs/MVP-QA.md`.
원래 P0-1 안내와 결과는 아래 및 `docs/QA.md`에 보존합니다.

---

# CoupleReels — P0-1 Android WebView probe

2026-11-09 작성. Kotlin + Jetpack Compose. 별도 패키지 `com.couplereels.app`, min Android 8.0(API 26).

이 버전은 P0-1 기술 검증 APK입니다. 커플 추천 MVP 완성본이 아닙니다.
사용자 지시의 '재생 성공 확인 후 나머지 기능 계속 구현' 게이트 때문에 실기기 재생 확인이 필요합니다.
FashionFit 파일은 수정하지 않았습니다. 기존 CoupleReels/16개 후보 추천 소스는 작업공간에서 발견되지 않았습니다.

## 로컬 빌드

JDK 17 이상(완전한 JDK), Android SDK Platform 35 / Build Tools 35.0.0 필요.
`local.properties`에 본인 SDK 경로를 지정하고 다음을 실행합니다.

```sh
./gradlew testDebugUnitTest assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`.
이 환경 전용 프록시/신뢰 저장소 설정은 배포용 프로젝트에 포함하지 않습니다.
기존 서명 앱이 있으면 동일한 debug key가 아닐 경우 업데이트 설치가 실패할 수 있습니다.

## 실기기 설치 및 검증

1. Android 8 이상 폰에서 Debug APK를 설치합니다. 또는 PC에서 `adb install -r app-debug.apk` 실행.
2. 앱을 열면 후보 1/10의 일반 Instagram 웹페이지가 표시됩니다.
3. 영상 재생을 직접 터치합니다. 재생 움직임/소리 확인 전 PASS를 누르지 않습니다.
4. '결과 기록'에서 결과와 메모를 저장합니다. 로그인 요구/재생 실패/네트워크 오류를 구분합니다.
5. 모드 칩을 눌러 공식 임베드로 전환하고 동일하게 확인·기록합니다.
6. '다음'으로 10개 URL 각각 반복합니다. 총 20개 조합이 필요합니다.
7. Instagram 앱이 폰에 설치된 상태에서도 외부 실행 여부를 확인합니다. 차단 안내가 나면 실제 외부 실행과 구분해 메모합니다.
8. 앱을 종료하고 다시 열어 마지막 URL과 결과 기록이 유지되는지 확인합니다.
9. 일반/임베드 전환, 이전/다음을 30회 반복하고 회전·백그라운드 전환 후 오류를 확인합니다.
10. 비행기 모드에서 '열기/재시도'로 오류 안내를 확인하고 네트워크 복구 후 재시도합니다.
11. Instagram의 공유 → CoupleReels Probe로 ACTION_SEND URL 수신을 확인합니다.
12. '기록 내보내기'로 JSON을 전달합니다. 내보내기는 사용자가 직접 선택한 공유 앱을 실행합니다.

페이지 로드 완료/HTTP 200은 영상 재생 성공의 증거가 아닙니다. 기록은 수동 관찰값입니다.
메모에 계정 비밀번호/인증코드 등 비밀정보를 입력하지 마세요.

## 보안과 제한

- 입력: HTTPS + 정확한 instagram.com/www.instagram.com 호스트 + 개별 `/reel/{id}/` 경로만 허용. 추적 쿼리는 제거.
- 내비게이션: Instagram HTTPS만 유지. intent/custom scheme/외부 브라우저 이동, 다운로드, 새 창을 허용하지 않습니다.
- JavaScript, DOM Storage 활성화. 사용자 터치 후 미디어 재생. 파일/콘텐츠 접근, 혼합 콘텐츠, 위험한 JS 브리지 없음.
- TLS 오류는 취소. 웹 카메라/마이크 권한 요청 거부. Safe Browsing 사용.
- 제3자 쿠키 차단. 이 설정으로 임베드 로그인/재생이 제한될 수 있으며 우회하지 않습니다.
- 공식 임베드: Instagram 공식 blockquote와 embed.js를 사용. 일반 웹: 원본 Reel URL을 직접 로드.
- Instagram 인증·콘텐츠 제한을 우회하지 않으며 스크래핑/다운로드/재업로드하지 않습니다.
- 화면 해제 시 stopLoading/removeAllViews/destroy, lifecycle pause/resume 처리. 실제 메모리 누수 검증은 미완료.
- 전체화면 재생/가로 모드 최적화/자동 스와이프는 구현하지 않았습니다. 이전·다음 버튼으로 전환합니다.
- JSON은 앱 로컬에 저장됩니다. 제거/앱 데이터 삭제 시 사라집니다. Firebase 공유가 아닙니다.

## 다음 게이트

실기기에서 적어도 한 URL/모드의 재생을 확인하고 모드별 10개 매트릭스를 채운 뒤 다음 개발 단계로 진행합니다.
Firebase에는 별도 CoupleReels 프로젝트의 Android 앱 등록(package `com.couplereels.app`),
Email/Password Authentication 활성화 및 Firestore 생성이 필요합니다.
`google-services.json`은 Android 클라이언트 설정이며 서비스 계정 키는 필요하지 않습니다.
기존 FashionFit Firebase 설정을 재사용하지 않습니다.

아직 구현하지 않은 것: Firebase 인증/연결/규칙, 커플 연결·해제, 취향 저장, 파트너 실시간 피드,
추천 알고리즘, 저장·관심 표시, 두 사용자 동기화, 다른 커플 접근 차단 테스트.

</details>
