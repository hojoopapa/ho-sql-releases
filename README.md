# Ho-SQL

PostgreSQL · Oracle · MySQL · MariaDB 프로시저 개발을 위한 Windows SQL IDE 입니다. 이 저장소에는 **설치 파일과 업데이트**를 둡니다. 소스 코드는 공개하지 않습니다.

[내려받기](https://github.com/hojoopapa/ho-sql-releases/releases/latest) · [소개](https://sql.horeetec.com) · [도움말](https://sql.horeetec.com/help.html) · [바뀐 점](https://sql.horeetec.com/changelog.html) · [시험 기록](https://sql.horeetec.com/tests.html) · [English](#english)

![Ho-SQL 화면: 왼쪽 객체 탐색기, 가운데 편집기, 아래 결과 표 (예제 DB)](https://sql.horeetec.com/img/main.png)

## 할 수 있는 일

| | |
|---|---|
| 프로시저 개발 | 컴파일(F8)하면서 없는 테이블 · 컬럼을 표시하고, 테스트 실행(F9)은 기본으로 롤백합니다 |
| 운영 DB 보호 | 운영 접속은 읽기 전용으로 시작하고, WHERE 없는 UPDATE · DELETE 는 한 번 더 묻습니다 |
| 결과 표 | 많은 행을 스크롤하며 보고, 셀을 고쳐 저장하고, 엑셀로 내보냅니다 |
| 산출물 | 테이블 정의서 · 테이블 목록 · 컬럼 정의서를 엑셀로 만듭니다 |
| AI 연결 | Claude Code 같은 AI 도구에 읽기 전용으로 연결합니다(MCP) |
| 개인정보 | 회원가입이 없고 사용 기록을 모으지 않습니다. 라이선스 키도 인터넷 없이 확인합니다 |

Oracle Client 는 필요 없습니다. Oracle 접속에는 Java 8 이상과 ojdbc 드라이버가 필요합니다.

## 설치

1. [Releases](https://github.com/hojoopapa/ho-sql-releases/releases/latest) 에서 설치 파일(`.exe`)을 받습니다.
2. 받은 파일을 실행합니다. 설치 방식(나만 · 모든 사용자)과 위치를 고를 수 있습니다. "나만" 이면 관리자 권한이 필요 없습니다.
3. 처음 실행할 때 Windows 가 **"Windows의 PC 보호"** 창을 띄울 수 있습니다. 아직 코드 서명 인증서가 없는 앱이라 나오는 안내입니다. **[추가 정보] → [실행]** 을 누르면 설치됩니다.

- 지원: Windows 10 · 11 (64비트)
- 받은 파일이 맞는지 보려면 PowerShell 에서 `Get-FileHash .\파일이름.exe` 를 실행해 Release 설명의 SHA-256 과 비교해 보세요.
- 설정 · 접속 정보는 `%APPDATA%\ho-sql` 에 있습니다. 새 버전을 설치해도 그대로 남습니다.
- 새 버전이 나오면 프로그램이 알려 줍니다. 환경 설정에서 끌 수 있습니다.
- 지우기: Windows 설정 › 앱 › 설치된 앱 › Ho-SQL › 제거 (0.9.22 까지는 "Ho-SQL Personal Edition" 으로 보입니다)

## 가격

- **개인 용도**: 무료. [무료 키](https://sql.horeetec.com/free.html)를 1년마다 다시 받습니다.
- **회사 업무용**: 1명 99,000원(부가세 포함) · 해외 $99, 1년 업데이트 포함. 베타가 끝나는 정식판 1.0.0 공개 전까지는 회사에서도 무료입니다. [가격 보기](https://sql.horeetec.com/#pricing)

## 문의 · 오류 신고

[Issues](https://github.com/hojoopapa/ho-sql-releases/issues) 에 DB 종류와 버전, Ho-SQL 버전을 함께 적어 주세요. 누구나 볼 수 있는 곳이니 **비밀번호 · 접속 주소 · 회사 데이터는 적지 마세요.** 공개하기 어려운 내용은 [문의](https://horeetec.com/#contact)로 보내 주세요.

---

## English

**Ho-SQL** is a Windows SQL IDE for people who write stored procedures in PostgreSQL, Oracle, MySQL and MariaDB. This repository holds the **installers and updates**. The source code is not public.

[Download](https://github.com/hojoopapa/ho-sql-releases/releases/latest) · [Website](https://sql.horeetec.com/en/) · [Help](https://sql.horeetec.com/en/help.html)

- **Procedures**: compiling (F8) points out missing tables and columns; test runs (F9) roll back by default.
- **Production safety**: production connections start read-only, and UPDATE or DELETE without WHERE asks again.
- **Results**: scroll large results, edit cells and save, export to Excel.
- **Documents**: table definitions, table lists and column definitions as Excel files.
- **AI tools**: read-only access for tools such as Claude Code (MCP).
- **Privacy**: no sign-up and no usage tracking. License keys are checked offline.

No Oracle Client needed. Oracle connections need Java 8 or later and the ojdbc driver.

### Install

1. Download the installer (`.exe`) from [Releases](https://github.com/hojoopapa/ho-sql-releases/releases/latest).
2. Run it. Choose "only for me" (no admin rights needed) or "anyone using this computer", and the folder.
3. If Windows shows **"Windows protected your PC"**, the app is not code-signed yet: click **More info → Run anyway**. To verify the file, compare its SHA-256 (`Get-FileHash`) with the one in the release notes.

Windows 10 · 11 (64-bit). Settings are kept in `%APPDATA%\ho-sql` across updates.

### Pricing

Free for personal use, with a [free key](https://sql.horeetec.com/en/free.html) renewed yearly. Business use is $99 per user with one year of updates, and is free until the beta ends with the release of version 1.0.0.

### Feedback

Please use [Issues](https://github.com/hojoopapa/ho-sql-releases/issues) and include your database and Ho-SQL versions. Issues are public: **do not post passwords, connection addresses or company data.**
