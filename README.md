# html
how to using html and css badic 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=devi-width, initial-scale=1.0">
    <title>student</title>
    <style>
        *{
            padding:0;
            margin:0;
            box-sizing: border-box;
        }
        body{
            background-color: white;
            font-size: 1.8rem;
            font-family: Arial, Helvetica, sans-serif;
            color: #a18282;
            text-align: center;
        }
        .items{
            min-height: 100px;
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            align-items: center;
        }
        *{
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 30px;
            padding: 20px;
        }
        .box1{
            width:120px;
            height: 120px;
            border-radius: 50%;
            background-color: darkred;
        }
        .box2{
            width:120px;
            height: 120px;
            border-radius: 25%;
            background-color: darkred;
        }
        .box3{
            width:120px;
            height: 120px;
            background-color: darkred;
        }
        h1{
            padding-bottom: 20px;
            
        }
    </style>
</head>
<body>
    <div class="items">
        <div class="box1"></div>
        <div class="box2"></div>
        <div class="box3"></div>
    </div>
    
      <div class="text" >this is the first task of a<br> students to Complete</div>
</body>
</html>
