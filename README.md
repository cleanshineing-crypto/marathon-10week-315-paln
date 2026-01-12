<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sub 315 巔峰突破 - 詳細配速紀錄表</title>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@900&display=swap" rel="stylesheet">
    <style>
        :root { --primary: #f39c12; --secondary: #2c3e50; --accent: #e74c3c; --white: #ffffff; }
        body { font-family: 'Noto Sans TC', sans-serif; background: var(--secondary); color: var(--white); margin: 0; padding: 15px; overflow-x: hidden; }
        .speed-lines { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: repeating-linear-gradient(90deg, transparent, transparent 40px, rgba(255,255,255,0.03) 41px); z-index: -1; animation: move-lines 0.5s linear infinite; }
        @keyframes move-lines { from { transform: translateX(0); } to { transform: translateX(41px); } }
        .container { max-width: 950px; margin: 0 auto; }
        header { text-align: center; padding: 25px; background: linear-gradient(135deg, var(--accent), var(--primary)); border-radius: 5px; box-shadow: 8px 8px 0px #000; margin-bottom: 25px; transform: skew(-3deg); }
        .stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; margin-bottom: 20px; }
        .stat-card { background: rgba(255,255,255,0.1); padding: 15px; border-bottom: 4px solid var(--primary); text-align: center; }
        .stat-card p { font-size: 20px; font-weight: 900; margin: 5px 0; }
        .week-selector { display: flex; overflow-x: auto; gap: 8px; padding-bottom: 15px; }
        .week-btn { padding: 10px 20px; background: transparent; color: white; border: 2px solid white; cursor: pointer; font-weight: 900; font-style: italic; white-space: nowrap; }
        .week-btn.active { background: white; color: var(--secondary); box-shadow: 4px 4px 0px var(--primary); }
        .table-container { background: white; color: black; box-shadow: 12px 12px 0px var(--primary); margin-bottom: 30px; overflow-x: auto; }
        table { width: 100%; border-collapse: collapse; min-width: 600px; }
        th { background: #000; color: white; padding: 12px; font-style: italic; text-align: left; }
        td { padding: 12px; border-bottom: 1px solid #ddd; font-weight: 700; vertical-align: top; }
        .pace-tag { display: block; font-size: 11px; color: #e67e22; margin-top: 4px; font-weight: 400; background: #fff3e0; padding: 2px 6px; border-radius: 3px; width: fit-content; }
        .stride-info { color: #d35400; font-size: 11px; font-weight: 400; display: block; margin-top: 5px; border-left: 2px solid var(--accent); padding-left: 5px; }
        input { width: 45px; padding: 5px; border: 2px solid #000; font-weight: bold; text-align: center; background: #fffde7; }
        .runner-box { position: fixed; bottom: 20px; right: 20px; text-align: center; background: rgba(0,0,0,0.5); padding: 10px; border-radius: 10px; z-index: 100; }
        .runner-sprite { font-size: 30px; animation: run-anim 0.6s steps(2) infinite; }
        @keyframes run-anim { from { transform: skewX(10deg); } to { transform: skewX(-10deg); } }
        .clear-btn { background: #666; color: white; border: none; padding: 10px; cursor: pointer; font-size: 10px; margin-top: 20px; opacity: 0.5; }
    </style>
</head>
<body>
<div class="speed-lines"></div>
<div class="container">
    <header>
        <h1>頂點を目指せ！ Sub 315</h1>
        <p>「這不只是紀錄，這是通往強大的路徑。」</p>
    </header>
    <div class="stats">
        <div class="stat-card"><h3>倒數日</h3><p id="countdown">--</p></div>
        <div class="stat-card"><h3>總累積里程</h3><p id="total-km">0</p></div>
        <div class="stat-card"><h3>目標配速</h3><p>04:37</p></div>
    </div>
    <div class="week-selector" id="week-selector"></div>
    <div class="table-container">
        <table>
            <thead><tr><th>日期/星</th><th>課表與目標配速</th><th>跳繩</th><th>實際km</th><th>HR</th><th>體感</th></tr></thead>
            <tbody id="plan-body"></tbody>
        </table>
    </div>
    <button class="clear-btn" onclick="clearData()">清除所有儲存數據</button>
    <div class="runner-box"><div class="runner-sprite">🏃‍♂️💨</div><div style="font-size:10px">風を強く吹いている</div></div>
</div>

<script>
    const weeks = ["恢復","啟動","開發","強化","巔峰I","調整","巔峰II","模擬","減量","比賽"];
    
    // 定義 Sub 315 各項配速常數
    const PACE = {
        E: "5:30 - 6:00 min/km",
        MP: "4:37 min/km (賽道核心)",
        T: "4:20 min/km (乳酸門檻)",
        I: "4:00 min/km (速度間歇)",
        LSD: "5:15 - 5:30 min/km"
    };

    const fullPlan = [
        // W1 恢復期
        [
            {d: "1/12 (一)", r: "全休 (跳繩日)", s: 2000, p: "Rest"},
            {d: "1/13 (二)", r: "8k E + 6 趟衝刺", s: 1000, p: PACE.E, stride: "100m 加速至 90% | 休 90s"},
            {d: "1/14 (三)", r: "6-8k Easy Run", s: 2000, p: "6:00 - 6:10 min/km (恢復)"},
            {d: "1/15 (四)", r: "10k E Run", s: 1000, p: PACE.E},
            {d: "1/16 (五)", r: "6-8k Easy Run", s: 2000, p: "6:00 - 6:10 min/km"},
            {d: "1/17 (六)", r: "15k E LSD", s: 0, p: "5:30 min/km"},
            {d: "1/18 (日)", r: "6-8k Easy Run", s: 2000, p: "6:00 min/km"}
        ],
        // W2 啟動期
        [
            {d: "1/19 (一)", r: "全休 (跳繩日)", s: 2000, p: "Rest"},
            {d: "1/20 (二)", r: "12k E + 6 趟衝刺", s: 1000, p: PACE.E, stride: "100m 加速 | 保持動作輕快"},
            {d: "1/21 (三)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"},
            {d: "1/22 (四)", r: "15k E Run", s: 1000, p: PACE.E},
            {d: "1/23 (五)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"},
            {d: "1/24 (六)", r: "20k LSD", s: 0, p: "5:20 min/km"},
            {d: "1/25 (日)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"}
        ],
        // W3 開發期 (春節)
        [
            {d: "1/26 (一)", r: "全休", s: 2000, p: "春節補假"},
            {d: "1/27 (二)", r: "5k E + 10k T + 5k E", s: 1000, p: "T Pace: " + PACE.T, n: "初一強度"},
            {d: "1/28 (三)", r: "8k Easy Run", s: 2000, p: "6:10 min/km", n: "初二恢復"},
            {d: "1/29 (四)", r: "18k E + 6 趟衝刺", s: 1000, p: PACE.E, n: "初三"},
            {d: "1/30 (五)", r: "8k Easy Run", s: 2000, p: "6:10 min/km", n: "初四"},
            {d: "1/31 (六)", r: "25k LSD (末段提速)", s: 0, p: "前 15k 5:15 / 後 10k 4:50", n: "初五"},
            {d: "2/01 (日)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"}
        ],
        // W4 強化期
        [
            {d: "2/02 (一)", r: "全休", s: 2000, p: "Rest"},
            {d: "2/03 (二)", r: "5k E + 1k x 8 + 5k E", s: 1000, p: "I Pace: 4:00 (休 90s)", n: "速度間歇"},
            {d: "2/04 (三)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"},
            {d: "2/05 (四)", r: "20k MP (精準配速)", s: 1000, p: PACE.MP},
            {d: "2/06 (五)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"},
            {d: "2/07 (六)", r: "30k (末段 4:40)", s: 0, p: "前 20k 5:05 / 後 10k 4:40"},
            {d: "2/08 (日)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"}
        ],
        // W5 巔峰一
        [
            {d: "2/09 (一)", r: "全休", s: 2000, p: "Rest"},
            {d: "2/10 (二)", r: "22k 漸進跑", s: 1000, p: "5:10 加速至 4:20"},
            {d: "2/11 (三)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"},
            {d: "2/12 (四)", r: "22k MP (全程)", s: 1000, p: PACE.MP},
            {d: "2/13 (五)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"},
            {d: "2/14 (六)", r: "35k LSD (巔峰長跑)", s: 0, p: "前 25k 5:15 / 後 10k 4:37", n: "情人節"},
            {d: "2/15 (日)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"}
        ],
        // W6 調整週
        [
            {d: "2/16 (一)", r: "全休", s: 2000, p: "Rest"},
            {d: "2/17 (二)", r: "12k E + 6 趟衝刺", s: 1000, p: "5:40 min/km"},
            {d: "2/18 (三)", r: "5k Easy Run", s: 2000, p: "6:15 min/km"},
            {d: "2/19 (四)", r: "10k E Run", s: 1000, p: "5:40 min/km"},
            {d: "2/20 (五)", r: "5k Easy Run", s: 2000, p: "6:15 min/km"},
            {d: "2/21 (六)", r: "18k E LSD", s: 0, p: "5:20 min/km"},
            {d: "2/22 (日)", r: "5k Easy Run", s: 2000, p: "6:15 min/km"}
        ],
        // W7 巔峰二
        [
            {d: "2/23 (一)", r: "全休", s: 2000, p: "Rest"},
            {d: "2/24 (二)", r: "5k E + 3k x 4 + 5k E", s: 1000, p: "3k 配速: 4:15 (休 3min)", n: "抗乳酸練習"},
            {d: "2/25 (三)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"},
            {d: "2/26 (四)", r: "25k MP (專項耐力)", s: 1000, p: PACE.MP},
            {d: "2/27 (五)", r: "8k Easy Run", s: 2000, p: "6:00 min/km", n: "228連假"},
            {d: "2/28 (六)", r: "38k LSD (最終考驗)", s: 0, p: "前 20k 5:05 / 後 18k 4:37", n: "228"},
            {d: "3/01 (日)", r: "8k Easy Run", s: 2000, p: "6:00 min/km"}
        ],
        // W8 減量一
        [
            {d: "3/02 (一)", r: "全休", s: 2000, p: "Rest"},
            {d: "3/03 (二)", r: "12k E + 6 趟衝刺", s: 1000, p: PACE.E},
            {d: "3/04 (三)", r: "6k Easy Run", s: 2000, p: "6:00 min/km"},
            {d: "3/05 (四)", r: "10k E + 5k MP", s: 1000, p: "E Pace + MP Pace"},
            {d: "3/06 (五)", r: "6k Easy Run", s: 2000, p: "6:00 min/km"},
            {d: "3/07 (六)", r: "21k 模擬賽 (半馬)", s: 0, p: PACE.MP, n: "體感測試"},
            {d: "3/08 (日)", r: "6k Easy Run", s: 2000, p: "6:00 min/km"}
        ],
        // W9 減量二
        [
            {d: "3/09 (一)", r: "全休", s: 2000, p: "Rest"},
            {d: "3/10 (二)", r: "10k E + 4 趟衝刺", s: 1000, p: "5:40 min/km"},
            {d: "3/11 (三)", r: "5k Easy Run", s: 2000, p: "6:15 min/km"},
            {d: "3/12 (四)", r: "8k E Run", s: 1000, p: "5:40 min/km"},
            {d: "3/13 (五)", r: "5k Easy Run", s: 2000, p: "6:15 min/km"},
            {d: "3/14 (六)", r: "12k E LSD", s: 0, p: "5:30 min/km"},
            {d: "3/15 (日)", r: "5k Easy Run", s: 2000, p: "6:15 min/km"}
        ],
        // W10 比賽週
        [
            {d: "3/16 (一)", r: "完全休息", s: 2000, p: "多睡覺"},
            {d: "3/17 (二)", r: "6k E + 4 趟衝刺", s: 1000, p: "保持肌肉回彈"},
            {d: "3/18 (三)", r: "4k Easy Run", s: 1000, p: "極輕鬆"},
            {d: "3/19 (四)", r: "5k (含 2k MP)", s: 500, p: PACE.MP, n: "最後巡航"},
            {d: "3/20 (五)", r: "完全全休", s: 0, p: "肝醣充填"},
            {d: "3/21 (六)", r: "3k 慢跑熱身", s: 0, p: "6:30 min/km"},
            {d: "3/22 (日)", r: "正式比賽！", s: 0, p: PACE.MP, n: "箱根の頂點へ"}
        ]
    ];

    let currentWeek = 0;
    const weekSelector = document.getElementById('week-selector');
    const planBody = document.getElementById('plan-body');

    // 生成按鈕
    weeks.forEach((w, i) => {
        const btn = document.createElement('button');
        btn.className = `week-btn ${i===0?'active':''}`;
        btn.innerText = `W${i+1} ${w}`;
        btn.onclick = () => showWeek(i);
        weekSelector.appendChild(btn);
    });

    function showWeek(idx) {
        currentWeek = idx;
        document.querySelectorAll('.week-btn').forEach((b, i) => b.classList.toggle('active', i === idx));
        planBody.innerHTML = fullPlan[idx].map((day, dIdx) => {
            const idBase = `w${idx}d${dIdx}`;
            return `
            <tr>
                <td>${day.d}${day.n?`<span style="color:red;display:block;font-size:10px">${day.n}</span>`:''}</td>
                <td>
                    ${day.r}
                    <span class="pace-tag">🎯 目標配速: ${day.p}</span>
                    ${day.stride?`<span class="stride-info">⚡細項: ${day.stride}</span>`:''}
                </td>
                <td>${day.s}</td>
                <td><input type="text" id="${idBase}km" oninput="saveData()" value="${localStorage.getItem(idBase+'km')||''}"></td>
                <td><input type="text" id="${idBase}hr" oninput="saveData()" value="${localStorage.getItem(idBase+'hr')||''}"></td>
                <td><input type="text" id="${idBase}fe" oninput="saveData()" value="${localStorage.getItem(idBase+'fe')||''}"></td>
            </tr>`;
        }).join('');
    }

    function saveData() {
        fullPlan[currentWeek].forEach((_, dIdx) => {
            const idBase = `w${currentWeek}d${dIdx}`;
            localStorage.setItem(idBase+'km', document.getElementById(idBase+'km').value);
            localStorage.setItem(idBase+'hr', document.getElementById(idBase+'hr').value);
            localStorage.setItem(idBase+'fe', document.getElementById(idBase+'fe').value);
        });
        calculateTotal();
    }

    function calculateTotal() {
        let total = 0;
        for(let i=0; i<70; i++) {
            const w = Math.floor(i/7);
            const d = i%7;
            const val = localStorage.getItem(`w${w}d${d}km`);
            if(val) total += parseFloat(val) || 0;
        }
        document.getElementById('total-km').innerText = total.toFixed(1) + " km";
    }

    function clearData() { if(confirm("確定要清除所有訓練紀錄嗎？")) { localStorage.clear(); location.reload(); } }

    const raceDay = new Date('2026-03-22');
    const diff = Math.ceil((raceDay - new Date()) / (1000 * 60 * 60 * 24));
    document.getElementById('countdown').innerText = diff > 0 ? diff + " 天" : "戰場就在今日！";

    showWeek(0); calculateTotal();
</script>
</body>
</html>
