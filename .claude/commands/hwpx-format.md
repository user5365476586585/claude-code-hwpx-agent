# HWP 글자/문단 직접 서식 (/hwpx-format)

pyhwpx로 글자 모양/문단 모양을 직접 설정하는 skill.
스타일 기반 서식이 우선이나, 특정 텍스트만 서식 변경할 때 직접 서식 사용.

사용자 요청: $ARGUMENTS

---

## 핵심 원칙

1. **스타일 우선**: 반복 사용할 서식은 스타일로 정의 → `/hwpx-style`
2. **직접 서식은 예외적 사용**: 특정 텍스트만 굵게/색상 변경 등 국소적 서식에 사용
3. **서식 복사 패턴**: get_charshape_as_dict → 저장 → 다른 위치에서 set_charshape

---

## A. 글자 모양 (set_font)

### 기본 사용

```python
# 선택 영역 또는 이후 입력에 적용
hwp.set_font(
    Height=12,                    # 12pt (pt 직접 입력, 내부에서 ×100 HwpUnit 자동 변환)
    Bold=True,                    # 굵게
    Italic=False,                 # 기울임
    FaceName="나눔고딕",          # 글꼴 (한/영/한자 등 모두 동일하게 설정)
    TextColor=hwp.rgb_color(0, 0, 0),  # 검정
)
# ⚠ FaceNameHangul / FaceNameLatin 은 set_font() 파라미터 아님 → TypeError
# 한/영 개별 지정이 필요하면 HCharShape 직접 setattr 방식 사용 (아래 C절 참조)
```

### Height(글자 크기) 참조값

⚠ **pt 직접 입력** — `set_font(Height=12)` = 12pt (내부: `12×100=1200` HwpUnit)

| pt | Height | pt | Height |
|----|--------|----|--------|
| 8 | 8 | 16 | 16 |
| 9 | 9 | 18 | 18 |
| 10 | 10 | 20 | 20 |
| 11 | 11 | 22 | 22 |
| 12 | 12 | 24 | 24 |
| 14 | 14 | 28 | 28 |

### 개별 속성 변경

```python
hwp.set_font(Bold=True)                        # 굵게만
hwp.set_font(Height=14)                        # 크기만 (14pt)
hwp.set_font(TextColor=hwp.rgb_color(255, 0, 0))  # 빨간색만
hwp.set_font(FaceName="바탕")                  # 글꼴만 (한/영 모두)
```

### Run 메서드로 토글

```python
hwp.CharShapeBold()           # 굵게 토글
hwp.CharShapeItalic()         # 기울임 토글
hwp.CharShapeUnderline()      # 밑줄 토글
hwp.CharShapeCenterline()     # 취소선 토글
hwp.CharShapeSuperscript()    # 위첨자
hwp.CharShapeSubscript()      # 아래첨자
hwp.CharShapeNormal()         # 모든 서식 해제
```

### 글자색 (Run 메서드)

```python
hwp.CharShapeTextColorBlack()    # 검정
hwp.CharShapeTextColorRed()      # 빨강
hwp.CharShapeTextColorBlue()     # 파랑
hwp.CharShapeTextColorGreen()    # 초록
hwp.CharShapeTextColorYellow()   # 노랑
hwp.CharShapeTextColorViolet()   # 보라
hwp.CharShapeTextColorWhite()    # 흰색
```

### 크기 조정 (Run 메서드)

```python
hwp.CharShapeHeightIncrease()    # 1pt 증가
hwp.CharShapeHeightDecrease()    # 1pt 감소
hwp.CharShapeSpacingIncrease()   # 자간 1% 증가
hwp.CharShapeSpacingDecrease()   # 자간 1% 감소
```

---

## B. 문단 모양 (set_para)

### 기본 사용

```python
hwp.set_para(
    AlignType="Justify",  # 정렬 (문자열 권장: "Justify"/"Left"/"Center"/"Right"/"Distribute")
    LineSpacing=170,      # 줄간격 170%
    LeftMargin=0,         # 왼쪽 여백 (포인트 단위, 내부: PointToHwpUnit(v*2) 적용)
    RightMargin=0,        # 오른쪽 여백 (포인트 단위)
    PrevSpacing=0,        # 문단 위 간격 (포인트 단위)
    NextSpacing=0,        # 문단 아래 간격 (포인트 단위)
    Indentation=0,        # 첫줄 들여쓰기 (포인트 단위, 음수=내어쓰기)
)
# ⚠ LeftMargin/RightMargin/Indentation/PrevSpacing/NextSpacing: pt 입력
#    (소스 내부 구현: PointToHwpUnit(v * 2) — 입력값 pt의 2배가 HwpUnit으로 변환됨)
```

### AlignType 값

소스 권장 방식은 **문자열** 입력. 정수도 허용됨.

| 정수 | 문자열 | 정렬 |
|------|--------|------|
| 0 | `"Justify"` | 양쪽 정렬 (기본) |
| 1 | `"Left"` | 왼쪽 정렬 |
| 2 | `"Right"` | 오른쪽 정렬 |
| 3 | `"Center"` | 가운데 정렬 |
| 4 | `"Distribute"` | 배분 정렬 |
| — | `"DistributeSpace"` | 나눔 정렬 |

```python
# 문자열 방식 (권장)
hwp.set_para(AlignType="Justify", LineSpacing=160)
hwp.set_para(AlignType="Center")

# 정수 방식 (기존 코드 호환)
hwp.set_para(AlignType=3)   # 가운데
hwp.set_para(AlignType=1)   # 왼쪽
```

### 줄간격 설정

```python
# 비율 (기본)
hwp.set_linespacing(170, method='Percent')    # 170%

# 고정값 (pt)
hwp.set_linespacing(18, method='Fixed')       # 18pt 고정

# 여백만
hwp.set_linespacing(5, method='BetweenLines') # 줄 사이 5pt

# 최소
hwp.set_linespacing(15, method='AtLeast')     # 최소 15pt
```

### Run 메서드로 정렬

```python
hwp.ParagraphShapeAlignLeft()         # 왼쪽
hwp.ParagraphShapeAlignCenter()       # 가운데
hwp.ParagraphShapeAlignRight()        # 오른쪽
hwp.ParagraphShapeAlignJustify()      # 양쪽
hwp.ParagraphShapeAlignDistribute()   # 배분
```

### 여백/간격 조정

```python
hwp.ParagraphShapeIncreaseLeftMargin()   # 왼쪽 여백 증가
hwp.ParagraphShapeDecreaseLeftMargin()   # 왼쪽 여백 감소
hwp.ParagraphShapeIncreaseLineSpacing()  # 줄간격 증가
hwp.ParagraphShapeDecreaseLineSpacing()  # 줄간격 감소
hwp.ParagraphShapeIndentPositive()       # 들여쓰기 증가
hwp.ParagraphShapeIndentNegative()       # 들여쓰기 감소
```

---

## C. charshape / parashape 딕셔너리

### 글자 서식 조회/적용

```python
# 현재 글자 서식 딕셔너리로 가져오기
cs_dict = hwp.get_charshape_as_dict()
print(cs_dict)

# 서식 저장 → 다른 위치에서 적용
saved_cs = hwp.get_charshape_as_dict()
# ... 다른 위치로 이동 ...
hwp.set_charshape(saved_cs)
```

### 문단 서식 조회/적용

```python
# 현재 문단 서식 (mm 변환 포함)
ps_dict = hwp.get_parashape_as_dict()
print(ps_dict)

# 문단 서식 저장 → 다른 위치에서 적용
saved_ps = hwp.get_parashape_as_dict()
# ... 다른 위치로 이동 ...
hwp.apply_parashape(saved_ps)
```

---

## D. 서식 복사 패턴

특정 텍스트의 서식을 다른 텍스트에 복사.

```python
# 1. 원본 텍스트로 이동
hwp.find("원본텍스트")

# 2. 서식 저장
char_format = hwp.get_charshape_as_dict()
para_format = hwp.get_parashape_as_dict()

# 3. 대상 텍스트 선택
hwp.find("대상텍스트")
hwp.MoveSelWordEnd()

# 4. 서식 적용
hwp.set_charshape(char_format)
hwp.apply_parashape(para_format)
```

---

## E. RGB 색상

```python
# rgb_color 메서드
red = hwp.rgb_color(255, 0, 0)
blue = hwp.rgb_color(0, 0, 255)
green = hwp.rgb_color(0, 128, 0)
gray = hwp.rgb_color(128, 128, 128)

# 보고서에서 자주 쓰는 색상
navy = hwp.rgb_color(0, 32, 96)        # 진한 남색
dark_red = hwp.rgb_color(192, 0, 0)    # 진한 빨강
dark_blue = hwp.rgb_color(0, 70, 132)  # 진한 파랑
```

---

## F. 특정 텍스트만 서식 변경 패턴

```python
# "중요" 단어를 찾아서 빨간색 굵게 처리
hwp.MoveDocBegin()
while hwp.find_forward("중요"):
    hwp.MoveSelWordEnd()  # 단어 선택
    hwp.set_font(Bold=True, TextColor=hwp.rgb_color(255, 0, 0))
    hwp.MoveNextChar()    # 다음으로
```

---

## G. 겹침 글자 (원문자)

```python
# ① ② ③ 등
hwp.compose_chars(Chars='1', CharSize=-3, CircleType=1)  # ①
hwp.compose_chars(Chars='가', CharSize=-3, CircleType=1) # ㉮
```

---

## 참조

- set_font 파라미터: Height, Bold, Italic, Underline, TextColor, **FaceName** (한/영/한자 등 모두 동일 적용), StrikeOut 등
  - 한/영 개별 지정 필요 시: `HCharShape.FaceNameHangul`, `HCharShape.FaceNameLatin` 직접 setattr (C절)
- set_para 지원 키워드: AlignType, LineSpacing, Condense, SnapToGrid, NextSpacing, PrevSpacing, Indentation, RightMargin, LeftMargin, PagebreakBefore, KeepLinesTogether, KeepWithNext, WidowOrphan 등
- API 상세: `references/pyhwpx-core-api.md` (6. 글자/문단 서식)
- Run 메서드: `references/pyhwpx-run-api.md` (2. 글자 서식, 3. 문단 서식)
