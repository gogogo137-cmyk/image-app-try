<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cosmos 3 AI 圖像生成控制台</title>
    <!-- 引入 Tailwind CSS 進行精美 UI 排版 -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 引入 Google Fonts (Noto Sans TC 與 JetBrains Mono) -->
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&family=Noto+Sans+TC:wght@300;400;500;700;900&display=swap" rel="stylesheet">
    <!-- 引入 FontAwesome 圖示庫 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Noto Sans TC', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        nvidia: {
                            50: '#f4fbf0',
                            100: '#e6f7df',
                            500: '#76B900', // NVIDIA 招牌綠
                            600: '#5c9000',
                            950: '#0c1400',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* 隱藏捲軸但保持滾動功能 */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        /* 霓虹邊框呼吸動畫 */
        @keyframes pulse-border {
            0%, 100% { border-color: rgba(118, 185, 0, 0.3); }
            50% { border-color: rgba(118, 185, 0, 0.8); }
        }
        .animate-pulse-border {
            animation: pulse-border 3s infinite;
        }
    </style>
</head>
<body class="bg-[#0b0f19] text-slate-100 min-h-screen font-sans selection:bg-nvidia-500 selection:text-black">

    <!-- 背景科技光暈 -->
    <div class="absolute top-0 left-1/4 w-96 h-96 bg-nvidia-500/10 rounded-full blur-[120px] pointer-events-none"></div>
    <div class="absolute bottom-10 right-1/4 w-96 h-96 bg-blue-500/10 rounded-full blur-[120px] pointer-events-none"></div>

    <!-- 自訂 Toast 訊息提示元件容器 -->
    <div id="toast-container" class="fixed top-5 right-5 z-50 flex flex-col gap-3 max-w-sm w-full"></div>

    <div class="container mx-auto px-4 py-8 max-w-7xl relative z-10">
        
        <!-- 頂部導覽與標題 -->
        <header class="flex flex-col md:flex-row md:items-center md:justify-between border-b border-slate-800 pb-6 mb-8 gap-4">
            <div class="flex items-center gap-3">
                <div class="p-3 bg-nvidia-500/10 border border-nvidia-500/30 rounded-2xl">
                    <i class="fa-solid fa-wand-magic-sparkles text-3xl text-nvidia-500 animate-pulse"></i>
                </div>
                <div>
                    <h1 class="text-2xl md:text-3xl font-black tracking-wider text-transparent bg-clip-text bg-gradient-to-r from-nvidia-500 to-emerald-400">
                        NVIDIA COSMOS-3
                    </h1>
                    <p class="text-xs md:text-sm text-slate-400 font-mono">
                        Model: nvidia/Cosmos3-Super-Text2Image <span class="text-nvidia-500/80">● Stable</span>
                    </p>
                </div>
            </div>
            <!-- GitHub 連結區 -->
            <div class="flex items-center gap-3">
                <a href="https://github.com/gogogo137" target="_blank" class="flex items-center gap-2 bg-slate-800/80 hover:bg-slate-700/80 border border-slate-700 hover:border-nvidia-500/50 px-4 py-2 rounded-xl text-sm transition-all duration-300">
                    <i class="fa-brands fa-github text-lg"></i>
                    <span class="font-mono text-slate-300">gogogo137</span>
                </a>
            </div>
        </header>

        <!-- 主區塊：左右分割 -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
            
            <!-- 左側：設定控制面板 (5格) -->
            <div class="lg:col-span-5 space-y-6">
                
                <!-- 卡片：API 設定 -->
                <div class="bg-slate-900/80 backdrop-blur-md p-6 rounded-2xl border border-slate-800 shadow-2xl">
                    <div class="flex items-center justify-between mb-4">
                        <h2 class="text-lg font-bold flex items-center gap-2 text-slate-200">
                            <i class="fa-solid fa-key text-nvidia-500"></i> 金鑰驗證
                        </h2>
                        <a href="https://huggingface.co/settings/tokens" target="_blank" class="text-xs text-nvidia-500 hover:underline flex items-center gap-1">
                            獲取 HF Token <i class="fa-solid fa-arrow-up-right-from-square"></i>
                        </a>
                    </div>
                    
                    <div class="space-y-3">
                        <div class="relative">
                            <input type="password" id="hf-token" 
                                class="w-full bg-slate-950 border border-slate-800 hover:border-slate-700 focus:border-nvidia-500 focus:ring-1 focus:ring-nvidia-500 rounded-xl py-3 pl-4 pr-12 text-sm text-slate-200 placeholder-slate-600 transition-all outline-none font-mono"
                                placeholder="輸入 Hugging Face Read Token (hf_...)">
                            <button onclick="toggleTokenVisibility()" class="absolute right-4 top-1/2 -translate-y-1/2 text-slate-500 hover:text-slate-300">
                                <i id="token-eye-icon" class="fa-solid fa-eye"></i>
                            </button>
                        </div>
                        <p class="text-xs text-slate-500 leading-relaxed">
                            💡 本專案不架設中轉伺服器，您的 Token 將直接向 Hugging Face 發送請求，安全不外洩，並保存在您本機的網頁安全儲存區。
                        </p>
                    </div>
                </div>

                <!-- 卡片：核心提示詞控制 -->
                <div class="bg-slate-900/80 backdrop-blur-md p-6 rounded-2xl border border-slate-800 shadow-2xl space-y-5 animate-pulse-border border-l-2">
                    <div class="flex items-center justify-between">
                        <h2 class="text-lg font-bold flex items-center gap-2 text-slate-200">
                            <i class="fa-solid fa-pen-nib text-nvidia-500"></i> 提示詞輸入
                        </h2>
                        <button onclick="clearPrompt()" class="text-xs text-slate-500 hover:text-red-400 transition-colors">
                            <i class="fa-solid fa-trash-can mr-1"></i> 清除
                        </button>
                    </div>

                    <!-- 提示詞文字框 -->
                    <div>
                        <label class="block text-xs font-medium text-slate-400 mb-2 uppercase tracking-wider font-mono">English Prompt</label>
                        <textarea id="prompt-input" rows="4" 
                            class="w-full bg-slate-950 border border-slate-800 hover:border-slate-700 focus:border-nvidia-500 focus:ring-1 focus:ring-nvidia-500 rounded-xl p-4 text-sm text-slate-200 placeholder-slate-600 transition-all outline-none resize-none leading-relaxed"
                            placeholder="例如: Masterpiece, ultra realistic photo of a robotic hummingbird feeding on neon crystal flower in cybernetic forest, side view, unreal engine 5, 8k resolution..."></textarea>
                    </div>

                    <!-- 負面提示詞 (API 模擬) -->
                    <div>
                        <label class="block text-xs font-medium text-slate-400 mb-2 uppercase tracking-wider font-mono">Negative Prompt (選填)</label>
                        <input type="text" id="negative-prompt" 
                            class="w-full bg-slate-950 border border-slate-800 hover:border-slate-700 focus:border-nvidia-500 focus:ring-1 focus:ring-nvidia-500 rounded-xl px-4 py-2.5 text-sm text-slate-200 placeholder-slate-600 transition-all outline-none"
                            placeholder="low quality, blurry, deformed, bad anatomy, worst quality, text, watermarks">
                    </div>

                    <!-- 預設風格快捷鍵 -->
                    <div>
                        <label class="block text-xs font-medium text-slate-400 mb-3 uppercase tracking-wider font-mono">藝術風格快速渲染</label>
                        <div class="grid grid-cols-2 gap-2">
                            <button onclick="applyStyle('realistic')" class="group text-left bg-slate-950 hover:bg-slate-800 border border-slate-800 hover:border-nvidia-500/40 p-2.5 rounded-xl transition-all duration-300">
                                <div class="text-xs font-bold text-slate-300 group-hover:text-nvidia-500">📸 寫實攝影</div>
                                <div class="text-[10px] text-slate-500 line-clamp-1">8K Cinematic, Photorealistic</div>
                            </button>
                            <button onclick="applyStyle('anime')" class="group text-left bg-slate-950 hover:bg-slate-800 border border-slate-800 hover:border-nvidia-500/40 p-2.5 rounded-xl transition-all duration-300">
                                <div class="text-xs font-bold text-slate-300 group-hover:text-nvidia-500">🌸 吉卜力/動漫</div>
                                <div class="text-[10px] text-slate-500 line-clamp-1">Anime Key Visual, Makoto Shinkai</div>
                            </button>
                            <button onclick="applyStyle('cyberpunk')" class="group text-left bg-slate-950 hover:bg-slate-800 border border-slate-800 hover:border-nvidia-500/40 p-2.5 rounded-xl transition-all duration-300">
                                <div class="text-xs font-bold text-slate-300 group-hover:text-nvidia-500">🌆 賽博朋克</div>
                                <div class="text-[10px] text-slate-500 line-clamp-1">Neon lights, futuristic city</div>
                            </button>
                            <button onclick="applyStyle('concept')" class="group text-left bg-slate-950 hover:bg-slate-800 border border-slate-800 hover:border-nvidia-500/40 p-2.5 rounded-xl transition-all duration-300">
                                <div class="text-xs font-bold text-slate-300 group-hover:text-nvidia-500">🎨 水彩插畫</div>
                                <div class="text-[10px] text-slate-500 line-clamp-1">Watercolour, dreamlike, concept art</div>
                            </button>
                        </div>
                    </div>

                    <!-- 尺寸選擇 -->
                    <div>
                        <label class="block text-xs font-medium text-slate-400 mb-2 uppercase tracking-wider font-mono">影像比例（生成優化標籤）</label>
                        <div class="grid grid-cols-3 gap-2">
                            <button onclick="setRatio('1:1')" id="ratio-1-1" class="ratio-btn bg-nvidia-500/10 border border-nvidia-500/50 text-nvidia-500 text-xs py-2 rounded-xl font-bold transition-all">
                                1:1 (正方形)
                            </button>
                            <button onclick="setRatio('16:9')" id="ratio-16-9" class="ratio-btn bg-slate-950 border border-slate-800 hover:border-slate-700 text-slate-400 text-xs py-2 rounded-xl transition-all">
                                16:9 (橫幅)
                            </button>
                            <button onclick="setRatio('9:16')" id="ratio-9-16" class="ratio-btn bg-slate-950 border border-slate-800 hover:border-slate-700 text-slate-400 text-xs py-2 rounded-xl transition-all">
                                9:16 (直幅)
                            </button>
                        </div>
                    </div>

                    <!-- 生成主按鈕 -->
                    <button id="generate-btn" onclick="triggerImageGeneration()"
                        class="w-full bg-gradient-to-r from-nvidia-500 to-emerald-500 hover:from-nvidia-600 hover:to-emerald-600 text-[#0b0f19] font-black text-sm py-4 rounded-xl shadow-lg shadow-nvidia-500/20 active:scale-98 transition-all flex items-center justify-center gap-2 cursor-pointer">
                        <i class="fa-solid fa-wand-magic-sparkles"></i> 
                        <span id="btn-text">立即喚醒 Cosmos 3 生成</span>
                    </button>
                </div>
            </div>

            <!-- 右側：結果預覽與歷史記錄 (7格) -->
            <div class="lg:col-span-7 space-y-6">
                
                <!-- 卡片：主畫像預覽區 -->
                <div class="bg-slate-900/80 backdrop-blur-md p-6 rounded-2xl border border-slate-800 shadow-2xl flex flex-col items-center justify-center min-h-[460px] relative">
                    
                    <!-- 預設狀態 (無圖片) -->
                    <div id="state-empty" class="text-center space-y-4 max-w-sm">
                        <div class="w-20 h-20 bg-slate-850 border border-slate-800 rounded-3xl mx-auto flex items-center justify-center text-slate-600">
                            <i class="fa-regular fa-image text-4xl"></i>
                        </div>
                        <div>
                            <h3 class="text-base font-bold text-slate-300">創意畫布</h3>
                            <p class="text-xs text-slate-500 mt-1 leading-relaxed">
                                設定好左側的 Token 與 Prompts 後，點選生成按鈕。Cosmos 3 將開始進行先進的文字到圖像之神經網路轉換。
                            </p>
                        </div>
                    </div>

                    <!-- 讀取中狀態 -->
                    <div id="state-loading" class="hidden text-center space-y-6">
                        <div class="relative w-24 h-24 mx-auto">
                            <!-- 外環旋轉 -->
                            <div class="absolute inset-0 border-4 border-slate-800 rounded-full"></div>
                            <div class="absolute inset-0 border-4 border-t-nvidia-500 rounded-full animate-spin"></div>
                            <!-- 內核閃爍 -->
                            <div class="absolute inset-4 bg-nvidia-500/10 border border-nvidia-500/30 rounded-full flex items-center justify-center animate-pulse">
                                <i class="fa-solid fa-atom text-xl text-nvidia-500"></i>
                            </div>
                        </div>
                        <div class="space-y-1">
                            <h3 class="text-sm font-bold text-nvidia-500 font-mono tracking-widest uppercase">AI Engine Computing</h3>
                            <p class="text-xs text-slate-400">正在傳送張量提示詞，並等待 Cosmos-3 解碼...</p>
                            <p id="timer" class="text-[10px] text-slate-600 font-mono">已耗時: 0.0s</p>
                        </div>
                    </div>

                    <!-- 生成完成狀態 -->
                    <div id="state-result" class="hidden w-full space-y-4">
                        <div class="relative rounded-xl overflow-hidden border border-slate-800 bg-slate-950 flex items-center justify-center group max-h-[400px]">
                            <!-- 實際輸出圖片 -->
                            <img id="output-image" src="" alt="AI generated art" class="object-contain w-full h-full max-h-[400px]">
                            
                            <!-- 浮動操控按鈕 -->
                            <div class="absolute inset-0 bg-slate-950/60 backdrop-blur-xs opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-center justify-center gap-3">
                                <button onclick="downloadCurrentImage()" class="bg-nvidia-500 text-black hover:bg-nvidia-600 w-11 h-11 rounded-full flex items-center justify-center shadow-lg transition-transform hover:scale-110" title="下載高解析度 PNG">
                                    <i class="fa-solid fa-download text-lg"></i>
                                </button>
                                <button onclick="copyImageAddress()" class="bg-slate-800 text-white hover:bg-slate-700 w-11 h-11 rounded-full border border-slate-700 flex items-center justify-center shadow-lg transition-transform hover:scale-110" title="複製圖片物件連結">
                                    <i class="fa-solid fa-link text-lg"></i>
                                </button>
                            </div>
                        </div>

                        <!-- 輸出資訊列 -->
                        <div class="bg-slate-950/80 p-4 rounded-xl border border-slate-800/80 flex flex-col md:flex-row md:items-center justify-between gap-3 text-xs">
                            <div class="space-y-1">
                                <div class="font-bold text-slate-300 line-clamp-1" id="info-prompt">Prompt: N/A</div>
                                <div class="text-slate-500 font-mono" id="info-specs">Scale: 1:1 | Format: PNG</div>
                            </div>
                            <button onclick="reusePrompt()" class="shrink-0 bg-slate-800 hover:bg-slate-700 text-slate-200 px-3 py-1.5 rounded-lg transition-colors flex items-center gap-1.5">
                                <i class="fa-solid fa-arrows-rotate"></i> 再次填入此提示詞
                            </button>
                        </div>
                    </div>
                </div>

                <!-- 卡片：本機歷史畫廊 -->
                <div class="bg-slate-900/80 backdrop-blur-md p-6 rounded-2xl border border-slate-800 shadow-2xl space-y-4">
                    <div class="flex items-center justify-between">
                        <h2 class="text-sm font-bold uppercase tracking-wider text-slate-400 flex items-center gap-2">
                            <i class="fa-solid fa-images text-nvidia-500"></i> 本機歷史存檔
                        </h2>
                        <button onclick="clearAllHistory()" class="text-[11px] text-slate-500 hover:text-red-400 transition-colors">
                            <i class="fa-solid fa-circle-xmark mr-1"></i> 清空存檔
                        </button>
                    </div>

                    <!-- 歷史列表容器 -->
                    <div id="history-container" class="grid grid-cols-4 sm:grid-cols-6 gap-3 max-h-[140px] overflow-y-auto no-scrollbar">
                        <!-- 動態插入歷史微縮圖 -->
                    </div>

                    <!-- 當沒有歷史時顯示 -->
                    <p id="history-empty-text" class="text-xs text-slate-600 text-center py-4 font-mono">No history sessions found in this browser.</p>
                </div>

            </div>
        </div>

        <!-- 頁尾宣告與加分作業標記 -->
        <footer class="mt-16 border-t border-slate-800 pt-8 pb-12 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-500">
            <div class="space-y-1 text-center md:text-left">
                <p>© 2026 Cosmos-3 Generator. Designed for class presentation.</p>
                <p>Deploy ready for GitHub Pages: <span class="text-slate-400 font-mono">gogogo137.github.io/cosmos3-image-app</span></p>
            </div>
            <div class="flex gap-4">
                <span class="bg-slate-800/50 px-3 py-1.5 rounded-md border border-slate-800 font-mono">Status: 200 OK</span>
                <span class="bg-nvidia-500/10 text-nvidia-500 px-3 py-1.5 rounded-md border border-nvidia-500/20 font-bold">100% Client-Side App</span>
            </div>
        </footer>
    </div>

    <!-- 前端核心應用邏輯與互動行為 -->
    <script>
        // 全域變數狀態維護
        let activeRatio = '1:1';
        let currentImageBlobUrl = '';
        let currentPrompt = '';
        let timerInterval = null;
        let startTime = 0;
        
        // 本地儲存歷史資料（暫存於 SessionStorage 或 LocalStorage，此處使用 Memory array 作為當前運行畫廊，並在 LocalStorage 儲存 metadata）
        let historyList = [];

        // 頁面初始化
        window.onload = function() {
            // 自動戴入本地儲存的 Token
            const savedToken = localStorage.getItem('gogogo137_hf_token');
            if (savedToken) {
                document.getElementById('hf-token').value = savedToken;
            }
            
            // 讀取歷史記錄
            loadHistoryFromStorage();
        };

        // 提示通知元件（非阻塞，無 alert）
        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            
            // 依據不同類型套用不同樣式
            let iconClass = 'fa-circle-check text-nvidia-500';
            let borderColor = 'border-nvidia-500/30';
            if (type === 'error') {
                iconClass = 'fa-circle-exclamation text-red-400';
                borderColor = 'border-red-400/30';
            } else if (type === 'info') {
                iconClass = 'fa-circle-info text-blue-400';
                borderColor = 'border-blue-400/30';
            }

            toast.className = `flex items-center gap-3 bg-slate-900 border ${borderColor} p-4 rounded-xl shadow-2xl text-xs text-slate-200 transition-all duration-300 transform translate-y-2 opacity-0`;
            toast.innerHTML = `
                <i class="fa-solid ${iconClass} text-base shrink-0"></i>
                <div class="flex-1">${message}</div>
                <button onclick="this.parentElement.remove()" class="text-slate-500 hover:text-slate-300 ml-2">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            `;

            container.appendChild(toast);

            // 動畫移入
            setTimeout(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            }, 10);

            // 4秒後自動移除
            setTimeout(() => {
                toast.classList.add('translate-y-2', 'opacity-0');
                setTimeout(() => {
                    toast.remove();
                }, 300);
            }, 4000);
        }

        // Token 可見性切換
        function toggleTokenVisibility() {
            const tokenInput = document.getElementById('hf-token');
            const eyeIcon = document.getElementById('token-eye-icon');
            if (tokenInput.type === 'password') {
                tokenInput.type = 'text';
                eyeIcon.className = 'fa-solid fa-eye-slash';
            } else {
                tokenInput.type = 'password';
                eyeIcon.className = 'fa-solid fa-eye';
            }
        }

        // 清空 Prompt
        function clearPrompt() {
            document.getElementById('prompt-input').value = '';
            showToast('提示詞已清除', 'info');
        }

        // 設定影像生成比例
        function setRatio(ratio) {
            activeRatio = ratio;
            document.querySelectorAll('.ratio-btn').forEach(btn => {
                btn.className = 'ratio-btn bg-slate-950 border border-slate-800 hover:border-slate-700 text-slate-400 text-xs py-2 rounded-xl transition-all';
            });
            
            let activeId = '';
            if (ratio === '1:1') activeId = 'ratio-1-1';
            if (ratio === '16:9') activeId = 'ratio-16-9';
            if (ratio === '9:16') activeId = 'ratio-9-16';

            document.getElementById(activeId).className = 'ratio-btn bg-nvidia-500/10 border border-nvidia-500/50 text-nvidia-500 text-xs py-2 rounded-xl font-bold transition-all';
            showToast(`已切換渲染縱橫比為 ${ratio}`, 'info');
        }

        // 套用風格模板到輸入框
        function applyStyle(styleType) {
            const promptInput = document.getElementById('prompt-input');
            let basePrompt = promptInput.value.trim().split(', Style:')[0] || promptInput.value.trim();
            if (!basePrompt) {
                basePrompt = "Futuristic neon gateway leading to endless cosmos";
            }

            const styles = {
                realistic: "highly detailed photorealistic portrait, sharp focus, 8k resolution, cinematic lighting, shot on 35mm lens, depth of field, masterpiece",
                anime: "modern anime key visual aesthetic, inspired by Ghibli studio and Makoto Shinkai artwork, hyper-detailed backgrounds, gorgeous cloudscape",
                cyberpunk: "cyberpunk grid layout background, neon holographic overlays, intense purple and green lighting, highly intricate circuitry detail, synthwave mood",
                concept: "dreamlike conceptual watercolor illustration, soft fantasy brush strokes, highly artistic, award winning concept art, elegant golden dust"
            };

            promptInput.value = `${basePrompt}, Style: ${styles[styleType]}`;
            showToast('已成功套用藝術風格渲染模板！', 'success');
        }

        // 重新灌入選定歷史記錄的 prompt
        function reusePrompt() {
            if (currentPrompt) {
                document.getElementById('prompt-input').value = currentPrompt;
                showToast('已將提示詞重新填入輸入框！', 'success');
            }
        }

        // 計時器更新
        function startTimer() {
            startTime = Date.now();
            const timerEl = document.getElementById('timer');
            timerInterval = setInterval(() => {
                const elapsed = ((Date.now() - startTime) / 1000).toFixed(1);
                timerEl.innerText = `已耗時: ${elapsed}s`;
            }, 100);
        }

        function stopTimer() {
            clearInterval(timerInterval);
        }

        // 核心調用 API 函數
        async function triggerImageGeneration() {
            const token = document.getElementById('hf-token').value.trim();
            let rawPrompt = document.getElementById('prompt-input').value.trim();
            const negativePrompt = document.getElementById('negative-prompt').value.trim();

            if (!token) {
                showToast('請先填入 Hugging Face API Token！', 'error');
                return;
            }
            if (!rawPrompt) {
                showToast('提示詞是空的！請先輸入內容。', 'error');
                return;
            }

            // 儲存 Token 至 LocalStorage 方便下次使用
            localStorage.setItem('gogogo137_hf_token', token);

            // 根據選擇的寬高比，主動追加優化後綴（因為 Cosmos 3 能完美契合描述性尺寸參數）
            let finalPrompt = rawPrompt;
            if (activeRatio === '16:9') {
                finalPrompt += ", aspect ratio 16:9, widescreen, cinematic landscape photography";
            } else if (activeRatio === '9:16') {
                finalPrompt += ", aspect ratio 9:16, portrait, vertical mobile wallpaper";
            } else {
                finalPrompt += ", aspect ratio 1:1, square image";
            }

            // 加入負面提示詞（如果有的話）
            if (negativePrompt) {
                finalPrompt += `, negative prompt: ${negativePrompt}`;
            }

            // 更新 UI 狀態為「載入中」
            document.getElementById('state-empty').classList.add('hidden');
            document.getElementById('state-result').classList.add('hidden');
            document.getElementById('state-loading').classList.remove('hidden');
            
            const btn = document.getElementById('generate-btn');
            btn.disabled = true;
            btn.classList.add('opacity-50', 'cursor-not-allowed');
            document.getElementById('btn-text').innerText = '正在神經運算中...';

            startTimer();

            // 實施指數退避重試邏輯 (最大重試 3 次)
            const maxRetries = 3;
            let attempt = 0;
            let success = false;
            let imageBlob = null;
            let lastErrorMsg = 'Unknown error';

            while (attempt < maxRetries && !success) {
                try {
                    const response = await fetch(
                        "https://api-inference.huggingface.co/models/nvidia/Cosmos3-Super-Text2Image",
                        {
                            headers: {
                                "Authorization": `Bearer ${token}`,
                                "Content-Type": "application/json"
                            },
                            method: "POST",
                            body: JSON.stringify({ inputs: finalPrompt })
                        }
                    );

                    // 若模型尚未加載完成 (503 Service Unavailable)，通常會帶有估計加載時間
                    if (response.status === 503) {
                        const errObj = await response.json().catch(() => ({}));
                        const estimatedTime = errObj.estimated_time || 20;
                        showToast(`模型啟動中，大約需要等待 ${Math.round(estimatedTime)} 秒... 正在進行重試。`, 'info');
                        // 依據提示時間進行等待
                        await new Promise(resolve => setTimeout(resolve, Math.min(estimatedTime * 1000, 5000)));
                        attempt++;
                        continue;
                    }

                    if (!response.ok) {
                        const errText = await response.text();
                        throw new Error(`API 返回錯誤 (${response.status}): ${errText || '無法讀取錯誤細節'}`);
                    }

                    imageBlob = await response.blob();
                    success = true;
                } catch (error) {
                    lastErrorMsg = error.message;
                    attempt++;
                    if (attempt < maxRetries) {
                        // 指數型等待: 1s, 2s
                        await new Promise(resolve => setTimeout(resolve, attempt * 1000));
                    }
                }
            }

            stopTimer();

            // 回復按鈕狀態
            btn.disabled = false;
            btn.classList.remove('opacity-50', 'cursor-not-allowed');
            document.getElementById('btn-text').innerText = '立即喚醒 Cosmos 3 生成';
            document.getElementById('state-loading').classList.add('hidden');

            if (success && imageBlob) {
                currentPrompt = rawPrompt;
                
                // 釋放舊的 Blob URL 記憶體
                if (currentImageBlobUrl) {
                    URL.revokeObjectURL(currentImageBlobUrl);
                }

                currentImageBlobUrl = URL.createObjectURL(imageBlob);

                // 更新結果面板 UI
                const outputImg = document.getElementById('output-image');
                outputImg.src = currentImageBlobUrl;

                document.getElementById('info-prompt').innerText = `Prompt: ${rawPrompt}`;
                document.getElementById('info-specs').innerText = `Ratio: ${activeRatio} | Format: PNG | Speed: ${((Date.now() - startTime) / 1000).toFixed(1)}s`;

                document.getElementById('state-result').classList.remove('hidden');
                showToast('影像渲染成功！', 'success');

                // 嘗試將影像添加到本地歷史記錄（將 Blob 轉為 Base64 以供持久儲存）
                saveToHistory(imageBlob, rawPrompt, activeRatio);
            } else {
                document.getElementById('state-empty').classList.remove('hidden');
                showToast(`生成失敗：${lastErrorMsg}`, 'error');
            }
        }

        // 下載當前生成的圖片
        function downloadCurrentImage() {
            if (!currentImageBlobUrl) return;
            const a = document.createElement('a');
            a.href = currentImageBlobUrl;
            a.download = `cosmos3-generation-${Date.now()}.png`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            showToast('圖片已成功下載。', 'success');
        }

        // 複製圖片臨時位址
        function copyImageAddress() {
            if (!currentImageBlobUrl) return;
            // 使用內建的相容型複製指令
            const tempInput = document.createElement('input');
            tempInput.value = currentImageBlobUrl;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);
            showToast('已複製 Blob URL 至剪貼簿（可在本地瀏覽器貼上預覽）', 'info');
        }

        // 保存到歷史微縮圖畫廊 (使用 LocalStorage 保存 Base64)
        function saveToHistory(blob, promptText, ratioUsed) {
            const reader = new FileReader();
            reader.readAsDataURL(blob);
            reader.onloadend = function() {
                const base64data = reader.result;
                const newItem = {
                    id: Date.now(),
                    base64: base64data,
                    prompt: promptText,
                    ratio: ratioUsed
                };

                // 推入首位
                historyList.unshift(newItem);
                // 限制最大歷史長度為 12 個，避免瀏覽器儲存區爆掉
                if (historyList.length > 12) {
                    historyList.pop();
                }

                // 儲存至本地快取
                localStorage.setItem('gogogo137_cosmos3_history', JSON.stringify(historyList));
                renderHistoryUI();
            };
        }

        // 自 LocalStorage 載入歷史
        function loadHistoryFromStorage() {
            const stored = localStorage.getItem('gogogo137_cosmos3_history');
            if (stored) {
                try {
                    historyList = JSON.parse(stored);
                    renderHistoryUI();
                } catch (e) {
                    historyList = [];
                }
            }
        }

        // 渲染歷史畫廊 UI
        function renderHistoryUI() {
            const container = document.getElementById('history-container');
            const emptyText = document.getElementById('history-empty-text');
            
            container.innerHTML = '';

            if (historyList.length === 0) {
                emptyText.classList.remove('hidden');
                return;
            } else {
                emptyText.classList.add('hidden');
            }

            historyList.forEach(item => {
                const div = document.createElement('div');
                div.className = 'group relative aspect-square bg-slate-950 rounded-lg overflow-hidden border border-slate-800 hover:border-nvidia-500/50 cursor-pointer transition-all duration-300';
                div.innerHTML = `
                    <img src="${item.base64}" alt="thumbnail" class="w-full h-full object-cover">
                    <!-- 滑鼠懸停浮動覆蓋層 -->
                    <div class="absolute inset-0 bg-slate-950/80 opacity-0 group-hover:opacity-100 transition-opacity flex flex-col justify-between p-1">
                        <div class="text-[8px] text-slate-300 truncate w-full p-0.5">${item.prompt}</div>
                        <div class="flex items-center justify-between">
                            <button onclick="deleteHistoryItem(${item.id}, event)" class="text-red-400 hover:text-red-300 p-0.5 text-[9px]" title="刪除本張紀錄">
                                <i class="fa-solid fa-trash"></i>
                            </button>
                            <button onclick="displayHistoryItem('${item.base64}', '${item.prompt.replace(/'/g, "\\'")}', '${item.ratio}', event)" class="bg-nvidia-500 text-black text-[9px] px-1 py-0.5 rounded" title="查看大圖">
                                <i class="fa-solid fa-eye"></i>
                            </button>
                        </div>
                    </div>
                `;
                container.appendChild(div);
            });
        }

        // 點選大圖預覽歷史圖片
        function displayHistoryItem(base64, prompt, ratio, event) {
            if(event) event.stopPropagation();
            
            currentPrompt = prompt;
            activeRatio = ratio;
            
            const outputImg = document.getElementById('output-image');
            outputImg.src = base64;
            
            // 轉換對應的 Blob 格式以利操作按鈕運作
            currentImageBlobUrl = base64;

            document.getElementById('info-prompt').innerText = `Prompt: ${prompt}`;
            document.getElementById('info-specs').innerText = `Ratio: ${ratio} | Format: PNG (Cached)`;

            document.getElementById('state-empty').classList.add('hidden');
            document.getElementById('state-loading').classList.add('hidden');
            document.getElementById('state-result').classList.remove('hidden');
            
            showToast('已加載歷史儲存的畫作。', 'success');
        }

        // 刪除特定歷史項目
        function deleteHistoryItem(id, event) {
            if (event) event.stopPropagation();
            historyList = historyList.filter(item => item.id !== id);
            localStorage.setItem('gogogo137_cosmos3_history', JSON.stringify(historyList));
            renderHistoryUI();
            showToast('已從歷史紀錄中刪除該影像。', 'info');
        }

        // 清空所有歷史存檔
        function clearAllHistory() {
            historyList = [];
            localStorage.removeItem('gogogo137_cosmos3_history');
            renderHistoryUI();
            showToast('歷史紀錄已全部清除。', 'info');
        }
    </script>
</body>
</html>