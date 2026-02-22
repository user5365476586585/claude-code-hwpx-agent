# pyhwpx 단위 변환 Reference

---

## 단위 관계

```
1 inch = 72 point = 7200 HwpUnit
1 mm   = 283.46... HwpUnit (7200 / 25.4)
1 pt   = 100 HwpUnit
```

- HwpUnit: HWP 내부 단위. 대부분의 COM API 파라미터에서 사용.
- 많은 pyhwpx 메서드에서 `as_='mm'` 파라미터로 자동 변환 제공.
- `set_font(Height=...)` 는 **pt 직접 입력** (내부에서 `Height × 100` → HwpUnit 자동 변환). `set_font(Height=12)` = 12pt.

---

## 변환 메서드

| 변환 | 메서드 | 타입 |
|------|--------|------|
| HwpUnit → Point | `hwp.HwpUnitToPoint(hwpunit)` | method (core.py) |
| HwpUnit → Inch | `hwp.HwpUnitToInch(hwpunit)` | method (core.py) |
| Point → HwpUnit | `hwp.PointToHwpUnit(point)` | method (core.py) |
| Inch → HwpUnit | `hwp.InchToHwpUnit(inch)` | method (core.py) |
| mm → HwpUnit | `hwp.MiliToHwpUnit(mili)` | method (param_helpers.py → hwp COM) |
| HwpUnit → mm | `hwp.HwpUnitToMili(hwpunit)` | method (param_helpers.py) |
| HwpUnit → mm | `hwp.hwp_unit_to_mili(hwpunit)` | staticmethod (param_helpers.py) |

⚠ `MiliToHwpUnit` / `HwpUnitToMili`는 core.py가 아닌 **param_helpers.py**에 정의됨. `Hwp` 클래스는 ParamHelpers를 상속하므로 `hwp.MiliToHwpUnit()` 으로 호출 가능.

---

## 변환 수식

```python
# HwpUnit ↔ mm
hwpunit_to_mm = lambda hu: round(hu / 7200 * 25.4, 2)
mm_to_hwpunit = lambda mm: int(mm * 7200 / 25.4)

# HwpUnit ↔ pt
hwpunit_to_pt = lambda hu: hu / 100
pt_to_hwpunit = lambda pt: int(pt * 100)

# HwpUnit ↔ inch
hwpunit_to_inch = lambda hu: hu / 7200
inch_to_hwpunit = lambda inch: int(inch * 7200)
```

---

## set_font Height 참조값

⚠ **`set_font(Height=...)` 는 pt 직접 입력** (내부: `Height × 100` → HwpUnit 자동 변환)
- 올바른 사용: `set_font(Height=12)` → 12pt
- 잘못된 사용: `set_font(Height=1200)` → 1200pt (비정상적으로 큰 글자)

| 글자 크기 | Height (pt 직접 입력) |
|----------|----------------------|
| 8pt | 8 |
| 9pt | 9 |
| 10pt | 10 |
| 11pt | 11 |
| 12pt | 12 |
| 14pt | 14 |
| 16pt | 16 |
| 18pt | 18 |
| 20pt | 20 |
| 22pt | 22 |
| 24pt | 24 |
| 28pt | 28 |
| 36pt | 36 |

---

## 용지 크기 (mm)

| 용지 | 가로 (mm) | 세로 (mm) | 가로 (HwpUnit) | 세로 (HwpUnit) |
|------|----------|----------|---------------|---------------|
| A4 | 210 | 297 | 59528 | 84189 |
| A3 | 297 | 420 | 84189 | 119055 |
| B5 | 176 | 250 | 49890 | 70866 |
| B4 | 250 | 354 | 70866 | 100346 |
| Letter | 216 | 279 | 61228 | 79087 |
| Legal | 216 | 356 | 61228 | 100913 |

---

## 공문서 표준 여백 (mm)

| 항목 | 값 (mm) | HwpUnit |
|------|---------|---------|
| 위 (TopMargin) | 20 | 5669 |
| 아래 (BottomMargin) | 15 | 4252 |
| 왼쪽 (LeftMargin) | 20 | 5669 |
| 오른쪽 (RightMargin) | 20 | 5669 |
| 머리말 (HeaderLen) | 15 | 4252 |
| 꼬리말 (FooterLen) | 15 | 4252 |
| 제본 (GutterLen) | 0 | 0 |

### 일반 보고서 여백 참고값

| 항목 | 값 (mm) |
|------|---------|
| 위 | 25~30 |
| 아래 | 15~20 |
| 왼쪽 | 25~30 |
| 오른쪽 | 20~25 |
| 머리말 | 10~15 |
| 꼬리말 | 10~15 |

---

## as_ 파라미터 지원 메서드

다음 메서드들은 `as_` 파라미터로 단위를 직접 지정 가능:

| 메서드 | 지원 단위 |
|--------|----------|
| `get_table_width/height()` | mm, hwpunit, point, inch |
| `set_table_width()` | mm, hwpunit, point, inch |
| `get_col_width()` / `set_col_width()` | mm, hwpunit, point, inch |
| `get_row_height()` / `set_row_height()` | mm, hwpunit, point, inch |
| `adjust_cellwidth()` | ratio, mm |
| `get_cell_margin()` / `set_cell_margin()` | mm |
| `get_table_outside_margin()` / `set_table_outside_margin()` | mm |
| `get_pagedef_as_dict(as_='eng')` | mm (영문 키). 기본 `as_='kor'` → 한글 키("위쪽","왼쪽"...). Landscape/GutterType은 단위변환 없는 정수 |
| `resize_image(unit='mm')` | mm(기본) 또는 hwpunit. `unit='mm'` / `unit='hwpunit'` |

---

## 변환 예시

```python
from pyhwpx import Hwp
hwp = Hwp()

# mm → HwpUnit → set_pagedef
margin_mm = 30
margin_hu = hwp.MiliToHwpUnit(margin_mm)  # 8504

# set_font: pt 직접 입력 (내부에서 ×100 HwpUnit 자동 변환)
hwp.set_font(Height=12)   # 12pt → 내부적으로 1200 HwpUnit

# 현재 표 너비를 mm로 확인
width_mm = hwp.get_table_width(as_='mm')
print(f"표 너비: {width_mm}mm")
```
