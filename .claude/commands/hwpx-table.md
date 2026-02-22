# HWP 표 조작 (/hwpx-table)

pyhwpx로 HWP 문서의 표를 생성/편집/서식/데이터입력하는 skill.

사용자 요청: $ARGUMENTS

---

## ⛔ 핵심 규칙

1. **글자처럼 취급(treat_as_char) 필수**: 표/그림은 반드시 `treat_as_char=True` 설정
   - 예외: 1페이지를 초과하는 대형 표 → `treat_as_char=False`
2. **표 탈출 검증**: 표 작업 후 반드시 `hwp.is_cell()` → False 확인
3. **셀 순회 시 goto_addr 사용**: Tab 키 대신 `goto_addr()` 명시적 이동

---

## A. 표 생성

### 기본 표 생성

```python
# 기본 (글자처럼 취급=True, 본문 너비 자동)
hwp.create_table(rows=5, cols=3, treat_as_char=True)

# 헤더 행 포함 (기본값)
hwp.create_table(rows=5, cols=4, treat_as_char=True, header=True)

# ★ 1페이지 초과 예상 대형 표
hwp.create_table(rows=50, cols=5, treat_as_char=False)
```

`create_table` 시그니처: `create_table(rows=1, cols=1, treat_as_char=True, width_type=0, height_type=0, header=True, height=0)`

| 파라미터 | 기본값 | 설명 |
|---------|--------|------|
| `width_type` | 0 | 너비 기준: 0=단에 맞춤, 1=문단에 맞춤, 2=임의값 |
| `height_type` | 0 | 높이 기준: 0=자동, 1=임의값 |
| `treat_as_char` | True | 글자처럼 취급 (표준 보고서는 True) |
| `header` | True | 1행을 제목행으로 설정 |

### 데이터로 표 생성 (리스트/DataFrame)

```python
# ⚠ table_from_data 기본값 주의:
#   treat_as_char=False (기본) → 대부분 True 필요. 단, 1페이지 초과 예상 대형 표는 False 유지
#   index=True (기본) → 자동 인덱스 열(0,1,2...)이 첫 열에 추가됨. 불필요 시 index=False
#   header_bold=True (기본) → 1행 텍스트 굵게 처리

# 시그니처: table_from_data(data, transpose=False, header0="", treat_as_char=False,
#                             header=True, index=True, cell_fill=False, header_bold=True)

# 리스트로 생성
data = [
    ["구분", "2023", "2024", "증감"],
    ["매출", "100", "120", "+20%"],
    ["영업이익", "15", "18", "+20%"],
]
hwp.table_from_data(data, header=True, treat_as_char=True, index=False)

# pandas DataFrame으로 생성
import pandas as pd
df = pd.DataFrame({
    "구분": ["매출", "영업이익"],
    "2023": [100, 15],
    "2024": [120, 18],
})
hwp.table_from_data(df, header=True, treat_as_char=True, index=False)

# 헤더 배경색 함께 지정
hwp.table_from_data(df, header=True, treat_as_char=True, index=False,
                    cell_fill=(200, 220, 240))  # cell_fill: RGB 튜플 또는 True(기본 회색)

# 1페이지 초과 예상 대형 표 (treat_as_char=False 유지)
hwp.table_from_data(large_df, header=True, treat_as_char=False, index=False)
```

---

## A-1. 표 기본 스타일 (기획 단계에서 사용자에게 안내)

**기본 적용 항목** (기획 단계에서 안내, 오버라이드 가능):

| 항목 | 기본값 | 오버라이드 |
|------|--------|---------|
| 헤더 볼드 | `header_bold=True` | `False` |
| 헤더 배경 | `cell_fill=True` — 연 회색(#D9D9D9) | RGB 튜플 또는 `False` |
| 행 높이 균등화 | **요청 시만** | — |
| 열 너비 비율 | **요청 시만** — 텍스트 길이 기반 자동 조정 | 수동 지정 가능 |

**표준 생성 패턴 (DataFrame 기준)**:

```python
import pandas as pd

# 표 생성 (헤더 볼드 + 연 회색 배경) — 기본 패턴
hwp.table_from_data(df, header=True, treat_as_char=True, index=False,
                    cell_fill=True, header_bold=True)

# 전체 셀 가운데 정렬 (가로+세로) — 기본 적용
if hwp.is_cell():
    num_rows, num_cols = len(df) + 1, len(df.columns)
    for r in range(1, num_rows + 1):
        for c in range(num_cols):
            hwp.goto_addr(f"{chr(ord('A') + c)}{r}")
            hwp.TableCellAlignCenterCenter()

# G3 검증: 표 탈출
if hwp.is_cell():
    hwp.MoveParentList()
    hwp.MoveDocEnd()

# ── 요청 시만 적용 ──

# 행 높이 균등화 (요청 시)
# ⛔ TableDistributeCellHeight() — HAction 비활성화 → set_row_height 반복으로 대체
num_rows = len(df) + 1  # 헤더 행 포함
for r in range(1, num_rows + 1):
    hwp.goto_addr(f"A{r}")
    hwp.set_row_height(8, as_='mm')

# 열 너비 비율 조정 (요청 시)
# 한글 2배 가중치 문자 폭 기반 비율 계산
def text_width(s):
    return sum(2 if ord(c) > 127 else 1 for c in str(s))

col_widths = [max(text_width(col), *(text_width(v) for v in df[col]))
              for col in df.columns]
hwp.set_col_width(col_widths)  # ratio 방식 (표 전체 너비 내에서 비율 분배)

# 4. G3 검증: 표 탈출
if hwp.is_cell():
    hwp.MoveParentList()
    hwp.MoveDocEnd()
```

---

## B. 셀 탐색/이동

### goto_addr (핵심 이동 메서드)

```python
# n번째 표로 이동 (0-based, 음수 지원)
hwp.get_into_nth_table(0)       # 첫 번째 표
hwp.get_into_nth_table(-1)      # 마지막 표

# 셀 주소로 이동
hwp.goto_addr("A1")             # 1행 1열
hwp.goto_addr("B3")             # 3행 2열
hwp.goto_addr("C1", select_cell=True)  # 셀 선택

# 현재 셀 주소 확인
addr = hwp.get_cell_addr()      # "A1"
addr_t = hwp.get_cell_addr(as_='tuple')  # (0, 0)
```

### Run 기반 셀 이동

```python
hwp.TableLeftCell()              # 왼쪽 셀
hwp.TableRightCell()             # 오른쪽 셀
hwp.TableUpperCell()             # 위 셀
hwp.TableLowerCell()             # 아래 셀
hwp.TableColBegin()              # 행의 첫 셀
hwp.TableColEnd()                # 행의 끝 셀
hwp.TableColPageUp()             # 열의 첫 셀
hwp.TableColPageDown()           # 열의 끝 셀
hwp.table_to_bottom()            # 마지막 셀
```

---

## C. 셀 내용 입력

### 순차 입력 패턴 (goto_addr 반복)

```python
# 표에 진입
hwp.get_into_nth_table(0)

# 데이터 정의
data = [
    ["구분", "2023", "2024", "증감"],
    ["매출", "100", "120", "+20%"],
    ["영업이익", "15", "18", "+20%"],
    ["순이익", "10", "12", "+20%"],
]

# 셀 순회하며 입력 (⚠ 최대 Z열=26열까지만 유효. 초과 시 아래 배치 최적화 패턴의 col_addr() 사용)
for row_idx, row in enumerate(data):
    for col_idx, value in enumerate(row):
        col_letter = chr(ord('A') + col_idx)
        addr = f"{col_letter}{row_idx + 1}"
        hwp.goto_addr(addr)
        hwp.insert_text(str(value))

print("데이터 입력 완료")
```

### 배치 입력 최적화 (대량 데이터)

```python
hwp.get_into_nth_table(0)

# 열 주소 생성 헬퍼
def col_addr(col_idx):
    """0-based 열 인덱스 → 열 문자 (A, B, ..., Z, AA, ...)"""
    result = ""
    while col_idx >= 0:
        result = chr(ord('A') + col_idx % 26) + result
        col_idx = col_idx // 26 - 1
    return result

# 대량 데이터 입력
for r, row in enumerate(data):
    for c, val in enumerate(row):
        hwp.goto_addr(f"{col_addr(c)}{r + 1}")
        hwp.insert_text(str(val))
```

---

## D. 행/열 조작

### 행 추가/삭제

```python
# 현재 행 아래에 행 추가
hwp.TableAppendRow()     # 반환값: True ✓

# 행 삭제 (현재 행)
hwp.TableSubtractRow()   # 반환값: True ✓
```

### 열 삭제 / 열 추가

```python
# 열 삭제 — 현재 열 전체 선택 후 삭제
hwp.goto_addr("C1")            # 삭제할 열의 임의 셀로 이동
hwp.TableCellBlockCol()        # 열 전체 블록 선택
hwp.TableDeleteCell(remain_cell=False)  # 삭제 (반환값: True ✓)

# 열 추가 — ⛔ pyhwpx 미지원
# HAction.Run("TableInsertCell") → False (HAction 비활성화)
# 대안: 필요한 열 수로 표를 처음부터 재생성
```

### 셀 합치기/나누기

```python
# 셀 블록 선택 후 합치기
hwp.goto_addr("A1", select_cell=True)
hwp.TableCellBlock()
# ... 셀 범위 확장 ...
hwp.TableMergeCell()

# 셀 나누기
hwp.goto_addr("A1")
hwp.TableSplitCell()  # 다이얼로그
```

### 표 병합/분할

```python
hwp.TableMergeTable()   # 현재 표 아래에 다음 표 병합
hwp.TableSplitTable()   # 현재 행에서 표 분할
```

### 열 너비/행 높이 균등 분배

```python
# 셀 블록 선택 후
hwp.TableDistributeCellWidth()   # 열 너비 균등
hwp.TableDistributeCellHeight()  # 행 높이 균등
```

---

## E. 셀 크기 조정

### 열 너비

```python
hwp.get_into_nth_table(0)

# 현재 열 너비 확인
width = hwp.get_col_width(as_='mm')
print(f"열 너비: {width}mm")

# 열 너비 설정 (단일 열, mm 단위)
# ⚠ 단일 숫자 입력 시 as_="mm" 필수 (as_="ratio"는 리스트/튜플 전용)
hwp.goto_addr("A1")
hwp.set_col_width(30, as_='mm')    # A열 30mm

# 비율로 여러 열 동시 설정 (리스트 입력 시 as_="ratio" 가능)
hwp.set_col_width([30, 40, 30])                    # 기본 as_='ratio'
hwp.adjust_cellwidth([30, 40, 30], as_='ratio')    # 동일 동작
```

### 행 높이

```python
height = hwp.get_row_height(as_='mm')
hwp.set_row_height(8, as_='mm')    # 8mm
```

### 표 전체 크기

```python
# 표 너비 확인/설정
w = hwp.get_table_width(as_='mm')
hwp.set_table_width(170, as_='mm')

# 표 높이 확인
h = hwp.get_table_height(as_='mm')
```

---

## F. 셀 서식

### 배경색 채우기

```python
# 단일 셀 선택 후 채우기
hwp.goto_addr("A1", select_cell=True)
hwp.cell_fill((200, 220, 240))     # 연한 파란색

# 행 전체 선택 후 채우기 (헤더 행)
hwp.goto_addr("A1")
hwp.TableCellBlockRow()            # 행 전체 선택
hwp.cell_fill((200, 220, 240))
```

### 그라데이션

```python
hwp.gradation_on_cell(
    color_list=[(200, 220, 240), (255, 255, 255)],
    grad_type='Linear',
    angle=90
)
```

### 셀 정렬 (9방향)

```python
# 셀 블록 선택 후 정렬
hwp.TableCellAlignCenterCenter()   # 가운데 가운데
hwp.TableCellAlignLeftTop()        # 왼쪽 위
hwp.TableCellAlignRightCenter()    # 오른쪽 가운데
```

| 메서드 | 수평 | 수직 |
|--------|------|------|
| `TableCellAlignLeftTop()` | 왼쪽 | 위 |
| `TableCellAlignLeftCenter()` | 왼쪽 | 가운데 |
| `TableCellAlignLeftBottom()` | 왼쪽 | 아래 |
| `TableCellAlignCenterTop()` | 가운데 | 위 |
| `TableCellAlignCenterCenter()` | 가운데 | 가운데 |
| `TableCellAlignCenterBottom()` | 가운데 | 아래 |
| `TableCellAlignRightTop()` | 오른쪽 | 위 |
| `TableCellAlignRightCenter()` | 오른쪽 | 가운데 |
| `TableCellAlignRightBottom()` | 오른쪽 | 아래 |

### 테두리

```python
# 셀 블록 선택 후
hwp.TableCellBorderAll()           # 모든 테두리
hwp.TableCellBorderNo()            # 테두리 없음
hwp.TableCellBorderOutside()       # 바깥만
hwp.TableCellBorderInside()        # 안쪽만
```

### 셀 여백

```python
# 셀 여백 확인
margin = hwp.get_cell_margin(as_='mm')
print(margin)  # {'left': 1.8, 'right': 1.8, 'top': 0.5, 'bottom': 0.5}

# 셀 여백 설정
hwp.set_cell_margin(left=2, right=2, top=1, bottom=1, as_='mm')
```

---

## G. 표 바깥 여백

```python
# 조회
margin = hwp.get_table_outside_margin(as_='mm')
print(margin)  # {'left': 0, 'right': 0, 'top': 0, 'bottom': 0}

# 설정
hwp.set_table_outside_margin(left=0, right=0, top=3, bottom=3, as_='mm')
```

---

## H. 헤더 행 서식 패턴

```python
hwp.get_into_nth_table(0)

# 1. 헤더 행 전체 선택
hwp.goto_addr("A1")
hwp.TableCellBlockRow()

# 2. 배경색
hwp.cell_fill((200, 220, 240))     # 연한 파란색

# 3. 글자 서식 (볼드 + 가운데)
hwp.set_font(Bold=True)
hwp.TableCellAlignCenterCenter()

# 4. 헤더 텍스트 입력
headers = ["구분", "2023", "2024", "증감"]
for i, h in enumerate(headers):
    col = chr(ord('A') + i)
    hwp.goto_addr(f"{col}1")
    hwp.insert_text(h)
```

---

## I. DataFrame 연동

### 표 → DataFrame

```python
# 시그니처: table_to_df(n="", cols=0)
# n: 표 인덱스(0-based 정수) 또는 ""(현재 캐럿 위치)
# cols: 칼럼명으로 사용할 행 인덱스(0-based). 기본 0 = 첫 행을 칼럼명으로

# 현재 표에서 DataFrame 생성 (첫 행 → 칼럼명)
hwp.get_into_nth_table(0)
df = hwp.table_to_df()
print(df)

# 문서 첫 번째 표, 3행(인덱스 2)을 칼럼명으로 사용
df = hwp.table_to_df(0, cols=2)
```

### 표 → CSV

```python
# 시그니처: table_to_csv(n="", filename="result.csv", encoding="utf-8", startrow=0)
# ⚠ encoding 기본값: "utf-8" (한글 포함 시 "utf-8-sig" 명시 필요)
# n: 표 인덱스(0-based 정수) 또는 ""(현재 캐럿 위치)

hwp.get_into_nth_table(0)
hwp.table_to_csv(0, "C:/output/table.csv", encoding='utf-8-sig')

# 현재 캐럿이 표 안에 있을 때 (n 생략 또는 n="" 사용)
hwp.table_to_csv("", "C:/output/table.csv", encoding='utf-8-sig')
```

---

## J. 캡션 + 출처 통합 패턴

보고서에서 표 + 캡션 + 출처를 작성하는 전체 패턴.

```python
def ss(hwp, name):
    for _ in range(3): hwp.set_style(name)  # HWP 스타일 버그 대응: 3번 연타

# 1. 캡션 입력 (표 위)
ss(hwp, "바탕글")
hwp.set_para(AlignType=3)            # 가운데 정렬
hwp.set_font(Bold=True, Height=10)
hwp.insert_text("<표 1-1> 글로벌 반도체 시장 규모")
hwp.BreakPara()

# 2. (단위 표기 - 필요시)
hwp.set_font(Bold=False, Height=9)
hwp.set_para(AlignType=2)            # 오른쪽 정렬
hwp.insert_text("(단위: 억 달러, %)")
hwp.BreakPara()

# 3. 표 생성 ★ treat_as_char=True
hwp.create_table(rows=4, cols=4, treat_as_char=True)

# 4. 헤더 입력
headers = ["구분", "2022", "2023", "증감률"]
for i, h in enumerate(headers):
    hwp.goto_addr(f"{chr(65+i)}1")
    hwp.insert_text(h)

# 5. 헤더 서식
hwp.goto_addr("A1")
hwp.TableCellBlockRow()
hwp.cell_fill((200, 220, 240))
hwp.set_font(Bold=True)
hwp.TableCellAlignCenterCenter()

# 6. 데이터 입력
data = [
    ["메모리", "1,580", "1,298", "-17.8"],
    ["로직", "1,875", "1,920", "+2.4"],
    ["합계", "3,455", "3,218", "-6.9"],
]
for r, row in enumerate(data):
    for c, val in enumerate(row):
        hwp.goto_addr(f"{chr(65+c)}{r+2}")
        hwp.insert_text(val)

# 7. 표 탈출 ★
hwp.MoveParentList()
hwp.MoveDocEnd()

# 8. ★ 탈출 검증 ★
assert not hwp.is_cell(), "표 탈출 실패!"

# 9. 출처 입력
hwp.BreakPara()
hwp.set_font(Bold=False, Height=9)
hwp.set_para(AlignType=1)            # 왼쪽 정렬
hwp.insert_text("자료: WSTS(2024), World Semiconductor Trade Statistics")
hwp.BreakPara()

# 10. 본문 스타일 복귀
ss(hwp, "바탕글")
```

---

## K. 표 탈출 패턴 ★

```python
# 방법 1: MoveParentList (권장)
hwp.MoveParentList()
hwp.MoveDocEnd()

# 방법 2: CloseEx
hwp.Run("CloseEx")

# ⛔ set_pos(0, hwp.get_pos()[1]+1, 0) 패턴 금지
# 표 내부에서 get_pos()는 표 내부 좌표를 반환하므로 본문 이동에 신뢰 불가

# ★ 반드시 검증 ★
if hwp.is_cell():
    print("경고: 아직 표 안에 있음! 재시도")
    hwp.MoveParentList()
    hwp.MoveDocEnd()
```

---

## L. 블록 계산식 대안

HWP 블록 계산식 대신 Python으로 계산 후 결과 입력.

```python
# Python으로 계산
values = [100, 120, 150, 80]
total = sum(values)
avg = total / len(values)

# 결과 입력
hwp.goto_addr("B5")  # 합계 셀
hwp.insert_text(f"{total:,}")
hwp.goto_addr("B6")  # 평균 셀
hwp.insert_text(f"{avg:,.1f}")
```

---

## 참조

- API 상세: `references/pyhwpx-core-api.md` (3. 표 메서드)
- Run 메서드: `references/pyhwpx-run-api.md` (11. 표 작업)
- ParamHelpers: `references/pyhwpx-ctrl-api.md` (HwpLineType, HwpLineWidth)
