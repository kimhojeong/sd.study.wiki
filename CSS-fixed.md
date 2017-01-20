```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title></title>
      <style>
        html,body,div{height:100%}
        div{
            background-attachment: fixed;
            -webkit-background-size: cover;
            background-size: cover;
            background-position: center;
        }
        .a{background-image: url(../images/Koala.jpg);}
        .b{background-image: url(../images/Desert.jpg);}
      </style>
</head>
  <body>

    <div class="a"></div>
    <div class="b"></div>
    <div class="a" style="background-attachment: local;"></div>
    <div class="a" style="background-image: url(../images/Jellyfish.jpg);"></div>
    <div class="b"></div>
    <div class="a"></div>
    <div class="b"></div>





  </body>
</html>
```