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

<br>

## Week3 주간 스프린트 계획 회의록
### 1. 이번주 목표

- 캘린더 디자인 개선, 이슈 해결
- 영상 및 내용 업로드
- 실제 썸네일 캘린더에 적용
- 영상 재생 화면 구현
### 2. 담당자

- 커스텀 캘린더 : 재현, 준형
- 커스텀 갤러리 : 무현, 동현
### 3. 상세 개발 일정 논의

![image](https://user-images.githubusercontent.com/88112525/202944805-23656f73-6d0c-4a04-b92d-be7eecb37169.png)

**커스텀 캘린더 + 영상 재생 화면**

1. Glide 메모리 이슈 해결
2. 한 달에 5주, 6주 구분하여 날짜 높이 변경
3. 캘린더 디자인 개선 ?? → (아이템 높이, )
4. Fragment, Activity 코드 정리
5. DatePicker 디자인 개선
- **Day01~02 :** Glide 메모리 이슈 해결, 아이템 높이 동적으로 변경
- **Day02~03 :** Fragment, Activity 코드 정리, 실제 썸네일 적용, DatePicker 디자인 개선
- **Day03~04 :** 영상 재생 화면(내용 작성 화면 재사용) 동작 구현

### 4. 논의한 내용 공유

**CI/CD 자동 배포**

- 후순위로 미루기

**Data 구조**

- 사용자 UID
    - 날짜
        - 영상 URL
        - 썸네일 URL
        - 텍스트

**Data 예시**

- 사용자 UID
    - 2022-11-21
        - 영상 URL
        - 썸네일 URL
        - 텍스트
    - 2022-11-22
    - 2022-11-23
    - ….



### 5. 데모 시나리오

[Figma Prototype](https://www.figma.com/proto/KfCz6EA177Wn8m8jlZ099h/%ED%99%94%EB%A9%B4-%EA%B5%AC%EC%84%B1?node-id=122%3A938&scaling=scale-down&page-id=0%3A1&starting-point-node-id=122%3A938&show-proto-sidebar=1)

| 테스트 명 | 화면명 | 테스트 상황 | 시나리오 진행에 필요한 값 | 시나리오 진행에 필요한 조건 | 예상 실행 결과 |
| --- | --- | --- | --- | --- | --- |
| 동적 아이템 높이 | Calendar | 기기의 크기가 변하거나 월별 주차 수(5주 or 6주)가 다를 경우 | 기기 크기 값, 월별 일자 데이터 | 디바이스 화면 크기 | 화면 크기와 월별 주차 수에 맞게 아이템 높이가 조절되어 화면에 표시 |
| 캘린더 썸네일 | Calendar | 사용자에 맞는 캘린더 데이터를 가져와 날짜마다 썸네일을 보여준다. | 썸네일 Url, 유저 UID | 구글 계정 | 사용자가 업로드 했던 영상의 썸네일이 날짜에 맞게 캘린더에 보여진다. |
| 영상 재생 화면 이동 | DailyFilm | 사용자가 캘린더의 썸네일을 클릭하여 영상을 재생하는 경우 | 선택한 날짜 정보, 썸네일 URL, 영상 URL,
유저 UID, 내용 텍스트 | 구글 계정 | 영상이 업로드 된 날짜를 클릭할 시 영상 재생 화면으로 이동하여 영상이 재생된다. |
| 영상에 대한 내용 작성 | FilmUpload | 사용자가 영상을 선택한 후  다음화면으로, 영상에 대한 Text를 입력하는 상황 | 내용 텍스트 | 이전 영상 선택화면에서 영상 선택 한 후 페이지 진입 | 뒷 배경에 영상이 재생되면서, 사용자가 입력한 Text가 화면에 표시 |
| 영상과 사용자 입력 Text 업로드 | FilmUpload | 영상 선택과, Text작성을 완료한 후 서버로 업로드하는 상황 | 내용 텍스트, 영상 URI | 5번 조건 + 사용자 입력 Text | DB에 내용 및 Cloud Storage URL이 업로드 완료 |

