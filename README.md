<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Lector IA de Audiolibros</title>

  <!-- Librerías externas para lectura de PDF y EPUB sin conexión -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/epubjs/dist/epub.min.js"></script>

  <style>
    /* Estilos base y variables de color */
    :root {
      --bg-color: #7a8d9b;        /* Celeste grisáceo */
      --card-bg: rgba(255, 255, 255, 0.15);
      --btn-bg: #ffffff;           /* Botones blancos */
      --btn-text: #2c3e50;
      --text-color: #ffffff;
      --progress-bg: #ffffff;     /* Barras blancas */
      --accent: #eef4f8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
    }

    body {
      background-color: var(--bg-color);
      color: var(--text-color);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Navegación Superior */
    header {
      background: rgba(0, 0, 0, 0.15);
      padding: 1rem;
      backdrop-filter: blur(10px);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .nav-container {
      max-width: 1000px;
      margin: 0 auto;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .logo {
      font-size: 1.4rem;
      font-weight: bold;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .tabs {
      display: flex;
      gap: 10px;
    }

    .tab-btn {
      background: transparent;
      border: 2px solid #ffffff;
      color: #ffffff;
      padding: 8px 16px;
      border-radius: 20px;
      cursor: pointer;
      font-weight: 600;
      transition: all 0.2s ease;
    }

    .tab-btn.active, .tab-btn:hover {
      background: var(--btn-bg);
      color: var(--btn-text);
    }

    /* Contenedor Principal Responsive */
    main {
      flex: 1;
      max-width: 1000px;
      width: 100%;
      margin: 0 auto;
      padding: 20px;
    }

    .tab-content {
      display: none;
    }

    .tab-content.active {
      display: block;
    }

    /* Secciones y Tarjetas */
    .card {
      background: var(--card-bg);
      border-radius: 16px;
      padding: 24px;
      margin-bottom: 20px;
      box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.1);
      backdrop-filter: blur(8px);
    }

    h2 {
      margin-bottom: 15px;
      font-size: 1.3rem;
    }

    /* Zona de Carga de Archivos */
    .upload-zone {
      border: 2px dashed #ffffff;
      border-radius: 12px;
      padding: 40px 20px;
      text-align: center;
      cursor: pointer;
      background: rgba(255, 255, 255, 0.05);
      transition: background 0.3s;
    }

    .upload-zone:hover {
      background: rgba(255, 255, 255, 0.1);
    }

    input[type="file"] {
      display: none;
    }

    /* Controles de Configuración de Voz */
    .controls-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 15px;
      margin-top: 15px;
    }

    .control-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    label {
      font-size: 0.9rem;
      font-weight: 600;
    }

    select, input[type="range"] {
      padding: 8px 12px;
      border-radius: 8px;
      border: none;
      outline: none;
      background: rgba(255, 255, 255, 0.9);
      color: #333;
    }

    /* Botones Blancos */
    .btn-white {
      background: var(--btn-bg);
      color: var(--btn-text);
      border: none;
      padding: 12px 24px;
      border-radius: 10px;
      font-weight: bold;
      cursor: pointer;
      transition: transform 0.1s, background 0.2s;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }

    .btn-white:active {
      transform: scale(0.98);
    }

    /* Reproductor Integrado */
    .player {
      position: sticky;
      bottom: 20px;
      background: rgba(40, 55, 65, 0.95);
      border-radius: 16px;
      padding: 16px 24px;
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
      display: flex;
      flex-direction: column;
      gap: 12px;
      backdrop-filter: blur(10px);
    }

    .player-info {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .player-controls {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 15px;
    }

    .progress-bar-container {
      width: 100%;
      height: 8px;
      background: rgba(255, 255, 255, 0.3);
      border-radius: 4px;
      cursor: pointer;
      position: relative;
      overflow: hidden;
    }

    .progress-bar {
      height: 100%;
      background: var(--progress-bg);
      width: 0%;
      border-radius: 4px;
      transition: width 0.1s linear;
    }

    /* Lista de Audiolibros */
    .book-list {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 15px;
    }

    .book-card {
      background: rgba(255, 255, 255, 0.2);
      border-radius: 12px;
      padding: 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 10px;
    }

    .book-card h3 {
      font-size: 1.1rem;
      word-break: break-word;
    }

    .book-meta {
      font-size: 0.85rem;
      opacity: 0.8;
    }

    /* Modificadores Mobile */
    @media (max-width: 600px) {
      .nav-container {
        flex-direction: column;
        align-items: stretch;
      }
      .tabs {
        justify-content: space-between;
      }
      .tab-btn {
        flex: 1;
        text-align: center;
      }
      .player {
        bottom: 10px;
        padding: 12px;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="nav-container">
      <div class="logo">🎧 Audiolibros IA</div>
      <div class="tabs">
        <button class="tab-btn active" onclick="switchTab('library')">Mis Libros</button>
        <button class="tab-btn" onclick="switchTab('import')">Importar / Convertir</button>
      </div>
    </div>
  </header>

  <main>
    <!-- TAB 1: Biblioteca / Continuar -->
    <section id="tab-library" class="tab-content active">
      <div class="card">
        <h2>Audiolibros en Curso y Guardados</h2>
        <div id="empty-state" style="text-align: center; padding: 30px; opacity: 0.8;">
          No tienes audiolibros guardados. Importa un archivo PDF o EPUB para empezar.
        </div>
        <div id="book-list" class="book-list"></div>
      </div>
    </section>

    <!-- TAB 2: Importar y Configurar Voz -->
    <section id="tab-import" class="tab-content">
      <div class="card">
        <h2>Cargar nuevo Libro (PDF o EPUB)</h2>
        <div class="upload-zone" onclick="document.getElementById('file-input').click()">
          📄 Haz clic o arrastra un archivo PDF / EPUB aquí
          <input type="file" id="file-input" accept=".pdf,.epub" onchange="handleFileSelect(event)">
        </div>
        <div id="file-status" style="margin-top: 10px; font-weight: 500;"></div>
      </div>

      <div class="card">
        <h2>Ajustes de Voz e Inteligencia Artificial</h2>
        <div class="controls-grid">
          <div class="control-group">
            <label for="voice-select">Selección de Voz:</label>
            <select id="voice-select">
              <option value="">Cargando voces...</option>
            </select>
          </div>
          <div class="control-group">
            <label for="pitch-range">Expresividad / Tono:</label>
            <input type="range" id="pitch-range" min="0.8" max="1.2" step="0.05" value="1">
          </div>
          <div class="control-group">
            <label for="rate-range">Velocidad de Lectura:</label>
            <input type="range" id="rate-range" min="0.7" max="1.5" step="0.05" value="1">
          </div>
        </div>
        <div style="margin-top: 20px;">
          <button class="btn-white" onclick="processAndSaveBook()">⚡ Convertir y Guardar Audiolibro</button>
        </div>
      </div>
    </section>
  </main>

  <!-- Reproductor Flotante Continuo -->
  <div id="player" class="player" style="display: none;">
    <div class="player-info">
      <div>
        <strong id="player-title">Título del Libro</strong>
        <div id="player-status" style="font-size: 0.8rem; opacity: 0.8;">Listo para reproducir</div>
      </div>
      <button class="btn-white" style="padding: 6px 12px; font-size: 0.8rem;" onclick="closePlayer()">✕</button>
    </div>

    <div class="progress-bar-container" onclick="seekAudio(event)">
      <div id="progress-bar" class="progress-bar"></div>
    </div>

    <div class="player-controls">
      <button class="btn-white" onclick="rewindChunk()">⏮️ 10s</button>
      <button id="play-btn" class="btn-white" onclick="togglePlayPause()">▶️ Reproducir</button>
      <button class="btn-white" onclick="forwardChunk()">⏭️ 10s</button>
    </div>
  </div>

  <script>
    // Inicialización de PDF.js worker
    pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/2.16.105/pdf.worker.min.js';

    // Estado global de la aplicación
    let booksDB = JSON.parse(localStorage.getItem('audiobooks_db')) || [];
    let currentBook = null;
    let currentTextChunks = [];
    let currentChunkIndex = 0;
    let isPlaying = false;
    let synth = window.speechSynthesis;
    let currentUtterance = null;
    let extractedText = "";
    let extractedTitle = "";

    // Cargar voces disponibles en la Speech API
    function loadVoices() {
      const voiceSelect = document.getElementById('voice-select');
      const voices = synth.getVoices();
      voiceSelect.innerHTML = '';

      // Filtrar y ordenar voces prioritarias en español
      const esVoices = voices.filter(v => v.lang.startsWith('es'));
      const displayVoices = esVoices.length > 0 ? esVoices : voices;

      displayVoices.forEach((voice) => {
        const option = document.createElement('option');
        option.textContent = `${voice.name} (${voice.lang}) ${voice.default ? '— Predeterminada' : ''}`;
        option.setAttribute('data-name', voice.name);
        option.setAttribute('data-lang', voice.lang);
        voiceSelect.appendChild(option);
      });
    }

    if (speechSynthesis.onvoiceschanged !== undefined) {
      speechSynthesis.onvoiceschanged = loadVoices;
    }

    // Cambio de Pestañas
    function switchTab(tabId) {
      document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
      document.querySelectorAll('.tab-content').forEach(content => content.classList.remove('active'));
      
      if(tabId === 'library') {
        document.querySelectorAll('.tab-btn')[0].classList.add('active');
        document.getElementById('tab-library').classList.add('active');
        renderLibrary();
      } else {
        document.querySelectorAll('.tab-btn')[1].classList.add('active');
        document.getElementById('tab-import').classList.add('active');
      }
    }

    // Procesamiento de Archivos PDF / EPUB
    async function handleFileSelect(event) {
      const file = event.target.files[0];
      if (!file) return;

      const statusEl = document.getElementById('file-status');
      statusEl.textContent = `Procesando "${file.name}"...`;
      extractedTitle = file.name.replace(/\.[^/.]+$/, "");

      if (file.type === "application/pdf" || file.name.endsWith('.pdf')) {
        extractedText = await extractTextFromPDF(file);
      } else if (file.name.endsWith('.epub')) {
        extractedText = await extractTextFromEPUB(file);
      } else {
        statusEl.textContent = "Formato no soportado. Por favor sube un archivo PDF o EPUB.";
        return;
      }

      statusEl.textContent = `✅ Libro cargado con éxito (${extractedText.length} caracteres extraídos).`;
    }

    // Extracción de Texto de PDF
    async function extractTextFromPDF(file) {
      const arrayBuffer = await file.arrayBuffer();
      const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;
      let fullText = "";

      for (let i = 1; i <= pdf.numPages; i++) {
        const page = await pdf.getPage(i);
        const textContent = await page.getTextContent();
        const pageText = textContent.items.map(item => item.str).join(' ');
        fullText += pageText + " ";
      }
      return fullText;
    }

    // Extracción de Texto de EPUB
    async function extractTextFromEPUB(file) {
      const arrayBuffer = await file.arrayBuffer();
      const book = ePub(arrayBuffer);
      await book.ready;
      
      let fullText = "";
      const Spine = book.spine;
      
      for (const item of Spine.items) {
        const doc = await item.load(book.load.bind(book));
        fullText += doc.textContent + " ";
      }
      return fullText;
    }

    // Guardar Libro Instantáneamente en LocalStorage
    function processAndSaveBook() {
      if (!extractedText) {
        alert("Primero debes seleccionar un archivo PDF o EPUB.");
        return;
      }

      const voiceSelect = document.getElementById('voice-select');
      const selectedOption = voiceSelect.selectedOptions[0];

      const newBook = {
        id: 'book_' + Date.now(),
        title: extractedTitle,
        text: extractedText,
        progressIndex: 0,
        voiceName: selectedOption ? selectedOption.getAttribute('data-name') : '',
        pitch: document.getElementById('pitch-range').value,
        rate: document.getElementById('rate-range').value,
        dateAdded: new Date().toLocaleDateString()
      };

      booksDB.unshift(newBook);
      saveDB();
      
      // Limpiar y redirigir
      extractedText = "";
      document.getElementById('file-status').textContent = "";
      switchTab('library');
      playBook(newBook.id);
    }

    function saveDB() {
      localStorage.setItem('audiobooks_db', JSON.stringify(booksDB));
    }

    // Renderizado de Biblioteca
    function renderLibrary() {
      const container = document.getElementById('book-list');
      const emptyState = document.getElementById('empty-state');
      container.innerHTML = '';

      if (booksDB.length === 0) {
        emptyState.style.display = 'block';
        return;
      }
      emptyState.style.display = 'none';

      booksDB.forEach(book => {
        const chunks = splitTextIntoChunks(book.text);
        const progressPercent = Math.round((book.progressIndex / chunks.length) * 100) || 0;

        const card = document.createElement('div');
        card.className = 'book-card';
        card.innerHTML = `
          <div>
            <h3>${book.title}</h3>
            <div class="book-meta">Agregado: ${book.dateAdded}</div>
            <div class="book-meta">Progreso: ${progressPercent}%</div>
          </div>
          <div style="display:flex; gap: 8px;">
            <button class="btn-white" style="flex:1" onclick="playBook('${book.id}')">
              ${book.progressIndex > 0 ? '▶️ Continuar' : '▶️ Escuchar'}
            </button>
            <button class="btn-white" style="background:#ff5f5f; color:white;" onclick="deleteBook('${book.id}')">🗑️</button>
          </div>
        `;
        container.appendChild(card);
      });
    }

    // Dividir texto en oraciones/bloques para síntesis fluida
    function splitTextIntoChunks(text) {
      return text.match(/[^.!?]+[.!?]+/g) || [text];
    }

    // Reproducción de Audiolibro
    function playBook(bookId) {
      currentBook = booksDB.find(b => b.id === bookId);
      if (!currentBook) return;

      currentTextChunks = splitTextIntoChunks(currentBook.text);
      currentChunkIndex = currentBook.progressIndex || 0;

      document.getElementById('player').style.display = 'flex';
      document.getElementById('player-title').textContent = currentBook.title;

      speakChunk();
    }

    function speakChunk() {
      synth.cancel();

      if (currentChunkIndex >= currentTextChunks.length) {
        document.getElementById('player-status').textContent = "Audiolibro finalizado";
        isPlaying = false;
        updatePlayButton();
        return;
      }

      const text = currentTextChunks[currentChunkIndex];
      currentUtterance = new SpeechSynthesisUtterance(text);

      // Aplicar configuraciones de voz
      const voices = synth.getVoices();
      if (currentBook.voiceName) {
        const voice = voices.find(v => v.name === currentBook.voiceName);
        if (voice) currentUtterance.voice = voice;
      }

      currentUtterance.pitch = parseFloat(currentBook.pitch || 1);
      currentUtterance.rate = parseFloat(currentBook.rate || 1);

      currentUtterance.onstart = () => {
        isPlaying = true;
        updatePlayButton();
        updateProgressUI();
        document.getElementById('player-status').textContent = `Leyendo bloque ${currentChunkIndex + 1} de ${currentTextChunks.length}`;
      };

      currentUtterance.onend = () => {
        // Guardar progreso instantáneamente al terminar cada fragmento
        currentChunkIndex++;
        currentBook.progressIndex = currentChunkIndex;
        saveDB();

        if (isPlaying) {
          speakChunk();
        }
      };

      currentUtterance.onerror = (e) => {
        console.error("Error en lectura:", e);
      };

      synth.speak(currentUtterance);
    }

    function togglePlayPause() {
      if (isPlaying) {
        synth.pause();
        isPlaying = false;
      } else {
        if (synth.paused) {
          synth.resume();
          isPlaying = true;
        } else {
          speakChunk();
        }
      }
      updatePlayButton();
    }

    function updatePlayButton() {
      const btn = document.getElementById('play-btn');
      btn.textContent = isPlaying ? '⏸️ Pausar' : '▶️ Reproducir';
    }

    function updateProgressUI() {
      const progress = (currentChunkIndex / currentTextChunks.length) * 100;
      document.getElementById('progress-bar').style.width = `${progress}%`;
    }

    function rewindChunk() {
      currentChunkIndex = Math.max(0, currentChunkIndex - 2);
      currentBook.progressIndex = currentChunkIndex;
      saveDB();
      speakChunk();
    }

    function forwardChunk() {
      currentChunkIndex = Math.min(currentTextChunks.length - 1, currentChunkIndex + 2);
      currentBook.progressIndex = currentChunkIndex;
      saveDB();
      speakChunk();
    }

    function seekAudio(event) {
      const container = event.currentTarget;
      const rect = container.getBoundingClientRect();
      const clickX = event.clientX - rect.left;
      const percentage = clickX / rect.width;

      currentChunkIndex = Math.floor(percentage * currentTextChunks.length);
      currentBook.progressIndex = currentChunkIndex;
      saveDB();
      speakChunk();
    }

    function closePlayer() {
      synth.cancel();
      isPlaying = false;
      document.getElementById('player').style.display = 'none';
      renderLibrary();
    }

    function deleteBook(bookId) {
      if (confirm("¿Seguro que deseas eliminar este audiolibro?")) {
        booksDB = booksDB.filter(b => b.id !== bookId);
        saveDB();
        renderLibrary();
        if (currentBook && currentBook.id === bookId) {
          closePlayer();
        }
      }
    }

    // Inicialización al cargar la pantalla
    loadVoices();
    renderLibrary();
  </script>
</body>
</html>
