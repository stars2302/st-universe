# ST유니버스

팀 사무실 미니맵 프로젝트의 프로토타입·팀원 캐릭터·에셋 기록이에요.
`index.html`을 열면 한글 메뉴로 모든 버전을 볼 수 있어요. 파일·폴더 이름은 링크가 깨지지 않도록 영문으로 써요.

**현재 기준: v5.6.0** (달리기 감정표현) → `prototypes/v5-topdown/v5.6.0.html`

## 폴더 구조

```text
index.html                 기록 페이지 (화면은 한글)
prototypes/                프로토타입 (파일 이름 = 버전)
  v5-topdown               v5_탑다운 · 2D 탑다운 오피스
  v4-office                v4_사무실 · 실제 사무실
  v3-round                 v3_동글동물오피스 · 동글 동물 오피스
  v2-animal                v2_동물오피스 · 동물 오피스
  v1-office                v1_오피스 · 오피스
  v0-status                v0_상태판 · 상태판
characters/                팀원 캐릭터
  v3-motion/               v3.0.0 모션 보기 (viewer.html, team.json, img/)
  <팀원>/                  예전 버전 (<팀원>_<동물>_vX.Y.Z) + candidates/ 디자인 후보
  extra/                   추가 캐릭터 후보
assets/                    에셋 (catalog.html = 에셋 카탈로그)
  animals/                 캐릭터/동물
  food/                    캐릭터/음식
  accessories/             액세서리
  desk/                    데스크꾸미기
  office-cat/              사무실고양이
  office-props/            사무실소품
```

## 이름 규칙

- 소문자 영어와 하이픈(`-`)만 써요. 띄어쓰기·한글은 쓰지 않아요.
- 프로토타입: `prototypes/<버전대 폴더>/vX.Y.Z.html` + 같은 이름의 `.png`(스크린샷). 비교 시안은 `vX.Y.Z-a`.
- 팀원 캐릭터: `characters/<팀원>/<팀원>_<동물>_vX.Y.Z.html` / `.png`
- 에셋: `assets/<종류>/<이름>_vX.Y.Z.png`
- 새 버전을 올리면 `index.html` 목록과 이 README 이름표에도 추가해요.

## 버전 규칙 (MAJOR.MINOR.PATCH)

- **MAJOR**: 방향이 크게 바뀔 때. 0 상태판 · 1 오피스 미니맵 · 2 동물 오피스 · 3 동글 동물 오피스 · 4 실제 사무실 · 5 2D 탑다운
- **MINOR**: 기능이나 화면 구성이 늘어날 때
- **PATCH**: 모양 다듬기, 버그 수정처럼 작은 수정
- **-a / -b**: 같은 버전 안에서 비교하는 시안

## 프로토타입 버전

### v5 · 2D 탑다운 오피스 (`prototypes/v5-topdown/`)

| 파일 | 한글 이름 | 내용 |
| --- | --- | --- |
| `v5.6.0.html` | 달리기 감정표현 | Shift 누르면 달리기(약 1.9배 빠르게, 다리도 빨리). 왼쪽 위 '내 상태'(여유·업무 중·바쁨) 버튼으로 내 상태 바꾸기, 감정표현 5가지(신나기·놀라기·생각하기·졸기·좋아요) 버튼 또는 숫자 1~5. 서 있으면 모션 + 머리 위 아이콘, 앉아 있으면 아이콘만 3초 |
| `v5.5.3.html` | 탕비실 간격 | 탕비실 테이블 두 줄의 양옆 간격을 넓혀(왼쪽 38칸 · 오른쪽 44.5칸) 의자 8개가 모두 52px씩 떨어짐. 모두 앉아도 캐릭터끼리 안 겹침 |
| `v5.5.2.html` | 캐비닛 시계 | 왼쪽 캐비닛을 왼쪽 벽에 붙이고(1~10칸), 시계는 캐비닛과 창문 사이 가운데로 여백 넉넉히. 오른쪽 캐비닛은 가운데 벽까지 빈틈없이 늘림(마지막 칸은 1타일 외문) |
| `v5.5.1.html` | 탕비실 정리 | 탕비실·회의실 회색 이름표 삭제(문 앞 표지판만), 탕비실 테이블·의자 전체를 오른쪽으로 1칸 |
| `v5.5.0.html` | 앉기 순서 | 내 이름표를 머리 위로. 내 자리 책상 앞쪽에서도 E로 앉기(일어나면 앉기 전 자리로). 캐릭터·책상을 앞뒤(y) 순서로 그려서 다른 캐릭터 뒤로 지나가면 그 캐릭터가 앞에. 회의실 의자(4개씩)·탕비실 의자 크게. 탕비실 정수기를 맨 왼쪽으로(정수기 · 조리대 · 냉장고). 앉았을 때 책상이 하체를 조금 더 가림 |
| `v5.4.0.html` | 벽원복 의자 | 사무실 쪽은 다시 벽(탕비실·회의실 사이만 유리벽), 문 앞 매트 빼고 '탕비실 →'·'회의실 →' 표지판만. 탕비실 테이블 지그재그, 조리대 한 칸 빼고 맨 오른쪽에 긴 스탠드 정수기, 냉장고 좁게. 회의실 TV 크게. 사무실 의자는 예전 픽셀 의자(어두운 남색)로 책상 뒤에, 캐릭터는 그 의자에 앉고(엔진 의자·키보드 안 그림) 책상이 하체를 가림. 걸을 때 좌우 방향 반대로 |
| `v5.3.0.html` | 유리벽 탕비실 | 사무실↔탕비실·회의실, 탕비실↔회의실을 유리벽(허리 벽+유리)으로 구분. 입구 두 곳에 색 매트·진한 문틀·'탕비실 →'·'회의실 →' 표지판. 탕비실: 물통형 정수기 빼고 조리대 오른쪽 끝에 슬림 직수형 정수기, 둥근 테이블 4개(2x2 같은 간격), 흰 의자 8개(모두 앉기 가능). 회의실: 테이블 세로 줄임, TV는 스탠드형 |
| `v5.2.0.html` | v3캐릭터 | 팀원 12명을 노션 팀원 캐릭터 v3.0.0(새 그림 + 11가지 모션 엔진)으로 교체. 자리에서는 상태별 원활·보통·바쁨 모션(의자·키보드 포함), 걸을 때 걷기, 서 있을 때 숨쉬기. 캐릭터는 앉아 있을 때도 지나갈 때도 가구·이름표보다 위에 그림. 빈 자리는 v3 의자. v3 엔진·데이터는 팀원캐릭터/_v3/ (노션 v3.0.0 모션 HTML에서 가져옴) |
| `v5.1.0.html` | 탑다운 정리 | 나무 바닥 빼고 회색 카페트 질감(체크 없음), 라운지·프린터·화분 정리(정수기 옆·오른쪽 아래만 남김), 사무실 오른쪽 창문 2개 → 캐비닛(2칸 단위로 안 잘리게), 시계 키우고 캐비닛~창문 사이로, 모니터 뒷모습, 클릭 이동 없앰(클릭은 상태 보기), WASD·E를 한글 입력 상태에서도 되게, 좌우 방향 반대로, 내 캐릭터가 이름표 위에 보이게, 정수기·화분 못 지나가게, 탕비실 의자·회의실 위쪽 의자에 E로 앉기, 팀원 목록 접기 |
| `v5.0.0.html` | 탑다운 오피스 | 새 방향. 아이소메트릭 대신 위에서 내려다보는 2D 타일 맵. 내 캐릭터(서영)로 방향키·WASD·바닥 클릭 이동, 내 자리에서 E로 앉기. 사무실(나무 바닥 + 책상 구역 카페트, 3줄 x 4자리) · 탕비실 · 회의실 · 라운지, 창밖 구름, 벽 디지털 시계. 팀원 가까이 가면 말풍선·상태 카드, 오른쪽 팀원 목록 클릭으로 찾아가기, '나' 바꾸기 |

### v4 · 실제 사무실 (`prototypes/v4-office/`)

| 파일 | 한글 이름 | 내용 |
| --- | --- | --- |
| `v4.3.3.html` | 모니터중앙 | 모니터를 책상 가운데 쪽으로, 키보드는 캐릭터 손 바로 앞(책상 뒤 끝) |
| `v4.3.2.html` | 키보드 캐릭터쪽 | 개인 아이템 자리 원래대로(책상 앞-왼쪽), 키보드는 책상 위에서 캐릭터 가까이 |
| `v4.3.1.html` | 키보드 모니터앞 | 키보드를 모니터 화면 앞(캐릭터와 모니터 사이)으로, 모니터는 책상 앞쪽으로 밀어 키보드가 보이게 |
| `v4.3.0.html` | 새 키보드옆 | 책상 키보드를 모니터 왼쪽 옆에 나란히(같은 각도) 놓아 보이게, 하늘에 날아다니는 새 무리 추가 |
| `v4.2.1.html` | 키보드위치 | 캐릭터 무릎 키보드 빼고 손 타이핑 모션만, 책상 키보드는 모니터 쪽으로 |
| `v4.2.0.html` | 놀이방제거 구름 | 놀이방(라운지) 없앰, 구름을 크기 제각각으로 겹친 무리로 촘촘하게 |
| `v4.1.0.html` | 휴게공간분리 | 탕비실·회의실·라운지를 사무실과 벽으로 분리(문 3개, 사이는 허리 벽+유리), 옥상 테라스·실외기 없앰, 구름을 납작한 층구름으로 바꾸고 사무실과 안 겹치게 |
| `v4.0.0.html` | 실제사무실 | 실제 사무실처럼: 짙은 회색 캐비닛 벽(가운데 책 진열 칸), 회색 털 카페트, 하얀 책상·서랍, 하얀 블라인드 창, 옥상+구름 바깥, 벽으로 분리한 탕비실, 디지털 시계(현재 시각). 캐릭터는 팀원 캐릭터 최신 버전 |

### v3 · 동글 동물 오피스 (`prototypes/v3-round/`)

| 파일 | 한글 이름 | 내용 |
| --- | --- | --- |
| `v3.1.1-a.html` | 책상타이핑 데모 | 시안: 책상 한 자리에 토끼·판다 v1.2.1 타이핑 적용 (캐릭터·상태·키보드 바꿔 보기) |
| `v3.1.0.html` | 책상 중앙정렬 | 책상 재배치: 와이드 모니터 1대(30°), 캐릭터·키보드·모니터 가운데 정렬 |
| `v3.0.0.html` | 동글동물 | 시안 D 확정. 동글 동물 오피스를 기준 버전으로 |

### v2 · 동물 오피스 (`prototypes/v2-animal/`)

| 파일 | 한글 이름 | 내용 |
| --- | --- | --- |
| `v2.1.1-c.html` | 옷입은동물 | 시안 C: 2.5등신 옷 입은 동물 |
| `v2.1.1-b.html` | 동물모자 | 시안 B: 2등신, 동물 후드 쓴 꼬마 |
| `v2.1.1-a.html` | 음식친구 | 시안 A: 굵은 외곽선 음식 친구 |
| `v2.0.0-b.html` | 동물 시안B | 비교 시안: 1.1.0 동물 캐릭터 + 듀얼 모니터 |
| `v2.0.0.html` | 동물 | 사람 → 옷 입은 동물, 뒷모습 없이 모두 화면 쪽 (채택) |

### v1 · 오피스 (`prototypes/v1-office/`)

| 파일 | 한글 이름 | 내용 |
| --- | --- | --- |
| `v1.2.0.html` | 고퀄 | 레퍼런스 스타일로 새로 그림. 긴 책상 + 듀얼 모니터, 의자에 앉은 사람 |
| `v1.1.0.html` | 전체화면 확대 | 전체 화면 맵 + 확대·축소·드래그, 2배 해상도 디테일 |
| `v1.0.0.html` | 오피스 | 새 방향. 팀 전체가 한 사무실에 있는 아이소메트릭 도트 미니맵 |

### v0 · 상태판 (`prototypes/v0-status/`)

| 파일 | 한글 이름 | 내용 |
| --- | --- | --- |
| `v0.4.0.html` | 탭 할당량 랭킹 | 탭(상태/할당량/랭킹), 할당량 달리기, 시상대, 배분 추천, 오늘의 한마디 |
| `v0.3.0.html` | 책상 창문 | 창밖 하늘, 말풍선 문구 설정, "상태: n시간 전 수정" |
| `v0.2.0.html` | 책상 타이핑 | 책상에서 타이핑하는 손 속도로 상태 표현, 휴일 상태 추가 |
| `v0.1.0.html` | 달리기 | 첫 프로토타입. 잔디 위를 걷고 뛰는 속도로 상태 표현 (원활/중간/바쁨) |

## 팀원 이름 (영문 폴더)

| 폴더 | 이름 | 동물 (v3.0.0) |
| --- | --- | --- |
| `characters/gwangsik/` | 광식 (팀장) | 캥거루 |
| `characters/noeul/` | 노을 | 가젤 |
| `characters/seoyoung/` | 서영 | 나무늘보 |
| `characters/woong/` | 웅 | 비버 |
| `characters/solgil/` | 솔길 | 꽃사슴 |
| `characters/yumin/` | 유민 | 여우 |
| `characters/gwonsu/` | 권수 | 거북이 |
| `characters/soyeon/` | 소연 | 오리 |
| `characters/siyeon/` | 시연 | 기니피그 |
| `characters/hwajin/` | 화진 | 고양이 |
| `characters/mijin/` | 미진 | 까치 |
| `characters/hyerim/` | 혜림 | 코카 스패니얼 |

## 영문 단어 (동물·에셋)

| 한글 | 영문 |
| --- | --- |
| 캥거루 | `kangaroo` |
| 가젤 | `gazelle` |
| 나무늘보 | `sloth` |
| 비버 | `beaver` |
| 사슴 | `deer` |
| 여우 | `fox` |
| 거북이 | `turtle` |
| 오리 | `duck` |
| 병아리 | `chick` |
| 기니피그 | `guineapig` |
| 페럿 | `ferret` |
| 고양이 | `cat` |
| 까치 | `magpie` |
| 코카스패니얼 | `spaniel` |
| 너구리 | `raccoon` |
| 수달 | `otter` |
| 강아지 | `dog` |
| 곰 | `bear` |
| 닭 | `hen` |
| 코알라 | `koala` |
| 토끼 | `rabbit` |
| 판다 | `panda` |
| 햄스터 | `hamster` |
| 검은강아지 | `black-dog` |
| 누렁이 | `yellow-dog` |
| 초코강아지 | `choco-dog` |
| 검은고양이 | `black-cat` |
| 날카로운고양이 | `sharp-cat` |
| 치즈고양이 | `cheese-cat` |
| 흰고양이 | `white-cat` |
| 갈색곰 | `brown-bear` |
| 반달곰 | `moon-bear` |
| 북극곰 | `polar-bear` |
| 갈색닭 | `brown-hen` |
| 흰닭 | `white-hen` |
| 노랑병아리 | `yellow-chick` |
| 졸린병아리 | `sleepy-chick` |
| 날카로운여우 | `sharp-fox` |
| 북극여우 | `arctic-fox` |
| 붉은여우 | `red-fox` |
| 졸린코알라 | `sleepy-koala` |
| 회색코알라 | `gray-koala` |
| 갈색토끼 | `brown-rabbit` |
| 검은토끼 | `black-rabbit` |
| 흰토끼 | `white-rabbit` |
| 기본판다 | `basic-panda` |
| 졸린판다 | `sleepy-panda` |
| 골든햄스터 | `golden-hamster` |
| 흰햄스터 | `white-hamster` |
| 달걀 | `egg` |
| 당근 | `carrot` |
| 도넛 | `donut` |
| 레몬 | `lemon` |
| 마시멜로 | `marshmallow` |
| 버섯 | `mushroom` |
| 베이컨 | `bacon` |
| 사탕 | `candy` |
| 셀러리 | `celery` |
| 양파 | `onion` |
| 우유 | `milk` |
| 토스트 | `toast` |
| 넥타이 | `tie` |
| 리본 | `ribbon` |
| 모자 | `hat` |
| 목도리 | `scarf` |
| 비니 | `beanie` |
| 안경 네모뿔테 | `glasses-square` |
| 안경 동글금테 | `glasses-round-gold` |
| 안경 큰컬러테 | `glasses-big-color` |
| 헤드폰 | `headphones` |
| 과자 | `snack` |
| 선인장 | `cactus` |
| 스탠드 | `lamp` |
| 액자 | `frame` |
| 의자 | `chair` |
| 책 | `book` |
| 책상세트 | `desk-set` |
| 텀블러 | `tumbler` |
| 피규어 | `figure` |
| 화분 | `plant` |
| 걷기1 | `walk-1` |
| 걷기2 | `walk-2` |
| 고양이 걷기시트 | `walk-sheet` |
| 가로등 | `streetlight` |
| 나무 | `tree` |
| 덤불 | `bush` |
| 자동차 | `car` |
| 작은화분 | `plant-small` |
| 큰화분 | `plant-big` |

## 전체 파일 이름표 (원본 → 저장소)

<details><summary>펼쳐 보기</summary>

| 저장소 경로 | 원본 (Finder: 프로토타입/) |
| --- | --- |
| `assets/accessories/beanie_v1.0.0.png` | 에셋/액세서리/비니_v1.0.0.png |
| `assets/accessories/glasses-big-color_v1.0.0.png` | 에셋/액세서리/안경_큰컬러테_v1.0.0.png |
| `assets/accessories/glasses-round-gold_v1.0.0.png` | 에셋/액세서리/안경_동글금테_v1.0.0.png |
| `assets/accessories/glasses-square_v1.0.0.png` | 에셋/액세서리/안경_네모뿔테_v1.0.0.png |
| `assets/accessories/hat_v1.0.0.png` | 에셋/액세서리/모자_v1.0.0.png |
| `assets/accessories/headphones_v1.0.0.png` | 에셋/액세서리/헤드폰_v1.0.0.png |
| `assets/accessories/ribbon_v1.0.0.png` | 에셋/액세서리/리본_v1.0.0.png |
| `assets/accessories/scarf_v1.0.0.png` | 에셋/액세서리/목도리_v1.0.0.png |
| `assets/accessories/tie_v1.0.0.png` | 에셋/액세서리/넥타이_v1.0.0.png |
| `assets/animals/bear/bear_v1.0.0.png` | 에셋/캐릭터/동물/곰/곰_v1.0.0.png |
| `assets/animals/bear/bear_v1.1.0.png` | 에셋/캐릭터/동물/곰/곰_v1.1.0.png |
| `assets/animals/bear/brown-bear_v1.0.0.html` | 에셋/캐릭터/동물/곰/갈색곰_v1.0.0.html |
| `assets/animals/bear/moon-bear_v1.0.0.html` | 에셋/캐릭터/동물/곰/반달곰_v1.0.0.html |
| `assets/animals/bear/polar-bear_v1.0.0.html` | 에셋/캐릭터/동물/곰/북극곰_v1.0.0.html |
| `assets/animals/cat/black-cat_v1.0.0.html` | 에셋/캐릭터/동물/고양이/검은고양이_v1.0.0.html |
| `assets/animals/cat/cat_v1.0.0.png` | 에셋/캐릭터/동물/고양이/고양이_v1.0.0.png |
| `assets/animals/cat/cat_v1.1.0.png` | 에셋/캐릭터/동물/고양이/고양이_v1.1.0.png |
| `assets/animals/cat/cheese-cat_v1.0.0.html` | 에셋/캐릭터/동물/고양이/치즈고양이_v1.0.0.html |
| `assets/animals/cat/sharp-cat_v1.0.0.html` | 에셋/캐릭터/동물/고양이/날카로운고양이_v1.0.0.html |
| `assets/animals/cat/white-cat_v1.0.0.html` | 에셋/캐릭터/동물/고양이/흰고양이_v1.0.0.html |
| `assets/animals/chick/chick_v1.0.0.png` | 에셋/캐릭터/동물/병아리/병아리_v1.0.0.png |
| `assets/animals/chick/chick_v1.1.0.png` | 에셋/캐릭터/동물/병아리/병아리_v1.1.0.png |
| `assets/animals/chick/sleepy-chick_v1.0.0.html` | 에셋/캐릭터/동물/병아리/졸린병아리_v1.0.0.html |
| `assets/animals/chick/yellow-chick_v1.0.0.html` | 에셋/캐릭터/동물/병아리/노랑병아리_v1.0.0.html |
| `assets/animals/dog/black-dog_v1.0.0.html` | 에셋/캐릭터/동물/강아지/검은강아지_v1.0.0.html |
| `assets/animals/dog/choco-dog_v1.0.0.html` | 에셋/캐릭터/동물/강아지/초코강아지_v1.0.0.html |
| `assets/animals/dog/dog_v1.0.0.png` | 에셋/캐릭터/동물/강아지/강아지_v1.0.0.png |
| `assets/animals/dog/dog_v1.1.0.png` | 에셋/캐릭터/동물/강아지/강아지_v1.1.0.png |
| `assets/animals/dog/yellow-dog_v1.0.0.html` | 에셋/캐릭터/동물/강아지/누렁이_v1.0.0.html |
| `assets/animals/fox/arctic-fox_v1.0.0.html` | 에셋/캐릭터/동물/여우/북극여우_v1.0.0.html |
| `assets/animals/fox/fox_v1.0.0.png` | 에셋/캐릭터/동물/여우/여우_v1.0.0.png |
| `assets/animals/fox/fox_v1.1.0.png` | 에셋/캐릭터/동물/여우/여우_v1.1.0.png |
| `assets/animals/fox/red-fox_v1.0.0.html` | 에셋/캐릭터/동물/여우/붉은여우_v1.0.0.html |
| `assets/animals/fox/sharp-fox_v1.0.0.html` | 에셋/캐릭터/동물/여우/날카로운여우_v1.0.0.html |
| `assets/animals/hamster/golden-hamster_v1.0.0.html` | 에셋/캐릭터/동물/햄스터/골든햄스터_v1.0.0.html |
| `assets/animals/hamster/hamster_v1.0.0.png` | 에셋/캐릭터/동물/햄스터/햄스터_v1.0.0.png |
| `assets/animals/hamster/hamster_v1.1.0.png` | 에셋/캐릭터/동물/햄스터/햄스터_v1.1.0.png |
| `assets/animals/hamster/white-hamster_v1.0.0.html` | 에셋/캐릭터/동물/햄스터/흰햄스터_v1.0.0.html |
| `assets/animals/hen/brown-hen_v1.0.0.html` | 에셋/캐릭터/동물/닭/갈색닭_v1.0.0.html |
| `assets/animals/hen/hen_v1.0.0.png` | 에셋/캐릭터/동물/닭/닭_v1.0.0.png |
| `assets/animals/hen/hen_v1.1.0.png` | 에셋/캐릭터/동물/닭/닭_v1.1.0.png |
| `assets/animals/hen/white-hen_v1.0.0.html` | 에셋/캐릭터/동물/닭/흰닭_v1.0.0.html |
| `assets/animals/koala/gray-koala_v1.0.0.html` | 에셋/캐릭터/동물/코알라/회색코알라_v1.0.0.html |
| `assets/animals/koala/koala_v1.0.0.png` | 에셋/캐릭터/동물/코알라/코알라_v1.0.0.png |
| `assets/animals/koala/koala_v1.1.0.png` | 에셋/캐릭터/동물/코알라/코알라_v1.1.0.png |
| `assets/animals/koala/sleepy-koala_v1.0.0.html` | 에셋/캐릭터/동물/코알라/졸린코알라_v1.0.0.html |
| `assets/animals/panda/basic-panda_v1.0.0.html` | 에셋/캐릭터/동물/판다/기본판다_v1.0.0.html |
| `assets/animals/panda/panda_v1.0.0.png` | 에셋/캐릭터/동물/판다/판다_v1.0.0.png |
| `assets/animals/panda/panda_v1.1.0.png` | 에셋/캐릭터/동물/판다/판다_v1.1.0.png |
| `assets/animals/panda/sleepy-panda_v1.0.0.html` | 에셋/캐릭터/동물/판다/졸린판다_v1.0.0.html |
| `assets/animals/rabbit/black-rabbit_v1.0.0.html` | 에셋/캐릭터/동물/토끼/검은토끼_v1.0.0.html |
| `assets/animals/rabbit/brown-rabbit_v1.0.0.html` | 에셋/캐릭터/동물/토끼/갈색토끼_v1.0.0.html |
| `assets/animals/rabbit/rabbit_v1.0.0.png` | 에셋/캐릭터/동물/토끼/토끼_v1.0.0.png |
| `assets/animals/rabbit/rabbit_v1.1.0.png` | 에셋/캐릭터/동물/토끼/토끼_v1.1.0.png |
| `assets/animals/rabbit/white-rabbit_v1.0.0.html` | 에셋/캐릭터/동물/토끼/흰토끼_v1.0.0.html |
| `assets/desk/book_v1.0.0.png` | 에셋/데스크꾸미기/책_v1.0.0.png |
| `assets/desk/cactus_v1.0.0.png` | 에셋/데스크꾸미기/선인장_v1.0.0.png |
| `assets/desk/chair_v1.0.0.png` | 에셋/데스크꾸미기/의자_v1.0.0.png |
| `assets/desk/desk-set_v1.1.0.png` | 에셋/데스크꾸미기/책상세트_v1.1.0.png |
| `assets/desk/figure_v1.0.0.png` | 에셋/데스크꾸미기/피규어_v1.0.0.png |
| `assets/desk/frame_v1.0.0.png` | 에셋/데스크꾸미기/액자_v1.0.0.png |
| `assets/desk/lamp_v1.0.0.png` | 에셋/데스크꾸미기/스탠드_v1.0.0.png |
| `assets/desk/plant_v1.0.0.png` | 에셋/데스크꾸미기/화분_v1.0.0.png |
| `assets/desk/snack_v1.0.0.png` | 에셋/데스크꾸미기/과자_v1.0.0.png |
| `assets/desk/tumbler_v1.0.0.png` | 에셋/데스크꾸미기/텀블러_v1.0.0.png |
| `assets/food/bacon_v1.0.0.png` | 에셋/캐릭터/음식/베이컨_v1.0.0.png |
| `assets/food/bacon_v1.1.0.png` | 에셋/캐릭터/음식/베이컨_v1.1.0.png |
| `assets/food/candy_v1.0.0.png` | 에셋/캐릭터/음식/사탕_v1.0.0.png |
| `assets/food/candy_v1.1.0.png` | 에셋/캐릭터/음식/사탕_v1.1.0.png |
| `assets/food/carrot_v1.0.0.png` | 에셋/캐릭터/음식/당근_v1.0.0.png |
| `assets/food/carrot_v1.1.0.png` | 에셋/캐릭터/음식/당근_v1.1.0.png |
| `assets/food/celery_v1.0.0.png` | 에셋/캐릭터/음식/셀러리_v1.0.0.png |
| `assets/food/celery_v1.1.0.png` | 에셋/캐릭터/음식/셀러리_v1.1.0.png |
| `assets/food/donut_v1.0.0.png` | 에셋/캐릭터/음식/도넛_v1.0.0.png |
| `assets/food/donut_v1.1.0.png` | 에셋/캐릭터/음식/도넛_v1.1.0.png |
| `assets/food/egg_v1.0.0.png` | 에셋/캐릭터/음식/달걀_v1.0.0.png |
| `assets/food/egg_v1.1.0.png` | 에셋/캐릭터/음식/달걀_v1.1.0.png |
| `assets/food/lemon_v1.0.0.png` | 에셋/캐릭터/음식/레몬_v1.0.0.png |
| `assets/food/lemon_v1.1.0.png` | 에셋/캐릭터/음식/레몬_v1.1.0.png |
| `assets/food/marshmallow_v1.0.0.png` | 에셋/캐릭터/음식/마시멜로_v1.0.0.png |
| `assets/food/marshmallow_v1.1.0.png` | 에셋/캐릭터/음식/마시멜로_v1.1.0.png |
| `assets/food/milk_v1.0.0.png` | 에셋/캐릭터/음식/우유_v1.0.0.png |
| `assets/food/milk_v1.1.0.png` | 에셋/캐릭터/음식/우유_v1.1.0.png |
| `assets/food/mushroom_v1.0.0.png` | 에셋/캐릭터/음식/버섯_v1.0.0.png |
| `assets/food/mushroom_v1.1.0.png` | 에셋/캐릭터/음식/버섯_v1.1.0.png |
| `assets/food/onion_v1.0.0.png` | 에셋/캐릭터/음식/양파_v1.0.0.png |
| `assets/food/onion_v1.1.0.png` | 에셋/캐릭터/음식/양파_v1.1.0.png |
| `assets/food/toast_v1.0.0.png` | 에셋/캐릭터/음식/토스트_v1.0.0.png |
| `assets/food/toast_v1.1.0.png` | 에셋/캐릭터/음식/토스트_v1.1.0.png |
| `assets/office-cat/walk-1_v1.0.0.png` | 에셋/사무실고양이/걷기1_v1.0.0.png |
| `assets/office-cat/walk-2_v1.0.0.png` | 에셋/사무실고양이/걷기2_v1.0.0.png |
| `assets/office-cat/walk-sheet_v1.1.0.png` | 에셋/사무실고양이/고양이_걷기시트_v1.1.0.png |
| `assets/office-props/bush_v1.0.0.png` | 에셋/사무실소품/덤불_v1.0.0.png |
| `assets/office-props/car_v1.0.0.png` | 에셋/사무실소품/자동차_v1.0.0.png |
| `assets/office-props/plant-big_v1.0.0.png` | 에셋/사무실소품/큰화분_v1.0.0.png |
| `assets/office-props/plant-small_v1.0.0.png` | 에셋/사무실소품/작은화분_v1.0.0.png |
| `assets/office-props/streetlight_v1.0.0.png` | 에셋/사무실소품/가로등_v1.0.0.png |
| `assets/office-props/tree_v1.0.0.png` | 에셋/사무실소품/나무_v1.0.0.png |
| `characters/extra/duck_v1.0.0.html` | 팀원캐릭터/_추가캐릭터/오리_v1.0.0.html |
| `characters/extra/otter_v1.0.0.html` | 팀원캐릭터/_추가캐릭터/수달_v1.0.0.html |
| `characters/extra/raccoon_v1.0.0.html` | 팀원캐릭터/_추가캐릭터/너구리_v1.0.0.html |
| `characters/gwangsik/gwangsik_kangaroo_v1.0.0.html` | 팀원캐릭터/광식/광식_캥거루_v1.0.0.html |
| `characters/gwangsik/gwangsik_kangaroo_v1.1.0.html` | 팀원캐릭터/광식/광식_캥거루_v1.1.0.html |
| `characters/gwonsu/candidates/eyes-2.png` | 팀원캐릭터/권수/권수_눈후보_2.png |
| `characters/gwonsu/candidates/eyes-3.png` | 팀원캐릭터/권수/권수_눈후보_3.png |
| `characters/gwonsu/candidates/eyes.png` | 팀원캐릭터/권수/권수_눈후보.png |
| `characters/gwonsu/gwonsu_turtle_v1.0.0.html` | 팀원캐릭터/권수/권수_거북이_v1.0.0.html |
| `characters/gwonsu/gwonsu_turtle_v1.1.0.html` | 팀원캐릭터/권수/권수_거북이_v1.1.0.html |
| `characters/gwonsu/gwonsu_turtle_v1.2.0.html` | 팀원캐릭터/권수/권수_거북이_v1.2.0.html |
| `characters/hwajin/candidates/compare_v2.0-v2.1.png` | 팀원캐릭터/화진/화진_비교_v2.0_v2.1.png |
| `characters/hwajin/candidates/compare_v2.1.0-v2.1.1.png` | 팀원캐릭터/화진/화진_비교_v2.1.0_v2.1.1.png |
| `characters/hwajin/hwajin_cat_v1.0.0.html` | 팀원캐릭터/화진/화진_고양이_v1.0.0.html |
| `characters/hwajin/hwajin_cat_v2.0.0.html` | 팀원캐릭터/화진/화진_고양이_v2.0.0.html |
| `characters/hwajin/hwajin_cat_v2.1.0.html` | 팀원캐릭터/화진/화진_고양이_v2.1.0.html |
| `characters/hwajin/hwajin_cat_v2.1.1.html` | 팀원캐릭터/화진/화진_고양이_v2.1.1.html |
| `characters/hyerim/hyerim_spaniel_v1.0.0.html` | 팀원캐릭터/혜림/혜림_코카스패니얼_v1.0.0.html |
| `characters/hyerim/hyerim_spaniel_v1.1.0.html` | 팀원캐릭터/혜림/혜림_코카스패니얼_v1.1.0.html |
| `characters/hyerim/hyerim_spaniel_v1.2.0.html` | 팀원캐릭터/혜림/혜림_코카스패니얼_v1.2.0.html |
| `characters/mijin/candidates/design-2.png` | 팀원캐릭터/미진/미진_후보_2.png |
| `characters/mijin/candidates/design.png` | 팀원캐릭터/미진/미진_후보.png |
| `characters/mijin/mijin_magpie_v1.0.0.html` | 팀원캐릭터/미진/미진_까치_v1.0.0.html |
| `characters/mijin/mijin_magpie_v2.0.0.html` | 팀원캐릭터/미진/미진_까치_v2.0.0.html |
| `characters/mijin/mijin_magpie_v2.1.0.html` | 팀원캐릭터/미진/미진_까치_v2.1.0.html |
| `characters/mijin/mijin_magpie_v2.1.1.html` | 팀원캐릭터/미진/미진_까치_v2.1.1.html |
| `characters/mijin/mijin_magpie_v2.1.2.html` | 팀원캐릭터/미진/미진_까치_v2.1.2.html |
| `characters/noeul/noeul_gazelle_v1.0.0.html` | 팀원캐릭터/노을/노을_가젤_v1.0.0.html |
| `characters/noeul/noeul_gazelle_v2.0.0.html` | 팀원캐릭터/노을/노을_가젤_v2.0.0.html |
| `characters/seoyoung/seoyoung_sloth_v1.0.0.html` | 팀원캐릭터/서영/서영_나무늘보_v1.0.0.html |
| `characters/seoyoung/seoyoung_sloth_v1.1.0.html` | 팀원캐릭터/서영/서영_나무늘보_v1.1.0.html |
| `characters/siyeon/candidates/eye-shape.png` | 팀원캐릭터/시연/시연_눈매후보.png |
| `characters/siyeon/candidates/eyes-2.png` | 팀원캐릭터/시연/시연_눈후보_2.png |
| `characters/siyeon/candidates/eyes-3.png` | 팀원캐릭터/시연/시연_눈후보_3.png |
| `characters/siyeon/siyeon_ferret_v1.0.0.html` | 팀원캐릭터/시연/시연_페럿_v1.0.0.html |
| `characters/siyeon/siyeon_ferret_v1.1.0.html` | 팀원캐릭터/시연/시연_페럿_v1.1.0.html |
| `characters/siyeon/siyeon_ferret_v1.2.0.html` | 팀원캐릭터/시연/시연_페럿_v1.2.0.html |
| `characters/siyeon/siyeon_guineapig_v1.0.0.html` | 팀원캐릭터/시연/시연_기니피그_v1.0.0.html |
| `characters/siyeon/siyeon_guineapig_v1.1.0.html` | 팀원캐릭터/시연/시연_기니피그_v1.1.0.html |
| `characters/siyeon/siyeon_guineapig_v1.2.0.html` | 팀원캐릭터/시연/시연_기니피그_v1.2.0.html |
| `characters/solgil/candidates/eyes.png` | 팀원캐릭터/솔길/솔길_눈후보.png |
| `characters/solgil/solgil_deer_v1.0.0.html` | 팀원캐릭터/솔길/솔길_사슴_v1.0.0.html |
| `characters/solgil/solgil_deer_v2.0.0.html` | 팀원캐릭터/솔길/솔길_사슴_v2.0.0.html |
| `characters/solgil/solgil_deer_v2.1.0.html` | 팀원캐릭터/솔길/솔길_사슴_v2.1.0.html |
| `characters/solgil/solgil_deer_v2.2.0.html` | 팀원캐릭터/솔길/솔길_사슴_v2.2.0.html |
| `characters/solgil/solgil_deer_v2.2.1.html` | 팀원캐릭터/솔길/솔길_사슴_v2.2.1.html |
| `characters/soyeon/soyeon_chick_v1.0.0.html` | 팀원캐릭터/소연/소연_병아리_v1.0.0.html |
| `characters/soyeon/soyeon_duck_v1.0.0.html` | 팀원캐릭터/소연/소연_오리_v1.0.0.html |
| `characters/v3-motion/img/gwangsik.png` | 광식 v3.0.0 그림 |
| `characters/v3-motion/img/gwonsu.png` | 권수 v3.0.0 그림 |
| `characters/v3-motion/img/hwajin.png` | 화진 v3.0.0 그림 |
| `characters/v3-motion/img/hyerim.png` | 혜림 v3.0.0 그림 |
| `characters/v3-motion/img/mijin.png` | 미진 v3.0.0 그림 |
| `characters/v3-motion/img/noeul.png` | 노을 v3.0.0 그림 |
| `characters/v3-motion/img/seoyoung.png` | 서영 v3.0.0 그림 |
| `characters/v3-motion/img/siyeon.png` | 시연 v3.0.0 그림 |
| `characters/v3-motion/img/solgil.png` | 솔길 v3.0.0 그림 |
| `characters/v3-motion/img/soyeon.png` | 소연 v3.0.0 그림 |
| `characters/v3-motion/img/woong.png` | 웅 v3.0.0 그림 |
| `characters/v3-motion/img/yumin.png` | 유민 v3.0.0 그림 |
| `characters/woong/woong_beaver_v1.0.0.html` | 팀원캐릭터/웅/웅_비버_v1.0.0.html |
| `characters/woong/woong_beaver_v2.0.0.html` | 팀원캐릭터/웅/웅_비버_v2.0.0.html |
| `characters/yumin/candidates/compare_v1.1-v1.2.png` | 팀원캐릭터/유민/유민_비교_v1.1_v1.2.png |
| `characters/yumin/candidates/eyes-2.png` | 팀원캐릭터/유민/유민_눈후보_2.png |
| `characters/yumin/candidates/eyes.png` | 팀원캐릭터/유민/유민_눈후보.png |
| `characters/yumin/yumin_fox_v1.0.0.html` | 팀원캐릭터/유민/유민_여우_v1.0.0.html |
| `characters/yumin/yumin_fox_v1.1.0.html` | 팀원캐릭터/유민/유민_여우_v1.1.0.html |
| `characters/yumin/yumin_fox_v1.2.0.html` | 팀원캐릭터/유민/유민_여우_v1.2.0.html |
| `characters/yumin/yumin_fox_v1.3.0.html` | 팀원캐릭터/유민/유민_여우_v1.3.0.html |
| `characters/yumin/yumin_fox_v1.3.1.html` | 팀원캐릭터/유민/유민_여우_v1.3.1.html |
| `prototypes/v0-status/v0.1.0.html` | v0_상태판/v0.1.0_달리기.html |
| `prototypes/v0-status/v0.2.0.html` | v0_상태판/v0.2.0_책상_타이핑.html |
| `prototypes/v0-status/v0.3.0.html` | v0_상태판/v0.3.0_책상_창문.html |
| `prototypes/v0-status/v0.4.0.html` | v0_상태판/v0.4.0_탭_할당량_랭킹.html |
| `prototypes/v1-office/v1.0.0.html` | v1_오피스/v1.0.0_오피스.html |
| `prototypes/v1-office/v1.1.0.html` | v1_오피스/v1.1.0_전체화면_확대.html |
| `prototypes/v1-office/v1.2.0.html` | v1_오피스/v1.2.0_고퀄.html |
| `prototypes/v2-animal/v2.0.0-b.html` | v2_동물오피스/v2.0.0-b_동물_시안B.html |
| `prototypes/v2-animal/v2.0.0.html` | v2_동물오피스/v2.0.0_동물.html |
| `prototypes/v2-animal/v2.1.1-a.html` | v2_동물오피스/v2.1.1-a_음식친구.html |
| `prototypes/v2-animal/v2.1.1-b.html` | v2_동물오피스/v2.1.1-b_동물모자.html |
| `prototypes/v2-animal/v2.1.1-c.html` | v2_동물오피스/v2.1.1-c_옷입은동물.html |
| `prototypes/v3-round/v3.0.0.html` | v3_동글동물오피스/v3.0.0_동글동물.html |
| `prototypes/v3-round/v3.1.0.html` | v3_동글동물오피스/v3.1.0_책상_중앙정렬.html |
| `prototypes/v3-round/v3.1.1-a.html` | v3_동글동물오피스/v3.1.1-a_책상타이핑_데모.html |
| `prototypes/v4-office/v4.0.0.html` | v4_사무실/v4.0.0_실제사무실.html |
| `prototypes/v4-office/v4.1.0.html` | v4_사무실/v4.1.0_휴게공간분리.html |
| `prototypes/v4-office/v4.2.0.html` | v4_사무실/v4.2.0_놀이방제거_구름.html |
| `prototypes/v4-office/v4.2.1.html` | v4_사무실/v4.2.1_키보드위치.html |
| `prototypes/v4-office/v4.3.0.html` | v4_사무실/v4.3.0_새_키보드옆.html |
| `prototypes/v4-office/v4.3.1.html` | v4_사무실/v4.3.1_키보드_모니터앞.html |
| `prototypes/v4-office/v4.3.2.html` | v4_사무실/v4.3.2_키보드_캐릭터쪽.html |
| `prototypes/v4-office/v4.3.3.html` | v4_사무실/v4.3.3_모니터중앙.html |
| `prototypes/v5-topdown/v5.0.0.html` | v5_탑다운/v5.0.0_탑다운_오피스.html |
| `prototypes/v5-topdown/v5.1.0.html` | v5_탑다운/v5.1.0_탑다운_정리.html |
| `prototypes/v5-topdown/v5.2.0.html` | v5_탑다운/v5.2.0_v3캐릭터.html |
| `prototypes/v5-topdown/v5.3.0.html` | v5_탑다운/v5.3.0_유리벽_탕비실.html |
| `prototypes/v5-topdown/v5.4.0.html` | v5_탑다운/v5.4.0_벽원복_의자.html |
| `prototypes/v5-topdown/v5.5.0.html` | v5_탑다운/v5.5.0_앉기_순서.html |
| `prototypes/v5-topdown/v5.5.1.html` | v5_탑다운/v5.5.1_탕비실_정리.html |
| `prototypes/v5-topdown/v5.5.2.html` | v5_탑다운/v5.5.2_캐비닛_시계.html |
| `prototypes/v5-topdown/v5.5.3.html` | v5_탑다운/v5.5.3_탕비실_간격.html |
| `prototypes/v5-topdown/v5.6.0.html` | v5_탑다운/v5.6.0_달리기_감정표현.html |

</details>
