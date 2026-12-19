# K7 Premier 포팅: 이름과 설명을 바꾸는 곳

이 앱은 [L3V3L-Z3R0](https://github.com/L3V3L-Z3R0)의
[N Performance Dash](https://github.com/L3V3L-Z3R0/N-Performance-Dash)를 바탕으로 합니다.
원작은 2020 더 뉴 그랜저 IGPE 3.0 LPI용이고, 이 포팅판은 K7 프리미어(YG) 3.0 GDI,
8단 자동, 한국형 Gen5W V039에 맞췄습니다. 이름이나 설명을 바꿀 때도 원작자 표기는 남겨 두세요.

## 어디에 무엇이 있나

| 보이는 곳 | 파일 | 고칠 줄 | 바꿔도 되나 |
|---|---|---|---|
| NEMESIS 패키지 스토어의 이름·설명·버전 | `packaging/nemesis/ko.data`, `packaging/nemesis/en.data` | `name=`, `short-desc=`, `detailed-desc=`, `package-version=` | 자유롭게 바꿔도 됨 |
| 런처(앱 목록)에 보이는 앱 이름 | `app/AndroidManifest.xml` | `android:label="N 퍼포먼스 대시"` | 바꿔도 됨. 영어판 이름은 `english/strings.json`에 번역을 같이 넣어야 함 |
| 앱 버전 (설정 화면 등) | `app/AndroidManifest.xml` | `android:versionCode`, `android:versionName` | 다시 빌드할 때마다 `versionCode`를 1씩 올려야 덮어쓰기 설치가 됨 |
| 화면 상단 차종명 | `app/assets/theme-backgrounds/*.png` 등 테마 이미지 20장 | 글자가 이미지 안에 그려져 있음 | 이미지를 다시 그려야 해서 직접 고치기는 어려움 |
| 저장소 소개 | `README.md` | 맨 위 소개, `## 설치`의 사양 표, `## English` 아래 같은 부분 | 자유롭게 바꿔도 됨 |
| 빌드 설명 | `docs/build.md` | 5번째 줄, 33번째 줄의 차량 설명 | 자유롭게 바꿔도 됨 |

## 이름 정리 (1.0.36-yg.3부터)

| 항목 | 원작 | 이 포팅판 |
|---|---|---|
| 안드로이드 패키지 | `com.grandeur5w.performance` | `com.k7pe.performance` |
| 자바 폴더 | `app/src/com/grandeur5w/` | `app/src/com/k7pe/` |
| 화면 스크립트 연결 이름 | `window.GrandeurLive` | `window.K7PELive` |
| NEMESIS 패키지 ID | `n.performance.dash` | `k7pe.performance.dash` |

패키지 이름이 달라서 원작 앱이나 이전 테스트판(yg.1, yg.2)과는 **별개의 앱**으로 설치됩니다.
둘 다 깔려 있으면 같은 차량 데이터를 동시에 읽으므로, 새 판을 설치하기 전에 NEMESIS에서 이전 패키지를 Uninstall하세요.
테마, 브레이크 기준값 같은 설정은 새 앱에서 다시 정해야 합니다.

## 바꾸지 말아야 할 것

| 항목 | 위치 | 이유 |
|---|---|---|
| `com.grandeur5w.activesound` | `app/AndroidManifest.xml`, `ActiveSoundLink.java` | 원작자의 N 액티브 사운드 앱 이름. 이 포팅판에서는 쓰지 않지만 다른 앱을 가리키는 이름이라 그대로 둠 |
| `com.grandeur5w.modecontrol` | `ModeScreenService.java` | 원작자의 모드 버튼 연동 앱 이름. 원작자 서명으로만 연결되므로 테스트 키 빌드에서는 원래부터 동작하지 않음 |
| `IGPE21`, `YGPE` 같은 프로필 이름 | `Profile.java` 등 | 헤드유닛 펌웨어를 구분하는 값이라 바꾸면 차량 확인이 깨짐 |

## NEMESIS 패키지 다시 만들기

서명된 APK가 있으면 아래 명령으로 USB 패키지를 만듭니다.

```bash
python3 packaging/make_nemesis.py build/N-Performance-Dash-yg-ko.apk ko build/N-Performance-Dash-USB-K7-KO.zip
```

`.data` 파일만 고쳤으면 APK는 다시 빌드할 필요가 없습니다. 같은 APK로 패키지만 다시 만들면 됩니다.
그래도 `package-version=`은 올려야 NEMESIS가 새 버전으로 인식합니다. 만든 zip은 압축을 풀어서 USB 루트에 넣어야 합니다.
