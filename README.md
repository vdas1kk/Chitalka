[Читалка (2).html](https://github.com/user-attachments/files/35554660/2.html)
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="Читалка" />
  <meta name="theme-color" content="#ffffff" id="themeColorMeta" />
  <title>Читалка</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/jszip@3.10.1/dist/jszip.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <style>
    :root {
      --bg-primary: #f5f5f7;
      --bg-subtle: rgba(255, 255, 255, 0.72);
      --glass-bg: rgba(255, 255, 255, 0.68);
      --glass-border: rgba(255, 255, 255, 0.88);
      --glass-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
      --text-primary: #111111;
      --text-secondary: #71717a;
      --accent: #111111;
      --accent-inv: #ffffff;
      --switch-off: #e4e4e7;
      --switch-on: #34c759;
      --bar-active: #111111;
      --bar-muted: rgba(17, 17, 17, 0.22);
      --grid-line: rgba(17, 17, 17, 0.08);
    }

    body.theme-black {
      --bg-primary: #000000;
      --bg-subtle: rgba(28, 28, 30, 0.75);
      --glass-bg: rgba(28, 28, 32, 0.72);
      --glass-border: rgba(255, 255, 255, 0.12);
      --glass-shadow: 0 6px 24px rgba(0, 0, 0, 0.45);
      --text-primary: #e5e5e7;
      --text-secondary: #8e8e93;
      --accent: #e5e5e7;
      --accent-inv: #000000;
      --switch-off: #39393d;
      --switch-on: #30d158;
      --bar-active: #e5e5e7;
      --bar-muted: rgba(229, 229, 231, 0.28);
      --grid-line: rgba(255, 255, 255, 0.09);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      height: 100%;
      width: 100%;
      background-color: var(--bg-primary);
      color: var(--text-primary);
      font-family: -apple-system, BlinkMacSystemFont, "Inter", "Segoe UI", Roboto, sans-serif;
      overflow: hidden;
      transition: background-color 0.35s cubic-bezier(0.22, 1, 0.36, 1),
                  color 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .safe-top {
      padding-top: max(16px, env(safe-area-inset-top));
    }

    .safe-bottom {
      padding-bottom: max(14px, env(safe-area-inset-bottom));
    }

    .soft-surface {
      background-color: var(--bg-subtle);
      transition: background-color 0.35s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* iOS Frosted Glass Pill Card */
    .ios-glass-card {
      background: var(--glass-bg);
      backdrop-filter: blur(20px) saturate(180%);
      -webkit-backdrop-filter: blur(20px) saturate(180%);
      border: 1px solid var(--glass-border);
      box-shadow: var(--glass-shadow);
      transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1),
                  box-shadow 0.28s ease,
                  background-color 0.35s ease;
      touch-action: pan-y;
      user-select: none;
    }

    .ios-glass-card.is-dragging {
      position: relative;
      z-index: 40;
      transform: scale(1.03);
      box-shadow: 0 16px 36px rgba(0, 0, 0, 0.18);
      touch-action: none;
    }

    /* iOS-style Theme Toggle Switch */
    .ios-switch {
      position: relative;
      width: 50px;
      height: 30px;
      border-radius: 9999px;
      background-color: var(--switch-off);
      padding: 2px;
      cursor: pointer;
      border: none;
      transition: background-color 0.3s cubic-bezier(0.22, 1, 0.36, 1);
      flex-shrink: 0;
    }

    body.theme-black .ios-switch {
      background-color: var(--switch-on);
    }

    .ios-switch-thumb {
      display: flex;
      align-items: center;
      justify-content: center;
      width: 26px;
      height: 26px;
      border-radius: 9999px;
      background-color: #ffffff;
      color: #111111;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.18);
      transform: translateX(0);
      transition: transform 0.32s cubic-bezier(0.34, 1.4, 0.64, 1);
    }

    body.theme-black .ios-switch-thumb {
      transform: translateX(20px);
    }

    /* Smooth View & Element Animations */
    .view-transition {
      transition: opacity 0.4s cubic-bezier(0.22, 1, 0.36, 1),
                  transform 0.4s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .view-hidden {
      opacity: 0;
      transform: scale(0.985);
      pointer-events: none;
    }

    .quote-animate {
      opacity: 0;
      transform: translateY(12px);
      transition: opacity 0.85s cubic-bezier(0.22, 1, 0.36, 1),
                  transform 0.85s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .quote-animate.quote-visible {
      opacity: 1;
      transform: translateY(0);
    }

    .reader-text-content {
      font-family: Georgia, "Times New Roman", serif;
      word-wrap: break-word;
      overflow-wrap: break-word;
      white-space: pre-wrap;
      user-select: text;
      transition: opacity 0.22s ease, transform 0.22s ease;
    }

    .page-turning {
      opacity: 0;
      transform: translateY(4px);
    }

    .bookmark-ribbon {
      transition: opacity 0.28s cubic-bezier(0.22, 1, 0.36, 1),
                  transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .bookmark-ribbon.is-hidden {
      opacity: 0;
      transform: translateY(-10px) scale(0.9);
    }

    .bar-animate {
      transition: opacity 0.28s cubic-bezier(0.22, 1, 0.36, 1),
                  transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .bar-hidden-top {
      opacity: 0;
      transform: translateY(-100%);
      pointer-events: none;
    }

    .bar-hidden-bottom {
      opacity: 0;
      transform: translateY(100%);
      pointer-events: none;
    }

    .modal-backdrop {
      transition: opacity 0.25s ease;
    }

    .modal-card {
      transition: opacity 0.28s cubic-bezier(0.22, 1, 0.36, 1),
                  transform 0.28s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .toast-anim {
      transition: opacity 0.3s ease, transform 0.3s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .stats-bar-pill {
      border-radius: 9999px 9999px 2px 2px;
      transition: height 0.6s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="theme-white">
  <!-- FULL-SCREEN WELCOME / NAME PROMPT -->
  <div id="welcomeScreen"
    class="hidden fixed inset-0 z-40 flex flex-col items-center justify-center px-7 view-transition"
    style="background-color: var(--bg-primary);">
    <div class="w-full max-w-sm space-y-6 text-center">
      <h1 class="text-2xl sm:text-3xl font-semibold tracking-tight">Как вас зовут?</h1>
      <input id="welcomeNameInput" type="text" maxlength="40" autocomplete="given-name"
        placeholder="Введите ваше имя"
        class="w-full px-4 py-3.5 rounded-2xl text-center text-base outline-none soft-surface transition focus:ring-2"
        style="color: var(--text-primary);" />
      <button id="welcomeContinueBtn" type="button"
        class="w-full py-3.5 rounded-2xl text-sm font-medium transition active:scale-95"
        style="background-color: var(--accent); color: var(--accent-inv);">
        Продолжить
      </button>
    </div>
  </div>

  <!-- LIBRARY VIEW -->
  <div id="libraryView" class="h-full w-full flex flex-col view-transition">
    <!-- Minimalist Borderless Top Header -->
    <header class="safe-top px-5 pb-3 flex items-start justify-between gap-3 shrink-0"
      style="background-color: var(--bg-primary);">
      <div class="min-w-0 flex-1">
        <h1 id="greetingHeading" class="text-lg sm:text-xl font-normal tracking-tight leading-snug break-words">
          Здравствуйте!
        </h1>
        <p id="globalStatsText" class="text-[11px] mt-0.5" style="color: var(--text-secondary);">
          Всего прочитано: 0 стр.
        </p>
      </div>
      <div class="flex items-center gap-2.5 shrink-0 pt-0.5">
        <!-- Daily Statistics Button -->
        <button id="openStatsBtn" type="button" aria-label="Ежедневная статистика" title="Статистика чтения"
          class="w-9 h-9 rounded-full ios-glass-card flex items-center justify-center transition active:scale-90">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 20h16M7 16v-5m5 5V6m5 10v-8" />
          </svg>
        </button>

        <!-- iOS Theme Toggle Switch -->
        <button id="libraryThemeBtn" type="button" role="switch" aria-checked="false" aria-label="Переключить тему"
          class="ios-switch">
          <span class="ios-switch-thumb">
            <svg id="libraryThemeIcon" class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"></svg>
          </span>
        </button>

        <!-- Add Book "+" Button -->
        <button id="addBookBtn" type="button" aria-label="Добавить книгу"
          class="w-9 h-9 rounded-full flex items-center justify-center transition active:scale-90"
          style="background-color: var(--accent); color: var(--accent-inv);">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 5v14M5 12h14" />
          </svg>
        </button>
      </div>
      <input id="fileInput" type="file" class="hidden"
        accept=".txt,.fb2,.epub,.pdf,.docx,.rtf,.html,.htm,.md" />
    </header>

    <!-- Scrollable Borderless Body -->
    <main class="flex-1 overflow-y-auto no-scrollbar flex flex-col safe-bottom">
      <div class="w-full max-w-2xl mx-auto flex-1 flex flex-col px-5 pb-6">
        <!-- Motivational Quote Block: ~1/5 to 1/4 of viewport height -->
        <section id="quoteSection"
          class="h-[22vh] min-h-[140px] max-h-[240px] flex flex-col justify-center py-3 shrink-0">
          <div id="quoteContainer" class="quote-animate space-y-1.5">
            <p id="quoteText" class="text-sm sm:text-base font-normal italic leading-snug"
              style="font-family: Georgia, 'Times New Roman', serif;">
            </p>
            <p id="quoteTranslation" class="hidden text-xs sm:text-sm leading-snug" style="opacity: 0.5;"></p>
            <p id="quoteAuthor" class="text-[11px] tracking-wide uppercase pt-0.5" style="color: var(--text-secondary);"></p>
          </div>
        </section>

        <!-- Loading indicator -->
        <div id="importProgress" class="hidden py-3 flex items-center gap-2.5 text-xs">
          <div class="w-3.5 h-3.5 border border-t-transparent rounded-full animate-spin"
            style="border-color: var(--text-primary); border-top-color: transparent;"></div>
          <span id="importProgressText">Обработка файла...</span>
        </div>

        <!-- Started Books Section -->
        <section id="startedSection" class="hidden pt-3 space-y-2.5">
          <div class="flex items-center justify-between px-1">
            <h2 class="text-[11px] font-medium uppercase tracking-widest" style="color: var(--text-secondary);">
              Начатые книги
            </h2>
          </div>
          <div id="startedBooksList" class="space-y-2.5"></div>
        </section>

        <!-- Added Books Section -->
        <section id="addedSection" class="hidden pt-5 space-y-2.5">
          <div class="flex items-center justify-between px-1">
            <h2 id="addedSectionTitle" class="text-[11px] font-medium uppercase tracking-widest" style="color: var(--text-secondary);">
              Добавленные книги
            </h2>
            <span id="bookCountBadge" class="text-[10px]" style="color: var(--text-secondary);"></span>
          </div>
          <div id="addedBooksList" class="space-y-2.5"></div>
        </section>
      </div>
    </main>
  </div>

  <!-- READER VIEW -->
  <div id="readerView" class="hidden h-full w-full flex flex-col relative view-transition">
    <!-- Top Reader Bar -->
    <header id="readerTopBar"
      class="safe-top px-4 pb-3 flex items-center justify-between gap-2 shrink-0 z-20 bar-animate"
      style="background-color: var(--bg-primary);">
      <button id="backToLibraryBtn" type="button"
        class="flex items-center gap-1 text-xs font-medium py-1.5 px-2 transition active:scale-95">
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
        </svg>
        <span>Книги</span>
      </button>

      <button id="readerTitleBtn" type="button" class="min-w-0 flex-1 text-center px-2 transition active:opacity-70">
        <span id="readerBookTitle" class="block text-xs sm:text-sm font-medium truncate">Название книги</span>
      </button>

      <button id="readerThemeBtn" type="button" role="switch" aria-checked="false" aria-label="Переключить тему"
        class="ios-switch">
        <span class="ios-switch-thumb">
          <svg id="readerThemeIcon" class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"></svg>
        </span>
      </button>
    </header>

    <!-- Page Canvas Area -->
    <div id="readerViewport" class="flex-1 relative overflow-hidden flex flex-col">
      <!-- Bookmark Ribbon Indicator -->
      <div id="pageBookmarkIndicator" aria-hidden="true"
        class="bookmark-ribbon is-hidden absolute top-1 right-5 z-20 pointer-events-none"
        style="color: var(--accent);">
        <svg class="w-5 h-6 drop-shadow-sm" viewBox="0 0 24 28" fill="currentColor">
          <path d="M5 2a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v24.2a.8.8 0 0 1-1.3.62L12 22.1l-5.7 4.72A.8.8 0 0 1 5 26.2V2z"/>
        </svg>
      </div>

      <div id="pageContentBox" class="flex-1 px-6 sm:px-10 pt-4 pb-2 overflow-hidden transition-transform duration-200 ease-out">
        <div id="readerText" class="reader-text-content w-full h-full"></div>
      </div>

      <!-- Touch / Click Zones -->
      <div id="tapZones" class="absolute inset-0 flex z-10 pointer-events-auto">
        <div id="tapPrev" class="w-1/4 h-full cursor-pointer" title="Предыдущая страница"></div>
        <div id="tapCenter" class="w-2/4 h-full cursor-pointer" title="Показать/скрыть меню"></div>
        <div id="tapNext" class="w-1/4 h-full cursor-pointer" title="Следующая страница"></div>
      </div>
    </div>

    <!-- Bottom Reader Bar: Only Font Size Slider + Read Percentage -->
    <footer id="readerBottomBar"
      class="safe-bottom px-5 pt-3 space-y-2 shrink-0 z-20 bar-animate"
      style="background-color: var(--bg-primary);">
      <div class="max-w-xl mx-auto flex items-center gap-3">
        <span class="text-xs font-medium" style="color: var(--text-secondary);">A</span>
        <input id="fontSizeSlider" type="range" min="14" max="30" step="1" value="18"
          class="flex-1 accent-zinc-800 dark:accent-zinc-200 cursor-pointer" />
        <span class="text-base font-medium" style="color: var(--text-secondary);">A</span>
        <span id="fontSizeLabel" class="text-[11px] font-mono w-9 text-right shrink-0" style="color: var(--text-secondary);">
          18px
        </span>
      </div>
      <div class="max-w-xl mx-auto flex items-center justify-center text-[11px]" style="color: var(--text-secondary);">
        <span id="readProgressText">Страница 1 из 1</span>
      </div>
    </footer>
  </div>

  <!-- DAILY STATISTICS MODAL (Matching App Glass Style) -->
  <div id="statsModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/45 backdrop-blur-sm modal-backdrop">
    <div class="w-full max-w-md rounded-[28px] p-5 sm:p-6 ios-glass-card shadow-2xl space-y-5 modal-card">
      <div class="flex items-start justify-between gap-3">
        <div>
          <p class="text-[11px] uppercase tracking-widest" style="color: var(--text-secondary);">Ежедневная статистика</p>
          <h3 id="statsTodayHero" class="text-3xl sm:text-4xl font-bold tracking-tight mt-0.5">0 стр.</h3>
        </div>
        <button id="statsCloseBtn" type="button" aria-label="Закрыть статистику"
          class="w-8 h-8 rounded-full soft-surface flex items-center justify-center transition active:scale-90">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- 7-Day Bar Chart -->
      <div class="relative pt-2">
        <div class="flex items-end gap-2">
          <div class="flex-1 relative h-36 flex items-end justify-between gap-2 pr-2"
            style="background-image: linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px); background-size: 100% 50%; background-repeat: repeat-y;">
            <div id="statsBarsContainer" class="w-full h-full flex items-end justify-between gap-2 pt-2"></div>
          </div>
          <div class="h-36 flex flex-col justify-between text-[10px] text-right shrink-0 w-10 pb-0.5" style="color: var(--text-secondary);">
            <span id="statsScaleMax">20 стр</span>
            <span id="statsScaleMid">10 стр</span>
            <span>0</span>
          </div>
        </div>
        <div id="statsDaysLabels" class="flex items-center justify-between pr-12 pt-1.5 text-[10px]" style="color: var(--text-secondary);"></div>
      </div>

      <!-- 3-Column Comparison Metrics -->
      <div class="grid grid-cols-3 gap-2 pt-1">
        <div>
          <p class="text-[11px]" style="color: var(--text-secondary);">Сегодня</p>
          <p id="statsTodayVal" class="text-sm font-semibold mt-0.5">0 стр.</p>
        </div>
        <div>
          <p class="text-[11px]" style="color: var(--text-secondary);">Вчера</p>
          <p id="statsYesterdayVal" class="text-sm font-semibold mt-0.5">0 стр.</p>
        </div>
        <div>
          <p class="text-[11px]" style="color: var(--text-secondary);">За неделю</p>
          <p id="statsWeekVal" class="text-sm font-semibold mt-0.5">0 стр.</p>
        </div>
      </div>

      <!-- Top Books Read Breakdown -->
      <div class="space-y-2 pt-1">
        <p class="text-[11px] uppercase tracking-wider" style="color: var(--text-secondary);">Прочитано по книгам</p>
        <div id="statsBooksBreakdown" class="grid grid-cols-2 gap-2.5 max-h-28 overflow-y-auto no-scrollbar"></div>
      </div>
    </div>
  </div>

  <!-- BOOK PARAMETERS / INFO MODAL -->
  <div id="infoModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/45 backdrop-blur-sm modal-backdrop">
    <div class="w-full max-w-sm rounded-2xl p-5 space-y-4 modal-card ios-glass-card">
      <div class="flex items-center justify-between">
        <h3 class="text-sm font-semibold">Параметры книги</h3>
        <button id="infoCloseBtn" type="button" class="w-7 h-7 rounded-full soft-surface flex items-center justify-center active:scale-90">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div class="space-y-2.5 text-xs">
        <div class="flex justify-between gap-3">
          <span style="color: var(--text-secondary);">Книга</span>
          <span id="infoBookTitle" class="font-medium text-right truncate max-w-[60%]"></span>
        </div>
        <div class="flex justify-between gap-3">
          <span style="color: var(--text-secondary);">Файл</span>
          <span id="infoFileName" class="font-medium text-right truncate max-w-[60%]"></span>
        </div>
        <div class="flex justify-between gap-3">
          <span style="color: var(--text-secondary);">Формат</span>
          <span id="infoFormat" class="font-medium text-right"></span>
        </div>
        <div class="flex justify-between gap-3">
          <span style="color: var(--text-secondary);">Страниц</span>
          <span id="infoPages" class="font-medium text-right"></span>
        </div>
        <div class="flex justify-between gap-3">
          <span style="color: var(--text-secondary);">Вес файла</span>
          <span id="infoWeight" class="font-medium text-right"></span>
        </div>
      </div>

      <div class="pt-3 border-t space-y-2" style="border-color: var(--grid-line);">
        <div class="flex items-center justify-between">
          <span class="text-[11px] uppercase tracking-wider font-medium" style="color: var(--text-secondary);">
            Страницы с закладками
          </span>
          <span id="infoBookmarksCount" class="text-[11px]" style="color: var(--text-secondary);"></span>
        </div>
        <div id="infoBookmarksList" class="space-y-1.5 max-h-44 overflow-y-auto no-scrollbar"></div>
      </div>
    </div>
  </div>

  <!-- RENAME BOOK MODAL -->
  <div id="renameModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/45 backdrop-blur-sm modal-backdrop">
    <div class="w-full max-w-sm rounded-2xl p-5 space-y-4 modal-card ios-glass-card">
      <h3 class="text-sm font-semibold">Редактор названия книги</h3>
      <input id="renameInput" type="text" maxlength="120"
        class="w-full px-3.5 py-2.5 rounded-xl soft-surface text-sm outline-none transition"
        style="color: var(--text-primary);"
        placeholder="Введите новое название" />
      <div class="flex items-center justify-end gap-2">
        <button id="renameCancelBtn" type="button"
          class="px-3.5 py-1.5 rounded-xl text-xs font-medium soft-surface transition active:scale-95">
          Отмена
        </button>
        <button id="renameSaveBtn" type="button"
          class="px-3.5 py-1.5 rounded-xl text-xs font-medium transition active:scale-95"
          style="background-color: var(--accent); color: var(--accent-inv);">
          Сохранить
        </button>
      </div>
    </div>
  </div>

  <!-- DELETE CONFIRM MODAL -->
  <div id="deleteModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/45 backdrop-blur-sm modal-backdrop">
    <div class="w-full max-w-sm rounded-2xl p-5 space-y-4 modal-card ios-glass-card">
      <h3 class="text-sm font-semibold">Удалить книгу?</h3>
      <p id="deleteModalText" class="text-xs leading-relaxed" style="color: var(--text-secondary);"></p>
      <div class="flex items-center justify-end gap-2">
        <button id="deleteCancelBtn" type="button"
          class="px-3.5 py-1.5 rounded-xl text-xs font-medium soft-surface transition active:scale-95">
          Отмена
        </button>
        <button id="deleteConfirmBtn" type="button"
          class="px-3.5 py-1.5 rounded-xl text-xs font-medium text-white bg-red-600 transition active:scale-95">
          Удалить
        </button>
      </div>
    </div>
  </div>

  <!-- TOAST NOTIFICATION -->
  <div id="toast"
    class="hidden fixed bottom-16 left-1/2 -translate-x-1/2 z-50 px-4 py-2 rounded-full text-xs font-medium text-white bg-zinc-900/90 pointer-events-none toast-anim">
  </div>

  <!-- Hidden measurement container for exact pagination -->
  <div id="measureBox" aria-hidden="true"
    class="reader-text-content fixed -left-[9999px] top-0 pointer-events-none invisible"></div>

  <script>
    if (typeof pdfjsLib !== 'undefined') {
      pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
    }

    // ---------- State & Storage ----------
    const DB_NAME = 'BookReaderDB';
    const DB_VERSION = 1;
    const STORE_BOOKS = 'books';

    const state = {
      books: [],
      activeBookId: null,
      pages: [],
      currentPageIndex: 0,
      fontSize: 18,
      theme: 'white',
      totalPagesRead: 0,
      dailyStats: {},
      controlsVisible: true,
      editingBookId: null,
      deletingBookId: null,
      userIp: 'local',
      userName: ''
    };

    const FALLBACK_QUOTES = [
      { text: 'A book is a dream that you hold in your hand.', translation: 'Книга — это мечта, которую вы держите в руках.', author: 'Neil Gaiman' },
      { text: 'A room without books is like a body without a soul.', translation: 'Дом без книг подобен телу, лишённому души.', author: 'Marcus Tullius Cicero' },
      { text: 'There is no friend as loyal as a book.', translation: 'Нет друга вернее, чем книга.', author: 'Ernest Hemingway' },
      { text: 'Reading is to the mind what exercise is to the body.', translation: 'Чтение для ума — то же, что физические упражнения для тела.', author: 'Joseph Addison' },
      { text: 'Books are a uniquely portable magic.', translation: 'Книги — это уникальная портативная магия.', author: 'Stephen King' },
      { text: 'Once you learn to read, you will be forever free.', translation: 'Научившись читать, вы навсегда станете свободным.', author: 'Frederick Douglass' }
    ];

    function getDateKey(offsetDays) {
      const d = new Date();
      d.setDate(d.getDate() + (offsetDays || 0));
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      return `${y}-${m}-${day}`;
    }

    function loadSettings() {
      try {
        const savedSize = parseInt(localStorage.getItem('reader_font_size'), 10);
        if (!isNaN(savedSize) && savedSize >= 14 && savedSize <= 30) {
          state.fontSize = savedSize;
        }
        const savedTheme = localStorage.getItem('reader_theme');
        if (savedTheme === 'black' || savedTheme === 'white') {
          state.theme = savedTheme;
        }
        const savedTotal = parseInt(localStorage.getItem('reader_total_pages'), 10);
        if (!isNaN(savedTotal) && savedTotal >= 0) {
          state.totalPagesRead = savedTotal;
        }
        const savedDaily = JSON.parse(localStorage.getItem('reader_daily_stats') || '{}');
        if (savedDaily && typeof savedDaily === 'object') {
          state.dailyStats = savedDaily;
        }
      } catch (e) {}
    }

    function saveSettings() {
      try {
        localStorage.setItem('reader_font_size', String(state.fontSize));
        localStorage.setItem('reader_theme', state.theme);
        localStorage.setItem('reader_total_pages', String(state.totalPagesRead));
        localStorage.setItem('reader_daily_stats', JSON.stringify(state.dailyStats));
      } catch (e) {}
    }

    function recordDailyPages(count) {
      if (count <= 0) return;
      const todayKey = getDateKey(0);
      state.dailyStats[todayKey] = (state.dailyStats[todayKey] || 0) + count;
      state.totalPagesRead += count;
      saveSettings();
    }

    // ---------- IP-Based User Name Memory ----------
    async function resolveUserIpAndName() {
      let detectedIp = '';
      try {
        const controller = new AbortController();
        const tid = setTimeout(() => controller.abort(), 2500);
        const res = await fetch('https://api.ipify.org?format=json', {
          cache: 'no-store',
          signal: controller.signal
        });
        clearTimeout(tid);
        if (res.ok) {
          const data = await res.json();
          if (data && data.ip) detectedIp = data.ip;
        }
      } catch (e) {}

      let profiles = {};
      let lastIp = '';
      try {
        profiles = JSON.parse(localStorage.getItem('reader_ip_profiles') || '{}');
        lastIp = localStorage.getItem('reader_last_ip') || '';
      } catch (e) {}

      state.userIp = detectedIp || lastIp || 'local';
      try {
        if (detectedIp) localStorage.setItem('reader_last_ip', detectedIp);
      } catch (e) {}

      const savedName = profiles[state.userIp] || profiles['local'] || '';
      state.userName = savedName;
      updateGreeting();

      if (!savedName) {
        const welcomeEl = document.getElementById('welcomeScreen');
        welcomeEl.classList.remove('hidden');
        requestAnimationFrame(() => {
          welcomeEl.classList.remove('view-hidden');
          setTimeout(() => document.getElementById('welcomeNameInput').focus(), 120);
        });
      }
    }

    function saveUserNameForIp(name) {
      const cleanName = name.trim();
      if (!cleanName) return;
      state.userName = cleanName;
      try {
        const profiles = JSON.parse(localStorage.getItem('reader_ip_profiles') || '{}');
        profiles[state.userIp] = cleanName;
        profiles['local'] = cleanName;
        localStorage.setItem('reader_ip_profiles', JSON.stringify(profiles));
      } catch (e) {}

      updateGreeting();
      const welcomeEl = document.getElementById('welcomeScreen');
      welcomeEl.classList.add('view-hidden');
      setTimeout(() => welcomeEl.classList.add('hidden'), 400);
    }

    function updateGreeting() {
      const heading = document.getElementById('greetingHeading');
      if (!heading) return;
      heading.innerHTML = '';
      if (state.userName) {
        heading.appendChild(document.createTextNode('Здравствуйте, '));
        const nameSpan = document.createElement('span');
        nameSpan.className = 'font-bold';
        nameSpan.textContent = state.userName;
        heading.appendChild(nameSpan);
        heading.appendChild(document.createTextNode('!'));
      } else {
        heading.textContent = 'Здравствуйте!';
      }
    }

    // ---------- Short Motivational Quote + Auto Translation ----------
    function isRussianText(str) {
      return /[а-яА-ЯёЁ]/.test(str || '');
    }

    async function translateToRussian(text) {
      try {
        const controller = new AbortController();
        const tid = setTimeout(() => controller.abort(), 3500);
        const url = 'https://api.mymemory.translated.net/get?q=' +
          encodeURIComponent(text) + '&langpair=en|ru';
        const res = await fetch(url, { signal: controller.signal });
        clearTimeout(tid);
        if (res.ok) {
          const data = await res.json();
          const translated = data && data.responseData && data.responseData.translatedText;
          if (translated && isRussianText(translated)) {
            return translated;
          }
        }
      } catch (e) {}
      return '';
    }

    async function loadMotivationalQuote() {
      const container = document.getElementById('quoteContainer');
      const quoteEl = document.getElementById('quoteText');
      const translationEl = document.getElementById('quoteTranslation');
      const authorEl = document.getElementById('quoteAuthor');

      let lastQuoteText = '';
      try {
        lastQuoteText = localStorage.getItem('reader_last_quote') || '';
      } catch (e) {}

      let chosen = null;

      for (let attempt = 0; attempt < 2 && !chosen; attempt++) {
        try {
          const controller = new AbortController();
          const tid = setTimeout(() => controller.abort(), 3000);
          const res = await fetch('https://dummyjson.com/quotes/random', {
            cache: 'no-store',
            signal: controller.signal
          });
          clearTimeout(tid);
          if (res.ok) {
            const data = await res.json();
            if (data && data.quote && data.quote !== lastQuoteText && data.quote.length <= 125) {
              chosen = { text: data.quote, author: data.author || '' };
            }
          }
        } catch (e) {
          break;
        }
      }

      let translation = '';
      if (chosen && !isRussianText(chosen.text)) {
        translation = await translateToRussian(chosen.text);
        if (!translation) {
          chosen = null;
        }
      }

      if (!chosen) {
        const pool = FALLBACK_QUOTES.filter(q => q.text !== lastQuoteText);
        const source = pool.length > 0 ? pool : FALLBACK_QUOTES;
        chosen = source[Math.floor(Math.random() * source.length)];
        translation = chosen.translation || '';
      }

      try {
        localStorage.setItem('reader_last_quote', chosen.text);
      } catch (e) {}

      quoteEl.textContent = `«${chosen.text}»`;
      if (translation) {
        translationEl.textContent = translation;
        translationEl.classList.remove('hidden');
      } else {
        translationEl.classList.add('hidden');
      }
      authorEl.textContent = chosen.author ? `— ${chosen.author}` : '';

      container.classList.remove('quote-visible');
      requestAnimationFrame(() => {
        requestAnimationFrame(() => {
          container.classList.add('quote-visible');
        });
      });
    }

    // ---------- IndexedDB Wrapper ----------
    let dbInstance = null;

    function openDatabase() {
      return new Promise((resolve) => {
        if (!window.indexedDB) {
          resolve(null);
          return;
        }
        try {
          const req = indexedDB.open(DB_NAME, DB_VERSION);
          req.onupgradeneeded = (event) => {
            const db = event.target.result;
            if (!db.objectStoreNames.contains(STORE_BOOKS)) {
              db.createObjectStore(STORE_BOOKS, { keyPath: 'id' });
            }
          };
          req.onsuccess = () => {
            dbInstance = req.result;
            resolve(dbInstance);
          };
          req.onerror = () => resolve(null);
        } catch (e) {
          resolve(null);
        }
      });
    }

    function dbGetAllBooks() {
      return new Promise((resolve) => {
        if (!dbInstance) {
          resolve([]);
          return;
        }
        try {
          const tx = dbInstance.transaction(STORE_BOOKS, 'readonly');
          const req = tx.objectStore(STORE_BOOKS).getAll();
          req.onsuccess = () => resolve(req.result || []);
          req.onerror = () => resolve([]);
        } catch (e) {
          resolve([]);
        }
      });
    }

    function dbPutBook(book) {
      return new Promise((resolve) => {
        if (!dbInstance) {
          resolve();
          return;
        }
        try {
          const tx = dbInstance.transaction(STORE_BOOKS, 'readwrite');
          tx.objectStore(STORE_BOOKS).put(book);
          tx.oncomplete = () => resolve();
          tx.onerror = () => resolve();
        } catch (e) {
          resolve();
        }
      });
    }

    function dbDeleteBook(id) {
      return new Promise((resolve) => {
        if (!dbInstance) {
          resolve();
          return;
        }
        try {
          const tx = dbInstance.transaction(STORE_BOOKS, 'readwrite');
          tx.objectStore(STORE_BOOKS).delete(id);
          tx.oncomplete = () => resolve();
          tx.onerror = () => resolve();
        } catch (e) {
          resolve();
        }
      });
    }

    // ---------- Default Sample Book ----------
    function createSampleBook() {
      const sampleText = [
        'Добро пожаловать в вашу личную читалку для iPhone!',
        '',
        'Управление чтением:',
        '• Листайте страницы свайпом влево/вправо или касанием краёв экрана.',
        '• Коснитесь центра экрана, чтобы скрыть или показать панель управления.',
        '• Меняйте размер шрифта ползунком и переключайте белую или чёрную тему тумблером.',
        '• В списке книг удерживайте карточку, чтобы плавно поменять книги местами.',
        '• Нажимайте на три точки (⋯) рядом с книгой, чтобы посмотреть её параметры и вес файла.'
      ].join('\n');

      return {
        id: 'sample-welcome-book',
        title: 'Добро пожаловать в читалку',
        fileName: 'welcome.txt',
        fileSize: new Blob([sampleText]).size,
        format: 'TXT',
        text: sampleText,
        charOffset: 0,
        maxPagesRead: 0,
        lastPageCount: 1,
        started: false,
        bookmarks: [],
        order: 0,
        addedAt: Date.now()
      };
    }

    // ---------- File Parsers ----------
    function normalizeText(str) {
      return (str || '')
        .replace(/\r\n/g, '\n')
        .replace(/\r/g, '\n')
        .replace(/[ \t]+\n/g, '\n')
        .replace(/\n{3,}/g, '\n\n')
        .trim();
    }

    function decodeTextBuffer(buffer) {
      const utf8Decoder = new TextDecoder('utf-8', { fatal: true });
      try {
        return utf8Decoder.decode(buffer);
      } catch (e) {
        try {
          return new TextDecoder('windows-1251').decode(buffer);
        } catch (e2) {
          return new TextDecoder('utf-8').decode(buffer);
        }
      }
    }

    function stripHtmlToText(html) {
      const doc = new DOMParser().parseFromString(html, 'text/html');
      doc.querySelectorAll('script, style').forEach(el => el.remove());
      const blocks = doc.querySelectorAll('p, h1, h2, h3, h4, h5, h6, li, div, blockquote');
      if (blocks.length > 0) {
        const lines = [];
        blocks.forEach(el => {
          if (!el.querySelector('p, h1, h2, h3, h4, h5, h6, div, blockquote')) {
            const t = (el.textContent || '').replace(/\s+/g, ' ').trim();
            if (t) lines.push(t);
          }
        });
        if (lines.length > 0) return lines.join('\n\n');
      }
      return doc.body ? (doc.body.textContent || '') : '';
    }

    function parseFB2(xmlText) {
      const doc = new DOMParser().parseFromString(xmlText, 'text/xml');
      const titleEl = doc.querySelector('book-title');
      const extractedTitle = titleEl ? titleEl.textContent.trim() : '';

      const bodyEls = doc.querySelectorAll('body');
      const paragraphs = [];
      const targetRoots = bodyEls.length > 0 ? bodyEls : [doc.documentElement];

      targetRoots.forEach(root => {
        if (!root) return;
        const nodes = root.querySelectorAll('title, subtitle, p, v, empty-line');
        nodes.forEach(node => {
          const tag = node.tagName.toLowerCase();
          if (tag === 'empty-line') {
            paragraphs.push('');
          } else {
            const t = (node.textContent || '').replace(/\s+/g, ' ').trim();
            if (t) paragraphs.push(t);
          }
        });
      });

      return {
        title: extractedTitle,
        text: normalizeText(paragraphs.join('\n\n'))
      };
    }

    async function parseEPUB(arrayBuffer) {
      if (typeof JSZip === 'undefined') {
        throw new Error('Библиотека для EPUB не загрузилась. Проверьте подключение к интернету.');
      }
      const zip = await JSZip.loadAsync(arrayBuffer);
      const containerFile = zip.file('META-INF/container.xml');
      if (!containerFile) {
        throw new Error('Некорректный EPUB файл (отсутствует container.xml).');
      }
      const containerXml = await containerFile.async('text');
      const containerDoc = new DOMParser().parseFromString(containerXml, 'text/xml');
      const rootfileEl = containerDoc.querySelector('rootfile');
      const opfPath = rootfileEl ? rootfileEl.getAttribute('full-path') : null;
      if (!opfPath) {
        throw new Error('Не найден корневой файл книги в EPUB.');
      }

      const opfFile = zip.file(opfPath);
      if (!opfFile) throw new Error('Не удалось прочитать структуру EPUB.');
      const opfXml = await opfFile.async('text');
      const opfDoc = new DOMParser().parseFromString(opfXml, 'text/xml');

      const titleEl = opfDoc.querySelector('metadata title, dc\\:title, title');
      const extractedTitle = titleEl ? titleEl.textContent.trim() : '';

      const baseDir = opfPath.includes('/') ? opfPath.slice(0, opfPath.lastIndexOf('/') + 1) : '';
      const manifestMap = {};
      opfDoc.querySelectorAll('manifest item').forEach(item => {
        const id = item.getAttribute('id');
        const href = item.getAttribute('href');
        if (id && href) manifestMap[id] = decodeURIComponent(href);
      });

      const spineRefs = Array.from(opfDoc.querySelectorAll('spine itemref'))
        .map(ref => ref.getAttribute('idref'))
        .filter(Boolean);

      const chapters = [];
      for (const idref of spineRefs) {
        const href = manifestMap[idref];
        if (!href) continue;
        const fullPath = baseDir + href;
        const chapterFile = zip.file(fullPath) || zip.file(href);
        if (!chapterFile) continue;
        const html = await chapterFile.async('text');
        const text = stripHtmlToText(html);
        if (text.trim()) chapters.push(text.trim());
      }

      return {
        title: extractedTitle,
        text: normalizeText(chapters.join('\n\n'))
      };
    }

    async function parsePDF(arrayBuffer) {
      if (typeof pdfjsLib === 'undefined') {
        throw new Error('Библиотека для PDF не загрузилась. Проверьте подключение к интернету.');
      }
      const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
      const pages = [];
      for (let i = 1; i <= pdf.numPages; i++) {
        const page = await pdf.getPage(i);
        const content = await page.getTextContent();
        const strings = content.items.map(item => item.str);
        const pageText = strings.join(' ').replace(/\s+/g, ' ').trim();
        if (pageText) pages.push(pageText);
      }
      return normalizeText(pages.join('\n\n'));
    }

    async function parseDOCX(arrayBuffer) {
      if (typeof JSZip === 'undefined') {
        throw new Error('Библиотека для DOCX не загрузилась. Проверьте подключение к интернету.');
      }
      const zip = await JSZip.loadAsync(arrayBuffer);
      const docFile = zip.file('word/document.xml');
      if (!docFile) throw new Error('Некорректный DOCX файл.');
      const xml = await docFile.async('text');
      const doc = new DOMParser().parseFromString(xml, 'text/xml');
      const pNodes = doc.getElementsByTagName('w:p');
      const lines = [];
      for (let i = 0; i < pNodes.length; i++) {
        const tNodes = pNodes[i].getElementsByTagName('w:t');
        let line = '';
        for (let j = 0; j < tNodes.length; j++) {
          line += tNodes[j].textContent || '';
        }
        if (line.trim()) lines.push(line.trim());
      }
      return normalizeText(lines.join('\n\n'));
    }

    function parseRTF(rtfText) {
      let text = rtfText
        .replace(/\\par[d]?/g, '\n')
        .replace(/\\line/g, '\n')
        .replace(/\\'([0-9a-fA-F]{2})/g, (_, hex) => {
          const code = parseInt(hex, 16);
          try {
            return new TextDecoder('windows-1251').decode(new Uint8Array([code]));
          } catch (e) {
            return '';
          }
        })
        .replace(/\\u(-?\d+)\??/g, (_, num) => {
          const code = parseInt(num, 10);
          return String.fromCharCode(code < 0 ? code + 65536 : code);
        })
        .replace(/\{\\[^{}]*\}/g, '')
        .replace(/\\[a-zA-Z]+-?\d* ?/g, '')
        .replace(/[{}]/g, '');
      return normalizeText(text);
    }

    async function parseBookFile(file) {
      const fileName = file.name || 'Без названия';
      const ext = fileName.includes('.') ? fileName.split('.').pop().toLowerCase() : 'txt';
      const baseTitle = fileName.replace(/\.[^/.]+$/, '');
      const buffer = await file.arrayBuffer();

      let title = baseTitle;
      let text = '';

      if (ext === 'epub') {
        const res = await parseEPUB(buffer);
        if (res.title) title = res.title;
        text = res.text;
      } else if (ext === 'fb2') {
        const xmlText = decodeTextBuffer(buffer);
        const res = parseFB2(xmlText);
        if (res.title) title = res.title;
        text = res.text;
      } else if (ext === 'pdf') {
        text = await parsePDF(buffer);
      } else if (ext === 'docx') {
        text = await parseDOCX(buffer);
      } else if (ext === 'rtf') {
        const raw = decodeTextBuffer(buffer);
        text = parseRTF(raw);
      } else if (ext === 'html' || ext === 'htm') {
        const raw = decodeTextBuffer(buffer);
        text = normalizeText(stripHtmlToText(raw));
      } else {
        text = normalizeText(decodeTextBuffer(buffer));
      }

      if (!text) {
        throw new Error('Не удалось извлечь текст из файла.');
      }

      const minOrder = state.books.reduce((min, b) => Math.min(min, b.order || 0), 0);

      return {
        id: 'book-' + Date.now() + '-' + Math.random().toString(36).slice(2, 7),
        title,
        fileName,
        fileSize: file.size || buffer.byteLength,
        format: ext.toUpperCase(),
        text,
        charOffset: 0,
        maxPagesRead: 0,
        lastPageCount: 1,
        started: false,
        bookmarks: [],
        order: minOrder - 1,
        addedAt: Date.now()
      };
    }

    function formatBytes(bytes) {
      if (!bytes || bytes <= 0) return '—';
      if (bytes < 1024) return `${bytes} Б`;
      if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} КБ`;
      return `${(bytes / (1024 * 1024)).toFixed(2)} МБ`;
    }

    // ---------- Pagination Engine ----------
    function paginateText(text, fontSize) {
      const box = document.getElementById('pageContentBox');
      const measure = document.getElementById('measureBox');
      if (!box || !measure || !text) {
        return [{ startOffset: 0, text: text || '' }];
      }

      const style = window.getComputedStyle(box);
      const padX = parseFloat(style.paddingLeft) + parseFloat(style.paddingRight);
      const padY = parseFloat(style.paddingTop) + parseFloat(style.paddingBottom);
      const width = Math.max(box.clientWidth - padX, 180);
      const height = Math.max(box.clientHeight - padY, 160);

      measure.style.width = width + 'px';
      measure.style.fontSize = fontSize + 'px';
      measure.style.lineHeight = '1.55';

      const pages = [];
      let pos = 0;
      const len = text.length;

      while (pos < len) {
        let low = 1;
        let high = Math.min(len - pos, 3500);
        let best = 1;

        while (low <= high) {
          const mid = Math.floor((low + high) / 2);
          measure.textContent = text.slice(pos, pos + mid);
          if (measure.scrollHeight <= height) {
            best = mid;
            low = mid + 1;
          } else {
            high = mid - 1;
          }
        }

        let end = pos + best;
        if (end < len) {
          const slice = text.slice(pos, end);
          const lastBreak = Math.max(slice.lastIndexOf(' '), slice.lastIndexOf('\n'));
          if (lastBreak > Math.floor(best * 0.45)) {
            end = pos + lastBreak + 1;
          }
        }

        const pageText = text.slice(pos, end).trimEnd();
        pages.push({ startOffset: pos, text: pageText });
        pos = end;
        while (pos < len && (text[pos] === ' ' || text[pos] === '\n')) {
          if (text[pos] === '\n' && text[pos + 1] === '\n') {
            pos += 2;
            break;
          }
          pos++;
        }
      }

      return pages.length > 0 ? pages : [{ startOffset: 0, text }];
    }

    // ---------- Smooth Drag-and-Drop Reordering ----------
    let dragState = null;

    function attachDragReorder(card, bookId, listEl) {
      let startY = 0;
      let holdTimer = null;
      let activeDrag = false;
      let suppressNextClick = false;

      const clearDrag = () => {
        clearTimeout(holdTimer);
        if (!activeDrag) return;
        activeDrag = false;
        card.classList.remove('is-dragging');
        card.style.transform = '';

        const allCards = Array.from(listEl.children);
        allCards.forEach(c => {
          c.style.transform = '';
          c.style.transition = '';
        });

        if (dragState && dragState.targetIndex !== dragState.startIndex) {
          const ids = allCards.map(c => c.dataset.bookId);
          const movedId = ids.splice(dragState.startIndex, 1)[0];
          ids.splice(dragState.targetIndex, 0, movedId);

          ids.forEach((id, idx) => {
            const b = state.books.find(item => item.id === id);
            if (b) {
              b.order = idx;
              dbPutBook(b);
            }
          });
          renderLibrary();
        }
        dragState = null;
      };

      card.addEventListener('pointerdown', (e) => {
        if (e.target.closest('button[data-action]')) return;
        startY = e.clientY;
        suppressNextClick = false;

        holdTimer = setTimeout(() => {
          activeDrag = true;
          suppressNextClick = true;
          const cards = Array.from(listEl.children);
          const startIndex = cards.indexOf(card);
          const rects = cards.map(c => c.getBoundingClientRect());
          const itemStep = rects.length > 1
            ? (rects[1].top - rects[0].top)
            : (rects[0].height + 10);

          dragState = {
            startIndex,
            targetIndex: startIndex,
            rects,
            itemStep
          };
          card.classList.add('is-dragging');
          try { card.setPointerCapture(e.pointerId); } catch (err) {}
        }, 220);
      });

      card.addEventListener('pointermove', (e) => {
        if (!activeDrag) {
          if (Math.abs(e.clientY - startY) > 10) {
            clearTimeout(holdTimer);
          }
          return;
        }
        e.preventDefault();
        const dy = e.clientY - startY;
        card.style.transform = `translateY(${dy}px) scale(1.03)`;

        const cards = Array.from(listEl.children);
        const shiftSlots = Math.round(dy / dragState.itemStep);
        const newTarget = Math.max(0, Math.min(cards.length - 1, dragState.startIndex + shiftSlots));
        dragState.targetIndex = newTarget;

        cards.forEach((c, idx) => {
          if (c === card) return;
          c.style.transition = 'transform 0.25s cubic-bezier(0.22, 1, 0.36, 1)';
          if (dragState.startIndex < newTarget && idx > dragState.startIndex && idx <= newTarget) {
            c.style.transform = `translateY(${-dragState.itemStep}px)`;
          } else if (dragState.startIndex > newTarget && idx >= newTarget && idx < dragState.startIndex) {
            c.style.transform = `translateY(${dragState.itemStep}px)`;
          } else {
            c.style.transform = '';
          }
        });
      });

      card.addEventListener('pointerup', clearDrag);
      card.addEventListener('pointercancel', clearDrag);
      card.addEventListener('click', (e) => {
        if (suppressNextClick) {
          e.preventDefault();
          e.stopPropagation();
          suppressNextClick = false;
        }
      }, true);
    }

    // ---------- UI Rendering ----------
    function applyTheme() {
      const isBlack = state.theme === 'black';
      document.body.classList.toggle('theme-black', isBlack);
      document.body.classList.toggle('theme-white', !isBlack);

      const meta = document.getElementById('themeColorMeta');
      if (meta) meta.setAttribute('content', isBlack ? '#000000' : '#f5f5f7');

      const libBtn = document.getElementById('libraryThemeBtn');
      const readBtn = document.getElementById('readerThemeBtn');
      if (libBtn) libBtn.setAttribute('aria-checked', String(isBlack));
      if (readBtn) readBtn.setAttribute('aria-checked', String(isBlack));

      const sunPath = '<path stroke-linecap="round" stroke-linejoin="round" d="M12 3v2m0 14v2m9-9h-2M5 12H3m15.364-6.364l-1.414 1.414M7.05 16.95l-1.414 1.414m0-12.728l1.414 1.414m9.9 9.9l1.414 1.414M12 8a4 4 0 100 8 4 4 0 000-8z" />';
      const moonPath = '<path stroke-linecap="round" stroke-linejoin="round" d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z" />';

      const libIcon = document.getElementById('libraryThemeIcon');
      const readIcon = document.getElementById('readerThemeIcon');

      if (libIcon) libIcon.innerHTML = isBlack ? moonPath : sunPath;
      if (readIcon) readIcon.innerHTML = isBlack ? moonPath : sunPath;
    }

    function renderLibrary() {
      document.getElementById('globalStatsText').textContent =
        `Всего прочитано: ${state.totalPagesRead} стр.`;

      const sorted = [...state.books].sort((a, b) => {
        const oa = typeof a.order === 'number' ? a.order : 0;
        const ob = typeof b.order === 'number' ? b.order : 0;
        if (oa !== ob) return oa - ob;
        return (b.addedAt || 0) - (a.addedAt || 0);
      });

      const started = sorted.filter(b => b.started);
      const added = sorted.filter(b => !b.started);

      const startedSection = document.getElementById('startedSection');
      const startedList = document.getElementById('startedBooksList');
      const addedSection = document.getElementById('addedSection');
      const addedList = document.getElementById('addedBooksList');
      const countBadge = document.getElementById('bookCountBadge');

      startedList.innerHTML = '';
      addedList.innerHTML = '';

      if (started.length > 0) {
        startedSection.classList.remove('hidden');
        started.forEach(book => startedList.appendChild(createGlassBookCard(book, startedList)));
      } else {
        startedSection.classList.add('hidden');
      }

      countBadge.textContent = `${added.length}`;
      if (added.length > 0) {
        addedSection.classList.remove('hidden');
        added.forEach(book => addedList.appendChild(createGlassBookCard(book, addedList)));
      } else {
        addedSection.classList.add('hidden');
      }
    }

    function createGlassBookCard(book, parentList) {
      const card = document.createElement('div');
      card.dataset.bookId = book.id;
      card.className = 'ios-glass-card rounded-2xl px-4 py-3 flex items-center justify-between gap-2.5 cursor-pointer';

      const titleBtn = document.createElement('button');
      titleBtn.type = 'button';
      titleBtn.className = 'flex-1 min-w-0 text-left py-0.5';
      titleBtn.addEventListener('click', () => openBook(book.id));

      const titleEl = document.createElement('span');
      titleEl.className = 'block font-medium text-sm sm:text-base truncate';
      titleEl.textContent = book.title;
      titleBtn.appendChild(titleEl);

      // 3 Action Buttons: Pencil (Edit), Cross (Delete), Three Dots (Parameters)
      const actions = document.createElement('div');
      actions.className = 'flex items-center gap-1 shrink-0';

      const editBtn = document.createElement('button');
      editBtn.type = 'button';
      editBtn.dataset.action = 'edit';
      editBtn.title = 'Изменить название';
      editBtn.className = 'w-8 h-8 rounded-full flex items-center justify-center opacity-60 hover:opacity-100 transition active:scale-90';
      editBtn.innerHTML = '<svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M16.862 4.487l1.651 1.651a1.5 1.5 0 010 2.121l-9.9 9.9-3.3.66.66-3.3 9.9-9.9a1.5 1.5 0 012.121 0z" /></svg>';
      editBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        openRenameModal(book.id);
      });

      const delBtn = document.createElement('button');
      delBtn.type = 'button';
      delBtn.dataset.action = 'delete';
      delBtn.title = 'Удалить';
      delBtn.className = 'w-8 h-8 rounded-full flex items-center justify-center opacity-50 hover:opacity-100 hover:text-red-500 transition active:scale-90';
      delBtn.innerHTML = '<svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" /></svg>';
      delBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        openDeleteModal(book.id);
      });

      const infoBtn = document.createElement('button');
      infoBtn.type = 'button';
      infoBtn.dataset.action = 'info';
      infoBtn.title = 'Параметры книги';
      infoBtn.className = 'w-8 h-8 rounded-full flex items-center justify-center opacity-60 hover:opacity-100 transition active:scale-90';
      infoBtn.innerHTML = '<svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><circle cx="6" cy="12" r="1.5" /><circle cx="12" cy="12" r="1.5" /><circle cx="18" cy="12" r="1.5" /></svg>';
      infoBtn.addEventListener('click', (e) => {
        e.stopPropagation();
        openInfoModal(book.id);
      });

      actions.appendChild(editBtn);
      actions.appendChild(delBtn);
      actions.appendChild(infoBtn);

      card.appendChild(titleBtn);
      card.appendChild(actions);

      attachDragReorder(card, book.id, parentList);
      return card;
    }

    // ---------- Daily Statistics Modal (Matching App Style) ----------
    function openStatsModal() {
      const modal = document.getElementById('statsModal');
      const barsContainer = document.getElementById('statsBarsContainer');
      const labelsContainer = document.getElementById('statsDaysLabels');
      const breakdownEl = document.getElementById('statsBooksBreakdown');

      const dayNames = ['Вс', 'Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб'];
      const days = [];
      for (let offset = -6; offset <= 0; offset++) {
        const key = getDateKey(offset);
        const d = new Date();
        d.setDate(d.getDate() + offset);
        const label = offset === 0 ? 'Сег' : dayNames[d.getDay()];
        days.push({
          key,
          label,
          pages: state.dailyStats[key] || 0,
          isToday: offset === 0
        });
      }

      const todayPages = days[6].pages;
      const yesterdayPages = days[5].pages;
      const weekPages = days.reduce((sum, d) => sum + d.pages, 0);
      const maxVal = Math.max(10, ...days.map(d => d.pages));
      const roundedMax = Math.ceil(maxVal / 5) * 5;

      document.getElementById('statsTodayHero').textContent = `${todayPages} стр.`;
      document.getElementById('statsTodayVal').textContent = `${todayPages} стр.`;
      document.getElementById('statsYesterdayVal').textContent = `${yesterdayPages} стр.`;
      document.getElementById('statsWeekVal').textContent = `${weekPages} стр.`;
      document.getElementById('statsScaleMax').textContent = `${roundedMax} стр`;
      document.getElementById('statsScaleMid').textContent = `${Math.round(roundedMax / 2)} стр`;

      barsContainer.innerHTML = '';
      labelsContainer.innerHTML = '';

      days.forEach((d) => {
        const barWrap = document.createElement('div');
        barWrap.className = 'flex-1 h-full flex items-end justify-center';

        const bar = document.createElement('div');
        const heightPct = d.pages > 0 ? Math.max(8, Math.round((d.pages / roundedMax) * 100)) : 4;
        bar.className = 'w-2.5 sm:w-3 stats-bar-pill';
        bar.style.height = '0%';
        bar.style.backgroundColor = d.isToday ? 'var(--bar-active)' : 'var(--bar-muted)';
        bar.title = `${d.label}: ${d.pages} стр.`;

        barWrap.appendChild(bar);
        barsContainer.appendChild(barWrap);

        const lbl = document.createElement('span');
        lbl.className = 'flex-1 text-center';
        if (d.isToday) {
          lbl.style.color = 'var(--text-primary)';
          lbl.style.fontWeight = '600';
        }
        lbl.textContent = d.label;
        labelsContainer.appendChild(lbl);

        requestAnimationFrame(() => {
          requestAnimationFrame(() => {
            bar.style.height = `${heightPct}%`;
          });
        });
      });

      breakdownEl.innerHTML = '';
      const readBooks = state.books.filter(b => (b.maxPagesRead || 0) > 0);
      if (readBooks.length === 0) {
        const empty = document.createElement('p');
        empty.className = 'col-span-2 text-xs';
        empty.style.color = 'var(--text-secondary)';
        empty.textContent = 'Начните читать любую книгу, чтобы увидеть прогресс.';
        breakdownEl.appendChild(empty);
      } else {
        readBooks.forEach(b => {
          const item = document.createElement('div');
          item.className = 'flex items-center gap-2 min-w-0';

          const badge = document.createElement('div');
          badge.className = 'w-7 h-7 rounded-lg soft-surface flex items-center justify-center text-[9px] font-bold shrink-0';
          badge.textContent = b.format || 'TXT';

          const info = document.createElement('div');
          info.className = 'min-w-0';

          const name = document.createElement('p');
          name.className = 'text-xs font-medium truncate';
          name.textContent = b.title;

          const count = document.createElement('p');
          count.className = 'text-[10px]';
          count.style.color = 'var(--text-secondary)';
          count.textContent = `${b.maxPagesRead} стр.`;

          info.appendChild(name);
          info.appendChild(count);
          item.appendChild(badge);
          item.appendChild(info);
          breakdownEl.appendChild(item);
        });
      }

      modal.classList.remove('hidden');
    }

    function closeStatsModal() {
      document.getElementById('statsModal').classList.add('hidden');
    }

    // ---------- Book Parameters Modal ----------
    function openInfoModal(bookId) {
      const book = state.books.find(b => b.id === bookId);
      if (!book) return;

      const totalPages = Math.max(book.lastPageCount || 1, 1);
      const readPages = Math.min(book.maxPagesRead || 0, totalPages);
      const byteSize = book.fileSize || new Blob([book.text || '']).size;

      document.getElementById('infoBookTitle').textContent = book.title;
      document.getElementById('infoFileName').textContent = book.fileName || `${book.title}.${(book.format || 'txt').toLowerCase()}`;
      document.getElementById('infoFormat').textContent = book.format || 'TXT';
      document.getElementById('infoPages').textContent = `${readPages} из ${totalPages} стр.`;
      document.getElementById('infoWeight').textContent = formatBytes(byteSize);

      renderInfoBookmarks(book);
      document.getElementById('infoModal').classList.remove('hidden');
    }

    function renderInfoBookmarks(book) {
      const listEl = document.getElementById('infoBookmarksList');
      const countEl = document.getElementById('infoBookmarksCount');
      const bookmarks = Array.isArray(book.bookmarks) ? [...book.bookmarks] : [];
      bookmarks.sort((a, b) => (a.charOffset || 0) - (b.charOffset || 0));

      countEl.textContent = bookmarks.length > 0 ? `${bookmarks.length}` : '';
      listEl.innerHTML = '';

      if (bookmarks.length === 0) {
        const empty = document.createElement('p');
        empty.className = 'text-xs py-1';
        empty.style.color = 'var(--text-secondary)';
        empty.textContent = 'Закладок нет. Свайпните страницу чуть вверх при чтении.';
        listEl.appendChild(empty);
        return;
      }

      bookmarks.forEach((bm) => {
        const row = document.createElement('div');
        row.className = 'soft-surface rounded-xl px-3 py-2 flex items-center justify-between gap-2 transition active:scale-[0.98] cursor-pointer';
        row.addEventListener('click', () => {
          closeInfoModal();
          openBook(book.id, bm.charOffset || 0);
        });

        const left = document.createElement('div');
        left.className = 'flex items-center gap-2 min-w-0 flex-1';

        const icon = document.createElement('span');
        icon.className = 'shrink-0 opacity-80';
        icon.innerHTML = '<svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="currentColor"><path d="M6 3a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2v19.5a.5.5 0 0 1-.82.38L12 18.5l-5.18 4.38A.5.5 0 0 1 6 22.5V3z"/></svg>';

        const textWrap = document.createElement('div');
        textWrap.className = 'min-w-0 flex-1';

        const pageLabel = document.createElement('p');
        pageLabel.className = 'text-xs font-medium';
        pageLabel.textContent = `Страница ${bm.pageNum || 1}`;

        const excerptEl = document.createElement('p');
        excerptEl.className = 'text-[11px] truncate';
        excerptEl.style.color = 'var(--text-secondary)';
        excerptEl.textContent = bm.excerpt || 'Закладка';

        textWrap.appendChild(pageLabel);
        textWrap.appendChild(excerptEl);
        left.appendChild(icon);
        left.appendChild(textWrap);

        const removeBtn = document.createElement('button');
        removeBtn.type = 'button';
        removeBtn.title = 'Убрать закладку';
        removeBtn.className = 'w-6 h-6 rounded-full flex items-center justify-center opacity-50 hover:opacity-100 shrink-0 transition active:scale-90';
        removeBtn.innerHTML = '<svg class="w-3 h-3" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>';
        removeBtn.addEventListener('click', (e) => {
          e.stopPropagation();
          book.bookmarks = (book.bookmarks || []).filter(item => item.id !== bm.id);
          dbPutBook(book);
          if (state.activeBookId === book.id) {
            updateBookmarkIndicator();
          }
          renderInfoBookmarks(book);
          showToast('Закладка убрана');
        });

        row.appendChild(left);
        row.appendChild(removeBtn);
        listEl.appendChild(row);
      });
    }

    function closeInfoModal() {
      document.getElementById('infoModal').classList.add('hidden');
    }

    // ---------- Reader Logic ----------
    function openBook(bookId, targetCharOffset) {
      const book = state.books.find(b => b.id === bookId);
      if (!book) return;
      state.activeBookId = book.id;
      book.started = true;
      if (typeof targetCharOffset === 'number' && targetCharOffset >= 0) {
        book.charOffset = targetCharOffset;
      }

      const libView = document.getElementById('libraryView');
      const readView = document.getElementById('readerView');

      libView.classList.add('view-hidden');
      setTimeout(() => {
        libView.classList.add('hidden');
        readView.classList.remove('hidden');
        readView.classList.add('view-hidden');

        document.getElementById('readerBookTitle').textContent = book.title;
        document.getElementById('fontSizeSlider').value = state.fontSize;
        document.getElementById('fontSizeLabel').textContent = state.fontSize + 'px';

        requestAnimationFrame(() => {
          readView.classList.remove('view-hidden');
          repaginateActiveBook(true);
          dbPutBook(book);
        });
      }, 180);
    }

    function closeReader() {
      state.activeBookId = null;
      const libView = document.getElementById('libraryView');
      const readView = document.getElementById('readerView');

      readView.classList.add('view-hidden');
      setTimeout(() => {
        readView.classList.add('hidden');
        libView.classList.remove('hidden');
        renderLibrary();
        requestAnimationFrame(() => libView.classList.remove('view-hidden'));
      }, 180);
    }

    function repaginateActiveBook(restoreFromOffset) {
      const book = state.books.find(b => b.id === state.activeBookId);
      if (!book) return;

      const targetOffset = restoreFromOffset
        ? (book.charOffset || 0)
        : (state.pages[state.currentPageIndex] ? state.pages[state.currentPageIndex].startOffset : 0);

      state.pages = paginateText(book.text, state.fontSize);
      book.lastPageCount = state.pages.length;

      let foundIndex = 0;
      for (let i = 0; i < state.pages.length; i++) {
        if (state.pages[i].startOffset <= targetOffset) {
          foundIndex = i;
        } else {
          break;
        }
      }
      state.currentPageIndex = foundIndex;

      if ((book.maxPagesRead || 0) < foundIndex + 1) {
        const diff = (foundIndex + 1) - (book.maxPagesRead || 0);
        book.maxPagesRead = foundIndex + 1;
        recordDailyPages(diff);
      }
      renderCurrentPage(false);
    }

    function renderCurrentPage(animate) {
      const book = state.books.find(b => b.id === state.activeBookId);
      if (!book || state.pages.length === 0) return;

      const page = state.pages[state.currentPageIndex] || state.pages[0];
      const textEl = document.getElementById('readerText');

      const applyText = () => {
        textEl.style.fontSize = state.fontSize + 'px';
        textEl.style.lineHeight = '1.55';
        textEl.textContent = page.text;
        textEl.classList.remove('page-turning');
      };

      if (animate) {
        textEl.classList.add('page-turning');
        setTimeout(applyText, 120);
      } else {
        applyText();
      }

      const total = state.pages.length;
      const currentNum = state.currentPageIndex + 1;

      document.getElementById('readProgressText').textContent = `Страница ${currentNum} из ${total}`;
      updateBookmarkIndicator();
    }

    function getCurrentPageBookmark(book) {
      if (!book || !Array.isArray(book.bookmarks) || state.pages.length === 0) return null;
      const curPage = state.pages[state.currentPageIndex];
      if (!curPage) return null;
      const start = curPage.startOffset;
      const nextPage = state.pages[state.currentPageIndex + 1];
      const end = nextPage ? nextPage.startOffset : Infinity;
      return book.bookmarks.find(bm => bm.charOffset >= start && bm.charOffset < end) || null;
    }

    function updateBookmarkIndicator() {
      const indicator = document.getElementById('pageBookmarkIndicator');
      if (!indicator) return;
      const book = state.books.find(b => b.id === state.activeBookId);
      const hasBookmark = Boolean(getCurrentPageBookmark(book));
      indicator.classList.toggle('is-hidden', !hasBookmark);
    }

    function toggleBookmarkOnCurrentPage() {
      const book = state.books.find(b => b.id === state.activeBookId);
      if (!book || state.pages.length === 0) return;

      if (!Array.isArray(book.bookmarks)) book.bookmarks = [];
      const existing = getCurrentPageBookmark(book);

      if (existing) {
        book.bookmarks = book.bookmarks.filter(bm => bm.id !== existing.id);
        dbPutBook(book);
        updateBookmarkIndicator();
        showToast('Закладка убрана');
      } else {
        const curPage = state.pages[state.currentPageIndex];
        const excerpt = (curPage.text || '').replace(/\s+/g, ' ').trim().slice(0, 60);
        book.bookmarks.push({
          id: 'bm-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
          charOffset: curPage.startOffset,
          pageNum: state.currentPageIndex + 1,
          excerpt,
          createdAt: Date.now()
        });
        book.bookmarks.sort((a, b) => a.charOffset - b.charOffset);
        dbPutBook(book);
        updateBookmarkIndicator();
        showToast('Закладка добавлена');
      }
    }

    function goToPage(delta) {
      const book = state.books.find(b => b.id === state.activeBookId);
      if (!book) return;

      const nextIndex = state.currentPageIndex + delta;
      if (nextIndex < 0 || nextIndex >= state.pages.length) return;

      state.currentPageIndex = nextIndex;
      book.charOffset = state.pages[nextIndex].startOffset;

      const reachedPage = nextIndex + 1;
      if (reachedPage > (book.maxPagesRead || 0)) {
        const newlyRead = reachedPage - (book.maxPagesRead || 0);
        book.maxPagesRead = reachedPage;
        recordDailyPages(newlyRead);
      }

      dbPutBook(book);
      renderCurrentPage(true);
    }

    function toggleControls() {
      state.controlsVisible = !state.controlsVisible;
      const topBar = document.getElementById('readerTopBar');
      const bottomBar = document.getElementById('readerBottomBar');

      if (state.controlsVisible) {
        topBar.classList.remove('hidden', 'bar-hidden-top');
        bottomBar.classList.remove('hidden', 'bar-hidden-bottom');
        requestAnimationFrame(() => repaginateActiveBook(true));
      } else {
        topBar.classList.add('bar-hidden-top');
        bottomBar.classList.add('bar-hidden-bottom');
        setTimeout(() => {
          if (!state.controlsVisible) {
            topBar.classList.add('hidden');
            bottomBar.classList.add('hidden');
            repaginateActiveBook(true);
          }
        }, 260);
      }
    }

    function setFontSize(newSize) {
      const clamped = Math.max(14, Math.min(30, newSize));
      if (clamped === state.fontSize) return;
      state.fontSize = clamped;
      document.getElementById('fontSizeSlider').value = clamped;
      document.getElementById('fontSizeLabel').textContent = clamped + 'px';
      saveSettings();
      repaginateActiveBook(false);
    }

    // ---------- Modals & Toast ----------
    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById('toast');
      el.textContent = msg;
      el.classList.remove('hidden', 'opacity-0', 'translate-y-2');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        el.classList.add('opacity-0', 'translate-y-2');
        setTimeout(() => el.classList.add('hidden'), 280);
      }, 2600);
    }

    function openRenameModal(bookId) {
      const book = state.books.find(b => b.id === bookId);
      if (!book) return;
      state.editingBookId = bookId;
      const input = document.getElementById('renameInput');
      input.value = book.title;
      document.getElementById('renameModal').classList.remove('hidden');
      setTimeout(() => input.focus(), 60);
    }

    function closeRenameModal() {
      state.editingBookId = null;
      document.getElementById('renameModal').classList.add('hidden');
    }

    function saveRenamedBook() {
      const book = state.books.find(b => b.id === state.editingBookId);
      const newTitle = document.getElementById('renameInput').value.trim();
      if (book && newTitle) {
        book.title = newTitle;
        dbPutBook(book);
        if (state.activeBookId === book.id) {
          document.getElementById('readerBookTitle').textContent = newTitle;
        }
        renderLibrary();
        showToast('Название обновлено');
      }
      closeRenameModal();
    }

    function openDeleteModal(bookId) {
      const book = state.books.find(b => b.id === bookId);
      if (!book) return;
      state.deletingBookId = bookId;
      document.getElementById('deleteModalText').textContent =
        `Книга «${book.title}» будет удалена с устройства.`;
      document.getElementById('deleteModal').classList.remove('hidden');
    }

    function closeDeleteModal() {
      state.deletingBookId = null;
      document.getElementById('deleteModal').classList.add('hidden');
    }

    function confirmDeleteBook() {
      const id = state.deletingBookId;
      if (id) {
        state.books = state.books.filter(b => b.id !== id);
        dbDeleteBook(id);
        renderLibrary();
        showToast('Книга удалена');
      }
      closeDeleteModal();
    }

    // ---------- Event Listeners ----------
    function bindEvents() {
      document.getElementById('welcomeContinueBtn').addEventListener('click', () => {
        const val = document.getElementById('welcomeNameInput').value;
        if (val.trim()) saveUserNameForIp(val);
      });
      document.getElementById('welcomeNameInput').addEventListener('keydown', (e) => {
        if (e.key === 'Enter') {
          const val = e.target.value;
          if (val.trim()) saveUserNameForIp(val);
        }
      });

      document.getElementById('openStatsBtn').addEventListener('click', openStatsModal);
      document.getElementById('statsCloseBtn').addEventListener('click', closeStatsModal);
      document.getElementById('infoCloseBtn').addEventListener('click', closeInfoModal);

      document.getElementById('libraryThemeBtn').addEventListener('click', () => {
        state.theme = state.theme === 'white' ? 'black' : 'white';
        applyTheme();
        saveSettings();
      });

      document.getElementById('readerThemeBtn').addEventListener('click', () => {
        state.theme = state.theme === 'white' ? 'black' : 'white';
        applyTheme();
        saveSettings();
      });

      document.getElementById('addBookBtn').addEventListener('click', () => {
        document.getElementById('fileInput').click();
      });

      document.getElementById('fileInput').addEventListener('change', async (e) => {
        const file = e.target.files && e.target.files[0];
        e.target.value = '';
        if (!file) return;

        const progressEl = document.getElementById('importProgress');
        const progressText = document.getElementById('importProgressText');
        progressText.textContent = `Загрузка «${file.name}»...`;
        progressEl.classList.remove('hidden');

        try {
          const newBook = await parseBookFile(file);
          state.books.push(newBook);
          await dbPutBook(newBook);
          renderLibrary();
          showToast(`Добавлена книга «${newBook.title}»`);
        } catch (err) {
          showToast(err.message || 'Не удалось открыть файл');
        } finally {
          progressEl.classList.add('hidden');
        }
      });

      document.getElementById('backToLibraryBtn').addEventListener('click', closeReader);
      document.getElementById('readerTitleBtn').addEventListener('click', () => {
        if (state.activeBookId) openRenameModal(state.activeBookId);
      });

      let suppressNextTap = false;
      document.getElementById('tapPrev').addEventListener('click', () => {
        if (suppressNextTap) return;
        goToPage(-1);
      });
      document.getElementById('tapNext').addEventListener('click', () => {
        if (suppressNextTap) return;
        goToPage(1);
      });
      document.getElementById('tapCenter').addEventListener('click', () => {
        if (suppressNextTap) return;
        toggleControls();
      });

      document.getElementById('fontSizeSlider').addEventListener('input', (e) => {
        setFontSize(parseInt(e.target.value, 10));
      });

      let touchStartX = 0;
      let touchStartY = 0;
      let isMouseDragging = false;
      const viewport = document.getElementById('readerViewport');
      const pageBox = document.getElementById('pageContentBox');

      const handleSwipeStart = (x, y) => {
        touchStartX = x;
        touchStartY = y;
      };

      const handleSwipeMove = (x, y) => {
        const dx = x - touchStartX;
        const dy = y - touchStartY;
        if (dy < -8 && Math.abs(dy) > Math.abs(dx) * 1.2) {
          const lift = Math.max(dy * 0.25, -22);
          pageBox.style.transition = 'none';
          pageBox.style.transform = `translateY(${lift}px)`;
        }
      };

      const handleSwipeEnd = (x, y) => {
        pageBox.style.transition = '';
        pageBox.style.transform = '';
        const dx = x - touchStartX;
        const dy = y - touchStartY;

        if (Math.abs(dx) > 45 && Math.abs(dx) > Math.abs(dy) * 1.3) {
          suppressNextTap = true;
          setTimeout(() => { suppressNextTap = false; }, 80);
          goToPage(dx < 0 ? 1 : -1);
        } else if (dy < -32 && Math.abs(dy) > Math.abs(dx) * 1.25) {
          suppressNextTap = true;
          setTimeout(() => { suppressNextTap = false; }, 80);
          toggleBookmarkOnCurrentPage();
        }
      };

      viewport.addEventListener('touchstart', (e) => {
        if (e.changedTouches.length === 1) {
          handleSwipeStart(e.changedTouches[0].clientX, e.changedTouches[0].clientY);
        }
      }, { passive: true });

      viewport.addEventListener('touchmove', (e) => {
        if (e.changedTouches.length === 1) {
          handleSwipeMove(e.changedTouches[0].clientX, e.changedTouches[0].clientY);
        }
      }, { passive: true });

      viewport.addEventListener('touchend', (e) => {
        if (e.changedTouches.length === 1) {
          handleSwipeEnd(e.changedTouches[0].clientX, e.changedTouches[0].clientY);
        }
      }, { passive: true });

      viewport.addEventListener('mousedown', (e) => {
        isMouseDragging = true;
        handleSwipeStart(e.clientX, e.clientY);
      });

      window.addEventListener('mousemove', (e) => {
        if (!isMouseDragging) return;
        handleSwipeMove(e.clientX, e.clientY);
      });

      window.addEventListener('mouseup', (e) => {
        if (!isMouseDragging) return;
        isMouseDragging = false;
        handleSwipeEnd(e.clientX, e.clientY);
      });

      document.addEventListener('keydown', (e) => {
        if (!state.activeBookId) return;
        if (e.key === 'ArrowLeft') goToPage(-1);
        if (e.key === 'ArrowRight') goToPage(1);
      });

      window.addEventListener('resize', () => {
        if (state.activeBookId) repaginateActiveBook(true);
      });

      document.getElementById('renameCancelBtn').addEventListener('click', closeRenameModal);
      document.getElementById('renameSaveBtn').addEventListener('click', saveRenamedBook);
      document.getElementById('renameInput').addEventListener('keydown', (e) => {
        if (e.key === 'Enter') saveRenamedBook();
      });

      document.getElementById('deleteCancelBtn').addEventListener('click', closeDeleteModal);
      document.getElementById('deleteConfirmBtn').addEventListener('click', confirmDeleteBook);
    }

    // ---------- Initialization ----------
    async function init() {
      loadSettings();
      applyTheme();
      bindEvents();

      resolveUserIpAndName();
      loadMotivationalQuote();

      await openDatabase();
      const storedBooks = await dbGetAllBooks();
      if (storedBooks.length > 0) {
        state.books = storedBooks;
      } else {
        const sample = createSampleBook();
        state.books = [sample];
        await dbPutBook(sample);
      }

      renderLibrary();
    }

    window.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
