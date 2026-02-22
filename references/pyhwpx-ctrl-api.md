# pyhwpx Ctrl 클래스 + ParamHelpers Reference

---

## 1. Ctrl 클래스

HWP 문서의 모든 객체(표, 이미지, 텍스트박스, 각주/미주 등)를 다루는 클래스.
문서는 연결 리스트 구조이며, `hwp.HeadCtrl`에서 `.Next`로 순회.

### 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `CtrlCh` | int | 컨트롤 문자 (1-31). 표=11, 각주/미주=17 |
| `CtrlID` | str | 4자 이내 식별자 |
| `Next` | Ctrl | 다음 컨트롤 |
| `Prev` | Ctrl | 이전 컨트롤 |
| `Properties` | HParameterSet | 속성 파라미터 셋 (RW) |
| `UserDesc` | str | 유형 한국어 설명 |

### CtrlID 목록

| CtrlID | 설명 | 비고 |
|--------|------|------|
| `secd` | 구역 정의 | 항상 첫 번째 |
| `cold` | 단 정의 | |
| `tbl` | 표 | CtrlCh=11 |
| `gso` | 그리기 개체 (이미지/도형/글상자) | |
| `fn` | 각주 | CtrlCh=17 |
| `en` | 미주 | CtrlCh=17 |
| `eqed` | 수식 | |
| `head` | 머리말 | |
| `foot` | 꼬리말 | |
| `bokm` / `%bmk` | 책갈피 | |
| `%hlk` | 하이퍼링크 | |
| `%mmg` | 메일머지 | |
| `atno` | 자동 번호 | |
| `pgct` | 페이지 수 | |
| `pghd` | 감추기 | |
| `pgnp` | 새 번호 | |
| `tcmt` | 주석 | |
| `tdut` | 변경 추적 | |

### 메서드

#### GetAnchorPos(type_=0) -> HParameterSet
컨트롤 앵커 위치 반환.
- `type_`: 0=현재 목록, 1=최상위, 2=루트
- 반환: ListParaPos ParameterSet 또는 None

#### GetCtrlInstID() -> str (한글2024+)
고유 인스턴스 ID (10자리 숫자 문자열).

### 순회 패턴

```python
# 모든 컨트롤 순회
ctrl = hwp.HeadCtrl
while ctrl:
    print(f"{ctrl.CtrlID}: {ctrl.UserDesc}")
    ctrl = ctrl.Next

# ⚠ get_ctrl_by_ctrl_id BROKEN — 사용 금지
# 구현: ctrl.UserDesc == ctrl_id 비교
# 그러나 UserDesc는 한국어("표","그림","각주","미주","머리말","꼬리말")
# → 영문 CtrlID("tbl","gso","fn","en","head","foot") 전달 시 항상 빈 리스트!
# 반드시 ctrl_list + UserDesc 필터 사용:
tables    = [c for c in hwp.ctrl_list if c.UserDesc == "표"]
images    = [c for c in hwp.ctrl_list if c.UserDesc == "그림"]
footnotes = [c for c in hwp.ctrl_list if c.UserDesc == "각주"]
endnotes  = [c for c in hwp.ctrl_list if c.UserDesc == "미주"]
headers   = [c for c in hwp.ctrl_list if "머리말" in c.UserDesc]  # 실제 UserDesc: "머리말(양쪽)"
footers   = [c for c in hwp.ctrl_list if "꼬리말" in c.UserDesc]  # 실제 UserDesc: "꼬리말(양쪽)"
for tbl in tables:
    print(f"표: {tbl.UserDesc}")

# ctrl_list 사용 (secd, cold 제외)
for ctrl in hwp.ctrl_list:
    print(f"{ctrl.CtrlID}: {ctrl.UserDesc}")
```

### 컨트롤 조작

```python
# 컨트롤 선택
hwp.select_ctrl(ctrl)

# 컨트롤로 이동
hwp.move_to_ctrl(ctrl)

# 컨트롤 삭제
hwp.delete_ctrl(ctrl)

# 컨트롤 위치 가져오기
pos = hwp.get_ctrl_pos(ctrl, as_tuple=True)  # (list, para, pos)
```

---

## 2. XHwpDocuments 클래스

### 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `Active_XHwpDocument` | XHwpDocument | 활성 문서 |
| `Count` | int | 문서 수 |

### 메서드

#### Add(isTab=False) -> XHwpDocument
새 문서 추가. `isTab=True`이면 탭으로.

#### Close(isDirty=False)
활성 문서 닫기.

#### FindItem(lDocID) -> XHwpDocument | None
문서 ID로 검색.

---

## 3. XHwpDocument 클래스

### 속성

| 속성 | 타입 | 설명 |
|------|------|------|
| `DocumentID` | int | 문서 고유 ID |
| `EditMode` | int | 편집 모드 |
| `Format` | str | 문서 형식 |
| `FullName` | str | 전체 경로 |
| `Modified` | bool | 수정 여부 |
| `Path` | str | 폴더 경로 |
| `XHwpCharacterShape` | object | 글자 모양 |
| `XHwpParagraphShape` | object | 문단 모양 |
| `XHwpDocumentInfo` | object | 문서 정보 |
| `XHwpFind` | object | 검색 |
| `XHwpPrint` | object | 인쇄 |
| `XHwpRange` | object | 범위 |
| `XHwpSelection` | object | 선택 영역 |
| `XHwpSummaryInfo` | object | 요약 정보 |
| `XHwpFormCheckButtons` | object | 체크박스 양식 |
| `XHwpFormComboBoxs` | object | 콤보박스 양식 |
| `XHwpFormEdits` | object | 편집 양식 |
| `XHwpFormPushButtons` | object | 푸시버튼 양식 |
| `XHwpFormRadioButtons` | object | 라디오버튼 양식 |
| `XHwpSendMail` | object | 메일 전송 |

---

## 4. ParamHelpers

파라미터 변환 헬퍼. 별도 동작 없이 변환만 수행.

### HeadType(heading_type) -> int
문단 유형 결정.

| 값 | heading_type | 설명 |
|----|-------------|------|
| (enum) | `'None'` | 일반 문단 |
| (enum) | `'Outline'` | 개요 문단 |
| (enum) | `'Number'` | 번호 문단 |
| (enum) | `'Bullet'` | 글머리표 문단 |

```python
from pyhwpx import Hwp
hwp = Hwp()
ht = hwp.HeadType('Outline')  # 개요 유형
```

### HwpLineType(line_type='Solid') -> int
선 유형 결정.

| 값 | 이름 | 설명 |
|----|------|------|
| 0 | None | 없음 |
| 1 | Solid | 실선 |
| 2 | Dash | 파선 |
| 3 | Dot | 점선 |
| 4 | DashDot | 일점쇄선 |
| 5 | DashDotDot | 이점쇄선 |
| 6 | LongDash | 긴 파선 |
| 7 | Circle | 원형 |
| 8 | DoubleSlim | 이중 가는 선 |
| 9 | SlimThick | 가는-굵은 |
| 10 | ThickSlim | 굵은-가는 |
| 11 | SlimThickSlim | 가는-굵은-가는 |

### HwpLineWidth(line_width='0.1mm') -> int
선 굵기 결정 (16단계).

| 값 | 굵기 | | 값 | 굵기 |
|----|------|-|----|------|
| 0 | 0.1mm | | 8 | 0.6mm |
| 1 | 0.12mm | | 9 | 0.7mm |
| 2 | 0.15mm | | 10 | 1.0mm |
| 3 | 0.2mm | | 11 | 1.5mm |
| 4 | 0.25mm | | 12 | 2.0mm |
| 5 | 0.3mm | | 13 | 3.0mm |
| 6 | 0.4mm | | 14 | 4.0mm |
| 7 | 0.5mm | | 15 | 5.0mm |

### NumberFormat(num_format) -> int
개요 번호 형식.

| 값 | 이름 | 표시 |
|----|------|------|
| 0 | Digit | 1 2 3 |
| 1 | CircledDigit | ① ② ③ |
| 2 | RomanCapital | I II III |
| 3 | RomanSmall | i ii iii |
| 4 | LatinCapital | A B C |
| 5 | LatinSmall | a b c |
| 6 | CircledLatinCapital | Ⓐ Ⓑ Ⓒ |
| 7 | CircledLatinSmall | ⓐ ⓑ ⓒ |
| 8 | HangulSyllable | 가 나 다 |
| 9 | CircledHangulSyllable | ㉮ ㉯ ㉰ |
| 10 | HangulJamo | ㄱ ㄴ ㄷ |
| 11 | CircledHangulJamo | ㉠ ㉡ ㉢ |
| 12 | HangulPhonetic | 일 이 삼 |
| 13 | Ideograph | 一 二 三 |
| 14 | CircledIdeograph | ㊀ ㊁ ㊂ |
| 15 | DecagonCircle | 갑 을 병 |
| 16 | DecagonCircleHanja | 甲 乙 丙 |

```python
# 개요 번호 설정 패턴
pset = hwp.HParameterSet.HSecDef
hwp.HAction.GetDefault("OutlineNumber", pset.HSet)
pset.OutlineShape.StrFormatLevel0 = "^1."
pset.OutlineShape.NumFormatLevel0 = hwp.NumberFormat("RomanCapital")
pset.OutlineShape.StartNumber0 = 1
pset.OutlineShape.NewList = 0
pset.HSet.SetItem("ApplyClass", 24)
pset.HSet.SetItem("ApplyTo", 3)
hwp.HAction.Execute("OutlineNumber", pset.HSet)
```

### PicEffect(pic_effect='RealPic') -> int
이미지 효과.

| 값 | pic_effect | 설명 |
|----|-----------|------|
| (enum) | `'RealPic'` | 효과 없음 |
| (enum) | `'GrayScale'` | 그레이스케일 |
| (enum) | `'BlackWhite'` | 흑백 |

### hwp_unit_to_mili(hwp_unit) -> float (staticmethod)
HwpUnit → mm 변환. `HwpUnit / 7200 * 25.4` (소수점 3자리 반올림).

---

## 5. 유틸리티 함수 (독립)

| 함수 | 반환 | 설명 |
|------|------|------|
| `addr_to_tuple(addr)` | (row, col) | `"A1"` → `(0, 0)` |
| `tuple_to_addr(row, col)` | str | `(0, 0)` → `"A1"` |
| `check_registry_key(key)` | bool | 레지스트리 키 확인 |
| `excel_address_to_tuple_zero_based(addr)` | (row, col) | Excel 주소 → 0-based 튜플 |
| `rename_duplicates_in_list(lst)` | list | 중복 이름에 번호 추가 |
| `com_initialized()` | bool | COM 초기화 여부 |
