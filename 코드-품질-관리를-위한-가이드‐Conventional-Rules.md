## 1. IntelliJ 확장(Extension) 가이드
IntelliJ IDEA에서 생산성을 높이기 위해 유용한 확장(플러그인)을 설치하고 설정하는 가이드입니다.

### 필수 확장 목록
- Key Promoter X: 단축키를 익히기 위한 플러그인. 자주 사용하는 명령어의 단축키를 제안합니다.
- SonarLint: 코드 품질을 실시간으로 분석하고 문제를 발견합니다.
- Lombok: Lombok 어노테이션을 사용하여 보일러플레이트 코드를 줄입니다.
- CheckStyle-IDEA: 코드 스타일을 체크하고 규칙을 설정합니다.
- Eclipse Code Formatter: Eclipse의 코드 포맷터를 사용하여 일관된 코드 스타일을 유지합니다.

### 확장 설치 방법
- IntelliJ IDEA 실행: IntelliJ IDEA를 엽니다.
- Settings/Preferences 열기:
- Windows/Linux: File -> Settings
- macOS: IntelliJ IDEA -> Preferences
- Plugins 선택: 왼쪽 메뉴에서 Plugins를 선택합니다.
- Marketplace에서 플러그인 검색: 필요한 플러그인을 검색하고 Install 버튼을 클릭합니다.
- IDE 재시작: 플러그인 설치 후 IDE를 재시작합니다.

## 2. Java 코딩 스타일 가이드
일관된 코드 스타일을 유지하기 위한 Java 코딩 규칙입니다.

### 네이밍 규칙
- 클래스 이름: 명사형, 파스칼 케이스 (예: UserAccount, OrderService)
- 메서드 이름: 동사형, 카멜 케이스 (예: calculateTotal, fetchUser)
- 변수 이름: 소문자 시작, 카멜 케이스 (예: userName, orderList)
- 상수 이름: 대문자, 단어 간 언더스코어 (예: MAX_RETRIES, DEFAULT_TIMEOUT)

### 코드 레이아웃
- 인덴트: 스페이스 4칸 (탭 대신 스페이스 사용)
- 줄 바꿈: 120자 이상 시 줄 바꿈
- 중괄호: 모든 제어문(if, else, for, while 등)에 중괄호 사용
- 공백: 연산자와 키워드 주변에 공백 사용 (예: if (a == b), for (int i = 0; i < n; i++))

### 주석
- 클래스와 메서드 주석: Javadoc 스타일 (/** ... */)
- 인라인 주석: 중요한 코드 라인에 대한 짧은 설명 (// ...)

```
public class UserService {
    private static final int MAX_USERS = 1000;

    public List<User> fetchAllUsers() {
        // 모든 사용자 정보를 가져옵니다.
        return userRepository.findAll();
    }

    /**
     * 주어진 ID로 사용자를 검색합니다.
     * 
     * @param userId 사용자 ID
     * @return 사용자 객체
     */
    public User fetchUserById(String userId) {
        return userRepository.findById(userId);
    }
}
```

## 3. 깃 관리, 깃모지 및 커밋 가이드
효율적인 Git 사용을 위한 규칙과 커밋 메시지에 이모지를 사용하는 방법입니다.

### 브랜치 전략
- main: 배포 가능한 상태의 안정적인 코드
- develop: 다음 배포를 위해 개발 중인 코드
- feature/: 새로운 기능을 개발하는 브랜치 (예: feature/user-authentication)
- bugfix/: 버그 수정을 위한 브랜치 (예: bugfix/fix-login-error)
- hotfix/: 긴급한 수정이 필요한 브랜치 (예: hotfix/security-patch)
- 커밋 메시지
- 커밋 메시지는 간결하고 명확하게 작성합니다. 커밋 제목과 설명을 구분하여 작성합니다.

### 형식: 이모지 [타입]: 메시지
예시:
- ✨ feat: 새로운 사용자 인증 기능 추가
- 🐛 fix: 로그인 오류 수정

커밋 이모지
- ✨ feat: 새로운 기능 추가
- 🐛 fix: 버그 수정
- 📝 docs: 문서 수정
- 🎨 style: 코드 포맷 변경 (동작에 영향 없는 변경)
- ♻️ refactor: 코드 리팩토링
- 🚀 perf: 성능 개선
- ✅ test: 테스트 추가 또는 수정
- 📦 chore: 기타 변경사항 (빌드, 도구 등)

```
🐛 fix: 로그인 오류 수정

로그인 시 발생하던 NullPointerException을 수정했습니다.
문제는 유효하지 않은 사용자 데이터 때문이었습니다.
```

가이드는 chatGPT를 사용해서 만들었습니다.
위 가이드를 사용해서 앞으로 차차 제 코드 스타일을 맞춰갈 예정입니다.