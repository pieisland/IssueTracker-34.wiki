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