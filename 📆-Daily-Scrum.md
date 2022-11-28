
# Week1

## 2022-11-07 Day01

### 오늘 한 일

- 아이디어 회의 → 쇼츠를 활용한 일기장 앱
- Feature List 작성 및 소요 시간 예상
    
    -> [Feature List](https://konkukackr-my.sharepoint.com/:x:/g/personal/pdh1018_konkuk_ac_kr/ETsOOyHroTZIjF_Unl9DHgYBx9EifOzm46lHJjjVBcif_g?e=gi8AXI)
    
- [Figma 화면 구성](https://www.figma.com/file/KfCz6EA177Wn8m8jlZ099h/%ED%99%94%EB%A9%B4-%EA%B5%AC%EC%84%B1?node-id=0%3A1)
    
  <img width="557" alt="image" src="https://user-images.githubusercontent.com/41554049/200275842-3783c7c3-9d15-4895-b886-209f9fea4e0d.png">
    
- Project Name 고민 (미완료)
    - clip
    - day
    - shorts
    - stamp

### 내일 할 일

- Project Name(앱 이름) 정하기
- Github Repository 생성
    - wiki 정리
    - project 생성
- 그라운드 룰 정하기
- 컨벤션 정하기
- 개발 환경 통일
- 기능적, 기술적 feature list 마무리


## 2022-11-08 Day02

### 오늘 한 일

- 프로젝트 이름 정하기 -> DailyFilm
- 그라운드 룰 작성
- 코드 컨벤션 작성
- Git 컨벤션 작성
- Github Projects, Labels, Milestone 설정
- 프로젝트 생성 및 gradle 의존성 추가
- PR로 Issue Resolve 처리

### 내일 할 일
- Figma 보충
- 멘토님과 회의
- 멘토님 피드백 받은 후에 프로젝트 보충

## 2022-11-09 Day03

### 오늘 한 일
#### Figma 보충
![image](https://user-images.githubusercontent.com/39405316/200719431-b5f0b9cd-3647-4190-b406-506412be25da.png)
- 로그인 화면 (구글 로그인)
- 영상 업로드 화면에 대한 고찰
    - 일반적인 업로드처럼 갤러리에서 선택하기
    - 인스타그램처럼 선택한 영상을 보여주면서 고르기 ✅
- 영상 편집 화면
    - 전체 길이가 5초인 건 고정, 슬라이드를 움직여 시작 지점만 변경하게 하기
- 내용 작성 화면에 대한 고찰
    - 배경에 영상이 재생되고 있고 그 위에 내용을 적기 1️⃣
    - 상단에 영상이 보이고 하단에 내용을 적기 2️⃣
### 멘토님 미팅
- 멘토님 자료
    - 썸네일 추출
        - [https://blog.naver.com/lys1900/221180556459](https://blog.naver.com/lys1900/221180556459)
        - [https://stackoverflow.com/questions/57470749/android-how-do-i-get-thumbnail-from-a-video-uri](https://stackoverflow.com/questions/57470749/android-how-do-i-get-thumbnail-from-a-video-uri)
- 숏츠 동영상 보기 화면
    - viewPager로 구성
- Activity vs Fragment
    - 리소스가 무겁고, 동영상 크기 및 메모리를 위해서 Fragment 구성 보다는 Activity로 하는걸 추천
    
          -> 종료랑 시작이 명확하므로, 동영상 시작 종료 관련 처리가 간편한 느낌
    
- 동영상 불러오기
    - 동영상 최적화에서 시간이 필요할것으로 예상
- 동영상 편집
    - [https://github.com/a914-gowtham/android-video-trimmer](https://github.com/a914-gowtham/android-video-trimmer)
    - [https://github.com/Ahmedbadereldin/Video-Trimmer-Android](https://github.com/Ahmedbadereldin/Video-Trimmer-Android)
        
        
- 동영상 기본 개념 (악 공부 필요)
    - iframe
    - decoding

- 심화 기술 (참고)
    - 네트워크 느릴경우 저화질로 스트리밍
- UI Kit
    - [https://www.figma.com/community/file/807688557354960949](https://www.figma.com/community/file/807688557354960949)
    - [https://www.figma.com/file/Tp6rUcouQbl31zSoBEFG2P/Figma-Material-Design-System-v3_1-preview](https://www.figma.com/file/Tp6rUcouQbl31zSoBEFG2P/Figma-Material-Design-System-v3_1-preview)
    - [https://kamushken.medium.com/prototyping-for-android-in-figma-9bdda0b94f4e](https://kamushken.medium.com/prototyping-for-android-in-figma-9bdda0b94f4e)

## 미팅 종료 후 업무 분담 및 논의사항

- 큰 틀
    - 캘린더 : 준형, 재현
    - 영상 : 무현, 동현
- week1 분담 사항
    - 각 파트별 회의 후 내용 정리 후 금요일 스크럼 시 공유
- 금일 논의 된 분담기능
    - Firebase 로그인
    - 기본 화면 틀 구성
    - DB 구조 설계
- 추가 논의 필요 사항
    - 로그인 페이지 필요 유무

### 내일 할 일
- 파트별 회의 진행 후 오후 6시에 내용 중간 공유
- 오전 스크럼시, MVVM 패턴 관련 Base 내용 논의

<br>

## 2022-11-10 Day04

### 오늘 한 일

**1. Base, Hilt, Application 논의 및 셋팅**
   - Base 생성 및 적용
   - Hilt Application 파일 수정
       - registerActivityLifecycleCallbacks 추가를 통한 Logging

**2. 작업소 Fork**

**3. 금일 작업계획 공유**

- **영상**
    - 외부 라이브러리 참고
    - MediaStore & ContentResolver 활용한 갤러리 내 비디오 불러오기
    - 상단 영상 미리보기 재생에 대한 고찰
    
- **캘린더**
    - 외부 라이브러리 참고 (멘토님 추천)
    - ViewPager2 + RecyclerView or CustomView 활용하여 캘린더 구현
    - RecyclerView로 먼저 구현한 후 성능상 문제 발생시 CustomView로 구현하여 비교

### 내일 할 일
- 기획공유 발표 전 모의 발표
    - 피드백 후 수정, 예상 질문 도출
- 회고 (다음주 계획)

## 2022-11-11 Day05

### 오늘 한 일

#### 1. 모의 발표

- 설계 공유 모의 발표 진행 (재현)
- 피드백 진행

#### 2. Firebase Auth - Google 로그인

- google-service.json hide 처리 필요 (+ API 키 재발급)

#### 그룹프로젝트 1주차 설계 공유

- 캠퍼들 피드백 사항
    - 단순한 기술 나열보다 각 기술들을 어떻게 사용할 수 있는지 명시하는 것이 더 좋아 보인다
    - 작년 부캠의 캘린더 커스텀 라이브러리를 참고해도 좋을 것 같다
    - 아이디어 멋지다
- 질문 내용
    - encoding 이나 압축에 대해서 고려하고 있나요?
    - 커스텀 캘린더로 만들 경우 외부 라이브러리를 사용한다면 어떤 라이브러리를 사용하실 건가요?
    - 이미지 혹은 긴 영상이 아닌 5초로 정하신 이유가 무엇인가요?
    

## Week1 회고

- 동현
    - 좋은 점: 의견 통일이 빠르게 되었고, Ground Rule을 정하는 데에 긴 시간이 걸리지 않았다.
    - 아쉬운 점: 설계 단계에서 작성한 문서 량이 어떻게 보면 부족하다고 볼 수도 있는 것 같지만(UML 작성 등), 마스터 님의 조언을 들어보니 선택사항인 것 같아서 사실 크게 아쉽지는 않다.
    - 개선할 점: Github의 여러 기능을 거의 처음 사용해보는 것이라 아직은 Issue 작성 등에 대해 숙련도가 떨어지는 것 같다. 하지만 이것도 시간이 지나면 금방 익숙해질 것이라고 생각한다.

- 무현
    - 좋은 점 : 적은 화면수로, 핵심 기능에 집중 할 수있고 기획이 좋다.
    - 아쉬운 점 : 기능에 대한 적용 기술에 대한 이해가 아직 부족함
    - 개선할 점 : 기능에 대한 필요한 기술을 더 학습하는 시간을 주말에 가져서 보충하기
        
        
- 재현
    - 좋은 점: 주제를 빠르게 선정하였고, 의견 충돌 없이 진행되었다.
    - 아쉬운 점:
        - Figma 활용법을 잘 몰라 생각한 느낌대로 화면을 구성하는 것이 힘들었다.
        - 처음 해보는 구현이 많아 예상 소요 시간을 계산하기 힘들었다.
    - 개선할 점: 처음 접하는 라이브러리, 기술들에 대한 학습이 필요하다. (특히 영상)

- 준형
    - 좋은 점: 기획이 빠르고 의견 충돌 없이 업무 분담이 빠르다.
    - 아쉬운 점: 핵심 기능에 대해 확실한 일정 관리가 부족하다. ( 처음 다루는 기능이기 떄문 )
    - 개선할 점: 핵심 기능에 대한 학습과 더욱 세세한 계획 세우기, 모든 학습 내용 정보 공유!!

# Week2

## 2022-11-14 Day01

### 스프린트 계획 회의
+ Notion 타임라인에 작성
+ 유동적으로 변경 가능

#### 캘린더
+ 11-14 ~ 11-15 Infinite ViewPager 구현 
+ 11-15 ~ 11-16 Calendar + RecyclerView 구현 
+ 11-16 ~ 11-18 CustomView Calendar 구현 후 RecyclerView 형식과 비교

#### 영상
+ 11-14 ~ 11-15 Custom Gallery 구현
+ 11-15 ~ 11-16 Custom Gallery에서 영상 미리보기 구현
+ 11-16 ~ 11-17 Firebase에 영상 업로드

## 2022-11-15 Day02
### 데모 관련 시나리오 내용 추가

- [피그마 프로토 타입 링크](https://www.figma.com/proto/KfCz6EA177Wn8m8jlZ099h/%ED%99%94%EB%A9%B4-%EA%B5%AC%EC%84%B1?page-id=0%3A1&node-id=15%3A325&viewport=-909%2C351%2C0.66&scaling=scale-down&starting-point-node-id=15%3A325) 추가
- 내용 보충

### 전일 작업 내용 공유

#### 영상

- Custom gallery 구현
    - ContentResolver, Media Store를 통한 갤러리 내에 비디오 data Load
    - Paging 적용
    - 안드로이드 버전에 따른 Permission 분기

#### 캘린더

- Infinite ViewPager2 를 사용하여 무한 스크롤 확인
- Fragment Position 적용
- ViewPager2 Fragment에 Calendar 객체 전달
- 캘린더에 표시할 날짜 Log 출력

### 오늘 할 작업 공유

- 영상
    - Custom Gallery Item 클릭시 영상 미리보기 재생
- 캘린더
    - Recyclerview Item 전달하여 view 구성


## 2022-11-16 Day03

### 캘린더

#### 전일 작업 내용

- RecyclerView 월별 달력 구현
- x월, 주(일~토) 에 대한 View 는 Activity 로 분리
- 아이템 클릭 이벤트 ( 사진, 날짜 )
- 업로드 버튼 클릭 시 선택된 데이터 객체 보내기
- 사진 Glide로 불러오기

#### Day2 이슈

> **ViewPager2 초기화 시 currentItem 애니메이션 설정 `setCurrentItem(int, boolean)`**
> 

```kotlin
// smoothScroll false 일 때 원래 position 부터 초기화
if (!smoothScroll) {
    mRecyclerView.scrollToPosition(item);
    return;
}

// smoothScoll true 일 때, default 값인 3 page 전부터 원래 position 으로 
// 스크롤 되는 애니메이션
if (Math.abs(item - previousItem
) > 3) {
    mRecyclerView.scrollToPosition(item > previousItem ? item - 3 : item + 3);
    // TODO(b/114361680): call smoothScrollToPosition synchronously (blocked by b/114019007)
    mRecyclerView.post(new SmoothScrollToPosition(item, mRecyclerView));
} else {
    mRecyclerView.smoothScrollToPosition(item);
}
```

> **DateModel list 를 초기화 하는 방법**
> 

```kotlin
private val _dateFlow = MutableStateFlow(initialDateList())
val dateFlow: StateFlow<List<DateModel>> = _dateFlow.asStateFlow()

private fun initialDateList(): List<DateModel> {...}
```

- Shared vs State
- Shared일 땐 왜 안됐나?
    - emit 시점의 문제
    - ViewModel init 시점에 emit하고 그 이후 collect 되어서 화면에 나올 수가 없다.

### 영상

#### 전일 작업내용

- Custom Gallery 구현
    - GridLayout으로 디바이스 내의 영상 목록 출력
        - MediaStore + ContentResolver 활용
        - Flow + Paging 라이브러리로 영상 목록 Load
        - CoordinatorLayout으로 동적 UI 구성 (하단으로 스크롤 시, 영상 위로 밀기)
    - 영상 선택 시 상단에 미리보기 재생
        - ExoPlayer 활용
            - 첫번째 영상 자동 재생
            - 영상 반복 재생

#### Day2 이슈

- Paging  원리 이해
- Flow 이해

### 오늘 할 작업 공유

#### 캘린더

- 아이템 클릭시 UI 변경 (background, Text 색상 변경)
- 이전 달, 다음 달 날짜 UI 다르게 표시 & 클릭 못하도록 변경
- 캘린더 보여지게 하고 클릭 못하게 하기
- 현재 달로 돌아오기
- Date Picker 로 정해진 날짜로 넘어가기
- 전체적인 캘린더 UI 다듬기

#### 영상

- Firestore 영상 업로드
- Paging, Flow 학습
- 커스텀 갤러리 아이템 클릭시 클릭된 UI로 변경 및 다듬기
- 커스텀 갤러리 화면 뒤로가기, 다음 추가

## 2022-11-17 Day04
### 오늘 할 일

#### 캘린더

- 월별 캘린더 스크롤시 Focus 자동 지정
- 캘린더 디자인 개선

#### 영상

- 영상 선택 후 Firebase 업로드
- 영상 선택시 해당 Item clicked UI 추가
- 상단에 넘어가기 및 돌아가기 버튼 추가

#### 데모 준비 - PM 04:00

- Launcher Activity → LoginActivity로 변경
- 캘린더 - 영상 Activity 연결하기
- 데모 영상 준비
- PPT 템플릿 간단하게 만들기

#### 기술 공유 내용 준비

# Week3

## 2022-11-21 Day01

### 스프린트 계획 회의진행
- [week3 스프린트 회의 결과](https://github.com/boostcampwm-2022/android02-DailyFilm/wiki/%F0%9F%8F%83%F0%9F%8F%BB-Sprint-Planning#week3-%EC%A3%BC%EA%B0%84-%EC%8A%A4%ED%94%84%EB%A6%B0%ED%8A%B8-%EA%B3%84%ED%9A%8D-%ED%9A%8C%EC%9D%98%EB%A1%9D)


## 2022-11-22 Day02

### Day1 작업 내용 공유

**캘린더**

- Glide 이슈 해결
- 아이템 높이 변경
    - 화면 크기에 맞게 동적 높이 부여
    - 한 달에 5주, 6주 구분하여 날짜 높이 변경
- 커스텀 DatePicker 구현

**영상**

- 영상 업로드 화면 추가
    - 뒷 배경 영상 재생
    - 사용자 텍스트 작성
- Firebase  Realtime database 업로드

### 오늘 할 작업 공유

**캘린더**

- Fragment, Activity 코드 정리
- 실제 썸네일 적용

**영상**

- 영상 편집 화면 구현 시작

**공통**

- collect 코드를 BindingAdapter로 걷어내는 부분 태환님께 조언듣기

**데이터 구조 수정**

- UID
    - 년월일 (20220101 형식)
        - 영상 URL
        - 내용 텍스트

## 2022-11-23 Day03

### Day2 작업 내용 공유

**캘린더**

- 실제 썸네일 적용
- 다운로드 된 영상 재생 구현

**영상**

- 영상 편집 라이브러리 적용
- FFMpeg 학습

### 오늘 할 작업 공유

**캘린더**

- [ ]  Fragment, Activity 코드 정리
- [ ]  한 달의 영상을 전체 재생

- 영상 재생 화면에서 스와이프 시 다음날 영상 재생

**영상**

- [ ]  리팩토링 및 디테일 다듬기
    - [ ]  업로드 완료 전까지 로딩화면 보여주기
    - [ ]  ContentResolver 필터링하기 (최소 5초 이상 영상 가져오기)
    - [ ]  Video 선택화면
        - [ ]  비디오 item 선택시 selected UI (클릭된 효과) 추가
        - [ ]  다음 버튼 가시성 개선
        - [ ]  마지막 완료 버튼을 인스타처럼 하단으로
        - [ ]  뒤로가기 버튼 추가
        - [ ]  라이브러리 사용 툴바와 통일성있게 UI 수정
    - [ ]  권한 거절 시 처리?
        - [ ]  다시 액티비티 열 때마다 권한 요청

    

- [ ]  학습
    - [ ]  사용 라이브러리 내부 동작 확인 !!!!
        - [ ]  재생 슬라이드 바에 썸네일 뜨는 구현
        - [ ]  동영상 편집 구현
        - [ ]  편집 된 동영상 내부 저장소 저장
    - [ ]  FFmpeg for Android 학습

## 2022-11-24 Day04

### Day3 작업 내용 공유

**캘린더**

- firebase 실시간 업데이트 리스너 처리
- fragment, activity 코드 정리

**영상**

- 영상 편집 API 호환성 해결 (접근 권한)
- 영상 선택 화면
    - 선택된 Item 알파값 변경
    - Toolbar Collapse 조절

### 오늘 할 작업 공유

**캘린더**

- firebase 실시간 업데이트 리스너 flow lifecycle 처리
- Room 적용
- 한 달 영상 전체 재생 구현, 영상 재생 화면에서 스와이프 구현

**영상**

- 다음 버튼 가시성 개선 및 툴바 관련 작
- 내용 작성 화면 리팩토링
    - 글자 크기 변경
    - 백그라운드 색상이 글자 트래킹하도록 하기

# Week4

## 2022-11-28 Day01

### Week4 주간 스프린트 계획 회의록

### 1. 이번주 목표

- 자동로그인, 로그아웃, 로그인
- 캘린더
    - 페이지 이동 시 버벅거림 해결 - [자료](https://developer.android.com/topic/performance/vitals/render?hl=ko)
    - Room 적용
    - 영상 재생 화면에서 swipe 로 다음 영상 재생시키기
    - 한 달 영상 연속재생 날짜, 내용 표시
    - 로그아웃 시 캘린더 처리
    - 전체 재생 버그
        - 영상이 없는 달로 이동 시 전 달의 전체 영상이 재생 됨.
- 영상
    - 리팩토링
        - Video 선택화면
            - 가시성, 통일성 개선
            - 권한 거절 시에 처리 
            → 지금은 권한 요청이 딱 한번만 되고 있음
        - Video 자르기 화면
            - 영상 압축하기
        - 내용 작성 화면
            - 내용 작성 EditText에 SpanningString 적용
            - 동적 글자 크기
            - Loading시 뒷배경 어둡게하기
        - 공통
            - 뒤로가기 전단계로 이동 
            (현재는 뒤로가기 하면 바로 캘린더화면으로 이동)
    - 영상 수정
- Firebase AppDistribution 0.0.1 version 배포
- README.md 작성

### 2. 담당자

- 커스텀 캘린더: 김재현, 이준형
- 커스텀 갤러리: 박동현, 김무현

### 3. 상세 개발 일정 논의

![image](https://user-images.githubusercontent.com/1384203/204177846-76e4c1d4-de59-4c02-8965-c8fedf1b9f09.png)

**커스텀 캘린더 + 영상 재생 화면**

1. 한 달 영상 연속 재생 날짜, 내용 표시
2. 영상 재생 화면에서 swipe 적용
3. Room 적용
4. 로그아웃 시 캘린더 처리
5. 페이지 이동 시 버벅거림 해결
6. 영상 재생 화면 UI 개선
    - 소리 토글 버튼 추가
    - 타이틀, 내용 표시 UI 개선
- **Day01~02 :** 한 달 영상 연속 재생 날짜, 내용 표시
- **Day02~03 :** 영상 재생 화면에서 swipe 적용, Room 적용, 로그아웃 시 캘린더 처리
- **Day03~04 :** 페이지 이동 시 버벅거림 해결, 영상 재생 화면 UI 개선

**커스텀 갤러리**

- **Day01~02 :**
    - 자동 로그인 적용 @김무현 mudol
    - Video 선택 화면 @김무현 mudol
    - Video 자르기 화면 @박동현
        - 영상 압축해서 넘기기
    - 내용 작성 화면 @박동현
        - 내용 작성 EditText에 SpanningString 적용
        - 동적 글자 크기
- **Day02~04 :**
    - 뒤로가기 개선 @김무현 mudol
    - Loading 전체적으로 적용 @김무현 mudol
    - 권한 거절 시 처리 @박동현
    - Video 선택 화면 @박동현
        - 영상 미리보기 소리 켜고 끄기 버튼
        - GridLayout Item 간격 일정하게 변경

### 4. 논의한 내용 공유

- Firebase AppDistribution 0.0.1 버전 배포
- README 작성
- 테마, Style , Logo 적용

### 5. 데모 시나리오

[Figma Prototype](https://www.figma.com/proto/KfCz6EA177Wn8m8jlZ099h/%ED%99%94%EB%A9%B4-%EA%B5%AC%EC%84%B1?node-id=161%3A1323&scaling=scale-down&page-id=0%3A1&starting-point-node-id=161%3A1323&show-proto-sidebar=1)

|  | 화면명 | 테스트 상황 | 시나리오 진행에 필요한 값 | 시나리오 진행에 필요한 조건 | 예상 실행 결과 |
| --- | --- | --- | --- | --- | --- |
| 영상 재생 화면 스와이프 | DailyFilm | 영상이 재생 되고 있는 다음 날짜에 영상이 있다면 스와이프로 이동 가능 | 전체 날짜 데이터 | 다음 날짜에 영상이 존재 해야 함 | 영상이 재생 되고 있는 다음 날짜에 영상이 있다면 스와이프로 이동 |
| 압축된 영상 업로드 | FilmUpload | 선택한 영상을 압축하여 글과 함께 
서버로 업로드 | 선택한 날짜 데이터, 편집된 영상 URI | 구글 계정, 영상 데이터 유무, 
외부저장소 접근 권한 | 영상이 다 업로드 될 때까지
Loading 이미지가 보이며, 뒷배경이 흐려짐 |
| 영상 자르기 | TrimVideo | 10초 이상인 동영상을 선택했을경우, 10초로 제한하여 원하는 구간을 선택하는 경우 | 사용자 선택 구간,  영상 URI | 구글 계정, 영상 데이터 유무, 
외부저장소 접근 권한 | 사용자가 선택한 동영상 구간으로 영상이 편집된다. |
| 자동 로그인 | Login | 로그인이 유지되어 있다면 자동으로 캘린더 화면이 보여진다. | Firebase Auth | 로그인이 되어 있는 상태 | 로그인 화면이 보여지지 않고 바로 캘린더 화면으로 넘어간다. |
| 로그아웃 | Calendar, Login | 로그아웃 클릭 시 로그인 화면으로 이동 | Firebase Auth | 로그인이 되어 있는 상태 | 로그인 화면으로 이동 |
