<Index.html lang="mn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Шинэ жилийн урилга</title>
    <style>
        @import url('https://googleapis.com');

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            background: radial-gradient(circle at top, #1b2735 0%, #090a0f 100%);
            color: #ffffff;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow-x: hidden;
            position: relative;
        }

        /* Цас орох эффект */
        canvas#snow {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        /* Эхний дугтуй / Урилга нээх хэсэг */
        .cover-screen {
            position: fixed;
            inset: 0;
            background: radial-gradient(circle at center, #1e2d3d 0%, #0b0d13 100%);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
            z-index: 10;
            transition: opacity 0.8s ease, visibility 0.8s ease;
        }

        .cover-screen.hidden {
            opacity: 0;
            visibility: hidden;
        }

        .cover-title {
            font-size: 2.2rem;
            color: #f3c623;
            margin-bottom: 15px;
            text-shadow: 0 0 15px rgba(243, 198, 35, 0.5);
        }

        .open-btn {
            background: linear-gradient(135deg, #f3c623, #d4a017);
            color: #111;
            border: none;
            padding: 15px 35px;
            font-size: 1.1rem;
            font-weight: 700;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 4px 20px rgba(243, 198, 35, 0.4);
            transition: transform 0.2s, box-shadow 0.2s;
            margin-top: 20px;
        }

        .open-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 6px 25px rgba(243, 198, 35, 0.6);
        }

        /* Үндсэн урилгын карт */
        .invitation-card {
            position: relative;
            z-index: 2;
            background: rgba(255, 255, 255, 0.07);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(243, 198, 35, 0.3);
            border-radius: 20px;
            max-width: 500px;
            width: 92%;
            padding: 35px 25px;
            margin: 30px auto;
            text-align: center;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.5);
        }

        .org-name {
            font-size: 0.95rem;
            letter-spacing: 1.5px;
            color: #f3c623;
            font-weight: 600;
            text-transform: uppercase;
            margin-bottom: 10px;
        }

        h1 {
            font-size: 2.4rem;
            margin-bottom: 20px;
            background: linear-gradient(to right, #fff, #f3c623, #fff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .greeting {
            font-size: 1rem;
            line-height: 1.6;
            color: #e0e0e0;
            margin-bottom: 25px;
        }

        .details-box {
            background: rgba(0, 0, 0, 0.35);
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 25px;
            border-left: 4px solid #f3c623;
            text-align: left;
        }

        .detail-item {
            margin-bottom: 12px;
            font-size: 0.98rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .detail-item:last-child {
            margin-bottom: 0;
        }

        .detail-item span.label {
            color: #f3c623;
            font-weight: 600;
            min-width: 110px;
        }

        /* Ирц бүртгэх товч (Google Form) */
        .rsvp-btn {
            display: inline-block;
            background: linear-gradient(135deg, #28a745, #218838);
            color: #ffffff;
            text-decoration: none;
            padding: 15px 30px;
            font-size: 1.05rem;
            font-weight: 700;
            border-radius: 50px;
            margin: 10px 0 25px 0;
            box-shadow: 0 4px 15px rgba(40, 167, 69, 0.4);
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .rsvp-btn:hover {
            transform: scale(1.04);
            box-shadow: 0 6px 20px rgba(40, 167, 69, 0.6);
        }

        /* Цаг тоолуур */
        .countdown {
            display: flex;
            justify-content: space-around;
            margin: 15px 0 25px 0;
            gap: 10px;
        }

        .time-box {
            background: rgba(243, 198, 35, 0.12);
            border: 1px solid rgba(243, 198, 35, 0.3);
            border-radius: 12px;
            padding: 12px 8px;
            flex: 1;
        }

        .time-box .num {
            font-size: 1.5rem;
            font-weight: 700;
            color: #f3c623;
            display: block;
        }

        .time-box .txt {
            font-size: 0.75rem;
            color: #ccc;
        }

        .footer-note {
            font-size: 0.9rem;
            color: #bbb;
            margin-top: 15px;
            line-height: 1.5;
        }

        /* Дуу тоглуулах / зогсоох товч */
        .music-control {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 20;
            background: rgba(243, 198, 35, 0.9);
            color: #111;
            border: none;
            width: 48px;
            height: 48px;
            border-radius: 50%;
            font-size: 1.2rem;
            cursor: pointer;
            box-shadow: 0 4px 15px rgba(0,0,0,0.4);
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* Далд YouTube тоглуулагч */
        #yt-player {
            position: fixed;
            top: -1000px;
            left: -1000px;
            width: 1px;
            height: 1px;
            opacity: 0;
            pointer-events: none;
        }
    </style>
</head>
<body>

    <!-- Цас орох дэвсгэр -->
    <canvas id="snow"></canvas>

    <!-- Далд [YouTube] дуу тоглуулагч -->
    <div id="yt-player"></div>

    <!-- Дуу удирдах товч -->
    <button class="music-control" id="musicBtn" onclick="toggleMusic()" title="Ая тоглуулах/зогсоох">🎵</button>

    <!-- 1. Эхлэл дэлгэц (Урилга нээх) -->
    <div class="cover-screen" id="coverScreen">
        <div class="org-name">Хужирт сумын ИТХ, ЗДТГ</div>
        <h2 class="cover-title">✨ Шинэ жилийн Урилга ✨</h2>
        <p style="color: #ccc; max-width: 350px;">Танд баярын мэнд хүргэе! Доорх товч дээр дарж урилгаа нээнэ үү.</p>
        <button class="open-btn" onclick="openInvitation()">📩 Урилга нээх</button>
    </div>

    <!-- 2. Үндсэн урилга -->
    <div class="invitation-card">
        <!-- Энд байгууллагын нэрээ бичнэ -->
        <div class="Хужирт сумын ИТХ, ЗДТГ"></div>
        <h1>УРИЛГА</h1>

        <p class="greeting">
            Эрхэм хүндэт та бүхнийг<br>
            байгууллагынхаа <strong>Шинэ жилийн баярын цэнгүүнд</strong> хүрэлцэн ирэхийг урьж байна.
        </p>

        <!-- Үндсэн мэдээлэл -->
        <div class="details-box">
            <div class="detail-item">
                <span class="label">📅 Огноо:</span>
                <span>2026 оны 12-р сарын 26-нд</span>
            </div>
            <div class="detail-item">
                <span class="label">⏰ Цаг:</span>
                <span>17:00 цагт</span>
            </div>
            <div class="detail-item">
                <span class="label">📍 Байршил:</span>
                <span>Морьтон ресторан</span>
            </div>
            <div class="detail-item">
                <span class="label">👔 Хувцаслалт:</span>
                <span>Гоёлын</span>
            </div>
        </div>

        <!-- Google Forms ирц бүртгэх товч -->
        <p style="font-size: 0.9rem; color: #e0e0e0; margin-bottom: 5px;">Та оролцох эсэхээ доорх товчоор баталгаажуулна уу:</p>
        <a href="https://forms.gle/dzYPPh7hMKJeexQcA" target="_blank" class="rsvp-btn">
            ✅ Ирэх / Ирэхгүй сонгох
        </a>

        <!-- Баяр болох хүртэлх хугацаа -->
        <p style="font-size: 0.85rem; color: #f3c623;">Баяр болох хүртэл:</p>
        <div class="countdown">
            <div class="time-box"><span class="num" id="days">00</span><span class="txt">Өдөр</span></div>
            <div class="time-box"><span class="num" id="hours">00</span><span class="txt">Цаг</span></div>
            <div class="time-box"><span class="num" id="minutes">00</span><span class="txt">Минут</span></div>
            <div class="time-box"><span class="num" id="seconds">00</span><span class="txt">Секунд</span></div>
        </div>

        <p class="footer-note">
Танан цагаан цас бударсан тансаг сайхан баяр ирлээ.
Шинэхэн бvхний эхлэл шинэ жил хаяанд ирлээ.
Хөнгөн аялгуу сэтгэл гижигднэм.
Хүсэл мөрөөдөл ирээдүйг хөглөнөм.
Ирж буй шинэ оны баярын мэнд хvргэе
Хуучин оноо үдэж, ирж буй шинэ оноо аз жаргал амжилт бүтээлээр дүүрэн хамтдаа угтацгаая. 🥂
Ирэх эсэхээ доор мэдэгдээрэй! <br><br>
            <strong></strong>
        </p>
    </div>

    <!-- YouTube IFrame API ачаалах -->
    <script src="https://youtube.com"></script>
    <script>
        let player;
        let isPlaying = false;
        const musicBtn = document.getElementById('musicBtn');

        // YouTube тоглуулагч бэлтгэх ([aAkMkVFwAoo = Mariah Carey - All I Want for Christmas Is You](https://www.youtube.com/watch?v=aAkMkVFwAoo&list=RDaAkMkVFwAoo&start_radio=1))
        function onYouTubeIframeAPIReady() {
            player = new YT.Player('yt-player', {
                height: '1',
                width: '1',
                videoId: 'aAkMkVFwAoo',
                playerVars: {
                    'autoplay': 0,
                    'controls': 0,
                    'loop': 1,
                    'playlist': 'aAkMkVFwAoo'
                },
                events: {
                    'onStateChange': function(event) {
                        if (event.data === YT.PlayerState.ENDED) {
                            player.playVideo();
                        }
                    }
                }
            });
        }

        // Урилга нээх ба YouTube дуу эхлүүлэх
        function openInvitation() {
            document.getElementById('coverScreen').classList.add('hidden');
            if (player && typeof player.playVideo === 'function') {
                player.playVideo();
                isPlaying = true;
                musicBtn.textContent = '🔊';
            }
        }

        function toggleMusic() {
            if (!player || typeof player.playVideo !== 'function') return;
            if (isPlaying) {
                player.pauseVideo();
                musicBtn.textContent = '🔇';
            } else {
                player.playVideo();
                musicBtn.textContent = '🔊';
            }
            isPlaying = !isPlaying;
        }

        // Цаг тоолуур (Огноо, цагаа энд тохируулна уу)
        const eventDate = new Date("2026-12-26T17:00:00").getTime();

        setInterval(() => {
            const now = new Date().getTime();
            const distance = eventDate - now;

            if (distance > 0) {
                document.getElementById("days").innerText = Math.floor(distance / (1000 * 60 * 60 * 24));
                document.getElementById("hours").innerText = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                document.getElementById("minutes").innerText = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
                document.getElementById("seconds").innerText = Math.floor((distance % (1000 * 60)) / 1000);
            }
        }, 1000);

        // Цас орох анимац
        const canvas = document.getElementById('snow');
        const ctx = canvas.getContext('2d');
        let width = canvas.width = window.innerWidth;
        let height = canvas.height = window.innerHeight;

        window.addEventListener('resize', () => {
            width = canvas.width = window.innerWidth;
            height = canvas.height = window.innerHeight;
        });

        const flakes = Array.from({ length: 80 }, () => ({
            x: Math.random() * width,
            y: Math.random() * height,
            r: Math.random() * 3 + 1,
            d: Math.random() * 1 + 0.5
        }));

        function drawSnow() {
            ctx.clearRect(0, 0, width, height);
            ctx.fillStyle = "rgba(255, 255, 255, 0.8)";
            ctx.beginPath();
            for (let f of flakes) {
                ctx.moveTo(f.x, f.y);
                ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
            }
            ctx.fill();
            updateSnow();
            requestAnimationFrame(drawSnow);
        }

        function updateSnow() {
            for (let f of flakes) {
                f.y += f.d;
                f.x += Math.sin(f.y * 0.01) * 0.5;
                if (f.y > height) {
                    f.y = 0;
                    f.x = Math.random() * width;
                }
            }
        }
        drawSnow();
    </script>
</body>
