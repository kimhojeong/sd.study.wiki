**scope**-청각장애인들을 위한 태그 (table 을 읽어줄때 th부분을 읽어준뒤 td내용을 읽어줌)
```<th scope="col">월</th>

<th scope="row">월</th>```

th ,가있는곳에만 사용하기


```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>Document</title>
</head>
<body>
<!-- table>caption+(colgroup>col[width=""]*4)+(thead>tr>th{text}*4)+(tbody>tr*5>td{text}*4) -->
<!-- 표 -->
<table border="1" width="100%" summary="3강의실 스마트웹엡 반입니다.">
  <!-- 표제목 -->
  <caption>시간표</caption>

  <!-- 표셀크기조절-->
  <colgroup>
    <col width="100"/>
    <col width="200"/>
    <col />
    <col />
    <col />
  </colgroup>


  <!-- 합계가있는경우 -->
  <tfoot>
    <br />
  <tr>
      <td>foot</td>
      <td>foot</td>
      <td>foot</td>
      <td>foot</td>
      <td>foot</td>
  </tr>
  </tfoot>
  <!-- 테이블 머릿말 -->
  <thead>
    <tr>
        <!-- td{title$}*4 -->
        <th>월</th>
        <th>화</th>
        <th>수</th>
        <th>목</th>
        <th>금</th>
    </tr>
  </thead>

  <!-- 테이블 infomation -->
  <tbody>
    <tr>
        <td colspan="5">title1</td>

    </tr>
    <tr>
        <td rowspan="2">title1</td>
        <td>title2</td>
        <td>title3</td>
        <td>title4</td>
        <td>title4</td>
    </tr>
    <tr>
        
        <td>title2</td>
        <td>title3</td>
        <td>title4</td>
        <td>title4</td>
    </tr>
    </tbody>

</table>
</body>
</html>
```

