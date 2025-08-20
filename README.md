# pract-3

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>CSS Demonstration</title>

    <!-- External CSS -->
    <link rel="stylesheet" href="style.css">

    <!-- Internal CSS -->
    <style>
        body {
            font-family: Arial, sans-serif;
            background-image: url("background.png");
            background-repeat: repeat; /* Demonstrating repeat */
        }

        h2 {
            font-family: "Georgia", serif;
            color: darkblue;
            text-align: center;
        }

        p {
            font-family: "Courier New", monospace;
            font-size: 18px;
            color: darkgreen;
        }

        /* Link styles */
        a:link {
            color: blue;
            text-decoration: none;
        }
        a:visited {
            color: purple;
        }
        a:hover {
            color: red;
            text-decoration: underline;
            cursor: pointer; /* default hover */
        }
        a:active {
            color: orange;
        }

        /* Custom cursor for links */
        a {
            cursor: url('cursor.cur'), auto; /* custom cursor file */
        }
    </style>
</head>
<body>
    <h1 style="color: crimson; font-family: Verdana;">Inline CSS Example</h1> <!-- Inline CSS -->

    <h2>Internal CSS Example</h2>
    <p>This paragraph demonstrates different <b>font styles</b> and internal CSS styling.</p>

    <p style="font-style: italic; color: brown;">This line is styled using inline CSS inside &lt;p&gt;.</p>

    <div class="box">
        <p>This div uses external CSS for background control (no-repeat).</p>
    </div>

    <h3>Check the link styles below:</h3>
    <a href="https://www.google.com" target="_blank">Visit Google</a><br>
    <a href="https://www.wikipedia.org" target="_blank">Visit Wikipedia</a>
</body>
</html>
