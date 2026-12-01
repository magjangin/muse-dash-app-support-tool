# Muse Dash App Support Tool — 빌드 및 배포 파이프라인

> 상위 허브 문서: [AGENTS.md](../../AGENTS.md)  
> 이 문서는 `AGENTS.md` 분량 경량화를 위해 원문을 손실 없이 분리한 상세 문서입니다.

---

## 4. 빌드 및 배포 파이프라인
```powershell
# 1. 빌드 + 단위 테스트 + lint (JAVA_HOME = JDK 17+)
.\gradlew.bat testDebugUnitTest lintDebug assembleRelease
# 산출물: app\build\outputs\apk\release\app-release.apk (약 58KB)

# 2. 실기기 계측 테스트 — connectedAndroidTest는 쓰지 않는다 (아래 Dead End #15)
.\gradlew.bat assembleDebug assembleDebugAndroidTest
nox_adb -s R3CR10T2JFA push app\build\outputs\apk\debug\app-debug.apk /data/local/tmp/t.apk
nox_adb -s R3CR10T2JFA shell pm install -r -t --user 0 /data/local/tmp/t.apk
nox_adb -s R3CR10T2JFA push app\build\outputs\apk\androidTest\debug\app-debug-androidTest.apk /data/local/tmp/t.apk
nox_adb -s R3CR10T2JFA shell pm install -r -t --user 0 /data/local/tmp/t.apk
nox_adb -s R3CR10T2JFA shell am instrument -w com.hwa.musedash.assistant.test/androidx.test.runner.AndroidJUnitRunner
nox_adb -s R3CR10T2JFA shell pm uninstall com.hwa.musedash.assistant.test

# 3. 배포본 설치 (debug 위에 release를 덮어도 됨, 같은 키)
nox_adb -s R3CR10T2JFA push app\build\outputs\apk\release\app-release.apk /data/local/tmp/app.apk
nox_adb -s R3CR10T2JFA shell pm install -r --user 0 /data/local/tmp/app.apk

# 4. All Files Access 권한 부여 (Android 11+, 처음 한 번)
nox_adb -s R3CR10T2JFA shell appops set com.hwa.musedash.assistant MANAGE_EXTERNAL_STORAGE allow

# 5. 앱 실행
nox_adb -s R3CR10T2JFA shell monkey -p com.hwa.musedash.assistant -c android.intent.category.LAUNCHER 1

# 6. (기기당 1회) 공용 config.txt 소유자를 게임으로 지정 — 이게 없으면 게임이 설정 토글을 못 읽음 (Dead End #9)
nox_adb -s R3CR10T2JFA shell "content update --uri content://media/external/file --bind owner_package_name:s:com.prpr.musedash.mod --where \"_data='/storage/emulated/0/MuseDash/config.txt'\""
```
- 실기기 테스트 내용: `SongProviderDeviceTest`(list/file/record_resets 규약, `..` 탈출·쓰기 거부, 공용 hwa에 `__assistant_device_test__` 폴더만 만들고 지움, 예약 목록은 백업 후 복원), `ConfigDeviceTest`(실제 config.txt 토글 저장 뒤 MediaStore 소유자 유지 확인, 원래 바이트로 덮어써 복원), `MainActivityDeviceTest`(WebView·브리지·탭·확인 창·뒤로 가기, v2.3.0부터 hwa.moe 탭 검색·태그·정렬·대기열을 가짜 앨범으로 — 네트워크·실제 받기 없음).
- 2026-11-12 결과: 단위 34/34, 실기기 7/7. 실기 수동 확인: 설정 탭 연동 표시, hwa.moe 받기(119MB)→내 곡 표시→삭제, 가짜 XAPK(비서 앱 자신의 APK+3MB OBB)로 OBB 배치→시스템 설치기, 앱의 [실행]으로 켠 게임의 `mod.log`에 `assistant-sync songs:5 failed:0`, `config-loaded source:/MuseDash/config.txt`.
- 2026-11-14 v2.3.0 **모두 받기 실기**: '안 받은 곡' 필터에서 [보이는 9곡 모두 받기] → 2곡씩 받고 나머지는 '대기 중' → 약 250초 만에 9곡 모두 성공(실패 0, `/MuseDash/hwa` 0.9→2.2GB, 14곡 모두 ✓ 받음). 곡당 20~65초. 이때 hwa.moe가 Content-Length를 줘서 진행률이 %로 나왔다(예전엔 안 줬다, 3절). 찾은 문구 버그 2개(받았다 지운 곡까지 '새로 받은'에 셈, 대기 곡까지 '받는 중'에 셈)는 v2.3.1에서 고쳤다(실기기 테스트로 확인. 실기에서 다시 보려면 안 받은 곡이 있어야 하는데, adb로 사용자 곡 폴더를 지우는 것은 권한 판정에서 막혀 하지 않았다). 받은 9곡은 기기에 그대로 두었다(사용자 곡).
- 2026-11-17 받기 안정성(브랜치 빌드, release 65,801 B) 결과: 단위 45/45(압축 폭탄 상한·공간 부족 판정·취소 읽기 3개 추가), lint 통과, 실기기 9/9(`MainActivityDeviceTest`에 취소 버튼 상태와 `downloadService_runsAsForegroundWhileDownloading` 추가: 서비스가 포그라운드로 뜨고, 0곡 뒤 바로 다시 시작하면 유지되고, 최종 0곡이면 내려감). release 빌드를 기기에 깔아 실행했고 logcat 오류 없음. **실제 네트워크 받기·진행 중 취소·홈 버튼 뒤 백그라운드 받기는 검증하지 못했다**: 14곡이 모두 기기에 있어 새로 받을 곡이 없고, 사용자 곡을 지우는 것은 하지 않았다. 다음에 안 받은 곡이 생기면 [받기] → 홈 → 알림 확인 → 복귀, 그리고 받는 중 [취소] → `.dl_` 폴더가 남지 않는지 볼 것.
- 2026-11-14 v2.3.0(hwa.moe 검색·받기) 결과: 단위 42/42, lint 통과(경고만, 이전과 같음), 실기기 8/8(`MainActivityDeviceTest.storeSearch_tags_queue` 추가: 가짜 앨범 3개로 따옴표·여러 낱말·초성·파일 이름·태그 검색, 태그 칩, 정렬, 대기열 넣고 빼기). 실기: release 빌드로 `under arrest` 검색 → 1곡, `neon` 검색 → ⬇ 받기 → 받는 중 1곡 → 21초 뒤 ✓ 받음 + '새로 받은 1곡…' 안내·▶ 게임 실행 → 삭제해 기기 곡 5개로 되돌림. 게임은 켜지 않았다(게임에 넘기는 것은 그대로).
- 2026-11-14 v2.2.0(게임과 같은 곡 규칙) 결과: 단위 42/42(곡 규칙 7개 추가, 옛 `SongInfo` 3개 대체), lint 통과, 실기기 7/7. 3-2절 교차 대조 250줄 차이 0. 실기: 내 곡 탭에서 기기 곡 5개가 레벨(`Lv 5`, summertime `Lv 3 · 5`)·`곡 설정: 고스트 켬 · 권장표 켬`·`🎄 크리스마스`로 표시되고 `You’re Under Arrest`는 `You're Under Arrest`로 보였다. 공용 hwa에 시험 폴더 두 개(info 없음 / 없는 `easy.bms` 지정·음악 없음·모르는 키)를 만들어 '게임에 안 보임'·주황 경고 3줄을 화면으로 확인한 뒤 지웠다. 게임은 이번에 켜지 않았다(앱은 게임에 넘기는 것을 바꾸지 않았다).
- 2026-11-13 v2.1.0(토글 2개) 결과: 단위 38/38, lint 통과, 실기기 7/7. 실기: 설정 탭에 '스킨 · 이벤트' 카드 표시 → [강제크리스마스] 켬 → 게임 재시작 시 `config-loaded ... forceChristmas:true`, `christmas-ready`, MediaStore 소유자는 계속 게임 → 다시 끔 → 게임을 앞으로 가져오자 `forceChristmas:false`로 다시 읽음. 원래 `config.txt` 끝에 `강제크리스마스=false`·`스파인스킨=true` 두 줄만 붙었다(나머지 바이트 그대로).
- 2026-11-13 v2.0.1(코드 분할만) 결과: 단위 34/34, lint 통과, 실기기 7/7. 브랜치 빌드(50,805바이트)를 실기에 깔아 실행했고 WebView 콘솔 오류가 없었다. 릴리스 첨부 파일은 머지 뒤 main에서 다시 빌드한 것이다(50,865바이트, 소스는 같고 바이트만 다름).
- PC에 Nox가 떠 있으면 `nox_adb`(서버 v36)가 계속 adb 서버를 재시작하므로, 플랫폼툴 `adb`(v41) 대신 반드시 `C:\Program Files (x86)\Nox\bin\nox_adb.exe`를 쓴다 (버전 충돌로 `device not found` 발생).

### 릴리스 절차 (v2.0.0·v2.0.1·v2.2.0에서 쓴 순서)
```powershell
# 1. 브랜치에서 versionCode/versionName 올리기 + CHANGELOG.md·README 릴리스 명령·이 문서 갱신 → 위 빌드·테스트 전부 통과
git switch -c refactor/<이름>; git commit ...; git push -u origin refactor/<이름>
gh pr create --base main --title "vX.Y.Z: ..." --body-file <파일>
gh pr merge <번호> --merge --delete-branch     # 머지 커밋으로 합친다 (v2.0.0·v2.0.1 모두)
git switch main; git pull --ff-only origin main; git fetch --prune origin
# 2. 태그는 머지 커밋에 붙인다 (브랜치 커밋에 미리 붙였으면 지우고 다시)
git tag -a vX.Y.Z -m "vX.Y.Z" <머지 커밋>
git push origin vX.Y.Z
git push local main vX.Y.Z                     # 원격 local = H:\local-repos\muse dash app support tool.git (로컬 미러)
# 3. main에서 release를 다시 빌드해 버전 이름으로 첨부
.\gradlew.bat assembleRelease
Copy-Item app\build\outputs\apk\release\app-release.apk MuseDash_Mod_Assistant-vX.Y.Z.apk
gh release create vX.Y.Z MuseDash_Mod_Assistant-vX.Y.Z.apk --title "vX.Y.Z — <한 줄 요약>" --notes-file <BOM 없는 UTF-8 파일> --verify-tag
Remove-Item MuseDash_Mod_Assistant-vX.Y.Z.apk  # *.apk는 .gitignore에 있지만 루트에 남기지 않는다
```
- 이 저장소에는 CI가 없다. PR에 검사가 안 뜨는 게 정상이고, 위 로컬 빌드·실기기 테스트가 검증의 전부다.

---
