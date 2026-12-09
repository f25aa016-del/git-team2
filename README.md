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
