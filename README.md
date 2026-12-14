# Git 명령 실습

`add`, `commit`, `push`, `merge`, `reset`, `tag`, `revert`를 직접 실행하며 명령마다 하는 일을 정리한 실습 저장소입니다.

| 명령어 | 정리한 내용 | 기록 |
| --- | --- | --- |
| `add` | 변경을 스테이징 영역에 올림. add하지 않은 파일은 커밋에 들어가지 않음 | [README_ADD.md](README_ADD.md) |
| `commit` | 스테이징 영역의 변경을 기록으로 저장 | [README_COMMIT.md](README_COMMIT.md) |
| `push` | 로컬 커밋을 원격 저장소에 올려 공유·백업 | [README_PUSH.md](README_PUSH.md) |
| `merge` | 갈라진 브랜치를 하나로 합침 | [README_MERGE.md](README_MERGE.md) |
| `reset` | 커밋을 이전 상태로 되돌림 (짧은 메모만 있음) | [README_RESET.md](README_RESET.md) |
| `tag` | 특정 커밋에 버전 이름을 붙임 | [README_TAG.md](README_TAG.md) |
| `revert` | 이전 변경을 취소하는 새 커밋을 만듦 | [README_REVERT.md](README_REVERT.md) |

`Git` · `GitHub`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2025-11-20 (커밋 기준) |
| 형태 | 개인 실습 |

## add는 그 시점의 내용을 올립니다

파일을 고치고 `git add`한 뒤 같은 파일을 다시 고치면, 두 번째 수정은 스테이징되지 않은 채 남습니다. 임시 폴더에서 같은 상황을 만들어 실행한 결과입니다.

```text
$ git status -s
MM a.txt

$ git diff --cached        # 스테이징된 변경 (add한 시점)
-첫 문장
+첫 문장 수정

$ git diff                 # 아직 add하지 않은 변경
-둘째 문장
+둘째 문장 수정

$ git commit -m "첫 문장만"
$ git status -s
 M a.txt                   # 두 번째 수정은 커밋되지 않고 남음
```

## 기본 흐름

```text
파일 수정 → git add → git commit → git push
```

```bash
git status
git diff
git log --oneline --graph
```

## 구조

```text
.
├── README.md
├── README_ADD.md  README_COMMIT.md  README_PUSH.md
├── README_MERGE.md  README_RESET.md  README_TAG.md  README_REVERT.md
├── LEARNING-NOTES.md        실습 진행 체크리스트
└── docs/original-readme.md  이전 README
```

## 참고

- [Git·GitHub 명령 참고서](https://github.com/unknownamed/Git-GitHub-Quick-Reference-Guide)
- [Git·GitHub 연습장](https://github.com/unknownamed/Git-GitHub-playground)
