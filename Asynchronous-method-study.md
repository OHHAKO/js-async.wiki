
# Promise
Promise is a JavaScript object for asynchronous operation. 

#### Overview
- Promise는 `callback Hell`을 해결하는 비동기 메서드이다.
- Promise는 **chaining**해서 여러가지 행위를 묶어 처리할 수 있다. (then, catch, finally)
- then은 value 혹은 Promise를 반환할 수 있다. 
- new Promise 객체를 만들때 `executor`를 작성하고 저장하면 곧바로 자동 실행되므로 network통신하는 코드를 작성할 경우 불필요한 부하가 발생할 수 있다.

#### When write the Promise, there are two points. 
1. state(pending -> fulfilled or rejected) 
2. Producer and Consumer


#### Producer
```javascript
const promise = new Promise((resolve, reject) => {
    console.log("doing something...");
    setTimeout(() => {
       resolve("hako");
    }, 2000);
});
```

<br/>

#### Consumer
- consumer는 반드시 `catch`로 error handling을 해주어야 한다. 
- then이 여러개 있을때
    - chaining 가장 아래에 `catch`를 쓰면 공용으로 쓰인다.
    - 특정 then의 바로 뒤에 `catch`를 쓰는 경우 그 then에서 에러가 발생해도 catch에서 return한 결과로 동작된다.

```javascript
promise
    .then(value => {
        console.log(value);
    })
    .catch(error => {
        console.log(error);
    })
    .finally(() => console.log("unconditionally print"))
```


# Async/await
Promise위에 조금 더 간편한 API를 제공하는 syntactic sugar.

장점
- Promise를 깔끔하게 짤 수 있다. (각자 장점이 다른 것 같다)
- 동기식 흐름처럼 보이게 할 수 있다.


