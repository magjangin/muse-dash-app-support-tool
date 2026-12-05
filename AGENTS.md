# Muse Dash App Support Tool (뮤즈대시 모드 비서)

안드로이드 실기기(`SM-G991N`, Android 15)에서 Muse Dash 모딩 환경(`com.prpr.musedash.mod`)의 실시간 설정 파일(`config.txt`) 제어, 커스텀 곡 확인, XAPK 패키지 감지 및 자동 설치를 지원하는 네이티브 컴패니언 APK 앱입니다.

---

---

## 1. 대상 게임 및 환경 정보
- **대상 게임 패키지**: `com.prpr.musedash.mod` (Muse Dash v6.8.0, Unity 2019.4.41f1, IL2CPP 64-bit arm64-v8a)
- **뮤즈대시 2 감지 (주석으로 꺼 둠, 2026-11-15)**: 실제 패키지 이름을 몰라(검색으로 못 찾음) 추측값 `com.prpr.musedash2`로 코드만 넣고 주석 처리했다. 켜려면 이름을 Play `id=` 값으로 고치고 `MUSE_DASH_2` 주석을 `Paths`·`AppStatus`·`BridgeJson`·`AndroidBridge.getAppState`·`AndroidManifest.xml <queries>`·`assets/js/main.js` 여섯 곳에서 함께 푼다(`<queries>`를 빼먹으면 Android 11+에서 설치돼 있어도 '없음'). XAPK 탭의 파일 이름 강조(`XapkRules.looksLikeMuseDash`)는 이미 `musedash2` 파일도 잡는다.
- **컴패니언 앱 패키지**: `com.hwa.musedash.assistant`
- **테스트 실기기**: Samsung Galaxy S21 5G (`SM-G991N`, Android 15, 장치 ID: `R3CR10T2JFA`)
- **전역 설정 경로**:
  - 1순위 (공용): `/storage/emulated/0/MuseDash/config.txt`
  - 2순위 (앱 격리 Scoped Storage 대비): `/storage/emulated/0/Android/data/com.prpr.musedash.mod/files/save custom key/config.txt`
- **커스텀 곡 저장 경로**:
  - 공용 경로: `/storage/emulated/0/MuseDash/hwa/`
  - 앱 전용 경로: `/storage/emulated/0/Android/data/com.prpr.musedash.mod/files/hwa/`
- **XAPK 검색 경로**: `/storage/emulated/0/Download/`, `/storage/emulated/0/MuseDash/`
- **현재 비서 앱 버전**: v2.4.0 (versionCode 12, 2026-12-05, 받기 안정성: 포그라운드 서비스·취소·공간 확인·2GB 압축 상한). **GitHub Latest = v2.4.0** (https://github.com/magjangin/muse-dash-app-support-tool/releases/tag/v2.4.0, 태그 `v2.4.0` → 머지 커밋 `e3b9b49`(PR #14), 첨부 `MuseDash_Mod_Assistant-v2.4.0.apk` 65,805 B, SHA-256 `4ff62e27…e9e9`, 서명 인증서 `1e08a903…5953`). 이 릴리스 빌드는 기기 미연결로 실기기에서 다시 돌리지 않았다(같은 코드의 2026-11-17 브랜치 빌드가 실기기 9/9). 그 전 릴리스 v2.3.1 (versionCode 11, 2026-11-14, 모두 받기 안내 문구 두 개 수정): GitHub (https://github.com/magjangin/muse-dash-app-support-tool/releases/tag/v2.3.1, 태그 `v2.3.1` → 머지 커밋 `651e5c3`, 첨부 `MuseDash_Mod_Assistant-v2.3.1.apk` 62,277 B, SHA-256 `da393e3d…5b4d`, 서명 인증서 `1e08a903…5953`, latest 링크로 다시 받아 해시 일치). 기기에는 v2.3.1 release 빌드(브랜치 빌드)가 깔려 있다. 그 전 릴리스 v2.3.0 (versionCode 10, hwa.moe 탭 검색·태그·정렬·모두 받기·받기 대기열): GitHub (https://github.com/magjangin/muse-dash-app-support-tool/releases/tag/v2.3.0, 태그 `v2.3.0` → 머지 커밋 `fc6010c`, 첨부 `MuseDash_Mod_Assistant-v2.3.0.apk` 62,129 B, SHA-256 `db507736…cb01`, 서명 인증서 `1e08a903…5953`, latest 링크로 다시 받아 해시 일치). 그 전 GitHub 릴리스 v2.2.0(versionCode 9, 내 곡 탭이 게임과 같은 곡 규칙 사용): 태그 `v2.2.0` → 머지 커밋 `0de7a61`, 첨부 58,301 B, SHA-256 `2367bcc9…af7b`, 서명 인증서 `1e08a903…5953`. v2.1.0(versionCode 8, 토글 2개)은 태그·릴리스 없이 v2.2.0 릴리스 노트에 함께 적었다.
- **게임 버전과 고정 여부**:
  - 기기의 모드 게임 `com.prpr.musedash.mod`: versionName 6.8.0, versionCode 632, targetSdk 36. adb로 사이드로드한 복제 패키지라(`installerPackageName=null`, 마지막 갱신 2026-11-01) 스토어 자동 업데이트를 받지 않는다. 사실상 고정이다.
  - Steam Build ID·DepotDownloader·`.acf` 패치 차단은 안드로이드라 해당 없다. 정품 `com.prpr.musedash`(Play 설치본)는 Play 자동 업데이트를 꺼 둬야 한다. 원본 APK 해시와 OBB 크기는 게임 저장소 AGENTS.md ①에 있다.
  - 비서 앱은 게임의 `libil2cpp.so` RVA를 쓰지 않는다. 게임이 바뀌어도 영향받는 것은 SongProvider 규약을 쓰는 mod.js 쪽이다(3-1절).
- **런타임 백엔드와 디컴파일 경로**:
  - 게임은 Unity 2019.4.41f1 **IL2CPP**(arm64-v8a)다. 덤프·디컴파일은 게임 저장소 `H:\source\repos\com.prpr.musedash_v6.8.0-unity-android`에 있다: `il2cpp_dump\`(dump.cs·script.json·il2cpp.h), `jadx_src\`(Java), 후킹 RVA 표 `docs\hooks.md`.
  - 비서 앱은 일반 Java 앱이라 디컴파일할 대상이 없다. 소스가 전부다.

---

---

## 2. 아키텍처 및 설계 Rationale
- **v2.0.0 (2026-11-12)부터 일반 Gradle 프로젝트** (`app/` 모듈, AGP 9.5.1, Gradle 9.9.1 래퍼, compileSdk 36, minSdk 26, targetSdk 34, Java 17). Android Studio 2026.2로 연다.
  - 빌드 PC 환경: Android SDK `H:\Android\Sdk` (cmdline-tools, platform-tools 37, platforms;android-36, build-tools 36.1.0, 사용자 환경 변수 `ANDROID_HOME`), JDK 21 Temurin, Android Studio `C:\Program Files\Android\Android Studio`. `local.properties`(커밋 안 함)에 `sdk.dir=H\:/Android/Sdk`.
  - v1.0.x의 `build_apk.py`(aapt2+javac+d8+uber-apk-signer)와 프로젝트 루트 `sdk/`(무시 목록)는 더 쓰지 않는다. `sdk/`는 지워도 된다.
- **UI는 WebView 유지** (사용자 결정: Compose 재작성 대신 구조 정리). `assets/index.html`(뼈대) + `app.css` + `js/*.js`(v2.0.1에서 `app.js`를 나눔: `core`(브리지 호출·`el()`·확인 창·`state`) → `config` → `songs` → `store` → `xapk` → `main`(탭·이벤트·시작) 순서로 읽는 일반 `<script>`). ES 모듈은 `file:///android_asset`에서 CORS로 막힐 수 있어 쓰지 않고, 최상위 `const`/`function`을 전역으로 공유한다. 실기기 테스트가 전역 `confirmBox`를 부르므로 이름을 바꾸면 테스트도 고친다. 서버·파일에서 온 문자열은 `el()` 헬퍼로 `textContent`에만 넣는다 — v1.0.x는 hwa.moe 제목·태그를 `innerHTML`로 넣어, 서버 데이터가 파일 삭제·설치까지 하는 브리지를 부를 수 있었다.
- **네이티브는 기능별 클래스, `AndroidBridge`는 얇은 JS 창구**: 스레드 분리와 결과 전달만 한다. JSON 모양은 `BridgeJson`, 앱·게임 버전과 저장소 권한은 `AppStatus`(v2.0.1). 결과는 `MainActivity.callJs(fn, args...)`가 `JSONObject.quote`로 인코딩해 `window.on*`를 부른다.
  - `config/ModConfig`(config.txt 규칙, 순수 Java) · `config/ConfigRepository`(파일·MediaStore 소유자)
  - `songs/SongLibrary`(목록·삭제·자켓) · `songs/SongInfo`(곡 하나, `of()`가 파일 이름·info 내용으로 채움) · `songs/SongDownloader`(hwa.moe ZIP) · `songs/SafePaths`(폴더 이름·zip slip)
  - `songs/HwaManifest`·`songs/ChartFiles`·`songs/TextNormalizer`(v2.2.0, 순수): 게임 mod.js 곡 규칙의 Java 사본. 3-2절.
  - `xapk/XapkRules`(순수) · `xapk/PackageInstaller` · `records/RecordResetQueue`
  - 순수 Java로 뺀 규칙은 JVM 단위 테스트(`app/src/test`)로, 기기 의존 동작은 실기기 테스트(`app/src/androidTest`)로 검증한다.
- **앱 본체는 외부 라이브러리 0개** (androidx 없음 → release APK 약 58KB, v2.2.0). AGP 9의 내장 Kotlin이 kotlin-stdlib(약 2MB)를 넣어서 `gradle.properties`에 `android.builtInKotlin=false`를 둔다. FileProvider도 androidx 대신 `GenericFileProvider`(캐시·공용 저장소 아래 파일만 엶).
- **서명 키 고정**: `signing/uber-debug.keystore` = v1.0.x를 서명한 uber-apk-signer 내장 공개 debug 키(alias `androiddebugkey`, 암호 `android`, SHA-256 `1e08a903…5953`). debug·release 모두 이 키. 바꾸면 기존 사용자가 앱을 지워야 해서 설정 예약·권한이 날아간다.
- **targetSdk 34 유지**: 35+는 edge-to-edge 강제 등 동작이 바뀌고, 사이드로드 전용이라 올릴 이득이 없다.
- **`QUERY_ALL_PACKAGES` 제거** → `<queries>`에 게임 패키지와 `INSTALL_PACKAGE` 인텐트만. 게임 설치 확인·실행·`grantUriPermission`, 시스템 설치기 찾기(#13) 모두 실기로 확인.
- 곡 자켓은 `https://assistant.local/cover/<폴더>`를 `shouldInterceptRequest`에서 파일로 답한다(실제 네트워크로 안 나감). WebView에 `file://` 기기 경로를 열지 않기 위해서다.

---

---

## 빌드·배포 요약

- **빌드:** Gradle 프로젝트(`JAVA_HOME` = JDK 17+, `./gradlew assembleRelease` → `app/build/outputs/apk/release/app-release.apk`).
- 실기기 테스트·권한(`MANAGE_EXTERNAL_STORAGE`)·공용 `config.txt` 소유자 설정·릴리스 절차는 [docs/handover/build-and-release.md](docs/handover/build-and-release.md) 참고.

---

## 주제별 상세 문서 (`docs/handover/`)

| 문서 | 언제 읽는가 |
|---|---|
| [features-and-bridge.md](docs/handover/features-and-bridge.md) | 탭별 기능, AndroidBridge JS 규약, 게임(`mod.js`)과 짝을 이루는 코드가 필요할 때 |
| [build-and-release.md](docs/handover/build-and-release.md) | 빌드, 실기기 설치, 권한 부여, GitHub 릴리스 절차를 실행할 때 |
| [dead-ends.md](docs/handover/dead-ends.md) | Scoped Storage, `connectedAndroidTest`, WebView, `hwa.moe` 연동 등에서 막혔을 때 |
