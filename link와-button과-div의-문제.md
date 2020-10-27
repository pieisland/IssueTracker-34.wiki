## Link 밑줄을 없애기
- styled(Link)로 새롭게 스타일을 설정해준다.
- <MyLink />로 사용하면 된다.

해결했던 방법
```
import { Link } from 'react-router-dom';
import styled from "styled-components";

const MyLink = styled(Link) `
    text-decoration:none;
` 
```

## div를 맨 처음으로 잡으면 Link의 범위가 이상해지는 문제
- button으로 먼저 감싸는 것으로 해결했다.
- div에 어떤 속성을 주어도, 아무것도 없는 태그로 해도 화면의 너비 만큼으로 선택할 수 있게 된다.
- display 속성 때문에 잘못되는 것으로 보인다.

해결했던 방법
```
return (
<MyLink to="/milestone/list">
    <MyButton>
       <WrapDiv>
           <div>milestone</div>
           <StyledDiv>3</StyledDiv>
       </WrapDiv>
    </MyButton>
</MyLink>
)
```

여기서 `WrapDiv`는 display:flex 속성을 가지고 있다.    
button으로 먼저 감싸면 안에 div는 display 속성을 주어도 문제없이 잘 정렬이 된다.

전체 코드는 다음과 같다.

```
import React from 'react';
import { Link } from 'react-router-dom';
import styled from "styled-components";

const MyLink = styled(Link) `
    text-decoration:none;
` 

const MyButton = styled.button  `
    background-color:white;
    width:100px;
    height:30px;
    border:1px solid black;
`

const WrapDiv = styled.div `
    display:flex;
    justify-content:space-evenly;
    align-items:center;
`

const StyledDiv = styled.div `
    background-color:grey;
    color:white;
    border-radius:30px;
    width:15px;
    height:15px;
    margin:3px;
`

const MilestoneButton = () => {
    let count = 3;
    return (
        <MyLink to="/milestone/list">
            <MyButton>
                <WrapDiv>
                     <div>milestone</div>
                     <StyledDiv>3</StyledDiv>
                </WrapDiv>
            </MyButton>
        </MyLink>
    );

}
export default MilestoneButton;
```