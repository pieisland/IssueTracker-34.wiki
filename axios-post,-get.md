```

const createComment = async (userId, issueId, commentText) => {
  const API_URL = process.env.API_URL;

  const options = {
    method: 'post',
    url: API_URL + '/comment',
    headers: { accept: 'application/json' },
    data: {
      userId: userId,
      issueId: issueId,
      comment: commentText,
      date: Date.now(),
    },
  };

  try {
    const { data } = await axios(options);
    // 개발용. 데이터베이스에 잘 들어가면 나옴.
    console.log(data, '입력 완료');
    return data;
  } catch (err) {
    Swal.fire({
      icon: 'error',
      title: 'Comment created failed..',
      text: 'Something went wrong!',
    });
    return [];
  }
};
```

나는 이 방법을 썼었고 더 쉽게 쓰는 방법이 있는데

```
async createComment(userId, issueId, commentText) {
    try {
      await axios.post(API_URL + '/comment', {
        userId: userId,
        issueId: issueId,
        comment: commentText,
        date: Date.now(),
      });
    } catch (err) {
      Swal.fire({
        icon: 'error',
        title: 'Comment create failed..',
        text: 'Something went wrong!',
      });
      return [];
    }
  },
```
axio.post로 바로 쓸 수 있었다.


get도 마찬가지다. 나는 주로 이렇게 썼었는데, 
```
const getIssues = async () => {
  const API_URL = process.env.API_URL;

  const options = {
    method: 'get',
    url: API_URL + '/issue',
    headers: { accept: 'application/json' },
  };

  try {
    const { data } = await axios(options);
    return data;
  } catch (err) {
    Swal.fire({
      icon: 'error',
      title: 'Issues load failed..',
      text: 'Something went wrong!',
    });
    return [];
  }
};
```

간단히 쓸 수 있다.
```
async getIssues() {
    const { data } = await axios.get(API_URL + '/issue');
    return data;
  },
```

참고로 get일 때 param을 보내야 할 때는 이렇게 쓰면 된다.
```
async getComments(issueId) {
    try {
      const { data } = await axios.get(API_URL + '/comment', {
        params: { issueId: issueId },
      });
      return data;
    } catch (err) {
      Swal.fire({
        icon: 'error',
        title: 'Comment get failed..',
        text: 'Something went wrong!',
      });
      return [];
    }
  },
```

req.query로 받아올 수 있다.
```
async getComments(req, res) {
    try {
      const { issueId } = req.query;

      if (!issueId) {
        const result = await commentService.getAllComments();
        return res.status(200).json(result);
      }

      const result = await commentService.getComments({ issueId });
      return res.status(200).json(result);
    } catch (err) {
      if (err.message) {
        return res.status(400).send();
      }
      return res.status(500).send();
    }
  },
```
