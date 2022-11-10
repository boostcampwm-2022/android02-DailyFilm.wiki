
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

## 2022-11-09 Day04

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
