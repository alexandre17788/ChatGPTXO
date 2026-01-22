# ChatGPTXO
ChatGPTXO est un prototype gratuit de site web où les utilisateurs peuvent créer un avatar virtuel interactif. Multilingue (FR/EN/ES/ZH) avec une zone adulte simulée pour test. Mobile-ready et open source.
ChatGPTXO/
├─ index.html
├─ styles.css
├─ lang/
│    ├─ fr.json
│    ├─ en.json
│    ├─ es.json
│    └─ zh.json
├─ adult/
│    ├─ login.html
│    ├─ verify-age.html
│    ├─ app.html
│    └─ lang/
│         ├─ fr.json
│         ├─ en.json
│         ├─ es.json
│         └─ zh.json
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title id="page-title">ChatGPTXO</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <h1 id="welcome-text"></h1>
  <p id="info-text"></p>
  <a href="adult/login.html" id="adult-link"></a>

  <select id="lang-select">
    <option value="fr">Français</option>
    <option value="en">English</option>
    <option value="es">Español</option>
    <option value="zh">中文</option>
  </select>

  <script>
    const langSelect = document.getElementById('lang-select');
    const pageTitle = document.getElementById('page-title');
    const welcomeText = document.getElementById('welcome-text');
    const infoText = document.getElementById('info-text');
    const adultLink = document.getElementById('adult-link');

    async function loadLang(lang){
      const res = await fetch(`lang/${lang}.json`);
      const data = await res.json();
      pageTitle.textContent = data.title;
      welcomeText.textContent = data.welcome;
      infoText.textContent = data.info;
      adultLink.textContent = data.adult;
    }

    const userLang = navigator.language.slice(0,2) || 'en';
    loadLang(userLang);

    langSelect.value = userLang;
    langSelect.addEventListener('change', () => loadLang(langSelect.value));
  </script>
</body>
</html>
body {
  font-family: Arial, sans-serif;
  text-align: center;
  margin-top: 50px;
  background-color: #f5f5f5;
}

a {
  display: inline-block;
  margin-top: 20px;
  padding: 10px 20px;
  background-color: #1e90ff;
  color: white;
  text-decoration: none;
  border-radius: 5px;
}

a:hover {
  background-color: #0f6ec0;
}

select {
  margin-top: 20px;
  padding: 5px;
}
{
  "title": "ChatGPTXO",
  "welcome": "Bienvenue sur ChatGPTXO, votre plateforme d’avatars virtuels interactifs.",
  "info": "Aucun contenu adulte n’est accessible sans vérification d’âge.",
  "adult": "Accéder à l’espace adulte"
}
{
  "title": "ChatGPTXO",
  "welcome": "Welcome to ChatGPTXO, your interactive virtual avatars platform.",
  "info": "No adult content is accessible without age verification.",
  "adult": "Access adult area"
}
{
  "title": "ChatGPTXO",
  "welcome": "Bienvenido a ChatGPTXO, tu plataforma de avatares virtuales interactivos.",
  "info": "No se puede acceder a contenido para adultos sin verificación de edad.",
  "adult": "Acceder al área adulta"
}
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title id="page-title">ChatGPTXO</title>
  <link rel="stylesheet" href="../styles.css">
</head>
<body>
  <h2 id="login-text"></h2>
  <form id="login-form">
    <input type="text" name="username" placeholder="Pseudo" required><br><br>
    <input type="password" name="password" placeholder="Mot de passe" required><br><br>
    <button type="submit">Se connecter</button>
  </form>

  <script>
    async function loadLang(lang){
      const res = await fetch(`lang/${lang}.json`);
      const data = await res.json();
      document.getElementById('login-text').textContent = data.login;
    }

    const userLang = navigator.language.slice(0,2) || 'fr';
    loadLang(userLang);

    document.getElementById('login-form').addEventListener('submit', function(e){
      e.preventDefault();
      window.location.href = 'verify-age.html';
    });
  </script>
</body>
</html>
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>ChatGPTXO - Vérification âge</title>
  <link rel="stylesheet" href="../styles.css">
</head>
<body>
  <h2>Vérification de l’âge</h2>
  <p>Simulation : accès adulte confirmé</p>
  <a href="app.html">Accéder à l’avatar interactif</a>
</body>
</html>
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>ChatGPTXO Avatar</title>
  <link rel="stylesheet" href="../styles.css">
</head>
<body>
  <h2>Avatar Interactif (Simulation)</h2>
  <div id="avatar" style="width:300px;height:400px;background-color:#ccc;margin:0 auto;">
    <p style="padding-top:180px;">[Avatar]</p>
  </div>
</body>
</html>
{
  "login": "Connexion Espace Adulte",
  "verify": "Vérification de l’âge",
  "avatar": "Avatar Interactif (Simulation)"
}
