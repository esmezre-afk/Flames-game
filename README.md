<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>FLAMES Game</title>
  <style>
    :root {
      --bg: #f8fafc;
      --card-bg: #ffffff;
      --text: #0f172a;
      --text-muted: #64748b;
      --primary: #e11d48;
      --primary-hover: #be123c;
      --border: #e2e8f0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 1.5rem;
    }

    .container {
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 2rem;
      width: 100%;
      max-width: 420px;
      box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
    }

    h1 {
      font-size: 1.5rem;
      text-align: center;
      margin-bottom: 0.25rem;
      letter-spacing: 0.1em;
      color: var(--primary);
    }

    .subtitle {
      text-align: center;
      font-size: 0.875rem;
      color: var(--text-muted);
      margin-bottom: 1.5rem;
    }

    .form-group {
      margin-bottom: 1rem;
    }

    label {
      display: block;
      font-size: 0.875rem;
      font-weight: 500;
      margin-bottom: 0.375rem;
    }

    input {
      width: 100%;
      padding: 0.625rem 0.75rem;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 1rem;
      outline: none;
      transition: border-color 0.2s;
    }

    input:focus {
      border-color: var(--primary);
    }

    button {
      width: 100%;
      padding: 0.75rem;
      background-color: var(--primary);
      color: white;
      border: none;
      border-radius: 6px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      margin-top: 0.5rem;
      transition: background-color 0.2s;
    }

    button:hover {
      background-color: var(--primary-hover);
    }

    .flames-letters {
      display: flex;
      justify-content: space-between;
      margin-top: 1.5rem;
      padding-top: 1.5rem;
      border-top: 1px solid var(--border);
    }

    .letter-badge {
      width: 2.5rem;
      height: 2.5rem;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 50%;
      border: 1px solid var(--border);
      font-weight: 700;
      font-size: 0.875rem;
      color: var(--text-muted);
      transition: all 0.3s ease;
    }

    .letter-badge.active {
      background-color: var(--primary);
      color: white;
      border-color: var(--primary);
      transform: scale(1.1);
    }

    .letter-badge.eliminated {
      opacity: 0.3;
      text-decoration: line-through;
    }

    #result-box {
      margin-top: 1.25rem;
      text-align: center;
      min-height: 2.5rem;
    }

    .result-text {
      font-size: 1.125rem;
      font-weight: 600;
      color: var(--text);
    }

    .error-text {
      color: #dc2626;
      font-size: 0.875rem;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>F.L.A.M.E.S</h1>
    <p class="subtitle">Discover your relationship compatibility</p>

    <div class="form-group">
      <label for="name1">Your Name</label>
      <input type="text" id="name1" placeholder="e.g. Romeo" autocomplete="off">
    </div>

    <div class="form-group">
      <label for="name2">Partner's Name</label>
      <input type="text" id="name2" placeholder="e.g. Juliet" autocomplete="off">
    </div>

    <button onclick="calculateFlames()">Calculate Compatibility</button>

    <div class="flames-letters">
      <div class="letter-badge" id="badge-F">F</div>
      <div class="letter-badge" id="badge-L">L</div>
      <div class="letter-badge" id="badge-A">A</div>
      <div class="letter-badge" id="badge-M">M</div>
      <div class="letter-badge" id="badge-E">E</div>
      <div class="letter-badge" id="badge-S">S</div>
    </div>

    <div id="result-box"></div>
  </div>

  <script>
    const FLAMES_MAP = {
      'F': 'Friends',
      'L': 'Lovers',
      'A': 'Affection',
      'M': 'Marriage',
      'E': 'Enemies',
      'S': 'Siblings'
    };

    function calculateFlames() {
      const name1Input = document.getElementById('name1').value;
      const name2Input = document.getElementById('name2').value;
      const resultBox = document.getElementById('result-box');

      // Reset styles
      document.querySelectorAll('.letter-badge').forEach(b => {
        b.className = 'letter-badge';
      });
      resultBox.innerHTML = '';

      // Clean inputs (lowercase, remove non-alphabetic chars)
      let str1 = name1Input.toLowerCase().replace(/[^a-z]/g, '');
      let str2 = name2Input.toLowerCase().replace(/[^a-z]/g, '');

      if (!str1 || !str2) {
        resultBox.innerHTML = '<p class="error-text">Please enter valid names for both fields.</p>';
        return;
      }

      // Remove matching characters
      let arr1 = str1.split('');
      let arr2 = str2.split('');

      for (let i = 0; i < arr1.length; i++) {
        let matchIndex = arr2.indexOf(arr1[i]);
        if (matchIndex !== -1) {
          arr1[i] = '';
          arr2[matchIndex] = '';
        }
      }

      const remainingCount = arr1.join('').length + arr2.join('').length;

      if (remainingCount === 0) {
        resultBox.innerHTML = '<p class="result-text">Exact Match! (No remaining letters)</p>';
        return;
      }

      // FLAMES elimination algorithm
      let flames = ['F', 'L', 'A', 'M', 'E', 'S'];
      let currentIndex = 0;

      while (flames.length > 1) {
        currentIndex = (currentIndex + remainingCount - 1) % flames.length;
        flames.splice(currentIndex, 1);
      }

      const winningLetter = flames[0];

      // Update UI
      Object.keys(FLAMES_MAP).forEach(letter => {
        const badge = document.getElementById(`badge-${letter}`);
        if (letter === winningLetter) {
          badge.classList.add('active');
        } else {
          badge.classList.add('eliminated');
        }
      });

      resultBox.innerHTML = `<p class="result-text">Result: <strong>${FLAMES_MAP[winningLetter]}</strong></p>`;
    }
  </script>
</body>
</html>
