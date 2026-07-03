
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
    }

    :root {
      --bg-primary: #0F0F0F;
      --bg-secondary: #1C1C1C;
      --bg-tertiary: #2E2E2E;
      --text-primary: #FFFFFF;
      --text-secondary: #AAAAAA;
      --border-color: #2E2E2E;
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
      transition: transform 0.3s;
    }

    .logo {
      font-size: 1.7rem;
      font-weight: 700;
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
      transition: 0.2s;
      cursor: pointer;
      font-size: 0.95rem;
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
    }

    .main-content {
      margin-left: 260px;
      flex: 1;
      height: 100vh;
      overflow-y: auto;
      background-color: #0F0F0F;
      scrollbar-width: thin;
      scrollbar-color: #2E2E2E #0F0F0F;
      padding-bottom: 2rem;
    }

    .stories-container {
      display: flex;
      gap: 1rem;
      padding: 1.5rem 1.5rem 0.5rem;
      overflow-x: auto;
      background: #0F0F0F;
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
    }
    .story-img {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      background: #2E2E2E;
      border: 2px solid #0F0F0F;
      display: flex;
      align-items: center;
      justify-content: center;
      color: white;
      font-size: 1.5rem;
      overflow: hidden;
    }
    .story-img img {
      width: 100%;
      height: 100%;
      object-fit: cover;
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
      background: #1C1C1C;
      border-radius: 1.25rem;
      overflow: hidden;
      box-shadow: 0 4px 15px rgba(0,0,0,0.4);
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
      overflow: hidden;
    }
    .post-avatar img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
    .post-image {
      width: 100%;
      aspect-ratio: 1/1;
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

    .follow-btn {
      background: white;
      color: #0F0F0F;
      border: none;
      padding: 0.4rem 1.2rem;
      border-radius: 2rem;
      font-weight: 600;
      cursor: pointer;
    }
    .following-btn {
      background: #2E2E2E;
      color: white;
    }

    @media (max-width: 768px) {
      .sidebar { transform: translateX(-100%); width: 240px; }
      .main-content { margin-left: 0; }
      .mobile-nav {
        display: flex;
        position: fixed;
        bottom: 0; left: 0; right: 0;
        background: #1C1C1C;
        justify-content: space-around;
        padding: 0.7rem;
        border-top: 1px solid #2E2E2E;
        z-index: 80;
      }
    }
    .mobile-nav { display: none; }
  </style>
</head>
<body>
  <aside class="sidebar" id="sidebar">
    <div class="logo"><i class="fas fa-mustache"></i> Bigode Social</div>
    <nav class="nav-menu">
      <div class="nav-item active" data-view="feed"><i class="fas fa-home"></i> Página Inicial</div>
      <div class="nav-item" data-view="explore"><i class="fas fa-compass"></i> Explorar</div>
      <div class="nav-item" data-view="reels"><i class="fas fa-play-circle"></i> Reels</div>
      <div class="nav-item" data-view="messages"><i class="fas fa-paper-plane"></i> Mensagens</div>
      <div class="nav-item" data-view="profile"><i class="fas fa-user"></i> Perfil</div>
      <div class="nav-item" id="editProfileBtn"><i class="fas fa-user-edit"></i> Editar Perfil</div>
      <div class="nav-item create-btn" id="createPostBtn"><i class="fas fa-plus-circle"></i> Criar publicação</div>
    </nav>
  </aside>

  <main class="main-content" id="mainContent">
    <div class="stories-container">
      <div class="story-item"><div class="story-ring"><div class="story-img" id="myStoryAvatar"><i class="fas fa-user"></i></div></div><span class="story-username">Seu story</span></div>
    </div>
    <div id="feedView" class="feed"></div>
    <div id="exploreView" class="hidden feed" style="display:none; flex-wrap:wrap; gap:0.5rem;"></div>
    <div id="reelsView" class="hidden" style="display:none;">🎬 Reels</div>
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
      // ----- STORAGE KEYS -----
      const PROFILE_KEY = 'bigode_profile';
      const POSTS_KEY = 'bigode_posts';
      const FOLLOWING_KEY = 'bigode_following';

      // ----- DEFAULT PROFILE -----
      const defaultProfile = {
        name: 'Usuário Bigode',
        username: '@bigode_user',
        bio: 'Bem-vindo ao Bigode Social! 🧔',
        link: 'https://bigode.social',
        avatar: '',
        followers: 0,
        following: 0
      };

      // ----- LOAD / SAVE -----
      function loadProfile() {
        return JSON.parse(localStorage.getItem(PROFILE_KEY)) || {...defaultProfile};
      }
      function saveProfile(p) {
        localStorage.setItem(PROFILE_KEY, JSON.stringify(p));
      }
      function loadPosts() {
        return JSON.parse(localStorage.getItem(POSTS_KEY)) || [];
      }
      function savePosts(posts) {
        localStorage.setItem(POSTS_KEY, JSON.stringify(posts));
      }
      function loadFollowing() {
        return JSON.parse(localStorage.getItem(FOLLOWING_KEY)) || [];
      }
      function saveFollowing(list) {
        localStorage.setItem(FOLLOWING_KEY, JSON.stringify(list));
      }

      // ----- SEGUIR / DEIXAR DE SEGUIR -----
      function isFollowing(username) {
        return loadFollowing().includes(username);
      }

      function toggleFollow(username) {
        let following = loadFollowing();
        const profile = loadProfile();
        if (following.includes(username)) {
          following = following.filter(u => u !== username);
          profile.following = Math.max(0, profile.following - 1);
        } else {
          following.push(username);
          profile.following += 1;
        }
        saveFollowing(following);
        saveProfile(profile);
        renderFeed();
        renderProfileView();
      }

      // ----- ADICIONAR POST -----
      function addPost(post) {
        const posts = loadPosts();
        posts.unshift(post);
        savePosts(posts);
        renderFeed();
        renderProfileView();
      }

      // ----- RENDER -----
      const feedView = document.getElementById('feedView');
      const profileView = document.getElementById('profileView');

      function escapeHtml(text) {
        return String(text).replace(/[&<>"]/g, m => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'})[m]);
      }

      function getAvatarHtml(avatarUrl) {
        if (avatarUrl && avatarUrl.trim().length > 0) {
          return `<img src="${escapeHtml(avatarUrl)}" alt="avatar" onerror="this.onerror=null;this.parentElement.innerHTML='<i class=\\'fas fa-user-circle\\'></i>';">`;
        }
        return '<i class="fas fa-user-circle"></i>';
      }

      function renderFeed() {
        const posts = loadPosts();
        const profile = loadProfile();
        if (!posts.length) {
          feedView.innerHTML = '<div style="color:#aaa; text-align:center; padding:2rem;">Nenhuma publicação ainda.</div>';
          return;
        }
        feedView.innerHTML = posts.map(post => {
          const following = isFollowing(post.username);
          const isMe = post.username === profile.username;
          return `
            <div class="post-card">
              <div class="post-header">
                <div class="post-avatar">${getAvatarHtml(post.avatar || '')}</div>
                <div class="post-user-info" style="flex:1;">
                  <div class="post-username">${escapeHtml(post.username)}</div>
                  <div class="post-location">${escapeHtml(post.location || 'Brasil')}</div>
                </div>
                ${isMe ? '' : `<button class="follow-btn ${following ? 'following-btn' : ''}" data-username="${escapeHtml(post.username)}">${following ? 'Seguindo' : 'Seguir'}</button>`}
              </div>
              <div class="post-image"><i class="fas fa-image" style="color:#444;"></i></div>
              <div class="post-actions"><span><i class="far fa-heart"></i><i class="far fa-comment"></i><i class="far fa-paper-plane"></i></span><i class="far fa-bookmark"></i></div>
              <div class="post-likes">${post.likes || 0} curtidas</div>
              <div class="post-caption"><strong>${escapeHtml(post.username)}</strong> ${escapeHtml(post.caption)}</div>
            </div>`;
        }).join('');

        document.querySelectorAll('.follow-btn').forEach(btn => {
          btn.addEventListener('click', (e) => {
            e.stopPropagation();
            const username = btn.dataset.username;
            toggleFollow(username);
          });
        });
      }

      function renderProfileView() {
        const profile = loadProfile();
        const posts = loadPosts();
        const userPosts = posts.filter(p => p.username === profile.username);
        profileView.innerHTML = `
          <div style="background:#2E2E2E; height:150px; border-radius:1rem; margin-bottom:1rem;"></div>
          <div style="width:90px; height:90px; border-radius:50%; margin:-50px auto 0.5rem; border:3px solid #0F0F0F; overflow:hidden; display:flex; align-items:center; justify-content:center; background:#1C1C1C;">
            ${getAvatarHtml(profile.avatar)}
          </div>
          <h2>${escapeHtml(profile.name)}</h2>
          <p style="color:#aaa;">${escapeHtml(profile.username)}</p>
          <p>${escapeHtml(profile.bio)}</p>
          <p><a href="#" style="color:#aaa;">${escapeHtml(profile.link)}</a></p>
          <div style="display:flex; gap:2rem; justify-content:center; margin:1rem;">
            <span><strong>${profile.followers}</strong> seguidores</span>
            <span><strong>${profile.following}</strong> seguindo</span>
          </div>
          <div><strong>Publicações (${userPosts.length})</strong></div>
          <div style="display:flex; flex-wrap:wrap; gap:0.5rem; margin-top:0.5rem;">
            ${userPosts.map(() => `<div style="width:30%; aspect-ratio:1/1; background:#1C1C1C; border-radius:0.5rem; display:flex; align-items:center; justify-content:center;"><i class="fas fa-image"></i></div>`).join('')}
          </div>
        `;
      }

      function updateMyStoryAvatar() {
        const profile = loadProfile();
        const storyDiv = document.getElementById('myStoryAvatar');
        if (storyDiv) {
          storyDiv.innerHTML = getAvatarHtml(profile.avatar);
        }
      }

      // ----- MODAIS -----
      function showCreatePostModal() {
        const overlay = document.createElement('div');
        overlay.className = 'modal-overlay';
        overlay.innerHTML = `
          <div class="modal">
            <h3>Criar publicação</h3>
            <input type="text" id="postCaption" placeholder="Legenda">
            <input type="text" id="postLocation" placeholder="Localização">
            <div style="display:flex; gap:1rem; justify-content:flex-end;">
              <button id="cancelPost">Cancelar</button>
              <button id="publishPost">Publicar</button>
            </div>
          </div>`;
        document.body.appendChild(overlay);
        document.getElementById('cancelPost').onclick = () => overlay.remove();
        document.getElementById('publishPost').onclick = () => {
          const caption = document.getElementById('postCaption').value.trim();
          const location = document.getElementById('postLocation').value.trim();
          if (!caption) return alert('Escreva uma legenda.');
          const profile = loadProfile();
          addPost({
            username: profile.username,
            avatar: profile.avatar,
            caption,
            location: location || 'Brasil',
            likes: Math.floor(Math.random()*50),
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
            <label>Nome</label><input type="text" id="editName" value="${escapeHtml(profile.name)}">
            <label>Usuário</label><input type="text" id="editUsername" value="${escapeHtml(profile.username)}">
            <label>Bio</label><textarea id="editBio" rows="2">${escapeHtml(profile.bio)}</textarea>
            <label>Link</label><input type="text" id="editLink" value="${escapeHtml(profile.link)}">
            <label>Foto de perfil (URL)</label><input type="text" id="editAvatar" value="${escapeHtml(profile.avatar)}" placeholder="https://exemplo.com/foto.jpg">
            <div style="display:flex; gap:1rem; justify-content:flex-end; margin-top:1rem;">
              <button id="cancelEdit">Cancelar</button>
              <button id="saveProfile">Salvar</button>
            </div>
          </div>`;
        document.body.appendChild(overlay);
        document.getElementById('cancelEdit').onclick = () => overlay.remove();
        document.getElementById('saveProfile').onclick = () => {
          const newProfile = {
            ...profile,
            name: document.getElementById('editName').value.trim() || profile.name,
            username: document.getElementById('editUsername').value.trim() || profile.username,
            bio: document.getElementById('editBio').value.trim(),
            link: document.getElementById('editLink').value.trim(),
            avatar: document.getElementById('editAvatar').value.trim()
          };
          saveProfile(newProfile);
          updateMyStoryAvatar();
          renderFeed();
          renderProfileView();
          overlay.remove();
        };
      }

      // ----- NAVEGAÇÃO -----
      function hideAllViews() {
        [feedView, document.getElementById('exploreView'), document.getElementById('reelsView'), profileView, document.getElementById('messagesView')].forEach(v => {
          if (v) { v.style.display = 'none'; v.classList.add('hidden'); }
        });
      }

      function showView(viewId) {
        hideAllViews();
        const map = {
          feed: feedView,
          explore: document.getElementById('exploreView'),
          reels: document.getElementById('reelsView'),
          profile: profileView,
          messages: document.getElementById('messagesView')
        };
        if (map[viewId]) {
          map[viewId].style.display = (viewId==='explore')?'flex':'block';
          map[viewId].classList.remove('hidden');
        }
        document.querySelectorAll('.nav-item[data-view]').forEach(i=>i.classList.remove('active'));
        document.querySelectorAll(`.nav-item[data-view="${viewId}"]`).forEach(i=>i.classList.add('active'));
        if (viewId==='profile') renderProfileView();
      }

      document.querySelectorAll('.nav-item[data-view]').forEach(el => el.addEventListener('click', ()=> showView(el.dataset.view)));
      document.querySelectorAll('.mobile-nav-item[data-view]').forEach(el => el.addEventListener('click', ()=> showView(el.dataset.view)));
      document.getElementById('createPostBtn').addEventListener('click', showCreatePostModal);
      document.getElementById('editProfileBtn').addEventListener('click', showEditProfileModal);

      // search bar
      const searchHtml = document.createElement('div');
      searchHtml.className = 'search-bar';
      searchHtml.innerHTML = '<i class="fas fa-search"></i><input type="text" placeholder="Pesquisar...">';
      document.getElementById('mainContent').insertBefore(searchHtml, document.getElementById('mainContent').firstChild);

      // init
      updateMyStoryAvatar();
      renderFeed();
      showView('feed');
    })();
  </script>
</body>
</html>
