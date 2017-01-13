strong 강조
b  bold

em 기울임 강조구문
i  이탤릭 기울임

del     del글자-가운데 줄쳐진 글자

ins   ins글자 -밑줄 쳐진 글자

sup 위첨자 (추가적인 내용적을 때)
sub아래첨자

u  자신이 줄을 치는것같은 언더라인이 있는글자

q "q글자" 

mark   mark글자- 형광펜으로 하이라이트 된 글자


abbr  약어 
        <abbr title="Hello World">HW</abbr>
         브라우저에서 마우스엔터시 타이틀설명이 나옴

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

