잘 모르고 썼던 부분을 되짚고 간다.

webpack dev server로 프론트를 개발했고 그걸로 dist에 index.html 파일이 생성이 됐다.   
이 파일을 이제 backend 서버를 돌렸을 때 나오게 하고 싶은데 어떻게 해야되는지.. 를 모르겠더라.

## 1. backend의 app.js 파일에서 static에 대한 설정을 해줘야 한다.

```
const path = require('path');
app.use(express.static(path.join(__dirname, '../../front/dist')));
```
path를 사용해서 front 경로에 만든 index.html 파일이 로드되도록 해준다.

## 2. route에서 render 해준다.
그리고 route에서 / 경로에서 index.html 파일을 render할 거라고 이렇게 명시를 해줘도 되고   
index.html 파일은 기본으로 보여주기 때문에 적지 않아도 나오긴 한다.   
아마도 index.html 말고 다른 파일을 보여주고 싶다면 다른 이름으로 반드시 명시를 해주어야 할 것이다.
```
router.get('/', (req, res) => {
  res.render('index.html');
});
```

나는 지금 두 개의 서버를 돌리고 있지는 않고 backend 서버로만 돌리고 있고 프론트는 webpack watch를 쓰고 있는 중이다.

front에서 
`npx webpack --watch`
back에서
`nodemon ./src/app.js`
로 돌리고 있는 중..

다른 팀원분들은 어떻게 하고있는지 모르겠다. 나는 항상 이렇게 해와서..