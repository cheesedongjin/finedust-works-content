# FineDust Works — 프로젝트 콘텐츠

finedustworks.com의 **Projects** 페이지와 홈의 **Lab** 목록은 이 폴더의 JSON을 실행 중에 불러와 그립니다.
파일을 고치고 커밋하면 사이트를 다시 배포하지 않아도 몇 분 안에 반영됩니다 (GitHub raw 캐시 약 5분).

```
site.json                      카테고리 6개와 공개할 프로젝트 순서
projects/<id>/project.json     프로젝트 하나의 모든 내용
projects/<id>/media/           그 프로젝트의 이미지·GIF·영상
```

## 프로젝트 추가하기

1. `projects/<id>/` 폴더를 만들고 `project.json`을 씁니다. `<id>`는 소문자·숫자·하이픈만 씁니다 (URL에 들어갑니다).
2. 미디어 파일은 `projects/<id>/media/`에 넣고 `"media/파일명"`처럼 상대 경로로 적습니다. 외부 URL도 됩니다.
3. `site.json`의 `projects` 배열에 `<id>`를 추가합니다. 배열 순서가 목록 순서입니다. 배열에서 빼면 비공개가 됩니다.
4. 상세 페이지 주소는 `https://finedustworks.com/projects/?id=<id>`입니다.

새로 만들 때는 `projects/fdpt/project.json`을 복사해서 시작하세요.

## 올리기 전에 미리 보기

사이트 저장소의 `content/` 폴더에 이 저장소를 클론해 두면(사이트 저장소에서는 git이 무시합니다), 로컬 서버에서 `?content=local`을 붙여 푸시 전의 내용을 볼 수 있습니다.

```
http://localhost:8417/projects/?id=fdpt&content=local
```

## project.json 필드

| 필드 | 필수 | 설명 |
|---|---|---|
| `id` | ✓ | 폴더 이름과 같게 |
| `name` | ✓ | 짧은 이름 (`FdPT`) |
| `fullName` |  | 선택 사항. 긴 이름 (`FineDust Presentation Tool`)이 없으면 필드를 생략하거나 빈 문자열(`""`)로 두세요. `name`과 같으면 화면에 표시하지 않습니다. |
| `category` | ✓ | `robotics` · `devices` · `tools` · `agents` · `software` · `games` 중 하나 |
| `status` | ✓ | `idea` · `prototype` · `in-progress` · `beta` · `live` · `paused` · `archived` |
| `version`, `updated` |  | `0.1.0`, `YYYY-MM-DD` |
| `tagline` | ✓ | 누가 무엇을 할 수 있는지 설명하는 한 줄 소개 |
| `summary` | ✓ | 두세 문장 설명 |
| `tags`, `stack` |  | 문자열 배열 |
| `cover` |  | `{ "src", "alt" }` 대표 이미지 |
| `links` |  | `[{ "label", "url", "primary"? }]` — `primary`는 하나만 |
| `github` |  | GitHub 저장소 URL. 입력한 프로젝트만 상세 페이지 상단에 GitHub 버튼 표시 |
| `overview` |  | `concept`, `motivation`, `highlights[]` |
| `features` |  | `[{ title, summary, media?, how?, useCase?, edge? }]`. 현재 사용할 수 있는 기능만 작성 |
| `architecture` |  | `intro`, `stack[]`, `diagram?`, `flow[]`, `decisions[]`, `algorithms[]` |
| `development` |  | `intro`, `timeline[]`, `challenges[]`, `abandoned[]`, `lessons[]` |
| `changelog` |  | `releases[]`, `roadmap[]` |
| `extras` |  | 추가 탭. 아래 참고 |

하위 항목은 필요한 것만 작성하고 나머지는 생략하거나 빈 배열로 둡니다. Overview는 기본 정보와 함께 표시되며, 나머지 기본 탭(Features · Architecture · Development · Changelog)은 내용이 있는 탭만 이 순서대로 표시합니다. 비어 있는 추가 탭도 숨깁니다. “준비 중”, “추후 작성”으로 빈 칸을 채우지 않습니다.

`fullName`은 `name`을 풀어 쓴 이름이 있을 때만 입력합니다. 이름과 긴 이름의 앞뒤 공백을 제외한 값이 같거나, 긴 이름이 공백뿐이면 긴 이름 줄을 숨깁니다. 예를 들어 `name`과 `fullName`에 모두 `SoundFunnel`을 넣어도 화면에는 이름이 한 번만 표시됩니다.

### 미디어 (`features[].media`)

```json
{ "type": "image", "src": "media/a.webp", "alt": "...", "caption": "..." }
{ "type": "video", "src": "media/a.mp4",  "poster": "media/a.webp", "alt": "...", "caption": "..." }
{ "type": "embed", "src": "https://www.youtube.com/embed/...", "alt": "...", "caption": "..." }
```

GIF는 `image`로 넣습니다. 짧은 동작 영상은 GIF보다 `mp4`(음소거 자동 반복 재생)가 훨씬 가볍습니다.

### 아키텍처 다이어그램 (`architecture.diagram`)

`groups`는 왼쪽부터 오른쪽으로 놓이는 열, `nodes`는 그 안의 상자입니다. `edges`는 `[from, to, "라벨"?]`입니다.

### 추가 탭 (`extras`)

추가 탭의 제목(`extras[].title`)은 기본 탭과 일관되게 영어로 작성합니다. 예: `Playground`, `Gallery`, `Downloads`, `Runtime & Limitations`. 탭 안의 소제목과 본문은 기존 한국어 글쓰기 규칙을 따릅니다.

| type | 내용 | 필드 |
|---|---|---|
| `playground` | 직접 조작하는 데모 (iframe) | `title`, `intro`, `src`, `aspect`(`"16 / 10"`), `note` |
| `gallery` | 이미지 모음, 클릭하면 크게 보기 | `title`, `items[{ src, alt, caption }]` |
| `downloads` | 파일·소스·문서 | `title`, `items[{ label, url, note }]` |
| `notes` | 자유 서술 (Deep Dive, Retrospective 등) | `title`, `sections[{ heading, body }]` |

### Runtime & Limitations 작성 기준

이 탭은 사용자가 제품을 실행하거나 사용 방식을 결정할 때 필요한 **실행 조건과 실제 제약**만 설명합니다. 필수 탭이 아니며, 해당하는 내용이 없으면 추가하지 않습니다.

- 지원 기기·운영체제, 필요한 네트워크 연결, 저장 위치와 백업, 내보내기에서 달라지는 결과, 취소·복구 범위처럼 사용자 행동에 영향을 주는 확인된 사실만 적습니다.
- 아직 개발하지 않은 기능 목록이나 향후 계획은 이 탭에 적지 않습니다. 공개할 가치가 있는 계획은 `changelog.roadmap`에서 다룹니다.
- 테스트 여부·테스트 계획·검증 체크리스트·디버그 빌드 정보·내부 작업 상태·커밋 해시·콘텐츠 갱신 기준은 적지 않습니다.
- “실기기에서 확인해야 합니다”, “완벽한 동작을 보장하지 않습니다”, “계속 개선합니다” 같은 막연한 문장이나 제품 소개와 중복되는 정보로 채우지 않습니다.
- 미구현 기능의 나열 대신 실제 사용 결과를 설명합니다. 예: “NAT 통과 미구현” 대신 “두 기기를 같은 LAN에 연결해 사용합니다.” 보안·데이터 보관 등 사용에 직접 영향을 주는 실제 제약은 숨기지 않습니다.
- 근거 없는 한계나 수치를 추측하지 않습니다. 남길 내용이 없으면 해당 항목을 삭제하고, 항목이 모두 없어지면 탭도 삭제합니다.
- 각 항목의 `heading`에는 구체적인 한국어 소제목을 쓰며 `Runtime & Limitations`를 반복하지 않습니다. 웹사이트가 항목 위에 `/01`, `/02`처럼 순번을 자동으로 표시합니다.

## 글쓰기 규칙

모든 프로젝트가 같은 목소리로 읽혀야 합니다.

- **문장은 합니다체.** 설명, 동기, 개발 과정처럼 문장으로 쓰는 칸은 모두 `~합니다`로 끝냅니다.
- **목록은 명사형.** `highlights`, 변경 기록, 사용 사례는 마침표 없이 명사로 끝냅니다. 예: `3D 모델 요소`, `저장소를 IndexedDB로 전환`
- **주어는 프로젝트.** "저는", "우리는" 대신 프로젝트나 기능을 주어로 씁니다.
- **수치는 근거가 있을 때만.** 측정 조건과 의미가 확인된 수치를 씁니다. 내부 설정값을 실제 성능으로 소개하거나, 근거 없이 “빠르다”, “대부분 성공한다”고 표현하지 않습니다.
- **과장하지 않기.** "혁신적인", "최고의", "완벽한" 같은 말은 쓰지 않습니다.
- **필요한 칸만 작성.** 기능의 `title`과 `summary`를 적고, `how`·`useCase`·`edge`는 새로운 정보를 더할 때만 작성합니다. 요약과 중복되면 합치거나 생략합니다. 모든 기능에 차별점을 억지로 붙이지 않습니다.
- **변경 기록 type**은 `added` · `changed` · `fixed` · `removed` 네 가지만 씁니다.
- **로드맵 status**는 `next` · `later` · `exploring` 세 가지만 씁니다.

### 섹션별 편집 기준

- **한 줄 소개와 요약:** 사용자가 무엇을 할 수 있는지 먼저 설명합니다. 현재 제공 범위와 장기 목표를 구분하고 기술명 목록으로 소개를 대신하지 않습니다.
- **Overview:** 컨셉은 제품의 작동 방식, 개발 동기는 해결하려는 문제를 설명합니다. Highlights는 빠르게 훑을 핵심만 남기며 기능 설명 전체를 복사하지 않습니다.
- **Features:** 현재 사용할 수 있는 기능만 소개합니다. 계획 중인 기능은 로드맵에 분리합니다. 필요한 동작과 실제 제약은 유지하되 구현 세부사항은 Architecture로 옮깁니다.
- **Architecture:** 주요 구성요소가 맡은 역할과 데이터 흐름을 설명합니다. 기술을 선택한 이유가 있을 때만 대안을 비교하며, 라이브러리 이름이나 파일 경로를 나열해 채우지 않습니다.
- **Development:** 중요한 문제·해결 접근·선택 이유와 확인된 결과를 남깁니다. 일일 작업 일지, 내부 테스트 체크리스트, 임시 메모는 제외합니다. 결과가 확인되지 않았으면 성과로 단정하지 않습니다. 변경 기록과 같은 기능 목록을 다시 나열하지 않습니다.
- **Changelog:** 사용자가 체감할 기능 추가·동작 변경·오류 수정을 중심으로 작성합니다. 커밋 메시지를 그대로 복사하지 않으며 내부 리팩터링, 사이트 소개 문구 수정, 콘텐츠 관리 작업은 제품 업데이트로 기록하지 않습니다. 원래 버전과 날짜는 유지합니다.
- **Roadmap:** 사용자에게 어떤 변화가 생기는지 구체적인 계획만 적습니다. “성능 개선”, “안정화” 같은 막연한 항목을 만들지 않으며, 확정된 계획이 없으면 생략합니다.
- **이미지와 갤러리:** 이미지는 서로 다른 기능이나 사용 장면을 보여 주고 캡션은 무엇을 확인할 수 있는지 설명합니다. 비슷한 화면이나 로고로 수를 채우지 않습니다. 다른 섹션에서 이미 충분히 보여 준 이미지뿐이라면 갤러리를 생략합니다.
- **중복 정보:** 자세한 설명은 가장 적절한 섹션에 한 번만 둡니다. 다른 섹션에서는 이해에 필요한 만큼만 짧게 언급합니다.
- **빈 항목:** 의미 있는 사실이 없으면 필드나 항목을 생략합니다. 형식을 맞추려고 기능·성과·계획을 만들어 내지 않습니다. 콘텐츠 편집만으로 제품 상태·버전·릴리스 날짜를 변경하지 않습니다.

### 텍스트 서식

문장 칸에서 아래 서식을 쓸 수 있습니다. 빈 줄(`\n\n`)은 문단을 나눕니다.

- `**굵게**`
- `` `코드` ``
- `[링크](https://...)`
