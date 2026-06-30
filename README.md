# nihongo
study
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kartu Belajar Kosakata Jepang (28-50)</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <style>
    /* Animasi 3D Flip */
    .perspective-1000 {
      perspective: 1000px;
    }
    .preserve-3d {
      transform-style: preserve-3d;
    }
    .backface-hidden {
      backface-visibility: hidden;
    }
    .rotate-y-180 {
      transform: rotateY(180deg);
    }
    .card-transition {
      transition: transform 0.6s cubic-bezier(0.4, 0, 0.2, 1);
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen flex flex-col font-sans">

  <!-- Header -->
  <header class="bg-indigo-600 text-white shadow-md py-4 px-6 sticky top-0 z-50">
    <div class="max-w-4xl mx-auto flex justify-between items-center">
      <div class="flex items-center space-x-3">
        <i data-lucide="book-open" class="w-8 h-8"></i>
        <div>
          <h1 class="text-xl font-bold tracking-wide">Nihongo Flashcards</h1>
          <p class="text-xs text-indigo-200">Kosakata No. 28 - 50</p>
        </div>
      </div>
      <div class="flex space-x-2">
        <button id="btn-mode-flash" class="bg-indigo-700 hover:bg-indigo-800 px-3 py-1.5 rounded-lg text-sm font-semibold flex items-center gap-1.5 transition">
          <i data-lucide="layers" class="w-4 h-4"></i> Kartu
        </button>
        <button id="btn-mode-quiz" class="bg-indigo-500 hover:bg-indigo-700 px-3 py-1.5 rounded-lg text-sm font-semibold flex items-center gap-1.5 transition opacity-80 hover:opacity-100">
          <i data-lucide="award" class="w-4 h-4"></i> Kuis
        </button>
      </div>
    </div>
  </header>

  <!-- Konten Utama -->
  <main class="flex-grow max-w-4xl w-full mx-auto p-4 md:p-6 flex flex-col justify-center">
    
    <!-- MODE FLASHCARDS -->
    <div id="flashcard-section" class="space-y-6">
      
      <!-- Kontrol & Informasi Atas -->
      <div class="flex flex-col sm:flex-row justify-between items-center bg-white p-4 rounded-xl shadow-sm gap-4">
        <div class="flex items-center gap-3">
          <span class="text-sm font-medium text-slate-500">Progres Belajar:</span>
          <div class="w-36 bg-slate-200 rounded-full h-2.5">
            <div id="progress-bar" class="bg-emerald-500 h-2.5 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
          <span id="progress-text" class="text-xs font-semibold text-emerald-600 bg-emerald-50 px-2 py-0.5 rounded-full">0/23 Dihafal</span>
        </div>
        
        <div class="flex items-center gap-2">
          <button id="btn-shuffle" class="flex items-center gap-1 text-xs font-semibold px-3 py-2 bg-slate-100 hover:bg-indigo-50 hover:text-indigo-600 rounded-lg transition" title="Acak urutan kartu">
            <i data-lucide="shuffle" class="w-3.5 h-3.5"></i> Acak Kartu
          </button>
          <button id="btn-reset" class="flex items-center gap-1 text-xs font-semibold px-3 py-2 bg-slate-100 hover:bg-red-50 hover:text-red-600 rounded-lg transition" title="Reset semua status hafal">
            <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i> Reset Progres
          </button>
        </div>
      </div>

      <!-- Area Tampilan Kartu -->
      <div class="flex justify-center py-4">
        <div class="w-full max-w-md perspective-1000">
          <!-- Kotak Kartu -->
          <div id="flashcard" class="w-full h-80 preserve-3d card-transition cursor-pointer relative">
            
            <!-- Sisi Depan (Kanji) -->
            <div class="absolute inset-0 w-full h-full bg-white rounded-2xl shadow-xl border border-slate-100 flex flex-col justify-between p-6 backface-hidden">
              <div class="flex justify-between items-center w-full">
                <span id="card-num-front" class="text-xs font-bold text-indigo-500 bg-indigo-50 px-2.5 py-1 rounded-full">No. 28</span>
                <span class="text-xs text-slate-400 flex items-center gap-1">
                  <i data-lucide="help-circle" class="w-3.5 h-3.5"></i> Klik untuk melihat arti
                </span>
              </div>
              
              <div class="text-center flex-grow flex flex-col justify-center items-center">
                <h2 id="card-kanji" class="text-5xl md:text-6xl font-bold text-slate-800 tracking-wide mb-3">生計</h2>
                <span class="text-xs bg-slate-100 text-slate-500 px-2 py-0.5 rounded">Kanji</span>
              </div>

              <div class="flex justify-between items-center w-full mt-auto">
                <button id="btn-speak" class="p-2 text-indigo-500 hover:bg-indigo-50 rounded-full transition" title="Dengarkan Pengucapan">
                  <i data-lucide="volume-2" class="w-5 h-5"></i>
                </button>
                <span class="text-xs text-slate-400">Depan (Kanji)</span>
              </div>
            </div>

            <!-- Sisi Belakang (Cara Baca & Detail) -->
            <div class="absolute inset-0 w-full h-full bg-indigo-50 rounded-2xl shadow-xl border border-indigo-100 flex flex-col justify-between p-6 backface-hidden rotate-y-180 overflow-y-auto">
              <div class="flex justify-between items-center w-full">
                <span id="card-num-back" class="text-xs font-bold text-indigo-600 bg-white border border-indigo-200 px-2.5 py-1 rounded-full">No. 28</span>
                <span class="text-xs text-indigo-400 flex items-center gap-1">
                  <i data-lucide="refresh-cw" class="w-3 h-3"></i> Klik untuk balik lagi
                </span>
              </div>
              
              <div class="text-center flex-grow flex flex-col justify-center py-4 space-y-3">
                <div>
                  <p id="card-hiragana" class="text-2xl font-bold text-indigo-600">せいけい</p>
                  <p id="card-romaji" class="text-xs text-indigo-400 uppercase tracking-widest font-mono">seikei</p>
                </div>
                
                <hr class="border-indigo-100 w-1/2 mx-auto">
                
                <div>
                  <h3 id="card-arti" class="text-xl font-bold text-slate-800">Mata pencaharian / biaya hidup</h3>
                </div>

                <div class="bg-white/80 p-2.5 rounded-lg border border-indigo-100 max-w-sm mx-auto">
                  <span class="text-[10px] font-extrabold text-indigo-500 tracking-wider uppercase block mb-1">やさしい日本語 (Penjelasan Sederhana)</span>
                  <p id="card-yasashii" class="text-xs text-slate-600">生活するための暮らし (Hidup untuk mencari nafkah)</p>
                </div>
              </div>

              <div class="text-center text-xs text-indigo-400 mt-auto">Sisi Belakang</div>
            </div>

          </div>
        </div>
      </div>

      <!-- Tombol Navigasi Bawah -->
      <div class="max-w-md mx-auto space-y-4">
        <!-- Navigasi Utama -->
        <div class="flex justify-between items-center gap-4">
          <button id="btn-prev" class="flex-1 bg-white hover:bg-slate-100 text-slate-700 py-3 rounded-xl border border-slate-200 font-semibold shadow-sm flex justify-center items-center gap-2 transition active:scale-95">
            <i data-lucide="arrow-left" class="w-5 h-5"></i> Sebelum
          </button>
          
          <span id="card-indicator" class="text-slate-600 font-bold px-4 py-2 bg-slate-200/50 rounded-lg text-sm font-mono min-w-[70px] text-center">
            1 / 23
          </span>

          <button id="btn-next" class="flex-1 bg-white hover:bg-slate-100 text-slate-700 py-3 rounded-xl border border-slate-200 font-semibold shadow-sm flex justify-center items-center gap-2 transition active:scale-95">
            Berikut <i data-lucide="arrow-right" class="w-5 h-5"></i>
          </button>
        </div>

        <!-- Tombol "Tandai Sudah Hafal" -->
        <button id="btn-toggle-memorized" class="w-full py-3.5 rounded-xl text-white font-semibold flex justify-center items-center gap-2 shadow-md transition-all active:scale-[0.98] bg-emerald-500 hover:bg-emerald-600">
          <i data-lucide="check-circle" class="w-5 h-5"></i> <span id="memorized-label">Tandai Sudah Hafal</span>
        </button>
      </div>

    </div>

    <!-- MODE KUIS -->
    <div id="quiz-section" class="hidden space-y-6">
      <div class="max-w-xl mx-auto bg-white rounded-2xl shadow-md border border-slate-100 p-6 space-y-6">
        
        <!-- Header Kuis -->
        <div class="flex justify-between items-center border-b pb-4">
          <div>
            <h2 class="text-lg font-bold text-slate-800">Uji Pemahaman Anda</h2>
            <p class="text-xs text-slate-500">Pilih arti kosakata yang tepat!</p>
          </div>
          <span id="quiz-score" class="text-sm font-bold bg-indigo-50 text-indigo-600 px-3 py-1 rounded-full">Skor: 0</span>
        </div>

        <!-- Progress Kuis -->
        <div class="space-y-1">
          <div class="flex justify-between text-xs font-semibold text-slate-400">
            <span id="quiz-progress-text">Soal 1 dari 10</span>
            <span id="quiz-percentage">0% Selesai</span>
          </div>
          <div class="w-full bg-slate-100 h-2 rounded-full overflow-hidden">
            <div id="quiz-progress-bar" class="bg-indigo-600 h-full rounded-full transition-all duration-300" style="width: 10%"></div>
          </div>
        </div>

        <!-- Area Pertanyaan -->
        <div class="text-center py-6 space-y-2 bg-slate-50 rounded-xl border border-slate-100">
          <span class="text-xs text-indigo-500 font-extrabold uppercase tracking-widest">ARTIKAN KATA INI</span>
          <h3 id="quiz-question-kanji" class="text-4xl font-black text-slate-800 tracking-wide">確認</h3>
          <p id="quiz-question-yomi" class="text-lg text-slate-500 font-medium">かくにん</p>
        </div>

        <!-- Pilihan Jawaban -->
        <div class="grid grid-cols-1 gap-3" id="quiz-options">
          <!-- Opsi akan dibuat dinamis lewat JavaScript -->
        </div>

        <!-- Tombol Selanjutnya / Mulai Ulang -->
        <div id="quiz-action-container" class="hidden">
          <button id="btn-quiz-next" class="w-full py-3 bg-indigo-600 hover:bg-indigo-700 text-white font-semibold rounded-xl flex justify-center items-center gap-2 transition active:scale-95">
            Soal Selanjutnya <i data-lucide="arrow-right" class="w-4 h-4"></i>
          </button>
        </div>

        <!-- Layar Hasil Kuis -->
        <div id="quiz-result-screen" class="hidden text-center py-8 space-y-6">
          <div class="w-20 h-20 bg-indigo-50 text-indigo-600 rounded-full flex items-center justify-center mx-auto shadow-inner">
            <i data-lucide="trophy" class="w-10 h-10"></i>
          </div>
          <div class="space-y-2">
            <h3 class="text-2xl font-black text-slate-800">Kuis Selesai!</h3>
            <p class="text-slate-500 text-sm">Nilai akhir Anda adalah:</p>
            <div class="text-5xl font-extrabold text-indigo-600 mt-2" id="quiz-final-score">80 / 100</div>
          </div>
          <button id="btn-quiz-restart" class="w-full py-3.5 bg-indigo-600 hover:bg-indigo-700 text-white font-bold rounded-xl shadow-md transition active:scale-95">
            Coba Kuis Lagi
          </button>
        </div>

      </div>
    </div>

  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-slate-200 py-4 px-6 text-center text-xs text-slate-400">
    <div class="max-w-4xl mx-auto flex flex-col md:flex-row justify-between items-center gap-2">
      <p>&copy; 2026 Kosakata Jepang Kelas (No. 28 - 50)</p>
      <p class="flex items-center gap-1 justify-center">
        Dibuat dengan <i data-lucide="heart" class="w-3.5 h-3.5 text-red-500 fill-current"></i> untuk belajar mandiri
      </p>
    </div>
  </footer>

  <!-- DATA & LOGIC JAVASCRIPT -->
  <script>
    // Data Kosakata dari Gambar (28-50)
    const originalVocabulary = [
      { no: 28, kanji: "生計", yomi: "せいけい", romaji: "seikei", arti: "Mata pencaharian / biaya hidup", yasashii: "生活するための暮らし (Hidup untuk mencari nafkah)" },
      { no: 29, kanji: "資産", yomi: "しさん", romaji: "shisan", arti: "Aset / kekayaan", yasashii: "持っているお金や財産 (Uang atau harta benda yang dimiliki)" },
      { no: 30, kanji: "利益", yomi: "りえき", romaji: "rieki", arti: "Keuntungan / profit", yasashii: "もうかったお金 (Uang hasil keuntungan)" },
      { no: 31, kanji: "確認", yomi: "かくにん", romaji: "kakunin", arti: "Konfirmasi / pengecekan", yasashii: "正しいかどうか確かめること (Memastikan apakah sudah benar atau belum)" },
      { no: 32, kanji: "理由", yomi: "りゆう", romaji: "riyuu", arti: "Alasan", yasashii: "なぜそうなったかのわけ (Mengapa hal itu bisa terjadi)" },
      { no: 33, kanji: "正しい", yomi: "ただしい", romaji: "tadashii", arti: "Benar / tepat", yasashii: "間違っていない (Tidak salah)" },
      { no: 34, kanji: "言葉", yomi: "ことば", romaji: "kotoba", arti: "Kata / bahasa", yasashii: "話すときや書くときに使うもの (Sesuatu yang digunakan saat berbicara atau menulis)" },
      { no: 35, kanji: "普段", yomi: "ふだん", romaji: "fudan", arti: "Usually / biasanya / sehari-hari", yasashii: "いつも / 日常 (Selalu / kehidupan sehari-hari)" },
      { no: 36, kanji: "お互い", yomi: "おたがい", romaji: "otagai", arti: "Satu sama lain / bersama-sama", yasashii: "自分も相手も (Baik diri sendiri maupun lawan bicara)" },
      { no: 37, kanji: "理解", yomi: "りかい", romaji: "rikai", arti: "Pemahaman / mengerti", yasashii: "わかること (Hal yang dipahami / dimengerti)" },
      { no: 38, kanji: "伝える", yomi: "つたえる", romaji: "tsutaeru", arti: "Menyampaikan / mengabarkan", yasashii: "相手に話や気持ちを届ける (Menyampaikan cerita atau perasaan kepada orang lain)" },
      { no: 39, kanji: "考え方", yomi: "かんがえかた", romaji: "kangaekata", arti: "Cara berpikir / sudut pandang", yasashii: "物事をどう考えるか (Bagaimana cara memikirkan suatu hal)" },
      { no: 40, kanji: "生活習慣", yomi: "せいかつしゅうかん", romaji: "seikatsu shuukan", arti: "Kebiasaan hidup sehari-hari", yasashii: "毎日の生活のきまりや習慣 (Aturan atau kebiasaan dalam kehidupan sehari-hari)" },
      { no: 41, kanji: "歴史", yomi: "れきし", romaji: "rekishi", arti: "Sejarah", yasashii: "昔からこれまでの出来事 (Peristiwa dari zaman dahulu hingga sekarang)" },
      { no: 42, kanji: "文化", yomi: "ぶんか", romaji: "bunka", arti: "Kebudayaan / kultur", yasashii: "国や地域の人々が作り出した生活様式 (Gaya hidup yang diciptakan oleh orang-orang di suatu negara atau wilayah)" },
      { no: 43, kanji: "習得", yomi: "しゅうとく", romaji: "shuutoku", arti: "Menguasai (keahlian / bahasa)", yasashii: "学んで自分のものにすること (Belajar dan menjadikannya keahlian sendiri)" },
      { no: 44, kanji: "教える", yomi: "おしえる", romaji: "oshieru", arti: "Mengajar / memberi tahu", yasashii: "わかるように伝える (Menyampaikan agar orang lain menjadi paham)" },
      { no: 45, kanji: "行動", yomi: "こうどう", romaji: "koudou", arti: "Tindakan / kelakuan / aksi", yasashii: "実際に動くこと (Benar-benar bergerak/melakukan sesuatu)" },
      { no: 46, kanji: "暮らす", yomi: "くらす", romaji: "kurasu", arti: "Tinggal / hidup / berdiam", yasashii: "生活する (Menjalani kehidupan)" },
      { no: 47, kanji: "情報", yomi: "じょうほう", romaji: "jouhou", arti: "Informasi / info", yasashii: "知らせや知識 (Kabar berita atau pengetahuan)" },
      { no: 48, kanji: "外国人", yomi: "がいこくじん", romaji: "gaikokujin", arti: "Orang asing / warga negara asing", yasashii: "外国籍の人 (Orang yang berkewarganegaraan asing)" },
      { no: 49, kanji: "違う", yomi: "ちがう", romaji: "chigau", arti: "Berbeda / salah", yasashii: "同じではない (Tidak sama)" },
      { no: 50, kanji: "気を付ける", yomi: "きをつける", romaji: "ki wo tsukeru", arti: "Berhati-hati / waspada", yasashii: "注意する (Memperhatikan dengan saksama)" }
    ];

    let vocabulary = [...originalVocabulary];
    let currentIndex = 0;
    let memorizedIds = new Set(JSON.parse(localStorage.getItem('jap_vocab_memorized_ids')) || []);
    let isFlipped = false;

    // Elemen DOM untuk Mode Flashcard
    const flashcard = document.getElementById('flashcard');
    const cardKanji = document.getElementById('card-kanji');
    const cardHiragana = document.getElementById('card-hiragana');
    const cardRomaji = document.getElementById('card-romaji');
    const cardArti = document.getElementById('card-arti');
    const cardYasashii = document.getElementById('card-yasashii');
    const cardNumFront = document.getElementById('card-num-front');
    const cardNumBack = document.getElementById('card-num-back');
    const cardIndicator = document.getElementById('card-indicator');

    const btnPrev = document.getElementById('btn-prev');
    const btnNext = document.getElementById('btn-next');
    const btnToggleMemorized = document.getElementById('btn-toggle-memorized');
    const memorizedLabel = document.getElementById('memorized-label');
    const btnShuffle = document.getElementById('btn-shuffle');
    const btnReset = document.getElementById('btn-reset');
    const btnSpeak = document.getElementById('btn-speak');
    
    const progressBar = document.getElementById('progress-bar');
    const progressText = document.getElementById('progress-text');

    // Elemen DOM Navigasi Mode
    const btnModeFlash = document.getElementById('btn-mode-flash');
    const btnModeQuiz = document.getElementById('btn-mode-quiz');
    const flashcardSection = document.getElementById('flashcard-section');
    const quizSection = document.getElementById('quiz-section');

    // --- LOGIK FLASHCARD ---

    // Update Tampilan Kartu
    function updateCard() {
      // Pastikan kartu kembali ke depan saat berganti isi
      if (isFlipped) {
        flashcard.classList.remove('rotate-y-180');
        isFlipped = false;
      }

      setTimeout(() => {
        const item = vocabulary[currentIndex];
        cardKanji.textContent = item.kanji;
        cardHiragana.textContent = item.yomi;
        cardRomaji.textContent = item.romaji;
        cardArti.textContent = item.arti;
        cardYasashii.textContent = item.yasashii;
        
        cardNumFront.textContent = `No. ${item.no}`;
        cardNumBack.textContent = `No. ${item.no}`;
        
        cardIndicator.textContent = `${currentIndex + 1} / ${vocabulary.length}`;

        // Cek apakah sudah dihafal
        if (memorizedIds.has(item.no)) {
          btnToggleMemorized.className = "w-full py-3.5 rounded-xl text-white font-semibold flex justify-center items-center gap-2 shadow-md transition-all active:scale-[0.98] bg-slate-400 hover:bg-slate-500";
          memorizedLabel.textContent = "Sudah Hafal (Klik untuk Batal)";
        } else {
          btnToggleMemorized.className = "w-full py-3.5 rounded-xl text-white font-semibold flex justify-center items-center gap-2 shadow-md transition-all active:scale-[0.98] bg-emerald-500 hover:bg-emerald-600";
          memorizedLabel.textContent = "Tandai Sudah Hafal";
        }

        updateProgress();
      }, isFlipped ? 300 : 0);
    }

    // Update Progress Bar
    function updateProgress() {
      const total = originalVocabulary.length;
      const memorizedCount = memorizedIds.size;
      const percentage = (memorizedCount / total) * 100;
      
      progressBar.style.width = `${percentage}%`;
      progressText.textContent = `${memorizedCount}/${total} Dihafal`;
    }

    // Balik Kartu
    flashcard.addEventListener('click', (e) => {
      // Supaya tombol bersuara tidak ikut memicu bolak-balik kartu
      if (e.target.closest('#btn-speak')) return;
      
      isFlipped = !isFlipped;
      if (isFlipped) {
        flashcard.classList.add('rotate-y-180');
      } else {
        flashcard.classList.remove('rotate-y-180');
      }
    });

    // Navigasi
    btnNext.addEventListener('click', () => {
      currentIndex = (currentIndex + 1) % vocabulary.length;
      updateCard();
    });

    btnPrev.addEventListener('click', () => {
      currentIndex = (currentIndex - 1 + vocabulary.length) % vocabulary.length;
      updateCard();
    });

    // Tandai sudah dihafal
    btnToggleMemorized.addEventListener('click', () => {
      const currentItem = vocabulary[currentIndex];
      if (memorizedIds.has(currentItem.no)) {
        memorizedIds.delete(currentItem.no);
      } else {
        memorizedIds.add(currentItem.no);
      }
      
      // Simpan progres ke LocalStorage
      localStorage.setItem('jap_vocab_memorized_ids', JSON.stringify(Array.from(memorizedIds)));
      updateCard();
    });

    // Acak Kartu
    btnShuffle.addEventListener('click', () => {
      // Algoritme Fisher-Yates
      for (let i = vocabulary.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [vocabulary[i], vocabulary[j]] = [vocabulary[j], vocabulary[i]];
      }
      currentIndex = 0;
      updateCard();
    });

    // Reset Progress Belajar
    btnReset.addEventListener('click', () => {
      if (confirm('Apakah Anda ingin mereset semua tanda "Sudah Hafal"?')) {
        memorizedIds.clear();
        localStorage.removeItem('jap_vocab_memorized_ids');
        vocabulary = [...originalVocabulary];
        currentIndex = 0;
        updateCard();
      }
    });

    // Fitur Suara (Text-to-Speech)
    btnSpeak.addEventListener('click', () => {
      const item = vocabulary[currentIndex];
      if ('speechSynthesis' in window) {
        const utterance = new SpeechSynthesisUtterance(item.kanji);
        utterance.lang = 'ja-JP';
        utterance.rate = 0.8; // Sedikit lebih lambat agar jelas didengar
        window.speechSynthesis.speak(utterance);
      } else {
        alert('Fitur suara tidak didukung di peramban Anda.');
      }
    });


    // --- LOGIK KUIS ---

    let quizQuestions = [];
    let currentQuizIndex = 0;
    let quizScore = 0;
    let hasAnswered = false;

    // Elemen DOM Kuis
    const quizQuestionKanji = document.getElementById('quiz-question-kanji');
    const quizQuestionYomi = document.getElementById('quiz-question-yomi');
    const quizOptions = document.getElementById('quiz-options');
    const quizProgressBar = document.getElementById('quiz-progress-bar');
    const quizProgressText = document.getElementById('quiz-progress-text');
    const quizPercentage = document.getElementById('quiz-percentage');
    const quizScoreElement = document.getElementById('quiz-score');
    const quizActionContainer = document.getElementById('quiz-action-container');
    const btnQuizNext = document.getElementById('btn-quiz-next');
    const quizResultScreen = document.getElementById('quiz-result-screen');
    const quizFinalScore = document.getElementById('quiz-final-score');
    const btnQuizRestart = document.getElementById('btn-quiz-restart');

    // Memulai Kuis Baru
    function startQuiz() {
      quizResultScreen.classList.add('hidden');
      quizQuestionKanji.parentElement.classList.remove('hidden');
      quizOptions.classList.remove('hidden');
      
      quizScore = 0;
      currentQuizIndex = 0;
      quizScoreElement.textContent = `Skor: 0`;
      
      // Ambil 10 kosakata acak untuk kuis
      const shuffled = [...originalVocabulary].sort(() => 0.5 - Math.random());
      quizQuestions = shuffled.slice(0, 10);
      
      loadQuizQuestion();
    }

    // Memuat Soal Kuis
    function loadQuizQuestion() {
      hasAnswered = false;
      quizActionContainer.classList.add('hidden');
      
      const currentQuestion = quizQuestions[currentQuizIndex];
      
      // Update UI Progress Soal
      const qNum = currentQuizIndex + 1;
      const totalQ = quizQuestions.length;
      quizProgressText.textContent = `Soal ${qNum} dari ${totalQ}`;
      const percentage = (currentQuizIndex / totalQ) * 100;
      quizProgressBar.style.width = `${percentage}%`;
      quizPercentage.textContent = `${Math.round(percentage)}% Selesai`;

      // Set Teks Pertanyaan Jepang
      quizQuestionKanji.textContent = currentQuestion.kanji;
      quizQuestionYomi.textContent = currentQuestion.yomi;

      // Membuat Pilihan Jawaban (1 benar, 3 salah)
      const options = [currentQuestion.arti];
      const otherVocab = originalVocabulary.filter(v => v.no !== currentQuestion.no);
      const shuffledOthers = otherVocab.sort(() => 0.5 - Math.random());
      
      // Ambil 3 pengecoh acak
      for (let i = 0; i < 3; i++) {
        options.push(shuffledOthers[i].arti);
      }

      // Acak urutan pilihan
      options.sort(() => 0.5 - Math.random());

      // Render Pilihan Jawaban ke Layar
      quizOptions.innerHTML = '';
      options.forEach(opt => {
        const button = document.createElement('button');
        button.className = "w-full text-left p-4 rounded-xl border border-slate-200 hover:border-indigo-400 hover:bg-indigo-50 font-medium transition flex justify-between items-center bg-white";
        button.innerHTML = `
          <span>${opt}</span>
          <span class="icon-placeholder w-5 h-5 rounded-full border border-slate-200 flex items-center justify-center"></span>
        `;
        button.addEventListener('click', () => handleQuizAnswer(button, opt, currentQuestion.arti));
        quizOptions.appendChild(button);
      });
    }

    // Menangani Jawaban Kuis
    function handleQuizAnswer(selectedButton, chosenAnswer, correctAnswer) {
      if (hasAnswered) return; // Mencegah klik ganda
      hasAnswered = true;

      const buttons = quizOptions.querySelectorAll('button');
      
      buttons.forEach(btn => {
        const textSpan = btn.querySelector('span');
        const iconPlaceholder = btn.querySelector('.icon-placeholder');
        btn.disabled = true; // Nonaktifkan tombol lain setelah memilih

        if (textSpan.textContent === correctAnswer) {
          // Tandai yang benar dengan warna hijau
          btn.className = "w-full text-left p-4 rounded-xl border-emerald-500 bg-emerald-50 text-emerald-800 font-semibold transition flex justify-between items-center";
          iconPlaceholder.innerHTML = '<i data-lucide="check" class="w-3.5 h-3.5 text-white"></i>';
          iconPlaceholder.className = "icon-placeholder w-5 h-5 rounded-full bg-emerald-500 flex items-center justify-center";
        } else if (textSpan.textContent === chosenAnswer && chosenAnswer !== correctAnswer) {
          // Tandai jawaban yang salah dengan warna merah
          btn.className = "w-full text-left p-4 rounded-xl border-red-400 bg-red-50 text-red-800 font-medium transition flex justify-between items-center";
          iconPlaceholder.innerHTML = '<i data-lucide="x" class="w-3.5 h-3.5 text-white"></i>';
          iconPlaceholder.className = "icon-placeholder w-5 h-5 rounded-full bg-red-500 flex items-center justify-center";
        }
      });

      if (chosenAnswer === correctAnswer) {
        quizScore += 10;
        quizScoreElement.textContent = `Skor: ${quizScore}`;
      }

      // Re-render lucide icons untuk ikon centang / silang baru
      lucide.createIcons();
      
      quizActionContainer.classList.remove('hidden');
    }

    // Tombol Lanjut Soal Kuis
    btnQuizNext.addEventListener('click', () => {
      currentQuizIndex++;
      if (currentQuizIndex < quizQuestions.length) {
        loadQuizQuestion();
      } else {
        // Tampilkan Hasil Akhir
        quizProgressBar.style.width = '100%';
        quizPercentage.textContent = '100% Selesai';
        
        quizQuestionKanji.parentElement.classList.add('hidden');
        quizOptions.classList.add('hidden');
        quizActionContainer.classList.add('hidden');
        
        quizResultScreen.classList.remove('hidden');
        quizFinalScore.textContent = `${quizScore} / 100`;
      }
    });

    btnQuizRestart.addEventListener('click', startQuiz);


    // --- NAVIGASI ANTAR TAB (KARTU vs KUIS) ---

    btnModeFlash.addEventListener('click', () => {
      btnModeFlash.className = "bg-indigo-700 hover:bg-indigo-800 px-3 py-1.5 rounded-lg text-sm font-semibold flex items-center gap-1.5 transition";
      btnModeQuiz.className = "bg-indigo-500 hover:bg-indigo-700 px-3 py-1.5 rounded-lg text-sm font-semibold flex items-center gap-1.5 transition opacity-80 hover:opacity-100";
      flashcardSection.classList.remove('hidden');
      quizSection.classList.add('hidden');
    });

    btnModeQuiz.addEventListener('click', () => {
      btnModeQuiz.className = "bg-indigo-700 hover:bg-indigo-800 px-3 py-1.5 rounded-lg text-sm font-semibold flex items-center gap-1.5 transition";
      btnModeFlash.className = "bg-indigo-500 hover:bg-indigo-700 px-3 py-1.5 rounded-lg text-sm font-semibold flex items-center gap-1.5 transition opacity-80 hover:opacity-100";
      flashcardSection.classList.add('hidden');
      quizSection.classList.remove('hidden');
      startQuiz();
    });


    // --- EVENT INSIALISASI AWAL ---
    window.onload = function() {
      lucide.createIcons();
      updateCard();
    };
  </script>
</body>
</html>

```
