<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Indian Election Simulator 2026</title>
    <style>
        body { font-family: 'Segoe UI', sans-serif; background: #f4f4f9; display: flex; justify-content: center; padding: 20px; }
        #game-container { background: white; width: 100%; max-width: 600px; padding: 30px; border-radius: 12px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); }
        .hidden { display: none; }
        .stat-bar { display: flex; justify-content: space-between; background: #eee; padding: 10px; border-radius: 8px; margin-bottom: 20px; font-weight: bold; }
        .option-btn { display: block; width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ddd; border-radius: 6px; cursor: pointer; transition: 0.3s; background: #fff; text-align: left; }
        .option-btn:hover { background: #e7f3ff; border-color: #007bff; }
        h2 { color: #333; }
        .progress { font-size: 0.9em; color: #666; margin-bottom: 10px; }
    </style>
</head>
<body>

<div id="game-container">
    <h1>🇮🇳 Election Simulator</h1>
    
    <!-- Setup Screen -->
    <div id="setup">
        <h3>Candidate Registration</h3>
        <input type="text" id="player-name" placeholder="Enter Your Name" style="width:95%; padding:10px; margin-bottom:10px;">
        
        <label>Select Affiliation:</label>
        <select id="party-choice" style="width:100%; padding:10px; margin-bottom:10px;">
            <option value="Independent">Independent (Self-Funded)</option>
            <option value="BJP">Bharatiya Janata Party (High Funds)</option>
            <option value="INC">Indian National Congress (Mid Funds)</option>
            <option value="AAP">Aam Aadmi Party (High Popularity)</option>
        </select>

        <label>Select State:</label>
        <select id="state-choice" style="width:100%; padding:10px; margin-bottom:10px;">
            <option value="Uttar Pradesh">Uttar Pradesh (80 Seats)</option>
            <option value="Maharashtra">Maharashtra (48 Seats)</option>
            <option value="West Bengal">West Bengal (42 Seats)</option>
            <option value="Tamil Nadu">Tamil Nadu (39 Seats)</option>
        </select>
        
        <input type="text" id="constituency-name" placeholder="Enter Constituency Name" style="width:95%; padding:10px; margin-bottom:20px;">
        
        <button onclick="startGame()" style="width:100%; padding:15px; background:#28a745; color:white; border:none; border-radius:6px; cursor:pointer;">Launch Campaign</button>
    </div>

    <!-- Game Screen -->
    <div id="game-play" class="hidden">
        <div class="stat-bar">
            <span>💰 <span id="stat-funds">0</span>L</span>
            <span>⭐ <span id="stat-pop">50</span>%</span>
            <span>🤝 <span id="stat-trust">50</span>%</span>
        </div>
        <div class="progress">Challenge <span id="current-step">1</span> of 50</div>
        <h3 id="question-text">Loading challenge...</h3>
        <div id="options-container"></div>
    </div>

    <!-- End Screen -->
    <div id="end-screen" class="hidden">
        <h2 id="result-title">Election Results</h2>
        <p id="result-desc"></p>
        <button onclick="location.reload()" style="padding:10px 20px;">Run Again</button>
    </div>
</div>

<script>
    let stats = { funds: 0, pop: 50, trust: 50, step: 0 };
    let candidateData = {};

    const challenges = [
        {
            q: "A local farmer union is protesting land acquisition in your constituency. How do you respond?",
            options: [
                { text: "Join the protest to gain trust", funds: -5, pop: 15, trust: 20 },
                { text: "Support the project for 'Development'", funds: 20, pop: -10, trust: -15 },
                { text: "Mediate a higher compensation deal", funds: -10, pop: 5, trust: 10 },
                { text: "Ignore and focus on urban voters", funds: 0, pop: -5, trust: -5 }
            ]
        },
        {
            q: "A rival candidate offers to withdraw if you pay them off quietly.",
            options: [
                { text: "Pay them (The Dark Path)", funds: -40, pop: 20, trust: -30 },
                { text: "Expose them to the media", funds: 0, pop: 10, trust: 20 },
                { text: "Refuse and double down on rallies", funds: -10, pop: 5, trust: 5 },
                { text: "Form a secret alliance", funds: -5, pop: 0, trust: -10 }
            ]
        }
        // ... You can add 48 more challenges following this pattern
    ];

    function startGame() {
        candidateData.name = document.getElementById('player-name').value || "Candidate";
        candidateData.party = document.getElementById('party-choice').value;
        
        // Initializing stats based on party
        if(candidateData.party === "Independent") { stats.funds = 50; stats.trust = 60; }
        else if(candidateData.party === "BJP") { stats.funds = 150; stats.pop = 60; }
        else { stats.funds = 100; stats.pop = 55; }

        document.getElementById('setup').classList.add('hidden');
        document.getElementById('game-play').classList.remove('hidden');
        updateDisplay();
        showChallenge();
    }

    function showChallenge() {
        if(stats.step >= 50 || stats.step >= challenges.length) {
            return endGame();
        }

        const c = challenges[stats.step];
        document.getElementById('question-text').innerText = c.q;
        const container = document.getElementById('options-container');
        container.innerHTML = '';

        c.options.forEach(opt => {
            const btn = document.createElement('button');
            btn.className = 'option-btn';
            btn.innerText = opt.text;
            btn.onclick = () => handleChoice(opt);
            container.appendChild(btn);
        });
    }

    function handleChoice(opt) {
        stats.funds += opt.funds;
        stats.pop += opt.pop;
        stats.trust += opt.trust;
        stats.step++;
        
        updateDisplay();
        showChallenge();
    }

    function updateDisplay() {
        document.getElementById('stat-funds').innerText = stats.funds;
        document.getElementById('stat-pop').innerText = stats.pop;
        document.getElementById('stat-trust').innerText = stats.trust;
        document.getElementById('current-step').innerText = stats.step + 1;
    }

    function endGame() {
        document.getElementById('game-play').classList.add('hidden');
        document.getElementById('end-screen').classList.remove('hidden');
        
        const winChance = (stats.pop + stats.trust) / 2;
        if(winChance > 60 && stats.funds >= 0) {
            document.getElementById('result-title').innerText = "Victory! 🎉";
            document.getElementById('result-desc').innerText = `${candidateData.name}, you have been elected as the MP from ${document.getElementById('constituency-name').value}!`;
        } else {
            document.getElementById('result-title').innerText = "Defeat ❌";
            document.getElementById('result-desc').innerText = "The voters didn't feel the connection. Better luck in the next by-election!";
        }
    }
</script>

</body>
</html>
