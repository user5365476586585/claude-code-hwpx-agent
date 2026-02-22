# HWP 페이지 레이아웃 (/hwpx-page)

pyhwpx로 편집 용지/머리말/꼬리말/쪽번호/구역/단을 설정하는 skill.

사용자 요청: $ARGUMENTS

---

## A. 편집 용지 (PageDef)

### 현재 쪽 설정 조회

```python
# ⚠ as_="eng" 필수: 기본(as_="kor")은 한글 키("위쪽","왼쪽"...) 반환 → 영문 키 접근 시 KeyError
pagedef = hwp.get_pagedef_as_dict(as_="eng")
print(pagedef)
# {'PaperWidth': 210.0, 'PaperHeight': 297.0, 'Landscape': 1,
#  'GutterType': 0, 'TopMargin': 20.0, 'HeaderLen': 15.0,
#  'LeftMargin': 30.0, 'GutterLen': 0.0, 'RightMargin': 30.0,
#  'FooterLen': 15.0, 'BottomMargin': 15.0}
# Landscape: 0=가로(landscape), 1=세로(portrait)
```

### 쪽 설정 변경

```python
pagedef = hwp.get_pagedef_as_dict(as_="eng")

# 여백 변경 (mm)
pagedef['TopMargin'] = 20
pagedef['BottomMargin'] = 15
pagedef['LeftMargin'] = 20
pagedef['RightMargin'] = 20
pagedef['HeaderLen'] = 15
pagedef['FooterLen'] = 15

hwp.set_pagedef(pagedef)
# apply 옵션: "cur"=현재구역(기본), "all"=모든구역, "new"=새구역부터
# hwp.set_pagedef(pagedef, apply="all")
```

### 용지 크기/방향 변경

```python
pagedef = hwp.get_pagedef_as_dict(as_="eng")

# A4 가로 (landscape)
pagedef['PaperWidth'] = 297
pagedef['PaperHeight'] = 210
pagedef['Landscape'] = 0        # ⚠ 0=가로(landscape), 1=세로(portrait)

# B5 세로 (portrait)
# pagedef['PaperWidth'] = 176
# pagedef['PaperHeight'] = 250
# pagedef['Landscape'] = 1

hwp.set_pagedef(pagedef)
```

### 용지 크기 참조

| 용지 | 가로 (mm) | 세로 (mm) |
|------|----------|----------|
| A4 | 210 | 297 |
| A3 | 297 | 420 |
| B5 | 176 | 250 |
| B4 | 250 | 354 |
| Letter | 216 | 279 |
| Legal | 216 | 356 |

### 공문서 기본 여백 (mm)

| 항목 | 값 |
|------|-----|
| TopMargin | 20 |
| BottomMargin | 15 |
| LeftMargin | 20 |
| RightMargin | 20 |
| HeaderLen | 15 |
| FooterLen | 15 |
| GutterLen | 0 |

### 일반 보고서 여백 참고값 (mm)

| 항목 | 값 |
|------|-----|
| TopMargin | 25~30 |
| BottomMargin | 15~20 |
| LeftMargin | 25~30 |
| RightMargin | 20~25 |

---

## B. 쪽/구역/단 나누기

```python
# 쪽 나누기 (Ctrl+Enter)
hwp.BreakPage()

# 구역 나누기 (Shift+Alt+Enter)
# → 새 구역은 독립적 쪽 설정 가능
hwp.BreakSection()

# 단 나누기 (Ctrl+Shift+Enter)
hwp.BreakColumn()

# 단 정의 삽입 (Ctrl+Alt+Enter)
hwp.BreakColDef()
```

---

## C. 머리말/꼬리말

⚠ `HAction.Execute("InsertHeader/Footer")` → `IsActionEnable = False` (비활성화).
**`insert_ctrl` 방식만 작동 확인.**

### insert_ctrl 기반 머리말/꼬리말 생성

```python
# === 꼬리말 생성 (쪽번호) ===
# insert_ctrl("foot") → 삽입 + 자동으로 편집 모드 진입
pset = hwp.HParameterSet.HHeaderFooter
hwp.HAction.GetDefault("InsertFooter", pset.HSet)
hwp.insert_ctrl("foot", pset.HSet)   # 편집 모드 자동 진입

hwp.ParagraphShapeAlignCenter()
hwp.InsertPageNum()
hwp.Run("CloseEx")                   # 편집 모드 종료
```

```python
# === 머리말 생성 (텍스트) ===
pset = hwp.HParameterSet.HHeaderFooter
hwp.HAction.GetDefault("InsertHeader", pset.HSet)
hwp.insert_ctrl("head", pset.HSet)   # 편집 모드 자동 진입

hwp.set_font(Height=9)               # 9pt
hwp.ParagraphShapeAlignCenter()
hwp.insert_text("보고서 제목")
hwp.Run("CloseEx")                   # 편집 모드 종료
```

### 머리말/꼬리말 ctrl 찾기

```python
# UserDesc: "머리말(양쪽)" 형태 → "머리말" in c.UserDesc 로 필터
# ⚠ c.UserDesc == "머리말" 은 불일치 (실제: "머리말(양쪽)")
headers = [c for c in hwp.ctrl_list if "머리말" in c.UserDesc]
footers = [c for c in hwp.ctrl_list if "꼬리말" in c.UserDesc]
```

### 머리말/꼬리말 수정

```python
# 기존 삭제 후 재생성 권장
# (HeaderFooterModify → IsActionEnable=False 비활성화)
headers = [c for c in hwp.ctrl_list if "머리말" in c.UserDesc]
if headers:
    hwp.delete_ctrl(headers[0])     # 삭제
# 이후 위 insert_ctrl("head") 패턴으로 재생성
```

### 머리말/꼬리말 삭제

```python
headers = [c for c in hwp.ctrl_list if "머리말" in c.UserDesc]
for h in headers:
    hwp.delete_ctrl(h)
```

---

## D. 쪽 번호

### 쪽 번호 삽입 (본문 내)

```python
# 본문 캐럿 위치에 쪽 번호 코드 삽입
hwp.InsertPageNum()
```

### 쪽 번호 위치 설정 (문서 전체)

```python
# 문서 전체에 쪽번호 삽입 (기본: 하단 가운데, 아라비아 숫자, 줄표 포함)
hwp.page_num_pos()

# 위치/서식/시작번호 지정
hwp.page_num_pos(
    position="BottomCenter",   # TopLeft/TopCenter/TopRight/BottomLeft/BottomCenter/BottomRight
                               # InsideTop/OutsideTop/InsideBottom/OutsideBottom/None
    number_format="Digit",     # Digit/CircledDigit/RomanCapital/RomanSmall/LatinCapital
                               # HangulSyllable/Ideograph/DecagonCircle/DecagonCircleHanja
    global_start=1,            # 시작번호 (기본 1)
    side_char=True,            # 줄표(-) 삽입 여부
)
```

⚠ `hwp.page_num_pos()` 는 대화상자가 아닌 직접 실행 메서드. 파라미터 없이 호출하면 하단 가운데 아라비아 숫자로 즉시 삽입.

### 꼬리말에 쪽 번호 넣기 (권장 패턴)

```python
# 위 C절의 "꼬리말 생성 (쪽번호)" 패턴 참조
# 1. InsertFooter → 2. AlignCenter → 3. InsertPageNum → 4. CloseEx
```

---

## E. 장 표지 생성 패턴

```python
# 장 표지: 쪽 나누기 → 빈 줄 → 제목 → 쪽 나누기
hwp.BreakPage()

# 빈 줄 (10~12줄 → 페이지 중간 정도)
for _ in range(10):
    hwp.BreakPara()

# 제목 서식
hwp.set_para(AlignType=3)                    # 가운데 정렬
hwp.set_font(Height=20, Bold=True)            # 20pt 굵게

# 제목 입력
hwp.insert_text("제2장 시장 동향")
hwp.BreakPara()

# 부제 (선택)
hwp.set_font(Height=14, Bold=False)
hwp.insert_text("Market Trends")
hwp.BreakPara()

# 다음 페이지로
hwp.BreakPage()

# 본문 서식 복귀 (⚠ set_style 3번 연타 필수 — HWP 버그 대응)
for _ in range(3): hwp.set_style("바탕글")
```

---

## F. 페이지 이미지 생성

```python
# 현재 캐럿이 있는 페이지를 이미지로
hwp.create_page_image("C:/output/current.bmp", pgno=0, resolution=300)

# 특정 페이지 (1-based)
hwp.create_page_image("C:/output/page1.bmp", pgno=1, resolution=300)

# 전체 페이지 이미지 (기본값 pgno=-1)
# → 파일명 "img.jpg" 지정 시 "img001.jpg", "img002.jpg" ... 로 저장됨
hwp.create_page_image("C:/output/all.bmp")   # pgno=-1 기본값
hwp.create_page_image("C:/output/all.bmp", pgno=-1, resolution=300)
```

pgno 값 정리:
- `pgno=0`: 현재 캐럿 페이지
- `pgno=1` ~ `pgno=n`: 해당 페이지 (1-based)
- `pgno=-1` (기본값): 전체 페이지 → 파일명에 순번 자동 부여

---

## G. 빈 페이지 확인

```python
# 특정 페이지가 비어있는지
if hwp.is_empty_page(pgno=3):
    print("4페이지가 비어있음")

# 현재 페이지 (-1)
if hwp.is_empty_page(pgno=-1):
    print("현재 페이지 비어있음")
```

---

## H. 구역별 페이지 설정

```python
# 1. 구역 나누기
hwp.BreakSection()

# 2. 새 구역에서 독립적 용지 설정
pagedef = hwp.get_pagedef_as_dict(as_="eng")
pagedef['Landscape'] = 0    # 0=가로(landscape)
hwp.set_pagedef(pagedef)

# 3. 다시 구역 나누기로 원래 설정 복귀
hwp.BreakSection()
pagedef['Landscape'] = 1    # 1=세로(portrait) 복귀
hwp.set_pagedef(pagedef)
```

---

## 참조

- API 상세: `references/pyhwpx-core-api.md` (12. 페이지 메서드)
- Run 메서드: `references/pyhwpx-run-api.md` (1. 텍스트/단락 분리, 14. 머리말/꼬리말)
- 단위 변환: `references/pyhwpx-unit-conversion.md`
