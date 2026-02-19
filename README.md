# ic2485herman-gif.-GitHub.-io
game belajar (letakkan di vs code atau acode mu) 
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Coba Menulis & Mewarnai</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        
        body {
            font-family: 'Comic Sans MS', 'Arial Rounded', sans-serif;
            background: linear-gradient(145deg, #6c5ce7, #a363d9);
            min-height: 100vh;
            padding: 10px;
        }
        
        .container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 30px;
            padding: 15px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.3);
        }
        
        h1 {
            text-align: center;
            color: #ff7675;
            font-size: 2em;
            text-shadow: 2px 2px 0 #ffeaa7;
            margin-bottom: 10px;
        }
        
        /* Menu */
        .menu {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-bottom: 15px;
        }
        
        .btn-menu {
            padding: 10px 20px;
            border: none;
            border-radius: 40px;
            font-size: 1.2em;
            font-weight: bold;
            background: #fdcb6e;
            color: #2d3436;
            cursor: pointer;
            box-shadow: 0 4px 0 #b2853b;
            transition: 0.1s;
            flex: 1;
            max-width: 150px;
        }
        
        .btn-menu:active {
            transform: translateY(4px);
            box-shadow: none;
        }
        
        .btn-menu.aktif {
            background: #00b894;
            color: white;
            box-shadow: 0 4px 0 #008b6d;
        }
        
        /* Area konten */
        .area {
            background: #f5f6fa;
            border-radius: 20px;
            padding: 15px;
            box-shadow: inset 0 0 8px rgba(0,0,0,0.1);
        }
        
        /* Halaman */
        .halaman {
            display: none;
        }
        
        .halaman.aktif {
            display: block;
        }
        
        /* ========== HALAMAN MENULIS ========== */
        .contoh-huruf {
            text-align: center;
            font-size: 2.5em;
            color: #0984e3;
            margin: 5px 0;
            letter-spacing: 5px;
        }
        
        .canvas-wrapper {
            background: white;
            border-radius: 20px;
            padding: 8px;
            box-shadow: 0 4px 0 #b2bec3;
            margin: 10px 0;
        }
        
        canvas {
            display: block;
            width: 100%;
            height: auto;
            background: white;
            border-radius: 15px;
            border: 3px solid #74b9ff;
            cursor: crosshair;
            touch-action: none;
            max-width: 450px;
            margin: 0 auto;
        }
        
        .toolbar {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            justify-content: center;
            margin: 10px 0;
        }
        
        .btn {
            padding: 8px 12px;
            border: none;
            border-radius: 30px;
            font-size: 1em;
            font-weight: bold;
            cursor: pointer;
            box-shadow: 0 3px 0 #7f8c8d;
            transition: 0.1s;
            min-width: 60px;
        }
        
        .btn:active {
            transform: translateY(3px);
            box-shadow: none;
        }
        
        .btn-hitam { background: #2d3436; color: white; }
        .btn-merah { background: #d63031; color: white; }
        .btn-kuning { background: #fdcb6e; color: #2d3436; }
        .btn-hapus { background: #95a5a6; color: white; }
        
        .warna-kotak {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            justify-content: center;
            margin: 10px 0;
        }
        
        .warna {
            width: 40px;
            height: 40px;
            border-radius: 12px;
            border: 2px solid white;
            box-shadow: 0 3px 0 #b2bec3;
            cursor: pointer;
        }
        
        .warna:active {
            transform: translateY(3px);
            box-shadow: none;
        }
        
        /* ========== HALAMAN MEWARNAI ========== */
        .judul-mewarnai {
            text-align: center;
            background: #e17055;
            color: white;
            padding: 5px 15px;
            border-radius: 30px;
            display: inline-block;
            margin: 0 auto 15px;
            font-size: 1.3em;
        }
        
        .grid-mewarnai {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            max-width: 350px;
            margin: 20px auto;
        }
        
        .kotak-warna-besar {
            aspect-ratio: 1/1;
            border-radius: 20px;
            border: 4px solid #2d3436;
            cursor: pointer;
            box-shadow: 0 6px 0 #7f8c8d;
            transition: 0.1s;
        }
        
        .kotak-warna-besar:active {
            transform: translateY(6px);
            box-shadow: none;
        }
        
        /* Warna dasar */
        .warna-merah { background-color: #d63031; }
        .warna-biru { background-color: #0984e3; }
        .warna-kuning { background-color: #fdcb6e; }
        .warna-hijau { background-color: #00b894; }
        .warna-ungu { background-color: #6c5ce7; }
        .warna-pink { background-color: #e84342; }
        .warna-orange { background-color: #e17055; }
        .warna-coklat { background-color: #b2853b; }
        .warna-putih { background-color: #ffffff; }
        
        .pilihan-warna {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            justify-content: center;
            margin: 20px 0;
        }
        
        .warna-bulatan {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            border: 3px solid white;
            box-shadow: 0 4px 0 #b2bec3;
            cursor: pointer;
        }
        
        .warna-bulatan:active {
            transform: translateY(4px);
            box-shadow: none;
        }
        
        .warna-bulatan.aktif {
            border: 4px solid #2d3436;
            transform: scale(1.1);
        }
        
        /* Feedback */
        .feedback-box {
            background: #dfe6e9;
            border-radius: 40px;
            padding: 12px;
            text-align: center;
            margin: 15px 0;
        }
        
        .feedback-emoji {
            font-size: 2.5em;
        }
        
        .feedback-text {
            font-size: 1.3em;
            font-weight: bold;
            color: #2d3436;
        }
        
        .poin {
            background: #ffeaa7;
            border-radius: 30px;
            padding: 5px 15px;
            display: inline-block;
            font-size: 1.3em;
            font-weight: bold;
            border: 2px solid #fdcb6e;
        }
        
        .text-center {
            text-align: center;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎨 MENULIS & MEWARNAI 🎨</h1>
        
        <!-- Menu Pilihan -->
        <div class="menu">
            <button class="btn-menu aktif" id="btnMenulis" onclick="gantiHalaman('menulis')">✏️ MENULIS</button>
            <button class="btn-menu" id="btnMewarnai" onclick="gantiHalaman('mewarnai')">🖍️ MEWARNAI</button>
        </div>
        
        <!-- HALAMAN MENULIS (CANVAS) -->
        <div id="halamanMenulis" class="halaman aktif">
            <div class="area">
                <div class="text-center" style="margin-bottom: 5px;">
                    <span style="background: #00b894; color: white; padding: 3px 15px; border-radius: 30px;">✏️ AYO MENULIS</span>
                </div>
                
                <!-- Contoh huruf -->
                <div class="contoh-huruf">
                    A B C 1 2 3
                </div>
                
                <!-- Canvas untuk menulis -->
                <div class="canvas-wrapper">
                    <canvas id="canvasTulis" width="400" height="200"></canvas>
                </div>
                
                <!-- Toolbar menulis -->
                <div class="toolbar">
                    <button class="btn btn-hitam" onclick="pilihWarnaTulis('#000000')">⚫ HITAM</button>
                    <button class="btn btn-merah" onclick="pilihWarnaTulis('#d63031')">🔴 MERAH</button>
                    <button class="btn btn-kuning" onclick="pilihWarnaTulis('#fdcb6e')">🟡 KUNING</button>
                    <button class="btn btn-hapus" onclick="hapusTulisan()">🧹 HAPUS</button>
                </div>
                
                <!-- Pilihan warna cepat -->
                <div class="warna-kotak">
                    <div class="warna" style="background: #000000;" onclick="pilihWarnaTulis('#000000')"></div>
                    <div class="warna" style="background: #d63031;" onclick="pilihWarnaTulis('#d63031')"></div>
                    <div class="warna" style="background: #fdcb6e;" onclick="pilihWarnaTulis('#fdcb6e')"></div>
                    <div class="warna" style="background: #00b894;" onclick="pilihWarnaTulis('#00b894')"></div>
                    <div class="warna" style="background: #0984e3;" onclick="pilihWarnaTulis('#0984e3')"></div>
                    <div class="warna" style="background: #6c5ce7;" onclick="pilihWarnaTulis('#6c5ce7')"></div>
                </div>
                
                <!-- Feedback menulis -->
                <div class="feedback-box">
                    <div class="feedback-emoji" id="emojiTulis">✏️</div>
                    <div class="feedback-text" id="teksTulis">Silakan tulis atau gambar</div>
                </div>
                
                <!-- Poin -->
                <div class="text-center">
                    <span class="poin" id="poinTulis">🏆 0</span>
                </div>
            </div>
        </div>
        
        <!-- HALAMAN MEWARNAI (KOTAK) -->
        <div id="halamanMewarnai" class="halaman">
            <div class="area">
                <div class="text-center">
                    <span class="judul-mewarnai">🎨 AYO MEWARNAI KOTAK</span>
                </div>
                
                <!-- Grid kotak yang bisa diwarnai -->
                <div class="grid-mewarnai" id="gridMewarnai">
                    <div id="kotak1" class="kotak-warna-besar warna-merah" onclick="warnaiKotak('kotak1')"></div>
                    <div id="kotak2" class="kotak-warna-besar warna-biru" onclick="warnaiKotak('kotak2')"></div>
                    <div id="kotak3" class="kotak-warna-besar warna-kuning" onclick="warnaiKotak('kotak3')"></div>
                    <div id="kotak4" class="kotak-warna-besar warna-hijau" onclick="warnaiKotak('kotak4')"></div>
                    <div id="kotak5" class="kotak-warna-besar warna-ungu" onclick="warnaiKotak('kotak5')"></div>
                    <div id="kotak6" class="kotak-warna-besar warna-pink" onclick="warnaiKotak('kotak6')"></div>
                    <div id="kotak7" class="kotak-warna-besar warna-orange" onclick="warnaiKotak('kotak7')"></div>
                    <div id="kotak8" class="kotak-warna-besar warna-coklat" onclick="warnaiKotak('kotak8')"></div>
                    <div id="kotak9" class="kotak-warna-besar warna-putih" onclick="warnaiKotak('kotak9')"></div>
                </div>
                
                <!-- Pilihan warna untuk mewarnai -->
                <div style="text-align: center; margin: 10px 0; font-weight: bold;">PILIH WARNA:</div>
                <div class="pilihan-warna">
                    <div id="pilihMerah" class="warna-bulatan warna-merah aktif" onclick="pilihWarnaMewarnai('merah')"></div>
                    <div id="pilihBiru" class="warna-bulatan warna-biru" onclick="pilihWarnaMewarnai('biru')"></div>
                    <div id="pilihKuning" class="warna-bulatan warna-kuning" onclick="pilihWarnaMewarnai('kuning')"></div>
                    <div id="pilihHijau" class="warna-bulatan warna-hijau" onclick="pilihWarnaMewarnai('hijau')"></div>
                    <div id="pilihUngu" class="warna-bulatan warna-ungu" onclick="pilihWarnaMewarnai('ungu')"></div>
                    <div id="pilihPink" class="warna-bulatan warna-pink" onclick="pilihWarnaMewarnai('pink')"></div>
                </div>
                
                <!-- Tombol reset -->
                <div class="text-center" style="margin: 15px 0;">
                    <button class="btn btn-hapus" onclick="resetKotak()">🔄 RESET SEMUA</button>
                </div>
                
                <!-- Feedback mewarnai -->
                <div class="feedback-box">
                    <div class="feedback-emoji" id="emojiWarna">🎨</div>
                    <div class="feedback-text" id="teksWarna">Klik kotak yang ingin diwarnai</div>
                </div>
            </div>
        </div>
    </div>
    
    <script>
        // ==================== VARIABEL GLOBAL ====================
        // Untuk menulis
        let canvas, ctx;
        let warnaTulis = '#000000';
        let menggambar = false;
        let poin = 0;
        
        // Untuk mewarnai
        let warnaPilihan = 'merah'; // default
        
        // ==================== INISIALISASI ====================
        window.onload = function() {
            // Setup canvas untuk menulis
            canvas = document.getElementById('canvasTulis');
            ctx = canvas.getContext('2d');
            
            // Atur ukuran canvas
            aturUkuranCanvas();
            
            // Setting dasar
            ctx.lineWidth = 5;
            ctx.lineCap = 'round';
            ctx.strokeStyle = warnaTulis;
            
            // Event untuk mouse
            canvas.addEventListener('mousedown', mulaiGambar);
            canvas.addEventListener('mousemove', sedangGambar);
            canvas.addEventListener('mouseup', selesaiGambar);
            canvas.addEventListener('mouseleave', selesaiGambar);
            
            // Event untuk touch (HP)
            canvas.addEventListener('touchstart', mulaiGambar);
            canvas.addEventListener('touchmove', sedangGambar);
            canvas.addEventListener('touchend', selesaiGambar);
            
            // Resize
            window.addEventListener('resize', aturUkuranCanvas);
            
            // Feedback awal
            document.getElementById('teksTulis').innerText = 'Silakan tulis atau gambar';
            document.getElementById('poinTulis').innerHTML = '🏆 0';
        };
        
        // ==================== FUNGSI MENULIS ====================
        function aturUkuranCanvas() {
            // Biarkan canvas menyesuaikan lebar container
            const lebar = canvas.parentElement.clientWidth - 20;
            if (lebar < 400) {
                canvas.width = lebar;
                canvas.height = lebar * 0.5;
            } else {
                canvas.width = 400;
                canvas.height = 200;
            }
            
            // Reset context setelah resize
            ctx.lineWidth = 5;
            ctx.lineCap = 'round';
            ctx.strokeStyle = warnaTulis;
        }
        
        function dapatkanPosisi(e) {
            const rect = canvas.getBoundingClientRect();
            const scaleX = canvas.width / rect.width;
            const scaleY = canvas.height / rect.height;
            
            let clientX, clientY;
            
            if (e.touches) {
                clientX = e.touches[0].clientX;
                clientY = e.touches[0].clientY;
            } else {
                clientX = e.clientX;
                clientY = e.clientY;
            }
            
            return {
                x: (clientX - rect.left) * scaleX,
                y: (clientY - rect.top) * scaleY
            };
        }
        
        function mulaiGambar(e) {
            e.preventDefault();
            menggambar = true;
            
            const pos = dapatkanPosisi(e);
            ctx.beginPath();
            ctx.moveTo(pos.x, pos.y);
            
            // Feedback
            document.getElementById('emojiTulis').innerHTML = '✏️✨';
            document.getElementById('teksTulis').innerText = 'Asyik!';
            if (navigator.vibrate) navigator.vibrate(15);
        }
        
        function sedangGambar(e) {
            if (!menggambar) return;
            e.preventDefault();
            
            const pos = dapatkanPosisi(e);
            
            ctx.strokeStyle = warnaTulis;
            ctx.lineTo(pos.x, pos.y);
            ctx.stroke();
            ctx.beginPath();
            ctx.moveTo(pos.x, pos.y);
        }
        
        function selesaiGambar(e) {
            if (!menggambar) return;
            menggambar = false;
            ctx.beginPath();
            
            // Feedback
            document.getElementById('emojiTulis').innerHTML = '✅';
            document.getElementById('teksTulis').innerText = 'Mantap!';
            if (navigator.vibrate) navigator.vibrate(15);
            
            // Tambah poin
            poin += 1;
            document.getElementById('poinTulis').innerHTML = '🏆 ' + poin;
        }
        
        function pilihWarnaTulis(warna) {
            warnaTulis = warna;
            document.getElementById('emojiTulis').innerHTML = '🎨';
            document.getElementById('teksTulis').innerText = 'Warna diganti';
            if (navigator.vibrate) navigator.vibrate(10);
        }
        
        function hapusTulisan() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            document.getElementById('emojiTulis').innerHTML = '🧹';
            document.getElementById('teksTulis').innerText = 'Bersih!';
            if (navigator.vibrate) navigator.vibrate(20);
        }
        
        // ==================== FUNGSI MEWARNAI ====================
        function pilihWarnaMewarnai(warna) {
            warnaPilihan = warna;
            
            // Hapus class aktif dari semua
            document.getElementById('pilihMerah').classList.remove('aktif');
            document.getElementById('pilihBiru').classList.remove('aktif');
            document.getElementById('pilihKuning').classList.remove('aktif');
            document.getElementById('pilihHijau').classList.remove('aktif');
            document.getElementById('pilihUngu').classList.remove('aktif');
            document.getElementById('pilihPink').classList.remove('aktif');
            
            // Tambah class aktif ke yang dipilih
            if (warna === 'merah') document.getElementById('pilihMerah').classList.add('aktif');
            else if (warna === 'biru') document.getElementById('pilihBiru').classList.add('aktif');
            else if (warna === 'kuning') document.getElementById('pilihKuning').classList.add('aktif');
            else if (warna === 'hijau') document.getElementById('pilihHijau').classList.add('aktif');
            else if (warna === 'ungu') document.getElementById('pilihUngu').classList.add('aktif');
            else if (warna === 'pink') document.getElementById('pilihPink').classList.add('aktif');
            
            // Feedback
            document.getElementById('emojiWarna').innerHTML = '🎨';
            document.getElementById('teksWarna').innerText = 'Warna ' + warna + ' dipilih';
            if (navigator.vibrate) navigator.vibrate(10);
        }
        
        function warnaiKotak(id) {
            const kotak = document.getElementById(id);
            
            // Hapus semua class warna
            kotak.className = 'kotak-warna-besar';
            
            // Tambah class sesuai pilihan
            if (warnaPilihan === 'merah') kotak.classList.add('warna-merah');
            else if (warnaPilihan === 'biru') kotak.classList.add('warna-biru');
            else if (warnaPilihan === 'kuning') kotak.classList.add('warna-kuning');
            else if (warnaPilihan === 'hijau') kotak.classList.add('warna-hijau');
            else if (warnaPilihan === 'ungu') kotak.classList.add('warna-ungu');
            else if (warnaPilihan === 'pink') kotak.classList.add('warna-pink');
            
            // Animasi
            kotak.style.transform = 'scale(0.9)';
            setTimeout(() => {
                kotak.style.transform = 'scale(1)';
            }, 100);
            
            // Feedback
            document.getElementById('emojiWarna').innerHTML = '✨';
            document.getElementById('teksWarna').innerText = 'Berhasil!';
            if (navigator.vibrate) navigator.vibrate(15);
        }
        
        function resetKotak() {
            // Reset ke warna awal
            document.getElementById('kotak1').className = 'kotak-warna-besar warna-merah';
            document.getElementById('kotak2').className = 'kotak-warna-besar warna-biru';
            document.getElementById('kotak3').className = 'kotak-warna-besar warna-kuning';
            document.getElementById('kotak4').className = 'kotak-warna-besar warna-hijau';
            document.getElementById('kotak5').className = 'kotak-warna-besar warna-ungu';
            document.getElementById('kotak6').className = 'kotak-warna-besar warna-pink';
            document.getElementById('kotak7').className = 'kotak-warna-besar warna-orange';
            document.getElementById('kotak8').className = 'kotak-warna-besar warna-coklat';
            document.getElementById('kotak9').className = 'kotak-warna-besar warna-putih';
            
            // Feedback
            document.getElementById('emojiWarna').innerHTML = '🔄';
            document.getElementById('teksWarna').innerText = 'Semua direset';
            if (navigator.vibrate) navigator.vibrate(20);
        }
        
        // ==================== FUNGSI HALAMAN ====================
        function gantiHalaman(halaman) {
            // Sembunyikan semua
            document.getElementById('halamanMenulis').classList.remove('aktif');
            document.getElementById('halamanMewarnai').classList.remove('aktif');
            document.getElementById('btnMenulis').classList.remove('aktif');
            document.getElementById('btnMewarnai').classList.remove('aktif');
            
            // Tampilkan yang dipilih
            if (halaman === 'menulis') {
                document.getElementById('halamanMenulis').classList.add('aktif');
                document.getElementById('btnMenulis').classList.add('aktif');
            } else {
                document.getElementById('halamanMewarnai').classList.add('aktif');
                document.getElementById('btnMewarnai').classList.add('aktif');
            }
        }
    </script>
</body>
</html> 
