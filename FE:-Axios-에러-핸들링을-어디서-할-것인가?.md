# Axios 에러 핸들링을 어디서 할 것인가?

## 프로젝트 상황
redux toolkit의 createAsyncThunk 메소드에서 Axios를 이용해 통신을 시도한다.

### axios 코드 예시
`
export const postWithCookie = async(url, payload, access) => {
  try{
    const res = await axios({
      method: 'POST',
      url: `${BASE_URL}${url}`,
      headers:{
        "Content-Type": "application/json",
        "Authorization": `Bearer ${access}`,
      },
      data: payload
    })
    if(res.status === 200){
      return res.data;
    }
  }catch(e){
    if(e.response){
      return e.response.data;
    } else if(e.request){
      return e.request;
    } else{
      console.error('Error', e.message);
    }
  }
};
`

### 코드 설명
통신 요청을 try, catch 문 안에서 사용하였고,
다양한 에러상황에 대비
상태코드가 200번대가 아닌 에러 응답을 받을 경우 -  e.response,
통신 자체에 문제가 생길 경우 - e.request
이외에 예상하지 못하는 에러의 경우 - console.error


## 에러 핸들링 중 맞이한 문제
### 문제 1. 백엔드 응답에서 http status code 미사용

백엔드에서 오는 응답의 status code가 
성공, 실패의 여부와 관계없이 200으로 들어왔다.

받아오는 데이터를 대상으로
조건문을 나눠서 에러 핸들링을 할 수 있지만,
RESTful하지 않다고 판단, 
FE에서 에러핸들링의 기준은 response data의 모습이 아니라 상태코드임을 말하면서
백엔드 팀에 상태에 따라 status code를 보내줄 것을 요청했다.


### 문제 2. http status code 사용, 받아오는 data의 경우 


