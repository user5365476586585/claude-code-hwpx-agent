# HWP 문서 작성 통합 워크플로우 (/hwpx-write)

pyhwpx로 문서를 자동 작성하는 통합 워크플로우 skill.
CLAUDE.md 내장 기능과 다른 skill(style, table, format, page, insert)을 조합한다.

사용자 요청: $ARGUMENTS

---

## ⛔ 실행 전 절차 (CLAUDE.md 요청 처리 절차 준수)

이 skill이 로드되었다는 것은 1단계(기획안)에서 문서 작성 작업이 승인되었다는 의미.
그러나 **기획안이 아직 출력되지 않았다면** 반드시 먼저 기획안을 출력한다:

1. **목적**: 최종 결과물 한 줄 정의
2. **산출물 설계**: 문서 구조, 스타일 프리셋, 표/그림 구성, 예상 페이지 수
3. **작업 항목**: TODO + `[skill: xxx]` 태깅

**⚠ 사용자 확인 없이 본문 작성에 들어가지 않는다.**

---

## ★ 온디맨드 워크플로우 원칙

### 핵심: 본문 작성 즉시 시작, 설정은 필요할 때만

```
[잘못된 접근 — 순차 설정]
용지 설정 → 스타일 전체 생성 → 머리말/꼬리말 → 그제서야 본문 시작
→ 설정 단계에서 시간 낭비, 불필요한 설정까지 수행

[올바른 접근 — 온디맨드]
본문 작성 시작 → 제목 스타일 필요? → 그때 해당 스타일만 편집
→ 표 필요? → 그때 표 생성 → 꼬리말 필요? → 본문 완성 후 추가
```

### 설정별 수행 시점

| 설정 | 수행 시점 | 건너뛰는 조건 |
|------|----------|-------------|
| 편집 용지 | 용지/여백 변경 필요 시 | A4 세로 기본값이면 건너뜀 |
| 스타일 편집 | 해당 스타일을 처음 사용할 때 | 기본값이 적합하면 건너뜀 |
| 스타일 생성 | 커스텀 스타일이 필요할 때 | 기존 스타일로 충분하면 건너뜀 |
| 머리말/꼬리말 | 본문 완성 후 | 불필요하면 건너뜀 |
| 쪽번호 | 본문 완성 후 | 1~2쪽 문서면 건너뜀 |

---

## 레시피 1: 기존 문서 분석

기존 문서에 추가/수정 시 먼저 분석.

```python
hwp.open("existing.hwpx")

# 1. 전체 텍스트 확인
full_text = hwp.get_text_file(format='UNICODE', option='')
print(full_text[:2000])  # 처음 2000자

# 2. 사용된 스타일 확인
used_styles = hwp.get_used_style_dict(as_='list')
print("사용된 스타일:", used_styles)

# 3. 페이지 설정 확인
# ⚠ as_="eng" 생략 시 기본값 "kor" → 한글 키 반환 (ex: '위쪽', '왼쪽')
# 레시피 2에서 영문 키 접근 시 반드시 as_="eng" 필요
pagedef = hwp.get_pagedef_as_dict(as_="eng")
print("용지 설정:", pagedef)

# 4. 컨트롤(표, 이미지 등) 확인
for ctrl in hwp.ctrl_list:
    print(f"  {ctrl.CtrlID}: {ctrl.UserDesc}")

# 5. 번호 체계 파악
# → 텍스트에서 패턴 확인: 장(제N장), 절(N.1), □○-· 등
```

**번호 체계 파악 체크리스트:**
- 장(제N장), 절(N.1), 소절(N.1.1) 구조 여부
- 기호 계층: □ → ○ → - → · → ※ 또는 다른 체계
- 표/그림 캡션 형식: `<표 N-M>` 또는 `[표 N-M]`
- 출처 표기: `자료:` / `주:` / `출처:`
- 어미: ~임, ~이다, ~합니다, ~함

---

## 레시피 2: 용지 설정 (필요할 때만)

A4 세로 기본값이면 **건너뛴다**.

```python
# ⚠ as_="eng" 필수: 기본(as_="kor")은 한글 키 반환 → 영문 키 접근 시 KeyError
pagedef = hwp.get_pagedef_as_dict(as_="eng")
if pagedef['TopMargin'] != 20 or pagedef['LeftMargin'] != 20:
    pagedef['TopMargin'] = 20
    pagedef['BottomMargin'] = 15
    pagedef['LeftMargin'] = 20
    pagedef['RightMargin'] = 20
    hwp.set_pagedef(pagedef)
```

→ 상세: `/hwpx-page`

---

## 레시피 3: 스타일 온디맨드 설정

**원칙**: 스타일은 처음 사용할 때 확인하고, 부적합하면 그때 편집.

```python
# 시나리오 A: 제목을 처음 입력할 때
used = hwp.get_style_dict(as_='list')
# "개요 1"이 있는지, 적합한지 확인 후 (ss()는 레시피 4에서 정의)
for _ in range(3): hwp.set_style("개요 1")
# 부적합하면 → /hwpx-style 의 C절 패턴으로 수정

# 시나리오 B: 여러 스타일이 한꺼번에 필요할 때 (보고서)
# → /hwpx-style 의 G절 배치 생성 패턴 사용
# 이 경우에만 사전 설정이 합리적
```

→ 상세: `/hwpx-style`

---

## 레시피 4: 본문 작성 (고속 입력)

### 기본 패턴: set_style → insert_text → BreakPara 반복

```python
# HWP 스타일 적용 버그 대응: 3번 연타 헬퍼 (모든 패턴에서 공통 사용)
def ss(hwp, name):
    for _ in range(3): hwp.set_style(name)

# 간단 보고서
ss(hwp, "개요 1")
hwp.insert_text("보고서 제목")
hwp.BreakPara()

ss(hwp, "바탕글")
hwp.insert_text("본문 첫 단락 전체를 한 번에 입력한다. 문장마다 나누지 않고 단락 전체를 하나의 insert_text로 처리한다.")
hwp.BreakPara()

ss(hwp, "개요 2")
hwp.insert_text("1.1 배경")
hwp.BreakPara()

ss(hwp, "바탕글")
hwp.insert_text("배경 설명 내용을 한 단락으로 입력한다.")
hwp.BreakPara()
```

### 실전 보고서 패턴 (표준 번호 체계)

**.sty import된 경우** — 기호 자동 출력 → insert_text에 기호 제외:

```python
def ss(hwp, name):
    for _ in range(3): hwp.set_style(name)  # HWP 버그 대응

# 절 제목
ss(hwp, "개요 2")
hwp.insert_text("3.1 해외 시장·산업동향")
hwp.BreakPara()

ss(hwp, "□ 대주제")
hwp.insert_text("글로벌 반도체 시장 현황")   # 기호 없이 내용만
hwp.BreakPara()

ss(hwp, "○ 중주제")
hwp.insert_text("반도체 시장은 TSMC, 삼성전자 등 주요 파운드리가 글로벌 공급을 주도")
hwp.BreakPara()

ss(hwp, "- 소항목")
hwp.insert_text("(점유율) TSMC 54.4%, 삼성전자 16.5%")
hwp.BreakPara()

ss(hwp, "※ 참고")
hwp.insert_text("상기 점유율은 2024년 기준이며 IDM 자체 생산분 제외")
hwp.BreakPara()
```

**.sty 없는 폴백** — 기호 직접 포함:

```python
# ss() 헬퍼는 레시피 4 기본 패턴 앞에 정의되어 있음
ss(hwp, "개요 2")
hwp.insert_text("3.1 해외 시장·산업동향")
hwp.BreakPara()

ss(hwp, "바탕글")
hwp.insert_text("□ 글로벌 반도체 시장 현황")
hwp.BreakPara()

hwp.insert_text("○ 반도체 시장은 TSMC, 삼성전자 등 주요 파운드리가 글로벌 공급을 주도")
hwp.BreakPara()

hwp.insert_text("- (점유율) TSMC 54.4%, 삼성전자 16.5%")
hwp.BreakPara()

hwp.insert_text("※ 상기 점유율은 2024년 기준이며 IDM 자체 생산분 제외")
hwp.BreakPara()
```

### 속도 최적화 원칙

- **단락 전체를 한 번의 insert_text()로 입력** (문장마다 나누지 않음)
- 500자 초과 시에만 분할
- set_style()과 insert_text()만 반복 → 중간 검증 최소화
- BreakPara()는 단락 끝마다 1회

---

## 레시피 5: 장 표지 생성

```python
hwp.BreakPage()

# 빈 줄 (페이지 중간)
for _ in range(10):
    hwp.BreakPara()

# 장 제목
# set_para AlignType: 문자열("Center") 또는 정수(3) 모두 가능. 정수 3=가운데(HWP COM 내부 매핑)
hwp.set_para(AlignType="Center")
hwp.set_font(Height=20, Bold=True)
hwp.insert_text("제2장 시장 동향")
hwp.BreakPara()

# 다음 페이지
hwp.BreakPage()
ss(hwp, "바탕글")  # 본문 복귀
```

→ 상세: `/hwpx-page` E절

---

## 레시피 6: 표 삽입 + 캡션/출처

```python
# 1. 캡션
ss(hwp, "바탕글")  # 이전 스타일 초기화 ★ (/hwpx-table J절 동일 패턴)
hwp.set_para(AlignType=3)
hwp.set_font(Bold=True, Height=10)
hwp.insert_text("<표 1-1> 글로벌 반도체 시장 규모")
hwp.BreakPara()

# 2. 단위 (필요시)
hwp.set_font(Bold=False, Height=9)
hwp.set_para(AlignType=2)
hwp.insert_text("(단위: 억 달러, %)")
hwp.BreakPara()

# 3. 표 생성 ★ treat_as_char=True
hwp.create_table(rows=4, cols=4, treat_as_char=True)

# 4. 헤더 + 데이터 입력
# → /hwpx-table J절 패턴 참조

# 5. 표 탈출 ★
hwp.MoveParentList()
hwp.MoveDocEnd()
assert not hwp.is_cell(), "표 탈출 실패!"

# 6. 출처
hwp.BreakPara()
hwp.set_font(Bold=False, Height=9)
hwp.set_para(AlignType=1)
hwp.insert_text("자료: WSTS(2024), World Semiconductor Trade Statistics")
hwp.BreakPara()

# 7. 본문 복귀
ss(hwp, "바탕글")
```

→ 상세: `/hwpx-table`

---

## 레시피 7: 머리말/꼬리말 (본문 완성 후)

본문 작성이 끝난 후 필요시 추가.

```python
# 꼬리말 - 쪽번호 (insert_ctrl 방식 — HAction.Execute는 비활성화됨)
pset = hwp.HParameterSet.HHeaderFooter
hwp.HAction.GetDefault("InsertFooter", pset.HSet)
hwp.insert_ctrl("foot", pset.HSet)   # 자동으로 편집 모드 진입
hwp.ParagraphShapeAlignCenter()
hwp.InsertPageNum()
hwp.Run("CloseEx")
```

→ 상세: `/hwpx-page` C절

---

## 레시피 8: 최종 검토 + 저장

```python
# 1. 문서 시작으로
hwp.MoveDocBegin()

# 2. 페이지별 텍스트 확인
for i in range(hwp.PageCount):
    text = hwp.get_page_text(pgno=i)
    print(f"--- 페이지 {i+1} ---")
    print(text[:200])

# 3. 누락 확인
print(f"총 페이지: {hwp.PageCount}")
print(f"수정 여부: {hwp.is_modified}")

# 4. 저장 ⚠ format 명시 필수 (기본값 'HWP')
hwp.save_as("C:/output/report.hwpx", format="HWPX")
print("저장 완료")
```

---

## 스타일 프리셋 (문서 유형별)

### 프리셋 A: 실전 보고서 (9수준)

| 수준 | 크기 | 굵기 | 정렬 | 줄간격 | 형식 |
|------|------|------|------|--------|------|
| 개요 1 (장) | 18pt | ○ | 가운데 | 160% | 제1장 서론 |
| 개요 2 (절) | 14pt | ○ | 왼쪽 | 160% | 1.1 배경 |
| 개요 3 (소절) | 12pt | ○ | 왼쪽 | 160% | 1.1.1 현황 |
| □ 대주제 | 11pt | ○ | 양쪽 | 170% | □ 내용 |
| ○ 중주제 | 11pt | × | 양쪽 | 170% | ○ 내용 |
| - 소항목 | 10pt | × | 양쪽 | 170% | - 내용 |
| · 세부 | 10pt | × | 양쪽 | 170% | · 내용 |
| ※ 참고 | 9pt | × | 양쪽 | 160% | ※ 내용 |
| 가. 나열 | 10pt | × | 양쪽 | 170% | 가. 내용 |

→ 설정 코드: `/hwpx-style` G절 + H절

### 프리셋 B: 간단 보고서

개요 1(18pt/가운데) + 개요 2(14pt) + 개요 3(12pt) + 바탕글(11pt/170%)

### 프리셋 C: 공문서

개요 1(16pt/가운데) + 개요 2(12pt) + 바탕글(10pt/160%)

---

## 문서 유형별 온디맨드 흐름

### 유형 1: 실전 보고서 ★

```
본문 시작: 제목 입력 → 개요 1 스타일 부적합? → 그때 편집
    ↓
본문 계속: 커스텀 스타일(□, ○) 필요? → 그때 배치 생성
    ↓
표 필요 시점: 캡션 → 표 생성 → 데이터 → 출처
    ↓
본문 완성 후: 꼬리말 쪽번호 추가
    ↓
검토 + 저장
```

### 유형 2: 간단 보고서

```
개요 1 → 제목 → 바탕글 → 본문 → 저장
대부분 설정 건너뜀
```

### 유형 3: 표 중심 문서

```
(용지: 표가 넓으면 가로로 변경)
    ↓
캡션 → 표 생성 → 데이터 → 탈출 → 출처
    ↓
저장
```

---

## 구간별 검증 게이트

| 게이트 | 시점 | 검증 방법 |
|--------|------|----------|
| G1 | 스타일 설정 후 | `hwp.get_style()` → 적용 확인 |
| G2 | 섹션 완료 시 | `hwp.get_page_text()` → 내용 확인 |
| G3 ⛔ | 표 생성 후 | `hwp.is_cell()` → **False 필수** |
| G4 | 문서 완료 시 | `hwp.PageCount`, 전체 텍스트 확인 + 저장 |

**G3은 FATAL** — 표 안에서 본문 입력 시 내용 유실 위험

---

## 에러 처리

### 스타일이 없음
```python
try:
    ss(hwp, "개요 1")
except:
    print("개요 1 스타일 없음 → 바탕글 사용 후 직접 서식")
    ss(hwp, "바탕글")
    hwp.set_font(Height=18, Bold=True)
    hwp.set_para(AlignType="Center")  # 문자열 권장. 정수 3도 동작(HWP COM 내부: 3=가운데)
```

### 표 안에 갇힘
```python
if hwp.is_cell():
    hwp.MoveParentList()
    hwp.MoveDocEnd()
    if hwp.is_cell():  # 재시도
        hwp.Run("CloseEx")
```

### 문서가 길어져 위치 혼동
```python
# 항상 명시적 위치 이동
hwp.MoveDocEnd()          # 문서 끝
hwp.goto_page(5)          # 5페이지
pos = hwp.get_pos()       # 위치 저장
hwp.set_pos(*pos)         # 위치 복원
```

---

## 참조

- 다른 skill: `/hwpx-style`, `/hwpx-table`, `/hwpx-format`, `/hwpx-page`, `/hwpx-insert`
- CLAUDE.md: 기본 조작 (열기/저장/텍스트입력/커서이동)
- 스타일 프리셋 상세: `/hwpx-style` H절
