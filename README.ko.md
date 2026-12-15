# R Chromium -- x86_64

[English](README.md) | [日本語](README.ja.md) | **한국어**

> **이전했습니다.** x86_64 빌드는 이제
> [rainygirl/renkuos-rchromium-arm64](https://github.com/rainygirl/renkuos-rchromium-arm64)에서
> 나옵니다. 64비트 포트 두 개를 하나의 소스로 빌드합니다. 빌드 방법은
> [docs/X86_64.md](https://github.com/rainygirl/renkuos-rchromium-arm64/blob/main/docs/X86_64.md)를
> 보십시오. 이 저장소는 더 이상 갱신하지 않습니다. 설치 방법은 같습니다:
> `https://pkgman.rainygirl.com/x86_64` 저장소에서 `pkgman install rchromium`.

Haiku x86_64에서 네이티브로 동작하는 Chromium 154입니다. 뒤로/앞으로/새로고침,
주소 입력란, 북마크로 이루어진 BeAPI 툴바가 붙어 있습니다. Noto Sans CJK, Noto
Sans Arabic, Noto Color Emoji를 내장해 한국어, 일본어, 중국어, 아랍어 페이지와 컬러
이모지가 추가 폰트 없이 표시됩니다. 순정 Haiku
x86_64에서 동작하며, [arm64 빌드](https://github.com/rainygirl/renkuos-rchromium-arm64)와
달리 커널이나 런타임 로더 패치가 필요 없습니다. 2008년 MacBook(Core 2 Duo,
AVX 없음), hrev60072에서 테스트했습니다.

![Haiku x86_64에서 news.naver.com을 렌더링하는 R Chromium](docs/images/screenshot-naver.png)

## pkgman으로 설치

R Chromium은 `pkgman.rainygirl.com` 패키지 저장소에 올라가 있습니다. 기기에서
Terminal을 열고 입력합니다:

```sh
pkgman add-repo https://pkgman.rainygirl.com/x86_64
pkgman install rchromium
```

재부팅은 필요 없습니다. 패키지는 약 140 MB이니 `/boot`에 그만큼 여유 공간을
두세요. `/boot/system/apps/RChromium/`에 설치되고, **Deskbar -> Applications**에
**R Chromium**이 추가되며, `rchromium` 명령이 생깁니다.

pkgman이 기존 저장소 항목을 덮어쓸지 물으면 yes로 답하면 됩니다:
`yes | pkgman add-repo https://pkgman.rainygirl.com/x86_64`.

## 설치 스크립트로 설치

`install.sh`는 위 명령과 같은 일을 합니다. 저장소가 등록되어 있지 않으면 등록하고
`rchromium`을 설치합니다. 체크아웃한 디렉터리에서:

```sh
sh install.sh
```

체크아웃 없이:

```sh
curl -fsSL https://raw.githubusercontent.com/rainygirl/renkuos-rchromium-x86_64/main/install.sh | sh
```

이미 받아 둔 패키지 파일을 설치하려면 `sh install.sh --hpkg rchromium-*.hpkg`.

## 실행

**Deskbar -> Applications**에서 **R Chromium**을 고릅니다. Terminal에서:

```sh
rchromium https://news.naver.com
```

- **뒤로 / 앞으로 / 새로고침** -- 왼쪽의 아이콘 버튼. 페이지를 불러오는 동안
  새로고침은 중지 버튼으로 바뀝니다.
- **주소 입력란** -- URL을 입력하고 Enter. `example.com`만 입력하면
  `https://example.com`을 엽니다.
- **별** -- 현재 페이지를 날짜 그룹("오늘" 등) 아래에 북마크합니다.
- **메뉴** -- 검색할 수 있는 북마크 창을 엽니다. 항목을 더블클릭하면 열립니다.

페이지는 소프트웨어로 렌더링되며, 단일 프로세스로 샌드박스 없이 동작합니다
(Haiku에는 seccomp, user namespace, zygote가 없습니다).

## 메모리 부족과 디스크 사용량

패키지 리비전 26부터 R Chromium은 여유 메모리가 줄어들면 페이지가 다시 만들 수
있는 것(캐시한 이미지, 글꼴, JavaScript 가비지)을 버리고, 심각해지면 가장 오래
쓰지 않은 창의 페이지를 내려놓습니다. 창은 남고 제목에 "(unloaded to free
memory)"가 붙으며, 그 창으로 돌아가면 페이지를 다시 불러옵니다. 캐시는 여유
공간에 따라 64 MB 또는 256 MB로 유지됩니다. 지금 바로 디스크 공간을 비우려면
R Chromium을 닫고 다음을 실행합니다.

```sh
rchromium --clean-profile
```

캐시만 지우며 쿠키, 방문 기록, 북마크, 설정은 건드리지 않습니다. 설정
(`~/config/settings/rchromium/launcher.conf`의 `memory_pressure`,
`discard_after_min`, `disk_cache_mb`)은
[arm64 저장소의 README](https://github.com/rainygirl/renkuos-rchromium-arm64/blob/main/README.ko.md)에 설명되어 있습니다.

## 제거

```sh
pkgman uninstall rchromium
```

또는 `sh install.sh --uninstall`.

## 빌드

Apple Silicon Mac의 arm64 Linux 컨테이너에서 크로스 빌드하며, V8 스냅샷
도구는 Rosetta로 실제 x86-64 바이너리로 실행합니다.

## 확장 기능

Chrome 확장(Manifest V3)은 프로필의 `Extensions` 폴더
(`~/config/settings/content_shell/Extensions`)에서 불러옵니다. 압축을 푼 확장
하나가 폴더 하나입니다. `--load-extension=<dir>`로 한 번만 불러올 수도 있습니다.
action이 있는 확장은 툴바에 버튼이 생기고, 배지와 팝업도 나옵니다. Brave Shields의
광고 차단을 테스트했고, 되는 것과 빠진 것은 [docs/EXTENSIONS.md](docs/EXTENSIONS.md)에
있습니다.

페이지는 각자의 프로세스에서 렌더링되고, 이 프로세스는 웹 콘텐츠를 다루기 전에 root
권한을 버립니다([docs/SANDBOX.md](docs/SANDBOX.md)). 그래서 공격당한 페이지가 사용자
파일을 쓸 수는 없지만, 완전한 샌드박스는 아닙니다.

## 기여자

- [idumych](https://github.com/idumych) -- 확장 기능, 렌더러 샌드박스, 멀티프로세스,
  아랍어·컬러 이모지 폰트, x86_64 Linux 호스트 빌드

## AI 활용 고지

이 프로그램은 Claude와 함께 작업해 만들었습니다.
