# Git 명령 실습

**Git 명령어를 직접 사용하며 역할과 작업 흐름을 정리한 실습 저장소입니다.**

명령어별 기록을 아래에서 바로 찾아볼 수 있습니다.

[상세 실습 기록](LEARNING-NOTES.md)

## 실습 목차

| 명령어 | 학습 내용 | 기록 |
| --- | --- | --- |
| ADD | 변경 사항을 스테이징에 올리기 | [README_ADD.md](README_ADD.md) |
| COMMIT | 선택한 변경을 커밋으로 기록 | [README_COMMIT.md](README_COMMIT.md) |
| PUSH | 로컬 커밋을 원격 저장소로 공유 | [README_PUSH.md](README_PUSH.md) |
| MERGE | 브랜치 변경을 합치기 | [README_MERGE.md](README_MERGE.md) |
| RESET | HEAD·인덱스·작업 트리 변경 이해 | [README_RESET.md](README_RESET.md) |
| TAG | 특정 커밋에 버전 표시 | [README_TAG.md](README_TAG.md) |
| REVERT | 이전 변경을 되돌리는 커밋 만들기 | [README_REVERT.md](README_REVERT.md) |

RESET 문서는 짧은 초기 메모이며, 옵션별 예시는 아직 정리되지 않았습니다.

## 파일을 두 번 고치고 한 번만 add하면

같은 파일의 첫 문장을 수정해 `git add`를 한 뒤 두 번째 문장도 수정했다고 가정합니다. 이때 `git diff --cached`에는 스테이징한 첫 변경이, `git diff`에는 그 이후의 두 번째 변경이 보입니다. 이 상태에서 커밋하면 스테이징한 내용이 기록되고 뒤의 변경은 작업 파일에 남습니다.

이 예제로 명령어를 연결해 보면 `add`가 파일명을 한 번 등록해 놓는 동작이 아니라 그 시점의 내용을 스테이징한다는 점을 확인할 수 있습니다. 이미 공유한 변경을 취소하는 실습에서는 `revert`가 반대 변경을 담은 새 커밋을 만든다는 점도 함께 비교할 수 있습니다. [스테이징 실습](README_ADD.md) · [커밋 실습](README_COMMIT.md) · [되돌리기 실습](README_REVERT.md)

## 기본 흐름

```text
파일 수정 → git add → git commit → git push
```

```bash
git status
git diff
git log --oneline --graph
```

이 저장소는 실행 애플리케이션이 아닌 학습 기록입니다. [Git·GitHub 개념 가이드](https://github.com/unknownamed/Git-GitHub-Quick-Reference-Guide)와 함께 볼 수 있습니다.
