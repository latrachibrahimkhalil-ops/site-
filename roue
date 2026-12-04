
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Confirmation par e-mail</title>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f5f5f5;
  text-align: center;
  padding: 30px 15px;
}

.container {
  max-width: 420px;
  margin: auto;
  background: white;
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 3px 15px #0002;
}

h2 {
  color: #e31837;
}

input {
  width: 100%;
  box-sizing: border-box;
  padding: 14px;
  margin: 10px 0;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 16px;
}

button {
  width: 100%;
  padding: 14px;
  margin-top: 10px;
  background: #e31837;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
}

button:disabled {
  background: #999;
  cursor: not-allowed;
}

#codeStep, #successStep {
  display: none;
}

#status {
  margin-top: 15px;
  font-size: 14px;
}
</style>
</head>

<body>

<div class="container">

  <!-- ÉTAPE 1 : ADRESSE E-MAIL -->
  <div id="emailStep">
    <h2>Bienvenue !</h2>

    <p>Veuillez saisir votre adresse e-mail pour continuer.</p>

    <input
      type="email"
      id="email"
      placeholder="Votre adresse e-mail"
      autocomplete="email"
      required
    >

    <button id="sendButton" onclick="sendCode()">
      SUIVANT
    </button>

    <p id="status"></p>
  </div>

  <!-- ÉTAPE 2 : CODE DE VÉRIFICATION -->
  <div id="codeStep">
    <h2>Vérification de votre e-mail</h2>

    <p>Un code à 6 chiffres a été envoyé à :</p>
    <p id="emailDisplay"></p>

    <input
      type="text"
      id="code"
      placeholder="Entrez votre code à 6 chiffres"
      inputmode="numeric"
      maxlength="6"
      autocomplete="one-time-code"
    >

    <button id="verifyButton" onclick="verifyCode()">
      CONFIRMER
    </button>

    <button onclick="backToEmail()" style="background:#555">
      MODIFIER MON E-MAIL
    </button>

    <p id="codeStatus"></p>
  </div>

  <!-- ÉTAPE 3 : CONFIRMATION -->
  <div id="successStep">
    <h2>Adresse confirmée !</h2>

    <p>Votre adresse e-mail a été vérifiée avec succès.</p>

    <p>Vous pouvez maintenant continuer.</p>

    <button onclick="continueProgram()">
      CONTINUER
    </button>
  </div>

</div>

<script>

// REMPLACE CES VALEURS PAR CELLES DE TON PROJET SUPABASE
const SUPABASE_URL = "TON_URL_SUPABASE";
const SUPABASE_ANON_KEY = "TA_CLE_PUBLIQUE_SUPABASE";

const supabaseClient = window.supabase.createClient(
  SUPABASE_URL,
  SUPABASE_ANON_KEY
);

let currentEmail = "";

// ÉTAPE 1 : ENVOI DU CODE
async function sendCode() {

  const email = document.getElementById("email").value.trim();
  const status = document.getElementById("status");
  const button = document.getElementById("sendButton");

  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    status.textContent = "Veuillez saisir une adresse e-mail valide.";
    return;
  }

  currentEmail = email;
  button.disabled = true;
  status.textContent = "Envoi du code en cours...";

  try {

    const { error } = await supabaseClient.auth.signInWithOtp({
      email: email,
      options: {
        shouldCreateUser: true
      }
    });

    if (error) throw error;

    document.getElementById("emailStep").style.display = "none";
    document.getElementById("codeStep").style.display = "block";

    document.getElementById("emailDisplay").textContent = email;

    document.getElementById("codeStatus").textContent =
      "Vérifiez votre boîte de réception et vos spams.";

  } catch (error) {

    status.textContent = "Erreur : " + error.message;

  } finally {
    button.disabled = false;
  }
}

// ÉTAPE 2 : VÉRIFICATION DU CODE
async function verifyCode() {

  const token = document.getElementById("code").value.trim();
  const status = document.getElementById("codeStatus");
  const button = document.getElementById("verifyButton");

  if (!/^\d{6}$/.test(token)) {
    status.textContent = "Veuillez entrer un code à 6 chiffres.";
    return;
  }

  button.disabled = true;
  status.textContent = "Vérification en cours...";

  try {

    const { error } = await supabaseClient.auth.verifyOtp({
      email: currentEmail,
      token: token,
      type: "email"
    });

    if (error) throw error;

    document.getElementById("codeStep").style.display = "none";
    document.getElementById("successStep").style.display = "block";

  } catch (error) {

    status.textContent = "Code incorrect ou expiré. Réessayez.";
    button.disabled = false;

  }
}

// RETOUR À LA SAISIE DE L'E-MAIL
function backToEmail() {

  document.getElementById("codeStep").style.display = "none";
  document.getElementById("emailStep").style.display = "block";

  document.getElementById("code").value = "";
  document.getElementById("status").textContent = "";

}

// ÉTAPE 3 : CONTINUER LE PROGRAMME
function continueProgram() {

  // Place ici le code de ton programme principal.
  alert("Votre adresse e-mail est confirmée. Bienvenue !");

}

</script>

</body>
</html>
