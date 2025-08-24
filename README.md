# business-card
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="utf-8">
    <title>Business Card</title>
    <link rel="stylesheet" href="styles.css" >
</head>

<body>
    <div class="business-card">
        <img class="profile-image" src="https://cdn.freecodecamp.org/curriculum/labs/flower.jpg" alt="my design">
        <p class="full-name">elee jaziri</p>
        <p class="designation">designation</p>
        <p class="company">loren</p>
        <hr>
        <p>email address</p>
        <p>phone numer</p>
        <a href="https://example.com" target="_blank">Portfolio</a>
        <hr>
        <div class="social-media">
            <h2>Connect with me</h2>
            <a href="https://x.com/EllaJaziri">Twitter</a>
            <a href="https://www.linkedin.com/in/ella-jaziri-b82a92321/">LinkedIn</a>
            <a href="https://github.com/ella-crate?tab=repositories">GitHub</a>
        </div>
    </div>
</body>

</html>
*styles.css*
body{
  background:rosybrown;
  font-family:Arial,sans-serif;
}
p{
  margin-top:5px;
  margin-bottom:5px;
}
a{
  text-decoration:none;
}
.business-card{
  background-color:#E6C4C5;
  width:300px;
  padding:20px;
  margin:100px auto 0 auto;
  text-align:center;
  font-size:16px;
  border-radius:10px;
   box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}
.profile-image{
  max-width:100%
  
