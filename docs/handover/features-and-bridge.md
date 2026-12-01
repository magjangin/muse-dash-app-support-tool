# Muse Dash App Support Tool — 핵심 기능 및 게임 연동 규약

> 상위 허브 문서: [AGENTS.md](../../AGENTS.md)  
> 이 문서는 `AGENTS.md` 분량 경량화를 위해 원문을 손실 없이 분리한 상세 문서입니다.

---

## 3. 핵심 기능 명세
1. **모드 설정 관리 (Config Manager)**:
   - `config.txt` 실시간 읽기/쓰기 파싱.
   - 플레이 보조: **오토플레이** (`autoPlay`), **강제퍼펙트** (`forcePerfect`), **피버충전금지** (`blockFever`).
   - 연출 옵션: **시네마** (MP4 BGA 비디오 재생, `enableCinema`), **고스트노트보이기** (`showGhostNotes`).
   - 스킨·이벤트 (v2.1.0): **커스텀 스킨** (`enableSpineSkin`, 키 `스파인스킨`, 기본 켬), **강제크리스마스** (`forceChristmas`, 기본 끔). mod.js(`spine/index.ts`의 Spine Init 훅, `christmas.ts`)가 판을 시작할 때 값을 보므로 실시간이 아니라 다음 판부터 적용된다.
   - 키·별칭·기본값은 `ModConfig.OPTIONS`가 mod.js `src/config.ts`의 `currentConfig`와 똑같이 갖는다. 별칭(`크리스마스`, `커스텀스킨`, `올퍼펙트`, 영문 키 등)도 대소문자 없이 읽고, 저장할 때 그 줄을 정식 키로 바꾼다. 별칭을 안 읽으면 사용자가 `크리스마스=true`로 적어 둔 파일에 앱이 `강제크리스마스=false`를 덧붙여 덮어써 버린다. mod.js에 설정이 늘면 여기 `OPTIONS`·`assets/js/config.js`의 `OPTIONS`·`defaultText`·실기기 테스트 토글 수를 같이 고친다.
   - 토글은 바꾸는 즉시 저장, [파일 다시 읽기], [기본값으로](확인 창). 저장 때마다 파일을 새로 읽어 바꾼 키 줄만 교체한다(앱을 켜 둔 채 PC에서 고친 내용을 옛 사본으로 덮지 않게). v2.0.0에서 [설정 저장] 버튼은 없앴다.
2. **hwa.moe 온라인 커스텀 곡 다운로더 & 주입기 (Online Store)**:
   - 화평님의 공식 커스텀 앨범 플랫폼 `https://hwa.moe` Supabase REST API 연동.
   - 온라인 앨범 실시간 탐색 (자켓 커버, 곡 제목, 난이도 뱃지, 태그).
   - 검색·필터(전체/안 받은 곡/받은 곡), 받기 진행 막대(서버가 Content-Length를 안 주면 '받는 중' 애니메이션 — 2026-11-12엔 hwa.moe가 안 줬고, 11-14엔 줘서 %로 나왔다).
   - [⬇ 받기] 원클릭 시 `https://hwa.moe/api/download/<album_id>`에서 ZIP 스트림 다운로드 -> `/storage/emulated/0/MuseDash/hwa/`에 압축 해제. 게임은 다음 시작 때 `SongProvider`로 가져간다 (#10). v1.0.3부터 게임 폴더(`Android/data/.../files/hwa/`)에 직접 쓰는 미러링 코드는 없다 (#8 정정).
   - v2.0.0: `.dl_<폴더>` 임시 폴더에 다 푼 뒤 `renameTo`로 바꾼다. 끊기면 반쪽 곡이 남지 않는다(점 폴더는 앱 목록·`SongProvider` 모두 건너뜀). 같은 폴더가 있으면 지우고 바꾼다. 남은 `.dl_`/`.del_`은 앱 시작 때 `SongLibrary.cleanupLeftovers()`가 지운다.
   - 이미 기기에 있는 곡 자동 감지(폴더 이름 또는 info.txt 제목이 앨범 파일 이름·제목과 같으면) → `[✓ 받음]` + `[삭제]`.
   - **v2.3.0 검색·받기 (전부 `assets/js/store.js`, 네이티브는 그대로)**:
     - 서버 데이터(2026-11-14, 14곡): 제목이 `뮤즈대시 커스텀 N레벨 <곡>` 꼴이고 머리말 레벨이 실제 `difficulty`와 다른 곡이 있다(`5레벨 You’re Under Arrest` = 7). 그래서 `albumName()`이 머리말을 떼고 레벨은 `difficulty_easy/hard/master/hidden`(없으면 `difficulty`) 배지로만 보인다. `artist`는 모두 null이라 검색 대상에서 뺐다. `platforms`(`['pc']`만인 곡이 많음)는 기기에서 그 곡들이 잘 돌아서 무시한다.
     - `albumMatches()`: 제목·폴더(download_filename)·description·태그를 `searchKey()`(NFC, 소문자, 공백·따옴표·기호 제거)로 비교. 낱말은 AND. 자음만으로 된 낱말은 `choseong()`로 비교. **NFKC를 쓰면 안 된다**: 호환 자모 `ㄱ`(U+3131)이 첫가끝 자모(U+1100)로 바뀌어 초성 검색이 깨진다.
     - 받기 대기열: `state.downloads[id]`가 `'queued'` 또는 진행률. `pumpDownloads()`가 동시에 `MAX_PARALLEL_DOWNLOADS`(2)개까지만 `downloadSong`을 부른다. 브리지 쪽 `background`는 `newCachedThreadPool`이라 JS가 막지 않으면 전부 동시에 받는다. 받는 중인 곡을 멈추는 기능은 없다(브리지에 취소가 없음).
     - **받기 안정성 (미출시, 브랜치 `feat/download-stability`, 2026-11-17)**: ① `DownloadService`(포그라운드 서비스, `dataSync`)는 알림으로 프로세스만 살려 둔다. 받기 자체는 여전히 `AndroidBridge` 스레드. 곡 수는 `activeDownloads`로 세고, 0이 돼도 **15초 뒤에** 끈다 — JS 대기열이 다음 곡을 시작하기까지 잠깐 0이 되는데, 앱이 백그라운드일 때는 서비스를 새로 못 켜므로(API 31+) 꺼졌다 켜지면 안 된다. 서비스를 못 켜면(`startForegroundService` 예외) 받기는 보호 없이 계속한다. 알림 권한(`POST_NOTIFICATIONS`)은 요청하지 않는다(거부돼도 서비스는 돈다). ② 취소: `cancelDownload(albumId)`가 `AtomicBoolean`을 세우면 `CountingStream`이 다음 읽기에서 `CancelledException`을 던지고 `.dl_` 임시 폴더가 지워진다 → `onSongDownloadCancelled`. 응답이 느리면(`readTimeout` 120초) 취소 반영이 늦을 수 있다. ③ 시작 전 `getUsableSpace()`가 ZIP 크기 + 64MB(크기를 모르면 256MB)보다 작으면 실패, 푸는 도중 합계가 2GB를 넘으면 실패(압축 폭탄). ④ 성공 토스트는 네이티브에서 빼고 `store.js` `finishDownload()`가 받는 중·대기 곡이 하나도 없을 때 한 번만 띄운다(모두 받기에서 곡마다 뜨던 것).
3. **커스텀 곡 & 런처 (Custom Songs & Launcher)**:
   - 기기 내 등록된 커스텀 곡 목록 실시간 파싱 및 세부 메타데이터(BMS, BGM, 자켓) 표시.
   - **v2.2.0: 게임과 같은 곡 규칙** (3-2절). 제목(`커스텀 곡 제목` → `곡 이름` → 폴더), 아티스트, 음악·자켓·영상 고르기, 임시본 뺀 BMS 수, 레벨, 난이도별 채보, 크리스마스 배경, info.txt 곡별 설정을 게임 코드 그대로 계산한다. 게임이 건너뛸 곡(info `.txt`·정식 `.bms` 없음)은 `gameSkip` → 빨간 '게임에 안 보임', 그 밖의 문제(난이도별 채보 못 찾음·음악 없음·모르는 info 키)는 `warnings` → 주황 글씨. 건너뛸 곡도 목록에는 둔다(지울 수 있게, `isValid()`는 예전처럼 BMS나 음악이 하나라도 있으면). 사용자용 설명은 `docs/SONG_FOLDER.md`.
   - 앱 표시용 아티스트 기본값은 `Custom`(게임은 `화영왕 N`). 하위 경로 난이도별 채보(`sub/a.bms`)는 게임은 존재 확인 없이 받고 나중에 읽다 실패하면 기본 채보로 대신하므로, 앱은 실제 파일이 없을 때 경고를 띄운다. 이 두 가지만 게임과 일부러 다르다.
   - **커스텀 로컬 기록 초기화 (전체 / 곡별)**:
     - **`[ 🔄 전체 기록 초기화 ]`**: 모든 커스텀 곡의 로컬 플레이 기록(점수, 정확도, 풀콤보 등) 일괄 리셋 예약.
     - 각 곡별 **`[ 🔄 기록 리셋 ]`**: 특정 곡의 모든 난이도 기록 리셋 예약.
     - 오터치 방지를 위한 Fluent 다크 감성의 인앱 확인 모달(`confirmModal`) 지원.
     - `SongProvider` IPC를 통해 게임 시작 시 `files/record/` 내 대상 `.json`, `.bak` 파일을 게임 UID 권한으로 완벽 클렌징 (#14).
   - 예약된 곡에 '기록 초기화 예약' 표시, [예약 취소](`cancelRecordResets`).
   - 각 곡별 **`[삭제]`** (확인 창): 폴더를 `.del_<시각>_<이름>`으로 바꿔 목록·게임에서 바로 빼고 뒤에서 지운다(119MB·수천 파일 곡은 실제 삭제에 5~10초, 실측). 공용 폴더에서 지운다. 게임 폴더의 사본은 게임이 다음 시작 때 지운다(`.from_assistant` 표시가 있는 폴더만, adb로 넣은 곡은 그대로).
   - `[ ▶ 뮤즈대시 모드 실행하기 ]` 터치 시 `com.prpr.musedash.mod` 앱 자동 런칭.
4. **XAPK 탐색 및 인스톨러 (XAPK Manager)**:
   - 기기 내 다운로드 폴더의 `.xapk` / `.apk` 자동 탐색 (MuseDash 관련 파일 하이라이트).
   - XAPK 감지 시 내부 ZIP 스트림에서 `base.apk`를 캐시로 임시 추출 후 `GenericFileProvider`를 통해 시스템 패키지 설치 창 자동 호출.
   - XAPK 내 `*.obb`는 항목 경로(`Android/obb/<패키지>/...`) 그대로, 그런 경로가 아니면 `manifest.json`의 `package_name` 폴더로 배치한다(v1.0.3, 전엔 `com.prpr.musedash.mod` 고정). 같은 크기 OBB가 이미 있으면 건너뛴다.
   - XAPK는 압축을 풀기 **전에** `canRequestPackageInstalls()`를 확인하고, 없으면 '출처를 알 수 없는 앱 설치' 설정 화면을 띄운다 (#12).

---

## 3-1. 게임 연동 규약 (주입 파이프라인·브리지 시그니처)
비서 앱은 게임 프로세스에 아무것도 주입하지 않는다. 주입은 게임 쪽 Frida Gadget이 하고, 비서 앱은 그 mod.js가 읽어 가는 파일과 provider만 내놓는다. 아래 규약 가운데 하나를 바꾸면 게임 저장소의 mod.js도 같이 고쳐 다시 올려야 한다.

- **게임 쪽 주입 경로** (자세한 건 게임 저장소 AGENTS.md ④):
  - `com.prpr.musedash.mod`는 정품 APK에 `System.loadLibrary("frida-gadget")`을 넣은 복제 패키지다.
  - Gadget은 script 모드로 `/storage/emulated/0/Android/data/com.prpr.musedash.mod/files/mod.js`를 실행한다(`on_change: reload`).
  - mod.js 빌드: 게임 저장소 `tools/frida/mod`에서 `npm run build` → `build/clone/mod.js` → `nox_adb push build/clone/mod.js /sdcard/Android/data/com.prpr.musedash.mod/files/mod.js`.
  - 이 경로가 PC 모드의 `Mods/`에 해당하는 배포 위치다. 기기에는 개인 전체판만 올린다(Dead End #10의 사고 기록).
  - 공개본(`muse-dash-phone/mod`)으로 옮길 때는 2026-11-13부터 게임 저장소의 `python -I tools/sync_public.py`를 쓴다(`preserve/`와 `// @private` 줄을 빼고 해금 문자열이 들어가면 실패). 자세한 건 게임 저장소 AGENTS.md.
- **config.txt**: mod.js `src/config.ts`가 공용 `/MuseDash/config.txt`를 1초마다 읽는다. 못 읽으면 `files/save custom key/config.txt`로 폴백한다. 키는 `ModConfig`가 정의한다. 소유자 문제는 Dead End #9.
- **SongProvider** (`content://com.hwa.musedash.assistant.songs`, `exported=false`, `grantToGame()`이 prefix 읽기 권한을 준다):
  | URI | 반환 | 쓰는 곳 |
  |---|---|---|
  | `/list` | 커서 `(path, size, mtime)`, path는 `hwa/` 기준 상대 경로, 점 파일·폴더 제외 | `assistant.ts` `pullFromAssistant()` |
  | `/file/<경로>` | 읽기 전용 파일(`..` 탈출·쓰기 거부) | 같은 곳, 크기가 다른 파일만 `files/hwa`로 복사 |
  | `/record_resets` | 커서 `(target)`, `ALL` 또는 곡 폴더 이름 | 같은 곳, `files/record/`의 `.json`·`.bak`·`.tmp` 삭제 |
  | `/record_resets_ack` | 커서 `(status)`, 예약 목록 비우기 | 삭제 뒤 |
  - 권한은 `MainActivity.onCreate`·`onResume`·`launchGame`·기록 초기화 예약 때 준다. 게임을 강제 종료하거나 재부팅하면 권한이 사라진다.
  - 게임이 provider를 부르는 시점: 2026-11-09(게임 커밋 `9e7b7e1`)부터 `index.ts`가 **콜드 스타트 때 Unity가 뜨기 전(onCreate 안)** `restoreCache` 다음에 `pullFromAssistant(HWA_DIR)`를 부른다. `loadLibrary()` 안에서는 더 부르지 않으므로 mod.js 핫리로드(`on_change: reload`)로는 곡·기록 초기화가 반영되지 않는다. 시작 로그는 `assistant-sync-start` → `assistant-sync`(또는 `-skip`), 기록 초기화는 `record-resets-completed`.
- **화면(JS) ↔ 네이티브** (`window.AndroidBridge`, 모든 메서드는 `@JavascriptInterface`, JavaBridge 스레드에서 불린다):
  - 바로 JSON 문자열을 돌려주는 메서드: `getAppState`, `getConfig`, `setConfigOption(id, bool)`, `resetConfig`, `listSongs`, `getPendingRecordResets`, `scanPackages`. 모양은 `BridgeJson`이 정한다.
  - 오래 걸리는 일은 `void`로 돌아오고, 결과는 `MainActivity.callJs`가 `window.on*`로 알린다:
    - 곡 받기 `downloadSong(albumId, title, filename)`(같은 id를 이미 받는 중이면 무시) · 취소 `cancelDownload(albumId)` → `onSongDownloadCancelled(albumId)`. 진행 `onSongProgress(albumId, percent, bytes)`, 끝나면 `onSongInstalled(albumId, folder)`, 실패하면 `onSongDownloadFailed(albumId, message)`.
    - 곡 삭제 `deleteSong(folder)` → `onSongDeleted(folder, count)`.
    - 설치 `installPackage(path)` → `onPackageStatus(path, message, percent)`, 끝나면 `onPackageDone(path, ok)`.
  - 그 밖의 `void` 메서드: `requestStoragePermission`, `resetAllRecords`, `resetSongRecord(folder)`, `cancelRecordResets`, `launchGame`, `openUrl(https만)`, `showToast`.
  - 네이티브가 부르는 것: `onAppResume()`, `onBackPressed()`. `onBackPressed()`가 `true`를 돌려주면 네이티브는 뒤로 가기를 하지 않는다.
  - `listSongs` 항목(v2.2.0): `{folder, title, artist, bmsCount, hasMusic, hasVideo, hasCover, pendingReset, levels[5](레벨 또는 null), difficultyCharts(찾은 난이도별 채보 수), christmas, overrides{autoPlay, blockFever, cinema, showGhostNotes, fixDt 중 info에 값이 있는 것}, gameSkip(문자열 또는 null), warnings[]}`. 화면(`songs.js`)은 그리기만 하고 판단은 네이티브가 한다.

---

## 3-2. 게임 소스와 짝을 이루는 코드 (게임 쪽이 바뀌면 같이 고칠 것)
비서 앱 일부는 게임 mod.js 소스(`H:\source\repos\com.prpr.musedash_v6.8.0-unity-android\tools\frida\mod\src`)를 Java로 옮긴 사본이다. 게임 저장소에는 이 규칙들의 테스트가 없으므로 앱의 JVM 테스트와 아래 대조가 사실상 유일한 검증이다.

| 게임 파일 | 앱 파일 | 무엇 |
|---|---|---|
| `config.ts` (`currentConfig`, `reloadConfig`의 키·별칭, `DEFAULT_CONFIG_TEXT`) | `config/ModConfig.java` (`OPTIONS`, `parseBool`, `defaultText`) · `assets/js/config.js` (`OPTIONS` 설명) · 실기기 테스트 토글 수 | 설정 키·별칭·기본값·주석 |
| `hwa/manifest.ts` (`parseManifest`, `normalizeKey`, 키 확인 순서) | `songs/HwaManifest.java` | info.txt 읽기 |
| `hwa/chartFiles.ts` (`isTempFile`, `pickDefaultBms`, `resolveChartName`) | `songs/ChartFiles.java` | 채보 고르기 |
| `hwa/library.ts` (`pickManifest`, music/cover/video 정규식, 건너뛰기 조건) | `songs/ChartFiles.java` 상수 · `songs/SongInfo.of()` | 파일 고르기, '게임에 안 보임' |
| `hwa/text.ts` (`normalizeEnglishContractions`) | `songs/TextNormalizer.java` | 제목 축약형 |
| `autoplay.ts`·`fever.ts`(전역 또는 곡), `customChart.ts` 시네마(전역 그리고 곡), `ghost.ts`(곡 우선), `christmas.ts`(커스텀은 곡 값만) | `assets/js/songs.js` 주석 · `ModConfig.defaultText` 주석 · `docs/SONG_FOLDER.md` 4절 | 곡별 설정 우선순위 설명 |
| `hwa/assistant.ts` (`AUTHORITY`, `/list`·`/file`·`/record_resets`·`/record_resets_ack`, `.from_assistant`) | `SongProvider.java` · `records/RecordResetQueue.java` | 3-1절 provider 규약 |

- 확인 방법: `git -C <게임 저장소> log --oneline <마지막 대조 커밋>..HEAD -- tools/frida/mod/src/config.ts tools/frida/mod/src/hwa/` 로 바뀐 게 있는지 본다. **마지막 대조: 게임 `0f4bfb2`(2026-11-14)**. 이때 `config.ts`·`hwa/`의 마지막 변경은 `257f834`(크리스마스·스킨)였고 앱은 v2.1.0에서 이미 맞췄다. 11-13 리팩토링(`b988f81`)은 `spineSkin.ts`→`spine/`, `customTag.ts`→`tag/`, `customAudio.ts`→`audio/`, `battle.ts`→`battle/`, `preserve*.ts`→`preserve/`로 나눈 것뿐이라 앱 규약에 영향이 없다.
- **교차 대조 도구** (`H:\Android\_xcheck\`, 저장소 밖, 2026-11-14 만듦): 같은 입력을 게임 TS 원본과 앱 Java로 돌려 결과를 줄 단위로 비교한다.
  1. 기기 곡 덤프: `nox_adb shell 'cd /sdcard/MuseDash/hwa && for d in *; do echo "##DIR $d"; ls -1p "$d" | while read f; do echo "##F $f"; done; for t in "$d"/*.txt; do [ -f "$t" ] && echo "##TXT ${t#*/}" && base64 -w0 "$t" && echo; done; done' > raw.txt`
  2. `python -I make_corpus.py raw.txt corpus.json` (기기 곡 + 경계 사례 5개) → `python -I to_lines.py corpus.json corpus.lines`
  3. TS: 게임 `hwa/manifest.ts`·`chartFiles.ts`·`text.ts`를 `ts/`에 복사하면서 `from "./x.js"`를 `"./x.ts"`로 바꾸고 `node ts/run.ts corpus.json > ts.txt` (Node 24의 타입 제거 실행, 빌드 도구 불필요). `run.ts`의 `pickManifest`·`pickFile`은 `library.ts`에서 복사한 것이라 그쪽이 바뀌면 같이 고친다.
  4. Java: `javac -encoding UTF-8 -cp <app\build\intermediates\javac\debug\compileDebugJavaWithJavac\classes> -d out XCheck.java` → `java -cp "out;<classes>" XCheck corpus.lines > java.txt`
  5. 두 파일을 줄 단위로 비교. 2026-11-14: 곡 10개 × 25항목 = 250줄, 차이 0.

---

---
