# Editorial Mono Design

[English](README.md) · **한국어**

편집형 모노크롬 웹 디자인 지침이다. Claude Code 스킬로 묶었지만 내용은 Markdown과 CSS뿐이라 다른 코딩 에이전트나 사람도 그대로 따를 수 있다. 스킬 본문은 영어 한 벌만 둔다. 한국어 화면을 만들 때도 Claude는 영어 지침을 그대로 따르고, 이 문서는 사람을 위한 한국어 안내다.

화면은 신문·연구 색인 지면처럼 읽힌다. 계층은 상자·그림자·색이 아니라 선·여백·명도·굵기로 만든다. 모서리는 직각이고, 강조는 반전이며, 브랜드 색 하나는 좁은 표시에만 쓴다.

- **맞는 곳**: 뉴스·리서치·데이터 색인, 문서·지식 도구, 관리 콘솔
- **맞지 않는 곳**: 감성 연출 중심의 마케팅 랜딩, 게임 화면

## 예시

<table>
  <tr>
    <td width="40%"><a href="example/screenshots/desktop-light.png"><img src="example/screenshots/desktop-light.png" alt="예시 카탈로그 화면, 데스크톱, 라이트 테마"></a></td>
    <td width="40%"><a href="example/screenshots/desktop-dark.png"><img src="example/screenshots/desktop-dark.png" alt="예시 카탈로그 화면, 데스크톱, 다크 테마"></a></td>
    <td width="20%"><a href="example/screenshots/mobile-light.png"><img src="example/screenshots/mobile-light-top.png" alt="예시 카탈로그 화면, 모바일, 라이트 테마, 첫 화면"></a></td>
  </tr>
  <tr>
    <td align="center">데스크톱 · 라이트</td>
    <td align="center">데스크톱 · 다크</td>
    <td align="center">모바일 · 라이트(첫 화면, 누르면 전체)</td>
  </tr>
</table>

[`example/`](example/)는 이 스킬만으로 만든 가상의 공개 데이터 카탈로그다. 페이지 머리, 밑줄 탭, 칩, 강조 항목, 목록, 순번 목록, 높이를 제한한 옆 단 목록, 표, 상태 점, 빈 상태, 테마 전환을 한 화면에 담았다. CSS를 미리 빌드해 두었으니 설치 없이 `example/index.html`을 브라우저로 열면 된다. 주소 뒤에 `?theme=dark`를 붙이면 다크 테마로 열린다.

`tokens.css`는 고치지 않고 가져오고, [`example/app.css`](example/app.css)에서 커스텀 값(청록 브랜드 색, Geist 글꼴)만 바꿨다. [`example/project.md`](example/project.md)는 이 화면에 맞춰 커스텀 영역 템플릿을 채운 것이다. 고친 뒤 CSS를 다시 빌드하려면 `cd example && npm install && npm run build`.

## 구성

스킬은 [`skills/editorial-mono-design/`](skills/editorial-mono-design/)에 있고, `.claude-plugin/` 덕분에 레포 자체를 Claude Code 플러그인으로 설치할 수 있다. 스킬 폴더는 세 파일이다.

| 파일 | 내용 | 고치나? |
|---|---|---|
| `SKILL.md` | 어느 웹에나 쓰는 규칙: 컨셉, 색·글자·간격, 페이지 구조, 목록·컨트롤, 데이터가 늘어도 커지지 않게, 문구, 금지 사항, 스크린샷 확인 | 아니오 |
| `tokens.css` | Tailwind v4 라이트·다크 시작 토큰. 브랜드 색은 맨 위 **커스텀 블록**에 있다 | 커스텀 블록만 |
| `project.md` | **커스텀 영역**: 프로젝트가 채우는 템플릿 — 토큰·부품 위치, 기본 테마, 브랜드 색 쓰는 곳, 예외 화면, 규칙 조정, 확인 환경. 플러그인 설치는 `.claude/editorial-mono-design.md`로 복사해 쓴다 | 예 |

`project.md`와 `SKILL.md`가 다르면 `project.md`가 이긴다. 그래서 프로젝트 결정 때문에 공통 규칙을 고칠 일이 없고, `SKILL.md`의 새 버전을 충돌 없이 받아올 수 있다.

## 설치

### Claude Code 플러그인(권장)

```bash
claude plugin marketplace add hyeongmin90/editorial-mono-design
claude plugin install editorial-mono-design@editorial-mono-design
```

Claude Code 세션 안에서는 `/plugin marketplace add hyeongmin90/editorial-mono-design`, `/plugin install editorial-mono-design@editorial-mono-design`으로 같은 일을 한다. 설치 명령에 `--scope project`를 붙이면 리포의 `.claude/settings.json`에 기록돼 프로젝트 참여자 모두가 같은 스킬을 쓴다.

플러그인 파일은 업데이트 때마다 바뀌므로, 프로젝트 적용 문서는 리포의 `.claude/editorial-mono-design.md`에 둔다. 템플릿에서 한 번 만든다. 임시 파일로 받은 뒤 끝까지 받았을 때만 이름을 바꾸므로, 내려받기가 끊기거나 실패해도 아무것도 남지 않고 종료 코드가 0이 아니다. 이미 있는 문서는, 내려받는 사이에 생긴 것이라도 덮어쓰지 않는다.

```bash
doc=.claude/editorial-mono-design.md
if [ -e "$doc" ]; then
  echo "$doc 이(가) 이미 있어 아무것도 바꾸지 않았다" >&2; false
else
  mkdir -p .claude && tmp=$(mktemp "$doc.XXXXXX") &&
  curl -fsSL -o "$tmp" https://raw.githubusercontent.com/hyeongmin90/editorial-mono-design/main/skills/editorial-mono-design/project.md &&
  chmod 644 "$tmp" && ln "$tmp" "$doc"
  rc=$?
  rm -f "$tmp"
  if [ "$rc" -eq 0 ]; then echo "만듦: $doc"; else echo "만들지 않았다(내려받기 실패 또는 그사이 $doc 생김), 아무것도 바꾸지 않았다" >&2; false; fi
fi
```

나중에 갱신할 때:

```bash
claude plugin marketplace update editorial-mono-design
claude plugin update editorial-mono-design@editorial-mono-design
```

### 폴더 복사

플러그인을 쓰지 않으면 스킬 폴더를 스킬 디렉터리에 풀어 넣는다. 이때는 폴더 안의 `project.md`가 적용 문서다.

```bash
skills=.claude/skills   # 모든 프로젝트에서 쓰려면 ~/.claude/skills
dest="$skills/editorial-mono-design"
if [ -e "$dest" ]; then
  echo "$dest 이(가) 이미 있어 아무것도 바꾸지 않았다" >&2; false
else
  tmp=$(mktemp -d) &&
  curl -fsSL https://github.com/hyeongmin90/editorial-mono-design/archive/refs/heads/main.tar.gz |
    tar -xz -C "$tmp" --strip-components=2 editorial-mono-design-main/skills/editorial-mono-design &&
  mkdir -p "$skills" && mv "$tmp/editorial-mono-design" "$dest"
  rc=$?
  rm -rf "$tmp"
  if [ "$rc" -eq 0 ]; then echo "설치함: $dest"; else echo "설치 실패, 아무것도 바꾸지 않았다" >&2; false; fi
fi
```

파일은 새로 만든 임시 폴더에 먼저 풀고, 내려받기가 성공했을 때만 제자리로 옮긴다. 실패하면 아무것도 남지 않고 종료 코드가 0이 아니니, 그대로 다시 실행하면 된다. `editorial-mono-design`이 이미 있으면 아무것도 바꾸지 않고, 채워 둔 `project.md`도 그대로 남는다. 갱신할 때는 `SKILL.md`와 `tokens.css`의 기본 부분만 새 버전으로 바꾼다.

어느 방식이든 Claude는 프론트엔드 UI·스타일·레이아웃 작업에서 이 스킬을 불러온다.

### 다른 에이전트·사람

폴더를 리포 아무 곳에 두고 `AGENTS.md`(또는 기여 안내)에서 가리킨다. 예:

> UI 작업은 `docs/design/SKILL.md`를 따르고, 프로젝트별 내용은 `docs/design/project.md`를 본다.

## 커스터마이즈

1. **적용 문서를 채운다.** 플러그인 설치면 `.claude/editorial-mono-design.md`, 폴더 복사면 폴더 안의 `project.md`다. `<...>`를 바꾸고 해당 없는 줄은 지운다. 규칙과 다르게 할 것은 `SKILL.md`를 고치지 말고 "규칙 조정" 절에 적는다.
2. **토큰을 가져온다.** 전역 CSS의 `@import "tailwindcss";` 다음에 `tokens.css`를 붙이고(Claude에게 맡겨도 된다) `--font-body`·`--font-code`를 글꼴에 연결한다.
3. **브랜드 색을 정한다.** 붙여 넣은 토큰 맨 위 커스텀 블록에서 라이트·다크 값을 바꾼다.
4. **`tailwind-merge`를 쓰면** `2xs`·`caption`·`ui`를 글자 크기로 등록한다(`SKILL.md` 10장). 안 하면 색 클래스와 병합될 때 `text-2xs`가 지워진다.

업데이트는 적용 문서와 내 CSS의 브랜드 블록을 건드리지 않는다.

## 라이선스

[MIT](LICENSE)
