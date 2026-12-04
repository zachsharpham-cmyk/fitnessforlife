!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FitnessForLife | 100% Free AI Workout & Wellness Platform</title>
<style>
  :root {
    --bg-primary: #0b0f17;
    --bg-secondary: #131a26;
    --bg-card: #192233;
    --accent: #10b981;
    --accent-hover: #059669;
    --accent-glow: rgba(16, 185, 129, 0.25);
    --text-main: #f8fafc;
    --text-muted: #94a3b8;
    --border: #26334a;
  }

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  }

  body {
    background-color: var(--bg-primary);
    color: var(--text-main);
    line-height: 1.6;
    overflow-x: hidden;
  }

  header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1.25rem 6%;
    background: rgba(11, 15, 23, 0.9);
    backdrop-filter: blur(10px);
    position: sticky;
    top: 0;
    z-index: 100;
    border-bottom: 1px solid var(--border);
  }

  .logo {
    display: flex;
    align-items: center;
    gap: 0.6rem;
    font-size: 1.45rem;
    font-weight: 800;
    letter-spacing: -0.5px;
    color: var(--text-main);
    text-decoration: none;
  }

  .logo span {
    color: var(--accent);
  }

  .badge-ai {
    background: rgba(16, 185, 129, 0.15);
    color: var(--accent);
    border: 1px solid rgba(16, 185, 129, 0.4);
    font-size: 0.72rem;
    font-weight: 700;
    padding: 0.18rem 0.5rem;
    border-radius: 6px;
    letter-spacing: 0.5px;
    text-transform: uppercase;
  }

  nav {
    display: flex;
    gap: 2rem;
    align-items: center;
  }

  nav a {
    color: var(--text-muted);
    text-decoration: none;
    font-size: 0.95rem;
    font-weight: 500;
    transition: color 0.2s;
  }

  nav a:hover {
    color: var(--text-main);
  }

  .btn {
    background: var(--accent);
    color: #041d15;
    padding: 0.65rem 1.35rem;
    border-radius: 8px;
    font-weight: 700;
    text-decoration: none;
    font-size: 0.95rem;
    border: none;
    cursor: pointer;
    transition: all 0.2s ease;
    display: inline-block;
  }

  .btn:hover {
    background: var(--accent-hover);
    color: #ffffff;
    box-shadow: 0 0 20px var(--accent-glow);
    transform: translateY(-1px);
  }

  .btn-outline {
    background: transparent;
    border: 1px solid var(--border);
    color: var(--text-main);
  }

  .btn-outline:hover {
    background: var(--bg-card);
    border-color: var(--accent);
    color: var(--text-main);
    box-shadow: none;
  }

  .hero {
    padding: 5.5rem 6% 4.5rem;
    text-align: center;
    max-width: 920px;
    margin: 0 auto;
  }

  .pill {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    background: var(--bg-card);
    border: 1px solid var(--border);
    padding: 0.4rem 1rem;
    border-radius: 999px;
    font-size: 0.85rem;
    color: var(--accent);
    font-weight: 600;
    margin-bottom: 1.5rem;
  }

  .hero h1 {
    font-size: clamp(2.4rem, 5vw, 3.8rem);
    font-weight: 800;
    line-height: 1.15;
    letter-spacing: -1px;
    margin-bottom: 1.25rem;
  }

  .hero h1 span {
    background: linear-gradient(90deg, #10b981, #34d399);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }

  .hero p {
    font-size: 1.15rem;
    color: var(--text-muted);
    max-width: 660px;
    margin: 0 auto 2.25rem;
  }

  .hero-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
  }

  .free-banner {
    display: flex;
    justify-content: center;
    gap: 2.5rem;
    flex-wrap: wrap;
    padding: 1.5rem 6%;
    background: var(--bg-secondary);
    border-top: 1px solid var(--border);
    border-bottom: 1px solid var(--border);
    font-size: 0.95rem;
    color: var(--text-muted);
  }

  .free-item {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-weight: 600;
    color: var(--text-main);
  }

  .free-item span {
    color: var(--accent);
    font-weight: 800;
  }

  .section {
    padding: 5rem 6%;
    max-width: 1200px;
    margin: 0 auto;
  }

  .section-header {
    text-align: center;
    margin-bottom: 3.5rem;
  }

  .section-header h2 {
    font-size: 2.1rem;
    font-weight: 700;
    margin-bottom: 0.75rem;
  }

  .section-header p {
    color: var(--text-muted);
    max-width: 600px;
    margin: 0 auto;
  }

  .grid-3 {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
    gap: 1.75rem;
  }

  .card {
    background: var(--bg-card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 2rem;
    transition: transform 0.2s, border-color 0.2s;
  }

  .card:hover {
    transform: translateY(-4px);
    border-color: var(--accent);
  }

  .icon-box {
    width: 46px;
    height: 46px;
    border-radius: 10px;
    background: rgba(16, 185, 129, 0.12);
    color: var(--accent);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.35rem;
    font-weight: 700;
    margin-bottom: 1.25rem;
  }

  .card h3 {
    font-size: 1.2rem;
    margin-bottom: 0.65rem;
  }

  .card p {
    color: var(--text-muted);
    font-size: 0.95rem;
  }

  .ai-engine-wrapper {
    background: var(--bg-secondary);
    border: 1px solid var(--border);
    border-radius: 18px;
    padding: 2.5rem;
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
  }

  .engine-grid {
    display: grid;
    grid-template-columns: 1fr 1.35fr;
    gap: 2.5rem;
    align-items: start;
  }

  @media (max-width: 860px) {
    .engine-grid {
      grid-template-columns: 1fr;
    }
    nav a.hide-mobile {
      display: none;
    }
  }

  .form-group {
    margin-bottom: 1.25rem;
  }

  .form-group label {
    display: block;
    font-size: 0.88rem;
    font-weight: 600;
    color: var(--text-muted);
    margin-bottom: 0.45rem;
  }

  select {
    width: 100%;
    padding: 0.75rem 1rem;
    border-radius: 8px;
    background: var(--bg-card);
    border: 1px solid var(--border);
    color: var(--text-main);
    font-size: 0.95rem;
    outline: none;
  }

  select:focus {
    border-color: var(--accent);
  }

  .output-box {
    background: var(--bg-primary);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 1.75rem;
    min-height: 330px;
  }

  .output-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-bottom: 1rem;
    margin-bottom: 1.25rem;
    border-bottom: 1px solid var(--border);
  }

  .output-title {
    font-weight: 700;
    font-size: 1.1rem;
    color: var(--accent);
  }

  .workout-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 0.85rem;
  }

  .workout-item {
    background: var(--bg-card);
    padding: 0.95rem 1.15rem;
    border-radius: 8px;
    border-left: 3px solid var(--accent);
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 1rem;
  }

  .workout-item strong {
    display: block;
    font-size: 0.98rem;
  }

  .workout-item small {
    color: var(--text-muted);
    font-size: 0.83rem;
  }

  .sets-badge {
    background: rgba(16, 185, 129, 0.14);
    color: var(--accent);
    padding: 0.3rem 0.65rem;
    border-radius: 6px;
    font-size: 0.82rem;
    font-weight: 700;
    white-space: nowrap;
  }

  .ai-note {
    margin-top: 1.25rem;
    padding: 0.85rem 1rem;
    background: rgba(16, 185, 129, 0.08);
    border: 1px solid rgba(16, 185, 129, 0.25);
    border-radius: 8px;
    font-size: 0.88rem;
    color: #cbd5e1;
  }

  .pledge-box {
    background: linear-gradient(135deg, #131a26 0%, #0f2922 100%);
    border: 1px solid rgba(16, 185, 129, 0.35);
    border-radius: 18px;
    padding: 3.25rem 2rem;
    text-align: center;
  }

  .pledge-box h2 {
    font-size: 2rem;
    margin-bottom: 0.85rem;
  }

  .pledge-box p {
    color: var(--text-muted);
    max-width: 620px;
    margin: 0 auto 2rem;
    font-size: 1.05rem;
  }

  footer {
    border-top: 1px solid var(--border);
    padding: 2.5rem 6%;
    text-align: center;
    color: var(--text-muted);
    font-size: 0.88rem;
  }

  .disclaimer {
    margin-top: 0.75rem;
    font-size: 0.8rem;
    color: #64748b;
  }
</style>
</head>
<body>

<header>
  <a href="#" class="logo">
    Fitness<span>ForLife</span>
    <span class="badge-ai">AI Powered</span>
  </a>
  <nav>
    <a href="#features" class="hide-mobile">Features</a>
    <a href="#ai-coach" class="hide-mobile">AI Workout Engine</a>
    <a href="#open-access" class="hide-mobile">100% Free</a>
    <a href="#ai-coach" class="btn">Launch AI Coach</a>
  </nav>
</header>

<section class="hero">
  <div class="pill">Forever Free • No Subscriptions • No Paywalls</div>
  <h1>Intelligent Fitness Coaching, <span>Completely Free for Life.</span></h1>
  <p>FitnessForLife uses adaptive artificial intelligence to build personalized strength, cardio, and longevity routines tailored to your body, schedule, and equipment—at zero cost.</p>
  <div class="hero-actions">
    <a href="#ai-coach" class="btn">Build Your Workout Now</a>
    <a href="#features" class="btn btn-outline">Explore AI Features</a>
  </div>
</section>

<div class="free-banner">
  <div class="free-item"><span>✓</span> $0 Forever</div>
  <div class="free-item"><span>✓</span> No Credit Card Needed</div>
  <div class="free-item"><span>✓</span> Unlimited AI Workouts</div>
  <div class="free-item"><span>✓</span> Full Feature Access</div>
</div>

<section id="features" class="section">
  <div class="section-header">
    <h2>Built for Lifelong Health & Progress</h2>
    <p>Every tool inside FitnessForLife is unlocked from day one to help you stay consistent year after year.</p>
  </div>
  <div class="grid-3">
    <div class="card">
      <div class="icon-box">AI</div>
      <h3>Adaptive Routine Engine</h3>
      <p>Our AI calibrates sets, reps, and rest intervals based on your current fitness level, available gear, and time window.</p>
    </div>
    <div class="card">
      <div class="icon-box">⚡</div>
      <h3>Smart Recovery & Pacing</h3>
      <p>Prevent burnout and plateaus with balanced training splits designed around sustainable, long-term joint and heart health.</p>
    </div>
    <div class="card">
      <div class="icon-box">∞</div>
      <h3>Unrestricted Access</h3>
      <p>No locked tiers, hidden fees, or expiring passes. Every workout generator and coaching insight remains 100% free.</p>
    </div>
  </div>
</section>

<section id="ai-coach" class="section">
  <div class="section-header">
    <h2>FitnessForLife AI Workout Engine</h2>
    <p>Select your preferences below to generate an instant, science-backed session.</p>
  </div>

  <div class="ai-engine-wrapper">
    <div class="engine-grid">
      <div>
        <div class="form-group">
          <label for="goal">Primary Fitness Goal</label>
          <select id="goal">
            <option value="strength">Build Strength & Muscle</option>
            <option value="fatloss">Fat Loss & Conditioning</option>
            <option value="longevity">Mobility, Core & Longevity</option>
            <option value="endurance">Cardio & Stamina</option>
          </select>
        </div>

        <div class="form-group">
          <label for="level">Experience Level</label>
          <select id="level">
            <option value="beginner">Beginner (0–6 months)</option>
            <option value="intermediate" selected>Intermediate (6–24 months)</option>
            <option value="advanced">Advanced (2+ years)</option>
          </select>
        </div>

        <div class="form-group">
          <label for="equipment">Available Equipment</label>
          <select id="equipment">
            <option value="bodyweight">Bodyweight Only (Home)</option>
            <option value="dumbbells" selected>Dumbbells & Bench</option>
            <option value="fullgym">Full Commercial Gym</option>
          </select>
        </div>

        <div class="form-group">
          <label for="duration">Session Duration</label>
          <select id="duration">
            <option value="20">20 Minutes (Express)</option>
            <option value="40" selected>40 Minutes (Standard)</option>
            <option value="60">60 Minutes (Full Session)</option>
          </select>
        </div>

        <button class="btn" style="width: 100%; margin-top: 0.5rem;" onclick="generateWorkout()">Generate AI Workout</button>
      </div>

      <div class="output-box" id="outputBox">
        <div class="output-header">
          <span class="output-title" id="planTitle">AI Custom Session • 40 Min</span>
          <span class="badge-ai" id="planTag">Intermediate</span>
        </div>
        <ul class="workout-list" id="workoutList"></ul>
        <div class="ai-note" id="aiNote"></div>
      </div>
    </div>
  </div>
</section>

<section id="open-access" class="section">
  <div class="pledge-box">
    <h2>Fitness Should Belong to Everyone</h2>
    <p>FitnessForLife is built on a simple promise: no subscription traps, no feature gates, and no charges. Use our AI tools as often as you like to build a healthier future.</p>
    <a href="#ai-coach" class="btn">Start Your Free Session</a>
  </div>
</section>

<footer>
  <p><strong>FitnessForLife AI</strong> — Free Intelligent Fitness & Wellness Platform</p>
  <p class="disclaimer">This is for informational purposes only. For medical advice or diagnosis, consult a professional. AI responses may include mistakes.</p>
</footer>

<script>
  const workoutDatabase = {
    strength: {
      bodyweight: [
        { name: "Tempo Push-Ups", detail: "3-second eccentric lowering, full lockout", sets: "4 × 10–15" },
        { name: "Bulgarian Split Squats", detail: "Rear foot elevated on chair or couch", sets: "4 × 10 / leg" },
        { name: "Pike Shoulder Presses", detail: "Hips high, control bottom position", sets: "3 × 8–12" },
        { name: "Single-Leg Glute Bridges", detail: "2-second squeeze at top", sets: "3 × 12 / leg" },
        { name: "Hollow Body Hold", detail: "Lower back pressed firmly into floor", sets: "3 × 35 sec" }
      ],
      dumbbells: [
        { name: "Dumbbell Goblet Squats", detail: "Keep torso upright, full depth", sets: "4 × 10–12" },
        { name: "Flat Dumbbell Bench Press", detail: "Controlled descent, explosive press", sets: "4 × 8–10" },
        { name: "One-Arm Dumbbell Rows", detail: "Pull elbow toward hip, pause at top", sets: "4 × 10 / arm" },
        { name: "Dumbbell Romanian Deadlifts", detail: "Hinge at hips, feel hamstring stretch", sets: "3 × 10–12" },
        { name: "Seated Overhead Dumbbell Press", detail: "Brace core, avoid arching lower back", sets: "3 × 10" }
      ],
      fullgym: [
        { name: "Barbell Back Squats", detail: "Brace core, drive evenly through mid-foot", sets: "4 × 6–8" },
        { name: "Incline Dumbbell Press", detail: "30-degree bench angle for upper chest", sets: "4 × 8–10" },
        { name: "Lat Pulldowns (Neutral Grip)", detail: "Drive elbows down, full stretch at top", sets: "4 × 10–12" },
        { name: "Romanian Deadlifts", detail: "Keep bar close to legs, neutral spine", sets: "3 × 8–10" },
        { name: "Cable Face Pulls", detail: "External rotation at peak contraction", sets: "3 × 15" }
      ]
    },
    fatloss: {
      bodyweight: [
        { name: "Squat to Reverse Lunge Complex", detail: "Continuous smooth transitions", sets: "4 × 45 sec" },
        { name: "Mountain Climbers", detail: "Fast knee drive, steady shoulder plank", sets: "4 × 40 sec" },
        { name: "Burpee Step-Back or Jump", detail: "Maintain brisk, sustainable pace", sets: "4 × 12 reps" },
        { name: "Plank Shoulder Taps", detail: "Minimize hip sway throughout", sets: "3 × 40 sec" },
        { name: "Jumping Jacks / High Knees", detail: "Light on balls of feet", sets: "3 × 45 sec" }
      ],
      dumbbells: [
        { name: "Dumbbell Thrusters", detail: "Front squat straight into overhead press", sets: "4 × 12 reps" },
        { name: "Renegade Rows", detail: "Wide foot stance for core stability", sets: "4 × 8 / arm" },
        { name: "Dumbbell Swings", detail: "Explosive hip hinge, chest height", sets: "4 × 15 reps" },
        { name: "Walking Dumbbell Lunges", detail: "Long stride, upright posture", sets: "3 × 20 steps" },
        { name: "Russian Twists with Dumbbell", detail: "Rotate ribcage smoothly side to side", sets: "3 × 30 sec" }
      ],
      fullgym: [
        { name: "Kettlebell / Dumbbell Goblet Thrusters", detail: "High metabolic demand full-body move", sets: "4 × 12 reps" },
        { name: "Rowing Ergometer Sprints", detail: "Strong leg drive, 30s hard / 30s easy", sets: "5 rounds" },
        { name: "Sled Push or Incline Treadmill Walk", detail: "Steady power output", sets: "4 × 45 sec" },
        { name: "Cable Woodchoppers", detail: "Explosive rotational core power", sets: "3 × 12 / side" },
        { name: "Battle Ropes Alternating Waves", detail: "Athletic quarter-squat stance", sets: "4 × 30 sec" }
      ]
    },
    longevity: {
      bodyweight: [
        { name: "World's Greatest Stretch", detail: "Deep lunge with thoracic rotation", sets: "3 × 5 / side" },
        { name: "Cat-Cow & Bird-Dog Flow", detail: "Slow breath-synced spinal mobility", sets: "3 × 8 / side" },
        { name: "90/90 Hip Switches", detail: "Controlled internal & external hip rotation", sets: "3 × 10 reps" },
        { name: "Side Plank with Reach-Through", detail: "Strengthen obliques & shoulder stability", sets: "3 × 30s / side" },
        { name: "Slow Tempo Bodyweight Squats", detail: "4 seconds down, 2-second pause", sets: "3 × 10 reps" }
      ],
      dumbbells: [
        { name: "Suitcase Carries", detail: "Single dumbbell walk, resist lateral tilt", sets: "4 × 30m / side" },
        { name: "Light Goblet Squat Pry", detail: "Hold bottom squat, gently open hips", sets: "3 × 30 sec" },
        { name: "Single-Leg Dumbbell RDL", detail: "Focus on ankle stability & balance", sets: "3 × 8 / leg" },
        { name: "Half-Kneeling Halo", detail: "Circle light dumbbell around head", sets: "3 × 8 / dir" },
        { name: "Dead Bug with Dumbbell Press", detail: "Opposite leg extend while holding weight", sets: "3 × 10 / side" }
      ],
      fullgym: [
        { name: "Farmer's Carries", detail: "Heavy grip, tall posture, steady breathing", sets: "4 × 35 meters" },
        { name: "Cable Pallof Press", detail: "Anti-rotation core stability hold", sets: "3 × 12 / side" },
        { name: "Assisted Deep Squat Hold", detail: "Hold rack post to decompress spine & hips", sets: "3 × 40 sec" },
        { name: "Chest-Supported Machine Row", detail: "Zero lower-back strain, upper back focus", sets: "3 × 12 reps" },
        { name: "Sled Backward Drag", detail: "Knee-friendly quad & tendon resilience", sets: "4 × 30 meters" }
      ]
    },
    endurance: {
      bodyweight: [
        { name: "Low-Impact Shadow Boxing", detail: "Continuous rhythmic footwork & punches", sets: "4 × 2 min" },
        { name: "Step-Ups (Stairs or Sturdy Box)", detail: "Steady aerobic cadence", sets: "4 × 90 sec" },
        { name: "Inchworm to Plank Walkouts", detail: "Full-body stamina & hamstring stretch", sets: "3 × 10 reps" },
        { name: "Alternating Reverse Lunges", detail: "Smooth, uninterrupted tempo", sets: "3 × 60 sec" },
        { name: "Flutter Kicks", detail: "Controlled breathing, braced core", sets: "3 × 45 sec" }
      ],
      dumbbells: [
        { name: "Dumbbell Clean & Press", detail: "Rhythmic full-body conditioning", sets: "4 × 12 reps" },
        { name: "Alternating Dumbbell Snatch", detail: "Explosive hip drive, switch hands cleanly", sets: "4 × 14 reps" },
        { name: "Dumbbell Step-Ups", detail: "Moderate weight, steady aerobic pace", sets: "3 × 12 / leg" },
        { name: "Farmer's March in Place", detail: "High knee march holding dumbbells", sets: "3 × 45 sec" },
        { name: "Plank Pull-Throughs", detail: "Drag dumbbell across under torso", sets: "3 × 16 reps" }
      ],
      fullgym: [
        { name: "Zone 2 Rowing or Cycling", detail: "Conversational aerobic pace (65–75% max HR)", sets: "1 × 15 min" },
        { name: "SkiErg or AirBike Intervals", detail: "40 sec strong effort, 20 sec easy spin", sets: "6 rounds" },
        { name: "Dumbbell Box Step-Overs", detail: "Consistent breathing rhythm", sets: "3 × 16 reps" },
        { name: "Kettlebell Farmer's Walk", detail: "Build postural endurance under load", sets: "3 × 45 meters" },
        { name: "Incline Walk Cool-Down", detail: "Gradually lower heart rate", sets: "1 × 5 min" }
      ]
    }
  };

  function generateWorkout() {
    const goal = document.getElementById("goal").value;
    const level = document.getElementById("level").value;
    const equipment = document.getElementById("equipment").value;
    const duration = document.getElementById("duration").value;

    const allMoves = workoutDatabase[goal][equipment];
    let count = duration === "20" ? 3 : duration === "40" ? 4 : 5;
    const selectedMoves = allMoves.slice(0, count);

    const restMap = {
      beginner: "75–90s rest between sets. Focus on smooth form over speed.",
      intermediate: "60s rest between sets. Aim for 1–2 reps left in reserve.",
      advanced: "45–60s rest between sets. Maintain strict tempo and high intensity."
    };

    const goalLabels = {
      strength: "Strength & Muscle",
      fatloss: "Fat Loss & Conditioning",
      longevity: "Mobility & Longevity",
      endurance: "Cardio & Stamina"
    };

    document.getElementById("planTitle").textContent = `${goalLabels[goal]} • ${duration} Min`;
    document.getElementById("planTag").textContent = level.charAt(0).toUpperCase() + level.slice(1);

    const listEl = document.getElementById("workoutList");
    listEl.innerHTML = "";

    selectedMoves.forEach((item, index) => {
      const li = document.createElement("li");
      li.className = "workout-item";
      li.innerHTML = `
        <div>
          <strong>${index + 1}. ${item.name}</strong>
          <small>${item.detail}</small>
        </div>
        <span class="sets-badge">${item.sets}</span>
      `;
      listEl.appendChild(li);
    });

    document.getElementById("aiNote").innerHTML = `<strong>AI Coach Note:</strong> Start with a 3-minute dynamic warm-up. ${restMap[level]}`;
  }

  generateWorkout();
</script>
</body>
</html>
