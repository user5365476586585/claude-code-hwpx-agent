# claude-code-hwpx-agent

[pyhwpx](https://github.com/martiniifun/pyhwpx) 기반 한/글 문서 자동화를 위한 [Claude Code](https://claude.ai/claude-code) 에이전트 시스템.

Python COM API로 한/글을 직접 제어.

---

## 요구사항

- Windows 10/11
- 한/글 2018 이상 (미설치 시 동작 불가)
- Python 3.10 이상
- Claude Code CLI

테스트 환경: Claude Opus, 한글 2024

---

## 설치

```bash
conda create -n hwpx python=3.11
conda activate hwpx
pip install pyhwpx
```

저장소 루트에서 Claude Code 실행 시 `CLAUDE.md` 자동 로드.

---

## 구조

```
/
├── CLAUDE.md                  # 오케스트레이터
├── .claude/commands/
│   ├── hwpx-style.md          # 스타일 관리
│   ├── hwpx-table.md          # 표 조작
│   ├── hwpx-format.md         # 글자/문단 서식
│   ├── hwpx-page.md           # 페이지 레이아웃
│   ├── hwpx-insert.md         # 개체/필드 삽입
│   └── hwpx-write.md          # 문서 작성 통합 워크플로우
└── references/                # pyhwpx API 레퍼런스
```

---

## 사용

자연어로 HWP 문서 작업 요청. 에이전트는 실행 전 기획안을 출력하고 승인 대기.

```
"반도체 시장 분석 보고서 10페이지 작성해줘"
"output.hwpx 열어서 2장 내용 수정해줘"
"3행 4열 표 만들고 헤더 파란색으로 칠해줘"
```

---

## 알려진 한계

pyhwpx 1.6.8 / 한글 2024 기준.

| 기능 | 상태 |
|------|------|
| `export_style()` / `import_style()` | ⛔ COM 에러 (대안 없음) |
| `HAction.Execute("InsertHeader/Footer")` | ⛔ COM 비활성화 → `insert_ctrl()` 사용 |
| `get_ctrl_by_ctrl_id()` | ⛔ 항상 빈 리스트 → `ctrl_list` 직접 순회 |
| 새 named 스타일 생성 | ⛔ 미지원 → 직접 서식(`set_font`/`set_para`) |
| 표 열 추가 | ⛔ 관련 HAction 전체 비활성화 → 표 재생성 필요 |
| `TableDistributeCellHeight/Width()` | ⛔ HAction 비활성화 → `set_row_height` 반복으로 대체 |

---

## 감사의 말

**[pyhwpx](https://github.com/martiniifun/pyhwpx)** 없이는 이 프로젝트는 존재할 수 없었습니다. 에이전트의 모든 HWP 조작 기능은 pyhwpx API를 직접 사용합니다.

---

## 라이선스

GNU General Public License v3.0. Copyright (c) 2026.

> pyhwpx는 별도 라이선스 적용. [저장소](https://github.com/martiniifun/pyhwpx) 참조.
