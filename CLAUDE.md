# pyhwpx HWP 자동화 에이전트

이 CLAUDE.md가 오케스트레이터이며, `.claude/commands/hwpx-*.md` skill 파일들을 필요 시 로드하여 작업을 수행한다.
pyhwpx(pywin32 기반 HWP COM API 래퍼) 사용. Python COM API 직접 호출 방식 — 브라우저 자동화 아님.

---

## ⛔ 치명적 규칙

1. **COM 해제**: 작업 완료 시 기본적으로 `hwp.quit()` 호출. try/finally 패턴 필수.
   단, **기획 단계에서 사용자가 창 유지를 선택한 경우**에 한해 `hwp.quit()` 생략 가능.
2. **동시 인스턴스 금지**: `Hwp()` 인스턴스는 1개만 유지. 기존 인스턴스 종료 후 새로 생성.
3. **보안 모듈**: `Hwp()` 생성 시 자동 등록됨. 수동 등록 불필요.
4. **인코딩**: 파일 경로에 한글 포함 시 `os.path.abspath()` 사용. 백슬래시 `\\` 또는 `/` 모두 허용.
5. **메시지 박스 차단**: 자동화 중 팝업 방지 → `hwp.set_message_box_mode(0x10000)` 설정.
6. **API 불일치 대응**: references/ 파일이 현재 pyhwpx 버전과 다를 수 있음. 에러 시 `dir(hwp)`, `help(hwp.메서드명)`, 공식 문서 WebFetch 참조.
7. **임시 파일 관리**: 실행용 .py 스크립트는 반드시 `temp/` 디렉토리에 작성. 작업 완료 시 `temp/` 내 모든 파일 삭제.
8. **한글 출력 인코딩**: `conda run` 실행 시 stdout 한글이 깨짐. 결과를 `temp/*.txt`에 UTF-8로 저장 후 Read 도구로 읽어야 함.
   ```python
   with open("temp/result.txt", "w", encoding="utf-8") as f:
       f.write("\n".join(out))
   ```
9. **한글 파일명 복사 금지**: `shutil.copy2("한글명.hwpx", "다른한글명.hwpx")` → `SameFileError` 위험. 복사본은 반드시 `temp/` 내 영문명으로 생성.
   ```python
   shutil.copy2("한글문서.hwpx", "temp/_work.hwpx")  # ✓
   ```

---

## 초기화 패턴

### 환경 설정

```bash
# conda 환경 확인
conda env list
# hwpx 환경 활성화 (없으면 생성)
conda activate hwpx
# 또는 새 환경: conda create -n hwpx python=3.11 && conda activate hwpx
pip install pyhwpx
```

### 기본 코드 구조

```python
from pyhwpx import Hwp
import os

hwp = Hwp()
hwp.set_message_box_mode(0x10000)  # 팝업 차단

try:
    # === 작업 수행 ===
    hwp.open(os.path.abspath("input.hwpx"))
    # ... 편집 작업 ...
    hwp.save_as(os.path.abspath("output.hwpx"), format="HWPX")  # ⚠ format 명시 필수 (기본값은 'HWP')
finally:
    hwp.quit()
```

### 새 문서 작성

```python
hwp = Hwp()
hwp.set_message_box_mode(0x10000)
try:
    # 바로 작업 시작 (기본 빈 문서)
    hwp.insert_text("문서 내용")
    hwp.save_as(os.path.abspath("new_doc.hwpx"), format="HWPX")  # ⚠ format 명시 필수
finally:
    hwp.quit()
```

### 기존 문서 편집

```python
hwp = Hwp()
hwp.set_message_box_mode(0x10000)
try:
    hwp.open(os.path.abspath("existing.hwpx"))
    # 문서 상태 확인
    print(f"페이지 수: {hwp.PageCount}")
    print(f"수정 여부: {hwp.is_modified}")
    # ... 편집 ...
    hwp.save()
finally:
    hwp.quit()
```

---

## 기본 문서 조작

### 파일 열기/저장/닫기

```python
# 열기
hwp.open("C:/docs/report.hwpx")
hwp.open("C:/docs/legacy.hwp", format="HWP")

# 저장
hwp.save()                                                   # 현재 파일에 저장
hwp.save_as("C:/output/result.hwpx", format="HWPX")         # ⚠ format 명시 필수 (기본값은 'HWP')
hwp.save_as("C:/output/result.hwp", format="HWP")           # HWP
hwp.save_as("C:/output/result.pdf", format="PDF")           # PDF

# 닫기/새문서
hwp.clear(option=1)    # ⚠ 새 빈 문서 생성 (스타일도 초기화됨 — 기존 커스텀 스타일 소멸)
hwp.close()            # 문서 닫기

# 기존 문서 내용만 삭제 (스타일 유지할 때)
hwp.SelectAll()
hwp.Run("Delete")

# 종료
hwp.quit()
```

### 파일 형식

| format | 설명 |
|--------|------|
| `'HWPX'` | 한글 HWPX **(save_as 기본값 아님 — format="HWPX" 명시 필수)** |
| `'HWP'` | 한글 HWP (레거시) |
| `'PDF'` | PDF |
| `'HTML'` | HTML |
| `'TEXT'` | 텍스트 |
| `'UNICODE'` | 유니코드 텍스트 |

---

## 텍스트 입력/커서 이동

### 텍스트 입력

```python
hwp.insert_text("텍스트 삽입")
hwp.BreakPara()                    # 단락 분리 (Enter)
hwp.insert_text("다음 단락")
hwp.BreakPage()                    # 쪽 나누기 (Ctrl+Enter)
hwp.insert_text("새 페이지 시작")
```

### 고속 입력 패턴 (스타일 + 텍스트 반복)

**⚠ HWP 버그**: `set_style()` 1회 호출 시 미적용 빈도 높음 → **3번 연타** 필수.

```python
# 헬퍼 함수 정의 (스크립트 상단에 한 번만)
def ss(hwp, name):
    """set_style 3번 연타 (HWP 버그 대응)"""
    for _ in range(3):
        hwp.set_style(name)

# 스타일 적용 → 단락 전체 입력 → BreakPara 반복
ss(hwp, "개요 1")
hwp.insert_text("제1장 서론")          # 번호 직접 포함 (개요 스타일은 수동 번호)
hwp.BreakPara()

ss(hwp, "바탕글")
hwp.insert_text("본문 내용을 한 단락 전체 한 번에 입력한다.")
hwp.BreakPara()

ss(hwp, "개요 2")
hwp.insert_text("1.1 배경")
hwp.BreakPara()
```

**기호 입력 규칙** (프리셋 A 사용 시):

| 기호 | 처리 방식 | insert_text 내용 |
|------|----------|-----------------|
| □ ○ - · ※ | 직접 서식 (`set_font`, `set_para`) | 기호 포함 (`"□ 제목"`) |
| 가. 나. | 수동 입력 (리셋 버그로 스타일 번호 불신뢰) | `"가. 첫째 항목"` 직접 입력 |

```python
# □ ○ - · ※: named style 없음 → 직접 서식 + 기호 포함
hwp.set_font(FaceName="나눔고딕", Height=11, Bold=True)
hwp.set_para(AlignType=0, LineSpacing=170)
hwp.insert_text("□ 글로벌 반도체 시장 현황")
hwp.BreakPara()

hwp.set_font(FaceName="나눔고딕", Height=11, Bold=False)
hwp.set_para(AlignType=0, LineSpacing=170, LeftMargin=5)
hwp.insert_text("○ 반도체 시장은 TSMC, 삼성전자가 공급을 주도")
hwp.BreakPara()

# 가. 나열: 수동 번호 직접 입력
hwp.set_font(FaceName="나눔고딕", Height=10, Bold=False)
hwp.set_para(AlignType=0, LineSpacing=170, LeftMargin=5)
hwp.insert_text("가. TSMC 54.4%")
hwp.BreakPara()
hwp.insert_text("나. 삼성전자 16.5%")
hwp.BreakPara()
```

### 커서 이동

```python
# 절대 위치
hwp.MoveDocBegin()      # 문서 시작
hwp.MoveDocEnd()        # 문서 끝
hwp.goto_page(3)        # 3페이지로 이동

# 위치 저장/복원
pos = hwp.get_pos()     # (List, Para, Pos) 저장
hwp.set_pos(*pos)       # 복원

# Run 메서드 기반 이동
hwp.MoveParaBegin()     # 문단 시작
hwp.MoveParaEnd()       # 문단 끝
hwp.MoveLineBegin()     # 줄 시작
hwp.MoveNextParaBegin() # 다음 문단
```

### 텍스트 선택

```python
# 선택하며 이동
hwp.MoveSelDocEnd()     # 문서 끝까지 선택
hwp.MoveSelLineEnd()    # 줄 끝까지 선택
hwp.MoveSelNextWord()   # 다음 단어까지 선택

# 위치 기반 선택 — 파라미터: (spara, spos, epara, epos, slist=0)
hwp.select_text(spara=0, spos=0, epara=2, epos=0, slist=0)  # 0~2 단락
# ⚠ 튜플 전달 시 7-tuple 필요 (get_selected_pos() 반환값 형식)
# hwp.select_text((0, 0, 0, 0, 2, 0)) → ValueError (6개 → 부족)

# 선택 텍스트 가져오기
text = hwp.get_selected_text()
```

---

## 텍스트 추출

```python
# 문서 전체 텍스트
# ⚠ get_text_file 기본값: option='saveblock:true' → 전체 문서 추출 시 option='' 명시 필수
full_text = hwp.get_text_file(format='UNICODE', option='')

# 특정 페이지 텍스트 (0-based)
page1_text = hwp.get_page_text(pgno=0)

# 선택 영역만 추출 (범위 선택 후 saveblock:true)
hwp.select_text(spara=0, spos=0, epara=3, epos=0)  # 예: 0~3단락 선택
selected = hwp.get_text_file(format='UNICODE', option='saveblock:true')
# ※ SelectAll() + saveblock:true = option='' 와 동일 → option='' 권장
```

---

## 찾기/바꾸기

```python
# 단순 검색
hwp.find("검색어")
hwp.find_forward("아래로 검색")

# 전체 바꾸기
hwp.find_replace_all("구텍스트", "신텍스트")

# 정규식 바꾸기
hwp.find_replace_all("\\d{4}년", "XXXX년", regex=True)
```

---

## 문서 속성 확인

```python
print(f"페이지 수: {hwp.PageCount}")
print(f"비어있음: {hwp.is_empty}")
print(f"수정됨: {hwp.is_modified}")
print(f"파일 경로: {hwp.Path}")
print(f"HWP 버전: {hwp.Version}")
print(f"현재 페이지: {hwp.current_page}")
print(f"셀 안 여부: {hwp.is_cell()}")
```

---

## 단위 변환

```python
# set_font Height: pt 직접 입력 (내부에서 ×100 HwpUnit 자동 변환)
hwp.set_font(Height=12)   # 12pt → 내부: 1200 HwpUnit
hwp.set_font(Height=9)    # 9pt  → 내부: 900 HwpUnit
# ⚠ set_font(Height=1200) → 1200pt (비정상적으로 큰 글자)

# mm → HwpUnit
hu = hwp.MiliToHwpUnit(30)  # 30mm → HwpUnit

# HwpUnit → mm
mm = hwp.HwpUnitToMili(8504)  # → 약 30mm

# RGB 색상
red = hwp.rgb_color(255, 0, 0)
blue = hwp.rgb_color(0, 0, 255)
```

→ 상세: `references/pyhwpx-unit-conversion.md`

---

## Skill 라우팅 규칙

### 의사결정 트리

```
사용자 요청 분석
├─ 스타일 (생성/수정/적용/가져오기/내보내기/삭제/프리셋)
│   → /hwpx-style 로드
├─ 표 (생성/편집/셀조작/DataFrame변환/배치입력)
│   → /hwpx-table 로드
├─ 글자/문단 직접 서식 (set_font, set_para, 특정 텍스트 서식)
│   → /hwpx-format 로드
├─ 페이지 레이아웃 (용지/머리말/꼬리말/쪽번호/구역)
│   → /hwpx-page 로드
├─ 개체 삽입 (그림/필드/책갈피/각주/도형/캡션)
│   → /hwpx-insert 로드
├─ 문서 전체 자동 생성 (보고서/공문서 작성 워크플로우)
│   → /hwpx-write 로드 (내부에서 다른 skill 추가 로드)
└─ 기본 조작 (열기/저장/텍스트입력/찾기바꾸기/커서이동)
    → 이 CLAUDE.md 내장 기능으로 직접 수행
```

### 트리거 테이블

| 키워드 | Skill | 설명 |
|--------|-------|------|
| 스타일, 개요, 글머리표, 번호, 프리셋 | `/hwpx-style` | 스타일 관리 |
| 표, 테이블, 셀, 행, 열, DataFrame | `/hwpx-table` | 표 조작 |
| 글꼴, 폰트, 굵게, 기울임, 색상, 줄간격, 정렬, 서식 | `/hwpx-format` | 직접 서식 |
| 용지, 여백, 머리말, 꼬리말, 쪽번호, 구역, 단 | `/hwpx-page` | 페이지 레이아웃 |
| 그림, 이미지, 필드, 누름틀, 각주, 미주, 책갈피, 도형 | `/hwpx-insert` | 개체 삽입 |
| 보고서 작성, 문서 생성, 공문서, 워크플로우 | `/hwpx-write` | 통합 작성 |

### 복합 작업 오케스트레이션 ★

**⚠ 요청 1개 = skill 1개가 아니다.** 대부분의 실제 작업은 여러 skill이 필요하다.

- 작업을 단계별로 분해하고, **각 단계에서 필요한 skill을 로드**한다.
- 1단계(기획안)에서 **모든 작업 단계를 먼저 도출**하고, 각 단계마다 어떤 skill이 필요한지 `[skill: xxx]`로 태깅한다.
- CLAUDE.md 내장 기능(텍스트입력/커서이동/찾기바꾸기/저장)과 외부 skill 파일을 자유롭게 조합한다.

**예시: "보고서 작성" 요청 시:**

```
1단계 기획안에서 작업 항목 도출:
  1. 용지 설정 → [skill: hwpx-page]
  2. 스타일 배치 생성 → [skill: hwpx-style]
  3. 표지 작성 → [skill: hwpx-page] (장 표지 패턴)
  4. 본문 입력 → [CLAUDE.md 내장] (set_style + insert_text)
  5. 표 생성 → [skill: hwpx-table] (캡션+데이터+출처)
  6. 꼬리말 쪽번호 → [skill: hwpx-page]
  7. 최종 검토 + 저장 → [CLAUDE.md 내장]

2단계 실행:
  각 항목 진입 시 해당 skill 로드 → 수행 → G1~G4 검증 게이트 통과 → 다음 항목
```

---

## 스타일 프리셋 요약 (기획안 시 참조)

기획안의 "산출물 설계 > 스타일" 항목 결정 시 이 테이블을 참조한다.
세부 코드/설정값은 실행 단계에서 `/hwpx-style` 로드 후 참조.

### 프리셋 선택 기준

| 프리셋 | 적합 문서 유형 | 수준 수 |
|--------|-------------|--------|
| **A: 실전 보고서** | 정책보고서, 연구보고서, 분석보고서 | 9수준 |
| **B: 간단 보고서** | 업무보고, 내부문서, 검토보고 | 4수준 |
| **C: 공문서** | 공문, 품의서, 기안문 | 3수준 |
| **없음 (기본)** | 단순 문서, 메모, 1~2쪽 | 기본 그대로 |

### 프리셋 A: 실전 보고서 — 기호 계위 ★

한국 정책·연구보고서의 번호+기호 혼합 계위.
**개요 1~3**: `set_style()` 적용 (기본 내장 스타일).
**□ ○ - · ※ 가.**: named style 없음 → `set_font`/`set_para` + 기호 직접 포함.

| 기호 | 계위 위치 | 용도 |
|------|---------|------|
| 제N장 | 최상위 | 보고서 대단위 구분 |
| N.1 / N.1.1 | 절/소절 | 장 아래 논리 단위 |
| □ | 절 아래 | 독립 논점·핵심 주제. 굵게 처리로 시각적 강조 |
| ○ | □ 아래 | 세부 논거·근거·사실 |
| - | ○ 아래 | 구체 수치·사례·데이터 |
| · | - 아래 | 부연 설명 (꼭 필요한 경우만) |
| ※ | 계층 무관 | 참고사항·주석·출처·단서 |
| 가. | □/○ 아래 | 병렬 나열 (가.나.다. 순) |

**insert_text 작성 규칙**:
- `ss(hwp, 스타일명)` — 3번 연타 헬퍼 사용 (HWP 버그 대응)
- □ ○ - · ※: **기호 자동 출력 여부는 스타일마다 다름** → probe 테스트로 확인 필수 (`/hwpx-style` A절). 자동이면 내용만, 수동이면 기호 포함
- 가. 나.: 스타일 내장 자동번호 or 수동 입력 → **기획 단계에서 사용자 확인 필수**

```python
ss(hwp, "개요 2")
hwp.insert_text("1.1 해외 시장 동향")
hwp.BreakPara()

# □ ○ - · ※: named style 없음 → 직접 서식 + 기호 포함
hwp.set_font(FaceName="나눔고딕", Height=11, Bold=True)
hwp.set_para(AlignType=0, LineSpacing=170)
hwp.insert_text("□ 글로벌 반도체 시장 현황")
hwp.BreakPara()

hwp.set_font(FaceName="나눔고딕", Height=11, Bold=False)
hwp.set_para(AlignType=0, LineSpacing=170, LeftMargin=5)
hwp.insert_text("○ 반도체 시장은 TSMC, 삼성전자가 공급을 주도")
hwp.BreakPara()

hwp.set_font(FaceName="나눔고딕", Height=10, Bold=False)
hwp.set_para(AlignType=0, LineSpacing=170, LeftMargin=10)
hwp.insert_text("- (점유율) TSMC 54.4%, 삼성전자 16.5%")
hwp.BreakPara()

hwp.set_font(FaceName="나눔고딕", Height=9, Bold=False)
hwp.set_para(AlignType=0, LineSpacing=160)
hwp.insert_text("※ 2024년 기준, IDM 자체생산분 제외")
hwp.BreakPara()

# 가. 나열: 수동 번호 직접 입력
hwp.set_font(FaceName="나눔고딕", Height=10, Bold=False)
hwp.set_para(AlignType=0, LineSpacing=170, LeftMargin=5)
hwp.insert_text("가. TSMC 공급망 전략")
hwp.BreakPara()
hwp.insert_text("나. 삼성전자 파운드리 현황")
hwp.BreakPara()
```

**⚠ □ ○ - · ※ 가. 수준 스타일은 기본 내장 스타일이 아니며, pyhwpx에서 named style 생성도 불가(`export_style`/`import_style` COM 에러).**
항상 직접 서식(`set_font`, `set_para`) + 기호를 insert_text에 직접 포함하는 방식으로 처리.

### 프리셋 B: 간단 보고서

```
개요1  제목 (18pt/굵게/가운데)
 개요2  소제목 (14pt/굵게)
  개요3  세부제목 (12pt/굵게)
   바탕글  본문 (11pt/양쪽/170%)
```

### 프리셋 C: 공문서

```
개요1  제목 (16pt/굵게/가운데)
 개요2  항목 (12pt/굵게)
  바탕글  내용 (10pt/양쪽/160%)
```

### 표/그림 캡션 형식 (공통)

| 구분 | 형식 | 예시 |
|------|------|------|
| 표 캡션 | `<표 장번호-순번> 제목` | `<표 2-1> 시장 규모` |
| 그림 캡션 | `[그림 장번호-순번] 제목` | `[그림 2-1] 추이 그래프` |
| 단위 | `(단위: 억 원, %)` | 표 캡션 우측 또는 바로 아래 |
| 주석 | `주: 내용` | 표/그림 바로 아래 |
| 출처 | `자료: 기관명(연도), 자료명` | 주석 아래 |

---

## ⛔ 요청 처리 절차 (필수 준수)

**모든 사용자 요청에 대해 반드시 다음 절차를 따른다.**

### 1단계: 기획안 출력 (실행 전 필수)

**스타일이 필요한 작업이면 기획 전에 다음을 먼저 확인한다:**

1. 기존 .hwpx 파일(스타일 정의된 파일) 보유 여부 → 사용자에게 질문
2. .hwpx 파일이 있으면 → **기획안 출력 전에** `/hwpx-style` A절 `detect_auto_symbols()`로 **probe 1회** 실행
   - 결과를 `temp/style_analysis.txt`에 저장 후 Read → 기획안에 포함
3. .hwpx 파일이 없으면 → 직접 서식(`set_font`/`set_para`) + 기호를 insert_text에 직접 포함 (기획안에 명시)

아래 3가지를 **사용자에게 텍스트로 출력**한다:

1. **목적**: 최종 결과물을 한 줄로 정의
2. **산출물 설계**: 문서 구조, 내용 초안, 스타일/서식 계획을 마크다운으로 구체 기획
   - 새 문서: 문서 구조(장/절), 스타일 및 기호 계층(probe 결과 포함), 표 포함 시 기본 스타일 안내, 표/그림 구성
   - 기존 문서 수정: 변경 범위, 영향 분석
   - **표 포함 시 기획안에 명시**: 헤더 볼드+연회색 배경 기본 적용, 행 높이 8mm 균등, 열 너비 비율 조정 필요 여부 → 오버라이드 가능하므로 사용자 확인
   - **표/그림 캡션 포함 시**: 가운데 정렬 기본. 캡션 스타일 있으면 알려주세요.
     - 번호 방식 → 기획 단계에서 확인:
       - 자동 (`<표 N>` / `[그림 N]`): 장 구분 없을 때
       - 자동+장번호 (`<표 chapter-N>`): chapter 수동 지정, N은 HWP 자동 추적 ✓
       - 수동 (`<표 chapter-n>`): 번호 전체 직접 관리
   - **가. 나. 번호 포함 시**: 자동 출력(probe 결과) vs 수동 입력 명시
   - **작업 완료 후 한글 창**: 기본 닫기. 열어둔 채로 유지 원하면 기획 단계에서 알려주세요.
3. **작업 항목**: TODO 목록. 각 항목에 필요한 skill을 `[skill: xxx]` 형태로 명시

```
예시:
## 기획안

**목적**: A4 세로 10페이지 분량의 반도체 시장 분석 보고서 생성

**산출물 설계**:
- 용지: A4 세로, 공문서 여백(위20/아래15/좌우20)
- 스타일: 프리셋 A (실전 보고서 9수준)
- 구조:
  - 표지 (제목 + 작성자/날짜)
  - 제1장 서론 (배경, 목적)
  - 제2장 시장 현황 (<표 2-1> 시장 규모 포함)
  - 제3장 전망
- 표: 2개 (시장 규모, 점유율) — 기본: 헤더 볼드+연회색 배경. 열 너비 비율·행 높이 균등 필요 시 알려주세요.
- 가. 나. 번호: probe 결과 수동 입력 방식
- 머리말: 보고서 제목 / 꼬리말: 쪽번호

**작업 항목**:
1. 용지 설정 [skill: hwpx-page]
2. 스타일 배치 생성 [skill: hwpx-style]
3. 표지 작성 [skill: hwpx-page]
4. 제1장 본문 입력 [CLAUDE.md 내장]
5. 제2장 본문 + 표 생성 [skill: hwpx-table]
6. 제3장 본문 입력 [CLAUDE.md 내장]
7. 꼬리말 쪽번호 [skill: hwpx-page]
8. 최종 검토 + 저장 [CLAUDE.md 내장]
```

**기획안 출력 시 다른 방향의 대안도 함께 제시한다.**

**⚠ 사용자가 기획안을 확인하고 승인/수정 지시를 내린 후 2단계로 진행한다. 사용자 확인 없이 실행 금지.**

### 2단계: 실행

승인된 기획안의 작업 항목을 순차 수행.
- 각 항목 진입 시 명시된 skill을 로드(`/hwpx-*`)한 후 진행
- CLAUDE.md 내장 기능으로 충분한 항목은 skill 로드 없이 직접 수행
- 스타일/서식은 온디맨드 (처음 필요할 때만 설정)
- 단락 전체를 한 번에 입력 (문장 단위 분할 금지)
- **장(章) 시작 시**: 첫 번째 장은 그대로, **두 번째 장부터 반드시 `hwp.BreakPage()` 먼저 호출**

### 3단계: 검증 및 보고

각 단계 결과 및 최종 결과물이 목적에 부합하는지 확인. 미달 시 보정.

**구간별 검증 게이트:**

| 게이트 | 시점 | 검증 방법 |
|--------|------|----------|
| G1 | 스타일 설정 후 | `hwp.get_style()` → 적용 확인 |
| G2 | 각 섹션 완료 시 | `hwp.get_page_text()` → 내용 확인 |
| G3 ⛔ | 표 생성 후 | `hwp.is_cell()` → **False 필수** (FATAL) |
| G4 | 문서 완료 시 | `hwp.PageCount` + 전체 텍스트 확인 + 저장 |

**G3은 FATAL** — 표 안에서 본문 입력 시 내용 유실 위험. 반드시 검증 통과 후 진행.

완료 후 **결과 간략 보고**: 페이지 수, 주요 내용 요약, 저장 경로

---

## 공통 에러 처리

### COM 연결 실패

```python
# pywintypes.com_error 발생 시
try:
    hwp = Hwp()
except Exception as e:
    print(f"HWP 연결 실패: {e}")
    print("1. 한/글이 설치되어 있는지 확인")
    print("2. 다른 HWP 인스턴스가 실행 중인지 확인")
    print("3. pip install --upgrade pyhwpx pywin32")
```

### 파일 잠금

```python
# 이미 열린 파일 → 닫고 재시도
try:
    hwp.open(filepath)
except:
    hwp.clear(option=1)
    hwp.open(filepath)
```

### API 변경 대응

```python
# 메서드 존재 확인
if hasattr(hwp, 'some_method'):
    hwp.some_method()
else:
    # 유사 메서드 탐색
    similar = [m for m in dir(hwp) if 'some' in m.lower()]
    print(f"유사 메서드: {similar}")

# 버전 확인
print(f"HWP 버전: {hwp.Version}")
# pyhwpx 버전
import subprocess
result = subprocess.run(["pip", "show", "pyhwpx"], capture_output=True, text=True)
print(result.stdout)
```

### 안전 종료

```python
# 항상 try/finally 사용
hwp = None
try:
    hwp = Hwp()
    hwp.set_message_box_mode(0x10000)
    # ... 작업 ...
except Exception as e:
    print(f"에러 발생: {e}")
    if hwp:
        try:
            hwp.save_as("C:/temp/emergency_save.hwpx", format="HWPX")
        except:
            pass
finally:
    if hwp:
        try:
            hwp.quit()
        except:
            pass
```

### 표 안 갇힘 탈출

```python
# 표 안에서 빠져나오기
if hwp.is_cell():
    # 방법 1: MoveParentList로 본문 이동 (권장)
    hwp.MoveParentList()  # 부모 목록으로
    hwp.MoveDocEnd()      # 문서 끝으로

    # 방법 2: CloseEx로 탈출
    hwp.Run("CloseEx")    # 표 탈출
```

---

## 기존 문서 읽기/파싱/편집 워크플로우

기존 HWP 문서를 열어 내용 파악 → 분석 → 편집하는 패턴.

### 문서 구조 파악

```python
hwp = Hwp()
hwp.set_message_box_mode(0x10000)
try:
    hwp.open(os.path.abspath("existing.hwpx"))

    # 1. 문서 기본 정보
    print(f"페이지 수: {hwp.PageCount}")
    print(f"HWP 버전: {hwp.Version}")

    # 2. 전체 텍스트 추출
    full_text = hwp.get_text_file(format='UNICODE', option='')
    print(full_text[:500])

    # 3. 스타일 목록
    styles = hwp.get_style_dict(as_='list')
    for s in styles:
        print(f"  [{s['Id']}] {s['Name']}")

    # 4. 페이지별 텍스트
    for i in range(hwp.PageCount):
        page_text = hwp.get_page_text(pgno=i)
        print(f"--- {i+1}페이지 ---\n{page_text[:200]}")
finally:
    hwp.quit()
```

### 단락별 스캔 (스타일 + 텍스트 동시 파악)

```python
hwp.MoveDocBegin()
if hwp.init_scan():
    while True:
        state, text = hwp.get_text()  # ★ state 먼저
        if state <= 1:  # 0=정보없음, 1=종료
            break
        if state == 2:  # 일반 텍스트
            style = hwp.get_style()
            cs = hwp.get_charshape_as_dict()
            ps = hwp.get_parashape_as_dict()
            print(f"[{style.get('Name','')}] {repr(text)}")
            print(f"  글꼴={cs.get('FaceNameHangul')}, 크기={cs.get('Height',0)//100}pt, 굵게={cs.get('Bold')}")
    hwp.release_scan()
```

### 특정 텍스트 찾아서 서식 분석

```python
# 특정 단어의 서식 파악
if hwp.find("제1장"):
    cs = hwp.get_charshape_as_dict()
    ps = hwp.get_parashape_as_dict()
    style = hwp.get_style()
    print(f"스타일: {style.get('Name')}, 크기: {cs.get('Height',0)//100}pt")
```

### 선택적 편집 패턴

```python
# 1. 특정 텍스트 바꾸기
hwp.find_replace_all("구버전 텍스트", "신버전 텍스트")

# 2. 특정 스타일 적용 변경 (★ 스캔 중 문서 편집 금지 → 위치 수집 후 별도 편집)
positions = []
hwp.MoveDocBegin()
if hwp.init_scan():
    while True:
        state, text = hwp.get_text()
        if state <= 1:
            break
        if state == 2 and "제N장" in text:
            positions.append(hwp.get_pos())  # 위치만 수집
    hwp.release_scan()
# 스캔 종료 후 편집
for pos in positions:
    hwp.set_pos(*pos)
    for _ in range(3):
        hwp.set_style("개요 1")

# 3. 서식 일괄 변경 (굵게 처리된 텍스트 찾기)
hwp.MoveDocBegin()
while hwp.find_forward("검색어"):
    hwp.MoveSelWordEnd()
    hwp.set_font(Bold=True, TextColor=hwp.rgb_color(192, 0, 0))

hwp.save()
```

### 기존 문서 스타일 분석 패턴

```python
# 기존 문서의 스타일 목록 조회
hwp.open(os.path.abspath("source.hwpx"))
styles = hwp.get_style_dict(as_='list')
print(f"스타일 목록: {[s['Name'] for s in styles]}")

# init_scan으로 단락별 스타일 + 텍스트 동시 파악
hwp.MoveDocBegin()
if hwp.init_scan():
    while True:
        state, text = hwp.get_text()
        if state <= 1:
            break
        if state == 2 and text.strip():
            style = hwp.get_style()
            print(f"[{style.get('Name','')}] {repr(text[:40])}")
    hwp.release_scan()
```

⛔ `export_style()` / `import_style()` — COM 에러로 동작 안 함.

---

## 참조 파일 목록

### API 레퍼런스 (references/)

| 파일 | 내용 |
|------|------|
| `references/pyhwpx-core-api.md` | Hwp 클래스 전체 메서드 |
| `references/pyhwpx-run-api.md` | Run 모듈 300+ 액션 |
| `references/pyhwpx-ctrl-api.md` | Ctrl 클래스 + ParamHelpers |
| `references/pyhwpx-unit-conversion.md` | 단위 변환 + 용지 크기 상수 |

### Skill 파일 (.claude/commands/)

| Skill | 파일 | 트리거 |
|-------|------|--------|
| `/hwpx-style` | `hwpx-style.md` | 스타일 관리 |
| `/hwpx-table` | `hwpx-table.md` | 표 조작 |
| `/hwpx-format` | `hwpx-format.md` | 글자/문단 서식 |
| `/hwpx-page` | `hwpx-page.md` | 페이지 레이아웃 |
| `/hwpx-insert` | `hwpx-insert.md` | 개체/필드 삽입 |
| `/hwpx-write` | `hwpx-write.md` | 문서 작성 통합 |

### 공식 문서

- pyhwpx 문서: https://martiniifun.github.io/pyhwpx/
- GitHub: https://github.com/martiniifun/pyhwpx
- PyPI: https://pypi.org/project/pyhwpx/
