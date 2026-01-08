# Happy-anniversary-
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday My Princess</title>
    <style>
        body {
            margin: 0;
            background-color: #fff0f3;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Dashboard Container */
        .dashboard {
            text-align: center;
            background: white;
            padding: 40px;
            border-radius: 30px;
            box-shadow: 0 15px 35px rgba(255, 77, 109, 0.2);
            border: 2px solid #ffb3c1;
            max-width: 80%;
        }

        .title {
            color: #ff4d6d;
            font-size: 3.5rem;
            font-weight: bold;
            text-shadow: 2px 2px #ffccd5;
            margin-bottom: 20px;
        }

        .princess-text {
            color: #c9184a;
            font-size: 1.8rem;
            font-style: italic;
        }

        /* Image Gallery Styling */
        .gallery {
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
            margin: 30px 0;
        }

        .photo {
            width: 200px;
            height: 250px;
            border: 5px solid #fff;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            border-radius: 10px;
            object-fit: cover;
            transition: transform 0.3s;
        }

        .photo:hover {
            transform: rotate(-3deg) scale(1.05);
        }

        .message-box {
            background: #ffccd5;
            padding: 20px;
            border-radius: 15px;
            color: #590d22;
            font-size: 1.2rem;
            margin-top: 20px;
        }

        .heart {
            color: #ff4d6d;
            font-size: 50px;
            animation: beat 1s infinite;
        }

        @keyframes beat {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }
    </style>
</head>
<body>

    <div class="dashboard">
        <div class="heart">❤️</div>
        <h1 class="title">Happy Birthday <br> To My Princess</h1>
        
        <div class="gallery">
            <img src="photo1.jpg" alt="Memory 1" class="photo">
            <img src="photo2.jpg" alt="Memory 2" class="photo">
            <img src="photo3.jpg" alt="Memory 3" class="photo">
        </div>

        <div class="message-box">
            "आप मेरी जिंदगी की सबसे चमकती हुई सितारा हैं। यह छोटा सा तोहफा सिर्फ आपके लिए!"
        </div>
        
        <p class="princess-text">Forever & Always ❤️</p>
    </div>

</body>
</html>
