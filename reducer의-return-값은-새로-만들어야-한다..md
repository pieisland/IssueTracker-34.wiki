useReducer를 쓰면서 reducer 함수를 쓸 때 state 변경이 잘 안되는 문제가 있었다.    
원인은 return 하는 값을 새로 만들어주지 않은 데 있었다.

```
function reducer(issue, action) {
  switch (action.type) {
  case 'toggle_status':
    if (issue.status_open_closed == 0) {
      console.log('false to true');
      //issue.status_open_closed = 1;
      //return issue;
      return { ...issue, status_open_closed: 1 };
    }
    console.log('true to false');
    // issue.status_open_closed = 0;
    // return issue;
    return { ...issue, status_open_closed: 0 };
  case 'set_issue':
    return action.payload;
  default:
    return issue;
  }
}

```

주석 친 부분이 잘 동작이 안 됐을 때 했던 일이다.   
issue의 값을 직접 바꾸고 그걸 return 한다고 해서 상태 변경이 이뤄지지 않는다.   
그래서 아래에 쓴 것처럼 해줘야 한다.

status_open_closed를 제외하고는 값이 동일하기 때문에 ... 으로 원래 상태를 넣어줄 수 있고,    
바뀌는 값에 대해 다시 적어주면 중복이 되지 않고 뒤에 적어준 값으로 바뀌는 것 같다.

set_issue는 action.payload에 적은 내용이 원래 issue 값이 아닌 새로운 값이기 때문에 문제없이 동작된 것 같다.

그러니 새로운 값을 만들어서 return을 해야한다는 것을 주의하자!   
그리고 이제야 알게된 거지만.. 저번에 쓴 거는 되게 이상하게 쓰고 있던 거였다....   
payload에 상태 값을 넘겨 줄 필요가 없는데 넘겨주고 있었더라. 어차피 context에서 그 상태를 관리하고 있는데 말이다.


## detailPage에서 모든 issue 값을 가지고 있을 필요가 있는가 하는 문제
지금은 detailPage라는 이름 때문에 getIssue api를 이용해서 모든 issue를 가져온 후에 거기서 내 id에 맞는 issue만 저장을 해서 context로 보내는 걸로 만들어뒀다.   
근데 솔직히 좀.. 이상한 것 같다.

detailPage이니까 하나만 가지고 있는 게 맞는 것 같으면서도 ...    
모든 값을 안 가지고 있을 거면 context를 사용하는게 의미가 있는가 싶으면서도...   
그러면 모든 issue 값을 다 가지고 있는 걸로 바꾼다 할 때 어디에 context를 정의해야 하는가에 대한 것도 ....

의문 투성이다. 뭘 원하는걸까.