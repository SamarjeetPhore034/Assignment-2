# Assignment-2

<!DOCTYPE html>
<html>
<head>
    <title>Student Profile Card</title>
    <style>
        #student-card {
            width: 350px;
            padding: 25px;
            border: 2px solid #333;
            margin: 100px auto;
            background-color: lightblue;
            text-align: center;
            border-radius: 10px;
        }
        .student-name {
            color: darkblue;
            font-size: 26px;
            font-weight: bold;
        }
        .student-info {
            font-size: 18px;
            color: #333;
            margin: 12px;
        }
        .button {
            background-color: darkblue;
            color: white;
            padding: 12px 25px;
            border: 2px solid navy;
            margin: 15px;
            border-radius: 5px;
            cursor: pointer;
        }
        .button:hover {
            background-color: blue;
        }
    </style>
</head>

<body>
    <div id="student-card">
        <h2 class="student-name">Rahul Kumar</h2>
        <p class="student-info">Roll No: MCA102</p>
        <p class="student-info">Course: MCA</p>
        <p class="student-info">College: ABC University</p>
        <button class="button" onclick="alert('Welcome to Rahul Kumar Profile!')">
            View Profile
        </button>
    </div>
</body>
</html>
