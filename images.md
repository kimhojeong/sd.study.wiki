target="_blank" 다른 페이지에서 열림

../ 한폴더 위로 올라가서 찾을때(현재위치 확인)

<img src="../images/koala.jpg" alt="나무에 매달려있는 코알라(대체텍스트-사진설명)" />
1.alt필수- 장애인들을 위한 사진설명

2.image 사진 width 값만 넣어도 자동으로 높이값 지정


```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>images</title>
</head>
<body>
  <img src="../images/koala.jpg" alt=""  usemap="#linkarea"/>
  <map  name="linkarea">
    <area shape="rect" coords="0,100,100,0" href="#" alt="">
    <area shape="rect" coords="0,100,100,0" href="#" alt="">
    <area shape="rect" coords="" href="#" alt="">
  </map>
</body>
</html>
```