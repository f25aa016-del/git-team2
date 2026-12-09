<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>共通画面レイアウト</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- 共通ヘッダー -->
  <header class="common-header">
    <div class="header-left">
      <button id="menu-toggle" class="menu-toggle" aria-label="メニュー開閉">☰</button>
      <h1 class="app-title">システム共通基盤</h1>
    </div>
    <div class="header-right">
      <span class="user-info">ログインユーザー：山田 太郎</span>
      <button class="logout-btn">ログアウト</button>
    </div>
  </header>

  <!-- 本体コンテナ（サイドメニュー ＋ メイン領域） -->
  <div class="layout-container">
    <!-- 共通サイドメニュー -->
    <nav id="side-menu" class="side-menu">
      <ul class="menu-list">
        <li><a href="#" class="menu-item active" data-page="dashboard">ダッシュボード</a></li>
        <li><a href="#" class="menu-item" data-page="users">ユーザー管理</a></li>
        <li><a href="#" class="menu-item" data-page="projects">案件一覧</a></li>
        <li><a href="#" class="menu-item" data-page="reports">レポート出力</a></li>
        <li><a href="#" class="menu-item" data-page="settings">システム設定</a></li>
      </ul>
    </nav>

    <!-- スマホ表示時の背景オーバーレイ -->
    <div id="overlay" class="overlay"></div>

    <!-- メイン表示領域（各機能の画面がここに入る） -->
    <main class="main-content">
      <div class="content-header">
        <h2 id="page-title">ダッシュボード</h2>
        <nav class="breadcrumb">ホーム &gt; <span id="breadcrumb-current">ダッシュボード</span></nav>
      </div>

      <div id="page-body" class="content-body">
        <!-- ここに各機能固有のコンテンツを配置します -->
        <div class="placeholder-box">
          <p><strong>【メイン表示領域】</strong></p>
          <p>このエリアに各機能の画面コンテンツが描画されます。</p>
          <p>画面幅を狭くすると、左上の「☰」ボタンからメニューを開閉できるようになります。</p>
        </div>
      </div>
    </main>
  </div>

  <script src="script.js"></script>
</body>
</html>
/* リセット・基本設定 */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: "Helvetica Neue", Arial, "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif;
  color: #333;
  background-color: #f4f6f9;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

/* 共通ヘッダー */
.common-header {
  height: 56px;
  background-color: #1e293b;
  color: #fff;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.header-left {
  display: flex;
  align-items: center;
  gap: 12px;
}

.app-title {
  font-size: 1.15rem;
  font-weight: 600;
  white-space: nowrap;
}

.menu-toggle {
  display: none; /* PC幅では非表示 */
  background: none;
  border: 1px solid rgba(255, 255, 255, 0.3);
  color: #fff;
  font-size: 1.2rem;
  padding: 4px 10px;
  border-radius: 4px;
  cursor: pointer;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 16px;
  font-size: 0.9rem;
}

.logout-btn {
  background-color: #334155;
  color: #fff;
  border: 1px solid #475569;
  padding: 6px 12px;
  border-radius: 4px;
  cursor: pointer;
  white-space: nowrap;
}

.logout-btn:hover {
  background-color: #475569;
}

/* 本体レイアウト（メニュー + メイン） */
.layout-container {
  display: flex;
  flex: 1;
  position: relative;
}

/* サイドメニュー */
.side-menu {
  width: 240px;
  background-color: #ffffff;
  border-right: 1px solid #e2e8f0;
  flex-shrink: 0;
  transition: transform 0.25s ease;
}

.menu-list {
  list-style: none;
  padding: 16px 0;
}

.menu-item {
  display: block;
  padding: 12px 24px;
  color: #475569;
  text-decoration: none;
  font-weight: 500;
  border-left: 4px solid transparent;
  transition: background-color 0.15s, color 0.15s;
}

.menu-item:hover {
  background-color: #f1f5f9;
  color: #0f172a;
}

.menu-item.active {
  background-color: #eff6ff;
  color: #2563eb;
  border-left-color: #2563eb;
}

/* メイン表示領域 */
.main-content {
  flex: 1;
  padding: 24px;
  min-width: 0; /* Flex子要素のはみ出し防止 */
}

.content-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 20px;
  padding-bottom: 12px;
  border-bottom: 1px solid #cbd5e1;
  flex-wrap: wrap;
  gap: 8px;
}

.content-header h2 {
  font-size: 1.4rem;
  color: #1e293b;
}

.breadcrumb {
  font-size: 0.85rem;
  color: #64748b;
}

.content-body {
  background-color: #ffffff;
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  min-height: 400px;
}

.placeholder-box {
  border: 2px dashed #cbd5e1;
  border-radius: 6px;
  padding: 40px 20px;
  text-align: center;
  color: #64748b;
  line-height: 1.8;
}

/* レスポンシブ対応（タブレット・スマホ幅：768px以下） */
@media (max-width: 768px) {
  .menu-toggle {
    display: block;
  }

  .user-info {
    display: none; /* 狭い画面ではユーザー名を隠してレイアウト崩れを防止 */
  }

  .side-menu {
    position: fixed;
    top: 56px;
    left: 0;
    bottom: 0;
    z-index: 90;
    transform: translateX(-100%);
  }

  .side-menu.open {
    transform: translateX(0);
  }

  .overlay.active {
    display: block;
    position: fixed;
    top: 56px;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: rgba(0, 0, 0, 0.4);
    z-index: 80;
  }

  .main-content {
    padding: 16px;
  }
}
document.addEventListener('DOMContentLoaded', () => {
  const menuToggle = document.getElementById('menu-toggle');
  const sideMenu = document.getElementById('side-menu');
  const overlay = document.getElementById('overlay');
  const menuItems = document.querySelectorAll('.menu-item');
  const pageTitle = document.getElementById('page-title');
  const breadcrumbCurrent = document.getElementById('breadcrumb-current');
  const pageBody = document.getElementById('page-body');

  // スマホ幅でのメニュー開閉処理
  const toggleMenu = () => {
    sideMenu.classList.toggle('open');
    overlay.classList.toggle('active');
  };

  menuToggle.addEventListener('click', toggleMenu);
  overlay.addEventListener('click', toggleMenu);

  // メニュー選択時のアクティブ表示とメイン領域の仮切り替え
  menuItems.forEach((item) => {
    item.addEventListener('click', (e) => {
      e.preventDefault();

      // アクティブクラスの付け替え
      menuItems.forEach((el) => el.classList.remove('active'));
      item.classList.add('active');

      // タイトルとパンくずリストの更新
      const label = item.textContent;
      pageTitle.textContent = label;
      breadcrumbCurrent.textContent = label;

      // メイン領域の仮表示更新（チーム確認用）
      pageBody.innerHTML = `
        <div class="placeholder-box">
          <p><strong>【${label} 画面】</strong></p>
          <p>ここに「${label}」固有のコンテンツを表示します。</p>
        </div>
      `;

      // モバイル表示時はメニュー選択後に自動で閉じる
      if (window.innerWidth <= 768) {
        sideMenu.classList.remove('open');
        overlay.classList.remove('active');
      }
    });
  });
});
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>業務管理システム - トップ</title>
  <style>
    :root {
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --bg: #f8fafc;
      --surface: #ffffff;
      --text: #1e293b;
      --text-muted: #64748b;
      --border: #e2e8f0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Helvetica Neue", Arial, "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    /* ヘッダー・グローバルナビゲーション */
    header {
      background-color: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 0 24px;
      height: 64px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo {
      font-size: 1.2rem;
      font-weight: bold;
      color: var(--primary);
      cursor: pointer;
      text-decoration: none;
    }

    nav {
      display: flex;
      gap: 8px;
    }

    .nav-btn {
      background: transparent;
      border: none;
      padding: 8px 14px;
      border-radius: 6px;
      font-size: 0.95rem;
      color: var(--text);
      cursor: pointer;
      transition: background-color 0.2s, color 0.2s;
    }

    .nav-btn:hover {
      background-color: #eff6ff;
      color: var(--primary);
    }

    .nav-btn.active {
      background-color: var(--primary);
      color: #ffffff;
      font-weight: bold;
    }

    /* メインコンテナ */
    main {
      max-width: 1000px;
      margin: 32px auto;
      padding: 0 20px;
    }

    /* 画面切り替え制御 */
    .screen {
      display: none;
      animation: fadeIn 0.2s ease-in-out;
    }

    .screen.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* トップ画面のメニューカード */
    .page-title {
      font-size: 1.5rem;
      margin-bottom: 8px;
    }

    .page-desc {
      color: var(--text-muted);
      margin-bottom: 24px;
    }

    .menu-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }

    .menu-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 24px;
      text-align: left;
      cursor: pointer;
      transition: transform 0.15s, box-shadow 0.15s, border-color 0.15s;
    }

    .menu-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.08);
      border-color: var(--primary);
    }

    .menu-card h3 {
      font-size: 1.15rem;
      color: var(--primary);
      margin-bottom: 8px;
    }

    .menu-card p {
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    /* 仮画面用スタイル */
    .placeholder-box {
      background: var(--surface);
      border: 2px dashed var(--border);
      border-radius: 10px;
      padding: 48px 24px;
      text-align: center;
      margin-top: 16px;
    }

    .placeholder-badge {
      display: inline-block;
      background: #fef3c7;
      color: #92400e;
      font-size: 0.8rem;
      font-weight: bold;
      padding: 4px 10px;
      border-radius: 999px;
      margin-bottom: 12px;
    }

    .back-btn {
      margin-top: 24px;
      padding: 10px 20px;
      background-color: var(--surface);
      border: 1px solid var(--border);
      border-radius: 6px;
      cursor: pointer;
      font-size: 0.95rem;
    }

    .back-btn:hover {
      background-color: #f1f5f9;
    }
  </style>
</head>
<body>

  <!-- ヘッダーメニュー -->
  <header>
    <a class="logo" data-target="top">業務管理システム</a>
    <nav id="global-nav">
      <button class="nav-btn active" data-target="top">トップ</button>
      <button class="nav-btn" data-target="order-entry">注文受付</button>
      <button class="nav-btn" data-target="project-list">案件一覧</button>
      <button class="nav-btn" data-target="estimate">見積</button>
      <button class="nav-btn" data-target="order-receive">受注</button>
    </nav>
  </header>

  <main>
    <!-- 1. トップ画面 -->
    <section id="screen-top" class="screen active">
      <h1 class="page-title">メインメニュー</h1>
      <p class="page-desc">利用する機能を選択してください。</p>

      <div class="menu-grid">
        <button class="menu-card" data-target="order-entry">
          <h3>注文受付</h3>
          <p>新規の注文内容を入力・登録します。</p>
        </button>

        <button class="menu-card" data-target="project-list">
          <h3>案件一覧</h3>
          <p>進行中および過去の案件ステータスを確認します。</p>
        </button>

        <button class="menu-card" data-target="estimate">
          <h3>見積</h3>
          <p>顧客向けの見積書の作成・編集を行います。</p>
        </button>

        <button class="menu-card" data-target="order-receive">
          <h3>受注</h3>
          <p>見積承認済みの案件を受注確定処理します。</p>
        </button>
      </div>
    </section>

    <!-- 2. 注文受付画面（仮） -->
    <section id="screen-order-entry" class="screen">
      <h1 class="page-title">注文受付</h1>
      <div class="placeholder-box">
        <span class="placeholder-badge">開発中（仮画面）</span>
        <p>ここに注文受付フォーム（顧客選択・商品明細・納期入力など）を実装します。</p>
        <button class="back-btn" data-target="top">← トップ画面へ戻る</button>
      </div>
    </section>

    <!-- 3. 案件一覧画面（仮） -->
    <section id="screen-project-list" class="screen">
      <h1 class="page-title">案件一覧</h1>
      <div class="placeholder-box">
        <span class="placeholder-badge">開発中（仮画面）</span>
        <p>ここに案件の検索フィルターおよび一覧テーブルを実装します。</p>
        <button class="back-btn" data-target="top">← トップ画面へ戻る</button>
      </div>
    </section>

    <!-- 4. 見積画面（仮） -->
    <section id="screen-estimate" class="screen">
      <h1 class="page-title">見積</h1>
      <div class="placeholder-box">
        <span class="placeholder-badge">開発中（仮画面）</span>
        <p>ここに見積作成・金額計算・PDF出力機能を実装します。</p>
        <button class="back-btn" data-target="top">← トップ画面へ戻る</button>
      </div>
    </section>

    <!-- 5. 受注画面（仮） -->
    <section id="screen-order-receive" class="screen">
      <h1 class="page-title">受注</h1>
      <div class="placeholder-box">
        <span class="placeholder-badge">開発中（仮画面）</span>
        <p>ここに受注登録・確定処理の画面を実装します。</p>
        <button class="back-btn" data-target="top">← トップ画面へ戻る</button>
      </div>
    </section>
  </main>

  <script>
    // 遷移可能な有効画面IDのホワイトリスト（存在しない画面への遷移防止）
    const VALID_SCREENS = new Set([
      "top",
      "order-entry",
      "project-list",
      "estimate",
      "order-receive"
    ]);

    function navigateTo(screenId) {
      // 存在しない画面IDが指定された場合はトップへフォールバック
      const targetId = VALID_SCREENS.has(screenId) ? screenId : "top";

      // すべての画面を非表示にし、対象画面のみ表示
      document.querySelectorAll(".screen").forEach((el) => {
        el.classList.remove("active");
      });
      const targetScreen = document.getElementById(`screen-${targetId}`);
      if (targetScreen) {
        targetScreen.classList.add("active");
      }

      // ナビゲーションボタンのアクティブ状態を更新
      document.querySelectorAll(".nav-btn").forEach((btn) => {
        btn.classList.toggle("active", btn.dataset.target === targetId);
      });

      // URLハッシュを更新（ブラウザの戻る/進むに対応）
      if (window.location.hash !== `#${targetId}`) {
        history.pushState(null, "", `#${targetId}`);
      }
    }

    // data-target 属性を持つ全要素にクリックイベントを設定
    document.querySelectorAll("[data-target]").forEach((element) => {
      element.addEventListener("click", (e) => {
        e.preventDefault();
        const target = element.dataset.target;
        navigateTo(target);
      });
    });

    // ブラウザの「戻る」「進む」ボタン対応
    window.addEventListener("popstate", () => {
      const hash = window.location.hash.replace("#", "");
      navigateTo(hash || "top");
    });

    // 初期表示時のURLハッシュ判定（不正なハッシュならトップを表示）
    window.addEventListener("DOMContentLoaded", () => {
      const initialHash = window.location.hash.replace("#", "");
      navigateTo(initialHash || "top");
    });
  </script>
</body>
</html>
