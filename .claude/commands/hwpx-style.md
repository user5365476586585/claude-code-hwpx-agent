# HWP 스타일 관리 (/hwpx-style)

pyhwpx로 HWP 문서의 스타일을 관리하는 skill.
스타일 조회/생성/수정/적용/내보내기/가져오기/삭제 및 보고서 표준 프리셋 제공.

사용자 요청: $ARGUMENTS

---

## 핵심 원칙

1. **스타일 우선**: 직접 서식(set_font, set_para) 대신 스타일 기반 서식 사용 권장
2. **온디맨드**: 스타일은 처음 필요해지는 시점에 생성/수정 (사전 일괄 설정 지양)
3. **기존 스타일 존중**: 기존 문서의 스타일을 먼저 확인하고, 부적합할 때만 수정
4. **개요 스타일 자동 번호 + 수동 번호 중복 방지**: 개요 스타일에 자동 번호가 설정된 경우 insert_text에 수동 번호를 넣지 않음

---

## A. 스타일 조회

### 전체 스타일 목록

```python
# 리스트로 반환
style_list = hwp.get_style_dict(as_='list')
for s in style_list:
    print(s)

# 딕셔너리로 반환
style_dict = hwp.get_style_dict(as_='dict')
```

### 사용된 스타일만

```python
used = hwp.get_used_style_dict(as_='list')
for s in used:
    print(s)
```

### 현재 단락 스타일 정보

```python
current = hwp.get_style()
print(current)  # {'Name': '바탕글', 'Id': 0, 'Type': 0, 'CharShape': ..., ...}
```

### 스타일 갭 분석 패턴

```python
# 현재 문서에 필요한 스타일이 있는지 확인
needed = ["개요 1", "개요 2", "개요 3", "바탕글"]
existing = [s['Name'] for s in hwp.get_style_dict(as_='list')]

for name in needed:
    if name in existing:
        print(f"  [존재] {name}")
    else:
        print(f"  [없음] {name} → 직접 서식(set_font/set_para)으로 대체")
```

### 스타일 기호 자동 출력 판별 — `detect_auto_symbols()`

**핵심**: HeadType 파싱으로는 판별 불가 (HeadType=None이어도 기호 자동 출력하는 스타일 존재).
→ **probe 방식**: 각 스타일에 "PROBE" 고정 텍스트 입력 → 추출 텍스트에 기호가 붙으면 자동.

원본 파일은 수정하지 않음 (복사본에서 테스트 후 삭제).

```python
import shutil, os

def detect_auto_symbols(hwp, hwpx_path: str, skip_names: set = None) -> dict:
    """기존 .hwpx 파일에서 각 스타일의 기호 자동 출력 여부 판별.

    ⚠ 사용자 정의 함수 — pyhwpx 내장 아님. 직접 코드에 포함하여 사용.
    ⚠ hwp 인스턴스는 열린 상태여야 함. 함수 내부에서 복사본을 open/quit 하지 않음.
       → 호출 전 hwp.open(hwpx_path) 완료 상태에서 호출.

    Returns:
        dict: {style_name: {'auto': bool, 'symbol': str}}
    """
    # HWP 내장 시스템 스타일 (probe 제외) — CLAUDE.md 통합 스크립트와 동일 기준
    SYSTEM_NAMES = {
        "바탕글", "본문", "개요 1", "개요 2", "개요 3", "개요 4", "개요 5",
        "개요 6", "개요 7", "개요 8", "개요 9", "개요 10",
        "쪽 번호", "줄 번호", "머리말", "꼬리말", "각주", "미주", "메모",
        "차례 제목", "차례 1", "차례 2", "차례 3", "캡션",
    }
    if skip_names is None:
        skip_names = set()
    skip_names = skip_names | SYSTEM_NAMES
    # xl* 등 엑셀 변환 잔재 스킵
    skip_names |= {s['Name'] for s in hwp.get_style_dict(as_='list')
                   if s['Name'].startswith('xl')}

    styles = hwp.get_style_dict(as_='list')
    test_targets = [s for s in styles
                    if s['Name'] not in skip_names and s['Name'].strip()]

    MARKER = "---DETECTSTART---"
    hwp.MoveDocEnd()

    # 구분자 삽입
    for _ in range(3): hwp.set_style("바탕글")
    hwp.insert_text(MARKER)
    hwp.BreakPara()

    tested_names = []
    for s in test_targets:
        name = s['Name']
        try:
            for _ in range(3): hwp.set_style(name)
            hwp.insert_text("PROBE")
            hwp.BreakPara()
            tested_names.append(name)
        except Exception:
            pass

    # 텍스트 추출 후 MARKER 이후 파싱
    full_text = hwp.get_text_file(format='UNICODE', option='')
    lines = full_text.split('\n')

    marker_idx = None
    for i, line in enumerate(lines):
        if MARKER in line:
            marker_idx = i
            break

    results = {}
    if marker_idx is not None:
        probe_lines = [l.strip() for l in lines[marker_idx + 1:] if l.strip()]
        for i, name in enumerate(tested_names):
            if i < len(probe_lines):
                line = probe_lines[i]
                if "PROBE" in line:
                    prefix = line[:line.index("PROBE")].strip()
                    results[name] = {'auto': bool(prefix), 'symbol': prefix}
                else:
                    results[name] = {'auto': False, 'symbol': ''}

    return results


# ── 사용 패턴 ──
# 1. 복사본에서 테스트 (원본 보존)
import shutil
TMP = "temp/_probe.hwpx"
shutil.copy2("기존문서.hwpx", TMP)

hwp.open(os.path.abspath(TMP))
result = detect_auto_symbols(hwp, TMP)
hwp.quit()
os.remove(TMP)

# 2. 결과 출력 (사용자 컨펌용)
for name, info in result.items():
    mark = "✓ 자동" if info['auto'] else "  수동"
    sym = repr(info['symbol']) if info['symbol'] else "(없음)"
    print(f"  [{mark}] {name:<20} {sym}")
```

**판별 결과 활용**:
- `auto=True` → `ss(hwp, name)` 후 `hwp.insert_text("내용만")` (기호 제외)
- `auto=False` → `ss(hwp, name)` 후 `hwp.insert_text("□ 내용")` (기호 포함)
- soft hyphen `\xad`가 `-` 기호로 쓰이는 경우 있음 — 정상 동작
- 판별 결과를 사용자에게 보여주고 컨펌 받은 후 본문 작성 진행

---

## B. 스타일 적용

### 이름으로 적용

```python
# ⚠ set_style 1번 호출로는 미적용 버그 발생 → 3번 연타 필수 (I절 참조)
for _ in range(3): hwp.set_style("개요 1")
hwp.insert_text("이 단락은 개요 1 스타일")
hwp.BreakPara()

for _ in range(3): hwp.set_style("바탕글")
hwp.insert_text("본문 내용")
hwp.BreakPara()
```

### 인덱스로 적용

```python
hwp.set_style(0)  # 첫 번째 스타일
```

### 스타일 텍스트로 이동

```python
hwp.goto_style("개요 1")  # 해당 스타일 적용된 첫 위치로 이동
```

---

## C. 스타일 생성/수정

### ⛔ pyhwpx 한계: 새 스타일 정의 불가

**실제 테스트 결과**: `HParameterSet.HStyleTemplate`에는 `CharShape`, `ParaShape`, `Name` 속성이 없음.
`StyleTemplate` HAction Execute → False 반환. pyhwpx로 새 named style 생성은 불가.

| 동작 | 지원 여부 |
|------|---------|
| 새 스타일 정의 (named style 생성) | ❌ 미지원 |
| 기존 스타일 적용 | ✓ `set_style()` |
| 현재 단락 글자 서식 변경 | ✓ `set_font()`, HCharShape |
| 현재 단락 문단 서식 변경 | ✓ `set_para()`, HParaShape |
| .sty 파일 import/export | ❌ COM 에러 (동작 안 함) |

### 현재 단락 서식 변경 (작동 확인된 방법)

```python
# 방법 1: set_font / set_para (고수준, 권장)
# set_para AlignType: 문자열 "Justify"/"Left"/"Right"/"Center" 또는 정수 0/1/2/3 모두 허용
# 정수 매핑(HWP COM 내부): 0=양쪽(Justify), 1=왼쪽(Left), 2=오른쪽(Right), 3=가운데(Center)
hwp.set_font(FaceName="나눔고딕", Height=12, Bold=True)   # 12pt (pt 직접 입력)
hwp.set_para(AlignType="Justify", LineSpacing=170, LeftMargin=5)

# 방법 2: HCharShape / HParaShape 직접 (저수준, 세부 제어 필요 시)
cs = hwp.HParameterSet.HCharShape
hwp.HAction.GetDefault("CharShape", cs.HSet)
cs.FaceNameHangul = "나눔고딕"    # 한글 글꼴
cs.FaceNameLatin = "나눔고딕"     # 영문 글꼴
cs.Height = 1200                  # 12pt (HCharShape 직접 방식: HwpUnit 단위, 1pt=100. set_font와 다름!)
cs.Bold = True
hwp.HAction.Execute("CharShape", cs.HSet)

ps = hwp.HParameterSet.HParaShape
hwp.HAction.GetDefault("ParagraphShape", ps.HSet)
ps.AlignType = 0                  # 0=양쪽, 1=왼쪽, 2=오른쪽, 3=가운데
ps.LineSpacing = 170
hwp.HAction.Execute("ParagraphShape", ps.HSet)
```

### 스타일 import (사전 정의된 .sty 파일 활용)

프리셋 A/B/C 스타일을 한 번 한/글에서 만들어 .sty로 저장해두면, 이후 자동화에서 import 가능.

```python
# 사전 준비: 한/글에서 스타일 정의 → 파일 > 스타일 내보내기 → preset_a.sty
# 자동화 스크립트에서:
hwp.import_style("C:/styles/preset_a.sty")   # 스타일 일괄 로드
hwp.set_style("□ 대주제")                     # 적용
```

---

## D. 글머리표/문단번호/개요 설정

### HeadType 설명

| HeadType | 설명 | 용도 |
|----------|------|------|
| `'None'` | 일반 문단 | 본문 |
| `'Outline'` | 개요 번호 | 장/절 번호 자동 매기기 |
| `'Number'` | 문단 번호 | 1. 2. 3. 번호 |
| `'Bullet'` | 글머리표 | ●, ■, ▶ 기호 |

### 개요 번호 설정 (OutlineNumber 액션)

```python
# 개요 번호 형식 설정
pset = hwp.HParameterSet.HSecDef
hwp.HAction.GetDefault("OutlineNumber", pset.HSet)

# Level 0 (1수준) 설정
pset.OutlineShape.StrFormatLevel0 = "^1."     # 표시 형식: "1." "2." ...
pset.OutlineShape.NumFormatLevel0 = hwp.NumberFormat("Digit")  # 숫자
pset.OutlineShape.StartNumber0 = 1

# Level 1 (2수준) 설정
pset.OutlineShape.StrFormatLevel1 = "^1.^2"   # "1.1" "1.2" ...
pset.OutlineShape.NumFormatLevel1 = hwp.NumberFormat("Digit")
pset.OutlineShape.StartNumber1 = 1

# Level 2 (3수준) 설정
pset.OutlineShape.StrFormatLevel2 = "^1.^2.^3"
pset.OutlineShape.NumFormatLevel2 = hwp.NumberFormat("Digit")
pset.OutlineShape.StartNumber2 = 1

# 적용
pset.OutlineShape.NewList = 0
pset.HSet.SetItem("ApplyClass", 24)  # 문단에 적용
pset.HSet.SetItem("ApplyTo", 3)      # 전체 문서
hwp.HAction.Execute("OutlineNumber", pset.HSet)
```

### NumberFormat 주요 옵션

소스(param_helpers.py `NumberFormat()`) 기준 전체 목록. 인덱스 0부터 연속.

| 형식 | 인덱스 | 표시 |
|------|--------|------|
| `"Digit"` | 0 | 1 2 3 |
| `"CircledDigit"` | 1 | ① ② ③ |
| `"RomanCapital"` | 2 | I II III |
| `"RomanSmall"` | 3 | i ii iii |
| `"LatinCapital"` | 4 | A B C |
| `"LatinSmall"` | 5 | a b c |
| `"CircledLatinCapital"` | 6 | Ⓐ Ⓑ Ⓒ |
| `"CircledLatinSmall"` | 7 | ⓐ ⓑ ⓒ |
| `"HangulSyllable"` | 8 | 가 나 다 |
| `"CircledHangulSyllable"` | 9 | ㉯ ㉰ |
| `"HangulJamo"` | 10 | ㄱ ㄴ ㄷ |
| `"CircledHangulJamo"` | 11 | ㉠ ㉡ |
| `"HangulPhonetic"` | 12 | 일 이 삼 |
| `"Ideograph"` | 13 | 一 二 三 |
| `"CircledIdeograph"` | 14 | ㊀ ㊁ |
| `"DecagonCircle"` | 15 | 갑 을 병 |
| `"DecagonCircleHanja"` | 16 | 甲 乙 丙 |

---

## E. 스타일 내보내기/가져오기

⛔ **`export_style()` / `import_style()` — 내부에서 COM 직접 호출(`self.hwp.ExportStyle/ImportStyle`) 시 `pywintypes.com_error` 발생. 동작 안 함.**

대안 없음. 스타일 파일 방식은 포기하고 직접 서식으로 대체.

---

## F. 스타일 삭제/정리

```python
# 특정 스타일 삭제 (대체 스타일 지정 필수)
hwp.delete_style_by_name("삭제할스타일", "바탕글")

# 미사용 스타일 전부 제거
hwp.remove_unused_styles()
```

---

## G. 배치 스타일 적용 패턴

**⛔ 새 스타일 정의는 pyhwpx에서 불가** (C절 참조). 대신 아래 두 가지 방법 활용.

### 방법: 서식 직접 적용 (named style 없이)

⛔ `.sty` import/export 불가 → named style 생성도 불가 → 직접 서식이 유일한 방법.

새 스타일 정의가 불필요하고 서식만 일관되게 적용하면 될 때.
각 수준 문단에서 set_font + set_para를 반복 호출.

```python
# 장 제목 수준 서식
def write_chapter(hwp, text):
    for _ in range(3): hwp.set_style("개요 1")   # 3번 연타
    hwp.insert_text(text)
    hwp.BreakPara()

# □ 수준 서식 (스타일 없이 직접 적용)
def write_box(hwp, text):
    hwp.set_font(FaceName="나눔고딕", Height=11, Bold=True)  # 11pt
    hwp.set_para(AlignType=0, LineSpacing=170)
    hwp.insert_text(f"□ {text}")
    hwp.BreakPara()

# ○ 수준 서식
def write_circle(hwp, text):
    hwp.set_font(FaceName="나눔고딕", Height=11, Bold=False)  # 11pt
    hwp.set_para(AlignType=0, LineSpacing=170, LeftMargin=5)
    hwp.insert_text(f"○ {text}")
    hwp.BreakPara()
```


---

## H. 한글 보고서 표준 스타일 프리셋

### 프리셋 A: 실전 보고서 (장/절 + □○-·※가. 체계) ★

한국 정책·연구보고서에서 흔히 쓰는 번호+기호 혼합 계위.

| 기호 | 계위 의미 | 용도 |
|------|---------|------|
| 제N장 | 대단위 구분 | 보고서 최상위 구조 분절 |
| N.1 / N.1.1 | 절/소절 | 장 아래 논리 단위 |
| □ | 절 아래 독립 논점·핵심 주제 | 굵게 처리로 시각적 강조. 여러 □가 하나의 절을 구성 |
| ○ | □ 아래 세부 논거·근거·사실 | □의 뒷받침 |
| - | ○ 아래 구체 수치·사례·데이터 | 조사 결과, 통계, 인용 |
| · | - 아래 부연·부분 설명 | 세분화가 꼭 필요한 경우만 |
| ※ | 계층 무관, 보충·주석·출처 | 참고사항, 단서, 자료 출처 |
| 가. | □/○ 아래 병렬 나열 | 동등한 항목을 가.나.다. 순으로 열거 |

**개요 1~3**: `set_style()` 적용 가능 (기본 내장 스타일).
**□ ○ - · ※ 가.**: named style 없음 → `set_font`/`set_para` + 기호 직접 포함.

### ⚠ 기호/번호 처리 규칙 ★

**핵심**: pyhwpx로 새 스타일 생성 불가, `.sty` import/export도 COM 에러로 불가.
**→ □ ○ - · ※ 기호는 항상 직접 서식 + insert_text에 포함.**

```python
# □ 수준
hwp.set_font(FaceName="나눔고딕", Height=11, Bold=True)
hwp.set_para(AlignType=0, LineSpacing=170)
hwp.insert_text("□ 글로벌 시장 현황")
hwp.BreakPara()

# ○ 수준
hwp.set_font(FaceName="나눔고딕", Height=11, Bold=False)
hwp.set_para(AlignType=0, LineSpacing=170, LeftMargin=5)
hwp.insert_text("○ 세부 내용")
hwp.BreakPara()
```

#### 번호 체계 (가. 나. 다.) — 사용자에게 먼저 확인

스타일 내장 자동 번호 vs 수동 입력은 사용자 선택 사항. **기획 단계에서 확인 필수.**

| 방식 | 조건 | 주의 |
|------|------|------|
| 스타일 자동 번호 | .sty에 HeadType=Number 정의된 경우 | 스타일 단절 시 1로 리셋 (HWP 버그) |
| 수동 입력 | .sty 없거나 연속성 보장 필요 | `insert_text("가. 첫째")` 직접 기입 |

```python
# 수동 입력 방식 (연속성 보장)
ss(hwp, "가. 나열")
hwp.insert_text("가. 첫째 항목")
hwp.BreakPara()
ss(hwp, "가. 나열")
hwp.insert_text("나. 둘째 항목")
hwp.BreakPara()
```

**스타일 적용 3번 연타** — HWP 고유 버그 대응:

```python
def ss(hwp, name):
    """HWP 스타일 적용 버그 대응: 3번 연타"""
    for _ in range(3):
        hwp.set_style(name)
```

#### 개요 스타일 (제1장, 1.1 등)

수동 입력 유지. 스타일 자동 번호는 HWP에서 단절 시 리셋됨.

```python
ss(hwp, "개요 1")
hwp.insert_text("제1장 서론")
hwp.BreakPara()

ss(hwp, "개요 2")
hwp.insert_text("1.1 배경")
hwp.BreakPara()
```

### 프리셋 B: 간단 보고서

| 스타일 | 크기 | 굵기 | 정렬 | 줄간격 |
|--------|------|------|------|--------|
| 개요 1 | 18pt | ○ | 가운데 | 160% |
| 개요 2 | 14pt | ○ | 왼쪽 | 160% |
| 개요 3 | 12pt | ○ | 왼쪽 | 160% |
| 바탕글 | 11pt | × | 양쪽 | 170% |

### 프리셋 C: 공문서

| 스타일 | 크기 | 굵기 | 정렬 | 줄간격 | 비고 |
|--------|------|------|------|--------|------|
| 개요 1 | 16pt | ○ | 가운데 | 160% | 제목 |
| 개요 2 | 12pt | ○ | 왼쪽 | 160% | 소제목 |
| 바탕글 | 10pt | × | 양쪽 | 160% | 본문 |

---

## I. 주의사항

### ⚠ 스타일 적용 3번 연타 (HWP 버그)

HWP COM API에서 `set_style()` 1회 호출 시 미적용되는 버그 존재.
**반드시 3회 연속 호출**로 대응.

```python
# 방법 1: 헬퍼 함수 (권장, 다른 파일과 이름 통일)
def ss(hwp, name):
    """HWP 스타일 적용 버그 대응: 3번 연타"""
    for _ in range(3):
        hwp.set_style(name)

ss(hwp, "개요 1")
hwp.insert_text("제1장 서론")

# 방법 2: 인라인 3회 호출
hwp.set_style("개요 1")
hwp.set_style("개요 1")
hwp.set_style("개요 1")
hwp.insert_text("제1장 서론")
```

### ⚠ 번호 체계 리셋 (HWP 고유 동작)

가. 나. 다. / 1. 2. 3. 등 **번호 스타일은 연속 사용 시에만 번호 유지**.
중간에 다른 스타일이 끼면 1(또는 가.)로 리셋.

```
가. 나열 → "가."   ← 1번째
가. 나열 → "나."   ← 연속 → 정상 증가
바탕글  → (본문)
가. 나열 → "가."   ← 리셋! "다."가 아님
```

**대응**: 가. 나. 순서를 스타일에 맡기지 않고 **수동 번호 직접 입력**.
→ "가. 나열" 스타일은 서식(글꼴·들여쓰기)만 담당, 번호는 insert_text에 포함.

### 개요 스타일 자동 번호 vs 수동 번호

- **자동 번호**: 개요 스타일에 OutlineNumber 설정 → insert_text에 번호 넣지 않음
- **수동 번호**: 스타일은 서식만 담당 → insert_text에 "1.1 제목" 직접 입력
- **혼용 금지**: 자동 번호 설정된 스타일에 수동 번호 입력하면 "1. 1.1 제목" 중복

### 스타일 존재 확인 후 적용

```python
existing_names = [s['Name'] for s in hwp.get_style_dict(as_='list')]
if "제목" in existing_names:
    for _ in range(3): hwp.set_style("제목")
else:
    # 스타일 없음 → G절 방법 2로 직접 서식 적용 (import_style 권장)
    hwp.set_font(FaceName="나눔고딕", Height=18, Bold=True)
    hwp.set_para(AlignType="Center")  # 문자열 권장. 정수 3도 동작(HWP COM 내부: 3=가운데)
```

---

## 참조

- API 상세: `references/pyhwpx-core-api.md` (5. 스타일 메서드)
- ParamHelpers: `references/pyhwpx-ctrl-api.md` (HeadType, NumberFormat)
- 단위 변환: `references/pyhwpx-unit-conversion.md`
