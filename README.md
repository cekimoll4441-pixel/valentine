<!DOCTYPE html>
<html lang="az">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Visual Studio Code — Səsli Təqdimat</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #0d1117;
            color: #e6edf3;
            height: 100vh;
            display: flex;
            flex-direction: column;
            overflow: hidden;
            background-image: 
                linear-gradient(rgba(0, 122, 204, 0.07) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 122, 204, 0.07) 1px, transparent 1px);
            background-size: 40px 40px;
        }

        /* Üst panel */
        .topbar {
            background-color: rgba(22, 27, 34, 0.9);
            backdrop-filter: blur(10px);
            padding: 12px 25px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #30363d;
            font-size: 13px;
            color: #8b949e;
            z-index: 10;
        }

        .window-dots {
            display: flex;
            gap: 8px;
        }

        .dot {
            width: 12px;
            height: 12px;
            border-radius: 50%;
        }

        .dot.red { background-color: #ff5f56; }
        .dot.yellow { background-color: #ffbd2e; }
        .dot.green { background-color: #27c93f; }

        /* Slayd sahəsi */
        .presentation-container {
            flex: 1;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 40px;
            position: relative;
        }

        /* Xüsusi Giriş Ekranı */
        .hero-slide {
            text-align: center;
            max-width: 900px;
            width: 100%;
            background: transparent;
            border: none;
            box-shadow: none;
            padding: 20px;
        }

        .hero-badge {
            display: inline-block;
            padding: 6px 16px;
            border-radius: 50px;
            background: rgba(0, 122, 204, 0.15);
            border: 1px solid #007acc;
            color: #58a6ff;
            font-size: 0.9rem;
            letter-spacing: 1px;
            text-transform: uppercase;
            margin-bottom: 25px;
            box-shadow: 0 0 15px rgba(0, 122, 204, 0.3);
        }

        .hero-title {
            font-size: 4rem;
            font-weight: 800;
            background: linear-gradient(90deg, #58a6ff, #3fb950, #79c0ff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 15px;
            letter-spacing: -1px;
        }

        .hero-subtitle {
            font-size: 1.4rem;
            color: #8b949e;
            margin-bottom: 35px;
        }

        /* Terminal pəncərəsi */
        .terminal-window {
            background-color: #161b22;
            border: 1px solid #30363d;
            border-radius: 10px;
            max-width: 600px;
            margin: 0 auto 35px auto;
            text-align: left;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6), 0 0 25px rgba(0, 122, 204, 0.15);
            overflow: hidden;
        }

        .terminal-header {
            background-color: #21262d;
            padding: 8px 15px;
            font-size: 0.8rem;
            color: #8b949e;
            border-bottom: 1px solid #30363d;
            font-family: 'Consolas', monospace;
        }

        .terminal-body {
            padding: 20px;
            font-family: 'Consolas', monospace;
            font-size: 1rem;
            line-height: 1.7;
            color: #c9d1d9;
            min-height: 120px;
        }

        .prompt { color: #3fb950; font-weight: bold; }
        .cursor {
            display: inline-block;
            width: 8px;
            height: 16px;
            background-color: #58a6ff;
            vertical-align: middle;
            animation: blink 0.8s infinite;
        }

        @keyframes blink {
            0%, 100% { opacity: 1; }
            50% { opacity: 0; }
        }

        .start-btn {
            background: linear-gradient(135deg, #007acc, #005a9e);
            color: #ffffff;
            border: none;
            padding: 14px 36px;
            font-size: 1.1rem;
            font-weight: 600;
            border-radius: 8px;
            cursor: pointer;
            box-shadow: 0 0 20px rgba(0, 122, 204, 0.4);
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .start-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 0 30px rgba(88, 166, 255, 0.7);
        }

        /* Digər slaydlar */
        .slide {
            display: none;
            width: 100%;
            max-width: 900px;
            animation: fadeIn 0.45s ease;
        }

        .slide.active {
            display: block;
        }

        .card {
            background-color: rgba(22, 27, 34, 0.95);
            border: 1px solid #30363d;
            border-left: 5px solid #007acc;
            border-radius: 12px;
            padding: 45px;
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.6);
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px) scale(0.98); }
            to { opacity: 1; transform: translateY(0) scale(1); }
        }

        h2 {
            color: #58a6ff;
            font-size: 2rem;
            margin-bottom: 20px;
            border-bottom: 1px solid #30363d;
            padding-bottom: 12px;
        }

        p {
            font-size: 1.15rem;
            line-height: 1.7;
            margin-bottom: 15px;
            color: #c9d1d9;
        }

        ul {
            margin-left: 22px;
            font-size: 1.12rem;
            line-height: 1.8;
            color: #c9d1d9;
        }

        li { margin-bottom: 10px; }
        li strong { color: #79c0ff; }

        .code-box {
            background-color: #0d1117;
            padding: 15px 20px;
            border-radius: 8px;
            font-family: 'Consolas', monospace;
            color: #3fb950;
            border: 1px solid #30363d;
            margin-top: 20px;
            font-size: 1rem;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
            font-size: 1.05rem;
        }

        th, td {
            border: 1px solid #30363d;
            padding: 13px;
            text-align: left;
        }

        th {
            background-color: #007acc;
            color: #ffffff;
        }

        tr:nth-child(even) {
            background-color: rgba(255, 255, 255, 0.03);
        }

        /* İdarəetmə paneli */
        .controls {
            background-color: rgba(22, 27, 34, 0.95);
            border-top: 1px solid #30363d;
            padding: 12px 30px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: #8b949e;
            gap: 10px;
        }

        .control-group {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .controls button {
            background-color: #21262d;
            color: #e6edf3;
            border: 1px solid #30363d;
            padding: 8px 18px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 0.95rem;
            transition: all 0.2s;
        }

        .controls button:hover:not(:disabled) {
            background-color: #007acc;
            border-color: #58a6ff;
            color: white;
        }

        .controls button.voice-btn {
            background-color: #1f6feb;
            border-color: #388bfd;
            color: white;
        }

        .controls button.stop-btn {
            background-color: #da3633;
            border-color: #f85149;
            color: white;
        }

        .controls button:disabled {
            opacity: 0.4;
            cursor: not-allowed;
        }

        .slide-number {
            font-family: 'Consolas', monospace;
            font-size: 0.95rem;
            color: #58a6ff;
            margin: 0 10px;
        }
    </style>
</head>
<body>

    <div class="topbar">
        <div class="window-dots">
            <div class="dot red"></div>
            <div class="dot yellow"></div>
            <div class="dot green"></div>
        </div>
        <div><strong style="color: #58a6ff;">presentation.html</strong> — Visual Studio Code</div>
        <div>Hazırlayanlar: Musazadə Səfyar &amp; Sadiq Mayılov</div>
    </div>

    <div class="presentation-container">
        <!-- Slayd 1 -->
        <div class="slide hero-slide active" data-speech="Salam! Musazadə Səfyar və Sadiq Mayılov tərəfindən hazırlanmış Visual Studio Code texniki hesabat təqdimatına xoş gəlmisiniz. Başlamaq üçün təqdimata başla düyməsini klikləyin.">
            <div class="hero-badge">Texniki Hesabat • 2026</div>
            <h1 class="hero-title">Visual Studio Code</h1>
            <p class="hero-subtitle">Müasir Proqramlaşdırma və Kod Redaktə Mühiti</p>

            <div class="terminal-window">
                <div class="terminal-header">bash — təqdimat.sh</div>
                <div class="terminal-body" id="terminalText"></div>
            </div>

            <button class="start-btn" onclick="changeSlide(1)">Təqdimata Başla →</button>
        </div>

        <!-- Slayd 2 -->
        <div class="slide" data-speech="Birinci bölmə. Visual Studio Code nədir? Microsoft tərəfindən yaradılmış, pulsuz, açıq mənbəli və yüngül kod redaktorudur. Kross-platformadır, yəni Windows, macOS və Linux sistemlərində işləyir. Ağır İDE-lərdən fərqli olaraq az RAM istifadə edir və HTML, CSS, JavaScript, Python, C++ kimi bir çox dili dəstəkləyir.">
            <div class="card">
                <h2>1. VS Code nədir?</h2>
                <p><strong>Visual Studio Code</strong> — Microsoft tərəfindən yaradılmış, pulsuz, açıq mənbəli və yüngül kod redaktorudur.</p>
                <ul>
                    <li><strong>Kross-platforma:</strong> Windows, macOS və Linux sistemlərində eyni keyfiyyətlə işləyir.</li>
                    <li><strong>Sürətli və yüngül:</strong> Ağır IDE-lərdən fərqli olaraq az RAM istifadə edir.</li>
                    <li><strong>Çoxdilli dəstək:</strong> HTML, CSS, JavaScript, Python, C++, C#, Java və s.</li>
                </ul>
            </div>
        </div>

        <!-- Slayd 3 -->
        <div class="slide" data-speech="İkinci bölmə. Əsas funksiyalar. İntelliSense kodu avtomatik tamamlayır və sintaksis xətalarını dərhal göstərir. Daxili terminal vasitəsilə proqramdan çıxmadan əmrlər vermək olur. Git inteqrasiyası layihələri birbaşa GitHub-a yükləməyə imkan verir. Debugging funksiyası isə kodun içindəki səhvləri addım-addım tapmağa kömək edir.">
            <div class="card">
                <h2>2. Əsas Funksiyalar</h2>
                <ul>
                    <li><strong>IntelliSense:</strong> Kodu avtomatik tamamlama, parametrləri göstərmə və sintaksis xətalarını dərhal bildirmə.</li>
                    <li><strong>Daxili Terminal:</strong> Proqramdan çıxmadan CMD, PowerShell və ya Bash əmrlərini icra etmə.</li>
                    <li><strong>Git İnteqrasiyası:</strong> Layihələri birbaşa GitHub-a yükləmə və dəyişiklikləri izləmə.</li>
                    <li><strong>Debugging (Sazlama):</strong> Kodun icrasını dayandıraraq səhvləri addım-addım tapma.</li>
                </ul>
            </div>
        </div>

        <!-- Slayd 4 -->
        <div class="slide" data-speech="Üçüncü bölmə. Əlavələr ekosistemi. Live Server dəyişiklikləri brauzerdə anında göstərir. Prettier kodu avtomatik səliqəli formata salır. Python və C++ əlavələri bu dillər üçün tam dəstək verir. GitLens isə kodun kim tərəfindən və nə vaxt yazıldığını göstərir.">
            <div class="card">
                <h2>3. Extensions (Əlavələr) Ekosistemi</h2>
                <p>VS Code-u digər redaktorlardan fərqləndirən ən güclü cəhət onun geniş əlavələr mağazasıdır:</p>
                <ul>
                    <li><strong>Live Server:</strong> HTML/CSS dəyişikliklərini brauzerdə anında göstərir.</li>
                    <li><strong>Prettier:</strong> Kodu avtomatik səliqəli formata salır.</li>
                    <li><strong>Python / C/C++:</strong> Bu dillər üçün tam dəstək əlavə edir.</li>
                    <li><strong>GitLens:</strong> Kodun kim tərəfindən və nə vaxt yazıldığını göstərir.</li>
                </ul>
            </div>
        </div>

        <!-- Slayd 5 -->
        <div class="slide" data-speech="Dördüncü bölmə. Visual Studio Code ilə Visual Studio-nun müqayisəsi. VS Code yüngül kod redaktorudur, tamamilə pulsuzdur və veb, Python kimi sürətli kodlama üçün idealdır. Visual Studio isə tam təchiz olunmuş ağır İDE-dir və böyük dot NET, C++ layihələri üçün istifadə olunur.">
            <div class="card">
                <h2>4. VS Code vs Visual Studio</h2>
                <table>
                    <tr>
                        <th>Xüsusiyyət</th>
                        <th>VS Code</th>
                        <th>Visual Studio</th>
                    </tr>
                    <tr>
                        <td>Tipi</td>
                        <td>Kod redaktoru</td>
                        <td>Tam təchiz olunmuş IDE</td>
                    </tr>
                    <tr>
                        <td>Ölçüsü</td>
                        <td>Yüngül</td>
                        <td>Ağır (bir neçə GB)</td>
                    </tr>
                    <tr>
                        <td>Qiyməti</td>
                        <td>Tamamilə pulsuz</td>
                        <td>Pulsuz və ödənişli versiyalar</td>
                    </tr>
                    <tr>
                        <td>Əsas istifadəsi</td>
                        <td>Veb, Python, sürətli kodlama</td>
                        <td>Böyük .NET və C++ layihələri</td>
                    </tr>
                </table>
            </div>
        </div>

        <!-- Slayd 6 -->
        <div class="slide" data-speech="Nəticə. Visual Studio Code həm yeni başlayanlar, həm də peşəkar proqramçılar üçün ən əlverişli alətlərdən biridir. Pulsuz və açıq mənbəlidir, əlavələrlə istənilən dilə uyğunlaşdırıla bilir və GitHub Copilot kimi süni intellekt alətləri ilə iş sürətini artırır. Təqdimatı hazırladılar: Musazadə Səfyar və Sadiq Mayılov. Diqqətinizə görə təşəkkür edirik! Suallarınız varmı? Ayy Fatma müəllim, uşağa qiymət verin də, əziyyət çəkib axı!">
            <div class="card">
                <h2>5. Nəticə</h2>
                <p><strong>Visual Studio Code</strong> həm yeni başlayanlar, həm də peşəkar proqramçılar üçün ən əlverişli alətlərdən biridir.</p>
                <ul>
                    <li>Pulsuz və açıq mənbəlidir.</li>
                    <li>Əlavələrlə istənilən dilə uyğunlaşdırıla bilir.</li>
                    <li>GitHub Copilot kimi süni intellekt alətləri ilə iş sürətini artırır.</li>
                </ul>
                <div class="code-box">
                    // Hazırlayanlar: Musazadə Səfyar &amp; Sadiq Mayılov<br>
                    &gt; console.log("Diqqətinizə görə təşəkkür edirik! Suallarınız varmı?");
                </div>
            </div>
        </div>
    </div>

    <div class="controls">
        <div class="control-group">
            <button id="prevBtn" onclick="changeSlide(-1)">← Əvvəlki</button>
            <div class="slide-number" id="slideNumber">01 / 06</div>
            <button id="nextBtn" onclick="changeSlide(1)">Növbəti →</button>
        </div>

        <div class="control-group">
            <button class="voice-btn" id="speakBtn" onclick="speakCurrentSlide()">🔊 Səsli Oxu</button>
            <button class="stop-btn" id="stopBtn" onclick="stopSpeech()">⏹ Dayandır</button>
        </div>
    </div>

    <script>
        // Terminalda avtomatik yazılma effekti
        const terminalLines = [
            { text: "$ whoami", isCmd: true },
            { text: "Musazadə Səfyar & Sadiq Mayılov", isCmd: false },
            { text: "$ subject --info", isCmd: true },
            { text: "Kompüter Texnologiyaları və Proqramlaşdırma", isCmd: false },
            { text: "$ status", isCmd: true },
            { text: "Təqdimat hazırdır. Səsli oxumaq üçün 🔊 düyməsini klikləyin.", isCmd: false }
        ];

        const terminalEl = document.getElementById('terminalText');
        let lineIdx = 0;
        let charIdx = 0;

        function typeTerminal() {
            if (lineIdx < terminalLines.length) {
                const current = terminalLines[lineIdx];
                if (charIdx === 0) {
                    const lineDiv = document.createElement('div');
                    if (current.isCmd) lineDiv.className = 'prompt';
                    lineDiv.id = `line-${lineIdx}`;
                    terminalEl.appendChild(lineDiv);
                }
                const lineDiv = document.getElementById(`line-${lineIdx}`);
                lineDiv.textContent += current.text.charAt(charIdx);
                charIdx++;

                if (charIdx < current.text.length) {
                    setTimeout(typeTerminal, 30);
                } else {
                    lineIdx++;
                    charIdx = 0;
                    setTimeout(typeTerminal, 250);
                }
            } else {
                const cursor = document.createElement('span');
                cursor.className = 'cursor';
                terminalEl.appendChild(cursor);
            }
        }

        // Slayd və Səs idarəetməsi
        let currentSlide = 0;
        const slides = document.querySelectorAll('.slide');
        const slideNumber = document.getElementById('slideNumber');
        const prevBtn = document.getElementById('prevBtn');
        const nextBtn = document.getElementById('nextBtn');

        function stopSpeech() {
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel();
            }
        }

        function speakCurrentSlide() {
            if (!('speechSynthesis' in window)) {
                alert("Brauzeriniz səsli oxuma funksiyasını dəstəkləmir.");
                return;
            }
            stopSpeech();

            const activeSlide = slides[currentSlide];
            const textToSpeak = activeSlide.getAttribute('data-speech') || activeSlide.innerText;

            const utterance = new SpeechSynthesisUtterance(textToSpeak);
            utterance.lang = 'az-AZ';
            utterance.rate = 0.95;
            utterance.pitch = 1.0;

            const voices = window.speechSynthesis.getVoices();
            const azVoice = voices.find(v => v.lang.startsWith('az'));
            const trVoice = voices.find(v => v.lang.startsWith('tr'));
            if (azVoice) {
                utterance.voice = azVoice;
            } else if (trVoice) {
                utterance.voice = trVoice;
            }

            window.speechSynthesis.speak(utterance);
        }

        function updateSlide() {
            stopSpeech();
            slides.forEach((slide, index) => {
                slide.classList.remove('active');
                if (index === currentSlide) {
                    slide.classList.add('active');
                }
            });
            const currStr = String(currentSlide + 1).padStart(2, '0');
            const totalStr = String(slides.length).padStart(2, '0');
            slideNumber.textContent = `${currStr} / ${totalStr}`;
            prevBtn.disabled = currentSlide === 0;
            nextBtn.disabled = currentSlide === slides.length - 1;
        }

        function changeSlide(direction) {
            currentSlide += direction;
            if (currentSlide < 0) currentSlide = 0;
            if (currentSlide >= slides.length) currentSlide = slides.length - 1;
            updateSlide();
        }

        document.addEventListener('keydown', (e) => {
            if (e.key === 'ArrowRight') changeSlide(1);
            if (e.key === 'ArrowLeft') changeSlide(-1);
            if (e.key.toLowerCase() === 's') speakCurrentSlide();
            if (e.key === 'Escape') stopSpeech();
        });

        updateSlide();
        typeTerminal();
    </script>
</body>
</html>
