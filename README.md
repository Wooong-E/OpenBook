# OpenBook — 모바일 도서관 관리

도서 정보와 대출 현황을 확인하는 Android 앱입니다. 저장소에는 Android 클라이언트와 서버 측 PHP 코드가 있습니다.

| 경로 | 역할 |
| --- | --- |
| [OpenBook](OpenBook/) | Java 기반 Android 클라이언트 |
| [GIT_PHP](GIT_PHP/) | 도서 조회, 대출 및 리뷰 등에 사용하는 PHP API |

## 로컬 실행

1. JDK 17과 Android Studio를 준비합니다.
2. Android Studio에서 `OpenBook/` 폴더를 열고 Gradle을 동기화합니다.
3. Android 8.0(API 26) 이상 기기 또는 에뮬레이터를 선택해 실행합니다.
4. 대출 등 서버 기능을 테스트하려면 별도 PHP·DB 테스트 환경과 클라이언트 연결 설정이 필요합니다. DB 접속 정보와 테스트 계정은 각자의 로컬 환경에서 준비하세요.

경로 문제로 빌드가 실패하면 영문과 숫자로만 된 경로에 저장소를 복제해 보세요.
