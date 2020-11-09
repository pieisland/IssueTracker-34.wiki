react에서 데이터베이스에 있는 값을 가져오는 게 원래 이렇게 어려운 것인가...

계속 헤매다가 이제서야 데이터베이스에서 값을 가져왔다.   
그냥 일반적으로 사용했었던 async await를 쓰려고 했었는데   
component이기 때문에 async를 붙일 수가 없다는 점..   
그래서 axios를 쓰는 함수를 바로 불러와서 쓸 수가 없었다.

이래저래 찾아본 결과, useEffect라는 걸 쓰더라.   
프로젝트 하면서 쓸 일이 있기는 할까? 싶어서 강의에서 봤을 때 대강 넘어갔었는데 다시 공부해야 할 필요성을 느꼈더랬다.

아무튼 데이터를 가져온 방법부터 일단 정리를 해두겠다.

이 함수는 axios를 사용해서 데이터베이스에 있는 label 값을 가져오는 함수이다.
```
const getLabels = async () => {
  //const result = await axios.get('/label');
  //return result;
  const options = {
    method: 'get',
    url: '/label',
    headers: { accept: 'application/json' },
  };

  const db_data = await axios(options)
    .then((res) => {
      return res.data;
    })
    .then((data) => {
      return data;
    })
    .catch((err) => res.status(500).json({ message: err.message }));

  return db_data;
};
```

component 내에서 이 함수를 호출하고 labels 값을 변경시키는 데 useEffect를 사용했다.

```
const LabelFilterButton = () => {
  const [isOpen, setIsOpen] = useState(false);
  const parsed = queryString.parse(window.location.search);
  const checkedLabel = parsed.label !== null ? Number(parsed.label) : null;

  // 나중에 context api를 사용한다면 또 달라지기는 할 것이다.
  const [labels, setLabels] = useState([]);

  useEffect(async () => {
    const data_ = await getLabels();
    setLabels(data_);
  }, []);

  ...
}
```

useEffect는 상태의 변화를 감지한다.   
첫 번째 인자로 값이 변경되었을 때 실행할 함수, 두 번째 인자로 상태 변경을 감지하기 원하는 상태 값을 받는다.   
(원래 첫번째 인자에 바로 async를 붙일 수는 없었던 것 같은데, 개정읻 됐는지 바로 async를 붙여도 에러는 안 난다.)
두 번째 인자가 빈 배열이면 최초에 한 번만 실행된다.

그래서 지금 labels 상태 값을 얻기 위해 한 번 실행이 되어서 labels에 setState로 데이터베이스에서 가져온 값들이 들어가게 된다.


여기서 의문은....
딱히 상태라고 할 건 아닌 데이터 값을 데이터베이스에서 가져오려고 할 때는 어떻게 해야하냐는 거다.  
그냥 변수로 쓰려고 하는 건데 상태로 할 필요도 없고 데이터베이스에서 한 번만 가져와주면 될 것 같은 데이터는 어떻게 해야 가져올 수 있을까?

async await가 내가 원하는 대로 되지도 않는 것 같은데, 자유롭게 axios도 쓸 수 없는데..

딱히 해답을 찾은 것 같지는 않은 찜찜한 상태이다.


참고 사이트
- https://medium.com/javascript-in-plain-english/what-is-axios-and-how-to-use-it-with-react-1470d19e1b83
- https://medium.com/@olaf.go/useeffect-%EC%A1%B0%EB%A6%AC%EB%B2%95-8c36952d4609
- https://medium.com/hivelab-dev/react-js-tutorial-exam-step3-bfec609f5652