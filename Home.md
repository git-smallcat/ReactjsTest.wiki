Welcome to the ReactjsTest wiki!

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>

    <style>
        html,
        body{
            padding: 0;
            margin: 0;
        }
        .layout_sidebar{
            position: absolute;
            width: 200px;
            min-height: 100%;
            background-color: red;
            z-index: 1;

        }
        .layout_content{
            position: absolute;
            left: 200px;
            right: 0;
            background-color: green;
            height: 100%;
            z-index: 0;
        }
        .layout_header{
            position: absolute;
            width: 100%;
            height: 20px;
            z-index: 12;
            background-color: blue;
        }
        .layout_center{
            position: absolute;
            top:20px;
            bottom:20px;
            left:0;
            right: 0;
            z-index: 10;
        }
        .layout_footer{
            position: absolute;
            bottom:0;
            width: 100%;
            height: 20px;
            background-color: grey;
            z-index: 11;
        }
        .content{
            height: 100%;
            background-color: yellow;
        }
    </style>
</head>
<body>
    <div class="layout_header">1111</div>
    <div class="layout_center">
        <div class="layout_sidebar">

        </div>
        <div class="layout_content">
            <div class="content">aaaaaa</div>
        </div>
    </div>
    <div class="layout_footer">bbbb</div>
</body>
</html>