<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>🎶 My Song Player</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      background: linear-gradient(135deg, #89f7fe, #66a6ff);
      text-align: center;
    }
    .player {
      background: white;
      padding: 20px;
      border-radius: 15px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.2);
    }
    h1 {
      color: #333;
    }
    audio {
      margin-top: 15px;
      width: 300px;
    }
  </style>
</head>
<body>
  <div class="player">
    <h1>🎵 Listen to My Song</h1>
    <audio controls src="Full_Base_Song.mp3"></audio>
    <p>Direct Link: 
      <a href="Full_Base_Song.mp3" target="_blank">Click Here</a>
    </p>
  </div>
</body>
</html>
