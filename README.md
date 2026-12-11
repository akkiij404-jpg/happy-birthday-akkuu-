```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>12 December • Advance Birthday Surprise — Akkuu</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;0,700;1,600;1,700&family=Inter:wght@400;500;600;700&display=swap"
    rel="stylesheet"
  />
  <style>
    :root {
      --burgundy-deep: #2b0716;
      --burgundy-mid: #480c24;
      --rose-accent: #c83264;
      --rose-soft: #f9dce6;
      --cream-card: #fff7f9;
      --gold-trim: #e5be69;
      --gold-bright: #f4d382;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      min-height: 100dvh;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background: radial-gradient(circle at top, #54102b 0%, #2c0717 55%, #16020a 100%);
      color: var(--burgundy-deep);
      overflow-x: hidden;
    }

    .font-serif-romantic {
      font-family: 'Cormorant Garamond', Georgia, serif;
    }

    /* Ambient floating hearts & sparkles */
    @keyframes floatSlow {
      0% {
        transform: translateY(12vh) scale(0.85) rotate(-4deg);
        opacity: 0;
      }
      15% {
        opacity: 0.35;
      }
      85% {
        opacity: 0.25;
      }
      100% {
        transform: translateY(-110vh) scale(1.1) rotate(8deg);
        opacity: 0;
      }
    }

    .floating-glyph {
      position: fixed;
      bottom: -40px;
      pointer-events: none;
      user-select: none;
      animation: floatSlow linear infinite;
      z-index: 1;
    }

    /* Smooth card entrance */
    @keyframes cardPop {
      0% {
        opacity: 0;
        transform: translateY(14px) scale(0.985);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .card-enter {
      animation: cardPop 0.38s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* Envelope aesthetic */
    .envelope-shell {
      position: relative;
      background: linear-gradient(160deg, #ffeef4 0%, #f9d4e2 100%);
      border: 2px solid var(--gold-trim);
      box-shadow:
        0 18px 40px rgba(0, 0, 0, 0.38),
        inset 0 0 0 2px rgba(255, 255, 255, 0.55);
      overflow: hidden;
    }

    .envelope-flap-left {
      clip-path: polygon(0 0, 52% 50%, 0 100%);
      background: linear-gradient(135deg, rgba(255, 255, 255, 0.55), rgba(244, 194, 213, 0.45));
    }

    .envelope-flap-right {
      clip-path: polygon(100% 0, 48% 50%, 100% 100%);
      background: linear-gradient(225deg, rgba(255, 255, 255, 0.45), rgba(240, 182, 205, 0.45));
    }

    .envelope-flap-bottom {
      clip-path: polygon(0 100%, 50% 47%, 100% 100%);
      background: linear-gradient(0deg, rgba(255, 250, 252, 0.85), rgba(251, 216, 229, 0.65));
    }

    .envelope-flap-top {
      clip-path: polygon(0 0, 100% 0, 50% 53%);
      background: linear-gradient(180deg, rgba(255, 255, 255, 0.7), rgba(247, 202, 219, 0.55));
    }

    .wax-seal {
      background: radial-gradient(circle at 30% 25%, #ef5888 0%, #b72253 72%, #861138 100%);
      border: 3px solid var(--gold-bright);
      box-shadow:
        0 10px 24px rgba(134, 17, 56, 0.5),
        0 0 0 5px rgba(229, 190, 105, 0.22);
    }

    .gold-cta {
      background: linear-gradient(135deg, #f3d284 0%, #dfb258 55%, #cfa046 100%);
      color: #2b0716;
      box-shadow:
        0 8px 22px rgba(223, 178, 88, 0.35),
        inset 0 1px 0 rgba(255, 255, 255, 0.7);
    }

    .gold-cta:active {
      transform: scale(0.985);
    }

    .rose-next-btn {
      background: linear-gradient(135deg, #d83b6e 0%, #ad2250 100%);
      border: 2px solid var(--gold-bright);
      box-shadow: 0 8px 20px rgba(173, 34, 80, 0.45);
    }

    .cream-surface {
      background: linear-gradient(180deg, #fff9fb 0%, #fff1f5 100%);
      border: 2px solid var(--gold-trim);
      box-shadow: 0 18px 36px rgba(0, 0, 0, 0.35);
    }

    /* Repeating watermark pattern for final wall */
    .love-watermark-bg {
      background-image: repeating-linear-gradient(
        -12deg,
        transparent,
        transparent 44px,
        rgba(255, 214, 228, 0.035) 44px,
        rgba(255, 214, 228, 0.035) 45px
      );
    }

    /* Hide scrollbar on horizontal tab strip while allowing scroll on narrow screens */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* UI hidden mode helper */
    body.ui-hidden .chrome-controls {
      opacity: 0;
      pointer-events: none;
      transform: translateY(-8px);
      transition: opacity 0.25s ease, transform 0.25s ease;
    }

    .chrome-controls {
      transition: opacity 0.25s ease, transform 0.25s ease;
    }
  </style>
</head>
<body class="selection:bg-pink-300 selection:text-rose-950">
  <!-- Ambient Floating Hearts & Sparkles -->
  <div id="ambientLayer" aria-hidden="true"></div>

  <!-- Hidden file input for local Song File selection -->
  <input
    id="songFileInput"
    type="file"
    accept="audio/*"
    class="hidden"
    aria-label="Choose a song file from device"
  />
  <audio id="customAudioPlayer" class="hidden" loop></audio>

  <!-- Main Viewport Container -->
  <main
    id="stageContainer"
    class="relative z-10 min-h-dvh w-full flex flex-col items-center justify-between px-3 py-3 sm:px-6 sm:py-5"
  >
    <div
      class="w-full max-w-[440px] flex-1 flex flex-col justify-between rounded-[28px] bg-[#3b091e]/85 backdrop-blur-md border border-amber-300/20 shadow-[0_24px_60px_rgba(0,0,0,0.55)] p-3.5 sm:p-5 relative overflow-hidden"
    >
      <!-- Top Controls Bar -->
      <header class="chrome-controls relative z-20 flex flex-col gap-2.5">
        <div class="flex items-center justify-between gap-2">
          <!-- Progress Dots Pill -->
          <div
            class="flex items-center gap-1.5 sm:gap-2 px-3 py-2 rounded-full bg-[#240411]/80 border border-amber-200/20"
            role="group"
            aria-label="Card progress"
          >
            <button
              type="button"
              data-dot="0"
              class="progress-dot h-2.5 rounded-full transition-all duration-300"
              aria-label="Step 1 Cover"
            ></button>
            <button
              type="button"
              data-dot="1"
              class="progress-dot h-2.5 rounded-full transition-all duration-300"
              aria-label="Step 2 Bbu"
            ></button>
            <button
              type="button"
              data-dot="2"
              class="progress-dot h-2.5 rounded-full transition-all duration-300"
              aria-label="Step 3 Dil"
            ></button>
            <button
              type="button"
              data-dot="3"
              class="progress-dot h-2.5 rounded-full transition-all duration-300"
              aria-label="Step 4 Jyan"
            ></button>
            <button
              type="button"
              data-dot="4"
              class="progress-dot h-2.5 rounded-full transition-all duration-300"
              aria-label="Step 5 Countdown"
            ></button>
          </div>

          <!-- Action Buttons: Tera Naam Du, Song File, Hide UI -->
          <div class="flex items-center gap-1.5 sm:gap-2">
            <button
              id="chimeToggleBtn"
              type="button"
              class="flex flex-col items-center justify-center w-[62px] sm:w-[68px] h-[62px] sm:h-[68px] rounded-full bg-[#571430]/90 hover:bg-[#6b193b] active:scale-95 border border-amber-200/35 text-amber-100 shadow-md transition px-1"
              aria-pressed="false"
              title="Toggle Tera Naam Du romantic chime melody"
            >
              <span class="text-sm leading-none mb-0.5" id="chimeIcon">🎵</span>
              <span class="text-[10px] sm:text-[11px] font-semibold leading-tight text-center">
                Tera Naam Du
              </span>
              <span
                id="chimeStatusBadge"
                class="text-[9px] text-amber-300/90 font-medium leading-tight mt-0.5"
              >
                Off
              </span>
            </button>

            <button
              id="songFileBtn"
              type="button"
              class="flex flex-col items-center justify-center w-[58px] sm:w-[64px] h-[62px] sm:h-[68px] rounded-full bg-[#571430]/90 hover:bg-[#6b193b] active:scale-95 border border-amber-200/35 text-amber-100 shadow-md transition px-1"
              title="Pick an audio song file from your device"
            >
              <span class="text-sm leading-none mb-0.5">📁</span>
              <span class="text-[10px] sm:text-[11px] font-semibold leading-tight text-center">
                Song File
              </span>
              <span
                id="fileSongBadge"
                class="text-[9px] text-pink-200/80 font-medium leading-tight mt-0.5 truncate max-w-[48px]"
              >
                Pick
              </span>
            </button>

            <button
              id="hideUiBtn"
              type="button"
              class="flex flex-col items-center justify-center w-[54px] sm:w-[58px] h-[62px] sm:h-[68px] rounded-full bg-[#571430]/90 hover:bg-[#6b193b] active:scale-95 border border-amber-200/35 text-amber-100 shadow-md transition px-1"
              title="Hide interface chrome"
            >
              <span class="text-sm leading-none mb-0.5">👁️</span>
              <span class="text-[10px] sm:text-[11px] font-semibold leading-tight text-center">
                Hide UI
              </span>
            </button>
          </div>
        </div>

        <!-- Subtle Audio Hint Banner (shown on step > 0 when no music is playing yet) -->
        <div
          id="audioPromptBanner"
          class="hidden items-center justify-center gap-1.5 py-1.5 px-3 rounded-full bg-[#240411]/90 border border-amber-300/30 text-[11px] sm:text-xs text-amber-200 text-center"
        >
          <span>Tap</span>
          <span class="font-semibold text-amber-300">🎵 Tera Naam Du</span>
          <span>or</span>
          <span class="font-semibold text-amber-300">📁 Song File</span>
          <span>to play</span>
        </div>

        <!-- Toast / Status Notice when UI is hidden or file loaded -->
        <div
          id="statusToast"
          class="hidden py-1.5 px-3 rounded-full bg-amber-300/20 border border-amber-300/40 text-[11px] text-amber-100 text-center"
        ></div>
      </header>

      <!-- Floating Restore UI Pill when UI is hidden -->
      <button
        id="restoreUiBtn"
        type="button"
        class="hidden fixed top-4 right-4 z-40 px-3.5 py-2 rounded-full bg-[#4a0e27]/95 text-amber-200 border border-amber-300/50 text-xs font-semibold shadow-lg backdrop-blur-md active:scale-95"
      >
        👁️ Show UI
      </button>

      <!-- Dynamic Step Content Area -->
      <section
        id="stepViewport"
        class="relative z-10 flex-1 flex flex-col justify-center my-3"
        aria-live="polite"
      >
        <!-- STEP 1: COVER -->
        <div id="step-0" class="step-panel card-enter flex flex-col items-center gap-4">
          <div
            class="w-full rounded-2xl bg-[#571530]/90 border border-amber-300/35 px-4 py-2.5 text-center shadow-md"
          >
            <p class="text-xs sm:text-sm font-semibold text-amber-200 tracking-wide">
              12 December • Advance Birthday Surprise
            </p>
            <p class="text-sm leading-none mt-1 text-amber-300">✨</p>
          </div>

          <!-- Pink Envelope with Wax Seal -->
          <div
            id="envelopeTrigger"
            class="envelope-shell w-full aspect-[4/3.1] rounded-3xl flex items-center justify-center cursor-pointer select-none"
            role="button"
            tabindex="0"
            aria-label="Open birthday surprise envelope"
          >
            <div class="envelope-flap-left absolute inset-0 pointer-events-none"></div>
            <div class="envelope-flap-right absolute inset-0 pointer-events-none"></div>
            <div class="envelope-flap-bottom absolute inset-0 pointer-events-none"></div>
            <div class="envelope-flap-top absolute inset-0 pointer-events-none"></div>

            <!-- Center Seal -->
            <div
              class="wax-seal relative z-10 w-36 h-36 sm:w-40 sm:h-40 rounded-full flex flex-col items-center justify-center text-white text-center px-2"
            >
              <span class="text-[11px] sm:text-xs font-bold tracking-[0.18em] uppercase text-pink-100">
                12 DEC
              </span>
              <span class="text-lg sm:text-xl leading-my my-0.5 text-white">♥</span>
              <span class="font-serif-romantic italic font-bold text-3xl sm:text-[34px] leading-none text-white drop-shadow">
                Akkuu
              </span>
            </div>
          </div>

          <button
            id="openEnvelopeBtn"
            type="button"
            class="gold-cta w-full py-3.5 px-5 rounded-full font-bold text-base sm:text-lg tracking-wide transition flex items-center justify-center gap-2"
          >
            <span>Tap to Open</span>
            <span>💌</span>
          </button>

          <p class="text-xs sm:text-sm text-pink-100/90 text-center font-medium">
            Screen par kahin bhi tap karo meri bbu ✨
          </p>
        </div>

        <!-- STEP 2: PART 1 OF 3 • DIL KI BAAT -->
        <div id="step-1" class="step-panel hidden flex-col items-center">
          <div class="cream-surface w-full rounded-[26px] px-5 py-6 sm:px-6 sm:py-7 text-center">
            <div
              class="inline-flex items-center gap-1.5 px-4 py-1.5 rounded-full bg-pink-200/80 border border-rose-300/70 text-rose-800 text-xs sm:text-sm font-bold mb-4"
            >
              <span>Part 1 of 3 • Dil Ki Baat 💌</span>
            </div>

            <h1
              class="font-serif-romantic italic font-bold text-3xl sm:text-[34px] leading-[1.15] text-[#9e1b48] mb-3"
            >
              Ho gya open akkuu meli bbu 😘
            </h1>

            <div class="w-28 h-[1.5px] mx-auto bg-gradient-to-r from-transparent via-amber-400 to-transparent mb-4"></div>

            <p class="text-[15px] sm:text-base leading-[1.68] text-[#2b0716] font-medium">
              Mere liye tere se jayda important koi nahi h m khud bhi nahi m Khush hu bahut tere saath bahut cahe dhur he h tu mere se but m tere se din me ek baar bhi baat kr leta hu toh bahut Khush rahta hu
            </p>
          </div>
        </div>

        <!-- STEP 3: PART 2 OF 3 • HAR PAL TERA INTEZAAR -->
        <div id="step-2" class="step-panel hidden flex-col items-center">
          <div class="cream-surface w-full rounded-[26px] px-5 py-6 sm:px-6 sm:py-7 text-center">
            <div
              class="inline-flex items-center gap-1.5 px-4 py-1.5 rounded-full bg-pink-200/80 border border-rose-300/70 text-rose-800 text-xs sm:text-sm font-bold mb-4"
            >
              <span>Part 2 of 3 • Har Pal Tera Intezaar ✨</span>
            </div>

            <div class="w-28 h-[1.5px] mx-auto bg-gradient-to-r from-transparent via-amber-400 to-transparent mb-5"></div>

            <p class="text-base sm:text-[17px] leading-[1.72] text-[#2b0716] font-medium">
              M kabhi bhi hamesha online nahi rahta kuch na kuch karta hu lekin har notification check karta hu kii tera message toh nahi h
            </p>
          </div>
        </div>

        <!-- STEP 4: PART 3 OF 3 • MERI JYAN -->
        <div id="step-3" class="step-panel hidden flex-col items-center">
          <div class="cream-surface w-full rounded-[26px] px-5 py-6 sm:px-6 sm:py-7 text-center">
            <div
              class="inline-flex items-center gap-1.5 px-4 py-1.5 rounded-full bg-pink-200/80 border border-rose-300/70 text-rose-800 text-xs sm:text-sm font-bold mb-4"
            >
              <span>Part 3 of 3 • Meri Jyan 😋</span>
            </div>

            <div class="w-28 h-[1.5px] mx-auto bg-gradient-to-r from-transparent via-amber-400 to-transparent mb-4"></div>

            <p class="text-[15px] sm:text-base leading-[1.68] text-[#2b0716] font-medium mb-6">
              kitna bhi important kaam ho but tere se jayda nahi h isliye cahe message koi bhi kre m dehkkta hu aa gya meli bbu ka message meri jyan ka 😋........
            </p>

            <div class="border-t border-dashed border-rose-300/80 pt-4">
              <p class="font-serif-romantic italic font-bold text-2xl sm:text-[26px] text-[#9e1b48]">
                — Sirf Tumhara Akkii ♥
              </p>
            </div>
          </div>
        </div>

        <!-- STEP 5: COUNTDOWN & FINAL WALL -->
        <div id="step-4" class="step-panel hidden flex-col items-center w-full">
          <!-- Countdown Card View -->
          <div
            id="countdownCardView"
            class="cream-surface w-full rounded-[26px] px-4 py-5 sm:px-6 sm:py-6 text-center"
          >
            <div
              class="inline-flex items-center gap-1.5 px-4 py-1.5 rounded-full bg-pink-200/80 border border-rose-300/70 text-rose-800 text-xs sm:text-sm font-bold mb-3"
            >
              <span>Birthday Countdown 🎂</span>
            </div>

            <h2 class="text-sm sm:text-base font-bold text-[#2b0716]">
              12 ki raat 12:00 AM • Jab date 13 ho jayegi
            </h2>
            <p class="text-xs text-amber-500 mt-0.5 mb-4">✨</p>

            <!-- 4 Timer Boxes -->
            <div class="grid grid-cols-4 gap-2 sm:gap-2.5 mb-4">
              <div class="rounded-2xl bg-[#fff8fa] border-2 border-amber-300/80 py-2.5 px-1 shadow-sm">
                <div
                  id="cdDays"
                  class="font-serif-romantic font-bold text-2xl sm:text-3xl text-[#b01e4f] leading-none"
                >
                  00
                </div>
                <div class="text-[10px] font-bold tracking-wider text-rose-900/70 mt-1">
                  DAYS
                </div>
              </div>

              <div class="rounded-2xl bg-[#fff8fa] border-2 border-amber-300/80 py-2.5 px-1 shadow-sm">
                <div
                  id="cdHours"
                  class="font-serif-romantic font-bold text-2xl sm:text-3xl text-[#b01e4f] leading-none"
                >
                  00
                </div>
                <div class="text-[10px] font-bold tracking-wider text-rose-900/70 mt-1">
                  HOURS
                </div>
              </div>

              <div class="rounded-2xl bg-[#fff8fa] border-2 border-amber-300/80 py-2.5 px-1 shadow-sm">
                <div
                  id="cdMins"
                  class="font-serif-romantic font-bold text-2xl sm:text-3xl text-[#b01e4f] leading-none"
                >
                  00
                </div>
                <div class="text-[10px] font-bold tracking-wider text-rose-900/70 mt-1">
                  MINS
                </div>
              </div>

              <div class="rounded-2xl bg-[#fff8fa] border-2 border-amber-300/80 py-2.5 px-1 shadow-sm">
                <div
                  id="cdSecs"
                  class="font-serif-romantic font-bold text-2xl sm:text-3xl text-[#b01e4f] leading-none"
                >
                  00
                </div>
                <div class="text-[10px] font-bold tracking-wider text-rose-900/70 mt-1">
                  SECS
                </div>
              </div>
            </div>

            <!-- Anticipation Banner -->
            <div
              class="rounded-2xl bg-amber-100/70 border border-amber-300/80 py-3.5 px-4 mb-3.5"
            >
              <p cl
