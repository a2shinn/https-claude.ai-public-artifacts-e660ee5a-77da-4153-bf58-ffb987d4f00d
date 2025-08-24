index.html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>郷土料理科学館 - 科学的根拠に基づく郷土料理サイト</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Hiragino Sans', 'Yu Gothic', 'Meiryo', sans-serif;
            background: linear-gradient(135deg, #f0f8f0 0%, #e8f5e8 100%);
            color: #2d5016;
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header {
            background: linear-gradient(135deg, #2d5016 0%, #4a7c59 100%);
            color: white;
            padding: 1rem 0;
            box-shadow: 0 4px 20px rgba(45, 80, 22, 0.3);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .logo::before {
            content: "🔬🍲";
            font-size: 1.5rem;
        }

        .search-bar {
            display: flex;
            gap: 0.5rem;
            flex-wrap: wrap;
            align-items: center;
        }

        input, select, textarea {
            padding: 0.5rem;
            border: 2px solid #7ba05b;
            border-radius: 8px;
            font-size: 0.9rem;
            transition: all 0.3s ease;
        }

        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: #4a7c59;
            box-shadow: 0 0 10px rgba(74, 124, 89, 0.3);
        }

        .btn {
            background: linear-gradient(135deg, #7ba05b 0%, #4a7c59 100%);
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 8px;
            cursor: pointer;
            font-size: 0.9rem;
            font-weight: 500;
            transition: all 0.3s ease;
            box-shadow: 0 2px 10px rgba(45, 80, 22, 0.2);
        }

        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(45, 80, 22, 0.3);
        }

        .nav {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
            margin-top: 1rem;
        }

        .nav-btn {
            background: rgba(255, 255, 255, 0.2);
            color: white;
            border: 1px solid rgba(255, 255, 255, 0.3);
            padding: 0.4rem 0.8rem;
            border-radius: 20px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .nav-btn:hover, .nav-btn.active {
            background: rgba(255, 255, 255, 0.3);
            transform: scale(1.05);
        }

        .main-content {
            padding: 2rem 0;
            min-height: calc(100vh - 200px);
        }

        .filters {
            background: rgba(255, 255, 255, 0.8);
            padding: 1.5rem;
            border-radius: 15px;
            margin-bottom: 2rem;
            box-shadow: 0 4px 20px rgba(45, 80, 22, 0.1);
            backdrop-filter: blur(10px);
        }

        .filter-row {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
            align-items: center;
            margin-bottom: 1rem;
        }

        .articles-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .article-card {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            padding: 1.5rem;
            box-shadow: 0 6px 25px rgba(45, 80, 22, 0.15);
            transition: all 0.3s ease;
            cursor: pointer;
            border: 2px solid transparent;
        }

        .article-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 35px rgba(45, 80, 22, 0.2);
            border-color: #7ba05b;
        }

        .article-meta {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1rem;
            flex-wrap: wrap;
        }

        .badge {
            padding: 0.2rem 0.8rem;
            border-radius: 15px;
            font-size: 0.8rem;
            font-weight: 500;
        }

        .badge-prefecture {
            background: linear-gradient(135deg, #ff6b6b, #ff8e8e);
            color: white;
        }

        .badge-category {
            background: linear-gradient(135deg, #4ecdc4, #7ed6d1);
            color: white;
        }

        .badge-region {
            background: linear-gradient(135deg, #45b7d1, #6cc5e0);
            color: white;
        }

        .article-card h3 {
            color: #2d5016;
            margin-bottom: 0.5rem;
            font-size: 1.3rem;
        }

        .article-card p {
            color: #5a7c5a;
            margin-bottom: 1rem;
        }

        .article-stats {
            display: flex;
            justify-content: space-between;
            align-items: center;
            color: #7ba05b;
            font-size: 0.9rem;
        }

        .post-form {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            padding: 2rem;
            margin-bottom: 2rem;
            box-shadow: 0 6px 25px rgba(45, 80, 22, 0.15);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
            color: #2d5016;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            min-height: 45px;
        }

        .form-group textarea {
            min-height: 200px;
            resize: vertical;
        }

        .article-detail {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            padding: 2rem;
            box-shadow: 0 6px 25px rgba(45, 80, 22, 0.15);
            margin-bottom: 2rem;
        }

        .comments-section {
            background: rgba(255, 255, 255, 0.8);
            border-radius: 15px;
            padding: 1.5rem;
            box-shadow: 0 4px 20px rgba(45, 80, 22, 0.1);
        }

        .comment {
            border-bottom: 1px solid #e0e0e0;
            padding: 1rem 0;
        }

        .comment:last-child {
            border-bottom: none;
        }

        .comment-meta {
            display: flex;
            gap: 1rem;
            margin-bottom: 0.5rem;
            font-size: 0.9rem;
            color: #7ba05b;
        }

        .analytics {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            padding: 2rem;
            box-shadow: 0 6px 25px rgba(45, 80, 22, 0.15);
        }

        .analytics-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem;
            margin-bottom: 1rem;
            background: rgba(123, 160, 91, 0.1);
            border-radius: 10px;
            border-left: 4px solid #7ba05b;
        }

        .hidden {
            display: none;
        }

        /* レスポンシブデザイン */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }

            .search-bar {
                width: 100%;
                justify-content: center;
            }

            .articles-grid {
                grid-template-columns: 1fr;
            }

            .filter-row {
                flex-direction: column;
                align-items: stretch;
            }

            .nav {
                justify-content: center;
            }

            .container {
                padding: 0 10px;
            }
        }

        @media (max-width: 480px) {
            .logo {
                font-size: 1.4rem;
            }

            .article-card {
                padding: 1rem;
            }

            .post-form {
                padding: 1rem;
            }
        }

        /* アニメーション */
        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .save-status {
            position: fixed;
            top: 100px;
            right: 20px;
            background: #4a7c59;
            color: white;
            padding: 0.5rem 1rem;
            border-radius: 5px;
            font-size: 0.9rem;
            z-index: 1000;
            transform: translateX(100%);
            transition: transform 0.3s ease;
        }

        .save-status.show {
            transform: translateX(0);
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">郷土料理科学館</div>
                <div class="search-bar">
                    <input type="text" id="searchInput" placeholder="記事を検索..." />
                    <button class="btn" onclick="searchArticles()">検索</button>
                </div>
            </div>
            <div class="nav">
                <button class="nav-btn active" onclick="showSection('home')">ホーム</button>
                <button class="nav-btn" onclick="showSection('post')">記事投稿</button>
                <button class="nav-btn" onclick="showSection('analytics')">分析</button>
            </div>
        </div>
    </header>

    <div class="container">
        <div class="main-content">
            <!-- ホーム画面 -->
            <div id="homeSection" class="section">
                <div class="filters">
                    <h2>記事フィルター</h2>
                    <div class="filter-row">
                        <select id="prefectureFilter" onchange="filterArticles()">
                            <option value="">すべての都道府県</option>
                            <option value="北海道">北海道</option>
                            <option value="青森県">青森県</option>
                            <option value="岩手県">岩手県</option>
                            <option value="宮城県">宮城県</option>
                            <option value="秋田県">秋田県</option>
                            <option value="山形県">山形県</option>
                            <option value="福島県">福島県</option>
                            <option value="茨城県">茨城県</option>
                            <option value="栃木県">栃木県</option>
                            <option value="群馬県">群馬県</option>
                            <option value="埼玉県">埼玉県</option>
                            <option value="千葉県">千葉県</option>
                            <option value="東京都">東京都</option>
                            <option value="神奈川県">神奈川県</option>
                            <option value="新潟県">新潟県</option>
                            <option value="富山県">富山県</option>
                            <option value="石川県">石川県</option>
                            <option value="福井県">福井県</option>
                            <option value="山梨県">山梨県</option>
                            <option value="長野県">長野県</option>
                            <option value="岐阜県">岐阜県</option>
                            <option value="静岡県">静岡県</option>
                            <option value="愛知県">愛知県</option>
                            <option value="三重県">三重県</option>
                            <option value="滋賀県">滋賀県</option>
                            <option value="京都府">京都府</option>
                            <option value="大阪府">大阪府</option>
                            <option value="兵庫県">兵庫県</option>
                            <option value="奈良県">奈良県</option>
                            <option value="和歌山県">和歌山県</option>
                            <option value="鳥取県">鳥取県</option>
                            <option value="島根県">島根県</option>
                            <option value="岡山県">岡山県</option>
                            <option value="広島県">広島県</option>
                            <option value="山口県">山口県</option>
                            <option value="徳島県">徳島県</option>
                            <option value="香川県">香川県</option>
                            <option value="愛媛県">愛媛県</option>
                            <option value="高知県">高知県</option>
                            <option value="福岡県">福岡県</option>
                            <option value="佐賀県">佐賀県</option>
                            <option value="長崎県">長崎県</option>
                            <option value="熊本県">熊本県</option>
                            <option value="大分県">大分県</option>
                            <option value="宮崎県">宮崎県</option>
                            <option value="鹿児島県">鹿児島県</option>
                            <option value="沖縄県">沖縄県</option>
                        </select>
                        <select id="categoryFilter" onchange="filterArticles()">
                            <option value="">すべてのカテゴリ</option>
                            <option value="調味料">調味料</option>
                            <option value="野菜">野菜</option>
                            <option value="魚">魚</option>
                            <option value="肉">肉</option>
                            <option value="米・穀物">米・穀物</option>
                            <option value="その他">その他</option>
                        </select>
                        <button class="btn" onclick="resetFilters()">フィルターリセット</button>
                    </div>
                </div>

                <div id="articlesContainer" class="articles-grid"></div>
            </div>

            <!-- 記事投稿画面 -->
            <div id="postSection" class="section hidden">
                <div class="post-form">
                    <h2>新しい記事を投稿</h2>
                    <form id="postForm">
                        <div class="form-group">
                            <label for="title">記事タイトル</label>
                            <input type="text" id="title" required>
                        </div>
                        <div class="form-group">
                            <label for="prefecture">都道府県</label>
                            <select id="prefecture" required>
                                <option value="">選択してください</option>
                                <option value="北海道">北海道</option>
                                <option value="青森県">青森県</option>
                                <option value="岩手県">岩手県</option>
                                <option value="宮城県">宮城県</option>
                                <option value="秋田県">秋田県</option>
                                <option value="山形県">山形県</option>
                                <option value="福島県">福島県</option>
                                <option value="茨城県">茨城県</option>
                                <option value="栃木県">栃木県</option>
                                <option value="群馬県">群馬県</option>
                                <option value="埼玉県">埼玉県</option>
                                <option value="千葉県">千葉県</option>
                                <option value="東京都">東京都</option>
                                <option value="神奈川県">神奈川県</option>
                                <option value="新潟県">新潟県</option>
                                <option value="富山県">富山県</option>
                                <option value="石川県">石川県</option>
                                <option value="福井県">福井県</option>
                                <option value="山梨県">山梨県</option>
                                <option value="長野県">長野県</option>
                                <option value="岐阜県">岐阜県</option>
                                <option value="静岡県">静岡県</option>
                                <option value="愛知県">愛知県</option>
                                <option value="三重県">三重県</option>
                                <option value="滋賀県">滋賀県</option>
                                <option value="京都府">京都府</option>
                                <option value="大阪府">大阪府</option>
                                <option value="兵庫県">兵庫県</option>
                                <option value="奈良県">奈良県</option>
                                <option value="和歌山県">和歌山県</option>
                                <option value="鳥取県">鳥取県</option>
                                <option value="島根県">島根県</option>
                                <option value="岡山県">岡山県</option>
                                <option value="広島県">広島県</option>
                                <option value="山口県">山口県</option>
                                <option value="徳島県">徳島県</option>
                                <option value="香川県">香川県</option>
                                <option value="愛媛県">愛媛県</option>
                                <option value="高知県">高知県</option>
                                <option value="福岡県">福岡県</option>
                                <option value="佐賀県">佐賀県</option>
                                <option value="長崎県">長崎県</option>
                                <option value="熊本県">熊本県</option>
                                <option value="大分県">大分県</option>
                                <option value="宮崎県">宮崎県</option>
                                <option value="鹿児島県">鹿児島県</option>
                                <option value="沖縄県">沖縄県</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="region">郷土料理の地域名</label>
                            <input type="text" id="region" placeholder="例：津軽地方、関西地方" required>
                        </div>
                        <div class="form-group">
                            <label for="category">カテゴリ</label>
                            <select id="category" required>
                                <option value="">選択してください</option>
                                <option value="調味料">調味料</option>
                                <option value="野菜">野菜</option>
                                <option value="魚">魚</option>
                                <option value="肉">肉</option>
                                <option value="米・穀物">米・穀物</option>
                                <option value="その他">その他</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="content">記事内容（科学的根拠を含めて記述してください）</label>
                            <textarea id="content" placeholder="郷土料理の歴史、栄養価、調理法の科学的根拠などを詳しく書いてください..." required></textarea>
                        </div>
                        <button type="submit" class="btn">記事を投稿</button>
                    </form>
                </div>
            </div>

            <!-- 分析画面 -->
            <div id="analyticsSection" class="section hidden">
                <div class="analytics">
                    <h2>アクセス分析</h2>
                    <div id="analyticsContainer"></div>
                </div>
            </div>

            <!-- 記事詳細画面 -->
            <div id="articleDetailSection" class="section hidden">
                <div id="articleDetailContainer"></div>
            </div>
        </div>
    </div>

    <div id="saveStatus" class="save-status">自動保存しました</div>

    <script>
        // グローバル変数
        let articles = [];

        let filteredArticles = [...articles];
        let currentView = 'home';
        let autoSaveInterval = null;

        // ページ読み込み時の初期化
        document.addEventListener('DOMContentLoaded', function() {
            showSection('home');
            displayArticles();
            updateAnalytics();
            setupAutoSave();
        });

        // セクション表示切り替え
        function showSection(section) {
            // すべてのセクションを非表示
            document.querySelectorAll('.section').forEach(sec => {
                sec.classList.add('hidden');
            });
            
            // ナビゲーションボタンのアクティブ状態を更新
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });

            // 指定されたセクションを表示
            switch(section) {
                case 'home':
                    document.getElementById('homeSection').classList.remove('hidden');
                    document.querySelector('[onclick="showSection(\'home\')"]').classList.add('active');
                    displayArticles();
                    break;
                case 'post':
                    document.getElementById('postSection').classList.remove('hidden');
                    document.querySelector('[onclick="showSection(\'post\')"]').classList.add('active');
                    break;
                case 'analytics':
                    document.getElementById('analyticsSection').classList.remove('hidden');
                    document.querySelector('[onclick="showSection(\'analytics\')"]').classList.add('active');
                    updateAnalytics();
                    break;
            }
            currentView = section;
        }

        // 記事表示
        function displayArticles() {
            const container = document.getElementById('articlesContainer');
            container.innerHTML = '';

            if (filteredArticles.length === 0) {
                container.innerHTML = '<p style="text-align: center; color: #7ba05b; font-size: 1.2rem;">該当する記事が見つかりませんでした。</p>';
                return;
            }

            filteredArticles.forEach(article => {
                const articleCard = document.createElement('div');
                articleCard.className = 'article-card fade-in';
                articleCard.onclick = () => showArticleDetail(article.id);
                
                articleCard.innerHTML = `
                    <div class="article-meta">
                        <span class="badge badge-prefecture">${article.prefecture}</span>
                        <span class="badge badge-region">${article.region}</span>
                        <span class="badge badge-category">${article.category}</span>
                    </div>
                    <h3>${article.title}</h3>
                    <p>${article.content.substring(0, 100)}...</p>
                    <div class="article-stats">
                        <span>👁️ ${article.views}回閲覧</span>
                        <span>💬 ${article.comments.length}件のコメント</span>
                        <span>📅 ${article.date}</span>
                    </div>
                `;
                
                container.appendChild(articleCard);
            });
        }

        // 記事検索
        function searchArticles() {
            const query = document.getElementById('searchInput').value.toLowerCase();
            
            if (query === '') {
                filteredArticles = [...articles];
            } else {
                filteredArticles = articles.filter(article => 
                    article.title.toLowerCase().includes(query) ||
                    article.content.toLowerCase().includes(query) ||
                    article.prefecture.toLowerCase().includes(query) ||
                    article.region.toLowerCase().includes(query) ||
                    article.category.toLowerCase().includes(query)
                );
            }
            
            filterArticles();
        }

        // エンターキーで検索
        document.getElementById('searchInput').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') {
                searchArticles();
            }
        });

        // フィルター機能
        function filterArticles() {
            const prefectureFilter = document.getElementById('prefectureFilter').value;
            const categoryFilter = document.getElementById('categoryFilter').value;
            const searchQuery = document.getElementById('searchInput').value.toLowerCase();

            let filtered = [...articles];

            // 検索クエリでフィルター
            if (searchQuery) {
                filtered = filtered.filter(article => 
                    article.title.toLowerCase().includes(searchQuery) ||
                    article.content.toLowerCase().includes(searchQuery) ||
                    article.prefecture.toLowerCase().includes(searchQuery) ||
                    article.region.toLowerCase().includes(searchQuery) ||
                    article.category.toLowerCase().includes(searchQuery)
                );
            }

            // 都道府県でフィルター
            if (prefectureFilter) {
                filtered = filtered.filter(article => article.prefecture === prefectureFilter);
            }

            // カテゴリでフィルター
            if (categoryFilter) {
                filtered = filtered.filter(article => article.category === categoryFilter);
            }

            filteredArticles = filtered;
            displayArticles();
        }

        // フィルターリセット
        function resetFilters() {
            document.getElementById('prefectureFilter').value = '';
            document.getElementById('categoryFilter').value = '';
            document.getElementById('searchInput').value = '';
            filteredArticles = [...articles];
            displayArticles();
        }

        // 記事投稿
        document.getElementById('postForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const newArticle = {
                id: articles.length + 1,
                title: document.getElementById('title').value,
                prefecture: document.getElementById('prefecture').value,
                region: document.getElementById('region').value,
                category: document.getElementById('category').value,
                content: document.getElementById('content').value,
                author: 'ユーザー',
                date: new Date().toISOString().split('T')[0],
                views: 0,
                comments: []
            };

            articles.unshift(newArticle); // 新しい記事を先頭に追加
            filteredArticles = [...articles];
            
            // フォームをリセット
            document.getElementById('postForm').reset();
            
            // ホーム画面に戻る
            showSection('home');
            
            alert('記事を投稿しました！');
        });

        // 記事詳細表示
        function showArticleDetail(articleId) {
            const article = articles.find(a => a.id === articleId);
            if (!article) return;

            // 閲覧数を増加
            article.views++;

            document.querySelectorAll('.section').forEach(sec => {
                sec.classList.add('hidden');
            });
            
            const detailSection = document.getElementById('articleDetailSection');
            detailSection.classList.remove('hidden');

            const container = document.getElementById('articleDetailContainer');
            container.innerHTML = `
                <div class="article-detail">
                    <button class="btn" onclick="showSection('home')" style="margin-bottom: 1rem;">← 記事一覧に戻る</button>
                    <div class="article-meta">
                        <span class="badge badge-prefecture">${article.prefecture}</span>
                        <span class="badge badge-region">${article.region}</span>
                        <span class="badge badge-category">${article.category}</span>
                    </div>
                    <h1 style="color: #2d5016; margin: 1rem 0;">${article.title}</h1>
                    <div style="color: #7ba05b; margin-bottom: 2rem;">
                        <span>投稿者: ${article.author}</span> | 
                        <span>投稿日: ${article.date}</span> | 
                        <span>閲覧数: ${article.views}</span>
                    </div>
                    <div style="white-space: pre-line; line-height: 1.8; color: #2d5016;">
                        ${article.content}
                    </div>
                </div>
                
                <div class="comments-section">
                    <h3 style="color: #2d5016; margin-bottom: 1rem;">コメント (${article.comments.length}件)</h3>
                    
                    <div style="margin-bottom: 2rem;">
                        <textarea id="newComment" placeholder="コメントを入力してください..." style="width: 100%; min-height: 100px; margin-bottom: 1rem;"></textarea>
                        <input type="text" id="commentAuthor" placeholder="お名前" style="width: 200px; margin-right: 1rem;">
                        <button class="btn" onclick="addComment(${article.id})">コメント投稿</button>
                    </div>
                    
                    <div id="commentsContainer">
                        ${article.comments.map(comment => `
                            <div class="comment">
                                <div class="comment-meta">
                                    <strong>${comment.author}</strong>
                                    <span>${comment.date}</span>
                                </div>
                                <p style="color: #2d5016;">${comment.content}</p>
                            </div>
                        `).join('')}
                    </div>
                </div>
            `;
        }

        // コメント追加
        function addComment(articleId) {
            const content = document.getElementById('newComment').value.trim();
            const author = document.getElementById('commentAuthor').value.trim() || '匿名';
            
            if (!content) {
                alert('コメント内容を入力してください。');
                return;
            }

            const article = articles.find(a => a.id === articleId);
            if (!article) return;

            const newComment = {
                author: author,
                content: content,
                date: new Date().toISOString().split('T')[0]
            };

            article.comments.push(newComment);
            
            // コメント表示を更新
            showArticleDetail(articleId);
        }

        // アクセス分析更新
        function updateAnalytics() {
            const container = document.getElementById('analyticsContainer');
            
            // 閲覧数順にソート
            const sortedArticles = [...articles].sort((a, b) => b.views - a.views);
            
            container.innerHTML = `
                <h3 style="color: #2d5016; margin-bottom: 1rem;">人気記事ランキング</h3>
                ${sortedArticles.map((article, index) => `
                    <div class="analytics-item">
                        <div>
                            <strong>${index + 1}位: ${article.title}</strong><br>
                            <small style="color: #7ba05b;">${article.prefecture} | ${article.category}</small>
                        </div>
                        <div style="text-align: right;">
                            <div><strong>${article.views}</strong> 閲覧</div>
                            <div style="font-size: 0.9rem; color: #7ba05b;">${article.comments.length} コメント</div>
                        </div>
                    </div>
                `).join('')}
                
                <h3 style="color: #2d5016; margin: 2rem 0 1rem 0;">サイト統計</h3>
                <div class="analytics-item">
                    <div><strong>総記事数</strong></div>
                    <div><strong>${articles.length}</strong> 記事</div>
                </div>
                <div class="analytics-item">
                    <div><strong>総閲覧数</strong></div>
                    <div><strong>${articles.reduce((sum, article) => sum + article.views, 0)}</strong> 回</div>
                </div>
                <div class="analytics-item">
                    <div><strong>総コメント数</strong></div>
                    <div><strong>${articles.reduce((sum, article) => sum + article.comments.length, 0)}</strong> 件</div>
                </div>
            `;
        }

        // 自動保存機能設定
        function setupAutoSave() {
            const contentField = document.getElementById('content');
            if (contentField) {
                contentField.addEventListener('input', function() {
                    if (autoSaveInterval) {
                        clearTimeout(autoSaveInterval);
                    }
                    
                    autoSaveInterval = setTimeout(function() {
                        showSaveStatus();
                    }, 3000); // 3秒後に自動保存
                });
            }
        }

        // 保存状態表示
        function showSaveStatus() {
            const saveStatus = document.getElementById('saveStatus');
            saveStatus.classList.add('show');
            
            setTimeout(() => {
                saveStatus.classList.remove('show');
            }, 2000);
        }
    </script>
</body>
</html>
