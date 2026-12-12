# kutuphanem.html<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Kütüphanem - PDF Başlık Arama</title>
    <!-- PDF.js CDN -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
    <style>
        :root {
            --bg-dark: #0f172a;
            --bg-panel: #1e293b;
            --bg-card: #334155;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent-blue: #38bdf8;
            --highlight-green: #22c55e;
            --highlight-text: #052e16;
            --border-color: #475569;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            height: 100vh;
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        /* Üst Bar */
        header {
            background-color: var(--bg-panel);
            border-bottom: 1px solid var(--border-color);
            padding: 12px 16px;
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            align-items: center;
            justify-content: space-between;
            z-index: 10;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 700;
            font-size: 1.15rem;
            color: var(--accent-blue);
        }

        .controls {
            display: flex;
            flex: 1;
            max-width: 750px;
            gap: 10px;
            align-items: center;
        }

        .file-btn {
            background-color: #2563eb;
            color: white;
            padding: 10px 16px;
            border-radius: 8px;
            font-weight: 600;
            font-size: 0.9rem;
            cursor: pointer;
            white-space: nowrap;
            border: none;
            transition: background 0.2s;
        }

        .file-btn:hover {
            background-color: #1d4ed8;
        }

        input[type="file"] {
            display: none;
        }

        .search-box {
            flex: 1;
            position: relative;
        }

        .search-box input {
            width: 100%;
            padding: 10px 14px;
            border-radius: 8px;
            border: 1px solid var(--border-color);
            background-color: var(--bg-dark);
            color: var(--text-main);
            font-size: 1rem;
            outline: none;
        }

        .search-box input:focus {
            border-color: var(--accent-blue);
        }

        /* İlerleme Çubuğu */
        #progress-container {
            display: none;
            background-color: var(--bg-panel);
            padding: 8px 16px;
            border-bottom: 1px solid var(--border-color);
            font-size: 0.85rem;
            color: var(--accent-blue);
        }

        .progress-bar-bg {
            width: 100%;
            height: 6px;
            background-color: var(--bg-dark);
            border-radius: 3px;
            margin-top: 6px;
            overflow: hidden;
        }

        #progress-fill {
            height: 100%;
            width: 0%;
            background-color: var(--highlight-green);
            transition: width 0.2s;
        }

        /* Ana Yerleşim */
        main {
            display: flex;
            flex: 1;
            overflow: hidden;
        }

        /* Sol Panel: Sonuçlar ve Kitap Listesi */
        .sidebar {
            width: 380px;
            min-width: 300px;
            background-color: var(--bg-panel);
            border-right: 1px solid var(--border-color);
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        .stats-bar {
            padding: 10px 14px;
            background-color: rgba(15, 23, 42, 0.5);
            border-bottom: 1px solid var(--border-color);
            font-size: 0.85rem;
            color: var(--text-muted);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .filter-select {
            background-color: var(--bg-dark);
            color: var(--text-main);
            border: 1px solid var(--border-color);
            border-radius: 6px;
            padding: 4px 8px;
            font-size: 0.8rem;
            max-width: 160px;
        }

        .results-list {
            flex: 1;
            overflow-y: auto;
            padding: 10px;
            display: flex;
            flex-direction: column;
            gap: 8px;
        }

        .result-card {
            background-color: var(--bg-card);
            border: 1px solid transparent;
            border-radius: 8px;
            padding: 12px;
            cursor: pointer;
            transition: all 0.15s;
        }

        .result-card:hover, .result-card.active {
            border-color: var(--accent-blue);
            background-color: #3e4c63;
        }

        .result-title {
            font-size: 0.95rem;
            font-weight: 600;
            line-height: 1.4;
            margin-bottom: 6px;
            color: #ffffff;
        }

        .result-meta {
            display: flex;
            justify-content: space-between;
            font-size: 0.78rem;
            color: var(--text-muted);
        }

        .badge-page {
            background-color: var(--bg-dark);
            color: var(--accent-blue);
            padding: 2px 8px;
            border-radius: 4px;
            font-weight: 600;
        }

        /* Yeşil Vurgu */
        mark.hl-green {
            background-color: var(--highlight-green);
            color: var(--highlight-text);
            padding: 1px 4px;
            border-radius: 4px;
            font-weight: 700;
        }

        /* Sağ Panel: PDF Okuyucu */
        .viewer-area {
            flex: 1;
            display: flex;
            flex-direction: column;
            background-color: #0b1120;
            overflow: hidden;
        }

        .viewer-toolbar {
            background-color: var(--bg-panel);
            padding: 8px 16px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            font-size: 0.9rem;
        }

        .nav-btns {
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .btn-sm {
            background-color: var(--bg-card);
            color: var(--text-main);
            border: 1px solid var(--border-color);
            padding: 6px 12px;
            border-radius: 6px;
            cursor: pointer;
            font-weight: 600;
        }

        .btn-sm:disabled {
            opacity: 0.4;
            cursor: not-allowed;
        }

        .canvas-wrapper {
            flex: 1;
            overflow: auto;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            padding: 20px;
        }

        canvas {
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.6);
            max-width: 100%;
            height: auto;
            background: white;
        }

        .empty-state {
            text-align: center;
            color: var(--text-muted);
            padding: 40px 20px;
            margin: auto;
            max-width: 420px;
            line-height: 1.6;
        }

        @media (max-width: 768px) {
            main {
                flex-direction: column;
            }
            .sidebar {
                width: 100%;
                height: 45%;
                border-right: none;
                border-bottom: 1px solid var(--border-color);
            }
            .viewer-area {
                height: 55%;
            }
        }
    </style>
</head>
<body>

<header>
    <div class="brand">📚 Kütüphanem <span style="font-size:0.75rem; font-weight:400; color:var(--text-muted);">(Başlık Tarayıcı)</span></div>
    <div class="controls">
        <label class="file-btn" for="pdf-upload">+ PDF Kitap Seç (Çoklu)</label>
        <input type="file" id="pdf-upload" accept="application/pdf" multiple>
        <div class="search-box">
            <input type="text" id="search-input" placeholder="Sadece kitap başlıklarında ara..." disabled>
        </div>
    </div>
</header>

<div id="progress-container">
    <div id="progress-text">Kitaplar taranıyor...</div>
    <div class="progress-bar-bg">
        <div id="progress-fill"></div>
    </div>
</div>

<main>
    <!-- Sol Panel -->
    <aside class="sidebar">
        <div class="stats-bar">
            <span id="result-count">0 başlık listeleniyor</span>
            <select id="book-filter" class="filter-select">
                <option value="ALL">Tüm Kitaplar (0)</option>
            </select>
        </div>
        <div class="results-list" id="results-list">
            <div class="empty-state">
                <strong>Henüz PDF yüklenmedi.</strong><br><br>
                Yukarıdaki <b>"+ PDF Kitap Seç"</b> butonuna dokunarak iPad Dosyalar uygulamasından 10-15 sohbet kitabınızı tek seferde seçebilirsiniz.<br><br>
                Sistem yalnızca <b>BÜYÜK HARFLİ</b> bölüm ve sohbet başlıklarını tarayıp indeksleyecektir.
            </div>
        </div>
    </aside>

    <!-- Sağ Panel -->
    <section class="viewer-area">
        <div class="viewer-toolbar">
            <div id="current-doc-title" style="font-weight:600; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; max-width:50%;">
                Kitap seçilmedi
            </div>
            <div class="nav-btns">
                <button class="btn-sm" id="prev-page" disabled>◀ Önceki</button>
                <span id="page-indicator">Sayfa: - / -</span>
                <button class="btn-sm" id="next-page" disabled>Sonraki ▶</button>
                <button class="btn-sm" id="zoom-out" title="Küçült">-</button>
                <button class="btn-sm" id="zoom-in" title="Büyüt">+</button>
            </div>
        </div>
        <div class="canvas-wrapper" id="canvas-wrapper">
            <div class="empty-state" id="viewer-placeholder">
                Sol listeden bir başlığa tıkladığınızda ilgili kitabın o sayfası burada açılır.
            </div>
            <canvas id="pdf-render" style="display:none;"></canvas>
        </div>
    </section>
</main>

<script>
    // PDF.js Worker ayarı
    pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

    const loadedBooks = []; // { id, name, pdfDoc }
    let indexedHeadings = []; // { bookId, bookName, pageNum, title, normalizedTitle }
    
    let activePdf = null;
    let currentPage = 1;
    let currentScale = 1.3;
    let renderTask = null;

    const uploadInput = document.getElementById('pdf-upload');
    const searchInput = document.getElementById('search-input');
    const bookFilter = document.getElementById('book-filter');
    const resultsList = document.getElementById('results-list');
    const resultCount = document.getElementById('result-count');
    const progressContainer = document.getElementById('progress-container');
    const progressText = document.getElementById('progress-text');
    const progressFill = document.getElementById('progress-fill');

    const canvas = document.getElementById('pdf-render');
    const ctx = canvas.getContext('2d');
    const viewerPlaceholder = document.getElementById('viewer-placeholder');
    const currentDocTitle = document.getElementById('current-doc-title');
    const pageIndicator = document.getElementById('page-indicator');
    const prevBtn = document.getElementById('prev-page');
    const nextBtn = document.getElementById('next-page');

    // Türkçe ve şapkalı karakterleri normalize etme (Arama kolaylığı için)
    function normalizeTr(str) {
        return str
            .replace(/İ/g, 'i')
            .replace(/I/g, 'ı')
            .toLowerCase()
            .replace(/[âä]/g, 'a')
            .replace(/[îï]/g, 'i')
            .replace(/[ûü]/g, 'u')
            .replace(/[ôö]/g, 'o')
            .replace(/['’‘`´]/g, '')
            .trim();
    }

    // Bir satırın "Başlık" olup olmadığını kontrol eden kural
    function isHeadingLine(line) {
        const cleaned = line.trim();
        // Çok kısa (sayfa numarası vb.) veya aşırı uzun (paragraf) satırları ele
        if (cleaned.length < 4 || cleaned.length > 130) return false;

        // İçinde en az 3 harf bulunmalı
        const lettersOnly = cleaned.replace(/[^a-zA-ZçğıöşüÇĞİÖŞÜâîûÂÎÛ]/g, '');
        if (lettersOnly.length < 3) return false;

        // Sadece rakam veya noktalama ise ele
        if (/^[0-9\s\.\-\(\)\[\]\/]+$/.test(cleaned)) return false;

        // Kural: Harflerin tamamı BÜYÜK HARF olmalı (Sohbet kitaplarındaki klasik başlık yapısı)
        const upperVersion = lettersOnly.toLocaleUpperCase('tr-TR');
        if (lettersOnly === upperVersion) {
            return true;
        }

        return false;
    }

    // PDF Yükleme ve Sadece Başlıkları İndeksleme
    uploadInput.addEventListener('change', async (e) => {
        const files = Array.from(e.target.files);
        if (!files.length) return;

        progressContainer.style.display = 'block';
        searchInput.disabled = true;

        for (let fIdx = 0; fIdx < files.length; fIdx++) {
            const file = files[fIdx];
            const bookId = 'book_' + Date.now() + '_' + fIdx;
            const bookName = file.name.replace(/\.pdf$/i, '');

            progressText.textContent = `(${fIdx + 1}/${files.length}) "${bookName}" başlıkları çıkarılıyor...`;
            progressFill.style.width = '5%';

            const arrayBuffer = await file.arrayBuffer();
            const pdfDoc = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;

            loadedBooks.push({ id: bookId, name: bookName, pdfDoc });
            
            // Filtre dropdown'ına ekle
            const opt = document.createElement('option');
            opt.value = bookId;
            opt.textContent = bookName;
            bookFilter.appendChild(opt);

            const totalPages = pdfDoc.numPages;

            for (let p = 1; p <= totalPages; p++) {
                if (p % 15 === 0 || p === totalPages) {
                    const pct = Math.round((p / totalPages) * 100);
                    progressFill.style.width = pct + '%';
                    progressText.textContent = `(${fIdx + 1}/${files.length}) "${bookName}" - Sayfa ${p} / ${totalPages}`;
                }

                const page = await pdfDoc.getPage(p);
                const textContent = await page.getTextContent();

                // Y koordinatına göre satırları grupla
                const linesMap = {};
                for (const item of textContent.items) {
                    const y = Math.round(item.transform[5]);
                    // 3 piksel toleransla aynı satırdaki kelimeleri birleştir
                    const existingY = Object.keys(linesMap).find(key => Math.abs(key - y) <= 3);
                    const targetY = existingY !== undefined ? existingY : y;
                    if (!linesMap[targetY]) linesMap[targetY] = [];
                    linesMap[targetY].push({ x: item.transform[4], str: item.str });
                }

                // Yukarıdan aşağıya satırları sırala
                const sortedYs = Object.keys(linesMap).sort((a, b) => b - a);
                
                for (const y of sortedYs) {
                    const lineItems = linesMap[y].sort((a, b) => a.x - b.x);
                    const lineText = lineItems.map(i => i.str).join(' ').replace(/\s+/g, ' ').trim();

                    if (isHeadingLine(lineText)) {
                        indexedHeadings.push({
                            bookId,
                            bookName,
                            pageNum: p,
                            title: lineText,
                            normalizedTitle: normalizeTr(lineText)
                        });
                    }
                }
            }
        }

        bookFilter.options[0].textContent = `Tüm Kitaplar (${loadedBooks.length})`;
        progressContainer.style.display = 'none';
        searchInput.disabled = false;
        searchInput.focus();
        renderResults();
    });

    // Arama ve Filtreleme
    searchInput.addEventListener('input', renderResults);
    bookFilter.addEventListener('change', renderResults);

    function highlightMatch(originalText, rawQuery) {
        if (!rawQuery.trim()) return originalText;
        
        // Kelime bazlı vurgulama (Türkçe karakter esnekliğiyle)
        const words = rawQuery.trim().split(/\s+/).filter(w => w.length > 0);
        let highlighted = originalText;

        words.forEach(word => {
            const escaped = word.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')
                .replace(/[iİıIîÎ]/g, '[iİıIîÎ]')
                .replace(/[aAâÂ]/g, '[aAâÂ]')
                .replace(/[uUûÛüÜ]/g, '[uUûÛüÜ]')
                .replace(/[oOöÖ]/g, '[oOöÖ]')
                .replace(/[sSşŞ]/g, '[sSşŞ]')
                .replace(/[cCçÇ]/g, '[cCçÇ]')
                .replace(/[gGğĞ]/g, '[gGğĞ]');
            
            const regex = new RegExp(`(${escaped})`, 'gi');
            highlighted = highlighted.replace(regex, '<mark class="hl-green">$1</mark>');
        });

        return highlighted;
    }

    function renderResults() {
        const rawQuery = searchInput.value;
        const normQuery = normalizeTr(rawQuery);
        const selectedBook = bookFilter.value;

        const queryTerms = normQuery.split(/\s+/).filter(t => t.length > 0);

        const filtered = indexedHeadings.filter(item => {
            if (selectedBook !== 'ALL' && item.bookId !== selectedBook) return false;
            if (queryTerms.length === 0) return true;
            return queryTerms.every(term => item.normalizedTitle.includes(term));
        });

        resultCount.textContent = `${filtered.length} başlık bulundu`;
        resultsList.innerHTML = '';

        if (filtered.length === 0) {
            resultsList.innerHTML = `<div class="empty-state">Aramanızla eşleşen başlık bulunamadı.</div>`;
            return;
        }

        // Performans için ekranda ilk 250 eşleşmeyi render et
        const displaySlice = filtered.slice(0, 250);

        displaySlice.forEach(item => {
            const card = document.createElement('div');
            card.className = 'result-card';
            card.innerHTML = `
                <div class="result-title">${highlightMatch(item.title, rawQuery)}</div>
                <div class="result-meta">
                    <span>📖 ${item.bookName}</span>
                    <span class="badge-page">Sayfa ${item.pageNum}</span>
                </div>
            `;
            card.addEventListener('click', () => {
                document.querySelectorAll('.result-card').forEach(c => c.classList.remove('active'));
                card.classList.add('active');
                openBookPage(item.bookId, item.pageNum, item.bookName);
            });
            resultsList.appendChild(card);
        });
    }

    // PDF Sayfasını Çizme
    async function openBookPage(bookId, pageNum, bookName) {
        const bookObj = loadedBooks.find(b => b.id === bookId);
        if (!bookObj) return;

        activePdf = bookObj.pdfDoc;
        currentPage = pageNum;
        currentDocTitle.textContent = bookName;
        viewerPlaceholder.style.display = 'none';
        canvas.style.display = 'block';

        await renderPage(currentPage);
    }

    async function renderPage(num) {
        if (!activePdf) return;
        if (renderTask) {
            renderTask.cancel();
        }

        const page = await activePdf.getPage(num);
        const viewport = page.getViewport({ scale: currentScale });

        canvas.height = viewport.height;
        canvas.width = viewport.width;

        const renderContext = {
            canvasContext: ctx,
            viewport: viewport
        };

        renderTask = page.render(renderContext);
        try {
            await renderTask.promise;
        } catch (err) {
            // Sayfa hızlı değiştirilirse iptal hatasını yoksay
        }

        pageIndicator.textContent = `Sayfa: ${num} / ${activePdf.numPages}`;
        prevBtn.disabled = num <= 1;
        nextBtn.disabled = num >= activePdf.numPages;
    }

    prevBtn.addEventListener('click', () => {
        if (currentPage > 1) {
            currentPage--;
            renderPage(currentPage);
        }
    });

    nextBtn.addEventListener('click', () => {
        if (activePdf && currentPage < activePdf.numPages) {
            currentPage++;
            renderPage(currentPage);
        }
    });

    document.getElementById('zoom-in').addEventListener('click', () => {
        currentScale = Math.min(currentScale + 0.25, 3.0);
        renderPage(currentPage);
    });

    document.getElementById('zoom-out').addEventListener('click', () => {
        currentScale = Math.max(currentScale - 0.25, 0.6);
        renderPage(currentPage);
    });
</script>

</body>
</html>
