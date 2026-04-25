[index (21).html](https://github.com/user-attachments/files/27078652/index.21.html)
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>超空間最佳化 - 五大演算法互動視覺化</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.plot.ly/plotly-2.27.0.min.js"></script>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f1f5f9; }
        .tab-content { display: none; animation: fadeIn 0.3s; }
        .tab-content.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        /* 自訂滾動條 */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #94a3b8; }
    </style>
</head>
<body class="p-6">

    <div class="max-w-7xl mx-auto bg-white rounded-2xl shadow-xl overflow-hidden border border-slate-200">
        <div class="bg-gradient-to-r from-slate-900 to-slate-700 text-white p-8">
            <h1 class="text-4xl font-extrabold tracking-tight">超空間最佳化 (Hyperspace Optimization)</h1>
            <p class="mt-3 text-slate-300 text-lg">探討多峰適應度地形上的演算法行為：f(x,y) = sin(x)cos(y) + 0.1(x² + y²)</p>
        </div>

        <div class="flex border-b border-slate-200 bg-slate-50">
            <button onclick="switchTab('prob1')" class="flex-1 py-4 font-bold text-lg text-slate-500 hover:bg-slate-100 hover:text-blue-600 focus:outline-none transition-colors" id="tab-prob1">1. 概念理解與五大演算法</button>
            <button onclick="switchTab('prob2')" class="flex-1 py-4 font-bold text-lg text-slate-500 hover:bg-slate-100 hover:text-blue-600 focus:outline-none transition-colors" id="tab-prob2">2. 梯度下降 3D 實作</button>
            <button onclick="switchTab('prob3')" class="flex-1 py-4 font-bold text-lg text-slate-500 hover:bg-slate-100 hover:text-blue-600 focus:outline-none transition-colors" id="tab-prob3">3. GD vs SA 互動實驗</button>
        </div>

        <div class="p-8">
            <div id="prob1" class="tab-content active">
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                    <div class="lg:col-span-1 space-y-6 text-slate-700">
                        <h2 class="text-2xl font-bold text-slate-900 border-b pb-2">演算法行為分析</h2>
                        <ul class="space-y-4">
                            <li><span class="font-bold text-blue-600">梯度下降 (GD)：</span>極端的「開發」。計算梯度沿最陡方向下降，一旦落入區域最佳解的凹點，梯度歸零便無法逃脫。</li>
                            <li><span class="font-bold text-purple-600">單純形法 (Nelder-Mead)：</span>無導數局部搜尋。以多邊形翻轉、收縮逼近極值，但在這類佈滿坑洞的地形中，極易卡在狹長山谷。</li>
                            <li><span class="font-bold text-emerald-600">A* 搜尋：</span>結合啟發函數 $h(n)$ (預估到中心的距離)。完美平衡探索與開發，以網格化方式找出全局最佳路徑。</li>
                            <li><span class="font-bold text-orange-500">模擬退火 (SA)：</span>引進高溫機率跳躍機制。初期「探索」強，能跳出陷阱；後期低溫轉為「開發」，收斂於全域解。</li>
                            <li><span class="font-bold text-pink-600">全域搜尋 (Global)：</span>系統性蒙地卡羅亂數撒點。不受地形欺騙，但運算成本極高。</li>
                        </ul>
                        <div class="bg-slate-50 p-4 rounded-xl border border-slate-200">
                            <h3 class="font-bold mb-3 text-slate-800">互動式行為觀察</h3>
                            <select id="algoSelect" class="w-full mb-4 p-2 border rounded font-medium">
                                <option value="gd">梯度下降 (Gradient Descent)</option>
                                <option value="nm">單純形法 (Nelder-Mead 簡化版)</option>
                                <option value="astar">A* 啟發式搜尋</option>
                                <option value="sa">模擬退火 (Simulated Annealing)</option>
                                <option value="global">全域隨機搜尋 (Global Random)</option>
                            </select>
                            <button onclick="startProb1Animation()" class="w-full bg-blue-600 text-white font-bold py-2 rounded hover:bg-blue-700 transition shadow-md">▶ 播放動畫</button>
                        </div>
                    </div>
                    <div class="lg:col-span-2">
                        <div id="plotContour1" class="w-full h-[500px] border border-slate-200 rounded-xl bg-white"></div>
                    </div>
                </div>
            </div>

            <div id="prob2" class="tab-content">
                <div class="grid grid-cols-1 lg:grid-cols-4 gap-8">
                    <div class="lg:col-span-1 bg-slate-50 p-6 rounded-xl border border-slate-200">
                        <h2 class="text-2xl font-bold mb-4 text-slate-800">數學分析與實作</h2>
                        <p class="text-sm text-slate-600 mb-6">探討起始點與學習率 $\alpha$ 對收斂路徑的影響。</p>
                        
                        <label class="block mb-2 text-sm font-bold text-slate-700">起始點 (Start Point)</label>
                        <select id="startPoint" class="w-full mb-5 p-2 border rounded shadow-sm">
                            <option value="4,4">起點 1: (4, 4) - 易陷局部波谷</option>
                            <option value="-1.5,1.5">起點 2: (-1.5, 1.5) - 鄰近全域中心</option>
                            <option value="4,-4">起點 3: (4, -4) - 邊緣陡坡</option>
                        </select>

                        <label class="block mb-2 text-sm font-bold text-slate-700">學習率 (Learning Rate α)</label>
                        <select id="learningRate" class="w-full mb-6 p-2 border rounded shadow-sm">
                            <option value="0.01">0.01 (極慢，步幅過小)</option>
                            <option value="0.1" selected>0.1 (適中，穩定收斂)</option>
                            <option value="0.5">0.5 (過大，容易震盪)</option>
                        </select>

                        <button onclick="startProb2Animation()" class="w-full bg-indigo-600 text-white font-bold py-3 rounded-lg hover:bg-indigo-700 transition shadow-md">▶ 開始 3D 收斂動畫</button>
                    </div>
                    <div class="lg:col-span-3">
                        <div id="plot3d" class="w-full h-[600px] border border-slate-200 rounded-xl bg-white"></div>
                    </div>
                </div>
            </div>

            <div id="prob3" class="tab-content">
                <div class="grid grid-cols-1 lg:grid-cols-4 gap-8">
                    <div class="lg:col-span-1 space-y-6">
                        <div class="bg-slate-50 p-6 rounded-xl border border-slate-200">
                            <h3 class="text-xl font-bold mb-4 text-slate-800">實時競爭動畫</h3>
                            <p class="text-sm text-slate-600 mb-4">將 GD 與 SA 放在相同隨機起點，觀察誰能抵達中心的全域最佳解 (0,0)。</p>
                            
                            <label class="block text-xs font-bold text-slate-700 mb-1">初始溫度 T₀</label>
                            <input type="number" id="t0" value="5" class="w-full p-2 border rounded mb-3 shadow-sm">
                            
                            <label class="block text-xs font-bold text-slate-700 mb-1">冷卻率 γ (Gamma)</label>
                            <input type="number" id="gamma" value="0.95" step="0.01" class="w-full p-2 border rounded mb-6 shadow-sm">
                            
                            <button onclick="startProb3Race()" class="w-full bg-emerald-600 text-white font-bold py-3 rounded-lg hover:bg-emerald-700 transition shadow-md mb-2">▶ 執行單次動畫賽跑</button>
                            <button onclick="run50Trials()" class="w-full bg-slate-800 text-white font-bold py-3 rounded-lg hover:bg-slate-900 transition shadow-md">▤ 執行 50 次實驗統計</button>
                        </div>
                        
                        <div id="statsBox" class="bg-white p-4 border rounded-xl shadow-sm hidden">
                            <h4 class="font-bold text-center mb-3">50 次隨機實驗結果</h4>
                            <div class="flex justify-between items-center border-b pb-2 mb-2">
                                <span class="text-red-600 font-bold">GD 成功率</span>
                                <span id="gdScore" class="font-bold text-xl">0%</span>
                            </div>
                            <div class="flex justify-between items-center">
                                <span class="text-emerald-600 font-bold">SA 成功率</span>
                                <span id="saScore" class="font-bold text-xl">0%</span>
                            </div>
                        </div>
                    </div>
                    
                    <div class="lg:col-span-3">
                        <div id="plotRace" class="w-full h-[600px] border border-slate-200 rounded-xl bg-white"></div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // --- 共用數學與地形資料 ---
        function f(x, y) { return Math.sin(x) * Math.cos(y) + 0.1 * (x * x + y * y); }
        function df_dx(x, y) { return Math.cos(x) * Math.cos(y) + 0.2 * x; }
        function df_dy(x, y) { return -Math.sin(x) * Math.sin(y) + 0.2 * y; }

        const range = 6;
        const step = 0.15;
        const gridX = [], gridY = [], gridZ = [];
        for (let i = -range; i <= range; i += step) {
            let zRow = [];
            for (let j = -range; j <= range; j += step) { zRow.push(f(j, i)); }
            gridX.push(i); gridY.push(i); gridZ.push(zRow);
        }

        const contourTrace = {
            z: gridZ, x: gridX, y: gridY, type: 'contour', 
            colorscale: 'Viridis', showscale: false, contours: { coloring: 'heatmap' }
        };
        const surfaceTrace = {
            z: gridZ, x: gridX, y: gridY, type: 'surface', 
            colorscale: 'Viridis', opacity: 0.85, showscale: false
        };

        // --- 全局動畫控制變數 ---
        let animationFrameId1, animationFrameId2, animationFrameId3;

        // --- Problem 1: 五大演算法邏輯 ---
        function startProb1Animation() {
            cancelAnimationFrame(animationFrameId1);
            const algo = document.getElementById('algoSelect').value;
            let x = 4.5, y = 4.5; // 固定起點方便比較
            let pathX = [x], pathY = [y];
            let iter = 0;

            // 特殊演算法狀態
            let nmSimplex = [[x,y], [x-0.8, y], [x, y-0.8]]; 
            let saTemp = 5;
            let globalPointsX = [], globalPointsY = [];

            // 繪圖初始化
            let markerColor = { 'gd': '#3b82f6', 'nm': '#a855f7', 'astar': '#10b981', 'sa': '#f97316', 'global': '#ec4899' }[algo];
            
            Plotly.newPlot('plotContour1', [contourTrace, {
                x: pathX, y: pathY, mode: 'lines+markers', type: 'scatter',
                marker: { size: 8, color: markerColor }, line: { width: 3, color: markerColor }
            }], { margin: { l: 30, r: 30, b: 30, t: 30 }, xaxis: { range: [-6, 6] }, yaxis: { range: [-6, 6] } });

            function animate() {
                iter++;
                if (iter > 100) return; // 結束動畫

                if (algo === 'gd') {
                    x -= 0.2 * df_dx(x, y); y -= 0.2 * df_dy(x, y);
                    pathX.push(x); pathY.push(y);
                } 
                else if (algo === 'sa') {
                    let nx = x + (Math.random() - 0.5) * 2.0;
                    let ny = y + (Math.random() - 0.5) * 2.0;
                    let dE = f(nx, ny) - f(x, y);
                    if (dE < 0 || Math.random() < Math.exp(-dE / saTemp)) { x = nx; y = ny; }
                    saTemp *= 0.92;
                    pathX.push(x); pathY.push(y);
                }
                else if (algo === 'nm') {
                    // 簡化版單純形: 找最差點，往另外兩點重心翻轉
                    nmSimplex.sort((a, b) => f(a[0], a[1]) - f(b[0], b[1]));
                    let cx = (nmSimplex[0][0] + nmSimplex[1][0]) / 2;
                    let cy = (nmSimplex[0][1] + nmSimplex[1][1]) / 2;
                    let rx = cx + (cx - nmSimplex[2][0]);
                    let ry = cy + (cy - nmSimplex[2][1]);
                    if (f(rx, ry) < f(nmSimplex[1][0], nmSimplex[1][1])) { nmSimplex[2] = [rx, ry]; } 
                    else { nmSimplex[1] = [(nmSimplex[0][0]+nmSimplex[1][0])/2, (nmSimplex[0][1]+nmSimplex[1][1])/2]; nmSimplex[2] = [(nmSimplex[0][0]+nmSimplex[2][0])/2, (nmSimplex[0][1]+nmSimplex[2][1])/2]; }
                    pathX.push(nmSimplex[0][0]); pathY.push(nmSimplex[0][1]);
                }
                else if (algo === 'astar') {
                    // 模擬啟發式：往 8 方向找 f(n) + h(n) 最小值
                    let bestF = Infinity, bx = x, by = y;
                    for(let dx of [-0.4, 0, 0.4]) {
                        for(let dy of [-0.4, 0, 0.4]) {
                            if(dx===0 && dy===0) continue;
                            let nx = x+dx, ny = y+dy;
                            let h = Math.sqrt(nx*nx + ny*ny) * 0.5; // 距離原點的啟發值
                            let cost = f(nx, ny) + h;
                            if(cost < bestF) { bestF = cost; bx = nx; by = ny; }
                        }
                    }
                    x = bx; y = by;
                    pathX.push(x); pathY.push(y);
                }
                else if (algo === 'global') {
                    // 亂數撒點，記錄最好的一點
                    for(let k=0; k<5; k++) {
                        let rx = (Math.random()-0.5)*12; let ry = (Math.random()-0.5)*12;
                        globalPointsX.push(rx); globalPointsY.push(ry);
                        if(f(rx, ry) < f(x, y)) { x = rx; y = ry; }
                    }
                    pathX.push(x); pathY.push(y);
                }

                // 更新畫面
                if(algo === 'global') {
                    Plotly.react('plotContour1', [contourTrace, 
                        { x: globalPointsX, y: globalPointsY, mode: 'markers', marker: { size: 4, color: 'rgba(236,72,153,0.3)' } },
                        { x: pathX, y: pathY, mode: 'lines+markers', marker: { size: 8, color: '#ec4899', symbol:'star' }, line: { width: 2, color: '#ec4899' } }
                    ], { margin: { l: 30, r: 30, b: 30, t: 30 }, xaxis: { range: [-6, 6] }, yaxis: { range: [-6, 6] }, showlegend: false });
                } else {
                    Plotly.extendTraces('plotContour1', { x: [[pathX[pathX.length-1]]], y: [[pathY[pathY.length-1]]] }, [1]);
                }

                setTimeout(() => { animationFrameId1 = requestAnimationFrame(animate); }, 50);
            }
            animate();
        }

        // --- Problem 2: 3D GD 動畫 ---
        function initProb2() {
            Plotly.newPlot('plot3d', [surfaceTrace], {
                margin: { l: 0, r: 0, b: 0, t: 0 },
                scene: { camera: { eye: { x: 1.5, y: 1.5, z: 1.2 } }, xaxis: { title: 'X' }, yaxis: { title: 'Y' }, zaxis: { title: 'Fitness' } }
            });
        }
        function startProb2Animation() {
            cancelAnimationFrame(animationFrameId2);
            const startPts = document.getElementById('startPoint').value.split(',').map(Number);
            const alpha = parseFloat(document.getElementById('learningRate').value);
            
            let x = startPts[0], y = startPts[1];
            let pathX = [x], pathY = [y], pathZ = [f(x, y) + 0.2]; // 稍微提高Z值避免被曲面遮擋
            let iter = 0;

            Plotly.react('plot3d', [surfaceTrace, {
                x: pathX, y: pathY, z: pathZ, type: 'scatter3d', mode: 'lines+markers',
                marker: { size: 5, color: 'red' }, line: { color: 'red', width: 4 }, name: 'GD Path'
            }], { margin: { l: 0, r: 0, b: 0, t: 0 } });

            function animate() {
                iter++;
                if (iter > 60) return;
                x -= alpha * df_dx(x, y); y -= alpha * df_dy(x, y);
                pathX.push(x); pathY.push(y); pathZ.push(f(x, y) + 0.2);
                
                Plotly.extendTraces('plot3d', { x: [[x]], y: [[y]], z: [[f(x,y)+0.2]] }, [1]);
                setTimeout(() => { animationFrameId2 = requestAnimationFrame(animate); }, 40);
            }
            animate();
        }

        // --- Problem 3: GD vs SA 互動賽跑 ---
        function initProb3() {
            Plotly.newPlot('plotRace', [contourTrace], {
                margin: { l: 40, r: 40, b: 40, t: 40 }, xaxis: { range: [-6, 6], title: 'X' }, yaxis: { range: [-6, 6], title: 'Y' }, title: 'GD (紅) vs SA (綠) 尋優賽跑'
            });
        }

        function startProb3Race() {
            cancelAnimationFrame(animationFrameId3);
            let startX = (Math.random() - 0.5) * 10;
            let startY = (Math.random() - 0.5) * 10;
            
            let gdX = startX, gdY = startY;
            let saX = startX, saY = startY;
            let T = parseFloat(document.getElementById('t0').value);
            let gamma = parseFloat(document.getElementById('gamma').value);
            
            let gdPathX = [gdX], gdPathY = [gdY];
            let saPathX = [saX], saPathY = [saY];
            let iter = 0;

            Plotly.react('plotRace', [contourTrace,
                { x: gdPathX, y: gdPathY, mode: 'lines+markers', name: 'GD', marker: { color: '#ef4444', size: 8 }, line: { color: '#ef4444', width: 2 } },
                { x: saPathX, y: saPathY, mode: 'lines+markers', name: 'SA', marker: { color: '#10b981', size: 8 }, line: { color: '#10b981', width: 2 } }
            ], { margin: { l: 40, r: 40, b: 40, t: 40 }, xaxis: { range: [-6, 6] }, yaxis: { range: [-6, 6] } });

            function animate() {
                iter++;
                if (iter > 100) return;

                // GD Step
                gdX -= 0.1 * df_dx(gdX, gdY); gdY -= 0.1 * df_dy(gdX, gdY);
                
                // SA Step
                let nx = saX + (Math.random() - 0.5) * 2; let ny = saY + (Math.random() - 0.5) * 2;
                let dE = f(nx, ny) - f(saX, saY);
                if (dE < 0 || Math.random() < Math.exp(-dE / T)) { saX = nx; saY = ny; }
                T *= gamma;

                Plotly.extendTraces('plotRace', { x: [[gdX], [saX]], y: [[gdY], [saY]] }, [1, 2]);
                animationFrameId3 = requestAnimationFrame(animate);
            }
            animate();
        }

        function run50Trials() {
            let gdWin = 0, saWin = 0;
            let T0 = parseFloat(document.getElementById('t0').value);
            let gamma = parseFloat(document.getElementById('gamma').value);

            for (let i = 0; i < 50; i++) {
                let sx = (Math.random() - 0.5) * 10, sy = (Math.random() - 0.5) * 10;
                
                // GD
                let gx = sx, gy = sy;
                for(let j=0; j<100; j++) { gx -= 0.1 * df_dx(gx, gy); gy -= 0.1 * df_dy(gx, gy); }
                if (Math.abs(gx) < 0.5 && Math.abs(gy) < 0.5) gdWin++;

                // SA
                let px = sx, py = sy, T = T0;
                for(let j=0; j<150; j++) {
                    let nx = px + (Math.random()-0.5)*2, ny = py + (Math.random()-0.5)*2;
                    let dE = f(nx, ny) - f(px, py);
                    if (dE < 0 || Math.random() < Math.exp(-dE / T)) { px = nx; py = ny; }
                    T *= gamma;
                }
                if (Math.abs(px) < 0.5 && Math.abs(py) < 0.5) saWin++;
            }

            document.getElementById('statsBox').classList.remove('hidden');
            document.getElementById('gdScore').innerText = `${(gdWin/50*100).toFixed(0)}%`;
            document.getElementById('saScore').innerText = `${(saWin/50*100).toFixed(0)}%`;
            
            // 用圖表顯示結果
            Plotly.react('plotRace', [{
                x: ['梯度下降 (GD)', '模擬退火 (SA)'], y: [gdWin/50*100, saWin/50*100],
                type: 'bar', marker: { color: ['#ef4444', '#10b981'] }
            }], { title: '50次隨機起點尋優成功率 (%)', yaxis: { range: [0, 100] } });
        }

        // --- 頁籤切換與初始化 ---
        function switchTab(tabId) {
            cancelAnimationFrame(animationFrameId1); cancelAnimationFrame(animationFrameId2); cancelAnimationFrame(animationFrameId3);
            document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
            document.getElementById(tabId).classList.add('active');
            
            document.querySelectorAll('button[id^="tab-"]').forEach(el => {
                el.classList.remove('text-blue-600', 'border-b-4', 'border-blue-600', 'bg-slate-100');
            });
            document.getElementById('tab-' + tabId).classList.add('text-blue-600', 'border-b-4', 'border-blue-600', 'bg-slate-100');
            
            if(tabId === 'prob1') { Plotly.newPlot('plotContour1', [contourTrace]); }
            if(tabId === 'prob2') { setTimeout(initProb2, 100); }
            if(tabId === 'prob3') { setTimeout(initProb3, 100); }
        }

        window.onload = () => { switchTab('prob1'); };
    </script>
</body>
</html>
