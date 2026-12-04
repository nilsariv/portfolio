<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Can a Team of Trees Beat One Tree? | Nilsa Rivera</title>
<meta name="description" content="Project by Nilsa Rivera: using a random forest in Python to predict customer churn more accurately than a single decision tree.">
<style>
  :root {
    --bg: #f5f7fa;
    --surface: #ffffff;
    --text: #1f2a37;
    --muted: #5b6776;
    --primary: #1f4e79;
    --primary-dark: #163a5a;
    --accent: #2a9d8f;
    --tag-bg: #e6f0f8;
    --border: #e2e8ef;
    --shadow: 0 2px 10px rgba(31, 78, 121, 0.08);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.65;
  }
  a { color: var(--primary); }
  .wrap { max-width: 960px; margin: 0 auto; padding: 0 20px; }

  .back { padding: 20px 0 0; }
  .back a { font-weight: 600; text-decoration: none; }
  .back a:hover, .back a:focus-visible { text-decoration: underline; }

  header {
    background: linear-gradient(135deg, var(--primary-dark), var(--primary));
    color: #fff;
    padding: 56px 0;
    margin-top: 20px;
  }
  header h1 { font-size: 2.4rem; line-height: 1.2; margin-bottom: 8px; }
  header p { font-size: 1.1rem; opacity: 0.95; max-width: 640px; }

  main { padding: 12px 0 56px; }
  section { padding: 32px 0 0; }
  h2 {
    font-size: 1.5rem; color: var(--primary);
    margin-bottom: 18px; padding-bottom: 8px;
    border-bottom: 3px solid var(--accent); display: inline-block;
  }
  .card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 12px; padding: 22px 24px; box-shadow: var(--shadow);
  }

  .tags { display: flex; flex-wrap: wrap; gap: 8px; list-style: none; padding: 0; }
  .tags li {
    background: var(--tag-bg); color: var(--primary-dark);
    padding: 6px 14px; border-radius: 999px;
    font-size: 0.92rem; font-weight: 500; margin: 0;
  }

  .btn {
    display: inline-block; background: var(--primary); color: #fff;
    text-decoration: none; padding: 12px 24px; border-radius: 8px; font-weight: 600;
  }
  .btn:hover, .btn:focus-visible { background: var(--primary-dark); }

  footer {
    text-align: center; color: var(--muted); font-size: 0.88rem;
    padding: 24px 20px; border-top: 1px solid var(--border);
  }

  @media (max-width: 700px) {
    header { padding: 40px 0; }
    header h1 { font-size: 1.9rem; }
    .card { padding: 18px; }
  }
</style>
</head>
<body>

<div class="wrap back">
  <a href="../index.html">← Back to my portfolio</a>
</div>

<header>
  <div class="wrap">
    <h1>Can a Team of Trees Beat One Tree?</h1>
    <p>Can we predict customer churn more accurately than with a single decision tree?</p>
  </div>
</header>

<main class="wrap">

  <section id="question">
    <h2>The Business Question</h2>
    <div class="card">
      <p>Can we predict customer churn more accurately than with a single decision tree?</p>
    </div>
  </section>

  <section id="what-i-did">
    <h2>What I Did</h2>
    <div class="card">
      <p>I trained a random forest: hundreds of decision trees that each vote, and the majority wins.</p>
    </div>
  </section>

  <section id="what-i-found">
    <h2>What I Found</h2>
    <div class="card">
      <p>The forest was more accurate on new customers than one tree, because the trees' mistakes cancel out.</p>
    </div>
  </section>

  <section id="why-it-matters">
    <h2>Why It Matters</h2>
    <div class="card">
      <p>Better predictions mean the company calls the right customers and wastes less money.</p>
    </div>
  </section>

  <section id="tools">
    <h2>Tools</h2>
    <div class="card">
      <ul class="tags">
        <li>Python</li><li>scikit-learn (RandomForestClassifier)</li>
      </ul>
    </div>
  </section>

  <section id="back-link">
    <a class="btn" href="../index.html">← Back to my portfolio</a>
  </section>

</main>

<footer>© Nilsa Rivera</footer>

</body>
</html>
