# Claude Code Windows 설치 트러블슈팅 정리

> 환경: Windows / PowerShell / 사용자 `김진` / 작업 디렉터리 `D:\jeen`
> 최종 상태: 정상 설치 완료 (native 2.1.234), statusline 전역 적용

---

## 요약

| # | 증상 | 진짜 원인 | 해결 |
|---|------|-----------|------|
| 1 | 설치 후 "PATH에 없음" 경고 | 설치 스크립트가 PATH 등록 실패 | 사용자 PATH에 `.local\bin` 추가 |
| 2 | `claude` 실행 시 없는 파일 호출 에러 | 예전 npm 설치의 깨진 shim 잔재 | `%APPDATA%\npm\claude*` 삭제 |
| 3 | PATH 등록 후에도 계속 인식 안 됨 | 터미널 세션이 옛 환경변수 유지 | IDE/터미널 완전 재시작 |

**초기 가설이었던 "한글 폴더명(김진) 문제"는 원인이 아니었음.**

---

## 1. 설치 위치에 대한 오해 바로잡기

### 처음 생각한 것
> "C 드라이브에 설치했었으니 D 드라이브에 다시 설치해야겠다"

### 실제
- 네이티브 설치 스크립트는 **항상** `$env:USERPROFILE\.local\bin`에 설치한다
- 설치 위치를 바꾸는 옵션이 **없다** (인자는 버전/채널 지정만 가능: `stable`, `2.1.89` 등)
- WinGet으로 설치해도 `%LOCALAPPDATA%` 아래라 결국 사용자 폴더 안
- **설치 위치와 작업 위치는 별개다.** PATH만 잡히면 어느 드라이브 어느 폴더에서든 실행 가능

```powershell
# 이렇게 쓰면 됨 — D 드라이브에 "설치"할 필요 없음
cd D:\jeen
claude
```

---

## 2. 문제 1 — PATH 미등록

### 증상
```
⚠ Setup notes:
  ● Native installation exists but C:\Users\김진\.local\bin is not in your PATH.
```

이건 **에러가 아니라 안내 메시지**. 설치 자체는 성공한 상태.

### 해결 (관리자 권한 불필요)
```powershell
$userPath = [Environment]::GetEnvironmentVariable("PATH", "User")
[Environment]::SetEnvironmentVariable("PATH", "$userPath;$env:USERPROFILE\.local\bin", "User")
```

GUI로 하려면: `Win+R` → `sysdm.cpl` → 고급 → 환경 변수 → **사용자 변수**의 Path → 편집 → 새로 만들기 → `%USERPROFILE%\.local\bin`

---

## 3. 문제 2 — 예전 npm 설치 잔재 (핵심 원인)

### 증상
```
& : 'C:\Users\김진\AppData\Roaming\npm/node_modules/@anthropic-ai/claude-code/bin/claude.exe'
용어가 ... 인식되지 않습니다.
위치 C:\Users\김진\AppData\Roaming\npm\claude.ps1:14 문자:5
```

### 원인
예전에 `npm install -g @anthropic-ai/claude-code`로 설치했을 때 만들어진 **shim(래퍼 스크립트)** 이 남아있었음.

- shim 3종(`claude`, `claude.cmd`, `claude.ps1`)은 `%APPDATA%\npm`에 그대로 존재
- 정작 실행 대상인 `node_modules\...\claude.exe`는 이미 삭제된 상태 → **껍데기만 남아 없는 파일을 호출**
- `%APPDATA%\npm`이 PATH에서 `.local\bin`보다 **앞**에 있어서 새 설치보다 먼저 잡힘

### 확인
```powershell
Get-ChildItem "$env:APPDATA\npm\claude*"
```

실제 출력:
```
-a----      2026-05-17   오후 7:05            308 claude
-a----      2026-05-17   오후 7:05            160 claude.cmd
-a----      2026-05-17   오후 7:05            520 claude.ps1
```

### 해결
```powershell
# npm 전역 패키지 제거 (이미 node_modules가 없으면 "up to date"로 끝남 — 정상)
npm uninstall -g @anthropic-ai/claude-code

# 남은 shim 직접 삭제
Remove-Item "$env:APPDATA\npm\claude", "$env:APPDATA\npm\claude.cmd", "$env:APPDATA\npm\claude.ps1" -Force -ErrorAction SilentlyContinue
```

---

## 4. 문제 3 — 터미널 세션 환경변수 미갱신

### 증상
PATH를 등록했는데도 새 창에서 계속 `CommandNotFoundException`

### 진단 3종 세트
```powershell
# 1. 바이너리가 실제로 존재하는지 → True 나와야 함
Test-Path "$env:USERPROFILE\.local\bin\claude.exe"

# 2. 레지스트리(영구) PATH에 등록됐는지
[Environment]::GetEnvironmentVariable("PATH","User") -split ";" | Select-String "local"

# 3. 현재 세션 PATH에 반영됐는지 (2번과 다름!)
$env:PATH -split ";" | Select-String "\.local\\bin"

# 4. PATH 총 길이 (2000 넘으면 레지스트리 제한으로 뒷부분 잘림)
([Environment]::GetEnvironmentVariable("PATH","User")).Length
```

### 판정 로직
| 결과 | 의미 |
|------|------|
| 1=True, 2=있음, 3=없음 | **세션 갱신 문제** → 터미널/IDE 재시작 |
| 4번이 2000 이상 | 레지스트리 길이 제한으로 잘림 → PATH 정리 필요 |
| 1=False | 설치 자체 실패 → 재설치 |

이번 케이스: `True` / 등록됨 / 없음 / `565` → **세션 갱신 문제**

### 원인
`SetEnvironmentVariable`은 레지스트리에 영구 기록하지만, **이미 실행 중인 프로세스에는 반영되지 않는다.**

특히 주의할 것:
- **IDE 내장 터미널** (VS Code, Antigravity 등) — IDE 프로세스의 환경을 상속받으므로, 터미널 탭을 새로 열어도 IDE 자체를 재시작하지 않으면 옛 PATH 유지
- **Windows Terminal 새 탭** — 부모 프로세스 환경 상속, 소용없음

### 부모 프로세스 확인
```powershell
(Get-Process -Id (Get-CimInstance Win32_Process -Filter "ProcessId=$PID").ParentProcessId).Name
```
`explorer`가 아니면 그 부모 프로그램을 통째로 재시작해야 함.

### 해결
1. IDE 완전 종료 후 재실행
2. 안 되면 **재부팅** (확실함)

### 임시 우회
```powershell
# 현재 세션에만 적용 (창 닫으면 사라짐)
$env:PATH += ";$env:USERPROFILE\.local\bin"

# 또는 PowerShell 프로필에 영구 추가
Add-Content $PROFILE "`n`$env:PATH += `";`$env:USERPROFILE\.local\bin`""
```

---

## 5. 최종 검증

```powershell
# PATH 없이 직접 실행 — 설치 상태만 확인할 때
& "$env:USERPROFILE\.local\bin\claude.exe" doctor

# 중복 설치본 확인 — 결과가 1개여야 정상
Get-Command claude -All

# 정상 동작 확인
cd D:\jeen
claude doctor
claude
```

### `claude doctor` 정상 출력 예시
```
Claude Code doctor
Running: native (2.1.234)
Platform: win32-x64
Path: C:\Users\김진\.local\bin\claude.exe
Config install method: native
Search: OK (bundled)
Auto-updates: enabled
```

---

## 6. 참고 — 완전 제거 명령

문제가 꼬였을 때 초기화용.

```powershell
# 바이너리 제거
Remove-Item -Path "$env:USERPROFILE\.local\bin\claude.exe" -Force
Remove-Item -Path "$env:USERPROFILE\.local\share\claude" -Recurse -Force

# 설정·인증·세션기록까지 제거 (재로그인 필요)
Remove-Item -Path "$env:USERPROFILE\.claude" -Recurse -Force
Remove-Item -Path "$env:USERPROFILE\.claude.json" -Force

# npm 설치본 제거
npm uninstall -g @anthropic-ai/claude-code
```

재설치:
```powershell
irm https://claude.ai/install.ps1 | iex
```

---

## 7. 이후 설정한 것

### statusline
- 스크립트: `~/.claude/statusline.sh`
- 설정: `~/.claude/settings.json` (사용자 전역 → **모든 프로젝트에 자동 적용**)
- 표시 내용: `모델(컨텍스트) · 디렉터리 · git 브랜치 · 컨텍스트 사용률`
- 예: `Opus 5 (1M context) · D:\jeen · 9%`

⚠️ 다른 PC로 옮길 때는 `settings.json`과 `statusline.sh` **둘 다** 복사해야 함.

### 설정 우선순위
```
~/.claude/settings.json              (전역)
  └─ 프로젝트/.claude/settings.json       (프로젝트 공유)
       └─ 프로젝트/.claude/settings.local.json  (프로젝트 개인)
```
아래로 갈수록 우선순위 높음.

### 응답 언어 고정
Claude Code는 입력 언어를 따라가므로, 항상 한국어로 받으려면 `~/.claude/CLAUDE.md`에 작성:
```markdown
# 언어
항상 한국어로 응답할 것.
```

---

## 배운 것

1. **"PATH에 없음" 경고 ≠ 설치 실패.** 설치는 성공했고 PATH만 문제인 경우가 대부분
2. **재설치는 대부분 답이 아니다.** 설치 경로가 고정이라 같은 자리에 다시 깔릴 뿐
3. **에러 메시지의 경로를 정확히 읽자.** `AppData\Roaming\npm`이 보였다면 그게 npm 잔재라는 신호
4. **`Get-Command -All`로 중복 설치본을 먼저 확인**하면 시간 절약
5. **환경변수 등록 ≠ 세션 반영.** IDE 내장 터미널은 IDE 재시작 필요
6. 한글 사용자명은 이번 문제와 무관했다. 알려진 PATH 등록 실패 이슈는 사용자명에 **점(.)** 이 포함된 경우로 보고됨
