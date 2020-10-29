form의 input에 대해서 두 개의 component를 개발했다.

1. SearchInputBar
2. IssueTitle

서로 신경 쓸 부분이 따로 있었다

## SearchInputBar_enter submit
1번에서는 입력 버튼을 누르는 게 아닌 enter를 통해 입력이 되어야 했다.   
submit 버튼이 있는 것만 만들어보았기 때문에 혼란이 왔고 인터넷에서 방법을 찾아보기 시작했다.

### 1. 인터넷에서 찾은 방법_onKeyPress로 key 입력 감지하기
```
...
  return (
    <SearchBarDiv>
      <form onSubmit={handleSubmit}>
        <SearchSvg />
        <SearchInput
          type="text"
          ref={inputRef}
          defaultValue={initValue}
          placeholder="Search All Issues"
        ></SearchInput>
      </form>
    </SearchBarDiv>
  );
```


```
  const checkEnter = (e) => {
    if (window.event.keyCode == 13) {
      e.preventDefault();

      searchIssues();
    }
  };

  const searchIssues = () => {
    const content = inputRef.current.value;
    console.log(content);
  };

```

onKeyPress={checkEnter}를 넣어서 키를 누를 때마다 검사하는 방법이었다.   
그래서 key를 체크하는 `checkEnter` 함수 하나와 입력된 issues를 검색하는 `searchIssues` 함수를 만들었다.

그런데 이렇게 하지 않아도 되더라.

### 2. onSubmit으로 submit 감지하기
바로 **onSubmit**을 사용하면 되는 것이었다.   
enter를 자동으로 submit으로 인식을 해주는거였다.

onSubmit={searchIssues}로 수정했다.

## IssueTitle_이전 값 저장

### 1. defaultValue를 사용한 title 값 저장
```
<TitleWrap>
  <TitleInput type="text" ref={inputRef} defaultValue={title}/>
  <SaveButton onClick={saveTitle}>Save</SaveButton>
  <CancelButton onClick={cancelEdit}>Cancel</CancelButton>
</TitleWrap>
```

title은 state이다. defaultValue에 값을 넣어주고 saveTitle 함수를 통해 setTitle로 title 값이 바뀐다.    
cancelEdit을 누르면 setTitle이 호출되지 않았기 때문에 기존의 title 값을 가지고 있다.

### value와 onChange를 사용하기
input에 대한 몇 개의 강의를 봤었는데 input 값에 대해서 value에 state 값을 주고, onChange를 통해 setState 하면서 input 값이 수정이 될 수 있도록 했다.   
그래서..

```
const 2. changeInputData = () =>{
	const content = inputRef.current.value;
	setTitle(content);
}
```

```
<TitleWrap>
  <TitleInput type="text" ref={inputRef} value={title} onChange={}/>
  <SaveButton onClick={saveTitle}>Save</SaveButton>
  <CancelButton onClick={cancelEdit}>Cancel</CancelButton>
</TitleWrap>
```

이런식으로 바꿨더니 저장을 하기 전인 기존 값을 가질 수가 없다. input 값이 바뀔 때마다 setTitle로 value 값을 바꿔버리기 때문에...   
그래서 처음 방법으로 돌아갔다...