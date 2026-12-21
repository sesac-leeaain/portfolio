[과제] 오늘 수업 요약 - Git·GitHub 기초 및 버전 관리 · 2026.12.21

# Git·GitHub 기초 및 협업

init부터 push·pull까지 Git·GitHub 명령어 정리

- **수업 목적:** 파일 변경 이력을 Git으로 기록하고 GitHub에 올려 백업·공유하는 기본 흐름 익히기
- **결과물:** 로컬 실습 저장소 `git-practice`, GitHub 포트폴리오 저장소 `portfolio`
- **학습 방식:** 개념 설명 → 터미널에서 명령어 입력 → `git status`·`git log`로 결과 확인
- **표기:** 👤 사용자가 하는 작업 · 💻 내 컴퓨터(로컬 저장소) · ☁️ GitHub(원격 저장소)

목차: [수업 개념 정리](#수업-개념-정리) · [명령어 정리](#명령어-정리) · [실습 흐름 요약](#실습-흐름-요약)

---

## 수업 개념 정리

### 버전 관리

- 파일이 바뀌어 온 과정을 시점별로 기록하고, 필요하면 그 시점으로 되돌리는 방식
- 되돌리기, 변경 비교, 작성자·시점·이유 확인, 동시 작업 후 합치기, 백업이 가능해짐
- 폴더에는 최신 파일 하나만 남고 이전 버전은 기록 안에 보관됨

### Git과 GitHub

| 구분 | Git | GitHub |
|---|---|---|
| 정체 | 버전 관리 프로그램 | Git 저장소를 올려 두는 웹 서비스 |
| 위치 | 내 컴퓨터에 설치 | 인터넷 (`github.com`) |
| 인터넷 | 없어도 동작 | 필요 |
| 하는 일 | 변경 기록·되돌리기 | 백업·공유·협업·포트폴리오 |

- Git은 2005년 리누스 토르발스가 리눅스 개발용으로 만들었고, 모든 팀원이 전체 기록을 가짐
- GitHub를 쓰려면 Git을 먼저 알아야 하므로 Git → GitHub 순서로 학습

### 저장소와 커밋

- 저장소(Repository): Git이 변경 이력을 기록하는 폴더로, 숨김 폴더 `.git`에 모든 기록이 보관됨
- 커밋(commit): 그 순간 저장소 전체의 스냅샷으로, 파일 내용·작성자·시간·메시지·이전 커밋·해시가 담김
- 해시: 커밋의 고유 번호(40자리)로, 보통 앞 7자리만 씀
- 브랜치(branch): 커밋이 쌓이는 작업 줄기로, 기본 이름은 `main`

### Git의 3개 영역

| 영역 | 역할 |
|---|---|
| 작업 폴더 (Working Directory) | 파일을 작성·수정하는 곳 |
| 스테이징 영역 (Staging Area) | 다음 커밋에 넣을 변경만 골라 두는 곳 |
| 저장소 (Repository) | 커밋된 기록을 보관하는 곳 |

![Git의 3개 영역 도식](images/process-git.svg)

[도식 크게 보기](images/process-git.svg)

- **스테이징 영역의 역할:** 작업 중인 것과 커밋할 것을 분리해, 섞여 있는 변경 중 이번 커밋에 넣을 것만 골라 의미 단위 커밋을 만들 수 있게 함
- **변경 나눠 담기:** 기능 추가·오타 수정·디버깅 코드가 함께 바뀌어도 `git add`로 나눠 담아 각각 다른 커밋으로 기록하거나 일부는 커밋하지 않고 남김
- **커밋 전 검토:** `git diff --staged`로 이번 커밋에 들어갈 내용만 확인한 뒤 기록
- **커밋 횟수와의 관계:** 커밋을 줄이려는 장치가 아니며, Git의 커밋은 가벼워 작은 단위로 자주 해도 됨
- **담기는 범위:** 스테이징 영역은 바뀐 파일만이 아니라 다음 커밋이 될 저장소 전체 모습을 담으므로, 한 번 커밋한 파일은 계속 목록에 남아 추적됨

### 파일 상태

| 상태 | 의미 | VS Code 표시 |
|---|---|---|
| Untracked | Git이 아직 추적하지 않는 새 파일 | `U` |
| Modified | 마지막 커밋 이후 내용이 바뀐 파일 | `M` |
| Staged | 다음 커밋에 포함하도록 고른 변경 | 스테이징된 변경 목록 |
| Unmodified | 마지막 커밋과 내용이 같은 파일 | 표시 없음 |
| Deleted | 추적하던 파일이 삭제된 상태 | `D` |

### 좋은 커밋 습관

- **커밋하는 시점:** 한 문장으로 설명 가능한 변경 하나가 끝났을 때
- **커밋 메시지:** `유형: 변경 내용` 형식, 50자 안쪽 한 줄, 무엇을 바꿨는지 구체적으로 작성

| 유형 | 의미 | 예시 |
|---|---|---|
| `feat` | 새 기능 추가 | `feat: 회원가입 기능 추가` |
| `fix` | 오류 수정 | `fix: 로그인 오류 수정` |
| `docs` | 문서 작성·수정 | `docs: 자기소개 파일 작성` |
| `style` | 동작과 무관한 서식 변경 | `style: 코드 들여쓰기 정리` |
| `refactor` | 기능 변경 없는 구조 개선 | `refactor: 중복 코드 정리` |
| `test` | 테스트 코드 작성·수정 | `test: 로그인 테스트 추가` |
| `chore` | 설정·빌드 등 기타 작업 | `chore: 개발 환경 설정` |

### .gitignore

- Git이 무시할 파일 이름·패턴을 한 줄에 하나씩 적는 파일로, 저장소 맨 위 폴더에 둠
- 제외 대상: 비밀값(`.env`, API 키), 민감 데이터(환자·기업 데이터), 대용량 파일(데이터셋·모델), 자동 생성 파일(`.DS_Store`, `Thumbs.db`)
- 원칙: 코드·문서는 GitHub에, 데이터·모델은 `data/`, `models/`에 두고 `.gitignore`로 제외
- 이미 커밋한 파일에는 효과가 없고, 과거 커밋에 남은 내용은 지워지지 않음

| 패턴 | 무시되는 것 |
|---|---|
| `test.md` | 이름이 정확히 같은 파일 |
| `*.csv` | 확장자가 `.csv`인 모든 파일 |
| `data/` | `data` 폴더와 그 안의 모든 것 |

### 로컬 저장소와 원격 저장소

- 로컬 저장소: 내 컴퓨터의 `.git`, 파일 편집·`add`·`commit`을 하는 곳
- 원격 저장소: GitHub의 저장소, 보관·공유·협업을 하는 곳
- `push`·`pull`로 주고받는 단위는 파일이 아니라 커밋이므로, 커밋하지 않은 변경은 올라가지 않음
- `origin`: 원격 저장소 주소에 붙이는 관례적인 별명
- Public은 누구나 볼 수 있는 저장소, Private은 본인과 초대한 사람만 볼 수 있는 저장소

---

## 명령어 정리

### 터미널 기본 명령어

| 명령어 | 하는 일 |
|---|---|
| `pwd` | 지금 있는 폴더 위치를 보여 줌 |
| `ls` | 현재 폴더 안의 파일·폴더 목록을 보여 줌 |
| `ls -a` | `.`으로 시작하는 숨김 파일까지 보여 줌 |
| `ls -al` | 숨김 파일 포함 목록을 자세히 보여 줌 (`.git` 확인용) |
| `cd 폴더명` | 해당 폴더로 이동 |
| `cd ..` | 한 단계 위(상위) 폴더로 이동 |
| `cd ~` | 홈 폴더로 이동 |
| `mkdir 폴더명` | 새 폴더를 만듦 |
| `clear` | 터미널 화면을 지움 |
| `code .` | 현재 폴더를 VS Code로 엶 |

- `↑` 키: 방금 친 명령을 다시 불러옴
- `Ctrl + C`: 끝나지 않고 멈춘 명령을 중단 (Mac도 `Ctrl`)
- `q`: 화면 아래 `:`나 `(END)`가 보이며 멈췄을 때 빠져나옴
- 폴더 이름은 한글·띄어쓰기 없이 영문 소문자와 `-`로 지음

### 설치 확인과 초기 설정

| 명령어 | 하는 일 |
|---|---|
| `git --version` | Git 설치 여부와 버전 확인 |
| `brew install git` | macOS에서 Homebrew로 Git 설치 |
| `git config --global user.name "이름"` | 커밋에 기록될 내 이름 설정 |
| `git config --global user.email "이메일"` | 커밋에 기록될 이메일 설정 (GitHub 가입 이메일과 같게) |
| `git config --global init.defaultBranch main` | 새 저장소의 기본 브랜치 이름을 `main`으로 설정 |
| `git config --global pull.rebase false` | `git pull` 시 merge 방식으로 합치도록 설정 |
| `git config --global --list` | 현재 Git 설정 목록 확인 |

- `--global`: 이 컴퓨터의 모든 저장소에 공통 적용되며, 컴퓨터마다 한 번만 설정
- `user.email`이 GitHub 가입 이메일과 다르면 GitHub 프로필 활동 기록(잔디)에 반영되지 않음

### 저장소 만들기와 커밋

| 명령어 | 하는 일 |
|---|---|
| `git init` | 현재 폴더를 Git 저장소로 만듦 (`.git` 폴더 생성) |
| `git status` | 현재 브랜치, 파일 상태, 커밋할 변경 여부를 보여 줌 |
| `git add 파일명` | 해당 파일의 변경을 스테이징 |
| `git add .` | 현재 폴더의 모든 변경을 스테이징 |
| `git add -p 파일명` | 바뀐 덩어리(hunk)마다 담을지 골라 일부 줄만 스테이징 |
| `git commit -m "메시지"` | 스테이징한 변경을 메시지와 함께 커밋으로 기록 |
| `git commit -a -m "메시지"` | 추적 중인 파일의 수정분을 자동으로 담아 바로 커밋 (새 파일은 제외) |

`git add -p` 입력 키

| 입력 | 하는 일 |
|---|---|
| `y` / `n` | 이 덩어리를 담음 / 건너뜀 |
| `s` | 덩어리를 더 작게 쪼갬 |
| `e` | 편집기에서 담을 줄을 직접 고름 |
| `q` | 종료 |

- 줄 번호를 지정해 담는 명령은 없으며, 담기는 단위는 선택한 줄에서 바뀐 내용
- VS Code에서는 줄을 선택한 뒤 `Ctrl + Shift + P` → Git: Stage Selected Ranges로 선택한 줄만 스테이징

`git status` 주요 메시지

| 메시지 | 뜻 |
|---|---|
| `On branch main` | 지금 `main` 브랜치에 있음 |
| `No commits yet` | 아직 커밋이 없음 |
| `Untracked files` | 추적하지 않는 새 파일이 있음 |
| `Changes to be committed` | 스테이징되어 커밋 대기 중인 변경이 있음 |
| `Changes not staged for commit` | 수정됐지만 아직 스테이징하지 않은 변경이 있음 |
| `nothing to commit, working tree clean` | 커밋할 변경이 없음 |

### 이력 확인

| 명령어 | 하는 일 |
|---|---|
| `git log` | 커밋 기록을 해시·작성자·날짜·메시지와 함께 보여 줌 |
| `git log --oneline` | 커밋 기록을 한 줄씩 짧게 보여 줌 |
| `git diff` | 아직 스테이징하지 않은 변경을 줄 단위로 보여 줌 |
| `git diff --staged` | 스테이징된 변경, 즉 이번 커밋에 들어갈 내용만 보여 줌 |
| `git diff 커밋1 커밋2` | 두 커밋 사이에 바뀐 내용을 비교 |

- `git diff` 결과에서 `+`로 시작하는 줄은 추가된 줄, `-`로 시작하는 줄은 삭제된 줄
- 커밋 번호는 `git log --oneline`에서 복사하며, 앞 4~7자리만 써도 인식됨
- VS Code 확장 Git Graph(작성자 mhutchie)로 커밋 기록을 그래프로 볼 수 있음

### 되돌리기

| 명령어 | 하는 일 |
|---|---|
| `git restore 파일명` | 커밋 전 파일 수정을 취소하고 마지막 커밋 상태로 되돌림 |
| `git restore .` | 모든 파일의 커밋 전 수정을 취소 |
| `git restore --staged 파일명` | 해당 파일의 `git add`를 취소 (수정 내용은 유지) |
| `git restore --staged .` | 모든 파일의 `git add`를 취소 |
| `git restore --staged -p 파일명` | 스테이징한 변경 중 일부 덩어리만 골라 내림 |
| `git commit --amend -m "새 메시지"` | 마지막 커밋 메시지를 수정 (push 전에만 사용) |
| `git reset --soft HEAD~1` | 마지막 커밋만 취소, 변경은 스테이징 상태로 유지 |
| `git reset HEAD~1` | 마지막 커밋 취소, 스테이징도 취소 (파일 수정은 유지) |
| `git reset --hard HEAD~1` | 마지막 커밋과 변경 내용까지 모두 삭제 |
| `git revert 커밋번호` | 특정 커밋을 취소하는 새 커밋을 만듦 (기록은 남음) |

- `HEAD~1`: 현재 커밋의 바로 이전 커밋
- `--hard`는 변경 내용이 사라지므로 주의해서 사용
- **restore와 reset:** `restore`는 파일(작업 폴더·스테이징)을, `reset`은 커밋 위치를 되돌림
- **unstaging의 범위:** `restore --staged`는 파일을 추적 목록에서 빼지 않고 스테이징 상태를 마지막 커밋 모습으로 되돌리므로, 이미 커밋한 파일은 계속 추적됨
- **첫 커밋 전 unstaging:** 커밋이 하나도 없는 저장소에서 처음 add한 파일은 `git rm --cached 파일명`으로 내림
- **VS Code에서 내리기:** 스테이징된 변경 목록의 `−` 버튼, 줄 단위는 Git: Unstage Selected Ranges
- `restore --staged`와 `restore`(수정 내용까지 취소)는 결과가 다르므로 구분해서 사용

Git 2.23(2019)에서 정리된 명령 대응

| 하고 싶은 일 | 예전 방식 | 지금 권장 방식 |
|---|---|---|
| 스테이징 취소 | `git reset 파일명` | `git restore --staged 파일명` |
| 파일 수정 취소 | `git checkout -- 파일명` | `git restore 파일명` |
| 브랜치 이동 | `git checkout 브랜치` | `git switch 브랜치` |

### 추적 제외와 git rm

| 명령어 | 하는 일 |
|---|---|
| `git rm 파일명` | 내 컴퓨터의 파일을 지우고 삭제를 스테이징 |
| `git rm --cached 파일명` | 파일은 내 컴퓨터에 둔 채 Git 추적 대상에서만 빼는 삭제를 스테이징 |
| `git rm -r 폴더명` | 폴더와 그 안의 파일을 통째로 삭제하고 스테이징 |
| `git rm -r --cached 폴더명` | 폴더를 내 컴퓨터에 남긴 채 추적에서만 뺌 |
| `git commit -m "개인 메모 파일을 추적 대상에서 제외"` | 삭제·추적 제외를 커밋으로 기록 |

- `git rm`은 "저장소에서 이 파일을 제거"라는 변경 사항을 스테이징하는 것. 커밋을 해야 다음 버전부터 반영됨
- 탐색기에서 파일을 직접 지우면 `deleted:`가 스테이징되지 않은 변경으로 남으므로, `git add` 또는 `git rm`으로 삭제를 담아야 함
- **이미 커밋한 파일과 .gitignore:** `.gitignore`는 아직 추적하지 않는(Untracked) 파일에만 적용됨. 커밋에 들어간 파일은 이미 추적 목록에 있으므로 `.gitignore`에 추가해도 계속 추적되고, 내용을 고치면 `git status`에 `modified`로 계속 나옴
- **추적 끊기:** 추적 목록에서 제거하는 아래 구문을 실행

```bash
git rm --cached 파일명   # 추적 제외를 스테이징만 함
git commit -m "chore: 파일명 추적 제외"
```

- `git rm --cached`는 내 컴퓨터의 파일은 지우지 않고 Git 추적에서만 제거하며, 과거 커밋에는 그 파일이 그대로 남아 있게 됨
- **push 전 직전 커밋에서 빼기:** 방금 한 커밋에 처음 섞여 들어간 파일은 새 커밋을 쌓지 않고 그 커밋을 다시 만들어 기록에서 뺄 수 있음

```bash
git rm --cached 파일명
git commit --amend --no-edit   # 직전 커밋을 메시지 그대로 다시 만듦
```

- `--amend`는 직전 커밋을 새 커밋으로 바꾸므로, 이미 push한 커밋에 쓰면 push가 거절되어 push 전에만 사용
- 비밀번호·개인정보는 저장소를 만들자마자 `.gitignore`부터 작성해 처음부터 커밋하지 않음

### 원격 저장소 (GitHub)

| 명령어 | 하는 일 |
|---|---|
| `git remote add origin 주소` | GitHub 저장소 주소를 `origin`이라는 별명으로 등록 |
| `git remote -v` | 연결된 원격 저장소 주소 확인 |
| `git push origin main` | 내 `main` 브랜치의 커밋을 `origin`(GitHub)에 올림 |
| `git clone 주소` | GitHub 저장소를 기록·`origin` 연결까지 통째로 내 컴퓨터에 복사 |
| `git fetch origin main` | GitHub의 최신 커밋 정보만 가져옴 (파일에는 반영 안 함) |
| `git pull origin main` | GitHub의 최신 커밋을 가져와 내 파일에 반영 |

- `clone`한 저장소는 `git init`, `git remote add` 없이 바로 `push` 가능
- `clone`은 다른 저장소 폴더 밖(`~/sesac`)에서 실행해야 저장소 안에 저장소가 생기지 않음
- GitHub에 내가 받지 않은 커밋이 있으면 `push`가 거절되므로, 작업 시작 전과 `push` 전에 `pull`해서 최신화하기
- 첫 `push` 때 브라우저 로그인으로 인증하며, 비밀번호 입력창이 뜨면 PAT(Personal Access Token)를 발급해 사용

---

## 실습 흐름 요약

| 실습 | 사용 명령어 | 확인 기준 |
|---|---|---|
| 수업용 폴더 만들기 | `cd ~` → `mkdir sesac` → `mkdir git-practice` → `pwd` | `pwd` 결과가 `sesac/git-practice`로 끝남 |
| 저장소 만들기 | `git init` → `ls -al` | `.git` 폴더가 보임 |
| 첫 커밋 | `git add about-me.md` → `git commit -m "자기소개 파일 추가"` | `working tree clean` 출력 |
| 커밋 5개 쌓고 비교 | `git add` → `git commit` 반복 → `git log --oneline` → `git diff` | 커밋 5개 이상 표시 |
| 올리면 안 되는 파일 숨기기 | `.gitignore` 작성 → `git status` → `git add .gitignore` → `git commit` | `git status`에 `.gitignore`만 보임 |
| GitHub에 올리기 | `git remote add origin 주소` → `git push origin main` | GitHub에서 `private-memo.txt`, `data/`가 안 보임 |
| 포트폴리오 저장소 | Use this template → `git clone` → README 수정 → `git push` | GitHub에 Growth Log Before가 보임 |
| 웹 수정 내려받기 | GitHub 웹에서 README 수정 → `git pull origin main` | VS Code의 README에 웹 수정 내용이 들어옴 |

- 👤 매일 수업 후 루틴: 수업 → 학습 내용 정리 → 파일 수정 → `git add` → `git commit` → `git push`
