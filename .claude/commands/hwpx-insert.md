# HWP 개체/필드 삽입 (/hwpx-insert)

pyhwpx로 그림/필드/각주/미주/책갈피/도형/캡션/특수문자 등을 삽입하는 skill.

사용자 요청: $ARGUMENTS

---

## ⛔ 핵심 규칙

1. **그림 글자처럼 취급 필수**: `insert_picture(treat_as_char=True)` 기본 유지
2. **필드 작업 전 존재 확인**: `hwp.field_exist(name)` 으로 확인 후 작업

---

## A. 그림 삽입

### 기본 삽입

```python
# 기본 (글자처럼 취급, 원본 크기, 문서에 포함) — 삽입 후 가운데 정렬 기본
# sizeoption 기본값 = 0 (원본 크기)
ctrl = hwp.insert_picture("C:/img/chart.png", treat_as_char=True)
hwp.ParagraphShapeAlignCenter()  # 그림 단락 가운데 정렬 (기본 적용)

# 크기 지정 (mm)
ctrl = hwp.insert_picture("C:/img/photo.jpg",
    treat_as_char=True,
    width=100, height=80,
    sizeoption=1         # 1=지정 크기
)

# 셀 크기에 맞추기 (표 안에서)
ctrl = hwp.insert_picture("C:/img/icon.png",
    treat_as_char=True,
    sizeoption=2         # 2=셀 크기
)

# 셀 크기에 맞추되 비율 유지
ctrl = hwp.insert_picture("C:/img/photo.jpg",
    treat_as_char=True,
    sizeoption=3         # 3=셀 비율 유지
)
```

### sizeoption 값

| 값 | 설명 |
|----|------|
| 0 | 원본 크기 (기본값) |
| 1 | 지정 크기 (width, height 필수). 셀 안에서는 셀 너비에 자동 맞춤 |
| 2 | 셀 크기에 맞춤 (종횡비 무시). ⚠ 셀 밖이면 원본 크기로 삽입됨 |
| 3 | 셀 크기에 맞추되 비율 유지. ⚠ 셀 밖이면 원본 크기로 삽입됨 |

⚠ **소스 주의**: `insert_picture` docstring에는 "기본값 2"로 잘못 기재되어 있으나, 실제 Python 시그니처는 `sizeoption: int = 0`. 올바른 기본값은 **0 (원본 크기)**.

### 배경 이미지 (셀)

```python
hwp.insert_background_picture("C:/img/bg.png",
    border_type='SelectedCell',
    filloption=5,     # 크기 옵션
    embedded=True
)
```

### 이미지 정보/저장

```python
# 이미지 정보
info = hwp.get_image_info()
print(info)  # {'name': 'image1.png', 'size': [800, 600]}

# 크기 조정
hwp.resize_image(80, 60)          # unit='mm' 기본값

# 모든 이미지 추출
hwp.save_all_pictures("C:/output/images/")
```

---

## B. 필드 (누름틀)

### 필드 생성

```python
# 빈 필드 생성
hwp.create_field("이름", direction="이름을 입력하세요", memo="성명 필드")
hwp.create_field("날짜", direction="날짜 입력")
hwp.create_field("부서")
```

### 필드 내용 조회/설정

```python
# 단일 필드
name = hwp.get_field_text("이름")
hwp.put_field_text("이름", "홍길동")
hwp.put_field_text("날짜", "2026-02-22")

# 여러 필드 한 번에
hwp.put_field_text(["이름", "날짜", "부서"], ["홍길동", "2026-02-22", "기획팀"])
```

### 필드 목록/확인

```python
# 모든 필드명
fields = hwp.get_field_list(number=1, option=0)
print(fields)

# 필드 존재 확인
if hwp.field_exist("이름"):
    print("이름 필드 존재")

# 모든 필드→딕셔너리 (반환: defaultdict(list) — 값은 항상 list)
field_dict = hwp.fields_to_dict()
print(field_dict)  # {'이름': ['홍길동'], '날짜': ['2026-02-22'], ...}
# ⚠ 값 접근 시 인덱스 필요: field_dict['이름'][0]
# 동일명 필드 여러 개: field_dict['이름'] = ['홍길동', '이순신']
```

### 필드 관리

```python
# 필드명 변경
hwp.rename_field("이름", "성명")

# 현재 필드명 확인
name = hwp.get_cur_field_name()

# 필드 삭제 (내용은 유지)
hwp.DeleteField()

# 필드로 이동
hwp.move_to_field("이름")
```

### 필드 일괄 처리 (템플릿 문서)

```python
# 템플릿 문서 열기
hwp.open("C:/templates/contract.hwpx")

# 데이터 매핑
data = {
    "이름": "홍길동",
    "주소": "서울시 강남구",
    "날짜": "2026년 2월 22일",
    "금액": "10,000,000원",
}

# 일괄 입력
for field_name, value in data.items():
    if hwp.field_exist(field_name):
        hwp.put_field_text(field_name, value)
    else:
        print(f"경고: 필드 '{field_name}' 없음")

hwp.save_as("C:/output/contract_filled.hwpx")
```

---

## C. 메타태그 (한글2024+)

```python
# 메타태그 목록
tags = hwp.get_metatag_list(1, 0)

# 메타태그 값 조회/설정
text = hwp.get_metatag_name_text("작성자")
hwp.put_metatag_name_text("작성자", "홍길동")

# 메타태그로 이동
hwp.move_to_metatag("작성자")

# 메타태그명 변경
hwp.rename_metatag("작성자", "담당자")
```

---

## D. 각주/미주

```python
# 각주 삽입 (캐럿 위치에)
hwp.InsertFootnote()
# → 자동으로 각주 편집 모드 진입
hwp.insert_text("각주 내용을 입력합니다.")
hwp.Run("CloseEx")  # 편집 모드 닫기

# 미주 삽입
hwp.InsertEndnote()
hwp.insert_text("미주 내용을 입력합니다.")
hwp.Run("CloseEx")

# 각주/미주 이동
hwp.NoteToNext()   # 다음 각주
hwp.NoteToPrev()   # 이전 각주

# 각주/미주 삭제
hwp.NoteDelete()

# 각주/미주 수정
hwp.NoteModify()   # 편집 모드 진입
```

### 각주 컨트롤 조작

```python
# ⚠ get_ctrl_by_ctrl_id는 내부에서 ctrl.UserDesc == ctrl_id 비교
# → 영문 CtrlID("fn","en") 전달 시 UserDesc("각주","미주")와 불일치 → 빈 리스트
# 반드시 ctrl_list + UserDesc 한국어 필터로 대체:

# 모든 각주 찾기
footnotes = [c for c in hwp.ctrl_list if c.UserDesc == "각주"]
for fn in footnotes:
    print(f"각주: {fn.UserDesc}")

# 모든 미주 찾기
endnotes = [c for c in hwp.ctrl_list if c.UserDesc == "미주"]
```

---

## E. 책갈피

```python
# 하이퍼링크 (책갈피 기반)
# 1. 텍스트 선택
hwp.find("목표 텍스트")
hwp.MoveSelWordEnd()

# 2. 하이퍼링크 추가
hwp.insert_hyperlink("bookmark_name", description="이동할 위치")
```

---

## F. 도형/글상자

### 도형 조작

```python
# ⚠ get_ctrl_by_ctrl_id("gso")는 UserDesc=="gso"를 찾으나 실제 UserDesc는 "그림" → 빈 리스트
# ctrl_list + UserDesc 필터 사용:
shapes = [c for c in hwp.ctrl_list if c.UserDesc == "그림"]

# 도형 선택
if shapes:
    hwp.select_ctrl(shapes[0])

# 도형 정렬
hwp.ShapeObjAlignCenter()     # 가운데 정렬
hwp.ShapeObjAlignLeft()       # 왼쪽 정렬

# 도형 크기 조정
hwp.ShapeObjResizeUp()        # 위로 크기 조정
hwp.ShapeObjResizeDown()      # 아래로

# 도형 순서
hwp.ShapeObjBringToFront()    # 맨 앞으로
hwp.ShapeObjSendToBack()      # 맨 뒤로

# 도형 뒤집기/회전
hwp.ShapeObjHorzFlip()        # 좌우 뒤집기
hwp.ShapeObjVertFlip()        # 상하 뒤집기
hwp.ShapeObjRightAngleRotater()  # 90도 시계 회전

# 그룹
hwp.ShapeObjGroup()           # 그룹
hwp.ShapeObjUngroup()         # 그룹 해제
```

### 텍스트박스

```python
# 도형에 텍스트박스 추가
hwp.ShapeObjAttachTextBox()
hwp.ShapeObjTextBoxEdit()     # 편집 모드 진입
hwp.insert_text("텍스트박스 내용")
hwp.Run("CloseEx")            # 편집 모드 닫기
```

---

## G. 캡션

**기획 단계에서 선택**: 수동 번호 vs 자동 번호 → 사용자에게 확인 후 아래 패턴 선택

| 방식 | 형태 | 특징 |
|------|------|------|
| **자동** | `<표 N>` / `[그림 N]` | HWP 순서 자동 추적. 장 구분 없을 때 |
| **수동** | `<표 chapter-n>` / `[그림 chapter-n]` | 장번호-순번 형태. 장 구분 있을 때 |

장 있을 때: `<표 chapter-N>` (chapter 수동 + N 자동) — 아래 패턴 사용.

### 공통 헬퍼

```python
def _apply_caption_format(hwp, align="center", style=None, font=None, font_size=None, bold=None):
    if style:
        for _ in range(3): hwp.set_style(style)
    {"center": hwp.ParagraphShapeAlignCenter,
     "right":  hwp.ParagraphShapeAlignRight,
     "left":   hwp.ParagraphShapeAlignLeft}.get(align, hwp.ParagraphShapeAlignCenter)()
    kw = {k: v for k, v in [("FaceName", font), ("Height", font_size), ("Bold", bold)] if v is not None}
    if kw: hwp.set_font(**kw)

def _set_table_caption_top(hwp):
    hwp.get_into_nth_table(-1)  # 항상 마지막 표 = 방금 삽입한 표
    param = hwp.HParameterSet.HShapeObject
    hwp.HAction.GetDefault("TablePropertyDialog", param.HSet)
    param.ShapeCaption.Side = hwp.SideType("Top")
    hwp.HAction.Execute("TablePropertyDialog", param.HSet)
    if hwp.is_cell(): hwp.MoveParentList(); hwp.MoveDocEnd()

def _set_figure_caption_bottom(hwp):
    fig_ctrls = [c for c in hwp.ctrl_list if c.UserDesc == "그림"]
    if fig_ctrls:
        hwp.hwp.SetPosBySet(fig_ctrls[-1].GetAnchorPos(0))
        param = hwp.HParameterSet.HShapeObject
        hwp.HAction.GetDefault("TablePropertyDialog", param.HSet)
        param.ShapeCaption.Side = hwp.SideType("Bottom")
        hwp.HAction.Execute("TablePropertyDialog", param.HSet)
    hwp.MoveDocEnd()
```

### 자동 번호 방식 (기본 권장)

```python
def insert_table_caption_auto(hwp, title, chapter=None, align="center", style=None,
                               font=None, font_size=None, bold=None):
    """표 캡션: <표 N> 또는 <표 chapter-N> title — HWP 자동 순서 추적, 위쪽 배치
    chapter 없음: <표 N>
    chapter 있음: <표 chapter-N> — 자동번호("표 N") 삽입 후 커서 이동으로 chapter- 삽입
    """
    hwp.HAction.Run("ShapeObjAttachCaption")
    hwp.SelectAll(); hwp.Delete()
    _apply_caption_format(hwp, align, style, font, font_size, bold)
    # "< " 삽입 → 자동번호("표 N ") → "> title" = "< 표 N > title" (앞뒤 공백 대칭)
    hwp.insert_text("< ")
    hwp.ShapeObjInsertCaptionNum()   # → "표 N " (뒤 공백 포함)
    hwp.insert_text(f"> {title}")
    if chapter is not None:
        # "< 표 " 뒤(4칸: <, 공백, 표, 공백)에 "chapter-" 삽입
        hwp.MoveLineBegin()
        for _ in range(4): hwp.MoveNextChar()
        hwp.insert_text(f"{chapter}-")
    hwp.CloseEx()
    _set_table_caption_top(hwp)

def insert_figure_caption_auto(hwp, title, chapter=None, align="center", style=None,
                                font=None, font_size=None, bold=None):
    """그림 캡션: [ 그림 N ] 또는 [ 그림 chapter-N ] title — HWP 자동 순서 추적, 아래쪽 배치"""
    hwp.HAction.Run("ShapeObjAttachCaption")
    hwp.SelectAll(); hwp.Delete()
    _apply_caption_format(hwp, align, style, font, font_size, bold)
    hwp.insert_text("[ ")
    hwp.ShapeObjInsertCaptionNum()   # → "그림 N " (뒤 공백 포함)
    hwp.insert_text(f"] {title}")
    if chapter is not None:
        hwp.MoveLineBegin()
        for _ in range(4): hwp.MoveNextChar()
        hwp.insert_text(f"{chapter}-")
    hwp.CloseEx()
    _set_figure_caption_bottom(hwp)
```

### 수동 번호 방식 (장번호-순번 필요 시)

```python
def insert_table_caption(hwp, chapter, n, title, align="center", style=None,
                         font=None, font_size=None, bold=None):
    """표 캡션: <표 chapter-n> title, 위쪽 배치"""
    hwp.HAction.Run("ShapeObjAttachCaption")
    hwp.SelectAll(); hwp.Delete()
    _apply_caption_format(hwp, align, style, font, font_size, bold)
    hwp.insert_text(f"<표 {chapter}-{n}> {title}")
    hwp.CloseEx()
    _set_table_caption_top(hwp)

def insert_figure_caption(hwp, chapter, n, title, align="center", style=None,
                          font=None, font_size=None, bold=None):
    """그림 캡션: [그림 chapter-n] title, 아래쪽 배치"""
    hwp.HAction.Run("ShapeObjAttachCaption")
    hwp.SelectAll(); hwp.Delete()
    _apply_caption_format(hwp, align, style, font, font_size, bold)
    hwp.insert_text(f"[그림 {chapter}-{n}] {title}")
    hwp.CloseEx()
    _set_figure_caption_bottom(hwp)
```

### 사용 예시

```python
# 표 (자동 번호)
hwp.table_from_data(df, header=True, treat_as_char=True, index=False, cell_fill=True)
if hwp.is_cell(): hwp.MoveParentList(); hwp.MoveDocEnd()
hwp.BreakPara()
insert_table_caption_auto(hwp, "글로벌 D램 시장 점유율")
hwp.MoveDocEnd(); hwp.BreakPara()

# 그림 (자동 번호) — 삽입 후 가운데 정렬 기본
hwp.insert_picture("img.jpg", treat_as_char=True, width=120, height=90, sizeoption=1)
hwp.ParagraphShapeAlignCenter()
hwp.MoveDocEnd(); hwp.BreakPara()
insert_figure_caption_auto(hwp, "AI 시장 성장 추이")
hwp.MoveDocEnd(); hwp.BreakPara()
```

**주의**:
- `ShapeObjInsertCaptionNum()` 앞에 텍스트 직접 붙이면 중복 발생 (`<표 표 N>`). `<` + `ShapeObjInsertCaptionNum()` + `>` 패턴 사용.
- 캡션 제거: `hwp.ShapeObjDetachCaption()`

---

## H. 특수문자

```python
# 겹침 글자 (원문자)
hwp.compose_chars(Chars='1', CharSize=-3, CircleType=1)  # ①
hwp.compose_chars(Chars='2', CharSize=-3, CircleType=1)  # ②
hwp.compose_chars(Chars='가', CharSize=-3, CircleType=1) # ㉮
```

---

## I. 컨트롤 공통 조작

```python
# 모든 컨트롤 목록
for ctrl in hwp.ctrl_list:
    print(f"{ctrl.CtrlID}: {ctrl.UserDesc}")

# 특정 유형 컨트롤 (⚠ get_ctrl_by_ctrl_id는 UserDesc 비교 버그 → ctrl_list 필터 사용)
tables = [c for c in hwp.ctrl_list if c.UserDesc == "표"]
images = [c for c in hwp.ctrl_list if c.UserDesc == "그림"]
footnotes = [c for c in hwp.ctrl_list if c.UserDesc == "각주"]

# 컨트롤 선택/이동/삭제
hwp.select_ctrl(ctrl)
hwp.move_to_ctrl(ctrl)
hwp.delete_ctrl(ctrl)
```

---

## J. 날짜/기타 코드 삽입

```python
# 날짜 코드
hwp.InsertDateCode()

# 쪽 번호
hwp.InsertPageNum()

# 고정폭 공백
hwp.InsertFixedWidthSpace()

# 줄바꿈 없는 공백
hwp.InsertNonBreakingSpace()
```

---

## 참조

- API 상세: `references/pyhwpx-core-api.md` (4. 이미지, 9. 필드)
- Run 메서드: `references/pyhwpx-run-api.md` (12. 도형, 13. 이미지)
- Ctrl 클래스: `references/pyhwpx-ctrl-api.md`
