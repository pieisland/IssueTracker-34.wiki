javascript에서 promise then, async/await는 골치아픈 것 중 하나였다.   
공부하면서 조금 알게됐다고 생각했더만 async await와 then을 섞어쓰는 이상한 일을 하게되는데..

## async await와 try catch
async await를 사용하면 이렇게 깔끔하게 쓸 수 있다.
```
const getLabels = async () => {
  const options = {
    method: 'get',
    url: '/label',
    headers: { accept: 'application/json' },
  };

  try {
    const { data } = await axios(options);
    return data;
  } catch (err) {
    Swal.fire({
      icon: 'error',
      title: 'Labels load failed..',
      text: 'Something went wrong!',
    });
    return [];
  }

```

## promise then과 async await 혼종
초반에 이렇게 썼었더랬다.. return 해서 값 가져와야 되니까 await를 또 써야되는 줄 알았다.   
같은 팀원분께서 리뷰 해주신 덕분에 그제서야 이상한 거라는 걸 깨달았다...   
await 쓴 거 지웠는데 문제 없이 되는 것 보고 1차로 놀랐다.. 써야 되는 거 아니었어?   
return을 안에서 하니까 밖에서 받아올 때 꼭 써야 되는 줄 알았는데.. 아니었던 것일까.

```

const getLabels = async () => {
  const options = {
    method: 'get',
    url: '/label',
    headers: { accept: 'application/json' },
  };

  const db_data = axios(options)
    .then((res) => {
      return res.data;
    })
    .then((data) => {
      return data;
    })
    .catch((err) => res.status(500).json({ message: err.message }));

  return db_data;
```

앞으로 async await를 쓰면서 try catch로 잡아주는 형태로 작성해보자.
