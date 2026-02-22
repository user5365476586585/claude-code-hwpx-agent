# pyhwpx Core API Reference — Hwp 클래스

> 소스: https://martiniifun.github.io/pyhwpx/core.html
> 패키지 버전: v1.6.8 (2026-02-16)
> ⚠ pyhwpx는 활발히 업데이트 중. 메서드명/파라미터 변경 가능 → 에러 시 `dir(hwp)`, `help(hwp.메서드명)` 확인

---

## 초기화

```python
from pyhwpx import Hwp

hwp = Hwp()                          # 새 빈 문서 + 보안 모듈 자동 등록
hwp = Hwp(new=True)                  # 명시적 새 문서 (기존 HWP 인스턴스 무시)
hwp = Hwp(visible=False)             # 백그라운드 실행
hwp = Hwp(register_module=False)     # 보안 모듈 등록 생략 (특수 상황)
hwp = Hwp(on_quit=True)              # 인스턴스 소멸(__del__) 시 자동 quit
```

**Hwp() 파라미터:**
- `new=False`: False면 이미 실행 중인 HWP 인스턴스를 재사용, True면 항상 새 인스턴스 생성
- `visible=True`: 창 표시 여부
- `register_module=True`: 보안 모듈(FilePathCheckerModule) 자동 등록 여부
- `on_quit=False`: True로 설정 시 인스턴스 소멸 시점에 `quit()` 자동 호출

---

## 속성 (Properties)

| 속성 | 타입 | R/W | 설명 |
|------|------|-----|------|
| `Application` | HwpApplication | R | 하위 HwpApplication 객체 |
| `CellShape` | HParameterSet | RW | 셀/표 모양 파라미터 셋 |
| `CharShape` | HParameterSet | RW | 글자 모양 파라미터 셋 (set_font() 권장) |
| `CurFieldState` | int | R | 현재 필드 상태 (0=없음, 1=셀, 4=텍스트박스, 17=표셀필드) |
| `CurSelectedCtrl` | Ctrl | R | 현재 선택된 컨트롤 |
| `EditMode` | int | RW | 편집 모드 (1=편집, 0=읽기전용) |
| `HAction` | object | R | 액션 실행 객체 |
| `HParameterSet` | object | R | 파라미터 셋 컨테이너 |
| `HeadCtrl` | Ctrl | R | 첫 컨트롤 (항상 "secd"). 사용자 첫 컨트롤은 `HeadCtrl.Next.Next` |
| `IsEmpty` / `is_empty` | bool | R | 문서 비어있는지 |
| `IsModified` / `is_modified` | bool | R | 미저장 변경 존재 여부 |
| `LastCtrl` | Ctrl | R | 마지막 컨트롤 |
| `PageCount` | int | R | 총 페이지 수 |
| `ParaShape` | HParameterSet | RW | 문단 모양 파라미터 셋 |
| `ParentCtrl` | Ctrl | R | 현재 캐럿 위치의 부모 컨트롤 |
| `Path` | str | R | 문서 경로 (미저장 시 빈 문자열) |
| `SelectionMode` | int | R | 선택 모드 상태 |
| `Title` | str | R | 윈도우 제목표시줄 텍스트 |
| `Version` | list[int] | R | HWP 버전 (예: [13, 0, 0, 2151]) |
| `ViewProperties` | HParameterSet | RW | 보기 설정 |
| `XHwpDocuments` | XHwpDocuments | R | 문서 컬렉션 |
| `ctrl_list` | list[Ctrl] | R | secd, cold 제외 모든 컨트롤 목록 |
| `current_page` | int | R | 현재 페이지 인덱스 (1-based) |
| `current_printpage` | int | R | 현재 인쇄 페이지 번호 |

---

## 1. 문서 관리

### open(filename, format='', arg='') -> bool
문서 파일 열기.
- `filename`: 문서 파일의 전체 경로
- `format`: `'HWP'`, `'HWPX'`, `'HTML'`, `'TEXT'`, `'UNICODE'` 등 (빈 문자열=자동감지)
- `arg`: 세부 옵션 문자열 (`"key:value;key:value"` 형식)

```python
hwp.open("C:/docs/report.hwpx")
hwp.open("C:/docs/legacy.hwp", format="HWP")
```

### save(save_if_dirty=True) -> bool
현재 문서 저장.
- `save_if_dirty=True`: 변경 시만 저장. `False`=무조건 저장.

### save_as(path, format='HWP', arg='', split_page=False) -> bool
다른 이름/형식으로 저장.
- ⚠ `format` 기본값이 `'HWP'` — 파일 확장자와 무관. HWPX로 저장 시 반드시 `format="HWPX"` 명시
- `split_page`: HTML+ 포맷 저장 시 페이지 나누기 여부

```python
hwp.save_as("C:/output/result.hwpx", format="HWPX")
hwp.save_as("C:/output/result.hwp", format="HWP")
hwp.save_as("C:/output/result.pdf", format="PDF")
```

### close(is_dirty=False, interval=0.01) -> bool
문서 닫고 새 빈 창 열기.
- `is_dirty=True`: 수정 시 닫기 방지

### clear(option=1)
현재 문서 닫고 빈 문서 열기.
- `option`: 0=묻기, 1=버리기, 2=변경시저장, 3=항상저장

### add_doc() -> XHwpDocument
새 문서 창 생성.

### add_tab() -> XHwpDocument
현재 창에 새 탭 추가.

### quit(save=False) -> None
HWP 종료.
- `save=False`: 미저장 변경사항 무시하고 종료. `True`=종료 전 저장.

```python
# 전체 패턴
hwp = Hwp()
try:
    hwp.open("input.hwpx")
    # ... 작업 ...
    hwp.save_as("output.hwpx", format="HWPX")  # format 명시 필수 (기본값은 "HWP")
finally:
    hwp.quit()
```

---

## 2. 텍스트 삽입

### insert_text(text) -> bool
캐럿 위치에 텍스트 삽입.

```python
hwp.insert_text("안녕하세요")
hwp.insert_text("줄바꿈\r\n다음 줄")
```

### insert(path, format='', arg='', move_doc_end=False) -> bool
캐럿 위치에 문서 파일 삽입.

### insert_lorem(para_num=1) -> bool
Lorem Ipsum 단락 삽입.

### insert_memo(text='', memo_type='memo')
선택 텍스트에 메모 삽입.

### insert_hyperlink(hypertext, description='') -> bool
선택 영역에 책갈피 하이퍼링크 추가.

---

## 3. 표 메서드

### create_table(rows=1, cols=1, treat_as_char=True, width_type=0, height_type=0, header=True, height=0) -> bool
캐럿 위치에 표 생성.
- `treat_as_char`: 글자처럼 취급 ★ 기본 True 유지 권장 (1페이지 초과 표는 False)
- `width_type`: 0=단에맞춤(기본), 1=문단에맞춤, 2=임의값
- `height_type`: 0=자동(기본), 1=임의값
- `header`: rows 중 첫 1행을 제목행으로 설정 여부 (rows 수에 포함)

```python
hwp.create_table(rows=5, cols=3, treat_as_char=True)
# 1페이지 초과 예상 표
hwp.create_table(rows=50, cols=5, treat_as_char=False)
```

### get_into_nth_table(n=0, select_cell=False)
n번째 표의 첫 셀로 이동 (0-based, 음수 인덱싱 지원).

### get_into_table_caption() -> bool
표 캡션 영역으로 이동.

### get_table_width(as_='mm') / set_table_width(width, as_='mm')
표 너비 조회/설정.

### get_table_height(as_='mm')
표 높이 조회.

### get_cell_addr(as_='str') -> Union[str, tuple]
현재 셀 주소. `'str'` → `"A1"`, `'tuple'` → `(0, 0)`.

### goto_addr(addr='A1', col=0, select_cell=False) -> bool
셀 주소로 이동.

```python
hwp.goto_addr("B3")              # B열 3행
hwp.goto_addr("A1", select_cell=True)  # A1 셀 선택
```

### get_col_width(as_='mm') / set_col_width(width, as_='ratio') -> bool
열 너비 조회/설정. 리스트로 여러 열 동시 설정 가능.
- `set_col_width` 기본값: `as_='ratio'` ⚠ 단일 숫자(int/float) 입력 시 `as_='ratio'` 사용 불가 → `as_='mm'` 명시 필요
- 리스트/튜플 입력: 각 요소 비율로 열 너비 일괄 설정 (ratio 기준)

```python
hwp.set_col_width([1, 2, 3])           # ratio — 1:2:3 비율로 설정
hwp.set_col_width(30.0, as_='mm')      # mm — 현재 열 너비를 30mm로
```

### get_row_height(as_='mm') / set_row_height(height, as_='mm') -> bool
행 높이 조회/설정.
- `set_row_height` 기본값: `as_='mm'`

### adjust_cellwidth(width, as_='ratio') -> bool
열 너비 비율/mm 조정.

### get_col_num() -> int / get_row_num() -> int
현재 열 번호 / 최대 행 수.

### get_cell_margin(as_='mm') / set_cell_margin(left, right, top, bottom, as_='mm')
셀 여백 조회/설정.

### cell_fill(face_color=(217, 217, 217))
선택 셀 색상 채우기 (RGB 0-255).

```python
hwp.cell_fill((200, 220, 240))  # 연한 파란색
```

### gradation_on_cell(color_list, grad_type='Linear', angle=0, ...) -> bool
셀 그라데이션 채우기.

### table_to_csv(n='', filename='result.csv', encoding='utf-8', startrow=0) -> None
표를 CSV로 내보내기.
- `n`: 표 인덱스(0-based) 또는 빈 문자열(현재 위치 표). 음수 인덱스 가능.
- `filename`: 저장 파일명 (기본 `'result.csv'`)
- `encoding`: 기본값 `'utf-8'` ⚠ Excel 한글 깨짐 방지 시 `'utf-8-sig'` 명시 필요
- `startrow`: 읽기 시작 행 인덱스

### table_to_df(n='', cols=0) -> DataFrame
표를 pandas DataFrame으로 변환.
- `n`: 표 인덱스(0-based) 또는 빈 문자열(현재 위치 표)
- `cols`: 열로 사용할 행 인덱스 (기본 0 = 첫 번째 행을 컬럼명으로)
- ⚠ `header` 파라미터 없음 — `cols` 파라미터로 컬럼 행 지정

### table_from_data(data, transpose=False, header0='', treat_as_char=False, header=True, index=True, cell_fill=False, header_bold=True) -> None
list/DataFrame으로 표 생성.
- ⚠ `treat_as_char` 기본값이 **False** — 반드시 `treat_as_char=True` 명시 (치명적 규칙)
- ⚠ `index` 기본값이 **True** — 자동 인덱스 열(0,1,2...)이 첫 열에 추가됨. 불필요 시 `index=False`
- `transpose`: 행/열 전환
- `header0`: `index=True`일 경우 (1,1) 셀에 들어갈 텍스트
- `header`: 1행을 제목행으로 설정 여부
- `cell_fill`: `False` 또는 RGB 튜플 — 헤더 셀 채우기 색상
- `header_bold`: 헤더행 Bold 여부 (기본 True)

### table_to_bottom()
마지막 셀로 이동.

### get_table_outside_margin(as_='mm') / set_table_outside_margin(left, right, top, bottom, as_='mm')
표 바깥 여백 조회/설정.

### set_table_inside_margin(left, right, top, bottom, as_='mm')
표 안쪽 여백 설정.

### fill_addr_field() / unfill_addr_field()
셀에 주소 필드("A1") 표기 채우기/제거.

---

## 4. 이미지/그림 메서드

### insert_picture(path, treat_as_char=True, embedded=True, sizeoption=0, reverse=False, watermark=False, effect=0, width=0, height=0) -> Ctrl
이미지 삽입. ★ treat_as_char=True 기본 유지 권장.
- `sizeoption`: 0=원본, 1=지정, 2=셀크기, 3=셀비율유지
- `width`, `height`: mm 단위

```python
ctrl = hwp.insert_picture("C:/img/chart.png", treat_as_char=True)
ctrl = hwp.insert_picture("C:/img/wide.png", width=150, height=100, sizeoption=1)
```

### insert_background_picture(path, border_type='SelectedCell', embedded=True, filloption=5, ...) -> bool
셀 배경 이미지 삽입.

### get_image_info(ctrl=None) -> dict
이미지 메타데이터 (`{name, size: [w, h]}`).

### save_all_pictures(save_path='./binData')
문서 내 모든 이미지를 지정 디렉토리에 저장.

### resize_image(width=None, height=None, unit='mm')
선택 이미지 크기 조정. `unit`: 단위 ('mm' 기본값).

### create_page_image(path, pgno=-1, resolution=300, depth=24, format='bmp') -> bool
페이지를 이미지로 저장.
- `pgno=-1`: 전체 페이지 (파일명에 자동 번호 접미사 추가)
- `pgno=0`: 현재 캐럿이 있는 페이지
- `pgno=N` (1~PageCount): N페이지만 저장

---

## 5. 스타일 메서드

### get_style() -> dict
현재 단락 스타일 정보 딕셔너리.
- 반환: `get_style_dict()` 의 해당 스타일 항목 (`'Name'`, `'Id'`, `'Type'`, 등 키 포함)
- 스타일명 접근: `hwp.get_style()['Name']`

### get_style_dict(as_='list') -> Union[list, dict]
전체 스타일 목록.
- `as_='list'` (기본): `list[dict]` — 각 dict의 키: `'CharShape'`, `'EngName'`, `'Id'`, `'LangId'`, `'LockForm'`, `'Name'`, `'NextStyle'`, `'ParaShape'`, `'Type'`
- `as_='dict'`: `dict[int, dict]` — Id를 키로 하는 딕셔너리
- ⚠ 스타일명 키: **`'Name'`** (대문자 N)

```python
styles = hwp.get_style_dict(as_='list')
for s in styles:
    print(s['Id'], s['Name'])
```

### get_used_style_dict(as_='list') -> Union[list, dict]
실제 사용된 스타일만 반환.
- `as_='list'` (기본): `list[dict]` — 각 dict의 키: `'index'`, `'type'`, **`'name'`** (소문자 n), `'engName'`
- `as_='dict'`: `dict[int, dict]` — Id를 키로 하는 딕셔너리
- ⚠ 키 이름이 `get_style_dict`와 다름: `'name'` (소문자) vs `'Name'` (대문자)

```python
used = hwp.get_used_style_dict(as_='list')
for s in used:
    print(s['index'], s['name'])  # ⚠ 'name' 소문자
```

### set_style(style)
현재 단락에 스타일 적용.
- `style`: 스타일 이름(str) 또는 인덱스(int)

```python
hwp.set_style("개요 1")
hwp.set_style(0)  # 인덱스
```

### goto_style(style) -> bool
지정 스타일의 텍스트로 이동.

### export_style(sty_filepath) -> bool
⛔ **사용 불가** — COM `ExportStyle` 액션이 HWP에서 비활성화됨 (`IsActionEnable = False`). 호출 시 COM 예외 발생.

### import_style(sty_filepath) -> bool
⛔ **사용 불가** — COM `ImportStyle` 액션이 HWP에서 비활성화됨 (`IsActionEnable = False`). 호출 시 COM 예외 발생.

### delete_style_by_name(src, dst)
스타일 삭제 후 대체.

### remove_unused_styles()
미사용 스타일 모두 제거.

---

## 6. 글자/문단 서식

### set_font(Height=None, Bold=None, Italic=None, TextColor=None, FaceName=None, ...) -> bool
글자 서식 변경. ★ 선택 영역 또는 이후 입력에 적용.
- `FaceName`: 글꼴명 — 한글/영문/한자 등 모두 동일하게 설정됨 (내부적으로 FaceNameHangul, FaceNameLatin 등 7개 키에 자동 매핑)
- `Height`: 글자 크기 (**pt 직접 입력**, 내부에서 `Height × 100` → HwpUnit 자동 변환. `Height=12` = 12pt)
- `TextColor`: `rgb_color(r, g, b)` 반환값
- ⚠ `FaceNameHangul`/`FaceNameLatin`은 set_font() 파라미터가 아님 → TypeError 발생. 한/영 개별 지정은 HCharShape 직접 setattr 방식 사용.

```python
hwp.set_font(Height=18, Bold=True, FaceName="나눔고딕")  # ✓ 올바른 사용 (18pt)
hwp.set_font(TextColor=hwp.rgb_color(255, 0, 0))  # 빨간색
# hwp.set_font(FaceNameHangul="나눔고딕")  # ⛔ TypeError

# 한/영 개별 지정 필요 시:
cs = hwp.HParameterSet.HCharShape
hwp.HAction.GetDefault("CharShape", cs.HSet)
cs.FaceNameHangul = "나눔고딕"
cs.FaceNameLatin = "Times New Roman"
hwp.HAction.Execute("CharShape", cs.HSet)
```

### get_charshape() -> HParameterSet
현재 글자 모양 파라미터 셋.

### get_charshape_as_dict() -> dict
글자 서식 딕셔너리.

### set_charshape(charshape)
글자 모양 적용.

### get_parashape() -> HParameterSet / get_parashape_as_dict() -> dict
문단 모양 조회.
- ⚠ `get_parashape_as_dict()`는 **HwpUnit 원본값** 그대로 반환 — mm 변환 없음. `set_parashape(dict)` 재사용 전용.
- mm 변환이 필요한 경우 `hwp_unit_to_mili(value)` 또는 `HwpUnitToMili(value)` 별도 호출 필요.

### set_parashape(parashape) / apply_parashape(para_dict) -> bool
문단 모양 적용.

### set_para(AlignType=None, BreakNonLatinWord=None, LineSpacing=None, Condense=None, SnapToGrid=None, NextSpacing=None, PrevSpacing=None, Indentation=None, RightMargin=None, LeftMargin=None, PagebreakBefore=None, KeepLinesTogether=None, KeepWithNext=None, WidowOrphan=None, AutoSpaceEAsianNum=None, AutoSpaceEAsianEng=None, LineWrap=None, FontLineHeight=None, TextAlignment=None) -> bool
특정 문단 속성 변경. (명시된 파라미터 목록만 유효 — `**kwargs` 없음)
- `AlignType`: 문자열 `"Justify"/"Left"/"Center"/"Right"/"Distribute"/"DistributeSpace"` 또는 정수
- `LeftMargin`, `RightMargin`: 여백 (**포인트 단위**, 내부적으로 HwpUnit 자동 변환)
- `PrevSpacing`, `NextSpacing`: 문단 위/아래 간격 (**포인트 단위**)
- `Indentation`: 첫줄 들여쓰기 (**포인트 단위**, 음수=내어쓰기)
- `LineSpacing`: 줄간격 (%)
- `AutoSpaceEAsianNum`: 한글과 숫자 간격 자동 조절 (0/1)
- `AutoSpaceEAsianEng`: 한글과 영어 간격 자동 조절 (0/1)
- `LineWrap`: 한 줄로 입력 여부 (0/1)
- `FontLineHeight`: 글꼴에 어울리는 줄 높이 여부 (0/1)
- `TextAlignment`: 세로 정렬 방식 (0=글꼴기준, 1=위쪽, 2=가운데, 3=아래쪽)

```python
hwp.set_para(AlignType=3, LineSpacing=160)  # 가운데 정렬, 줄간격 160%
hwp.set_para(AlignType=0, LineSpacing=170, LeftMargin=5)  # 양쪽 정렬, 왼쪽 여백 5pt
```

### get_linespacing(method='Percent') / set_linespacing(value=160, method='Percent') -> bool
줄간격 조회/설정.
- `value`: 줄간격 값 (`'Percent'` 시 %, 그 외 포인트 단위)
- `method`: `'Percent'`(기본, %), `'Fixed'`(고정pt), `'BetweenLines'`(여백만pt), `'AtLeast'`(최소pt)

### compose_chars(Chars='', CharSize=-3, CircleType=0, ...) -> bool
겹침 글자(원문자) 생성.

### get_markpen_color() -> Tuple[int, int, int]
형광펜 색상 RGB.

### rgb_color(red_or_colorname, green=255, blue=255) -> int
RGB를 색상값으로 변환.
- 정수 입력: `rgb_color(255, 0, 0)` — R, G, B
- 튜플 입력: `rgb_color((255, 0, 0))` — 튜플도 허용
- 문자열 입력: `rgb_color("Red")` — 24가지 색깔명 허용 (`"Red"`, `"Blue"`, `"Orange"`, `"Black"`, `"White"` 등)

```python
red = hwp.rgb_color(255, 0, 0)
blue = hwp.rgb_color(0, 0, 255)
orange = hwp.rgb_color("Orange")  # 문자열로도 가능
```

---

## 7. 선택 및 위치

### get_pos() -> Tuple[int, int, int]
캐럿 위치 반환: `(List, Para, Pos)`. List=0이 본문.

### set_pos(List, para, pos) -> bool
캐럿 이동.
- `List`: list ID (본문=0)
- `para`: 문단 번호
- `pos`: 문단 내 글자 위치 (-1=해당 문단 끝)

```python
pos = hwp.get_pos()       # (List, Para, Pos) 튜플 저장
# ... 다른 작업 ...
hwp.set_pos(*pos)         # 원래 위치로 복귀
```

### move_pos(option=0)
옵션 코드로 캐럿 이동.

### goto_page(page_index=1) -> Tuple[int, int]
페이지 인덱스(1-based)로 이동.

### goto_printpage(page_num=1) -> bool
인쇄 페이지 번호로 이동.

### select_text(spara=0, spos=0, epara=0, epos=0, slist=0) -> bool
위치 기반 텍스트 선택.
- 직접 파라미터: `hwp.select_text(spara=0, spos=0, epara=2, epos=0, slist=0)`
- 7-tuple 전달 시: `get_selected_pos()` 반환값 형식 `(is_block, slist, spara, spos, elist, epara, epos)`
- ⚠ **6-tuple `(0,0,0,0,2,0)` 전달 → ValueError** (7개 필요)

### get_selected_text(as_='str', keep_select=False) -> Union[str, list]
선택된 텍스트 반환.

### get_selected_pos() -> Tuple[bool, int, int, int, int, int, int]
선택 정보: `(is_block, slist, spara, spos, elist, epara, epos)`.

### get_selected_range() -> list
선택된 셀 주소 목록.

### select_ctrl(ctrl, anchor_type=0, option=1) / move_to_ctrl(ctrl, option=0) -> bool
컨트롤 선택/이동.
- `select_ctrl`: `anchor_type`=위치 기준(0=바로 상위 리스트, 1=탑레벨, 2=루트), `option`=1(선택 교체) / 0(추가선택, 한글2024+)
- `move_to_ctrl`: `option`=앵커 기준(0=바로 상위, 1=탑레벨, 2=루트)

### move_to_field(field, idx=0, text=True, start=True, select=False) -> bool
필드로 이동.
- `field`: 필드명 (뒤에 `{{#}}` 형식으로 인덱스 지정 가능)
- `idx`: 동일명 필드가 여러 개일 때 인덱스 지정 (기본 0)
- `text`: 누름틀 내부 텍스트로 이동 여부 (기본 True)
- `start`: 필드 처음(True) 또는 끝(False)으로 이동 (select=True이면 무시)
- `select`: 필드 내용 블록 선택 여부 (기본 False)

### move_to_metatag(tag, text, start, select)
메타태그로 이동 (한글2024+).

---

## 8. 찾기/바꾸기

### find(src='', direction='Forward', regex=False, **kwargs) -> bool
텍스트 검색.
- `direction`: `'Forward'`, `'Backward'`, `'AllDoc'`
- `regex`: 정규식 사용

```python
hwp.find("검색어")
hwp.find("\\d{3}-\\d{4}", regex=True)
```

### find_forward(src, regex=False) / find_backward(src, regex=False) -> bool
방향 지정 검색.

### find_replace(src, dst, regex=False, direction='Forward', ...)
단일 찾아 바꾸기.

### find_replace_all(src, dst, regex=False, ...)
전체 바꾸기.

```python
hwp.find_replace_all("구텍스트", "신텍스트")
hwp.find_replace_all("\\b\\d{4}\\b", "XXXX", regex=True)
```

### find_ctrl()
컨트롤 찾기.

### find_private_info(private_type, private_string) -> int
개인정보 검색. `private_type` 플래그:
- 0x0001=전화번호, 0x0002=주민번호, 0x0008=이메일, 0x0010=계좌번호

---

## 9. 필드 메서드

### create_field(name, direction='', memo='') -> bool
누름틀(버튼 필드) 생성.

### get_field_list(number=1, option=0) -> str
모든 필드명 반환. `option`: 0x01=셀, 0x02=버튼.

### get_field_text(field, idx=0) -> str
필드 내용 조회. 복수 필드 입력 시 `\x02` 구분 문자열 반환 → `.split("\x02")`으로 분리.

### put_field_text(field, text='', idx=None)
필드 내용 설정. dict 입력(`field={"이름": "홍길동"}`)으로 다중 필드 일괄 설정 가능.

```python
hwp.put_field_text("이름", "홍길동")
hwp.put_field_text({"이름": "홍길동", "날짜": "2026-02-22"})  # dict 입력
hwp.put_field_text(["이름", "날짜"], ["홍길동", "2026-02-22"])  # 리스트 입력
```

### fields_to_dict() -> defaultdict(list)
모든 필드명/값 딕셔너리. 반환 타입은 `defaultdict(list)` — **값은 항상 list**.
- 단일 필드: `field_dict["이름"][0]` — 인덱스 접근 필수
- 동일명 복수: `field_dict["이름"] = ["홍길동", "이순신"]`

### field_exist(field) -> bool
필드 존재 확인.

### rename_field(old, new)
필드명 변경.

---

## 10. 메타태그 (한글2024+)

### get_metatag_list(number, option)
메타태그 목록.

### get_metatag_name_text(tag) / put_metatag_name_text(tag, text)
메타태그 텍스트 조회/설정.

---

## 11. 텍스트 추출

### get_text() -> Tuple[int, str]
줄 단위 텍스트 추출 (init_scan/release_scan 필요).
- ★ 반환 순서: `(state, text)` — state가 먼저
- 상태: 0=정보없음, 1=목록끝(종료), 2=일반텍스트, 3=다음단락, 4=제어문자진입, 5=제어문자탈출, **101=초기화 안됨(init_scan 미실행 또는 실패), 102=텍스트 변환 실패**

```python
if hwp.init_scan():
    while True:
        state, text = hwp.get_text()  # ★ state 먼저
        if state in (0, 1):           # 0=정보없음, 1=목록끝(종료)
            break
        if state >= 101:              # 101=초기화 안됨, 102=변환 실패 → 안전 탈출
            break
        print(text)
    hwp.release_scan()
```

### get_page_text(pgno=0, option=4294967295) -> str
페이지 텍스트 추출 (0-based).
- `option`: 0x00=본문, 0x01=표, 0x02=텍스트박스, 0x04=캡션

### get_text_file(format='UNICODE', option='saveblock:true') -> str
문서/선택영역을 형식화된 문자열로 반환.
- `option` 기본값: `'saveblock:true'` (선택 영역만 추출)
- ⚠ **전체 문서** 추출 시 반드시 `option=''` 명시 — 기본값 그대로 호출하면 선택 영역만 반환

```python
# 문서 전체 텍스트 (option='' 명시 필수)
full_text = hwp.get_text_file(format='UNICODE', option='')
# 선택 영역만 (기본값)
selected = hwp.get_text_file()  # == hwp.get_text_file(option='saveblock:true')
```

### init_scan(option=0x07, range=0x77, spara=0, spos=0, epara=-1, epos=-1) -> bool / release_scan() -> None
텍스트 스캔 초기화/종료.
- `option`: 검색 대상 (기본 0x07=모든 컨트롤). 0x00=본문, 0x01=char, 0x02=inline, 0x04=extend
- `range`: 검색 범위 (기본 0x77=문서 전체). 0x00ff=블록 내, 0x0100=역방향
- `spara/spos/epara/epos`: 범위 지정 옵션과 함께 사용

---

## 12. 페이지 메서드

### get_pagedef_as_dict(as_='kor') -> dict
쪽 설정 조회.
- `as_='kor'` (기본): 한글 키 반환 (`"용지폭"`, `"위쪽"`, `"왼쪽"`, ...)
- `as_='eng'`: 영문 키 반환 (`PaperWidth`, `TopMargin`, `LeftMargin`, ...)
- **⚠ 영문 키로 접근 시 반드시 `as_="eng"` 명시** — 기본 한글 키와 섞어 쓰면 KeyError
- `Landscape`: **0=가로(landscape), 1=세로(portrait)** (직관과 반대)
- `Landscape`, `GutterType`은 단위 변환 없이 정수 원본값 반환. 나머지는 mm 단위.

### set_pagedef(pset, apply='cur') -> bool
쪽 설정 적용.
- `pset`: dict(한글/영문 키 모두 수락) 또는 HParameterSet
- `apply`: `"cur"`=현재구역(기본), `"all"`=모든구역, `"new"`=새구역부터

```python
# ⚠ as_="eng" 명시 필수 (영문 키 접근 시)
pagedef = hwp.get_pagedef_as_dict(as_="eng")
pagedef['TopMargin'] = 20    # mm
pagedef['BottomMargin'] = 15
pagedef['Landscape'] = 1     # 1=세로(portrait), 0=가로(landscape)
hwp.set_pagedef(pagedef)
# 전체 구역 적용: hwp.set_pagedef(pagedef, apply="all")
```

### is_empty_page(pgno=-1, ignore_space=True, ignore_fwspace=True) -> bool
페이지 비어있는지 확인.
- `pgno=-1`: 현재 캐럿 위치 페이지 (이동 없음)
- `pgno=N`: N페이지로 이동 후 판단. 실험적 기능, Undo 발생할 수 있음.
- `ignore_fwspace=True`: 전각 공백 무시 여부

### is_empty_para() -> bool
문단 비어있는지 확인.

### page_num_pos(global_start=1, position='BottomCenter', number_format='Digit', side_char=True)
쪽 번호 위치/형식 설정. position: TopLeft/TopCenter/TopRight/BottomLeft/BottomCenter/BottomRight 등.

---

## 13. 컨트롤 메서드

### get_ctrl_by_ctrl_id(ctrl_id) -> list
지정 유형 컨트롤 전부 반환.

⚠ **pyhwpx 버그**: 내부 구현이 `ctrl.UserDesc == ctrl_id` 비교.
함수 시그니처는 영문 CtrlID("tbl","gso","fn")를 받지만 UserDesc는 한국어("표","그림","각주") → **항상 빈 리스트**. `ctrl_list` 필터 사용 권장.

| 찾고 싶은 것 | 올바른 코드 |
|------------|-----------|
| 표 | `[c for c in hwp.ctrl_list if c.UserDesc == "표"]` |
| 그림/도형 | `[c for c in hwp.ctrl_list if c.UserDesc == "그림"]` |
| 각주 | `[c for c in hwp.ctrl_list if c.UserDesc == "각주"]` |
| 미주 | `[c for c in hwp.ctrl_list if c.UserDesc == "미주"]` |
| 머리말 | `[c for c in hwp.ctrl_list if c.UserDesc == "머리말"]` |
| 꼬리말 | `[c for c in hwp.ctrl_list if c.UserDesc == "꼬리말"]` |

```python
# ✓ 올바른 방법
tables = [c for c in hwp.ctrl_list if c.UserDesc == "표"]
images = [c for c in hwp.ctrl_list if c.UserDesc == "그림"]
footnotes = [c for c in hwp.ctrl_list if c.UserDesc == "각주"]
```

### get_ctrl_pos(ctrl=None, option=0, as_tuple=True) -> Tuple[int, int, int]
컨트롤 앵커(조판부호) 위치 반환.
- `ctrl=None`: 지정 없으면 현재 선택된 컨트롤
- `option`: 0=현재 컨트롤이 속한 리스트 기준(기본), 1=최상위 컨트롤 기준. ⚠ Literal[0, 1]만 유효 (2 없음)
- `as_tuple=False`: (List, Para, Pos) 튜플 대신 ListParaPos 파라미터셋 반환

### delete_ctrl(ctrl) -> bool
컨트롤 삭제.

---

## 14. 창/표시

### set_visible(visible) / maximize_window() / minimize_window()
창 표시 제어.

### switch_to(num) -> Optional[XHwpDocument]
문서 탭/창 전환. `num`: 전환할 문서 인스턴스 인덱스 (기본값 없음, 반드시 지정). 성공 시 해당 XHwpDocument 반환, 실패 시 False.

---

## 15. 액션 실행

### Run(act_id) -> bool
파라미터 없는 간단 액션 실행.

### is_action_enable(action_id) -> bool
액션 실행 가능 여부 확인. ★ Run 메서드 호출 전 확인 권장.

```python
if hwp.is_action_enable("TableAppendRow"):
    hwp.Run("TableAppendRow")
```

### create_action(actidstr) / create_set(setidstr)
고급 액션/파라미터 셋 생성.

---

## 16. 기타 유틸리티

| 메서드 | 설명 |
|--------|------|
| `get_available_font()` | 사용 가능 글꼴 목록 |
| `get_font_list(langid='')` | 문서 사용 글꼴 |
| `paste()` / `Copy()` | 클립보드 |
| `is_cell()` | 캐럿이 표 안인지 (True/False) |
| `get_heading_string()` | 현재 글머리표/번호 |
| `key_indicator()` | 상태바 정보 |
| `run_script_macro(name)` | 매크로 실행 |
| `set_message_box_mode(mode)` | 메시지박스 자동응답 |
| `auto_spacing(...)` | 자간 자동 조정 (베타) |
| `MiliToHwpUnit(mili)` | mm → HwpUnit 변환 (내부적으로 COM `hwp.MiliToHwpUnit` 호출) |
| `HwpUnitToMili(hwpunit)` | HwpUnit → mm 변환 (Python 내장 계산: `round(hwp_unit / 7200 * 25.4, 2)`) |
| `mili_to_hwp_unit(mili)` | mm → HwpUnit (소문자 alias, `MiliToHwpUnit`과 동일) |
| `hwp_unit_to_mili(hwpunit)` | HwpUnit → mm (소문자 static method alias, `HwpUnitToMili`와 동일) |
| `file_translate(cur_lang, trans_lang)` | 문서 번역 |
| `get_bin_data_path(binid)` | 바이너리 데이터 경로 |
| `export_mathml(path)` / `import_mathml(path)` | MathML 수식 |
