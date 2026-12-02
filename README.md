<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DuckDuckGo 検索ページ</title>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: #f8fafc;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }

    .search-box {
      background: #ffffff;
      padding: 40px;
      border-radius: 16px;
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
      text-align: center;
      width: 90%;
      max-width: 480px;
    }

    h1 {
      font-size: 22px;
      color: #1e293b;
      margin-bottom: 24px;
    }

    /* 検索フォーム */
    form {
      display: flex;
      gap: 8px;
      margin-bottom: 20px;
    }

    input[type="text"] {
      flex: 1;
      padding: 12px 16px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 16px;
      outline: none;
    }

    input[type="text"]:focus {
      border-color: #de5833;
    }

    button {
      padding: 12px 20px;
      background-color: #de5833;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }

    button:hover {
      background-color: #c94a27;
    }

    /* トップページへの直接リンク */
    .direct-link {
      display: inline-block;
      margin-top: 10px;
      color: #64748b;
      text-decoration: none;
      font-size: 14px;
    }

    .direct-link:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <div class="search-box">
    <h1>DuckDuckGo 検索</h1>

    <!-- DuckDuckGoへ検索ワードを送るフォーム -->
    <form action="https://duckduckgo.com" method="GET" target="_blank">
      <input type="text" name="q" placeholder="検索キーワードを入力..." required>
      <button type="submit">検索</button>
    </form>

    <!-- トップページを直接開くリンク -->
    <a href="https://duckduckgo.com" target="_blank" class="direct-link">
      DuckDuckGoのトップページを開く &rarr;
    </a>
  </div>

</body>
</html>
