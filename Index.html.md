<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Xfinity Sign In</title>  
    <style>  
        /* ===== RESET & BASE ===== */  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
        }  
  
        body {  
            background: #e8e8e8;  
            font-family: 'Segoe UI', 'Helvetica Neue', Arial, sans-serif;  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            min-height: 100vh;  
            margin: 0;  
            padding: 20px;  
        }  
  
        /* ===== CARD CONTAINER ===== */  
        .container {  
            background: #ffffff;  
            width: 100%;  
            max-width: 420px;  
            padding: 40px 36px 32px;  
            border-radius: 6px;  
            box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);  
        }  
  
        /* ===== LOGO ===== */  
        .logo {  
            font-size: 34px;  
            font-weight: 600;  
            color: #000000;  
            letter-spacing: -0.5px;  
            margin-bottom: 28px;  
            font-family: 'Segoe UI', Arial, sans-serif;  
        }  
        .logo span {  
            color: #0066b3;  
        }  
  
        /* ===== STEP TITLE ===== */  
        .step-title {  
            font-size: 22px;  
            font-weight: 400;  
            color: #1a1a1a;  
            margin-bottom: 22px;  
            font-family: 'Segoe UI', Arial, sans-serif;  
        }  
  
        /* ===== FORM FIELDS ===== */  
        .field-group {  
            margin-bottom: 18px;  
        }  
        .field-group label {  
            display: block;  
            font-size: 14px;  
            font-weight: 600;  
            color: #333333;  
            margin-bottom: 5px;  
            font-family: 'Segoe UI', Arial, sans-serif;  
        }  
        .field-group input {  
            width: 100%;  
            padding: 12px 14px;  
            font-size: 16px;  
            font-family: 'Segoe UI', Arial, sans-serif;  
            border: 1px solid #b8b8b8;  
            border-radius: 4px;  
            background: #ffffff;  
            transition: border-color 0.2s, box-shadow 0.2s;  
        }  
        .field-group input:focus {  
            border-color: #0066b3;  
            outline: none;  
            box-shadow: 0 0 0 3px rgba(0, 102, 179, 0.12);  
        }  
        .field-group input::placeholder {  
            color: #999999;  
            font-weight: 300;  
        }  
  
        /* ===== FORGOT PASSWORD (Step 2) ===== */  
        .forgot-link {  
            text-align: right;  
            margin: -6px 0 14px;  
        }  
        .forgot-link a {  
            color: #0066b3;  
            text-decoration: none;  
            font-size: 14px;  
            font-family: 'Segoe UI', Arial, sans-serif;  
        }  
        .forgot-link a:hover {  
            text-decoration: underline;  
        }  
  
        /* ===== CHECKBOX ROW (Step 2) ===== */  
        .checkbox-row {  
            display: flex;  
            align-items: center;  
            gap: 10px;  
            margin: 10px 0 16px;  
        }  
        .checkbox-row input[type="checkbox"] {  
            width: 17px;  
            height: 17px;  
            accent-color: #0066b3;  
            cursor: pointer;  
            margin: 0;  
            flex-shrink: 0;  
        }  
        .checkbox-row label {  
            font-size: 14px;  
            font-weight: 400;  
            color: #1a1a1a;  
            cursor: pointer;  
            font-family: 'Segoe UI', Arial, sans-serif;  
            user-select: none;  
        }  
  
        /* ===== TERMS TEXT ===== */  
        .terms {  
            font-size: 13px;  
            color: #555555;  
            margin: 12px 0 20px;  
            line-height: 1.5;  
            font-family: 'Segoe UI', Arial, sans-serif;  
        }  
        .terms a {  
            color: #0066b3;  
            text-decoration: none;  
        }  
        .terms a:hover {  
            text-decoration: underline;  
        }  
  
        /* ===== BUTTON ===== */  
        .btn {  
            display: block;  
            width: 100%;  
            background: #0066b3;  
            color: #ffffff;  
            border: none;  
            padding: 14px 0;  
            font-size: 16px;  
            font-weight: 600;  
            font-family: 'Segoe UI', Arial, sans-serif;  
            border-radius: 4px;  
            cursor: pointer;  
            transition: background 0.2s;  
            letter-spacing: 0.3px;  
        }  
        .btn:hover {  
            background: #004d99;  
        }  
        .btn:active {  
            background: #003d80;  
        }  
  
        /* ===== DIVIDER LINES (Step 1) ===== */  
        .divider {  
            border-bottom: 1px solid #d0d0d0;  
            margin: 4px 0 5px;  
        }  
  
        /* ===== LINK SECTIONS ===== */  
        .links {  
            margin-top: 22px;  
            font-size: 14px;  
            line-height: 2.2;  
            font-family: 'Segoe UI', Arial, sans-serif;  
        }  
        .links a {  
            color: #0066b3;  
            text-decoration: none;  
        }  
        .links a:hover {  
            text-decoration: underline;  
        }  
  
        /* ===== SECONDARY LINKS (Step 2) ===== */  
        .secondary-links {  
            text-align: center;  
            margin-top: 16px;  
            font-size: 14px;  
            line-height: 2;  
            font-family: 'Segoe UI', Arial, sans-serif;  
        }  
        .secondary-links a {  
            color: #0066b3;  
            text-decoration: none;  
        }  
        .secondary-links a:hover {  
            text-decoration: underline;  
        }  
        .secondary-links .trouble-text {  
            color: #555555;  
        }  
  
        /* ===== BACK LINK (Step 2) ===== */  
        .back-link {  
            display: inline-block;  
            margin-bottom: 14px;  
            color: #0066b3;  
            text-decoration: none;  
            font-size: 14px;  
            cursor: pointer;  
            font-family: 'Segoe UI', Arial, sans-serif;  
        }  
        .back-link:hover {  
            text-decoration: underline;  
        }  
  
        /* ===== STEP 2 HIDDEN BY DEFAULT ===== */  
        .step-2 {  
            display: none;  
        }  
  
        /* ===== ERROR MESSAGE ===== */  
        .error-msg {  
            background: #fde7e9;  
            color: #b33;  
            padding: 10px 14px;  
            border-radius: 4px;  
            display: none;  
            margin-bottom: 16px;  
            font-size: 14px;  
            border-left: 4px solid #b33;  
            font-family: 'Segoe UI', Arial, sans-serif;  
        }  
  
        /* ===== USERNAME DISPLAY (Step 2) ===== */  
        .username-display {  
            background: #f5f5f5;  
            padding: 10px 14px;  
            border-radius: 4px;  
            margin-bottom: 18px;  
            font-size: 14px;  
            color: #333;  
            border-left: 3px solid #0066b3;  
            word-break: break-all;  
            font-family: 'Segoe UI', Arial, sans-serif;  
        }  
        .username-display strong {  
            color: #0066b3;  
        }  
    </style>  
</head>  
<body>  
    <div class="container">  
        <!-- ===== LOGO ===== -->  
        <div class="logo">xfinity</div>  
  
        <!-- ===== STEP 1: ID PAGE ===== -->  
        <div id="step1">  
            <div class="step-title">Sign in with your Xfinity ID</div>  
            <div id="errorBox1" class="error-msg">⚠️ Please enter your Xfinity ID.</div>  
            <div class="field-group">  
                <label for="userId">Email, mobile, or username</label>  
                <input type="text" id="userId" placeholder="Enter your Xfinity ID" autofocus>  
            </div>  
            <button class="btn" id="continueBtn">Let's go</button>  
            <div class="links">  
                <a href="#">New to Xfinity? View exclusive offers &gt; near you</a>  
                <div class="divider"></div>  
                <a href="#">Find your Xfinity ID</a>  
                <div class="divider"></div>  
                <a href="#">Create a new Xfinity ID</a>  
            </div>  
        </div>  
  
        <!-- ===== STEP 2: PASSWORD PAGE ===== -->  
        <div id="step2" class="step-2">  
            <a class="back-link" id="backBtn">← Back</a>  
            <div class="step-title">Enter your password</div>  
            <div id="errorBox2" class="error-msg">⚠️ Incorrect password. Try again.</div>  
            <div class="username-display">  
                <strong>Signing in as:</strong> <span id="displayUsername">user@example.com</span>  
            </div>  
            <div class="field-group">  
                <label for="userPass">Enter your password</label>  
                <input type="password" id="userPass" placeholder="Enter your password">  
            </div>  
            <div class="forgot-link">  
                <a href="#">Forgot password?</a>  
            </div>  
            <div class="checkbox-row">  
                <input type="checkbox" id="keepSigned" checked>  
                <label for="keepSigned">Keep me signed in</label>  
            </div>  
            <div class="terms">  
                By signing in, you agree to our <a href="#">Terms of Service</a> and <a href="#">Privacy Policy</a>.  
            </div>  
            <button class="btn" id="signinBtn">Sign in</button>  
            <div class="secondary-links">  
                <a href="#">Sign in as someone else</a><br>  
                <span class="trouble-text">Trouble signing in? <a href="#">Get help</a></span>  
            </div>  
        </div>  
    </div>  
  
    <script>  
        // ===== TWO-STEP FLOW =====  
        const step1 = document.getElementById('step1');  
        const step2 = document.getElementById('step2');  
        const userIdInput = document.getElementById('userId');  
        const userPassInput = document.getElementById('userPass');  
        const displayUsername = document.getElementById('displayUsername');  
        const errorBox1 = document.getElementById('errorBox1');  
        const errorBox2 = document.getElementById('errorBox2');  
        const continueBtn = document.getElementById('continueBtn');  
        const signinBtn = document.getElementById('signinBtn');  
        const backBtn = document.getElementById('backBtn');  
  
        // Step 1 → Step 2  
        continueBtn.addEventListener('click', function() {  
            const id = userIdInput.value.trim();  
            if (!id) {  
                errorBox1.style.display = 'block';  
                errorBox1.innerText = '⚠️ Please enter your Xfinity ID.';  
                return;  
            }  
            errorBox1.style.display = 'none';  
            displayUsername.textContent = id;  
            step1.style.display = 'none';  
            step2.style.display = 'block';  
            userPassInput.focus();  
        });  
  
        userIdInput.addEventListener('keypress', function(e) {  
            if (e.key === 'Enter') continueBtn.click();  
        });  
  
        backBtn.addEventListener('click', function() {  
            step2.style.display = 'none';  
            step1.style.display = 'block';  
            userIdInput.focus();  
        });  
  
        signinBtn.addEventListener('click', function() {  
            const pass = userPassInput.value.trim();  
            if (!pass) {  
                errorBox2.style.display = 'block';  
                errorBox2.innerText = '⚠️ Please enter your password.';  
                return;  
            }  
            errorBox2.style.display = 'none';  
              
            // Demo: Show fake error  
            errorBox2.style.display = 'block';  
            errorBox2.innerText = '⚠️ Incorrect password. Try again.';  
            userPassInput.value = '';  
            userPassInput.focus();  
        });  
  
        userPassInput.addEventListener('keypress', function(e) {  
            if (e.key === 'Enter') signinBtn.click();  
        });  
  
        console.log('Xfinity UI clone ready – footer URL removed.');  
    </script>  
</body>  
</html>  
