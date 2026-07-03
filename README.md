<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes, viewport-fit=cover">
  <title>Bigodes777 • Banco Digital Fictício (Demonstração)</title>
  <!-- Font Awesome 6 -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <!-- Google Fonts Inter -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
  <!-- ApexCharts para gráficos -->
  <script src="https://cdn.jsdelivr.net/npm/apexcharts"></script>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background: #0a0a0a;
      color: #f5f5f5;
      min-height: 100vh;
      transition: background 0.3s, color 0.3s;
    }

    :root {
      --roxo: #820AD1;
      --roxo-hover: #6f0ab5;
      --bg-dark: #0a0a0a;
      --card-dark: #1a1a1a;
      --border-dark: #2a2a2a;
      --text-light: #f5f5f5;
      --text-muted: #a0a0a0;
      --white: #ffffff;
    }

    body.light-mode {
      background: #f2f2f2;
      color: #1a1a1a;
      --bg-dark: #ffffff;
      --card-dark: #ffffff;
      --border-dark: #e0e0e0;
      --text-light: #1a1a1a;
      --text-muted: #666;
    }

    .container {
      max-width: 1200px;
      margin: 0 auto;
      padding: 1rem;
    }

    /* Aviso global */
    .global-warning {
      background: #820AD1;
      color: white;
      text-align: center;
      padding: 0.5rem 1rem;
      font-size: 0.8rem;
      font-weight: 500;
      position: sticky;
      top: 0;
      z-index: 1000;
    }

    /* Navegação */
    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1rem 2rem;
      background: var(--card-dark);
      border-bottom: 1px solid var(--border-dark);
    }
    .logo {
      font-size: 1.8rem;
      font-weight: 700;
      color: var(--roxo);
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }
    .nav-btns {
      display: flex;
      gap: 1rem;
    }
    .btn {
      padding: 0.7rem 1.5rem;
      border-radius: 2rem;
      font-weight: 600;
      cursor: pointer;
      border: none;
      font-family: inherit;
      transition: all 0.2s;
      font-size: 0.9rem;
    }
    .btn-primary {
      background: var(--roxo);
      color: white;
    }
    .btn-primary:hover {
      background: var(--roxo-hover);
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(130,10,209,0.4);
    }
    .btn-outline {
      background: transparent;
      color: var(--roxo);
      border: 2px solid var(--roxo);
    }
    .btn-outline:hover {
      background: var(--roxo);
      color: white;
    }
    .btn-danger {
      background: #e74c3c;
      color: white;
    }

    /* Cards */
    .card {
      background: var(--card-dark);
      border-radius: 1.5rem;
      padding: 2rem;
      border: 1px solid var(--border-dark);
      box-shadow: 0 10px 30px rgba(0,0,0,0.3);
      transition: transform 0.2s;
    }
    .card:hover {
      transform: translateY(-3px);
    }

    /* Landing */
    .hero {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 2rem;
      padding: 3rem 0;
    }
    .hero-text h1 {
      font-size: 3rem;
      font-weight: 700;
      color: var(--roxo);
    }
    .hero-text p {
      font-size: 1.2rem;
      color: var(--text-muted);
      margin: 1rem 0;
    }
    .mockup-phone {
      background: #1a1a1a;
      border-radius: 2rem;
      padding: 1.5rem;
      border: 2px solid #2a2a2a;
      width: 280px;
      text-align: center;
    }
    .mockup-screen {
      background: #0a0a0a;
      border-radius: 1rem;
      padding: 2rem;
      color: var(--roxo);
    }

    /* Grid features */
    .features-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.5rem;
      margin: 2rem 0;
    }

    /* Dashboard layout */
    .dashboard {
      display: flex;
      gap: 1.5rem;
      flex-wrap: wrap;
    }
    .sidebar-menu {
      width: 240px;
      background: var(--card-dark);
      border-radius: 1.5rem;
      padding: 1.5rem;
      border: 1px solid var(--border-dark);
    }
    .sidebar-menu .menu-item {
      padding: 0.8rem 1rem;
      border-radius: 1rem;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 0.8rem;
      margin-bottom: 0.3rem;
      transition: 0.2s;
    }
    .menu-item:hover, .menu-item.active {
      background: var(--roxo);
      color: white;
    }
    .main-panel {
      flex: 1;
      min-width: 300px;
    }

    .virtual-card {
      background: linear-gradient(135deg, #1a1a1a, #2a2a2a);
      border-radius: 1.5rem;
      padding: 2rem;
      color: white;
      border: 1px solid var(--roxo);
    }

    .balance-display {
      font-size: 2.5rem;
      font-weight: 700;
      color: var(--roxo);
    }

    /* Formulários */
    .form-group {
      margin-bottom: 1.2rem;
    }
    .form-group label {
      display: block;
      margin-bottom: 0.3rem;
      font-weight: 500;
    }
    .form-group input, .form-group select {
      width: 100%;
      padding: 0.9rem 1rem;
      background: #0a0a0a;
      border: 1px solid var(--border-dark);
      border-radius: 0.8rem;
      color: var(--text-light);
      font-family: inherit;
      font-size: 1rem;
    }

    .hidden {
      display: none !important;
    }

    .fade-in {
      animation: fadeIn 0.4s ease;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @media (max-width: 768px) {
      .hero { flex-direction: column; text-align: center; }
      .dashboard { flex-direction: column; }
      .sidebar-menu { width: 100%; display: flex; flex-wrap: wrap; gap: 0.5rem; }
    }

    .chart-container {
      background: var(--card-dark);
      border-radius: 1.5rem;
      padding: 1rem;
      margin: 1rem 0;
    }
  </style>
</head>
<body>
  <div class="global-warning">
    ⚠️ Este sistema é apenas uma demonstração ilustrativa. Nenhum saldo representa dinheiro real e nenhuma operação possui valor financeiro.
  </div>

  <div id="app">
    <!-- Landing Page -->
    <div id="landingPage" class="fade-in">
      <nav class="navbar">
        <div class="logo"><i class="fas fa-shield-alt"></i> Bigodes777</div>
        <div class="nav-btns">
          <button class="btn btn-outline" onclick="navigateTo('login')">Entrar</button>
          <button class="btn btn-primary" onclick="navigateTo('register')">Criar Conta</button>
        </div>
      </nav>
      <div class="container">
        <div class="hero">
          <div class="hero-text">
            <h1>Bigodes777</h1>
            <p>O banco digital do futuro. Moderno, seguro e totalmente fictício para demonstração.</p>
            <button class="btn btn-primary" onclick="navigateTo('register')">Abra sua conta grátis</button>
          </div>
          <div class="mockup-phone">
            <div class="mockup-screen">
              <i class="fas fa-mobile-alt" style="font-size:3rem;"></i>
              <p style="margin-top:0.5rem;">Painel Bigodes777</p>
            </div>
          </div>
        </div>
        <div class="features-grid">
          <div class="card"><i class="fas fa-bolt" style="color:var(--roxo); font-size:2rem;"></i><h3>Rápido</h3><p>Transações simuladas instantâneas.</p></div>
          <div class="card"><i class="fas fa-lock" style="color:var(--roxo); font-size:2rem;"></i><h3>Seguro</h3><p>Criptografia fictícia de ponta.</p></div>
          <div class="card"><i class="fas fa-chart-line" style="color:var(--roxo); font-size:2rem;"></i><h3>Investimentos</h3><p>Simulador de operações.</p></div>
        </div>
        <footer style="text-align:center; padding:2rem; color:var(--text-muted);">© Bigodes777 • Demonstração ilustrativa</footer>
      </div>
    </div>

    <!-- Register -->
    <div id="registerPage" class="hidden fade-in container" style="max-width:450px; margin-top:3rem;">
      <div class="card">
        <h2 style="color:var(--roxo);">Criar Conta</h2>
        <div class="form-group"><label>Nome</label><input type="text" id="regName" placeholder="Seu nome"></div>
        <div class="form-group"><label>Usuário</label><input type="text" id="regUser" placeholder="Escolha um usuário"></div>
        <div class="form-group"><label>Email</label><input type="email" id="regEmail" placeholder="email@exemplo.com"></div>
        <div class="form-group"><label>Senha</label><input type="password" id="regPass"></div>
        <div class="form-group"><label>Confirmar Senha</label><input type="password" id="regConfirmPass"></div>
        <button class="btn btn-primary" style="width:100%;" onclick="register()">Criar Conta</button>
        <p style="margin-top:1rem;"><a href="#" onclick="navigateTo('login')" style="color:var(--roxo);">Já tem conta? Entrar</a></p>
      </div>
    </div>

    <!-- Login -->
    <div id="loginPage" class="hidden fade-in container" style="max-width:450px; margin-top:3rem;">
      <div class="card">
        <h2 style="color:var(--roxo);">Entrar</h2>
        <div class="form-group"><label>Usuário ou Email</label><input type="text" id="loginIdentifier"></div>
        <div class="form-group"><label>Senha</label><input type="password" id="loginPass"></div>
        <button class="btn btn-primary" style="width:100%;" onclick="login()">Entrar</button>
        <p style="margin-top:1rem;"><a href="#" onclick="navigateTo('register')" style="color:var(--roxo);">Criar conta</a></p>
      </div>
    </div>

    <!-- Dashboard -->
    <div id="dashboardPage" class="hidden fade-in container">
      <nav class="navbar">
        <div class="logo"><i class="fas fa-shield-alt"></i> Bigodes777</div>
        <div><span id="dashUserName"></span> <button class="btn btn-outline" onclick="logout()">Sair</button></div>
      </nav>
      <div class="dashboard" style="margin-top:1rem;">
        <div class="sidebar-menu" id="sidebarMenu">
          <div class="menu-item active" data-panel="inicio"><i class="fas fa-home"></i> Início</div>
          <div class="menu-item" data-panel="carteira"><i class="fas fa-wallet"></i> Carteira</div>
          <div class="menu-item" data-panel="operacoes"><i class="fas fa-chart-bar"></i> Operações</div>
          <div class="menu-item" data-panel="historico"><i class="fas fa-history"></i> Histórico</div>
          <div class="menu-item" data-panel="perfil"><i class="fas fa-user"></i> Perfil</div>
          <div class="menu-item" data-panel="config"><i class="fas fa-cog"></i> Configurações</div>
          <div class="menu-item" data-panel="admin" id="adminMenuBtn" style="display:none;"><i class="fas fa-shield-haltered"></i> Admin</div>
        </div>
        <div class="main-panel" id="panelContent"></div>
      </div>
    </div>
  </div>

  <script>
    // ---------- STORAGE ----------
    const USERS_KEY = 'bigodes777_users';
    const CURRENT_USER_KEY = 'bigodes777_current';
    const HISTORY_KEY = 'bigodes777_history';

    function getUsers() { return JSON.parse(localStorage.getItem(USERS_KEY)) || []; }
    function saveUsers(users) { localStorage.setItem(USERS_KEY, JSON.stringify(users)); }
    function getCurrentUser() { return JSON.parse(localStorage.getItem(CURRENT_USER_KEY)); }
    function saveCurrentUser(user) { localStorage.setItem(CURRENT_USER_KEY, JSON.stringify(user)); }
    function getHistory() { return JSON.parse(localStorage.getItem(HISTORY_KEY)) || []; }
    function saveHistory(h) { localStorage.setItem(HISTORY_KEY, JSON.stringify(h)); }

    // Admin padrão
    if (!getUsers().some(u => u.role === 'admin')) {
      const users = getUsers();
      users.push({
        id: Date.now(),
        name: 'Administrador',
        username: 'admin',
        email: 'admin@bigodes777.com',
        password: 'admin123',
        role: 'admin',
        balance: 0,
        avatar: '',
        blocked: false
      });
      saveUsers(users);
    }

    // ---------- NAVEGAÇÃO ----------
    function navigateTo(page) {
      document.querySelectorAll('#app > div').forEach(d => d.classList.add('hidden'));
      if (page === 'landing') document.getElementById('landingPage').classList.remove('hidden');
      else if (page === 'register') document.getElementById('registerPage').classList.remove('hidden');
      else if (page === 'login') document.getElementById('loginPage').classList.remove('hidden');
      else if (page === 'dashboard') {
        document.getElementById('dashboardPage').classList.remove('hidden');
        const user = getCurrentUser();
        if (user) {
          document.getElementById('dashUserName').innerText = user.name;
          document.getElementById('adminMenuBtn').style.display = (user.role === 'admin') ? 'flex' : 'none';
        }
        renderPanel('inicio');
      }
    }

    // ---------- REGISTRO ----------
    function register() {
      const name = document.getElementById('regName').value.trim();
      const username = document.getElementById('regUser').value.trim();
      const email = document.getElementById('regEmail').value.trim();
      const pass = document.getElementById('regPass').value;
      const confirm = document.getElementById('regConfirmPass').value;
      if (!name || !username || !email || !pass) return alert('Preencha todos os campos.');
      if (pass !== confirm) return alert('Senhas não conferem.');
      const users = getUsers();
      if (users.find(u => u.username === username || u.email === email)) return alert('Usuário ou email já existe.');
      const newUser = {
        id: Date.now(),
        name, username, email, password: pass,
        role: 'user', balance: 0, avatar: '', blocked: false
      };
      users.push(newUser);
      saveUsers(users);
      alert('Conta criada! Saldo fictício: R$ 0,00');
      navigateTo('login');
    }

    // ---------- LOGIN ----------
    function login() {
      const identifier = document.getElementById('loginIdentifier').value.trim();
      const pass = document.getElementById('loginPass').value;
      const users = getUsers();
      const user = users.find(u => (u.username === identifier || u.email === identifier) && u.password === pass);
      if (!user) return alert('Credenciais inválidas.');
      if (user.blocked) return alert('Usuário bloqueado.');
      saveCurrentUser(user);
      navigateTo('dashboard');
    }

    function logout() {
      localStorage.removeItem(CURRENT_USER_KEY);
      navigateTo('landing');
    }

    // ---------- PAINÉIS ----------
    function renderPanel(panelName) {
      const user = getCurrentUser();
      if (!user) return;
      const content = document.getElementById('panelContent');
      document.querySelectorAll('.menu-item').forEach(m => m.classList.remove('active'));
      document.querySelector(`.menu-item[data-panel="${panelName}"]`)?.classList.add('active');

      switch(panelName) {
        case 'inicio': renderInicio(content, user); break;
        case 'carteira': renderCarteira(content, user); break;
        case 'operacoes': renderOperacoes(content); break;
        case 'historico': renderHistorico(content); break;
        case 'perfil': renderPerfil(content, user); break;
        case 'config': renderConfig(content); break;
        case 'admin': if(user.role==='admin') renderAdmin(content); break;
      }
    }

    function renderInicio(content, user) {
      content.innerHTML = `
        <div class="card fade-in">
          <h2>Bem-vindo ao Bigodes777, ${user.name}!</h2>
          <p>Saldo fictício: <span class="balance-display">R$ ${user.balance.toFixed(2)}</span></p>
          <p style="color:var(--text-muted);">Último acesso: ${new Date().toLocaleString()}</p>
          <div class="virtual-card" style="margin-top:1rem;">
            <p>💳 Cartão Virtual Bigodes777</p>
            <p>**** **** **** 7777</p>
            <p>Válido até 12/28</p>
          </div>
          <p style="font-size:0.8rem; color:var(--text-muted); margin-top:1rem;">Saldo fictício para demonstração.</p>
        </div>`;
    }

    function renderCarteira(content, user) {
      content.innerHTML = `<div class="card"><h2>Carteira Bigodes777</h2><p>Saldo: R$ ${user.balance.toFixed(2)}</p><p>Nenhuma transação real.</p></div>`;
    }

    function renderOperacoes(content) {
      content.innerHTML = `
        <div class="card fade-in">
          <h2>Operações Simuladas Bigodes777</h2>
          <p style="color:var(--text-muted);">Simulador de negociação fictício.</p>
          <div class="form-group"><label>Ativo Fictício</label><select id="assetSelect"><option>CRZ/USD</option><option>TECH100</option><option>FUTURE-X</option><option>DIGITAL GOLD</option></select></div>
          <div class="form-group"><label>Tempo</label><select id="timeSelect"><option>30 segundos</option><option>1 minuto</option><option>5 minutos</option></select></div>
          <button class="btn btn-primary" onclick="simulateTrade('alta')">📈 Simular Alta</button>
          <button class="btn btn-danger" onclick="simulateTrade('baixa')">📉 Simular Baixa</button>
          <div id="tradeResult" style="margin-top:1rem;"></div>
          <div class="chart-container" id="chartOperacoes"></div>
        </div>`;
      renderChart();
    }

    let tradeChart;
    function renderChart() {
      if (tradeChart) tradeChart.destroy();
      const options = {
        series: [{ data: generateCandles(20) }],
        chart: { type: 'candlestick', height: 300, background: '#1a1a1a', foreColor: '#f5f5f5' },
        xaxis: { labels: { show: false } },
        yaxis: { labels: { style: { colors: '#aaa' } } },
        plotOptions: { candlestick: { colors: { upward: '#00c853', downward: '#e74c3c' } } },
        tooltip: { enabled: false }
      };
      tradeChart = new ApexCharts(document.querySelector("#chartOperacoes"), options);
      tradeChart.render();
    }
    function generateCandles(count) {
      let data = [], price = 100;
      for (let i = 0; i < count; i++) {
        const open = price;
        const close = open + (Math.random() * 10 - 5);
        const high = Math.max(open, close) + Math.random() * 3;
        const low = Math.min(open, close) - Math.random() * 3;
        data.push({ x: i, y: [open.toFixed(2), high.toFixed(2), low.toFixed(2), close.toFixed(2)] });
        price = close;
      }
      return data;
    }
    function simulateTrade(direction) {
      const asset = document.getElementById('assetSelect').value;
      const result = Math.random() > 0.5 ? 'Acertou' : 'Errou';
      document.getElementById('tradeResult').innerHTML = `<strong>${direction.toUpperCase()}</strong> em ${asset}: ${result}`;
      const history = getHistory();
      history.push({ time: new Date().toLocaleString(), asset, direction, result });
      saveHistory(history);
    }

    function renderHistorico(content) {
      const history = getHistory();
      content.innerHTML = `<div class="card"><h2>Histórico Bigodes777</h2>${history.length===0?'<p>Nenhuma operação.</p>': history.map(h=>`<p>${h.time} - ${h.asset} ${h.direction} → ${h.result}</p>`).join('')}</div>`;
    }

    function renderPerfil(content, user) {
      content.innerHTML = `
        <div class="card">
          <h2>Editar Perfil</h2>
          <div class="form-group"><label>Nome</label><input type="text" id="editName" value="${user.name}"></div>
          <div class="form-group"><label>Email</label><input type="email" id="editEmail" value="${user.email}"></div>
          <div class="form-group"><label>Nova Senha</label><input type="password" id="editPass"></div>
          <button class="btn btn-primary" onclick="updateProfile()">Salvar</button>
        </div>`;
    }
    function updateProfile() {
      const user = getCurrentUser();
      const users = getUsers();
      const idx = users.findIndex(u => u.id === user.id);
      if (idx !== -1) {
        users[idx].name = document.getElementById('editName').value || user.name;
        users[idx].email = document.getElementById('editEmail').value || user.email;
        const newPass = document.getElementById('editPass').value;
        if (newPass) users[idx].password = newPass;
        saveUsers(users);
        saveCurrentUser(users[idx]);
        alert('Perfil atualizado.');
        renderPanel('perfil');
      }
    }

    function renderConfig(content) {
      content.innerHTML = `
        <div class="card">
          <h2>Configurações</h2>
          <button class="btn btn-outline" onclick="toggleTheme()">Alternar Tema</button>
        </div>`;
    }
    function toggleTheme() {
      document.body.classList.toggle('light-mode');
    }

    function renderAdmin(content) {
      const users = getUsers().filter(u => u.role !== 'admin');
      content.innerHTML = `
        <div class="card"><h2>Painel Admin Bigodes777</h2>
        ${users.map(u => `
          <div style="border-bottom:1px solid var(--border-dark); padding:0.5rem 0;">
            <strong>${u.name}</strong> (@${u.username}) Saldo: R$${u.balance.toFixed(2)} ${u.blocked?'🚫 Bloqueado':''}
            <button class="btn btn-outline" onclick="adminAddBalance(${u.id})">+100</button>
            <button class="btn btn-outline" onclick="adminRemoveBalance(${u.id})">-100</button>
            <button class="btn btn-outline" onclick="adminResetBalance(${u.id})">Reset</button>
            <button class="btn btn-outline" onclick="adminToggleBlock(${u.id})">${u.blocked?'Desbloquear':'Bloquear'}</button>
            <button class="btn btn-danger" onclick="adminDeleteUser(${u.id})">Excluir</button>
          </div>`).join('')}
        </div>`;
    }

    window.adminAddBalance = (id) => { modifyBalance(id, 100); };
    window.adminRemoveBalance = (id) => { modifyBalance(id, -100); };
    window.adminResetBalance = (id) => { setBalance(id, 0); };
    function modifyBalance(id, amount) {
      const users = getUsers();
      const u = users.find(u => u.id === id);
      if (u) { u.balance = Math.max(0, u.balance + amount); saveUsers(users); if (getCurrentUser().id === id) saveCurrentUser(u); renderPanel('admin'); }
    }
    function setBalance(id, value) {
      const users = getUsers();
      const u = users.find(u => u.id === id);
      if (u) { u.balance = value; saveUsers(users); renderPanel('admin'); }
    }
    window.adminToggleBlock = (id) => {
      const users = getUsers();
      const u = users.find(u => u.id === id);
      if (u) { u.blocked = !u.blocked; saveUsers(users); renderPanel('admin'); }
    };
    window.adminDeleteUser = (id) => {
      if (confirm('Excluir usuário?')) {
        let users = getUsers();
        users = users.filter(u => u.id !== id);
        saveUsers(users);
        renderPanel('admin');
      }
    };

    // Sidebar menu clicks
    document.getElementById('sidebarMenu').addEventListener('click', (e) => {
      const item = e.target.closest('.menu-item');
      if (item) {
        const panel = item.dataset.panel;
        if (panel) renderPanel(panel);
      }
    });

    // Inicializa landing
    if (getCurrentUser()) navigateTo('dashboard');
    else navigateTo('landing');
  </script>
</body>
</html>
