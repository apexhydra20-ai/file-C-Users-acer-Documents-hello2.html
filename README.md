<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>AccuHealth Pro — HTML Edition</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  :root{
    --bg:#f9fafc; --text:#222; --muted:#666;
    --panel:#ffffff; --line:#e6e8eb;
    --accent1:#4A90E2; --accent2:#50E3C2; --accent3:#7B4397;
    --good:#50E3C2; --warn:#F5A623; --deep:#7B4397;
    --radius:14px; --gap:18px;
    --h1:30px; --h2:26px; --h3:22px; --body:18px;
  }
  *{box-sizing:border-box}
  body{margin:0; font-family:"Segoe UI", Roboto, system-ui; background:var(--bg); color:var(--text);}
  .app{display:grid; grid-template-rows:auto 1fr auto; min-height:100vh;}

  /* Header */
  .app-header{
    background:linear-gradient(to right,var(--accent1),var(--accent2),var(--accent3));
    color:#fff; padding:20px 22px; font-size:var(--h1); font-weight:700;
    display:flex; align-items:center; gap:12px;
    box-shadow:0 8px 24px rgba(0,0,0,.12);
  }
  .emoji3d{
    text-shadow:0 1px 0 rgba(0,0,0,.15),0 2px 0 rgba(0,0,0,.12),0 3px 0 rgba(0,0,0,.10),0 4px 0 rgba(0,0,0,.08);
    filter:saturate(1.15);
  }

  /* Body: sidebar + content */
  .app-body{display:grid; grid-template-columns:280px 1fr; min-height:calc(100vh - 96px);}
  .sidebar{
    background:var(--panel); border-right:1px solid var(--line); padding:18px;
  }
  .navbtn{
    width:100%; padding:14px 12px; margin-bottom:12px; border:1px solid var(--line);
    border-radius:10px; background:#fff; color:var(--text); font-size:var(--body); text-align:left; cursor:pointer;
    display:flex; align-items:center; gap:10px; transition:all .2s;
  }
  .navbtn:hover{ background:#EAF6FF; border-color:#CCE7FF; transform:translateY(-1px); }

  .content{ padding:24px; }
  .section-title{ font-size:var(--h1); margin:0 0 14px; display:flex; align-items:center; gap:10px; }
  .muted{ color:var(--muted); }

  /* Cards & grids */
  .card{ background:var(--panel); border:1px solid var(--line); border-radius:var(--radius); padding:18px;
         box-shadow:0 8px 24px rgba(0,0,0,.08); }
  .card-grid{ display:grid; grid-template-columns:repeat(auto-fit,minmax(240px,1fr)); gap:18px; }
  .pill{ font-size:var(--h3); color:#fff; padding:14px; border-radius:12px; margin-bottom:12px; box-shadow:0 6px 16px rgba(0,0,0,.12); }

  /* Forms */
  label{ display:block; font-size:var(--body); margin-bottom:6px; color:var(--muted); }
  input, select, textarea{ width:100%; font-size:var(--body); padding:10px 12px; border:1px solid var(--line); border-radius:10px; background:#fff; }
  textarea{ min-height:120px; resize:vertical; }
  .form-row{ display:grid; grid-template-columns:repeat(2,minmax(220px,1fr)); gap:14px; }
  .btn{
    font-size:18px; padding:10px 16px; border-radius:10px; border:1px solid transparent; cursor:pointer;
  }
  .btn-primary{
    background:linear-gradient(to right,#4A90E2,#7B4397); color:#fff; box-shadow:0 6px 16px rgba(74,144,226,.25);
  }
  .btn-primary:hover{ filter:brightness(1.05); }
  .btn-ghost{ background:#fff; border-color:var(--line); }

  /* Lists */
  .listGrid{ display:grid; grid-template-columns:repeat(2,minmax(220px,1fr)); gap:10px; max-height:420px; overflow:auto; margin:10px 0; }
  .listGrid label{ font-size:var(--body); }

  /* Footer */
  .app-footer{ background:#f1f3f6; border-top:1px solid var(--line); padding:14px 18px; font-size:var(--body); text-align:center; color:#333; }
  pre{ white-space:pre-wrap; font-size:var(--body); line-height:1.5; }
</style>
</head>
<body>
<div class="app">
  <!-- Header -->
  <header class="app-header">
    <span class="emoji3d">💙</span>
    <span>AccuHealth Pro — Your Smart Health Companion</span>
  </header>

  <!-- Body -->
  <div class="app-body">
    <!-- Sidebar -->
    <aside class="sidebar">
      <button class="navbtn" data-view="dashboard"><span class="emoji3d">📊</span> Dashboard</button>
      <button class="navbtn" data-view="hydration"><span class="emoji3d">💧</span> Hydration</button>
      <button class="navbtn" data-view="sleep"><span class="emoji3d">😴</span> Sleep</button>
      <button class="navbtn" data-view="nutrition"><span class="emoji3d">🍎</span> Nutrition</button>
      <button class="navbtn" data-view="mood"><span class="emoji3d">🙂</span> Mood</button>
      <button class="navbtn" data-view="diseases"><span class="emoji3d">🩺</span> Diseases</button>
      <button class="navbtn" data-view="settings"><span class="emoji3d">⚙️</span> Settings</button>
      <button class="navbtn" data-view="report"><span class="emoji3d">📘</span> Overall Report</button>
    </aside>

    <!-- Main content -->
    <main class="content" id="view"></main>
  </div>

  <!-- Footer -->
  <footer class="app-footer" id="footer">Your health, your power ✨ | Professional UI mode</footer>
</div>

<script>
  // ===== Model (mirrors Java Model + age) =====
  const Model = {
    age: 18,
    waterMl: 1800,
    sleepHours: 7.5,
    calories: 1600,
    protein: 60, carbs: 180, fat: 50,
    mood: "😊 Happy",
    diseases: [],
    darkMode: false,
    dailyWaterGoal: 2000,
    dailyCalGoal: 1800
  };

  // ===== Helpers =====
  const clamp = (v, lo, hi) => Math.max(lo, Math.min(hi, v));
  const parseIntSafe = (s, def=0) => { const n = parseInt(String(s).trim(),10); return Number.isFinite(n)?n:def; };
  const parseFloatSafe = (s, def=0) => { const n = parseFloat(String(s).trim()); return Number.isFinite(n)?n:def; };
  function toast(msg){ document.getElementById('footer').textContent = msg; }

  // Age tiers
  const ageTier = (age)=>{
    if(age < 18) return 'child';
    if(age < 40) return 'adult';
    if(age < 60) return 'mid';
    return 'senior';
  };

  // ===== Disease library: detailed diet & routine (general guidance, non-medical) =====
  // You can expand or refine these texts. They’re written to feel realistic and actionable.
  const DiseasePlans = {
    "Diabetes": {
      diet: {
        child:  "• Balanced plate: chapati/rice + dal + sabzi + salad.\n• Limit sugary snacks; prefer fruit portions (banana/apple).\n• Milk/curd for calcium; nuts (almonds/walnuts) in small amounts.\n• Whole grains (oats, millets) over refined flour.\n• Hydration: water + buttermilk.",
        adult:  "• Mediterranean style: whole grains, legumes, leafy greens, colorful veggies.\n• Lean protein (dal, eggs, fish/chicken if non‑veg), healthy fats (olive/mustard oil).\n• Low GI carbs; avoid refined sugar, sweetened drinks.\n• Small frequent meals; portion control.\n• Hydration + fiber (salads, sprouts).",
        mid:    "• High fiber (millets, oats), lean protein, controlled carbs.\n• Breakfast with protein (eggs/dal cheela), lunch/dinner balanced.\n• Avoid late‑night meals; limit sweets.\n• Include cinnamon/turmeric in cooking.\n• Monitor sugar; consistent meal timings.",
        senior: "• Soft, easy‑to‑digest meals; small portions.\n• Controlled carbs; dal/curd for protein.\n• Hydration; avoid heavy fried foods.\n• Low salt + healthy oils; fruit portions.\n• Early dinner; simple soups."
      },
      routine: {
        child:  "• Play/sports daily; short walks.\n• Fixed meal times; 8–9h sleep.\n• Simple breathing exercises.",
        adult:  "• 30 min walk after meals; light strength 3x/week.\n• Stress breaks; 7–8h sleep.\n• Track sugar; consistent routine.",
        mid:    "• Post‑meal walks; light strength; early dinner.\n• Monitor sugar; keep routine steady.\n• Relaxation (meditation/journaling).",
        senior: "• Gentle walk; balance exercises.\n• Fixed meals; 7–8h sleep.\n• Calm evenings; avoid late dinners."
      }
    },

    "Hypertension": {
      diet: {
        child:  "• Low‑salt home food; fruits/veggies daily.\n• Avoid packaged chips/instant noodles.\n• Hydration; limit sugary drinks.",
        adult:  "• DASH diet: low sodium; fruits/veggies; lean protein; nuts/seeds.\n• Whole grains; avoid processed meats.\n• Limit caffeine; prefer herbal teas.",
        mid:    "• Low salt; high potassium foods (banana, spinach, coconut water).\n• Whole grains; heart‑friendly oils.\n• Avoid pickles/processed snacks.",
        senior: "• Soft, low‑salt meals; easy digestion.\n• Hydration; avoid heavy fried foods.\n• Light soups; early dinner."
      },
      routine: {
        child:  "• Outdoor play; deep breathing.\n• Regular sleep; screen‑time limits.",
        adult:  "• Morning breathing/yoga; 30 min brisk walk.\n• Stress management; fixed sleep.\n• BP checks weekly.",
        mid:    "• Walk + light yoga; evening relaxation.\n• Early dinner; routine BP checks.",
        senior: "• Gentle walk; chair yoga.\n• BP monitoring; calm bedtime routine."
      }
    },

    "Asthma": {
      diet: {
        child:  "• Fruits/veggies; warm fluids.\n• Avoid sulfite‑heavy snacks; cold drinks.\n• Simple home food.",
        adult:  "• Anti‑inflammatory foods; omega‑3 (flax/fish).\n• Warm soups; avoid triggers (dust/spice).\n• Hydration.",
        mid:    "• Balanced meals; avoid cold/spicy triggers.\n• Warm water; easy digestion.",
        senior: "• Soft, warm meals; avoid heavy spices.\n• Hydration; light soups."
      },
      routine: {
        child:  "• Play in clean air; simple breathing.\n• Avoid dusty areas.",
        adult:  "• Breathing exercises (pranayama); light cardio.\n• Avoid pollution; keep inhaler plan (doctor).",
        mid:    "• Controlled breathing; short walks.\n• Avoid dusty environments.",
        senior: "• Gentle breathing; indoor walk.\n• Doctor‑guided plan; calm routine."
      }
    },

    "Obesity": {
      diet: {
        child:  "• Balanced plate; home snacks (roasted chana/sprouts).\n• Limit sugary drinks; fruit over desserts.\n• Hydration.",
        adult:  "• Calorie‑controlled, high fiber; lean protein.\n• Avoid fried/junk; portion control.\n• Early dinner; salads/soups.",
        mid:    "• Whole grains; veggies; protein each meal.\n• Portion control; limit sweets.\n• Hydration; mindful eating.",
        senior: "• Light, frequent meals; high fiber.\n• Hydration; avoid heavy foods.\n• Soft textures if needed."
      },
      routine: {
        child:  "• Daily play/sports; screen‑time limits.\n• Regular sleep.",
        adult:  "• 45 min exercise (cardio+strength); hydration.\n• Sleep discipline; routine tracking.",
        mid:    "• Walk + light strength; stress breaks.\n• Consistent routine; early dinner.",
        senior: "• Gentle walk; balance exercises.\n• Consistent routine; calm evenings."
      }
    },

    "Heart Disease": {
      diet: {
        child:  "• Balanced home food; avoid trans fats.\n• Fruits/veggies daily.",
        adult:  "• Mediterranean: fish, nuts, whole grains, olive oil.\n• Avoid trans fats; limit salt.\n• High fiber salads.",
        mid:    "• Low saturated fat; heart‑friendly oils.\n• Whole grains; legumes; leafy greens.",
        senior: "• Soft heart‑friendly meals; low salt.\n• Hydration; small portions.\n• Light soups."
      },
      routine: {
        child:  "• Active play; regular sleep.",
        adult:  "• 30 min cardio; stress management.\n• Fixed sleep; no smoking/alcohol.",
        mid:    "• Walk; light strength; relaxation.\n• Early dinner; routine checks.",
        senior: "• Gentle walk; breathing.\n• Calm routine; doctor‑guided activity."
      }
    },

    "Fatty Liver": {
      diet: {
        child:  "• Balanced meals; avoid sugary drinks.\n• Fruits/veggies; hydration.",
        adult:  "• Low‑fat, low‑calorie; leafy greens; whole grains.\n• Nuts/seeds; avoid refined carbs.",
        mid:    "• High fiber; hydration; early dinner.\n• Limit sweets; prefer home food.",
        senior: "• Soft, light meals; avoid heavy fried foods.\n• Hydration; soups."
      },
      routine: {
        child:  "• Outdoor play; fixed meals.",
        adult:  "• Morning walk; avoid late‑night meals.\n• Hydration; light evening walk.",
        mid:    "• Walk; routine meals; sleep discipline.\n• Early dinner.",
        senior: "• Gentle walk; early dinner.\n• Calm bedtime; routine checks."
      }
    },

    "IBS": {
      diet: {
        child:  "• Simple meals; avoid trigger snacks.\n• Rice/oats/bananas; hydration.",
        adult:  "• Low‑FODMAP focus; avoid high fermentable carbs.\n• Rice/oats/bananas; gentle fiber.",
        mid:    "• Small frequent meals; hydration.\n• Avoid spicy/fried triggers.",
        senior: "• Soft, easy‑to‑digest meals; hydration.\n• Avoid triggers; soups."
      },
      routine: {
        child:  "• Play; stress‑free routine.",
        adult:  "• Stress reduction; yoga; regular sleep.\n• Calm evenings.",
        mid:    "• Gentle activity; routine meals.\n• Relaxation.",
        senior: "• Short walks; calm routine.\n• Avoid late meals."
      }
    },

    "Arthritis": {
      diet: {
        child:  "• Balanced meals; turmeric milk (home style).",
        adult:  "• Anti‑inflammatory: omega‑3 fish/flax, turmeric, leafy greens.\n• Hydration; limit processed foods.",
        mid:    "• High omega‑3; gentle fiber; hydration.\n• Warm soups; avoid excess sugar.",
        senior: "• Soft meals; anti‑inflammatory spices.\n• Hydration; easy digestion."
      },
      routine: {
        child:  "• Stretch + play.",
        adult:  "• Gentle stretching; warm‑up; avoid long sitting.\n• Short walks.",
        mid:    "• Range‑of‑motion exercises; short walks.\n• Warm compress if needed.",
        senior: "• Chair stretches; warm compress.\n• Easy movement; calm routine."
      }
    },

    "Depression": {
      diet: {
        child:  "• Balanced meals; fruits; regular breakfast.\n• Hydration.",
        adult:  "• Omega‑3, whole grains, vitamin D foods.\n• Limit sugar; prefer home food.",
        mid:    "• Balanced macros; regular meals.\n• Hydration; calming teas.",
        senior: "• Soft balanced meals; easy digestion.\n• Hydration; small portions."
      },
      routine: {
        child:  "• Morning sunlight; play; 8–9h sleep.",
        adult:  "• Morning sunlight; journaling; meditation.\n• 30 min exercise; fixed sleep.",
        mid:    "• Walk; social time; calm evenings.\n• Routine sleep.",
        senior: "• Gentle walk; light hobbies.\n• Regular sleep; calm routine."
      }
    },

    "Anxiety": {
      diet: {
        child:  "• Balanced meals; avoid excess caffeine.\n• Hydration.",
        adult:  "• Whole foods; magnesium‑rich foods (nuts, spinach).\n• Limit caffeine/sugar; calming teas.",
        mid:    "• Balanced meals; hydration; calming teas.\n• Avoid heavy stimulants.",
        senior: "• Soft meals; calming teas; hydration.\n• Easy digestion."
      },
      routine: {
        child:  "• Breathing games; play; regular sleep.",
        adult:  "• Breathing exercises; mindfulness; light cardio.\n• Fixed sleep; evening wind‑down.",
        mid:    "• Walk; relaxation; evening wind‑down.\n• Routine breaks.",
        senior: "• Gentle breathing; calm routine.\n• Early bedtime."
      }
    },

    "Dengue": {
      diet: {
        child:  "• Hydration (water, ORS); soft foods; fruit portions.\n• Avoid NSAIDs (doctor advice).",
        adult:  "• Hydration; light meals; fruits; avoid heavy fried foods.\n• Small frequent meals.",
        mid:    "• Soft, hydrating meals; rest; easy digestion.\n• Soups/khichdi.",
        senior: "• Hydration; soft meals; rest; doctor‑guided plan.\n• Easy digestion."
      },
      routine: {
        child:  "• Rest; hydration; light movement.\n• Monitor symptoms.",
        adult:  "• Rest; hydration; avoid strenuous activity.\n• Gradual return to routine.",
        mid:    "• Rest; hydration; monitor symptoms.\n• Calm routine.",
        senior: "• Rest; hydration; doctor‑guided monitoring.\n• Gentle movement only."
      }
    },

    "Malaria": {
      diet: {
        child:  "• Hydration; soft meals; easy digestion.\n• Fruit portions.",
        adult:  "• Hydration; light meals; avoid heavy spices.\n• Soups/khichdi.",
        mid:    "• Soft, hydrating meals; rest.\n• Easy digestion.",
        senior: "• Hydration; soft meals; rest; easy digestion.\n• Small portions."
      },
      routine: {
        child:  "• Rest; light movement.\n• Monitor fever.",
        adult:  "• Rest; hydration; avoid strain.\n• Gradual activity.",
        mid:    "• Rest; hydration; short walks if able.\n• Calm routine.",
        senior: "• Rest; hydration; doctor‑guided activity.\n• Gentle movement only."
      }
    },

    "COVID-19": {
      diet: {
        child:  "• Hydration; soft meals; fruits; easy digestion.\n• Small frequent meals.",
        adult:  "• Hydration; balanced soft meals; avoid heavy fried foods.\n• Soups/khichdi; fruits.",
        mid:    "• Soft meals; hydration; small frequent meals.\n• Easy digestion.",
        senior: "• Hydration; soft meals; rest; easy digestion.\n• Doctor‑guided plan."
      },
      routine: {
        child:  "• Rest; light breathing; isolation per guidance.\n• Monitor symptoms.",
        adult:  "• Rest; breathing exercises; monitor symptoms.\n• Gradual activity.",
        mid:    "• Rest; hydration; gradual activity.\n• Calm routine.",
        senior: "• Rest; hydration; doctor‑guided monitoring.\n• Gentle movement only."
      }
    }
  };

  const commonDiseases = () => Object.keys(DiseasePlans);

  // ===== View switcher =====
  const view = document.getElementById('view');
  document.querySelectorAll('.navbtn').forEach(btn=>{
    btn.addEventListener('click', ()=> render(btn.dataset.view));
  });

  function render(target){
    if(target === 'dashboard'){
      view.innerHTML = `
        <h2 class="section-title"><span class="emoji3d">📊</span> Dashboard</h2>
        <div class="card">
          <div class="pill" style="background:${'#50E3C2'};"><b>Water:</b> ${Model.waterMl} ml</div>
          <div class="pill" style="background:${'#7B4397'};"><b>Sleep:</b> ${Model.sleepHours.toFixed(1)} h</div>
          <div class="pill" style="background:${'#F5A623'};"><b>Calories:</b> ${Model.calories} kcal</div>
          <div class="pill" style="background:${'#4A90E2'};"><b>Mood:</b> <span class="emoji3d">${Model.mood}</span></div>
          <p class="muted" style="margin-top:8px;">Charts can be added with Chart.js if you want.</p>
        </div>`;
      toast("Dashboard loaded.");
    }

    else if(target === 'hydration'){
      view.innerHTML = `
        <h2 class="section-title"><span class="emoji3d">💧</span> Hydration</h2>
        <div class="card">
          <div class="form-row">
            <div>
              <label>Water (ml):</label>
              <input id="waterField" type="number" value="${Model.waterMl}">
            </div>
            <div>
              <label>Daily water goal (ml):</label>
              <input id="waterGoalField" type="number" value="${Model.dailyWaterGoal}">
            </div>
          </div>
          <div style="margin-top:12px; display:flex; gap:10px;">
            <button id="saveWater" class="btn btn-primary">Save</button>
            <button id="quickAdd" class="btn btn-ghost">+250 ml</button>
          </div>
        </div>`;
      document.getElementById('saveWater').onclick = ()=>{
        Model.waterMl = parseIntSafe(document.getElementById('waterField').value, 0);
        Model.dailyWaterGoal = parseIntSafe(document.getElementById('waterGoalField').value, 2000);
        toast(`Saved water: ${Model.waterMl} ml | Goal: ${Model.dailyWaterGoal} ml`);
      };
      document.getElementById('quickAdd').onclick = ()=>{
        Model.waterMl += 250;
        document.getElementById('waterField').value = Model.waterMl;
        toast(`Added 250 ml → ${Model.waterMl} ml`);
      };
    }

    else if(target === 'sleep'){
      view.innerHTML = `
        <h2 class="section-title"><span class="emoji3d">😴</span> Sleep</h2>
        <div class="card">
          <div class="form-row">
            <div>
              <label>Sleep (hours):</label>
              <input id="sleepField" type="number" step="0.1" value="${Model.sleepHours}">
            </div>
            <div>
              <label>Target sleep (hours):</label>
              <input id="sleepTarget" type="number" step="0.1" value="8.0">
            </div>
          </div>
          <div style="margin-top:12px;">
            <button id="saveSleep" class="btn btn-primary">Save</button>
          </div>
        </div>`;
      document.getElementById('saveSleep').onclick = ()=>{
        Model.sleepHours = parseFloatSafe(document.getElementById('sleepField').value, 0.0);
        toast(`Saved sleep: ${Model.sleepHours.toFixed(1)} h`);
      };
    }

    else if(target === 'nutrition'){
      view.innerHTML = `
        <h2 class="section-title"><span class="emoji3d">🍎</span> Nutrition</h2>
        <div class="card">
          <div class="form-row">
            <div><label>Calories (kcal):</label><input type="number" id="calField" value="${Model.calories}"></div>
            <div><label>Protein (g):</label><input type="number" id="proteinField" value="${Model.protein}"></div>
            <div><label>Carbs (g):</label><input type="number" id="carbsField" value="${Model.carbs}"></div>
            <div><label>Fat (g):</label><input type="number" id="fatField" value="${Model.fat}"></div>
          </div>
          <div style="margin-top:12px;">
            <button id="saveNut" class="btn btn-primary">Save</button>
          </div>
        </div>`;
      document.getElementById('saveNut').onclick = ()=>{
        Model.calories = parseIntSafe(document.getElementById('calField').value,0);
        Model.protein  = parseIntSafe(document.getElementById('proteinField').value,0);
        Model.carbs    = parseIntSafe(document.getElementById('carbsField').value,0);
        Model.fat      = parseIntSafe(document.getElementById('fatField').value,0);
        toast(`Saved nutrition: ${Model.calories} kcal, P:${Model.protein} C:${Model.carbs} F:${Model.fat}`);
      };
    }

    else if(target === 'mood'){
      const moods = ["😊 Happy","😐 Neutral","😔 Sad","😡 Angry","😴 Tired","🤗 Calm"];
      view.innerHTML = `
        <h2 class="section-title"><span class="emoji3d">🙂</span> Mood</h2>
        <div class="card">
          <label>Select mood:</label>
          <select id="moodChoice">${moods.map(m=>`<option ${m===Model.mood?'selected':''}>${m}</option>`).join('')}</select>
          <div style="margin-top:12px;">
            <button id="saveMood" class="btn btn-primary">Save</button>
          </div>
        </div>`;
      document.getElementById('saveMood').onclick = ()=>{
        Model.mood = document.getElementById('moodChoice').value;
        toast(`Saved mood: ${Model.mood}`);
      };
    }

    else if(target === 'diseases'){
      const list = commonDiseases();
      view.innerHTML = `
        <h2 class="section-title"><span class="emoji3d">🩺</span> Diseases</h2>
        <div class="card">
          <label>Select common conditions (multi‑select):</label>
          <div id="diseaseBox" class="listGrid">
            ${list.map(d=>`
              <label><input type="checkbox" value="${d}" ${Model.diseases.includes(d)?'checked':''}> ${d}</label>`).join('')}
          </div>
          <div style="margin-top:12px;">
            <button id="saveDis" class="btn btn-primary">Save</button>
          </div>
        </div>`;
      document.getElementById('saveDis').onclick = ()=>{
        const checks = [...document.querySelectorAll('#diseaseBox input[type=checkbox]:checked')].map(c=>c.value);
        Model.diseases = checks;
        toast(`Saved diseases: ${Model.diseases.join(', ') || 'None'}`);
      };
    }

    else if(target === 'settings'){
      view.innerHTML = `
        <h2 class="section-title"><span class="emoji3d">⚙️</span> Settings</h2>
        <div class="card">
          <div class="form-row">
            <div><label>Age (years):</label><input id="ageField" type="number" value="${Model.age}"></div>
            <div><label>Enable Dark Mode:</label><select id="darkMode"><option ${Model.darkMode?'':'selected'}>Off</option><option ${Model.darkMode?'selected':''}>On</option></select></div>
            <div><label>Daily water goal (ml):</label><input id="waterGoal" type="number" value="${Model.dailyWaterGoal}"></div>
            <div><label>Daily calorie goal (kcal):</label><input id="calGoal" type="number" value="${Model.dailyCalGoal}"></div>
          </div>
          <div style="margin-top:12px;">
            <button id="applySet" class="btn btn-primary">Apply</button>
          </div>
        </div>`;
      document.getElementById('applySet').onclick = ()=>{
        Model.age = parseIntSafe(document.getElementById('ageField').value, 18);
        Model.darkMode = document.getElementById('darkMode').value === 'On';
        Model.dailyWaterGoal = parseIntSafe(document.getElementById('waterGoal').value,2000);
        Model.dailyCalGoal   = parseIntSafe(document.getElementById('calGoal').value,1800);
        applyTheme();
        toast(`Settings updated. Age=${Model.age}, DarkMode=${Model.darkMode}, WaterGoal=${Model.dailyWaterGoal} ml, CalGoal=${Model.dailyCalGoal} kcal`);
      };
    }

    else if(target === 'report'){
      const tier = ageTier(Model.age);
      const selected = Model.diseases.length ? Model.diseases : ["General"];
      const plans = selected.map(d=>{
        const plan = DiseasePlans[d];
        const diet = plan?.diet?.[tier] || "Balanced home food: whole grains, pulses, veggies, fruits; limit fried/sugary items. Hydration + fiber.";
        const routine = plan?.routine?.[tier] || "Daily walk 20–30 min; hydration; fixed sleep; calm evening routine.";
        return { disease:d, diet, routine };
      });

      view.innerHTML = `
        <h2 class="section-title"><span class="emoji3d">📘</span> Overall Health Report & Plan</h2>
        <div class="card">
          <h3 style="font-size:var(--h2); color:var(--accent1); margin:0 0 10px;">Summary</h3>
          <div style="font-size:var(--body); display:grid; grid-template-columns:repeat(2,minmax(220px,1fr)); gap:10px;">
            <div><b>Age:</b> ${Model.age}</div>
            <div><b>Mood:</b> <span class="emoji3d">${Model.mood}</span></div>
            <div><b>Water:</b> ${Model.waterMl} ml (Goal: ${Model.dailyWaterGoal} ml)</div>
            <div><b>Sleep:</b> ${Model.sleepHours.toFixed(1)} h</div>
            <div><b>Calories:</b> ${Model.calories} kcal</div>
            <div><b>Macros:</b> P:${Model.protein} C:${Model.carbs} F:${Model.fat}</div>
            <div style="grid-column:1/-1;"><b>Diseases:</b> ${Model.diseases.length?Model.diseases.join(', '):'None'}</div>
          </div>

          <h3 style="font-size:var(--h2); color:#E67E22; margin:16px 0 8px;">🍴 Diet Plan (Personalized)</h3>
          ${plans.map(p=>`
            <div style="margin-bottom:12px;">
              <b>${p.disease}:</b>
              <pre>${p.diet}</pre>
            </div>`).join('')}

          <h3 style="font-size:var(--h2); color:#27AE60; margin:16px 0 8px;">🕒 Daily Routine (Personalized)</h3>
          ${plans.map(p=>`
            <div style="margin-bottom:12px;">
              <b>${p.disease}:</b>
              <pre>${p.routine}</pre>
            </div>`).join('')}

          <h3 style="font-size:var(--h2); color:var(--accent1); margin:16px 0 8px;">💡 Smart Tips</h3>
          <ul style="font-size:var(--body); margin:0 0 8px 18px;">
            <li>Hydration: Aim to meet your daily goal consistently.</li>
            <li>Sleep: Keep a regular sleep‑wake schedule.</li>
            <li>Nutrition: Prefer whole foods; limit fried/sugary items.</li>
            <li>Movement: Even 20–30 min daily walk helps.</li>
          </ul>
        </div>`;
      toast("Report generated.");
    }
  }

  // Theme toggle (light/dark)
  function applyTheme(){
    if(Model.darkMode){
      document.documentElement.style.setProperty('--bg','#1E1E1E');
      document.documentElement.style.setProperty('--text','#EEE');
      document.documentElement.style.setProperty('--muted','#BBB');
      document.documentElement.style.setProperty('--panel','#2A2A2A');
      document.documentElement.style.setProperty('--line','#3A3A3A');
    }else{
      document.documentElement.style.setProperty('--bg','#f9fafc');
      document.documentElement.style.setProperty('--text','#222');
      document.documentElement.style.setProperty('--muted','#666');
      document.documentElement.style.setProperty('--panel','#ffffff');
      document.documentElement.style.setProperty('--line','#e6e8eb');
    }
  }

  // Default view
  render('dashboard');
</script>
</body>
</html>
