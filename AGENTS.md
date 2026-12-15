# Muse Dash App Support Tool (AGENTS.md)

안드로이드 실기기(`SM-G991N`, Android 15, `R3CR10T2JFA`)에서 Muse Dash 모딩 환경의 `config.txt` 실시간 제어, `hwa.moe` 커스텀 곡 관리·기록 초기화 IPC, XAPK/OBB 자동 설치를 지원하는 네이티브 Java + WebView 컴패니언 APK(`com.hwa.musedash.assistant`, v2.4.0 / versionCode 12)입니다.  
대상 게임은 사이드로드 복제본 `com.prpr.musedash.mod`(v6.8.0 / versionCode 632 / targetSdk 36 / Unity 2019.4.41f1 IL2CPP arm64-v8a)이며, Gradle 9.9.1 · AGP 9.5.1 · Java 17 · 외부 라이브러리 0개(release APK ~65KB)로 빌드합니다(단위 45/45 · 실기기 9/9, 브랜치 빌드 검증).

## 핵심 불변 규칙 (Always-On Invariants)
1. **공용 `config.txt` 비파괴 덮어쓰기**: `/storage/emulated/0/MuseDash/config.txt`는 절대 삭제·재생성하지 않고 truncate 덮어쓰기만 한다(소유자가 비서 앱으로 바뀌면 게임이 못 읽음). 별칭·주석·미등록 키를 보존하고 바꾼 키 줄만 교체한다.
2. **게임(`mod.js`) 규칙 동기화 및 개인판 전용 배포**: `ModConfig`·`HwaManifest`·`ChartFiles`·`TextNormalizer`·`SongProvider` 규약을 수정하면 게임 저장소(`com.prpr.musedash_v6.8.0-unity-android`)의 `tools/frida/mod/src`와 반드시 맞춘다. 기기에는 개인 전체판 `build/clone/mod.js`만 올린다(`unlockItems` 확인).
3. **서명 키 · SDK · WebView 제약**: 서명 키(`signing/uber-debug.keystore`)와 `targetSdk 34`, `android.builtInKotlin=false`(외부 의존성 0개)를 고정한다. `assets/js/*.js`는 ES 모듈을 쓰지 않고 순서대로 로드하며, 서버/파일 문자열은 `el()`로 `textContent`에만 넣고 전역 `confirmBox` 이름을 유지한다.
4. **계측 테스트 및 Nox ADB 규칙**: `connectedAndroidTest`는 금지(앱 데이터·권한 삭제 및 adb 충돌). `assembleDebugAndroidTest` 후 반드시 `nox_adb` + `am instrument`로 실행하고, PowerShell 또는 `MSYS_NO_PATHCONV=1`을 쓴다.
5. **아이콘 불변**: `hwa_tag_icon.png`, 앱 런처 아이콘 및 아이콘 관련 코드는 수정·이동·덮어쓰기하지 않는다.
6. **URI 권한 및 패키지 가시성**: `SongProvider`(`exported=false`)는 `onCreate`·`onResume`·`launchGame`·초기화 예약마다 게임에 prefix 읽기 권한을 재부여한다. `QUERY_ALL_PACKAGES` 대신 `<queries>`를 유지하며, 뮤즈대시 2 감지는 현재 주석 비활성화 상태(`MUSE_DASH_2` 6곳 + `<queries>`).
7. **릴리스 규칙**: 릴리스 노트는 BOM 없는 UTF-8로 작성하고, Git 태그는 PR 머지 커밋에만 붙인다.

## 빌드 · 테스트 · 실행
- **빌드 · 단위 테스트 · Lint** (`JAVA_HOME` = JDK 17+):
  - `.\gradlew.bat testDebugUnitTest lintDebug assembleRelease` → `app\build\outputs\apk\release\app-release.apk`
- **실기기 계측 테스트**:
  - `.\gradlew.bat assembleDebug assembleDebugAndroidTest`
  - `nox_adb -s R3CR10T2JFA` 로 설치 후 `am instrument -w com.hwa.musedash.assistant.test/androidx.test.runner.AndroidJUnitRunner`
- **실기기 배포 · 권한 · 소유자 설정**:
  - `nox_adb -s R3CR10T2JFA push app\build\outputs\apk\release\app-release.apk /data/local/tmp/app.apk` → `pm install -r --user 0 /data/local/tmp/app.apk`
  - `nox_adb -s R3CR10T2JFA shell appops set com.hwa.musedash.assistant MANAGE_EXTERNAL_STORAGE allow`
  - (기기당 1회) `nox_adb -s R3CR10T2JFA shell "content update --uri content://media/external/file --bind owner_package_name:s:com.prpr.musedash.mod --where \"_data='/storage/emulated/0/MuseDash/config.txt'\""`

## 상세 문서 라우팅 (docs/handover/)
| 문서 | 내용 및 열람 시점 |
|---|---|
| [architecture-and-env.md](docs/handover/architecture-and-env.md) | 대상 게임·경로·릴리스 이력(v2.1.0~v2.4.0)·Gradle/SDK 환경·클래스 구조·설계 Rationale |
| [features-and-bridge.md](docs/handover/features-and-bridge.md) | 4대 탭 기능 명세, `SongProvider`/`AndroidBridge` 규약, 게임 `mod.js` 대조 표 및 교차 검증 도구 |
| [build-and-release.md](docs/handover/build-and-release.md) | 전체 빌드/설치/권한 명령어, 버전별 실기기 검증 기록, GitHub PR/태그/릴리스 절차 |
| [dead-ends.md](docs/handover/dead-ends.md) | Scoped Storage, MediaStore 소유자, `SongProvider`, XAPK OBB, `connectedAndroidTest`, WebView 등 실패 이력 #1~#17 |
| [SONG_FOLDER.md](docs/SONG_FOLDER.md) · [USAGE.md](docs/USAGE.md) | 커스텀 곡 폴더 규격 및 사용자 사용 안내 |
| [INSTALL.md](docs/INSTALL.md) · [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | 설치 안내 및 문제 해결 ([README.md](README.md), [CHANGELOG.md](CHANGELOG.md)) |
