# Ho-SQL Personal Edition — 설치 파일

PostgreSQL · Oracle 용 Windows SQL 편집기 **Ho-SQL** 의 설치 파일과 업데이트를 두는 곳입니다.
소스 코드는 여기에 없습니다. 소개 · 도움말 · 바뀐 점은 <https://sql.horeetec.com> 에 있습니다.

## 설치

1. [Releases](https://github.com/hojoopapa/ho-sql-releases/releases/latest) 에서 `Ho-SQL-Personal-Edition-Setup-<버전>.exe` 를 받습니다.
2. 받은 파일을 실행합니다. 설치 방식(나만 · 모든 사용자)과 위치를 고를 수 있습니다. "나만" 이면 관리자 권한이 필요 없습니다.
3. 처음 실행할 때 Windows 가 **"Windows의 PC 보호"** 창을 띄울 수 있습니다.
   아직 코드 서명 인증서가 없는 앱이라 나오는 안내입니다. **[추가 정보] → [실행]** 을 누르면 설치됩니다.

- 지원: Windows 10 · 11 (64비트)
- 받은 파일이 맞는지 보려면 PowerShell 에서 `Get-FileHash .\파일이름.exe` 를 실행해 Release 설명의 SHA-256 과 견줘 보세요.
- 설정 · 접속 정보는 `%APPDATA%\ho-sql` 에 있습니다. 새 버전을 설치해도 그대로 남습니다.
- 지우기: Windows 설정 › 앱 › 설치된 앱 › Ho-SQL Personal Edition › 제거

## 업데이트

새 버전은 이 저장소의 Releases 에 올라옵니다.

---

## English

Installers and updates for **Ho-SQL**, a Windows SQL editor for PostgreSQL and Oracle. The source code is not here.
Docs and release notes: <https://sql.horeetec.com/en/>

1. Download `Ho-SQL-Personal-Edition-Setup-<version>.exe` from [Releases](https://github.com/hojoopapa/ho-sql-releases/releases/latest).
2. Run it. Choose "only for me" (no admin rights needed) or "anyone using this computer", and the folder.
3. If Windows shows **"Windows protected your PC"**, the app is not code-signed yet: click **More info → Run anyway**.

Windows 10 · 11 (64-bit). Settings are kept in `%APPDATA%\ho-sql` across updates.
