<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>書籍バーコード → メルカリ相場リサーチ</title>
  <script>
    (function() {
      var s = document.createElement('script');
      s.src = 'https://' + 'https://unpkg.com';
      document.head.appendChild(s);
    })();
  </script>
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
    #reader {
      width: 100%;
      min-height: 250px;
      background: #000;
      border-radius: 8px;
      overflow: hidden;
      margin-bottom: 16px;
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
    #status { font-size: 0.9rem; color: #d9534f; margin-bottom: 12px; font-weight: bold; }
  </style>
</head>
<body>

  <h1>📚 本のバーコード → メルカリ相場</h1>

  <button id="start-camera-btn" class="btn btn-camera">📷 カメラを起動する</button>
  <div id="reader"></div>
  <div id="status">上の青いボタンを押してカメラを起動してください</div>

  <div class="card">
    <div class="label">読み取ったISBN（13桁）</div>
    <div id="isbn-display" class="value">未スキャン</div>

    <div class="label">検索用タイトル（編集可能）</div>
    <input type="text" id="title-input" placeholder="スキャンするとタイトルが自動入力されます">

    <button id="mercari-btn" class="btn" disabled>メルカリの売り切れ一覧を開く</button>
  </div>

  <script>
    let html5QrCode;
    let isScanning = false;

    const statusEl = document.getElementById('status');
    const isbnDisplay = document.getElementById('isbn-display');
    const titleInput = document.getElementById('title-input');
    const mercariBtn = document.getElementById('mercari-btn');
    const startCameraBtn = document.getElementById('start-camera-btn');

    titleInput.addEventListener('input', () => {
      mercariBtn.disabled = titleInput.value.trim() === '';
    });

    mercariBtn.addEventListener('click', () => {
      const keyword = titleInput.value.trim();
      if (!keyword) return;
      const baseUrl = 'https://' + 'https://mercari.com';
      const url = baseUrl + encodeURIComponent(keyword) + '&status=sold_out&sort=created_time&order=desc';
      window.open(url, '_blank');
    });

    startCameraBtn.addEventListener('click', () => {
      startScanner();
    });

    async function fetchBookTitle(isbn) {
      statusEl.textContent = '書籍タイトルを検索中...';
      try {
        const openBdUrl = 'https://' + 'api.openbd.jp/v1/get?isbn=' + isbn;
        const openBdRes = await fetch(openBdUrl);
        const openBdData = await openBdRes.json();
        if (openBdData && openBdData[0] && openBdData[0].summary && openBdData[0].summary.title) {
          return openBdData[0].summary.title;
        }

        const googleUrl = 'https://' + 'https://googleapis.com:' + isbn;
        const googleRes = await fetch(googleUrl);
        const googleData = await googleRes.json();
        if (googleData && googleData.items && googleData.items[0] && googleData.items[0].volumeInfo) {
          return googleData.items[0].volumeInfo.title;
        }

        return null;
      } catch (e) {
        console.error(e);
        return null;
      }
    }

    async function onScanSuccess(decodedText) {
      if (!/^97[89]\d{10}$/.test(decodedText)) {
        return;
      }

      if (!isScanning) return;
      isScanning = false;

      await html5QrCode.stop();
      startCameraBtn.style.display = 'block';
      startCameraBtn.textContent = '📷 次の本をスキャンする';
      isbnDisplay.textContent = decodedText;

      const title = await fetchBookTitle(decodedText);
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

    async function startScanner() {
      if (typeof Html5Qrcode === 'undefined') {
        statusEl.textContent = '読み取り機能を準備中です。2〜3秒待ってからもう一度青いボタンを押してください。';
        return;
      }

      if (isScanning) return;
      statusEl.textContent = 'カメラを起動しています...（許可を求められたら「許可」を押してください）';
      statusEl.style.color = '#333';
      startCameraBtn.style.display = 'none';
      isScanning = true;

      if (!html5QrCode) {
        html5QrCode = new Html5Qrcode("reader");
      }

      try {
        await html5QrCode.start(
          { facingMode: "environment" },
          {
            fps: 10,
            qrbox: { width: 280, height: 100 }
          },
          onScanSuccess
        );
        statusEl.textContent = '上のバーコード（978〜）を枠内に映してください';
      } catch (err) {
        isScanning = false;
        startCameraBtn.style.display = 'block';
        statusEl.textContent = 'カメラを起動できませんでした。エラー内容: ' + err;
        statusEl.style.color = '#d9534f';
      }
    }
  </script>
</body>
</html>
