# Lighthouse 성능개선
## 📄📄📄 기록_1
  Performance: 81 점 | Accessibility: 96 점 | Best Practices: 67 점 | SEO: 100 점

  First Contentful Paint: 0.6s  
  Time to Interactive: 1.5s  
  Speed Index: 1.5s  
  Total Blocking Time: 60ms  
  LCP (Largest Contentful Paint): 1.6s  
  Cumulative Layout Shift: 0.145  

## ✅ 조치 1 ✅
### 조치 내용: 적절한 크기의 이미지 - 0.36s 절감
크기가 적절하지 않은 모든 이미지와 함께 잠재적인 절감량이 KiB(kibibytes) 단위로 표현  

과도한 크기의 이미지를 계산하는 방법:  
    - 렌더링된 이미지의 크기를 실제 이미지의 크기와 비교  
    - 렌더링된 크기에는 장치 픽셀 비율도 고려  

렌더링 된 이미지가 실제 이미지 파일의 크기가 더 크면 그만큼 낭비

조치 상세:  
  1. 이미지 파일 크기 최적화  
    png-24, 128색, 1418px 파일을 png-8, 8색, 300px로 변환  
    평균 60KB에서 3KB로 최적화  

## 📄📄📄 기록_2
  Performance: 81 점 => 98 점  

  First Contentful Paint: 0.6s => 0.5s  
  Time to Interactive: 1.5s => 1.5s  
  Speed Index: 1.5s => 0.5s  
  Total Blocking Time: 60ms => 40ms  
  LCP (Largest Contentful Paint): 1.6s => 1.1s  
  Cumulative Layout Shift: 0.145 => 0.003  


## 🚫 조치 2 🚫
### 조치 내용: 차세대 형식을 사용해 이미지 제공하기
왜 차세대 포멧으로 서비스해야하는가?  
    - webp 포멧은 기존의 JPEG, PNG에 비해 더 놓은 압축률 그리고 높은 품질의 형식이다.  
    - 더욱 빠르게 로드되고 더 적은 셀룰러 데이터를 소비한다.  

Browser compatibility?  
  https://caniuse.com/webp 에서 확인 결과,  
  전 세계에서 이전 브라우저를 사용하는 1.478%에게만 지원이 안된다.  


조치 상세:  
  이미지 크기를 최적화를 시킨 png 파일을 webp 파일로 변환  
  평균 3000 byte 에서 2000 byte로 압축  

## 📄📄📄 lighthouse - 로컬 측정 기록 - 🚫악화🚫  
  Performance: 98 => 91점  

  LCP (Largest Contentful Paint): 1.1s => 1.2s  
  Cumulative Layout Shift: 0.003 => 0.19  


## ✅ 조치 3 ✅
### 조치 내용: img 태그의 loading: lazy 속성 사용하기
mdn:
  이미지가 뷰포트의 일정 거리 안으로 들어와야 불러온다.  
  거리는 브라우저가 정의.  
  이미지를 보게 될 것으로 충분히 예상 가능한 상황에만 불러움,  
  불필요하게 네트워크와 저장소 대역폭을 절약  

서비스 특성 상 해당 조치가 의미있는 변화를 이끌어내지 못할 것이라 예상  
  (뷰포트 밖에서 이미지가 로드되는 일이 거의 없음)  
  하지만 성능엔 문제가 없지만 SEO 향상을 위해 alt에 정보를 넣듯이 기본 설정으로 넣는다면 좋을 것이라 예상된다  

## ✅ 조치 4 ✅
### 조치 내용: 렌더링 차단 리소스 제거하기 - 0.23s 절감
리소스가 페이지의 첫 페인트를 차단하고 있다  
중요한 JS/CSS를 인라인으로 전달, 중요하지 않은 모든 JS/Style을 지연하는 것이 좋다.  
  
script 태그의 async와 defer 공통점:  
- 스크립트를 다운로드 하는 동안 문서 렌더링이 중단되지 않는다.  

script 태그의 async와 defer 차이점:  
- async는 다운로드 시에는 중단되지 않지만, 스크립트를 실행하는 동안에는 HTML 파싱을 멈춘다  
- defer는 HTML 파싱이 전부 끝난 후에 스크립트를 실행한다.  

조치:  
    현 서비스에서 script로 가져오는 것은 네이버 지도 api, fontawesome이다.  
    모두 첫 페인트 시에 사용되지 않고 사용자의 interaction 이후에 나타나는 부분이다.  
    따라서 로드시에도 멈추지 않고, 전부 페인트 되었을 때 실행시키는 defer를 사용하는 것이 합리적이다.  


## 📄📄📄 기록_3
  Performance: 98 점 | Accessibility: 96 점 | Best Practices: 75 점 | SEO: 100 점  

  First Contentful Paint: 0.3s  
  Time to Interactive: 0.3s  
  Speed Index: 0.4s  
  Total Blocking Time: 0ms  
  LCP (Largest Contentful Paint): 1.2s  
  Cumulative Layout Shift: 0.145  

## ✅ 조치 5 ✅
### 조치 내용: 사용하지 않는 자바스크립트 삭제하기 - 코드 분할 및 지연로딩 - 0.22s 절감
리액트 공식문서 - https://ko.reactjs.org/docs/code-splitting.html  
ref: https://web.dev/unused-javascript/?utm_source=lighthouse&utm_medium=lr  
사용하지 않는 JS는 페이지 로드 속도를 저하시킨다.  
그리고 말 그대로 그 자체로 낭비다.  

ref: https://web.dev/reduce-javascript-payloads-with-code-splitting/  
대용량 JS를 보내면 사이트 속도에 악영향.  
번들을 분할하면, 구문 분석 및 컴파일해야 하는 스크립트의 양이 최소화되어 페이지 로드 시간이 개선된다.  
번들을 여러 조각으로 나누고 필요한 것만 보내기  

동적 가져오기를 사용하여 관련있는 interaction이 있는 경우에만 가져오도록 코드를 수정할 수 있다  
분할된 코드는  
초기 번들에 포함되지 않고, 지연 로드되거나 필요할 때만 사용자에게 제공된다.
FE에서 Route, Component 수준에서 분할하는 것은 지연 로드하는 더 간단한 방법  

ref: https://web.dev/i18n/ko/code-splitting-suspense/  
큰 JS를 전송할 때의 문제는  
저사양 장치와 저속 네트워크 연결에서 페이지 로드에 걸리는 오랜 시간  
코드 분할 및 지연 로딩은 이를 개선할 수 있다.  

이를 위해 리액트에서는 Suspense와 React.lazy를 제공한다  

### 구체적인 조치  
Route 단에서 index 페이지를 제외한 페이지 담당 컴포넌트를 지연 로딩,  
modal, dialogue Templete 컴포넌트에서 import 되는 컨텐츠 담당 컴포넌트를 지연 로딩  


## 📄📄📄 기록_4
  Performance: 98  => 99 점 | Best Practices: 75 => 83 점  

  First Contentful Paint: 0.2s  
  Time to Interactive: 1.5 => 1.3s  
  Speed Index: 0.4 => 0.3s. 
  Total Blocking Time: 60ms => 40ms  
  LCP (Largest Contentful Paint): 1.5 => 1.1s  
  Cumulative Layout Shift: 0.0  

## ❓ 조치 6 ❓
### 조치 내용: 자바스크립트 축소
리액트 공식문서 = https://ko.reactjs.org/docs/optimizing-performance.html  
ref: https://web.dev/unminified-javascript/?utm_source=lighthouse&utm_medium=devtools  
JS 파일을 축소하면 파일 크기와 스크립트 구문 분석 시간을 줄일 수 있다  
축소되지 않은 JS 파일을 축소할 때 잠재적으로 절약할 수 있는 키비바이트(KiB)가 표시  

524.3 중 213.1 KiB 현재 절반 가까이 축소 할 여지가 남아있다.  

이미 npm build를 통해 배포된 서버에서는 자바스크립트 축소가 진행된 이후다.  


## 💩💩💩💩💩 조치 5 에 대한 문제점 💩💩💩💩💩

극단적인 깜빡거림 발견  

코드 분할과 지연 로딩으로  

극적으로 로딩 시간은 줄였지만,  
사용자의 모든 인터렉션마다 극단적인 깜박거림이 생긴다.  
큰 JS파일을 한번에 받아와서 처음 로딩 시간은 오래 걸리지만  
그 이후에는 매우 좋은 유저경험을 제공하는  
리액트의 장점이 전부 사라졌다.  

이러면 일반적인 HTML 웹사이트와 다를 것이 없다.  
개선이 필요하다  

### 조치 내용
1. 지연 로딩을 국소적으로 사용하는 조치

  사용자 경험 측면에서,  
  레이아웃이 크게 바뀔경우에는  
  잘 인지하지 못한다  

2. Loading 스피너  
  
  Suspense fallback에  
  Loading 스피너를 보여주는 컴포넌트를 넣어주기  
 
  인터넷이 느린 환경에서 접속하는 유저의 UX를 위해 넣어주기
  
# Profiler를 이용한 React 렌더링 최적화

## IndexPage: 2.9ms 
  1. state: sports, hoverSports  

  2. 현 상황  
    state가 바뀔 때마다  
    SportsName만 리렌더링 되면 되는데,  
    전체 컴포넌트가 리렌더링된다.  
    ReuseBtn과 SportsComp는 리렌더링 될 필요 없다.  

 ### ✅ 조치 1  
    조치 내용: ReuseBtn 메모이제이션
    조치 효과: 
      state가 변경되어 리렌더링 될 때마다 0.3ms를 소비했던
      ReuseBtn 리렌더링 일어나지 않음
 ### ✅ 조치 2
    조치 내용: SportsComp에서 SportsImgBox 컴포넌트 분리 후 메모이제이션
    조치 효과: 
      state가 변경되어 리렌더링 될 때마다 2.0ms를 소비했던
      SportsImgBox 리렌더링 일어나지 않음

 ### 📄 최종: 2.9ms => 0.6ms (평균)

## Signup: 4ms
  1. state: 유효성 검사를 위한 6개의 state
  2. 함수:
    - 유효성 검사를 위한 3개의 함수
    - 중복체크 2개
    - 로그인으로 이동하는 함수 1개
    - 회원가입 로직 1개

  3. 현 상황 진단  
    input에 타이핑을 제외하고,  
    모든 유저 인터렉션에서, 전체 컴포넌트 리렌더링 발생  
    Atomic Design system을 적용해서  
    ReuseTitle, ReuseTitleBox, SwitchLoginSignup 컴포넌트 분리, 메모이제이션이 필요해보이고,  
    ReuseInput의 메모이제이션  

 ### ✅ 조치 1
    조치 내용: SwitchToLogin 컴포넌트 분리 후 메모이제이션  
    조치 효과: 0.3ms  
 ### ✅ 조치 2
    조치 내용: InputTitle 컴포넌트 분리, Reuse로 변환, 메모이제이션  
    조치 효과: 0.3ms * 3개  
 ### ✅ 조치 3
    조치 내용: Atomic Design 패턴을 적용,  
            분리된 InputTitle + ReuseBtn => ReuseTitleBox 생성, 메모이제이션  
    조치 효과: 0.4ms * 3개  
 ### ✅ 조치 4
    조치 내용: ReuseInput 메모이제이션  
    조치 효과: 0.2ms * 3  
 ### ✅ 조치 5
    조치 내용: 의존성이 없는 유효성검사 함수 3개 useCallback 대신 파일분리  
    조치 효과: 0.1ms or 거의 없음  
 ### ❓ 조치 x
    ReuseBtn에 주입되는 doSignup 함수를 useCallback으로 메모이제이션 가능한가?  
      가능하긴 하지만,  
      선언된 모든 state값을 dependency Array에 주입해야하기 때문에,  
      메모이제이션을 해도 매번 재선언 된다.  
      따라서 조치를 하지 않기로 결정  

 ### 📄 최종: 4ms => 0.7ms (평균)

## Login
### ✅ 간편조치
  DialTemplate이나 modalTemplate을 건드리지 않는 이상  
  해당 컴포넌트 내에서 리렌더가 일어날 경우는 없다.  
  카카오 소셜로그인 함수만 받아오지 말고,  
  버튼 컴포넌트로 분리, 메모이제이션 후 import 시키고,  
  Signup에서 만든 Reuse 컴포넌트로 대체하는 것으로 마무리  

## MatchWirte: 3.0ms
  1. state:  
    whenErr, intakeErr, place  
  2. 함수: 
    preventKeyDown,  
    selectChangeHandler,  
    makeMatch,  
    thisRegionBowling,  

 ### ✅ 조치 1
    조치 내용: ReuseTitleBox로 InputTitleBox 대체
    조치 효과: 0.4ms
 ### ✅ 조치 2 
    조치 내용: ReuseTextarea 메모이제이션
    조치 효과: 0.2ms
 ### ✅ 조치 3
    조치 내용: MapNaver 메모이제이션
    조치 효과: 0.1ms
  
 ### 📄 최종: 3.0ms => 1.2ms(평균)

## Header: 2.3ms
  
 ### ✅ 조치 1
    조치 내용: ReuseWeather 메모이제이션
    조치 효과: 0.3ms
 ### ✅ 조치 2
    조치 내용: HeaderLogo 컴포넌트 분리 후 메모이제이션
    조치 효과: 0.3ms
 ### ✅ 조치 3
    조치 내용: Sse 메모이제이션
    조치 효과: 0.2ms
 ### ✅ 조치 3
    조치 내용: ReuseProfile, ReuseBadge, MyReservedCnt 메모이제이션
    조치 효과: 0.2ms
 ### ✅ 조치 4
    조치 내용: getMyLocation 컴포넌트 분리
    조치 효과: 0.2ms
 ### ✅ 조치 5
    조치 내용: GreetMsg 컴포넌트 분리 및 메모이제이션
    조치 효과: 0.2ms

 ### 📄 최종: 2.3ms => 1.1ms (평균)

## myPage 5.5ms
 ### ✅ 조치 1
    조치 내용: ReuseVerticalBtns를 UserBtns 대체
    조치 효과: 0.5ms
 ### ✅ 조치 2
    조치 내용: ReuseRank 분리 후 RankArticle 대체
    조치 효과: 1.1ms
 ### ✅ 조치 3
    조치 내용: ReuseProfile + ReuseVerticalBtns + ReuseRank
            => MyPageHead 컴포넌트 분리 후 메모이제이션
    조치 효과: 1.0ms
 ### ✅ 조치 4 🎉
    조치 내용: ToggleBtn + doneList 
            => MyDoneList 컴포넌트 분리 후 메모이제이션
    🎉🎉🎉🎉🎉 지금껏 가장 극적인 조치 효과: 🎉🎉🎉🎉🎉
    버튼을 눌러 완료된 매치를 보는 동작 한정
    7.0ms => 0.1ms
 ### 🚫 조치 5
    조치 내용: MatchCard 메모이제이션
    조치 효과: 효과 없음 why? 전체 렌더링 될때 이외에 재랜더링 될 곳이 없음.
 ### ✅ 조치 6 🎉
    상황:
      현재 MyPage로 이동하면 4번의 렌더링이 일어남.
      1. 라우팅에 따른 전체 렌더링 (이때 myMatchList는 기본값)
      2. useEffect의 함수에 따라
        myMatchList를 받아오는 통신이 일어나서 받아오면서 리렌더링
      3. useEffect의 함수에 따라
        myMatchList를 정렬해서 sortedList 셋팅에 따른 컴포넌트 전체 리렌더링
      4. 변경된 sortedList 리렌더링

    조치 내용: MyMatchList를 toolkit에서 정렬해서 받아오기.
    🎉🎉🎉🎉🎉 지금껏 가장 극적인 조치 효과 2: 🎉🎉🎉🎉🎉
      4번의 렌더링 => 2번의 렌더링
      3.6ms => 0ms

 ### 📄 최종: 5.5ms => 2.9ms (평균)
 ### 📄 특정 인터렉션: 7.0ms => 0.1ms, 3.6ms => 0ms
            


# 리펙토링
## ✅  리펙토링 준비
조치 내용:  

import 순서 통일  
주석 추가  
컴포넌트 내의 전역변수 선언 이후 기능에 따른 변수, 함수 선언  

=>

코드 가독성 향상  

## ✅  조치 1
dialouge에서 반복적으로 쓰이는 style 관련 코드 분리

조치 결과: 

관심사의 분리  
가독성 향상  
중복되는 코드 600줄 제거  
