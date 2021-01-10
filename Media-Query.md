`
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="style.css" type="text/css">
</head>
<body>
    <!-- <div id="home">
        <h1 class="title">Hello World</h1>
        <h1 class="title2">Mohamed is Not Good at Js</h1>
        <h1 id="title3">Kareem is Not Good at Js</h1>
        <button class="btn">
            Submit Btn
        </button>
      
    </div> -->
    <div class="home">
        <div class="box_container">
            <div class="box">
                <h1>Title About Lorem</h1>
                <p>Lorem ipsum dolor sit, amet consectetur adipisicing elit. Quo nesciunt perferendis id facilis natus deleniti architecto adipisci mollitia distinctio. Quod assumenda, voluptatem ratione unde atque culpa commodi officiis nulla? Optio!</p>
            </div>
            <div class="box">
                    <h1>Title About Lorem</h1>
                <p>Lorem ipsum dolor sit, amet consectetur adipisicing elit. Quo nesciunt perferendis id facilis natus deleniti architecto adipisci mollitia distinctio. Quod assumenda, voluptatem ratione unde atque culpa commodi officiis nulla? Optio!</p>
            </div>
            <div class="box">
                <h1>Title About Lorem</h1>
                <p>Lorem ipsum dolor sit, amet consectetur adipisicing elit. Quo nesciunt perferendis id facilis natus deleniti architecto adipisci mollitia distinctio. Quod assumenda, voluptatem ratione unde atque culpa commodi officiis nulla? Optio!</p>
            </div>

        </div>
        <div class="image_container">
            <img class="my_image" src='https://foundartacademy.org/x/cdn/?https://storage.googleapis.com/production-websitebuilder-v1-0-1/551/126551/RT2iAhcb/b8623048aa8b42a78523c55aceb6a1ec'  />

        </div>
        <div  class="box2">
           
                <img class="second_image" src='https://avatars3.githubusercontent.com/u/58720977?s=460&u=deb02e51bc946d3283da644108ee5d29eb0b850c&v=4' />
            <div class="text_container">
                <h1>My Name is Mohamed I am Good Developer</h1>
                <p>Lorem ipsum dolor sit amet consectetur adipisicing elit. Ipsam delectus consequatur quae amet sequi eveniet veritatis pariatur consequuntur quo nihil voluptates ea, dolore facilis et minima suscipit architecto repudiandae expedita.</p>

            </div>
            
        </div>
    </div>


    <footer class='footer'> 
        <div class="footer_main footer_left">
            <h2>Home</h2>
            <h2>Service</h2>
            <h2>About US</h2>
        </div>
        <div class="footer_main footer_middle">
            <h1> Logo </h1>
            <div class="footer_icons">
                <p>FB</p>
                <p>INS</p>
                <p>Wha</p>
                <p>Em</p>
            </div>
        </div>
        <div class="footer_main footer_right">
            <h2>Contact US</h2>
            <p>Hello@hello.com</p>
            <p>Hello@hello.com</p>
        </div>
    </footer>

    <script src='index.js'></script>
    
</body>
</html>
`

`
.title{
    color: green;
}
.title2{
    display :none;
}
.btn-2{
    color: white;
    background: black;
    border: 1px solid white;
    padding: 8px;
    border-radius: 10px;
}
.text2{
    color: pink;
    display: block;
}

*{
    margin: 0px;
    padding: 0px;
}



.box_container, .image_container{
    display: flex;
    align-items: center;
    justify-content: center;

}
p, h1{
    text-align: center;
}
.box{
    margin: 35px;
    padding: 40px;
    border-radius: 25px;
    background-color: #eaeaea;
    border: 5px solid #eaea ;
    text-align: center;
    height: auto;
    width: 550px;
}
.box h1{
    text-align: center;
    margin-top: 20px;
    margin-bottom: 40px;
}
h1{
    margin-bottom: 50px;
}
.box p{ width: 400;}

.image_container{ margin-top: 5rem;}

.my_image{
    width:1200px;
    height:50vh ;
    object-fit: cover;

}
.box2{
    margin: 100px 0px;
    display: flex;
    align-items: center;
    justify-content: space-evenly;
}

.second_image{
    width:500px;
    height: fit-content;
    object-fit: cover;

}
.box2 p{
    width: 600px;
}

.footer{
    color: #ffffff;
    height: 13rem;
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: space-evenly;
    margin-top: 10rem;
    background-color: #000;
    bottom: 0;

}

.footer_main h2 {margin: 20px 0px;}
.footer_main p{ margin: 10px 0px;}
.footer_icons{
    display: flex;
    align-items: center;
    justify-content: center;
}
.footer_icons p{ margin: 0 10px;}


@media(max-width: 1000px){

    .box_container{flex-direction: column;}

    .box{ margin:40px 0px;}

    .my_image{width:750px;}

    .box2{flex-direction: column-reverse;}

    .box2 p{ margin-bottom: 30px;}
}

@media(max-width: 770px){
    .footer_left, .footer_right{ display: none;}
    .my_image{ width:600px;}
}

@media(max-width: 650px){
    .box{ 
        width: 380px;
        padding: 40px 10px;
        border: 2px solid #eaea ;
    }

    .my_image, .box2 p{ width:390px;}
    .box2 { justify-content: center;}
    
    .text_container{
        display: flex;
        align-items: center;
        justify-content: center;
        flex-direction: column;
    }
    .second_image{ width: 350px;}

}
@media(max-width: 380px){
    .box, .my_image,  .second_image, .box2 p  {  width: 310px;}
    .footer_icons{display: none;}
}

/* // Refactoring */
`