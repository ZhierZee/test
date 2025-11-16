<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Stationary Form</title>

  <script>
    function CheckDate() {
      var UserDate = document.getElementById("enter_date").value;
      var ToDate = new Date();
      if (new Date(UserDate).getTime() >= ToDate.getTime()) {
        alert("Received Date cannot be in the future.");
        return false;
      }
      return true;
    }
  </script>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap');

    body {
      font-family: 'Poppins', Arial, sans-serif;
      background: linear-gradient(to right, #d4fc79, #96e6a1);
      margin: 0;
      padding: 40px;
      animation: fadeIn 0.9s ease-in;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .form-container {
      background-color: white;
      padding: 25px 30px;
      border-radius: 12px;
      box-shadow: 0 6px 20px rgba(0,0,0,0.12);
      max-width: 680px;
      margin: auto;
    }

    img {
      display: block;
      margin: 0 auto 10px;
      border-radius: 8px;
      max-width: 100%;
      height: auto;
    }

    h1 {
      text-align: center;
      color: #2e7d32;
      margin: 6px 0 2px;
    }

    p.note {
      text-align: center;
      color: #d32f2f;
      margin-top: 0;
      font-size: 0.95rem;
    }

    /* Layout: label + control on one line */
    .form-row {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 12px;
    }

    label.col {
      width: 180px;
      font-weight: 600;
    }

    /* Apply width only to text/number/date inputs and selects */
    input[type="text"],
    input[type="number"],
    input[type="date"],
    select {
      padding: 9px 10px;
      flex: 1;
      border-radius: 6px;
      border: 1px solid #d0d0d0;
      transition: box-shadow .18s, border-color .18s;
      font-size: 0.95rem;
    }

    input[type="text"]:focus,
    input[type="number"]:focus,
    input[type="date"]:focus,
    select:focus {
      outline: none;
      border-color: #4caf50;
      box-shadow: 0 0 6px rgba(129,199,132,0.35);
    }

    /* Radios: keep them small and inline */
    .radio-group {
      display: flex;
      align-items: center;
      gap: 14px;
      flex-wrap: wrap;
      flex: 1;
    }

    .radio-group label {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-weight: 500;
      cursor: pointer;
      user-select: none;
      padding: 6px 8px;
      border-radius: 6px;
      transition: background .12s;
    }

    /* style the actual radio inputs */
    input[type="radio"] {
      width: auto;
      height: auto;
      margin: 0;
      accent-color: #4caf50; /* modern browsers pick this up */
    }

    .radio-group label:hover {
      background: rgba(76,175,80,0.06);
    }

    .button-group {
      text-align: center;
      margin-top: 16px;
    }

    button {
      padding: 10px 18px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      margin: 6px;
      font-size: 0.95rem;
      transition: transform .12s, opacity .12s;
    }

    button[type="submit"] {
      background-color: #4CAF50;
      color: white;
    }

    button[type="reset"] {
      background-color: #f44336;
      color: white;
    }

    button[type="button"] {
      background-color: #9E9E9E;
      color: white;
    }

    button:hover { transform: translateY(-2px); opacity: 0.95; }

    /* small screens: stack labels above inputs */
    @media (max-width: 520px) {
      .form-row {
        flex-direction: column;
        align-items: stretch;
      }
      label.col {
        width: auto;
        margin-bottom: 6px;
      }
      .radio-group {
        gap: 10px;
      }
    }
  </style>
</head>
<body>
  <div class="form-container">
    <img src="stationary.jpg" alt="stationary illustration" width="300" height="180">
    <h1>Stationary Form</h1>
    <p class="note">Fields with ** are compulsory</p>

    <form onsubmit="return CheckDate()">
      <div class="form-row">
        <label class="col" for="code">Stationary Code:**</label>
        <input type="text" id="code" name="code" maxlength="5" required>
      </div>

      <div class="form-row">
        <label class="col" for="name">Stationary Name:**</label>
        <input type="text" id="name" name="name" required>
      </div>

      <div class="form-row">
        <label class="col">Stationary Type:</label>
        <div class="radio-group" role="radiogroup" aria-label="Stationary Type">
          <!-- Keep required on one radio in the group (works across browsers) -->
          <label><input type="radio" name="type" value="Pen" required> Pen</label>
          <label><input type="radio" name="type" value="Eraser"> Eraser</label>
          <label><input type="radio" name="type" value="Color Pencil"> Color Pencil</label>
          <label><input type="radio" name="type" value="Highlighter"> Highlighter</label>
        </div>
      </div>

      <div class="form-row">
        <label class="col" for="brand">Stationary Brand:**</label>
        <select id="brand" name="brand" required>
    <option value="">--Select Brand--</option>
          <option value="Faber-Castell">Faber-Castell</option>
          <option value="Stabilo">Stabilo</option>
          <option value="Pilot">Pilot</option>
        </select>
      </div>

      <div class="form-row">
        <label class="col" for="price">Stationary Price:**</label>
        <input type="number" id="price" name="price" min="0" required>
      </div>

      <div class="form-row">
        <label class="col" for="quantity">Stationary Quantity:**</label>
        <input type="number" id="quantity" name="quantity" min="0" required>
      </div>

      <div class="form-row">
        <label class="col" for="enter_date">Date Received:**</label>
        <input type="date" id="enter_date" name="enter_date" required>
      </div>

      <div class="button-group">
        <button type="button" onclick="window.location.href='#'">Cancel</button>
        <button type="submit">Submit</button>
        <button type="reset">Reset</button>
      </div>
    </form>
  </div>
</body>
</html>

