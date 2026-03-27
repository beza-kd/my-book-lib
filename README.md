<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My book library</title>
    <style>
        body {
            background-color: rgb(26, 170, 214);
        }

        header {
            text-align: center;
            font-size: large;
            color: rgb(17, 17, 17);
            background-color: aliceblue;
        }

        nav ul {
            list-style: none;
            align-items: center;
            display: flex;
            gap: 50px;
            background-color: aliceblue;
            height: 100px;
            margin-top: 0%;
            justify-content: center;
            font-size: 30px;
            padding: 20px;

        }

        .all {
            display: flex;
            flex-direction: column;
            gap: 30px;
            text-align: justify;
        }

        #home {
            position: relative;
            background-image: url('./book\ background.jpg');
            /* your image name */
            background-size: cover;
            background-position: center;
            background-repeat: no-repeat;

            height: 400px;
            color: white;

            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;

            padding: 20px;
        }


        #home::before {
            content: "";
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5);
        }


        #home h1,
        #home h3 {
            position: relative;
            z-index: 1;
        }





        #home h1 {
            font-size: 50px;
        }

        #home h3 {
            font-size: 30px;
            font-family: 'Courier New', Courier, monospace;
        }

        #book {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;

        }

        .card {

            border: 1px solid #ccc;
            border-radius: 10px;
            padding: 15px;
            background-color: white;
            text-align: center;
        }

        #book img {

            width: 90%;
            height: 300px;
            border-radius: 10px;
        }


        h5 {
            font-size: 25px;

        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            background-color: white;
        }

        th,
        td {
            border: 1px solid #ccc;
            padding: 10px;
            text-align: center;
        }

        th {
            background-color: #333;
            color: white;
        }

        tr:nth-child(even) {
            background-color: #f2f2f2;
        }


        #featuredbook {

            padding: 40px;
            background-color: burlywood;
        }

        .featured-container {
            display: flex;
            align-items: center;
            gap: 30px;
        }

        .featured-container img {
            width: 250px;
            border-radius: 10px;
        }



        .ooo {
            margin-left: 5px 0;
            flex: 1;
            top: 0%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        #featueredbook h3 {
            text-align: center;
            font-size: larger;
            margin-bottom: 10px;
            justify-content: center;
        }


        footer {
            background-color: #111;
            color: white;
            padding: 30px 20px;
        }

        .last {
            display: flex;
            justify-content: space-between;
            gap: 30px;
            flex-wrap: wrap;
        }

        .last div {
            flex: 1;
            min-width: 200px;
        }

        footer h3 {
            margin-bottom: 10px;
        }

        footer p {
            margin: 5px 0;
        }

        .copyright {
            text-align: center;
            margin-top: 20px;
            font-size: 14px;
        }
    </style>
</head>

<body>
    <header>
        <h1>MY BOOK LIBERARY</h1>

        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#book">Book</a></li>
                <li><a href="#catagorie">Catagorie</a></li>
                <li><a href="#featueredbook ">Featuered book</a> </li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
    <section class="all">
        <section>
            <div id="home">
                <h1>
                    <marquee>
                        <p>Welcome to this website🎉🎉</p>
                    </marquee>
                </h1>
                <br>

                <h3>In thiis website you will gonna explore about many thiller books.<br>Ihope you will enjoy it.🤓
                </h3>

            </div>




        </section>


        <section id="book">
            <div class="card">
                <h5>The silent patient</h5>
                <img src="./the silent patient.jpg" width="100%" height="160px">
                <p>The author:-Micheal</p>
                <p><b>short description:-</b>this book is about one patient who killed her husband and didn't talk
                    nearly
                    about 6 year.however one therapist made her to talk becouse he was the one that assist the
                    murder
                    .<br>
                    This book is soo unexpected and fast to read. the plot is amazing.I highly recommend you to read
                    it
                </p>
                <button>Read more</button>


            </div>
            <div class="card">
                <h5>Never lie</h5>
                <img src="./never lie.jpg" width="100%" height="160px">
                <p>The author:-mch frieda</p>
                <p><b>Short describtion:-</b>This book was insanly very good i mean it.it is about one house which
                    far
                    from
                    the main rod and it's little isolated.<br>
                    there was couples who want to buy that house and when they went there it was in winter season
                    and
                    they
                    can'tgo anywhere thir was trapped and that's when every single minute were scary like what is
                    happing
                    was implausible. <br>
                    this is highly recimmendable book</p>
                <button>Read more</button>
            </div>
            <div class="card">
                <h5>Ward D</h5>
                <img src="./ward d.jpg" width="100%" height="160px">
                <p>The author:-mch frieda</p>
                <P><b>Short describtion:-</b>This book will be my top 5 highly recommended book.this book is all
                    about
                    one night. it's the fastest book to read also the plot is so hard i mean it's little scary but
                    also
                    very
                    good to book lovers.
                    there is one med student who was out for assignment given by thier phycatrist teacher to spend
                    the
                    night there and report what happen but what was happing there was more than word.</P>
                <button>Read more</button>
            </div>
            <div class="card">
                <h5>The teacher</h5>
                <img src="./the teacher.jpg" width="100%" height="160px">
                <p><b>short describtion:-</b>this book is really nice book the twist was so unexpected.it was about
                    one
                    teacher and his student.<br>
                    It actually teach me not to trust anyone I mean noy easily tho. I barly recommend this one.</p>
                <button>Read more</button>
            </div>
            <div class="card">
                <h5>the intruder</h5>
                <img src="./the inturder.jpg">
                <p><b>short describtion:-</b>this book is one of the under rated book from by frieda.it has nice ending
                    it has bit horror test morethan thriller but its nice </p>
                <button>Read more</button>
            </div>
            <div class="card">
                <h5>The crash</h5>
                <img src="./verity.jpg">
                <p><b>short describtion:-</b>this book is really nice book.it has bit dark romance ofcourse it's collen
                    hover book😂.it was also family tramatize but it's so lovely.you definetly read it.</p>
                <button>Read more</button>
            </div>
            <div class="card">
                <h5>the crash</h5>
                <img src="./the crash.jpg">
                <p><b>short describtion:-</b>this book is boring yes am saying it's boring. i mean it's nonesense it all
                    doesn't make sense.it's nice ending i ever read frieda book.</p>
                <button>Read more</button>
            </div>
            <div class="card">
                <h5>one by one</h5>
                <img src="./one by one.jpg">
                <p><b>short describtion:-</b>this is actually one of the fastest book it was about 6 people who went to
                    trip but suddenly get lost in woods.it's actually good. yaa i highly recommend this book you shold
                    read it in your entire life.</p>
                <button>Read more</button>
            </div>

        </section>
        <section>
            <div id="catagorie">
                <h3>Catagories</h3>
                <table style="border:2px solid rgb(20, 20, 20);">
                    <tr>
                        <th>book</th>
                        <th>catagorie</th>
                        <th>author</th>
                        <th>Rate</th>
                    </tr>
                    <tr>
                        <td>1,The silent patient</td>
                        <td>twist,thiller</td>
                        <td>alex micheal</td>
                        <td>⭐⭐⭐⭐</td>
                    </tr>
                    <tr>
                        <td>2,Nevr lie</td>
                        <td>creepy,thiller</td>
                        <td>freida</td>
                        <td>⭐⭐⭐</td>

                    </tr>
                    <tr>
                        <td>3,Ward d</td>
                        <td>fast,thiller</td>
                        <td>freida</td>
                        <td>⭐⭐⭐⭐</td>
                    </tr>
                    <tr>
                        <td>4,the crash</td>
                        <td> </td>
                        <td>freida</td>
                        <td>⭐</td>
                    </tr>
                    <tr>
                        <td>5,the teacher</td>
                        <td>twist,thiller</td>
                        <td>freida</td>
                        <td>⭐⭐</td>
                    </tr>
                    <tr>
                        <td>6,verity</td>
                        <td>thiller,romance</td>
                        <td>collen hoover</td>
                        <td>⭐⭐⭐</td>
                    </tr>
                    <tr>
                        <td>7,one by one</td>
                        <td>fast,thiller</td>
                        <td>frieda</td>
                        <td>⭐⭐⭐⭐</td>
                    </tr>


                </table>
                <p>let me know in the comment what you think about the books. </p>
                here <textarea>

                </textarea>
            </div>
        </section>
        <section id="featueredbook">
            <div class="featured-conainer">

                <img src="./one by one.jpg">
                <div class="ooo">

                    <h3>Featuered book of the week</h3>
                    <h4>ONE BY ONE</h4>
                    <p>By frieda</p>
                    <p>A group of people who went to trip and suddenly die one by one out of nowhere.</p>

                </div>
            </div>
        </section>

        <footer id="contact">
            <div class="last">
                <div>
                    <h3>Contact</h3>
                    <p>Email:witbeza44@gmail.com</p>
                    <h3>Follow me</h3>
                    <p>Instagram</p>
                </div>

            </div>
            <p class="copyright">© 2026 My Book Library</p>
        </footer>

</body>


</html>
