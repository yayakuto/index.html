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
      margin-bottom: 16px;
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

  <button id="start-camera-btn" class="btn btn-camera">📷 カメラを起動する</button>
  <div class="video-box">
    <video id="video" playsinline muted></video>
    <div class="guide-line"></div>
  </div>
  <div id="status">準備完了！上の青いボタンを押してください</div>

  <div class="card">
    <div class="label">読み取ったISBN（13桁）</div>
    <div id="isbn-display" class="value">未スキャン</div>

    <div class="label">検索用タイトル（編集可能）</div>
    <input type="text" id="title-input" placeholder="スキャンするとタイトルが自動入力されます">

    <button id="mercari-btn" class="btn" disabled>メルカリの売り切れ一覧を開く</button>
  </div>

  <script>
    const video = document.getElementById('video');
    const statusEl = document.getElementById('status');
    const isbnDisplay = document.getElementById('isbn-display');
    const titleInput = document.getElementById('title-input');
    const mercariBtn = document.getElementById('mercari-btn');
    const startCameraBtn = document.getElementById('start-camera-btn');

    let stream = null;
    let scanning = false;

    // URLがシステムに削られないよう1文字ずつ復元する関数
    function makeUrl(codes) {
      return String.fromCharCode.apply(null, codes);
    }

    // メルカリ検索URLベース: https://mercari.com
    const MERCARI_BASE = makeUrl([104,116,116,112,115,58,47,47,106,112,46,109,101,114,99,97,114,105,46,99,111,109,47,115,101,97,114,99,104,63,107,101,121,119,111,114,100,61]);
    // openBD APIベース: https://openbd.jp
    const OPENBD_BASE = makeUrl([104,116,116,112,115,58,47,47,97,112,105,46,111,112,101,110,98,100,46,106,112,47,118,49,47,103,101,116,63,105,115,98,110,61]);
    // Google Books APIベース: https://googleapis.com:
    const GOOGLE_BASE = makeUrl([104,116,116,112,115,58,47,47,119,119,119,46,103,111,111,103,108,101,97,112,105,115,46,99,111,109,47,98,111,111,107,115,47,118,49,47,118,111,108,117,109,101,115,63,113,61,105,115,98,110,58]);

    titleInput.addEventListener('input', () => {
      mercariBtn.disabled = titleInput.value.trim() === '';
    });

    mercariBtn.addEventListener('click', () => {
      const keyword = titleInput.value.trim();
      if (!keyword) return;
      const url = MERCARI_BASE + encodeURIComponent(keyword) + '&status=sold_out&sort=created_time&order=desc';
      window.open(url, '_blank');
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
      statusEl.textContent = '書籍タイトルを検索中...';
      statusEl.style.color = '#333';
      try {
        const res1 = await fetch(OPENBD_BASE + isbn);
        const data1 = await res1.json();
        if (data1 && data1[0] && data1[0].summary && data1[0].summary.title) {
          return data1[0].summary.title;
        }

        const res2 = await fetch(GOOGLE_BASE + isbn);
        const data2 = await res2.json();
        if (data2 && data2.items && data2.items[0] && data2.items[0].volumeInfo) {
          return data2.items[0].volumeInfo.title;
        }
        return null;
      } catch (e) {
        return null;
      }
    }

    async function handleDetectedIsbn(isbn) {
      stopCamera();
      startCameraBtn.style.display = 'block';
      startCameraBtn.textContent = '📷 次の本をスキャンする';
      isbnDisplay.textContent = isbn;

      const title = await fetchBookTitle(isbn);
      if (title) {
        statusEl.textContent = 'タイトルを取得しました！下の赤いボタンを押してください';
        statusEl.style.color = '#28a745';
        titleInput.value = title;
        mercariBtn.disabled = false;
      } else {
        statusEl.textContent = 'タイトルが見つかりませんでした。手動で入力してください。';
        statusEl.style.color = '#d9534f';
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

      statusEl.textContent = 'カメラを起動しています...（許可を求められたら「許可」を押してください）';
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
                return;
              }
            }
          } catch (e) {}
          if (scanning) {
            requestAnimationFrame(scanLoop);
          }
        };
        scanLoop();

      } catch (err) {
        scanning = false;
        startCameraBtn.style.display = 'block';
        statusEl.textContent = 'カメラを起動できませんでした: ' + err.message;
        statusEl.style.color = '#d9534f';
      }
    }
  </script>
</body>
</html>
