# fitnessforlife
FitnessForLife — an AI-powered workout and fitness web app
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#08111f">
  <title>FitnessForLife — AI Fitness Coach</title>
  <meta name="description" content="Personal workouts, strength training, and progress tracking with FitnessForLife.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="topbar">
    <a class="brand" href="#"><span class="brand-mark">F</span><span>FITNESS<span>FORLIFE</span></span></a>
    <nav class="desktop-nav" aria-label="Primary">
      <a class="active" href="#dashboard">Dashboard</a>
      <a href="#workouts">Workouts</a>
      <a href="#progress">Progress</a>
      <a href="#coach">AI Coach</a>
    </nav>
    <button class="profile" aria-label="Open profile"><span>JS</span></button>
  </header>

  <main>
    <section class="hero" id="dashboard">
      <div>
        <p class="eyebrow"><span></span> MONDAY, 4 DECEMBER</p>
        <h1>Welcome back, <em>Jordan.</em></h1>
        <p class="hero-copy">Ready to build strength today?</p>
      </div>
      <button class="start-button" id="startWorkout"><span>▶</span> Start workout</button>
    </section>

    <section class="stats-grid" aria-label="Weekly statistics">
      <article class="stat-card">
        <div class="stat-icon blue">↗</div><div><p>Workouts</p><strong>4 <small>/ 5</small></strong></div>
        <div class="ring" style="--value:80"><span>80%</span></div>
      </article>
      <article class="stat-card">
        <div class="stat-icon orange">⏱</div><div><p>Active time</p><strong>3h <small>42m</small></strong></div>
        <div class="mini-bars" aria-hidden="true"><i></i><i></i><i></i><i></i><i></i><i></i><i></i></div>
      </article>
      <article class="stat-card">
        <div class="stat-icon red">♨</div><div><p>Calories</p><strong>2,840 <small>kcal</small></strong></div>
        <span class="trend">+12%</span>
      </article>
    </section>

    <section class="content-grid">
      <div class="main-column">
        <article class="panel recommended" id="workouts">
          <div class="panel-heading"><div><p class="eyebrow">TODAY'S PLAN</p><h2>Recommended workout</h2></div><a href="#">View all <span>→</span></a></div>
          <div class="workout-card">
            <div class="workout-art">
              <div class="exercise-figure" aria-hidden="true"><span class="head"></span><span class="body"></span><span class="arm left"></span><span class="arm right"></span><span class="leg left"></span><span class="leg right"></span></div>
              <span class="level">INTERMEDIATE</span>
            </div>
            <div class="workout-info">
              <p class="workout-type">UPPER BODY • STRENGTH</p>
              <h3>Push &amp; Pull Power</h3>
              <div class="workout-meta"><span>◷ 45 min</span><span>◆ 8 exercises</span><span>⌁ 320 kcal</span></div>
              <button class="begin-button" id="beginWorkout">Begin workout <span>→</span></button>
            </div>
          </div>
        </article>

        <article class="panel progress-panel" id="progress">
          <div class="panel-heading"><div><p class="eyebrow">PERFORMANCE</p><h2>Weekly progress</h2></div><select aria-label="Progress range"><option>This week</option><option>Last week</option></select></div>
          <div class="chart"><div class="chart-lines"><i></i><i></i><i></i><i></i></div><div class="chart-bars"><span style="--h:46%"><b>Mon</b></span><span style="--h:68%"><b>Tue</b></span><span style="--h:58%"><b>Wed</b></span><span class="current" style="--h:82%"><b>Thu</b></span><span style="--h:35%"><b>Fri</b></span><span style="--h:55%"><b>Sat</b></span><span style="--h:25%"><b>Sun</b></span></div></div>
        </article>
      </div>

      <aside class="side-column" id="coach">
        <article class="panel ai-card">
          <div class="ai-heading"><span class="ai-icon">✦</span><div><p>AI COACH</p><h2>Daily insight</h2></div></div>
          <p>Your recovery score is <strong>excellent</strong>. It's a great day for an intense session.</p>
          <div class="score-row"><span>Recovery</span><strong>92%</strong></div><div class="score-track"><i></i></div>
          <button id="askCoach">Ask your coach <span>→</span></button>
        </article>

        <article class="panel streak-card">
          <div class="streak-top"><div><p>CURRENT STREAK</p><h2>12 <small>days</small></h2></div><span>🔥</span></div>
          <div class="week"><span>M<i>✓</i></span><span>T<i>✓</i></span><span>W<i>✓</i></span><span>T<i>✓</i></span><span>F<i>✓</i></span><span>S<i></i></span><span>S<i></i></span></div>
        </article>
      </aside>
    </section>
  </main>

  <nav class="mobile-nav" aria-label="Mobile navigation"><a class="active" href="#dashboard">⌂<span>Home</span></a><a href="#workouts">◫<span>Workouts</span></a><a href="#progress">⌁<span>Progress</span></a><a href="#coach">���<span>Coach</span></a></nav>
  <div class="toast" id="toast" role="status">Workout started — let's go!</div>
  <script src="script.js"></script>
</body>
</html>
