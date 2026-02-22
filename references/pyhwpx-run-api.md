# pyhwpx Run API Reference

> `hwp.Run("ActionID")` 또는 `hwp.ActionName()`으로 HWP 액션 실행.
> 대부분 bool 반환, 파라미터 없는 단순 실행.
> HWP 버전에 따라 지원 범위 다름 → `hwp.is_action_enable("ActionID")` 사전 확인 권장.

---

## 1. 텍스트/단락 분리

| 메서드 | 설명 | 단축키 |
|--------|------|--------|
| `BreakPara()` | 단락 분리 (Enter) | Enter |
| `BreakLine()` | 소프트 줄 바꿈 (단락 속성 유지) | Shift+Enter |
| `BreakPage()` | 쪽 나누기 | Ctrl+Enter |
| `BreakSection()` | 구역 나누기 | Shift+Alt+Enter |
| `BreakColumn()` | 단 나누기 | Ctrl+Shift+Enter |
| `BreakColDef()` | 단 정의 삽입 | Ctrl+Alt+Enter |

```python
hwp.insert_text("첫 번째 단락")
hwp.BreakPara()
hwp.insert_text("두 번째 단락")
hwp.BreakPage()
hwp.insert_text("새 페이지 시작")
```

---

## 2. 글자 서식

### 토글 메서드

| 메서드 | 설명 | 단축키 |
|--------|------|--------|
| `CharShapeBold()` | 굵게 | Ctrl+B |
| `CharShapeItalic()` | 기울임 | Ctrl+I |
| `CharShapeUnderline()` | 밑줄 | Ctrl+U |
| `CharShapeCenterline()` | 취소선 | |
| `CharShapeSuperscript()` | 위첨자 | Shift+Alt+P |
| `CharShapeSubscript()` | 아래첨자 | Shift+Alt+S |
| `CharShapeNormal()` | 모든 글자 서식 해제 | Shift+Alt+C |
| `CharShapeEmboss()` | 양각 | |
| `CharShapeEngrave()` | 음각 | |
| `CharShapeShadow()` | 그림자 | |
| `CharShapeOutline()` | 외곽선 | |

### 크기/간격 조정

| 메서드 | 설명 |
|--------|------|
| `CharShapeHeightIncrease()` | 글꼴 크기 1pt 증가 |
| `CharShapeHeightDecrease()` | 글꼴 크기 1pt 감소 |
| `CharShapeWidthIncrease()` | 글자 너비 1% 증가 |
| `CharShapeWidthDecrease()` | 글자 너비 1% 감소 |
| `CharShapeSpacingIncrease()` | 자간 1% 증가 (최대 50%) |
| `CharShapeSpacingDecrease()` | 자간 1% 감소 (최소 -50%) |

### 글꼴 전환

| 메서드 | 설명 |
|--------|------|
| `CharShapeTypeface()` | 서체 선택 |
| `CharShapeNextFaceName()` | 다음 글꼴 (Shift+Alt+F) |
| `CharShapePrevFaceName()` | 이전 글꼴 (Alt+Shift+G) |
| `CharShapeLang()` | 글자 언어 설정 |

### 글자색

| 메서드 | 색상 |
|--------|------|
| `CharShapeTextColorBlack()` | 검정 |
| `CharShapeTextColorRed()` | 빨강 |
| `CharShapeTextColorGreen()` | 초록 |
| `CharShapeTextColorBlue()` | 파랑 |
| `CharShapeTextColorYellow()` | 노랑 |
| `CharShapeTextColorViolet()` | 보라 |
| `CharShapeTextColorBluish()` | 청록 |
| `CharShapeTextColorWhite()` | 흰색 |

---

## 3. 문단 서식

### 정렬

| 메서드 | 정렬 | AlignType |
|--------|------|-----------|
| `ParagraphShapeAlignLeft()` | 왼쪽 | 1 |
| `ParagraphShapeAlignCenter()` | 가운데 | 3 |
| `ParagraphShapeAlignRight()` | 오른쪽 | 2 |
| `ParagraphShapeAlignJustify()` | 양쪽 | 0 |
| `ParagraphShapeAlignDistribute()` | 배분 | 4 |
| `ParagraphShapeAlignDivision()` | 나눔 | |

### 여백/간격

| 메서드 | 설명 |
|--------|------|
| `ParagraphShapeIncreaseLeftMargin()` | 왼쪽 여백 증가 |
| `ParagraphShapeDecreaseLeftMargin()` | 왼쪽 여백 감소 |
| `ParagraphShapeIncreaseRightMargin()` | 오른쪽 여백 증가 |
| `ParagraphShapeDecreaseRightMargin()` | 오른쪽 여백 감소 |
| `ParagraphShapeIncreaseMargin()` | 양쪽 여백 증가 |
| `ParagraphShapeDecreaseMargin()` | 양쪽 여백 감소 |
| `ParagraphShapeIncreaseLineSpacing()` | 줄간격 증가 |
| `ParagraphShapeDecreaseLineSpacing()` | 줄간격 감소 |

### 들여쓰기

| 메서드 | 설명 |
|--------|------|
| `ParagraphShapeIndentPositive()` | 첫줄 들여쓰기 증가 |
| `ParagraphShapeIndentNegative()` | 첫줄 들여쓰기 감소 |
| `ParagraphShapeIndentAtCaret()` | 첫줄 내어쓰기 |

### 기타

| 메서드 | 설명 |
|--------|------|
| `ParagraphShapeProtect()` | 단락 보호 토글 |
| `ParagraphShapeSingleRow()` | 한 줄 모드 토글 |
| `ParagraphShapeWithNext()` | 다음 단락과 함께 |

---

## 4. 커서 이동

### 절대 이동

| 메서드 | 이동 위치 |
|--------|----------|
| `MoveDocBegin()` | 문서 시작 |
| `MoveDocEnd()` | 문서 끝 |
| `MoveLineBegin()` | 줄 시작 |
| `MoveLineEnd()` | 줄 끝 |
| `MoveParaBegin()` | 문단 시작 |
| `MoveParaEnd()` | 문단 끝 |
| `MoveWordBegin()` | 단어 시작 |
| `MoveWordEnd()` | 단어 끝 |
| `MovePageBegin()` | 쪽 시작 |
| `MovePageEnd()` | 쪽 끝 |
| `MoveListBegin()` | 목록 시작 |
| `MoveListEnd()` | 목록 끝 |
| `MoveTopLevelBegin()` | 최상위 문서 시작 |
| `MoveTopLevelEnd()` | 최상위 문서 끝 |
| `MoveRootList()` | 루트 목록 |
| `MoveParentList()` | 부모 목록 |

### 상대 이동

| 메서드 | 이동 | 비고 |
|--------|------|------|
| `MoveNextChar()` | 다음 글자 | 현재 목록 |
| `MovePrevChar()` | 이전 글자 | 현재 목록 |
| `MoveNextPos()` | 다음 위치 | 하위 목록 진입 |
| `MovePrevPos()` | 이전 위치 | 하위 목록 진입 |
| `MoveNextPosEx()` | 다음 위치 | 머리말/꼬리말/각주/텍스트박스 포함 |
| `MovePrevPosEx()` | 이전 위치 | 머리말/꼬리말/각주/텍스트박스 포함 |
| `MoveNextWord()` | 다음 단어 | |
| `MovePrevWord()` | 이전 단어 | |
| `MoveUp()` / `MoveDown()` | 위/아래 | 논리적 |
| `MoveLeft()` / `MoveRight()` | 왼쪽/오른쪽 | 논리적 |
| `MoveLineUp()` / `MoveLineDown()` | 한 줄 위/아래 | |
| `MovePageUp()` / `MovePageDown()` | 페이지 위/아래 | |
| `MoveNextParaBegin()` | 다음 문단 시작 | |
| `MovePrevParaBegin()` | 이전 문단 시작 | |
| `MoveNextColumn()` / `MovePrevColumn()` | 다음/이전 단 | |
| `MoveSectionUp()` / `MoveSectionDown()` | 이전/다음 구역 | |

### 선택하며 이동 (MoveSel*)

모든 Move* 에 대응하는 `MoveSel*` 변형 존재:

```python
hwp.MoveSelDocBegin()     # 문서 시작까지 선택
hwp.MoveSelDocEnd()       # 문서 끝까지 선택
hwp.MoveSelLineEnd()      # 줄 끝까지 선택
hwp.MoveSelNextWord()     # 다음 단어까지 선택
hwp.MoveSelParaEnd()      # 문단 끝까지 선택
```

전체 목록: `MoveSelDocBegin/End`, `MoveSelLineBegin/End`, `MoveSelParaBegin/End`,
`MoveSelWordBegin/End`, `MoveSelPageUp/Down`, `MoveSelListBegin/End`,
`MoveSelTopLevelBegin/End`, `MoveSelUp/Down`, `MoveSelLeft/Right`,
`MoveSelLineUp/Down`, `MoveSelNextChar/PrevChar`, `MoveSelNextPos/PrevPos`,
`MoveSelNextWord/PrevWord`, `MoveSelNextParaBegin/PrevParaBegin`,
`MoveSelViewUp/Down`

---

## 5. 선택

| 메서드 | 설명 | 단축키 |
|--------|------|--------|
| `Select()` | 선택 모드 | F3 |
| `SelectAll()` | 전체 선택 | Ctrl+A |
| `SelectColumn()` | 셀 블록 선택 | F4 |
| `SelectCtrlFront()` | 앞쪽 컨트롤 선택 | |
| `SelectCtrlReverse()` | 뒤쪽 컨트롤 선택 | |
| `UnSelectCtrl()` | 컨트롤 선택 해제 | |

---

## 6. 삭제

| 메서드 | 설명 | 파라미터 |
|--------|------|---------|
| `Delete(delete_ctrl=True)` | Delete 키 | delete_ctrl: bool |
| `DeleteBack(delete_ctrl=True)` | Backspace | delete_ctrl: bool |
| `DeleteLine(delete_ctrl=True)` | 줄 전체 삭제 | Ctrl+Y |
| `DeleteLineEnd(delete_ctrl=True)` | 줄 끝까지 삭제 | Alt+Y |
| `DeleteWord(delete_ctrl=True)` | 단어 삭제 | Ctrl+T |
| `DeleteWordBack(delete_ctrl=True)` | 역방향 단어 삭제 | |
| `Erase()` | 선택 영역 삭제 | bool 반환 |
| `DeletePage()` | 페이지 삭제 | 한글2018+ |
| `DeleteField()` | 필드만 삭제(내용 유지) | bool 반환 |

---

## 7. 복사/붙여넣기

| 메서드 | 설명 |
|--------|------|
| `Copy()` | 복사 |
| `Cut(remove_cell=True)` | 잘라내기 |
| `Paste()` | 붙여넣기 |
| `PasteSpecial()` | 선택하여 붙여넣기 |
| `CopyPage()` | 쪽 복사 (한글2014+) |
| `PastePage()` | 쪽 붙여넣기 (한글2014+) |

---

## 8. 파일 작업

| 메서드 | 설명 | 비고 |
|--------|------|------|
| `FileNew()` | 새 문서 창 | |
| `FileNewTab()` | 새 탭 | |
| `FileOpen()` | 열기 다이얼로그 | UI |
| `FileClose()` | 닫기 | |
| `FileSave()` | 저장 | `hwp.save()` 권장 |
| `FileSaveAs()` | 다른 이름으로 | UI |
| `FileQuit()` | 종료 | |

---

## 9. 되돌리기

| 메서드 | 설명 |
|--------|------|
| `Undo()` | 실행 취소 |
| `Redo()` | 다시 실행 |

---

## 10. 주석/각주

| 메서드 | 설명 |
|--------|------|
| `Comment()` | 새 주석 |
| `CommentDelete()` | 주석 삭제 |
| `CommentModify()` | 주석 수정 |
| `InsertFootnote()` | 각주 삽입 |
| `InsertEndnote()` | 미주 삽입 |
| `NoteDelete()` | 각주/미주 삭제 |
| `NoteModify()` | 각주/미주 수정 |
| `NoteToNext()` / `NoteToPrev()` | 다음/이전 각주 이동 |

---

## 11. 표 작업

### 행/열 조작

| 메서드 | 설명 |
|--------|------|
| `TableAppendRow()` | 행 추가 (아래) |
| `TableSubtractRow()` | 행 제거 |
| `TableDeleteCell(remain_cell=False)` | 셀 삭제 (셀 블록 모드 필요) |
| `TableMergeCell()` | 셀 합치기 |
| `TableSplitCell()` | 셀 나누기 |
| `TableMergeTable()` | 표 병합 |
| `TableSplitTable()` | 표 분할 |
| `TableDistributeCellWidth()` | 열 너비 균등 |
| `TableDistributeCellHeight()` | 행 높이 균등 |

### 셀 이동

| 메서드 | 설명 |
|--------|------|
| `TableLeftCell()` / `TableRightCell()` | 좌/우 셀 |
| `TableRightCellAppend()` | 우측 셀 (필요시 추가) |
| `TableUpperCell()` / `TableLowerCell()` | 상/하 셀 |
| `TableColBegin()` / `TableColEnd()` | 행 첫/끝 셀 |
| `TableColPageUp()` / `TableColPageDown()` | 열 첫/끝 셀 |

### 셀 선택

| 메서드 | 설명 |
|--------|------|
| `TableCellBlock()` | 셀 블록 모드 |
| `TableCellBlockRow()` | 행 전체 선택 |
| `TableCellBlockCol()` | 열 전체 선택 |
| `TableCellBlockExtend()` | 셀 블록 확장 |

### 셀 정렬 (9방향)

| 메서드 | 위치 |
|--------|------|
| `TableCellAlignLeftTop()` | 왼쪽 위 |
| `TableCellAlignLeftCenter()` | 왼쪽 가운데 |
| `TableCellAlignLeftBottom()` | 왼쪽 아래 |
| `TableCellAlignCenterTop()` | 가운데 위 |
| `TableCellAlignCenterCenter()` | 가운데 가운데 |
| `TableCellAlignCenterBottom()` | 가운데 아래 |
| `TableCellAlignRightTop()` | 오른쪽 위 |
| `TableCellAlignRightCenter()` | 오른쪽 가운데 |
| `TableCellAlignRightBottom()` | 오른쪽 아래 |

### 셀 테두리

| 메서드 | 설명 |
|--------|------|
| `TableCellBorderAll()` | 모든 테두리 |
| `TableCellBorderNo()` | 테두리 없음 |
| `TableCellBorderOutside()` | 바깥 테두리 |
| `TableCellBorderInside()` | 안쪽 테두리 |
| `TableCellBorderInsideHorz()` | 안쪽 가로 |
| `TableCellBorderInsideVert()` | 안쪽 세로 |
| `TableCellBorderTop/Bottom/Left/Right()` | 개별 방향 |
| `TableCellBorderDiagonalDown/Up()` | 대각선 |

### 크기 조정

`TableResizeCellUp/Down/Left/Right()`, `TableResizeUp/Down/Left/Right()`,
`TableResizeLineUp/Down/Left/Right()`, `TableResizeExUp/Down/Left/Right()`

### 수식/계산

| 메서드 | 설명 |
|--------|------|
| `TableFormulaSumAuto/Hor/Ver()` | 합계 (블록/가로/세로) |
| `TableFormulaAvgAuto/Hor/Ver()` | 평균 |
| `TableFormulaProAuto/Hor/Ver()` | 곱 |
| `TableAutoFill()` | 자동 채우기 |
| `TableInsertComma()` / `TableDeleteComma()` | 천 단위 구분 기호 |

---

## 12. 도형/그리기 객체

### 선택/탐색

| 메서드 | 설명 |
|--------|------|
| `ShapeObjSelect()` | 프레임 도구 선택 |
| `ShapeObjNextObject()` / `ShapeObjPrevObject()` | 다음/이전 개체 |

### 정렬

`ShapeObjAlignLeft/Center/Right/Top/Middle/Bottom()`
`ShapeObjAlignWidth/Height/Size()` — 너비/높이/크기 맞춤
`ShapeObjAlignHorzSpacing/VertSpacing()` — 간격 균등

### 이동/크기

`ShapeObjMoveUp/Down/Left/Right()` — 방향키 이동
`ShapeObjResizeUp/Down/Left/Right()` — Shift+방향키 크기 조정

### 순서/그룹

| 메서드 | 설명 |
|--------|------|
| `ShapeObjBringToFront()` | 맨 앞 |
| `ShapeObjBringForward()` | 앞으로 |
| `ShapeObjSendToBack()` | 맨 뒤 |
| `ShapeObjSendBack()` | 뒤로 |
| `ShapeObjGroup()` / `ShapeObjUngroup()` | 그룹/해제 |
| `ShapeObjLock()` / `ShapeObjUnlockAll()` | 잠금/해제 |

### 변환

| 메서드 | 설명 |
|--------|------|
| `ShapeObjHorzFlip()` / `ShapeObjVertFlip()` | 좌우/상하 뒤집기 |
| `ShapeObjRightAngleRotater()` | 90도 시계 회전 |
| `ShapeObjRightAngleRotaterAnticlockwise()` | 90도 반시계 |

### 캡션/텍스트박스

| 메서드 | 설명 | 파라미터 |
|--------|------|---------|
| `ShapeObjAttachCaption(text='', add_num=True)` | 캡션 추가. text 입력 시 내부에서 `CloseEx()` 자동 호출 → 호출부 추가 CloseEx 불필요. text='' (기본) 시 캡션 편집 모드 진입 → 수동 CloseEx 필요 | text: 캡션 텍스트, add_num: 번호 삽입 여부 |
| `ShapeObjDetachCaption()` | 캡션 제거 | |
| `ShapeObjAttachTextBox()` | 텍스트박스 추가 | |
| `ShapeObjDetachTextBox()` | 텍스트박스 제거 | |
| `ShapeObjToggleTextBox()` | 텍스트박스 토글 | |
| `ShapeObjTextBoxEdit()` | 텍스트박스 편집 진입 | |

---

## 13. 이미지 작업

| 메서드 | 설명 |
|--------|------|
| `PictureInsertDialog()` | 이미지 삽입 다이얼로그 |
| `PictureSave()` | 이미지 추출 |
| `PictureScissor()` | 이미지 자르기 |
| `PictureToOriginal()` | 원본 복원 |
| `PictureLinkedToEmbedded()` | 연결→포함 변환 |
| `PictureEffect1()` | 그레이스케일 |
| `PictureEffect2()` | 흑백 |
| `PictureEffect3()` | 워터마크 |
| `PictureEffect4()` | 효과 제거 |
| `PictureEffect5/6()` | 밝기 증가/감소 |
| `PictureEffect7/8()` | 대비 증가/감소 |

---

## 14. 머리말/꼬리말

| 메서드 | 설명 |
|--------|------|
| `HeaderFooterModify()` | 편집 모드 진입 |
| `HeaderFooterDelete()` | 삭제 |
| `HeaderFooterToNext()` / `HeaderFooterToPrev()` | 다음/이전 |

---

## 15. 보기/표시

| 메서드 | 설명 |
|--------|------|
| `FrameFullScreen()` | 전체 화면 |
| `FrameHRuler()` / `FrameVRuler()` | 눈금자 토글 |
| `FrameStatusBar()` | 상태바 토글 |
| `ViewOptionParaMark()` | 문단 부호 토글 |
| `ViewOptionCtrlMark()` | 컨트롤 부호 토글 |
| `ViewOptionMemo()` | 메모 표시 |
| `ViewOptionPicture()` | 그림 표시 |
| `ViewOptionRevision()` | 변경 내용 표시 |
| `ViewOptionTrackChange()` | 변경 추적 |
| `ViewZoomNormal/FitWidth/FitPage()` | 확대 보기 |

---

## 16. 기타

| 메서드 | 설명 |
|--------|------|
| `Cancel()` | 취소 (Esc) |
| `Close()` | 현재 목록/편집기 닫기 |
| `CloseEx()` | 편집 모드 닫기 ★ 머리말/꼬리말/각주/텍스트박스/표 탈출 시 사용 (`hwp.Run("CloseEx")`) |
| `ToggleOverwrite()` | 삽입/덮어쓰기 |
| `InsertPageNum()` | 쪽 번호 삽입 |
| `InsertDateCode()` | 날짜 코드 삽입 |
| `InsertSpace()` / `InsertTab()` | 공백/탭 |
| `InsertFixedWidthSpace()` | 고정폭 공백 |
| `InsertNonBreakingSpace()` | 줄바꿈 없는 공백 |
| `InputHanja()` | 한자 변환 |
| `SpellingCheck()` | 맞춤법 검사 |
| `FormDesignMode()` | 양식 디자인 모드 |
| `MarkTitle()` | 차례 표시 |
| `HideTitle()` | 차례 숨기기 |
| `EditParaUp()` / `EditParaDown()` | 문단 위/아래 이동 |

### 매크로

`MacroPlay1()` ~ `MacroPlay11()`, `MacroRepeat()`, `MacroPause()`, `MacroStop()`
`ScrMacroPlay1()` ~ `ScrMacroPlay11()`
