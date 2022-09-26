# ❓ Axios 에러 핸들링을 어디서 할 것인가 ❓

## 👀 프로젝트 상황
redux toolkit의 createAsyncThunk 메소드에서 Axios를 이용해 통신을 시도한다.

### 💻 axios 코드 예시

<axios 예시코드 이미지>


### 📄 코드 설명
통신 요청을 try, catch 문 안에서 사용하였고,  
다양한 에러상황에 대비하여 catch문을 작성했다.  
- 상태코드가 200번대가 아닌 에러 응답을 받을 경우 -  e.response,  
- 통신 자체에 문제가 생길 경우 - e.request  
- 이외에 예상하지 못하는 에러의 경우 - console.error  


## ⚠️ 에러 핸들링 중 맞이한 문제
### 🚫 문제 1. 백엔드 응답에서 status code 미사용

백엔드에서 오는 응답의 status code가  
성공, 실패의 여부와 관계없이 200으로 들어왔다.

#### ✅ 해결방안
받아오는 데이터를 대상으로  
조건문을 나눠서 에러 핸들링을 할 수 있지만,  
RESTful하지 않다고 판단,  
FE에서 에러핸들링의 기준은 response data의 모습이 아니라 status code임을 말하면서  
백엔드 팀에 상태에 따라 status code를 보내줄 것을 요청했다.  


### 🚫 문제 2. 받아오는 data에 string 형식의 에러 메세지 뿐

1번의 요청대로 백엔드에서 적절한 status code와 함께 응답을 보내주었다.  
그러나,  
catch 문에서 e.response에 잡힌 AxiosError 객체는 e.response.data의 형식으로 리턴되었기에,  
redux의 slice에서는 여전히 status code를 알 수 없고,  
string 형식으로 들어오는 에러메시지만 확인 가능했다.  

#### ✅ 해결방안
string 형식의 에러메시지에 따라 분기처리를 하다가  
여전히 status code에 따라 분기처리를 하고 있지 않다고 인지하고,  
response.data에 status code와 message 데이터 필드를 가진 object 형식으로 보내달라고  
백엔드 팀에 요청했다.

### 🚫 문제 3. redux의 순수함수 속성에 의해 status 코드에 따라 다른 Slice의 action dipatch 불가

2번의 요청대로 백엔드에서  
response.data에 status code와 message 데이터 필드를 가진 object 형식으로 보내주었다.  
status code에 따른 분기처리를 통해 에러핸들링이 가능했다.  
그러나,  
현재 서비스는 특정 status code에 따라 그에 맞는 다이얼로그, 모달을 유저에게 보여준다.  
다이얼로그, 모달은 redux를 이용해 routes 밖에서 렌더링 하기에,  
React.portal의 로직과 비슷한 형식 구현하고 있다.  
하지만 Slice 내부에서는 순수함수의 형식을 지켜야하기 때문에,  
다른 Slice에 존재하는 모달이나 다이얼로그를 보여주는 action을 dispatch 할 수 없는 문제를 마주했다.  

#### ✅ 해결방안
createSlice에서 정의하는 initialState에 error 속성을 추가했다.  
이로써,
react 앱에서 useSelector를 통해 initialState의 error 속성에 접근할 수 있고,  
이를 useEffect에 넣어서 error의 값이 변할 때,  
error 값의 여부에 따라 분기처리하여,  
다양한 모달, 다이얼로그를 보여주는 action을 dispatch가 가능하게 되었다.

<최종 이미지 -1 userSlice>  
<최종 이미지 -2 login component>  


### 🚫 문제 4. 어느 함수에서 발생한 error인지 구분 불가
하나의 Slice에 관심사가 같은 다양한 통신을 담당하는 함수가 존재한다.  
예를 들어, 본 프로젝트의 userSlice에는 signup, login, refresh 등의 함수가 있다.  
그러나 현재의 에러 핸들링으로는 initialState에 있는 error 속성의 에러가 어느 함수에서 발생한 에러인지 구분할 수 없다.  

#### ✅ 문제 해결
통신 완료 후 백엔드에서 받은 에러 객체를 error 속성에 그대로 넣지 않고,  
에러 객체에 action 이름을 값으로 가진 errorType 속성을 추가하여  
어떤 함수에서 발생한 명시한다.  
에러 핸들링 시,  
errorType을 통해 어떤 함수에서 발생한 에러인지 확인할 수 있고  
그에 따른 처리가 가능하다


