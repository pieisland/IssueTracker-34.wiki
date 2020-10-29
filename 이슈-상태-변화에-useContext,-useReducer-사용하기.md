## IssueDetailPage
- IssueContext를 만들었다.
- useReducer로 상태, reducer 설정을 했다.
- issueContext.Provider로 IssueTitle과IssueStatusChangeButton을 감싸고 value로 issueInfo와 dispatch를 넘겼다.
- reducer에서 action.type이 'toggle_status' 일 때 상태가 반대로 바뀌도록 했다.

## IssueTitle
- useContext로 issueInfo를 가져왔다.
- issueInfo의 status 값에 따라 open인지 closed인지가 나타나도록 했다.

## IssueStatusChangeButton
- useContext로 issueInfo와 dispatch를 가져왔다.
- issueInfo의 status 값에 따라 다른 버튼이 나타나도록 했다.
  - status가 true 일 때, Closed issue
  - status가 false 일 때, Reopen issue
- 두 버튼을 누르면 changeStatus 함수가 실행되어 dispatch로 {type:'toggle_status', payload:{status:issueInfo.status}} 를 넘겨준다.

그래서..   
IssueStatusChangeButton 에서 버튼을 눌러서 상태가 toggle이 되면 reducer 함수로 인해 상태가 바뀌어서 IssueTitle과 IssueStatusChangeButton가 다시 render 되는 것이다!

코드는 다음과 같다(너무 길어져서 style은 제외했다).

## IssueDetailPage
```
import React, {useReducer} from 'react';
import { useParams } from 'react-router-dom';
import IssueTitle from "../components/IssueTitle";
import IssueStatusChangeButton from "../components/IssueStatusChangeButton";
import { useContext } from 'react';

export const IssueContext = React.createContext();

function reducer(state, action) {
  switch(action.type) {
    case 'toggle_status':
      //닫힌 이슈는 다시 열어주고
        if(state.status==false){
          console.log('false to true');
          return {status:true};
        }
        //열린 이슈는 닫아준다.
        else {
          console.log('true to false');
          return {status:false};
        }
    default:
       return state;
  }  
}

const IssueDetailPage = () => {
  const { id } = useParams();
  const [issueInfo, dispatch] = useReducer(reducer, {status:true});

  return (<>
    <div>Issue detail Page</div>
    <IssueContext.Provider value={{issueInfo, dispatch}}>
      <IssueTitle />
      <IssueStatusChangeButton />
    </IssueContext.Provider>
  </>);
};

export default IssueDetailPage;

```

## IssueTitle
```
import React, {useState, useRef, useContext} from 'react';
import styled from "styled-components";
import OpenedSvg from "../svgs/OpenedSvg";
import ClosedSvg from "../svgs/ClosedSvg";
import {IssueContext} from "../pages/IssueDetailPage";

const IssueTitle = () => {
    //Todo: id에 맞는 title을 받아와서 useState에 기본값으로 저장한다.
    //변경된 title 값을 db에 저장한다.
    //이슈 번호, 이슈 상태, 생성자, 생성일, comment 정보 등을 가져와야 한다.

    const [title, setTitle] = useState("my title");
    const [isEditMode, editTitle] = useState(false);
    const {issueInfo} = useContext(IssueContext);

    const inputRef = useRef(false);

    const isOpened = true;
    const issueNumber = 1;
    const creator = "temp";
    const passedDate = "2";
    const commentCount = "3";

    const editTitle_ =()=>{
        editTitle(true);
    }

    const saveTitle = ()=>{
        const newTitle = inputRef.current.value;
        if(newTitle==""){
            console.log("빈 제목은 save 불가.");
            return;
        }

        console.log(inputRef.current.value, '를 저장했어요.');
        setTitle(inputRef.current.value);
        editTitle(false);
    }

    const cancelEdit = ()=>{
        console.log('취소합니다.');
        editTitle(false);
    }

    return (
        <div>
          {!isEditMode ? (
            <TitleWrap>
                <Title><Span>{title}</Span><IssueNumber>#{issueNumber}</IssueNumber></Title>
                <EditButton onClick={editTitle_}>Edit</EditButton>
            </TitleWrap>
          ) : (
            <TitleWrap>
                <TitleInput type="text" ref={inputRef} defaultValue={title}/>
                <SaveButton onClick={saveTitle}>Save</SaveButton>
                <CancelButton onClick={cancelEdit}>Cancel</CancelButton>
            </TitleWrap>
          )}
          
          <IssueInfo>          
                {issueInfo.status===true? (
                <IssueStateWrap backgroundColor={"#28a745"}>
                    <OpenedSvg marginRight={"4px"}/> <div>Open</div>
                </IssueStateWrap>
            ):(
                <IssueStateWrap backgroundColor={"#d73a49"}> <ClosedSvg marginRight={"4px"}/><div>Close</div>
                </IssueStateWrap> 
            )}
            <div>{creator} opened this issue {passedDate} days ago · {commentCount} comments</div>
          </IssueInfo>

        </div>
    );
}

export default IssueTitle
```

## IssueStatusChangeButton
```
import React, {useContext} from 'react';
import styled from "styled-components";
import ClosedSvg from "../svgs/ClosedSvg";
import {IssueContext} from "../pages/IssueDetailPage";

const IssueStatusChangeButton = () => {
    const {issueInfo, dispatch} = useContext(IssueContext);
    const changeStatus = ()=>{
        dispatch({type:'toggle_status', payload:{status:issueInfo.status}})
    }

    return (
        <>
        {issueInfo.status===true?(
          <Button onClick={changeStatus} width={"127px"}>
              <InnerButton>
                <ClosedSvg color={'#cb2431'} marginRight={"4px"}/>
                <div>Close issue</div>
              </InnerButton>
         </Button>
        ):(
         <Button onClick={changeStatus} width={"117px"}>
              <InnerButton>
                <div>Reopen issue</div>
              </InnerButton>
         </Button>)}
        </>
    );
}

export default IssueStatusChangeButton
```
