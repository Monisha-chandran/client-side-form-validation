<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pro Registration Form</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
      padding: 20px;
    }

    .container {
      display: flex;
      flex-wrap: wrap;
      background: #fff;
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
      width: 850px;
      max-width: 100%;
    }

    .left {
      flex: 1 1 40%;
      background: #f2f2f2;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 30px;
    }

    .left img {
      width: 100%;
      max-width: 280px;
    }

    .right {
      flex: 1 1 60%;
      padding: 40px;
    }

    h2 {
      text-align: center;
      margin-bottom: 25px;
      color: #333;
    }

    .form-group {
      margin-bottom: 18px;
    }

    label {
      display: block;
      margin-bottom: 6px;
      font-weight: 500;
      color: #333;
    }

    input, select {
      width: 100%;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 6px;
      font-size: 14px;
      transition: 0.3s;
    }

    input:focus, select:focus {
      border-color: #2575fc;
      outline: none;
      box-shadow: 0 0 5px rgba(37, 117, 252, 0.4);
    }

    select {
      background-color: #fff;
      appearance: none;
      -webkit-appearance: none;
      -moz-appearance: none;
    }

    .gender-group {
      display: flex;
      gap: 20px;
      align-items: center;
      flex-wrap: wrap;
    }

    .gender-group label {
      font-weight: normal;
    }

    .error {
      color: red;
      font-size: 13px;
      margin-top: 4px;
    }

    button {
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 6px;
      background-color: #2575fc;
      color: white;
      font-size: 16px;
      cursor: pointer;
      transition: 0.3s;
    }

    button:hover {
      background-color: #1a5fd1;
    }

    /* Responsive Design */
    @media (max-width: 768px) {
      .container {
        flex-direction: column;
      }
      .left {
        display: none;
      }
      .right {
        width: 100%;
        padding: 25px;
      }
      body {
        padding: 10px;
      }
    }
  </style>
</head>
<body>

  <div class="container">
    <div class="left">
      <img src="https://cdn-icons-png.flaticon.com/512/706/706830.png" alt="Registration Illustration">
    </div>

    <div class="right">
      <h2>Registration Form</h2>

      <form id="registrationForm" novalidate>
        <div class="form-group">
          <label for="fullname">Full Name</label>
          <input type="text" id="fullname" placeholder="Enter your name">
          <div class="error" id="nameError"></div>
        </div>

        <div class="form-group">
          <label for="email">Email Address</label>
          <input type="email" id="email" placeholder="Enter your email">
          <div class="error" id="emailError"></div>
        </div>

        <div class="form-group">
          <label for="phone">Phone Number</label>
          <input type="tel" id="phone" placeholder="Enter phone number">
          <div class="error" id="phoneError"></div>
        </div>

        <div class="form-group">
          <label for="password">Password</label>
          <input type="password" id="password" placeholder="Enter password">
          <div class="error" id="passwordError"></div>
        </div>

        <div class="form-group">
          <label for="country">Select Country</label>
          <select id="country">
            <option value="">Select Country</option>
            <option value="india">India</option>
            <option value="usa">USA</option>
            <option value="uk">UK</option>
            <option value="canada">Canada</option>
          </select>
          <div class="error" id="countryError"></div>
        </div>

        <div class="form-group">
          <label>Gender</label>
          <div class="gender-group">
            <label><input type="radio" name="gender" value="male"> Male</label>
            <label><input type="radio" name="gender" value="female"> Female</label>
            <label><input type="radio" name="gender" value="other"> Other</label>
          </div>
          <div class="error" id="genderError"></div>
        </div>

        <button type="submit">Submit</button>
      </form>
    </div>
  </div>

  <script>
    document.getElementById("registrationForm").addEventListener("submit", function(e) {
      e.preventDefault(); // Stop form from submitting

      // Clear previous errors
      document.querySelectorAll(".error").forEach(el => el.textContent = "");

      let valid = true;

      // Get form values
      const name = document.getElementById("fullname").value.trim();
      const email = document.getElementById("email").value.trim();
      const phone = document.getElementById("phone").value.trim();
      const password = document.getElementById("password").value.trim();
      const country = document.getElementById("country").value;
      const gender = document.querySelector('input[name="gender"]:checked');

      // Name validation
      if (name === "") {
        document.getElementById("nameError").textContent = "Full name is required.";
        valid = false;
      }

      // Email validation
      const emailPattern = /^[^ ]+@[^ ]+\.[a-z]{2,3}$/;
      if (email === "") {
        document.getElementById("emailError").textContent = "Email is required.";
        valid = false;
      } else if (!emailPattern.test(email)) {
        document.getElementById("emailError").textContent = "Enter a valid email address.";
        valid = false;
      }

      // Phone validation
      const phonePattern = /^[0-9]{10}$/;
      if (phone === "") {
        document.getElementById("phoneError").textContent = "Phone number is required.";
        valid = false;
      } else if (!phonePattern.test(phone)) {
        document.getElementById("phoneError").textContent = "Enter a 10-digit phone number.";
        valid = false;
      }

      // Password validation
      if (password.length < 6) {
        document.getElementById("passwordError").textContent = "Password must be at least 6 characters.";
        valid = false;
      }

      // Country validation
      if (country === "") {
        document.getElementById("countryError").textContent = "Please select your country.";
        valid = false;
      }

      // Gender validation
      if (!gender) {
        document.getElementById("genderError").textContent = "Please select your gender.";
        valid = false;
      }

      if (valid) {
        alert("✅ Registration Successful!");
        this.reset();
      }
    });
  </script>

</body>
</html>