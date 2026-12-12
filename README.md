<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>書籍バーコード → メルカリ相場リサーチ</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      max-width: 500px;
      margin: 0 auto;
      padding: 16px;
      text-align: center;
      background-color: #f8f9fa;
      color: #333;
    }
    h1 { font-size: 1.2rem; margin-bottom: 16px; }
    .video-box {
      position: relative;
      width: 100%;
      min-height: 250px;
      background: #000;
      border-radius: 8px;
      overflow: hidden;
      margin-bottom: 12px;
    }
    video {
      width: 100%;
      display: block;
    }
    .guide-line {
      position: absolute;
      top: 50%;
      left: 10%;
      width: 80%;
      height: 2px;
      background: rgba(255, 0, 0, 0.8);
      box-shadow: 0 0 6px red;
      pointer-events: none;
    }
    .card {
      background: #fff;
      padding: 16px;
      border-radius: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
      margin-bottom: 16px;
      text-align: left;
    }
    .label { font-size: 0.8rem; color: #666; margin-bottom: 4px; }
    .value { font-size: 1.05rem; font-weight: bold; margin-bottom: 12px; word-break: break-all; }
    .checkbox-row {
      display: flex;
      align-items: center;
      margin-bottom: 14px;
      padding: 10px;
      background-color: #f1f3f5;
      border-radius: 6px;
      cursor: pointer;
      user-select: none;
    }
    .checkbox-row input[type="checkbox"] {
      width: 20px;
      height: 20px;
      margin-right: 10px;
      cursor: pointer;
    }
    .checkbox-row span {
      font-size: 0.95rem;
      font-weight: bold;
      color: #333;
    }
    .btn {
      display: block;
      width: 100%;
      padding: 14px;
      font-size: 1rem;
      font-weight: bold;
      color: #fff;
      background-color: #ff0211;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      text-align: center;
      box-sizing: border-box;
      margin-bottom: 10px;
    }
    .btn-camera { background-color: #007bff; }
    .btn-isbn { background-color: #d9534f; }
    .btn-sub { background-color: #6c757d; font-size: 0.9rem; padding: 11px; margin-bottom: 0; }
    .btn:disabled { background-color: #ccc; cursor: not-allowed; }
    input[type="text"] {
      width: 100%;
      padding: 10px;
      font-size: 1rem;
      border: 1px solid #ccc;
      border-radius: 6px;
      box-sizing: border-box;
      margin-bottom: 12px;
    }
    #status { font-size: 0.9rem; color: #28a745; margin-bottom: 12px; font-weight: bold; }
  </style>
</head>
<body>

  <h1>📚 本のバーコード → メルカリ相場</h1>

  <div class="video-box">
    <video id="video" playsinline muted></video>
    <div class="guide-line"></div>
  </div>
  <button id="start-camera-btn" class="btn btn-camera">📷 カメラを起動する</button>
  <div id="status">準備完了！上の青いボタンを押してください</div>

  <div class="card">
    <div class="label">読み取ったISBN（13桁）</div>
    <div id="isbn-display" class="value">未スキャン</div>

    <div class="label">検索用タイトル（編集可能）</div>
    <input type="text" id="title-input" placeholder="スキャンするとタイトルが自動入力されます">

    <label class="checkbox-row">
      <input type="checkbox" id="sold-only-check" checked>
      <span>売り切れのみ表示する</span>
    </label>

    <button id="mercari-btn" class="btn" disabled>タイトルでメルカリ（売り切れ）を開く</button>
    <button id="mercari-isbn-btn" class="btn btn-isbn" disabled>ISBNのみでメルカリ（売り切れ）を開く</button>
    <button id="google-btn" class="btn btn-sub" style="display:none;">GoogleでこのISBNを調べる（タイトル確認用）</button>
  </div>

  <script>
    const video = document.getElementById('video');
    const statusEl = document.getElementById('status');
    const isbnDisplay = document.getElementById('isbn-display');
    const titleInput = document.getElementById('title-input');
    const soldOnlyCheck = document.getElementById('sold-only-check');
    const mercariBtn = document.getElementById('mercari-btn');
    const mercariIsbnBtn = document.getElementById('mercari-isbn-btn');
    const googleBtn = document.getElementById('google-btn');
    const startCameraBtn = document.getElementById('start-camera-btn');

    let stream = null;
    let scanning = false;
    let currentIsbn = '';

    function makeUrl(codes) {
      return String.fromCharCode.apply(null, codes);
    }

    const MERCARI_BASE = makeUrl([104,116,116,112,115,58,47,47,106,112,46,109,101,114,99,97,114,105,46,99,111,109,47,115,101,97,114,99,104,63,107,101,121,119,111,114,100,61]);
    const OPENBD_BASE = makeUrl([104,116,116,112,115,58,47,47,97,112,105,46,111,112,101,110,98,100,46,106,112,47,118,49,47,103,101,116,63,105,115,98,110,61]);
    const GOOGLE_BOOKS_BASE = makeUrl([104,116,116,112,115,58,47,47,119,119,119,46,103,111,111,103,108,101,97,112,105,115,46,99,111,109,47,98,111,111,107,115,47,118,49,47,118,111,108,117,109,101,115,63,113,61,105,115,98,110,58]);
    const NDL_BASE = makeUrl([104,116,116,112,115,58,47,47,110,100,108,115,101,97,114,99,104,46,110,100,108,46,103,111,46,106,112,47,97,112,105,47,111,112,101,110,115,101,97,114,99,104,63,105,115,98,110,61]);
    const GOOGLE_WEB_BASE = makeUrl([104,116,116,112,115,58,47,47,119,119,119,46,103,111,111,103,108,101,46,99,111,109,47,115,101,97,114,99,104,63,113,61]);

    function updateButtonLabels() {
      const suffix = soldOnlyCheck.checked ? '（売り切れ）' : '（すべて）';
      mercariBtn.textContent = 'タイトルでメルカリ' + suffix + 'を開く';
      mercariIsbnBtn.textContent = 'ISBNのみでメルカリ' + suffix + 'を開く';
    }

    titleInput.addEventListener('input', () => {
      mercariBtn.disabled = titleInput.value.trim() === '';
    });

    soldOnlyCheck.addEventListener('change', updateButtonLabels);

    function openMercariSearch(keyword) {
      if (!keyword) return;
      const statusParam = soldOnlyCheck.checked ? '&status=sold_out' : '';
      const url = MERCARI_BASE + encodeURIComponent(keyword) + statusParam + '&sort=created_time&order=desc';
      window.open(url, '_blank');
    }

    mercariBtn.addEventListener('click', () => {
      openMercariSearch(titleInput.value.trim());
    });

    mercariIsbnBtn.addEventListener('click', () => {
      openMercariSearch(currentIsbn);
    });

    googleBtn.addEventListener('click', () => {
      if (!currentIsbn) return;
      window.open(GOOGLE_WEB_BASE + encodeURIComponent(currentIsbn), '_blank');
    });

    startCameraBtn.addEventListener('click', startCamera);

    function stopCamera() {
      scanning = false;
      if (stream) {
        stream.getTracks().forEach(track => track.stop());
        stream = null;
      }
      video.srcObject = null;
    }

    async function fetchBookTitle(isbn) {
      statusEl.textContent = '1/3: openBDで書籍タイトルを検索中...';
      try {
        const res1 = await fetch(OPENBD_BASE + isbn);
        const data1 = await res1.json();
        if (data1 && data1[0] && data1[0].summary && data1[0].summary.title) {
          return { title: data1[0].summary.title, source: 'openBD' };
        }
      } catch (e) {}

      statusEl.textContent = '2/3: 国立国会図書館データベースを検索中...';
      try {
        const res2 = await fetch(NDL_BASE + isbn);
        const xmlText = await res2.text();
        const parser = new DOMParser();
        const xmlDoc = parser.parseFromString(xmlText, 'text/xml');
        const items = xmlDoc.getElementsByTagName('item');
        if (items.length > 0) {
          const titleNode = items[0].getElementsByTagName('title')[0];
          if (titleNode && titleNode.textContent) {
            return { title: titleNode.textContent.trim(), source: '国立国会図書館' };
          }
        }
      } catch (e) {}

      statusEl.textContent = '3/3: Google Booksで検索中...';
      try {
        const res3 = await fetch(GOOGLE_BOOKS_BASE + isbn);
        const data3 = await res3.json();
        if (data3 && data3.items && data3.items[0] && data3.items[0].volumeInfo) {
          return { title: data3.items[0].volumeInfo.title, source: 'Google Books' };
        }
      } catch (e) {}

      return null;
    }

    async function handleDetectedIsbn(isbn) {
      stopCamera();
      currentIsbn = isbn;
      startCameraBtn.style.display = 'block';
      startCameraBtn.textContent = '📷 次の本をスキャンする';
      isbnDisplay.textContent = isbn;
      mercariIsbnBtn.disabled = false;
      googleBtn.style.display = 'block';
      statusEl.style.color = '#333';

      const result = await fetchBookTitle(isbn);
      if (result && result.title) {
        statusEl.textContent = `タイトルを取得しました（${result.source}）！`;
        statusEl.style.color = '#28a745';
        titleInput.value = result.title;
        mercariBtn.disabled = false;
      } else {
        statusEl.textContent = 'タイトルが見つかりませんでした。下のISBNボタンで検索できます。';
        statusEl.style.color = '#e67e22';
        titleInput.value = '';
        mercariBtn.disabled = true;
      }
    }

    async function startCamera() {
      if (scanning) return;

      if (!('BarcodeDetector' in window)) {
        statusEl.textContent = 'お使いのブラウザは標準バーコード読み取りに非対応です。Androidの最新版Chromeをご利用ください。';
        statusEl.style.color = '#d9534f';
        return;
      }

      statusEl.textContent = 'カメラを起動しています...';
      statusEl.style.color = '#333';
      startCameraBtn.style.display = 'none';

      try {
        stream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: { ideal: 'environment' } },
          audio: false
        });
        video.srcObject = stream;
        await video.play();
        scanning = true;
        statusEl.textContent = '上のバーコード（978〜）を赤い線に合わせてください';

        const detector = new BarcodeDetector({ formats: ['ean_13'] });

        const scanLoop = async () => {
          if (!scanning) return;
          try {
            const barcodes = await detector.detect(video);
            for (const barcode of barcodes) {
              const code = barcode.rawValue;
              if (/^97[89]\d{10}$/.test(code)) {
                await handleDetectedIsbn(code);
