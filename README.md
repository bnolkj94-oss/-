<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سين جيم - سؤال وجواب</title>
    <style>
        /* ===================== الألوان والمتغيرات ===================== */
        :root {
            --bg: #0f172a;
            --surface: #1e293b;
            --surface-2: #334155;
            --text: #e2e8f0;
            --muted: #94a3b8;
            --primary: #6366f1;
            --primary-hover: #4f46e5;
            --accent: #14b8a6;
            --danger: #f43f5e;
            --warning: #f59e0b;
            --radius: 16px;
            --shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
        }

        /* ===================== إعادة الضبط ===================== */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html, body {
            min-height: 100%;
        }

        body {
            font-family: "Segoe UI", Tahoma, "Noto Naskh Arabic", Arial, sans-serif;
            background: radial-gradient(circle at top, #1e1b4b 0%, var(--bg) 55%);
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.7;
            min-height: 100vh;
        }

        button, select, input, textarea {
            font-family: inherit;
            font-size: 1rem;
        }

        .hidden {
            display: none !important;
        }

        /* ===================== الشريط العلوي ===================== */
        .topbar {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: space-between;
            align-items: center;
            padding: 14px 20px;
            background: rgba(15, 23, 42, 0.85);
            backdrop-filter: blur(8px);
            border-bottom: 1px solid var(--surface-2);
            position: sticky;
            top: 0;
            z-index: 10;
        }

        .brand {
            font-size: 1.4rem;
            font-weight: 800;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .topbar nav {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        main {
            max-width: 900px;
            margin: 0 auto;
            padding: 20px 16px 40px;
        }

        /* ===================== الأزرار ===================== */
        button {
            cursor: pointer;
            border: none;
            border-radius: 12px;
            padding: 10px 18px;
            transition: transform 0.15s ease, background 0.2s ease, opacity 0.2s ease;
            color: var(--text);
        }

        button:hover:not(:disabled) {
            transform: translateY(-2px);
        }

        button:active:not(:disabled) {
            transform: translateY(0);
        }

        button:disabled {
            opacity: 0.45;
            cursor: not-allowed;
        }

        button.primary {
            background: var(--primary);
            color: #fff;
            font-weight: 700;
        }

        button.primary:hover:not(:disabled) {
            background: var(--primary-hover);
        }

        button.ghost {
            background: var(--surface-2);
        }

        button.ghost:hover:not(:disabled) {
            background: #475569;
        }

        button.big {
            font-size: 1.25rem;
            padding: 16px 40px;
        }

        button.small {
            padding: 6px 12px;
            font-size: 0.9rem;
        }

        button.team-btn {
            background: var(--accent);
            color: #022c22;
            font-weight: 700;
        }

        button.team-btn.second {
            background: var(--warning);
            color: #451a03;
        }

        /* ===================== الشاشات ===================== */
        .view {
            display: none;
            animation: fadeIn 0.4s ease;
        }

        .view.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* ===================== شاشة البداية ===================== */
        .hero {
            text-align: center;
            padding: 60px 20px;
            background: var(--surface);
            border-radius: 24px;
            box-shadow: var(--shadow);
            margin-top: 20px;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 8vw, 4rem);
            font-weight: 900;
            margin-bottom: 12px;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }

        .hero p {
            color: var(--muted);
            max-width: 560px;
            margin: 0 auto 28px;
            font-size: 1.1rem;
        }

        .team-inputs {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 16px;
            max-width: 560px;
            margin: 0 auto 30px;
            text-align: right;
        }

        .team-inputs label,
        .filters label,
        .form-card label {
            display: flex;
            flex-direction: column;
            gap: 6px;
            color: var(--muted);
            font-size: 0.95rem;
        }

        input, select, textarea {
            background: var(--bg);
            color: var(--text);
            border: 1px solid var(--surface-2);
            border-radius: 10px;
            padding: 10px 12px;
            width: 100%;
            outline: none;
        }

        input:focus, select:focus, textarea:focus {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.25);
        }

        textarea {
            resize: vertical;
            min-height: 90px;
        }

        /* ===================== لوحة النقاط ===================== */
        .scoreboard {
            display: grid;
            grid-template-columns: 1fr auto 1fr;
            align-items: center;
            gap: 12px;
            margin-bottom: 20px;
        }

        .team {
            background: var(--surface);
            border-radius: var(--radius);
            padding: 14px;
            text-align: center;
            box-shadow: var(--shadow);
            border-top: 4px solid var(--accent);
        }

        .team:last-child {
            border-top-color: var(--warning);
        }

        .team span {
            display: block;
            color: var(--muted);
            font-size: 0.95rem;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        .team strong {
            font-size: 2rem;
            font-weight: 900;
        }

        .team.bump {
            animation: bump 0.5s ease;
        }

        @keyframes bump {
            0% { transform: scale(1); }
            50% { transform: scale(1.12); }
            100% { transform: scale(1); }
        }

        .vs {
            font-weight: 900;
            color: var(--muted);
            font-size: 1.2rem;
        }

        /* ===================== الفلاتر والتقدم ===================== */
        .filters {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 12px;
            margin-bottom: 18px;
        }

        .progress-wrap {
            margin-bottom: 22px;
        }

        .progress-text {
            display: flex;
            justify-content: space-between;
            font-size: 0.95rem;
            color: var(--muted);
            margin-bottom: 6px;
        }

        .progress-bar {
            height: 10px;
            background: var(--surface-2);
            border-radius: 999px;
            overflow: hidden;
        }

        #progressFill {
            height: 100%;
            width: 0%;
            background: linear-gradient(90deg, var(--primary), var(--accent));
            border-radius: 999px;
            transition: width 0.5s ease;
        }

        /* ===================== بطاقة السؤال ===================== */
        .card-wrap {
            perspective: 1200px;
        }

        .card {
            background: var(--surface);
            border-radius: 24px;
            padding: 28px 22px;
            box-shadow: var(--shadow);
            min-height: 380px;
            display: flex;
            flex-direction: column;
            gap: 18px;
            border: 1px solid var(--surface-2);
        }

        .card.enter {
            animation: cardIn 0.5s ease;
        }

        @keyframes cardIn {
            from { opacity: 0; transform: rotateX(-12deg) scale(0.96); }
            to { opacity: 1; transform: rotateX(0) scale(1); }
        }

        .badges {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .badge {
            font-size: 0.85rem;
            padding: 4px 12px;
            border-radius: 999px;
            background: var(--surface-2);
            color: var(--text);
        }

        .badge.diff-easy { background: #065f46; }
        .badge.diff-medium { background: #78350f; }
        .badge.diff-hard { background: #7f1d1d; }

        #questionText {
            font-size: clamp(1.3rem, 4vw, 1.8rem);
            font-weight: 800;
            line-height: 1.8;
            text-align: center;
            flex: 1;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* ===================== المؤقت ===================== */
        .timer-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            flex-wrap: wrap;
        }

        .timer {
            font-size: 1.8rem;
            font-weight: 900;
            min-width: 60px;
            text-align: center;
            font-variant-numeric: tabular-nums;
        }

        .timer-controls {
            display: flex;
            gap: 8px;
        }

        .timer-bar {
            height: 8px;
            background: var(--surface-2);
            border-radius: 999px;
            overflow: hidden;
        }

        #timerFill {
            height: 100%;
            width: 100%;
            background: var(--accent);
            transition: width 0.9s linear, background 0.3s ease;
        }

        #timerFill.low {
            background: var(--danger);
        }

        /* ===================== الجواب والتسجيل ===================== */
        #revealBtn {
            align-self: center;
            width: 100%;
            max-width: 360px;
        }

        .answer {
            background: linear-gradient(135deg, #064e3b, #0f766e);
            border-radius: var(--radius);
            padding: 18px;
            text-align: center;
            animation: revealIn 0.6s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .answer span {
            display: block;
            font-size: 0.9rem;
            color: #a7f3d0;
        }

        .answer p {
            font-size: 1.4rem;
            font-weight: 800;
            color: #ecfdf5;
        }

        @keyframes revealIn {
            from { opacity: 0; transform: scale(0.85) translateY(10px); filter: blur(4px); }
            to { opacity: 1; transform: scale(1) translateY(0); filter: blur(0); }
        }

        .award {
            text-align: center;
            display: flex;
            flex-direction: column;
            gap: 10px;
            align-items: center;
        }

        .award p {
            color: var(--muted);
        }

        .award-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            justify-content: center;
        }

        #awardStatus {
            color: var(--accent);
            font-weight: 700;
            min-height: 1.5em;
        }

        /* ===================== أزرار التنقل ===================== */
        .nav-btns {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin-top: 22px;
        }

        .nav-btns button {
            padding: 14px 8px;
            font-weight: 700;
        }

        #emptyMsg {
            text-align: center;
            color: var(--warning);
            margin-top: 20px;
            font-weight: 700;
        }

        /* ===================== قسم الإضافة ===================== */
        .form-card {
            background: var(--surface);
            border-radius: 24px;
            padding: 26px 22px;
            box-shadow: var(--shadow);
            display: flex;
            flex-direction: column;
            gap: 16px;
        }

        .form-card h2 {
            font-size: 1.5rem;
        }

        .form-card h3 {
            margin-top: 10px;
            color: var(--muted);
        }

        .form-row {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 12px;
        }

        #formMsg {
            font-weight: 700;
            min-height: 1.5em;
        }

        #formMsg.ok { color: var(--accent); }
        #formMsg.err { color: var(--danger); }

        #customList {
            list-style: none;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        #customList li {
            background: var(--bg);
            border: 1px solid var(--surface-2);
            border-radius: 12px;
            padding: 12px;
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            gap: 10px;
        }

        #customList small {
            display: block;
            color: var(--muted);
        }

        #customList .del-btn {
            background: var(--danger);
            color: #fff;
            padding: 6px 12px;
            font-size: 0.85rem;
            flex-shrink: 0;
        }

        .empty-list {
            color: var(--muted);
            text-align: center;
        }

        /* ===================== التجاوب مع الجوال ===================== */
        @media (max-width: 600px) {
            .topbar {
                justify-content: center;
            }

            .hero {
                padding: 40px 16px;
            }

            button.big {
                width: 100%;
                padding: 16px;
            }

            .card {
                min-height: 0;
                padding: 22px 14px;
            }

            .nav-btns {
                grid-template-columns: 1fr;
            }

            .nav-btns button {
                width: 100%;
            }

            .timer {
                font-size: 1.5rem;
            }

            .team strong {
                font-size: 1.6rem;
            }
        }

        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after {
                animation: none !important;
                transition: none !important;
            }
        }
    </style>
</head>
<body>

    <!-- ===================== الشريط العلوي ===================== -->
    <header class="topbar">
        <div class="brand">🎯 سين جيم</div>
        <nav>
            <button id="navHome" class="ghost small">الرئيسية</button>
            <button id="navAdd" class="ghost small">إضافة سؤال</button>
            <button id="muteBtn" class="ghost small">🔊 الصوت: مفعل</button>
        </nav>
    </header>

    <main>

        <!-- ===================== شاشة البداية ===================== -->
        <section id="startView" class="view active">
            <div class="hero">
                <h1>سين جيم</h1>
                <p>لعبة أسئلة وأجوبة تفاعلية بين فريقين. اختر التصنيف ومستوى الصعوبة، واجمع أكبر عدد من النقاط قبل انتهاء الوقت!</p>
                <div class="team-inputs">
                    <label>اسم الفريق الأول
                        <input id="team1Name" value="الفريق الأول" maxlength="20">
                    </label>
                    <label>اسم الفريق الثاني
                        <input id="team2Name" value="الفريق الثاني" maxlength="20">
                    </label>
                </div>
                <button id="startBtn" class="primary big">ابدأ اللعب</button>
            </div>
        </section>

        <!-- ===================== شاشة اللعب ===================== -->
        <section id="gameView" class="view">

            <!-- لوحة النقاط -->
            <div class="scoreboard">
                <div class="team" id="team1Box">
                    <span id="teamLabel1">الفريق الأول</span>
                    <strong id="score1">0</strong>
                </div>
                <div class="vs">VS</div>
                <div class="team" id="team2Box">
                    <span id="teamLabel2">الفريق الثاني</span>
                    <strong id="score2">0</strong>
                </div>
            </div>

            <!-- الفلاتر -->
            <div class="filters">
                <label>التصنيف
                    <select id="catFilter"></select>
                </label>
                <label>مستوى الصعوبة
                    <select id="diffFilter">
                        <option value="all">الكل</option>
                        <option value="easy">سهل</option>
                        <option value="medium">متوسط</option>
                        <option value="hard">صعب</option>
                    </select>
                </label>
            </div>

            <!-- شريط التقدم -->
            <div class="progress-wrap">
                <div class="progress-text">
                    <span id="progressText">تم حل 0 من 0</span>
                    <span id="progressPercent">0%</span>
                </div>
                <div class="progress-bar">
                    <div id="progressFill"></div>
                </div>
            </div>

            <!-- بطاقة السؤال -->
            <div class="card-wrap">
                <article class="card" id="card">
                    <div class="badges">
                        <span class="badge" id="catBadge"></span>
                        <span class="badge" id="diffBadge"></span>
                    </div>

                    <h2 id="questionText"></h2>

                    <div class="timer-row">
                        <div class="timer" id="timerText">20</div>
                        <div class="timer-controls">
                            <button id="timerToggle" class="ghost small">إيقاف مؤقت</button>
                            <button id="timerReset" class="ghost small">إعادة التشغيل</button>
                        </div>
                    </div>
                    <div class="timer-bar">
                        <div id="timerFill"></div>
                    </div>

                    <button id="revealBtn" class="primary">إظهار الجواب</button>

                    <div id="answerBox" class="answer hidden">
                        <span>الجواب</span>
                        <p id="answerText"></p>
                    </div>

                    <div id="awardBox" class="award hidden">
                        <p>من ربح النقطة؟</p>
                        <div class="award-buttons">
                            <button id="award1" class="team-btn">+1 للفريق الأول</button>
                            <button id="award2" class="team-btn second">+1 للفريق الثاني</button>
                            <button id="awardNone" class="ghost small">لا أحد</button>
                        </div>
                        <div id="awardStatus"></div>
                    </div>
                </article>
            </div>

            <!-- أزرار التنقل -->
            <div class="nav-btns">
                <button id="prevBtn" class="ghost">السؤال السابق</button>
                <button id="randomBtn" class="ghost">سؤال عشوائي</button>
                <button id="nextBtn" class="primary">السؤال التالي</button>
            </div>

            <p id="emptyMsg" class="hidden">لا توجد أسئلة مطابقة لهذا الاختيار. جرّب تغيير التصنيف أو الصعوبة.</p>
        </section>

        <!-- ===================== قسم إضافة الأسئلة ===================== -->
        <section id="addView" class="view">
            <div class="form-card">
                <h2>إضافة سؤال جديد</h2>
                <form id="addForm">
                    <label>نص السؤال
                        <textarea id="newQ" maxlength="300" placeholder="اكتب السؤال هنا..."></textarea>
                    </label>
                    <label>الجواب
                        <input id="newA" maxlength="120" placeholder="اكتب الجواب هنا...">
                    </label>
                    <div class="form-row">
                        <label>التصنيف
                            <select id="newCat"></select>
                        </label>
                        <label>الصعوبة
                            <select id="newDiff">
                                <option value="easy">سهل</option>
                                <option value="medium">متوسط</option>
                                <option value="hard">صعب</option>
                            </select>
                        </label>
                    </div>
                    <button type="submit" class="primary">حفظ السؤال</button>
                    <p id="formMsg"></p>
                </form>

                <h3>الأسئلة المضافة by المستخدم</h3>
                <ul id="customList"></ul>
            </div>
        </section>

    </main>

    <script>
        /* =====================================================================
           سين جيم - منطق اللعبة
           ===================================================================== */

        /* ---------- الثوابت ---------- */
        const TIME_LIMIT = 20;                       // مدة المؤقت بالثواني
        const STORAGE_KEY = 'sinjam_custom_questions'; // مفتاح التخزين في المتصفح

        const CATEGORIES = {
            culture: 'ثقافة عامة',
            science: 'علوم',
            tech: 'تقنية وأمن سيبراني',
            sports: 'رياضة',
            puzzles: 'ذكاء وألغاز'
        };

        const DIFFICULTIES = {
            easy: 'سهل',
            medium: 'متوسط',
            hard: 'صعب'
        };

        /* ---------- بنك الأسئلة الجاهز (15 سؤالاً) ---------- */
        const DEFAULT_QUESTIONS = [
            // ثقافة عامة
            { id: 'd1',  cat: 'culture', diff: 'easy',   q: 'ما عاصمة اليابان؟', a: 'طوكيو' },
            { id: 'd2',  cat: 'culture', diff: 'medium', q: 'ما عاصمة كندا؟', a: 'أوتاوا' },
            { id: 'd3',  cat: 'culture', diff: 'hard',   q: 'ما أكبر محيطات العالم مساحةً؟', a: 'المحيط الهادئ' },

            // علوم
            { id: 'd4',  cat: 'science', diff: 'easy',   q: 'كم عدد كواكب المجموعة الشمسية؟', a: '8 كواكب' },
            { id: 'd5',  cat: 'science', diff: 'medium', q: 'ما الغاز الذي تمتصه النباتات أثناء عملية البناء الضوئي؟', a: 'ثاني أكسيد الكربون' },
            { id: 'd6',  cat: 'science', diff: 'hard',   q: 'ما العدد الذري للكربون في الجدول الدوري؟', a: '6' },

            // تقنية وأمن سيبراني
            { id: 'd7',  cat: 'tech',    diff: 'easy',   q: 'ما الذي تعنيه اختصارات HTML؟', a: 'لغة ترميز النص التشعبي (HyperText Markup Language)' },
            { id: 'd8',  cat: 'tech',    diff: 'medium', q: 'ما اسم الهجوم الذي يخدع المستخدم برسائل مزيفة لسرقة بياناته؟', a: 'التصيد الاحتيالي (Phishing)' },
            { id: 'd9',  cat: 'tech',    diff: 'hard',   q: 'ما البروتوكول الذي يشفّر الاتصال في موقع يبدأ برابط HTTPS؟', a: 'بروتوكول TLS (أمان طبقة النقل)' },

            // رياضة
            { id: 'd10', cat: 'sports',  diff: 'easy',   q: 'كم لاعباً يشارك في فريق كرة القدم داخل الملعب؟', a: '11 لاعباً' },
            { id: 'd11', cat: 'sports',  diff: 'medium', q: 'كم حلقة تتكون منها شعار الألعاب الأولمبية؟', a: '5 حلقات' },
            { id: 'd12', cat: 'sports',  diff: 'hard',   q: 'في أي عام أُقيمت أول دورة ألعاب أولمبية حديثة؟', a: 'عام 1896 في أثينا' },

            // ذكاء وألغاز
            { id: 'd13', cat: 'puzzles', diff: 'easy',   q: 'ما الشيء الذي كلما أخذت منه ازداد حجمه؟', a: 'الحفرة' },
            { id: 'd14', cat: 'puzzles', diff: 'medium', q: 'ما الشيء الذي له أسنان ولا يستطيع العض؟', a: 'المشط' },
            { id: 'd15', cat: 'puzzles', diff: 'hard',   q: 'لديّ مفاتيح كثيرة لكنني لا أفتح أي باب، فما أنا؟', a: 'لوحة المفاتيح' }
        ];

        /* ---------- حالة اللعبة ---------- */
        let allQuestions = [];       // كل الأسئلة (الجاهزة + المضافة)
        let filteredQuestions = [];  // الأسئلة بعد تطبيق الفلاتر
        let currentIndex = 0;        // فهرس السؤال الحالي داخل filteredQuestions
        let questionStates = {};     // حالة كل سؤال: هل تم كشف الجواب؟ ومن ربح النقطة؟
        let scores = { 1: 0, 2: 0 }
