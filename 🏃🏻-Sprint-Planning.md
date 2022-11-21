## Week2 주간 스프린트 계획 회의록

### 1. 이번주 목표

- 커스텀 캘린더 구현
- 커스텀 갤러리 구현 및 Firebase 영상 업로드 테스트

### 2. 담당자

- 커스텀 캘린더 : 재현, 준형
- 커스텀 갤러리 : 무현, 동현

### 3. 상세 개발 일정 논의

<img width="591" alt="image" src="https://user-images.githubusercontent.com/1384203/201576280-e2f22722-1c75-4945-bc73-8099018f44cc.png">

**커스텀 캘린더**

- Day01~02 : Infinite ViewPager2 구현 & Calendar 객체 학습
- Day02~03 : RecyclerView를 이용한 커스텀 캘린더 구현
- Day03~04 : CustomView를 이용한 커스텀 캘린더 구현 및 RecyclerView와 비교

**커스텀 갤러리**

- Day01~02 : 커스텀 갤러리 구현 (Layout, 영상 URI 받아오기)
- Day02~03 : 커스텀 갤러리 영상 미리보기 재생
- Day03~04 : Firebase에 영상 업로드 테스트, 영상 길이 편집 시도

### 4. 논의한 내용 공유

- 페어 그룹별 학습 내용, 주간 계획 공유

### 5. 데모 시나리오

[Figma Prototype](https://www.figma.com/proto/KfCz6EA177Wn8m8jlZ099h/%ED%99%94%EB%A9%B4-%EA%B5%AC%EC%84%B1?page-id=0%3A1&node-id=15%3A325&viewport=-909%2C351%2C0.66&scaling=scale-down&starting-point-node-id=15%3A325)



테스트 명 | 화면명 | 테스트 상황 | 시나리오 진행에 필요한 값 | 시나리오 진행에 필요한 조건 | 예상 실행 결과
-- | -- | -- | -- | -- | --
구글계정을 이용한 로그인 | Login | 유저가 DailyFilm 서비스를 이용하기 위하여 본인 소유 구글 계정으로 회원가입 및 로그인하는 상황 | 유저본인의 구글 계정의 Token값 | 네트워크 연결, 사용자 본인의 구글계정 | 로그인 성공 및 캘린더 화면 이동
ViewPager2를 이용한 무한스크롤 | Calendar | 유저가 다음 달 또는 이전 달의 달력을 보기 위해서 좌, 우로 스크롤하여 넘기는 상황 | Int.MAX_VALUE | FragmentStateAdapter 를 상속받는 adapter | 무한 스크롤 성공
캘린더 화면 출력 | Calendar | 좌, 우 스크롤로 날짜를 옮기며 특정 월의 달력을 보기 위해 | Calender 객체의 year, month, dayOfMonth 속성 |   | 특정 월의 달력 화면 출력
메뉴 화면 표시 | Calendar | 사용자의 정보를 확인하기 위해 | User 데이터 | DrawLayout | 메뉴 화면 표시 성공
업로드 화면으로 이동 | Calendar | 특정 월의 달력을 보기 위해 좌, 우 스크롤로 날짜를 옮기는 상황 | 캘린더에 선택된 날짜 데이터 | 업로드 화면 | 업로드 화면으로 이동
커스텀 갤러리 영상 목록 불러오기 | CustomGallery | DailyFilm에 하루를 기록한 영상을 고를때 | 내부 저장소에 저장되어있는 동영상 | 내부 저장소 Video 접근 권한 | 갤러리에서 %d초 이하의 영상만 GridLayout에 표출
갤러리 영상 미리보기 | CustomGallery | 업로드 할 특정 영상을 선택했을 때 | 선택된 영상 URI 값 | 디바이스 내에 영상 파일이 존재 | 화면 상단 영역에 선택한 동영상이 재생됨


## Week3 주간 스프린트 계획 회의록
