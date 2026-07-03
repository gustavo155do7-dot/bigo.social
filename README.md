<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes, viewport-fit=cover">
  <title>Bigode Social • Rede Premium</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: #0F0F0F;
      color: #f1f1f1;
      display: flex;
      height: 100vh;
      overflow: hidden;
      transition: background 0.3s ease;
    }

    :root {
      --bg-primary: #0F0F0F;
      --bg-secondary: #1C1C1C;
      --bg-tertiary: #2E2E2E;
      --text-primary: #FFFFFF;
      --text-secondary: #AAAAAA;
      --border-color: #2E2E2E;
      --accent-white: #FFFFFF;
      --hover-bg: #2E2E2E;
      --card-bg: #1C1C1C;
      --shadow: 0 8px 20px rgba(0,0,0,0.5);
      --story-gradient: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888);
    }

    .sidebar {
      width: 260px;
      min-width: 260px;
      height: 100vh;
      background-color: #0F0F0F;
      border-right: 1px solid #2E2E2E;
      display: flex;
      flex-direction: column;
      padding: 1.5rem 1rem;
      position: fixed;
      top: 0;
      left: 0;
      z-index: 50;
      transition: transform 0.3s ease;
    }

    .logo {
      font-size: 1.7rem;
      font-weight: 700;
      letter-spacing: -0.5px;
      margin-bottom: 2rem;
      padding-left: 0.75rem;
      color: white;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .logo i {
      font-size: 2rem;
      background: var(--story-gradient);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .nav-menu {
      display: flex;
      flex-direction: column;
      gap: 0.25rem;
      flex: 1;
    }

    .nav-item {
      display: flex;
      align-items: center;
      gap: 1rem;
      padding: 0.8rem 0.75rem;
      border-radius: 2rem;
      color: #FFFFFF;
      font-weight: 500;
      transition: all 0.2s ease;
      cursor: pointer;
      font-size: 0.95rem;
      white-space: nowrap;
      background: none;
      border: none;
      font-family: inherit;
    }

    .nav-item i {
      font-size: 1.4rem;
      width: 24px;
      text-align: center;
    }

    .nav-item:hover {
      background-color: #1C1C1C;
      color: white;
    }

    .nav-item.active {
      font-weight: 600;
      background-color: #1C1C1C;
    }

    .create-btn {
      background: white;
      color: #0F0F0F;
      font-weight: 600;
      justify-content: center;
      margin-top: 0.5rem;
      border-radius: 2rem;
      padding: 0.9rem;
    }

    .create-btn:hover {
      background: #e0e0e0;
      color: #000;
    }

    .main-content {
      margin-left: 260px;
      flex: 1;
      display: flex;
      flex-direction: column;
      height: 100vh;
      overflow-y: auto;
      background-color: #0F0F0F;
      scrollbar-width: thin;
      scrollbar-color: #2E2E2E #0F0F0F;
      padding-bottom: 2rem;
    }

    .main-content::-webkit-scrollbar {
      width: 6px;
    }
    .main-content::-webkit-scrollbar-track {
      background: #0F0F0F;
    }
    .main-content::-webkit-scrollbar-thumb {
      background: #2E2E2E;
      border-radius: 10px;
    }

    .stories-container {
      display: flex;
      gap: 1rem;
      padding: 1.5rem 1.5rem 0.5rem;
      overflow-x: auto;
      scrollbar-width: none;
      white-space: nowrap;
      background-color: #0F0F0F;
      margin-top: 0.5rem;
    }

    .story-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0.4rem;
      cursor: pointer;
    }

    .story-ring {
      width: 68px;
      height: 68px;
      border-radius: 50%;
      background: var(--story-gradient);
      padding: 2.5px;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.2s;
    }

    .story-ring:hover {
      transform: scale(1.07);
    }

    .story-img {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      background: #1C1C1C;
      border: 2px solid #0F0F0F;
      object-fit: cover;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #2E2E2E;
      color: white;
      font-size: 1.5rem;
    }

    .story-username {
      font-size: 0.75rem;
      color: #ccc;
      max-width: 70px;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .feed {
      max-width: 600px;
      margin: 0 auto;
      padding: 1rem 1rem 2rem;
      display: flex;
      flex-direction: column;
      gap: 1.8rem;
    }

    .post-card {
      background-color: #1C1C1C;
      border-radius: 1.25rem;
      overflow: hidden;
      box-shadow: 0 4px 15px rgba(0,0,0,0.4);
      transition: transform 0.2s;
      border: 1px solid #2E2E2E;
    }

    .post-header {
      display: flex;
      align-items: center;
      padding: 0.8rem 1rem;
      gap: 0.75rem;
    }

    .post-avatar {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: #2E2E2E;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
    }

    .post-user-info {
      flex: 1;
    }
    .post-username {
      font-weight: 600;
      font-size: 0.9rem;
    }
    .post-location {
      font-size: 0.7rem;
      color: #aaa;
    }

    .post-image {
      width: 100%;
      aspect-ratio: 1 / 1;
      background: #2E2E2E;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 2.5rem;
      color: #555;
    }

    .post-actions {
      display: flex;
      justify-content: space-between;
      padding: 0.7rem 1rem;
      font-size: 1.4rem;
    }
    .post-actions i {
      margin-right: 1rem;
      cursor: pointer;
      transition: 0.2s;
    }
    .post-actions i:hover {
      color: #ccc;
    }

    .post-likes {
      padding: 0 1rem 0.5rem;
      font-weight: 600;
      font-size: 0.9rem;
    }
    .post-caption {
      padding: 0 1rem 1rem;
      font-size: 0.9rem;
      color: #ddd;
    }

    .hidden {
      display: none !important;
    }

    .search-bar {
      background: #1C1C1C;
      border: 1px solid #2E2E2E;
      border-radius: 2rem;
      padding: 0.6rem 1rem;
      color: white;
      display: flex;
      align-items: center;
      gap: 0.5rem;
      margin: 0 1rem 1rem;
    }
    .search-bar input {
      background: transparent;
      border: none;
      color: white;
      width: 100%;
      outline: none;
    }

    @media (max-width: 768px) {
      .sidebar {
        transform: translateX(-100%);
        width: 240px;
      }
      .main-content {
        margin-left: 0;
      }
      .mobile-nav {
        display: flex;
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        background: #1C1C1C;
        justify-content: space-around;
        padding: 0.7rem;
        border-top: 1px solid #2E2E2E;
        z-index: 80;
      }
      .feed {
        padding-bottom: 5rem;
      }
    }

    .mobile-nav {
      display: none;
    }

    /* Modal de criação de post e edição de perfil */
    .modal-overlay {
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(0,0,0,0.8);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 200;
    }
    .modal {
      background: #1C1C1C;
      padding: 2rem;
      border-radius: 1.5rem;
      width: 90%;
      max-width: 400px;
      color: white;
      border: 1px solid #2E2E2E;
    }
    .modal input, .modal textarea {
      width: 100%;
      margin: 0.5rem 0 1rem;
      padding: 0.8rem;
      background: #0F0F0F;
      border: 1px solid #2E2E2E;
      border-radius: 0.8rem;
      color: white;
      font-family: inherit;
    }
    .modal button {
      background: white;
      color: #0F0F0F;
      border: none;
      padding: 0.8rem 1.5rem;
      border-radius: 2rem;
      font-weight: 600;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <aside class="sidebar" id="sidebar">
    <div class="logo">
      <i class="fas fa-mustache"></i> Bigode Social
    </div>
    <nav class="nav-menu">
      <div class="nav-item active" data-view="feed"><i class="fas fa-home"></i> Página Inicial</div>
      <div class="nav-item" data-view="explore"><i class="fas fa-compass"></i> Explorar</div>
      <div class="nav-item" data-view="reels"><i class="fas fa-play-circle"></i> Reels</div>
      <div class="nav-item" data-view="stories"><i class="fas fa-circle"></i> Stories</div>
      <div class="nav-item" data-view="messages"><i class="fas fa-paper-plane"></i> Mensagens</div>
      <div class="nav-item"><i class="fas fa-heart"></i> Notificações</div>
      <div class="nav-item" data-view="profile"><i class="fas fa-user"></i> Perfil</div>
      <div class="nav-item" id="editProfileBtn"><i class="fas fa-user-edit"></i> Editar Perfil</div>
      <div class="nav-item create-btn" id="createPostBtn"><i class="fas fa-plus-circle"></i> Criar publicação</div>
    </nav>
  </aside>

  <main class="main-content" id="mainContent">
    <div class="stories-container" id="storiesBar">
      <div class="story-item"><div class="story-ring"><div class="story-img"><i class="fas fa-user"></i></div></div><span class="story-username">Seu story</span></div>
      <div class="story-item"><div class="story-ring"><div class="story-img"><i class="fas fa-user-astronaut"></i></div></div><span class="story-username">astro_</span></div>
    </div>

    <div id="feedView" class="feed"></div>
    <div id="exploreView" class="feed hidden" style="display:none; flex-wrap:wrap; gap:0.5rem; justify-content:center;"></div>
    <div id="reelsView" class="hidden" style="display:none; height:80vh; align-items:center; justify-content:center;">🎬 Reels em breve</div>
    <div id="profileView" class="hidden feed" style="display:none;"></div>
    <div id="messagesView" class="hidden feed" style="display:none;">💬 Mensagens</div>
  </main>

  <div class="mobile-nav">
    <div class="nav-item mobile-nav-item" data-view="feed"><i class="fas fa-home"></i></div>
    <div class="nav-item mobile-nav-item" data-view="explore"><i class="fas fa-compass"></i></div>
    <div class="nav-item mobile-nav-item" data-view="reels"><i class="fas fa-play-circle"></i></div>
    <div class="nav-item mobile-nav-item" data-view="messages"><i class="fas fa-paper-plane"></i></div>
    <div class="nav-item mobile-nav-item" data-view="profile"><i class="fas fa-user"></i></div>
  </div>

  <script>
    (function() {
      // ---------- DADOS PERSISTENTES (localStorage) ----------
      const STORAGE_PROFILE = 'bigode_profile';
      const STORAGE_POSTS = 'bigode_posts';

      // Perfil padrão
      const defaultProfile = {
        name: 'Usuário Bigode',
        username: '@bigode_user',
        bio: 'Bem-vindo ao Bigode Social! ✨',
        link: 'https://bigode.social',
        avatar: '👤',
        followers: 1280,
        following: 340
      };

      // Carrega perfil
      function loadProfile() {
        const saved = localStorage.getItem(STORAGE_PROFILE);
        return saved ? JSON.parse(saved) : { ...defaultProfile };
      }

      function saveProfile(profile) {
        localStorage.setItem(STORAGE_PROFILE, JSON.stringify(profile));
      }

      // Carrega posts
      function loadPosts() {
        const saved = localStorage.getItem(STORAGE_POSTS);
        return saved ? JSON.parse(saved) : [];
      }

      function savePosts(posts) {
        localStorage.setItem(STORAGE_POSTS, JSON.stringify(posts));
      }

      // Adiciona um post e salva
      function addPost(post) {
        const posts = loadPosts();
        posts.unshift(post); // mais recente primeiro
        savePosts(posts);
        renderFeed();
        renderProfileView();
      }

      // ---------- RENDERIZAÇÃO ----------
      const feedView = document.getElementById('feedView');
      const profileView = document.getElementById('profileView');
      const exploreView = document.getElementById('exploreView');

      function renderFeed() {
        const posts = loadPosts();
        if (posts.length === 0) {
          feedView.innerHTML = `<div style="color:#aaa; text-align:center; padding:2rem;">Nenhuma publicação ainda. Crie a primeira!</div>`;
          return;
        }
        feedView.innerHTML = posts.map((post, index) => `
          <div class="post-card">
            <div class="post-header">
              <div class="post-avatar"><i class="fas fa-user-circle"></i></div>
              <div class="post-user-info">
                <div class="post-username">${escapeHtml(post.username || 'bigode_user')}</div>
                <div class="post-location">${escapeHtml(post.location || 'Brasil')}</div>
              </div>
              <i class="fas fa-ellipsis-h"></i>
            </div>
            <div class="post-image"><i class="fas fa-image" style="color:#444;"></i></div>
            <div class="post-actions">
              <span><i class="far fa-heart"></i><i class="far fa-comment"></i><i class="far fa-paper-plane"></i></span>
              <i class="far fa-bookmark"></i>
            </div>
            <div class="post-likes">${post.likes || 0} curtidas</div>
            <div class="post-caption"><strong>${escapeHtml(post.username || 'bigode_user')}</strong> ${escapeHtml(post.caption || '')}</div>
          </div>
        `).join('');
      }

      function renderProfileView() {
        const profile = loadProfile();
        const posts = loadPosts();
        const userPosts = posts.filter(p => p.username === profile.username);
        profileView.innerHTML = `
          <div style="background:#2E2E2E; height:150px; border-radius:1rem; margin-bottom:1rem;"></div>
          <div style="width:90px; height:90px; background:#1C1C1C; border-radius:50%; margin:-50px auto 0.5rem; border:3px solid #0F0F0F; display:flex; align-items:center; justify-content:center; font-size:2.5rem;">${profile.avatar || '👤'}</div>
          <h2>${escapeHtml(profile.name)}</h2>
          <p style="color:#aaa;">${escapeHtml(profile.username)}</p>
          <p>${escapeHtml(profile.bio)}</p>
          <p><a href="#" style="color:#aaa;">${escapeHtml(profile.link)}</a></p>
          <div style="display:flex; gap:2rem; justify-content:center; margin:1rem;">
            <span><strong>${profile.followers}</strong> seguidores</span>
            <span><strong>${profile.following}</strong> seguindo</span>
          </div>
          <div style="margin-top:1rem;"><strong>Publicações (${userPosts.length})</strong></div>
          <div style="display:flex; flex-wrap:wrap; gap:0.5rem; margin-top:0.5rem;">
            ${userPosts.map(() => `<div style="width:30%; aspect-ratio:1/1; background:#1C1C1C; border-radius:0.5rem; display:flex; align-items:center; justify-content:center;"><i class="fas fa-image"></i></div>`).join('')}
          </div>
        `;
      }

      function escapeHtml(text) {
        return String(text).replace(/[&<>"]/g, function(m) {
          if (m === '&') return '&amp;';
          if (m === '<') return '&lt;';
          if (m === '>') return '&gt;';
          if (m === '"') return '&quot;';
          return m;
        });
      }

      // ---------- MODAIS ----------
      function showCreatePostModal() {
        const overlay = document.createElement('div');
        overlay.className = 'modal-overlay';
        overlay.innerHTML = `
          <div class="modal">
            <h3>Criar publicação</h3>
            <input type="text" id="postCaption" placeholder="Legenda" maxlength="200">
            <input type="text" id="postLocation" placeholder="Localização (opcional)">
            <div style="display:flex; gap:1rem; justify-content:flex-end;">
              <button id="cancelPostBtn">Cancelar</button>
              <button id="publishPostBtn">Publicar</button>
            </div>
          </div>
        `;
        document.body.appendChild(overlay);

        document.getElementById('cancelPostBtn').onclick = () => overlay.remove();
        document.getElementById('publishPostBtn').onclick = () => {
          const caption = document.getElementById('postCaption').value.trim();
          const location = document.getElementById('postLocation').value.trim();
          const profile = loadProfile();
          if (!caption) {
            alert('Adicione uma legenda.');
            return;
          }
          addPost({
            username: profile.username,
            caption: caption,
            location: location || 'Brasil',
            likes: Math.floor(Math.random() * 100),
            timestamp: Date.now()
          });
          overlay.remove();
        };
      }

      function showEditProfileModal() {
        const profile = loadProfile();
        const overlay = document.createElement('div');
        overlay.className = 'modal-overlay';
        overlay.innerHTML = `
          <div class="modal">
            <h3>Editar Perfil</h3>
            <label>Nome</label>
            <input type="text" id="editName" value="${escapeHtml(profile.name)}">
            <label>Usuário</label>
            <input type="text" id="editUsername" value="${escapeHtml(profile.username)}">
            <label>Bio</label>
            <textarea id="editBio" rows="2">${escapeHtml(profile.bio)}</textarea>
            <label>Link</label>
            <input type="text" id="editLink" value="${escapeHtml(profile.link)}">
            <label>Avatar (emoji)</label>
            <input type="text" id="editAvatar" value="${escapeHtml(profile.avatar)}" maxlength="2">
            <div style="display:flex; gap:1rem; justify-content:flex-end; margin-top:1rem;">
              <button id="cancelEditBtn">Cancelar</button>
              <button id="saveProfileBtn">Salvar</button>
            </div>
          </div>
        `;
        document.body.appendChild(overlay);

        document.getElementById('cancelEditBtn').onclick = () => overlay.remove();
        document.getElementById('saveProfileBtn').onclick = () => {
          const newProfile = {
            ...profile,
            name: document.getElementById('editName').value.trim() || profile.name,
            username: document.getElementById('editUsername').value.trim() || profile.username,
            bio: document.getElementById('editBio').value.trim(),
            link: document.getElementById('editLink').value.trim(),
            avatar: document.getElementById('editAvatar').value.trim() || '👤'
          };
          saveProfile(newProfile);
          renderProfileView();
          renderFeed(); // atualiza nomes nos posts existentes (mantidos)
          overlay.remove();
        };
      }

      // ---------- NAVEGAÇÃO ----------
      function hideAllViews() {
        [feedView, exploreView, document.getElementById('reelsView'), profileView, document.getElementById('messagesView')].forEach(v => {
          if (v) { v.style.display = 'none'; v.classList.add('hidden'); }
        });
      }

      function showView(viewId) {
        hideAllViews();
        const viewMap = {
          feed: feedView,
          explore: exploreView,
          reels: document.getElementById('reelsView'),
          profile: profileView,
          messages: document.getElementById('messagesView')
        };
        if (viewMap[viewId]) {
          viewMap[viewId].style.display = (viewId === 'explore') ? 'flex' : 'block';
          viewMap[viewId].classList.remove('hidden');
        }
        document.querySelectorAll('.nav-item[data-view]').forEach(i => i.classList.remove('active'));
        document.querySelectorAll(`.nav-item[data-view="${viewId}"]`).forEach(i => i.classList.add('active'));
        document.querySelectorAll('.mobile-nav-item[data-view]').forEach(i => i.classList.remove('active'));
        document.querySelectorAll(`.mobile-nav-item[data-view="${viewId}"]`).forEach(i => i.classList.add('active'));

        if (viewId === 'profile') renderProfileView();
      }

      document.querySelectorAll('.nav-item[data-view]').forEach(item => {
        item.addEventListener('click', (e) => showView(item.dataset.view));
      });
      document.querySelectorAll('.mobile-nav-item[data-view]').forEach(item => {
        item.addEventListener('click', (e) => showView(item.dataset.view));
      });

      document.getElementById('createPostBtn').addEventListener('click', showCreatePostModal);
      document.getElementById('editProfileBtn').addEventListener('click', showEditProfileModal);

      // Inicialização
      renderFeed();
      showView('feed');

      // Barra de pesquisa
      const searchBar = document.createElement('div');
      searchBar.className = 'search-bar';
      searchBar.innerHTML = '<i class="fas fa-search"></i><input type="text" placeholder="Pesquisar usuários, hashtags..." id="searchInput">';
      document.getElementById('mainContent').insertBefore(searchBar, document.getElementById('mainContent').firstChild);
    })();
  </script>
</body>
</html>
