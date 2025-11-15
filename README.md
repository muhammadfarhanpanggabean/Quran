# Quran<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Game Hafalan Al-Qur'an</title>
    <style>
        /* --- Font dan Tampilan Dasar --- */
        @import url('https://fonts.googleapis.com/css2?family=Scheherazade+New:wght@400;700&family=Noto+Sans:wght@400;700&display=swap');

        :root {
            --primary-color: #00796b; /* Hijau Tua */
            --primary-light: #e0f2f1; /* Hijau Sangat Muda */
            --secondary-color: #005c4b; /* Hijau Lebih Tua */
            --correct-color: #00796b;
            --correct-bg: #e0f2f1;
            --wrong-color: #c62828;
            --wrong-bg: #ffebee;
            --text-dark: #333;
            --text-light: #555;
            --border-color: #ddd;
            --bg-light: #f0ffef; /* Warna latar belakang yang lebih cerah/islami */
            --bg-white: #ffffff;
            --bg-loading: rgba(255, 255, 255, 0.8);
            --timer-color: #d32f2f; /* Merah untuk timer */
        }

        body {
            font-family: 'Noto Sans', sans-serif;
            background-color: var(--bg-light);
            color: var(--text-dark);
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            min-height: 100vh;
        }

        .container {
            width: 100%;
            max-width: 800px;
            background-color: var(--bg-white);
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
            overflow: hidden;
        }

        /* --- Layar (Screen) --- */
        .screen {
            padding: 25px 30px;
        }

        #game-screen, #results-screen {
            display: none;
        }

        /* --- Judul Section --- */
        .screen h1, .screen h2 {
            color: var(--secondary-color);
            border-bottom: 2px solid var(--primary-light);
            padding-bottom: 10px;
            margin-bottom: 20px;
        }
        .screen h3 {
            color: var(--primary-color);
            margin-top: 25px;
            margin-bottom: 15px;
        }


        /* --- Tombol --- */
        .btn {
            display: inline-block;
            padding: 12px 25px;
            font-size: 1rem;
            font-weight: 700;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            transition: background-color 0.3s, transform 0.2s;
            text-align: center;
        }
        
        .btn-primary {
            background-color: var(--primary-color);
            color: white;
            width: 100%;
            margin-top: 20px;
            box-shadow: 0 4px 0 var(--secondary-color);
        }
        .btn-primary:hover {
            background-color: var(--secondary-color);
            transform: translateY(1px);
            box-shadow: 0 3px 0 var(--secondary-color);
        }
        .btn-primary:disabled {
            background-color: #ccc;
            cursor: not-allowed;
            transform: none;
            box-shadow: none;
        }

        .btn-secondary {
            background-color: var(--bg-light);
            color: var(--text-dark);
            border: 1px solid var(--border-color);
        }
        .btn-secondary:hover {
            background-color: #e0e6ec;
        }
        
        /* --- Timer Kuis --- */
        #quiz-timer {
            text-align: center;
            padding: 12px;
            background-color: var(--timer-color);
            color: white;
            font-weight: 700;
            font-size: 1.3rem;
            border-radius: 8px;
            margin-bottom: 25px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 10;
        }
        #timer-countdown.danger {
            animation: pulse 1s infinite;
        }
        @keyframes pulse {
            0% { background-color: var(--timer-color); }
            50% { background-color: #f44336; }
            100% { background-color: var(--timer-color); }
        }

        /* --- Teks Arab --- */
        .arabic-text {
            font-family: 'Scheherazade New', serif; 
            font-size: 2.2rem;
            line-height: 2;
            text-align: right;
            direction: rtl;
            margin: 20px 0;
            color: #000;
        }
        
        /* --- Setup Screen Adjustments --- */
        .juz-controls {
            display: flex;
            gap: 10px;
            margin-bottom: 15px;
        }
        .juz-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(60px, 1fr)); /* Ukuran Juz lebih besar */
            gap: 8px;
            max-height: 250px;
            overflow-y: auto;
            border: 1px solid var(--border-color);
            padding: 15px;
            border-radius: 8px;
            background-color: #fafafa;
        }
        .juz-item input[type="checkbox"]:checked + label {
            background-color: var(--primary-color);
            color: white;
            border-color: var(--secondary-color);
        }
        .juz-item label {
            font-weight: 700;
        }
        
        .error-message {
            background-color: var(--wrong-bg);
            color: var(--wrong-color);
            border: 1px solid var(--wrong-color);
            padding: 10px;
            border-radius: 8px;
            margin-bottom: 15px;
            text-align: center;
            font-weight: 600;
        }

        /* --- Game Screen Adjustments --- */
        #question-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-size: 1.1rem;
            font-weight: 700;
            color: var(--text-light);
            margin-bottom: 20px;
            padding: 5px 0;
            border-bottom: 1px solid var(--primary-light);
        }

        .option-label {
            display: flex; /* Menggunakan flex untuk alignment */
            align-items: center;
            padding: 15px;
            border: 2px solid var(--border-color);
            border-radius: 8px;
            cursor: pointer;
            transition: background-color 0.2s, border-color 0.2s, box-shadow 0.2s;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
        }
        .option-label:hover {
            background-color: var(--primary-light);
            border-color: var(--primary-color);
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        .option-label.correct {
            border: 2px solid var(--correct-color);
            background-color: var(--correct-bg);
            box-shadow: 0 0 10px rgba(0, 121, 107, 0.5); /* Glowing effect */
        }
        .option-label.wrong {
            border: 2px solid var(--wrong-color);
            background-color: var(--wrong-bg);
        }

        .option-label .radio-btn {
            min-width: 20px; /* Memastikan ruang yang cukup */
            height: 20px;
            border: 2px solid #ccc;
            border-radius: 50%;
            margin-right: 15px;
            transition: all 0.2s;
        }
        .option-label .option-text {
            flex-grow: 1; /* Memastikan teks mengambil sisa ruang */
            font-family: 'Scheherazade New', serif;
            font-size: 1.8rem;
            direction: rtl;
            text-align: right;
        }
        .option-label .option-text.non-arabic {
            font-family: 'Noto Sans', sans-serif;
            direction: ltr;
            text-align: left;
            font-size: 1.2rem;
            font-weight: 600;
        }
        .option-label input[type="radio"]:checked + .radio-btn {
            border-color: var(--primary-color);
            background-color: var(--primary-color);
        }
        
        /* --- Area Feedback --- */
        #feedback-area {
            margin-top: 25px;
            padding: 20px;
            border-radius: 8px;
        }

        /* --- Hasil Akhir --- */
        #summary {
            background-color: var(--primary-light);
            padding: 30px;
            border-radius: 12px;
            text-align: center;
            margin-bottom: 30px;
            border: 2px solid var(--primary-color);
        }
        #final-score {
            font-size: 4rem;
            color: var(--secondary-color);
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }
        
        /* Penyesuaian responsif untuk mobile */
        @media (max-width: 600px) {
            body {
                padding: 10px;
            }
            .screen {
                padding: 15px;
            }
            .option-label .option-text {
                font-size: 1.5rem;
            }
            .arabic-text {
                font-size: 1.8rem;
            }
            .juz-container {
                grid-template-columns: repeat(auto-fill, minmax(45px, 1fr));
            }
        }

    </style>
</head>
<body>

    <main class="container">

        <section id="setup-screen" class="screen">
            <h1>Game Hafalan Al-Qur'an</h1>
            <p>Uji hafalan Anda dengan kuis pilihan ganda yang disesuaikan berdasarkan Juz dan tingkat kesulitan.</p>
            <form id="setup-form">

                <h3>1. Pilih Juz yang Ingin Diuji</h3>
                <div class="juz-controls">
                    <button type="button" id="select-all-juz" class="btn btn-secondary" style="flex: 1;">Pilih Semua</button>
                    <button type="button" id="clear-all-juz" class="btn btn-secondary" style="flex: 1;">Kosongkan Pilihan</button>
                </div>
                <div class="juz-container" id="juz-container"> 
                </div>
                <p id="juz-error" class="error-message" style="display: none;">Silakan pilih minimal satu Juz.</p>
                <div id="general-error" class="error-message" style="display: none;"></div>

                <h3>2. Pilih Jenis Game</h3>
                <div class="option-group" style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px;">
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="gameType" id="game-sambung" value="Sambung Ayat (Lanjutan Ayat)" checked>
                        <label for="game-sambung">1. Sambung Ayat (Lanjutan)</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="gameType" id="game-tebak-lanjutan" value="Tebak Lanjutan Ayat (Potongan)">
                        <label for="game-tebak-lanjutan">2. Tebak Potongan Lanjutan</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="gameType" id="game-tebak-surat" value="Tebak Asal Surah / Juz">
                        <label for="game-tebak-surat">3. Tebak Asal Surah/Juz</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="gameType" id="game-ayat-pertama" value="Tebak Ayat Pertama Surah">
                        <label for="game-ayat-pertama">4. Tebak Ayat Pertama Surah</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="gameType" id="game-ayat-penutup" value="Tebak Ayat Penutup Surah">
                        <label for="game-ayat-penutup">5. Tebak Ayat Penutup Surah</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="gameType" id="game-nomor-ayat" value="Tebak Nomor Ayat">
                        <label for="game-nomor-ayat">6. Tebak Nomor Ayat</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="gameType" id="game-urutkan-ayat" value="Urutkan Potongan Ayat">
                        <label for="game-urutkan-ayat">7. Urutkan Potongan Ayat</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="gameType" id="game-mutasyabihat" value="Mutasyabihat (Kontekstual)">
                        <label for="game-mutasyabihat">8. Mutasyabihat (Kontekstual)</label>
                    </div>
                </div>

                <h3>3. Pilih Tingkat Kesulitan</h3>
                <div class="option-group" style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px;">
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="difficulty" id="level-mudah" value="mudah" checked>
                        <label for="level-mudah">Mudah (25 detik/soal)</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="difficulty" id="level-sedang" value="sedang">
                        <label for="level-sedang">Sedang (20 detik/soal)</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="difficulty" id="level-sulit" value="sulit">
                        <label for="level-sulit">Sulit (15 detik/soal) - Pengecoh Mutasyabihat</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="difficulty" id="level-sangat-sulit" value="sangat sulit">
                        <label for="level-sangat-sulit">Sangat Sulit (10 detik/soal) - Mutasyabihat Ekstrem</label>
                    </div>
                </div>

                <h3>4. Pilih Jumlah Soal</h3>
                <div class="option-group" style="display: flex; flex-wrap: wrap; gap: 10px;">
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="numQuestions" id="num-5" value="5" checked>
                        <label for="num-5">5 Soal</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="numQuestions" id="num-10" value="10">
                        <label for="num-10">10 Soal</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="numQuestions" id="num-15" value="15">
                        <label for="num-15">15 Soal</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="numQuestions" id="num-20" value="20">
                        <label for="num-20">20 Soal</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="numQuestions" id="num-50" value="50">
                        <label for="num-50">50 Soal</label>
                    </div>
                    <div class="radio-option" style="border: 1px solid #ddd; padding: 10px; border-radius: 8px;">
                        <input type="radio" name="numQuestions" id="num-100" value="100">
                        <label for="num-100">100 Soal</label>
                    </div>
                </div>

                <button type="submit" id="start-game-btn" class="btn btn-primary">Mulai Game</button>
            </form>
        </section>

        <section id="game-screen" class="screen">
            <!-- TIMER KUIS DITAMBAHKAN DI SINI -->
            <div id="quiz-timer">
                Waktu Tersisa: <span id="timer-countdown">00:00</span>
            </div>
            
            <div id="question-header">
                Soal <span id="q-num">1</span> dari <span id="q-total">10</span>
            </div>
            
            <h2 id="question-title">Lanjutkan Ayat Berikut:</h2>
           
            <div id="question-text" class="arabic-text">
                ...
            </div>

            <form id="question-form">
                <div id="options-container" class="options-container">
                    <!-- Options will be dynamically inserted here -->
                </div>
                
                <button type="button" id="submit-btn" class="btn btn-primary" disabled>Kirim Jawaban</button>
            </form>

            <div id="feedback-area">
                <p id="feedback-text">Benar!</p>
                <div id="correction-text">
                    <strong>Jawaban yang Benar:</strong>
                    <p id="correct-answer-text" class="arabic-correction"></p>
                    <p id="correction-explanation"></p>
                </div>
            </div>

            <button id="next-btn" class="btn btn-secondary" style="display: none; width: 100%; margin-top: 15px;">
                Lanjut ke Soal Berikutnya
            </button>
            <button id="finish-btn" class="btn btn-primary" style="display: none; width: 100%; margin-top: 15px;">
                Lihat Hasil Akhir
            </button>
        </section>

        <section id="results-screen" class="screen">
            <h2>Hasil Akhir</h2>

            <div id="summary">
                <h3>Ringkasan Nilai</h3>
                <p>Nilai Anda:</p>
                <p id="final-score">0</p>
                <p>
                    <span id="num-correct">0</span> Benar / 
                    <span id="num-wrong">0</span> Salah dari 
                    <span id="num-total">0</span> Soal
                </p>
                <p id="time-status" style="font-style: italic; margin-top: 15px;"></p>
            </div>

            <h3>Daftar Jawaban dan Koreksi</h3>
            <div id="review-container">
                <!-- Review items will be generated here -->
            </div>

            <button id="restart-btn" class="btn btn-primary">Main Lagi</button>
        </section>

    </main>
    
    <!-- Layar Loading -->
    <div id="loading-screen">
        <div class="spinner"></div>
        <h3 style="color: var(--secondary-color);">Sedang Menyiapkan Soal Kuis...</h3>
        <p>Harap tunggu sebentar, kuis Anda sedang dibuat secara acak.</p>
    </div>

    <script type="module">
        // === KONFIGURASI API ===
        const apiKey = ""; 
        const GEMINI_TEXT_MODEL = "gemini-2.5-flash-preview-09-2025";
        const BASE_API_URL = `https://generativelanguage.googleapis.com/v1beta/models/`;
        
        // === SKEMA JSON UNTUK API ===
        // Descriptions are kept technical for the model but use consistent terms.
        const quizResponseSchema = {
            "type": "ARRAY",
            "items": {
                "type": "OBJECT",
                "properties": {
                    "question_text": { "type": "STRING", "description": "Teks pertanyaan dalam bahasa Arab atau nama Surah/Nomor
