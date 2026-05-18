<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>WARAM | منصة ربح متكاملة</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Tajawal', sans-serif;
            background: #f5f5f5;
            color: #1a1a1a;
            min-height: 100vh;
            overflow-x: hidden;
            transition: background 0.3s, color 0.3s;
        }

        body.dark-mode {
            background: #1a1a2e;
            color: #ffffff;
        }

        body.dark-mode .glass-card {
            background: #252540;
            border-color: #3a3a5a;
        }

        body.dark-mode .grid-icon-item,
        body.dark-mode .vip-card,
        body.dark-mode .stat-card,
        body.dark-mode .profile-action-btn,
        body.dark-mode .task-item,
        body.dark-mode .notification-item,
        body.dark-mode .info-panel {
            background: #2a2a4a;
            border-color: #3a3a5a;
            color: #fff;
        }

        body.dark-mode input, 
        body.dark-mode select {
            background: #2a2a4a;
            border-color: #3a3a5a;
            color: #fff;
        }

        body.dark-mode .main-header {
            background: #1a1a2e;
            border-color: #3a3a5a;
        }

        body.dark-mode .bottom-nav {
            background: #1a1a2e;
            border-color: #3a3a5a;
        }

        body.dark-mode .nav-btn {
            color: #aaa;
        }

        body.dark-mode .nav-btn.active {
            color: #fff;
            background: #3a3a5a;
        }

        body.dark-mode .btn-secondary {
            background: #3a3a5a;
            border-color: #4a4a6a;
            color: #fff;
        }

        body.dark-mode .profile-id {
            background: #2a2a4a;
        }

        .app-wrapper {
            max-width: 500px;
            margin: 0 auto;
            position: relative;
            z-index: 2;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
        }

        .main-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px 20px;
            background: #ffffff;
            border-bottom: 1px solid #e0e0e0;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }

        .logo {
            font-size: 28px;
            font-weight: 800;
            color: #000000;
            letter-spacing: -0.5px;
        }

        body.dark-mode .logo {
            color: #ffffff;
        }

        .header-buttons {
            display: flex;
            gap: 10px;
            align-items: center;
        }

        .theme-toggle, .admin-link {
            background: #f0f0f0;
            border: none;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-decoration: none;
            color: #333;
        }

        .admin-link {
            background: #000;
            color: white;
        }

        body.dark-mode .admin-link {
            background: #fff;
            color: #000;
        }

        body.dark-mode .theme-toggle {
            background: #3a3a5a;
            color: #ffd966;
        }

        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            max-width: 500px;
            margin: 0 auto;
            background: #ffffff;
            display: flex;
            justify-content: space-around;
            padding: 10px 16px 20px;
            border-top: 1px solid #e0e0e0;
            border-radius: 30px 30px 0 0;
            z-index: 1000;
            box-shadow: 0 -2px 10px rgba(0,0,0,0.05);
        }

        .nav-btn {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 5px;
            background: transparent;
            border: none;
            color: #888888;
            font-size: 12px;
            cursor: pointer;
            padding: 6px 12px;
            border-radius: 30px;
            transition: all 0.2s;
        }

        .nav-btn i {
            font-size: 24px;
        }

        .nav-btn.active {
            color: #000000;
            background: #f0f0f0;
        }

        body.dark-mode .nav-btn.active {
            color: #ffffff;
            background: #3a3a5a;
        }

        .content-area {
            flex: 1;
            padding: 20px 16px 90px 16px;
        }

        .glass-card {
            background: #ffffff;
            border-radius: 28px;
            padding: 20px;
            border: 1px solid #e0e0e0;
            margin-bottom: 20px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
        }

        .hero-image {
            width: 100%;
            border-radius: 28px;
            margin-bottom: 20px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }

        .icon-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 14px;
            margin: 20px 0;
        }

        .grid-icon-item {
            background: #f8f8f8;
            padding: 18px 8px;
            border-radius: 24px;
            text-align: center;
            cursor: pointer;
            transition: 0.2s;
            border: 1px solid #e0e0e0;
        }

        .grid-icon-item i {
            font-size: 32px;
            color: #000000;
            margin-bottom: 8px;
            display: block;
        }

        body.dark-mode .grid-icon-item i {
            color: #ffffff;
        }

        .grid-icon-item span {
            font-size: 13px;
            font-weight: 500;
            color: #333;
        }

        body.dark-mode .grid-icon-item span {
            color: #fff;
        }

        .grid-icon-item:active {
            transform: scale(0.96);
            background: #eeeeee;
        }

        .vip-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .vip-card {
            background: #f8f8f8;
            border-radius: 20px;
            padding: 14px;
            border: 1px solid #e0e0e0;
            position: relative;
            text-align: center;
        }

        .vip-card.locked {
            opacity: 0.7;
            position: relative;
            overflow: hidden;
        }

        .big-lock {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 55px;
            color: #000000;
            text-shadow: 0 0 10px rgba(255,255,255,0.8);
            z-index: 10;
            background: rgba(255,255,255,0.8);
            border-radius: 50%;
            padding: 12px;
        }

        body.dark-mode .big-lock {
            background: rgba(0,0,0,0.8);
            color: #fff;
        }

        .vip-card.locked::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(255,255,255,0.6);
            border-radius: 20px;
        }

        body.dark-mode .vip-card.locked::after {
            background: rgba(0,0,0,0.5);
        }

        .profile-avatar {
            text-align: center;
            margin-bottom: 20px;
        }

        .profile-avatar img {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid #000000;
            cursor: pointer;
        }

        body.dark-mode .profile-avatar img {
            border-color: #ffffff;
        }

        .profile-id {
            text-align: center;
            background: #f0f0f0;
            padding: 8px;
            border-radius: 40px;
            margin: 15px 0;
            font-size: 14px;
        }

        .stats-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
            margin: 20px 0;
        }

        .stat-card {
            background: #f8f8f8;
            border-radius: 20px;
            padding: 15px;
            text-align: center;
            border: 1px solid #e0e0e0;
        }

        .stat-card i {
            font-size: 28px;
            color: #000000;
            margin-bottom: 8px;
        }

        body.dark-mode .stat-card i {
            color: #ffffff;
        }

        .stat-value {
            font-size: 22px;
            font-weight: bold;
        }

        .profile-buttons {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-top: 20px;
        }

        .profile-action-btn {
            background: #f8f8f8;
            border: 1px solid #e0e0e0;
            padding: 14px;
            border-radius: 60px;
            text-align: center;
            cursor: pointer;
            transition: 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
        }

        .btn-primary {
            background: #000000;
            border: none;
            padding: 14px;
            border-radius: 60px;
            color: white;
            font-weight: bold;
            cursor: pointer;
            width: 100%;
        }

        body.dark-mode .btn-primary {
            background: #ffffff;
            color: #000000;
        }

        .btn-secondary {
            background: #f0f0f0;
            border: 1px solid #cccccc;
            padding: 12px;
            border-radius: 60px;
            color: #333;
            cursor: pointer;
            width: 100%;
        }

        .info-panel {
            background: #f8f8f8;
            border-radius: 24px;
            padding: 16px;
            margin: 16px 0;
            border-right: 3px solid #000000;
        }

        .copy-btn {
            background: #e0e0e0;
            border: none;
            padding: 6px 16px;
            border-radius: 30px;
            color: #333;
            cursor: pointer;
            margin-top: 8px;
        }

        .task-item {
            background: #f8f8f8;
            border-radius: 20px;
            margin-bottom: 16px;
            overflow: hidden;
            border: 1px solid #e0e0e0;
        }

        video {
            width: 100%;
            max-height: 200px;
        }

        .notification-item {
            background: #f8f8f8;
            border-radius: 16px;
            padding: 14px;
            margin-bottom: 10px;
            border-left: 3px solid #000000;
        }

        .auth-tabs {
            display: flex;
            gap: 10px;
            margin-bottom: 25px;
        }

        .auth-tab {
            flex: 1;
            background: #f0f0f0;
            border: none;
            padding: 12px;
            border-radius: 60px;
            color: #333;
            cursor: pointer;
            font-weight: 500;
        }

        .auth-tab.active {
            background: #000000;
            color: white;
        }

        body.dark-mode .auth-tab.active {
            background: #ffffff;
            color: #000000;
        }

        .auth-panel {
            display: none;
        }

        .auth-panel.active-panel {
            display: block;
        }

        .form-group {
            margin-bottom: 16px;
        }

        .referral-stats {
            background: #f8f8f8;
            border-radius: 20px;
            padding: 16px;
            margin: 12px 0;
            text-align: center;
        }

        .bank-info-card {
            background: linear-gradient(135deg, #f8f8f8, #fff);
            border-radius: 24px;
            padding: 24px;
            text-align: center;
            margin: 20px 0;
            border: 1px solid #e0e0e0;
        }

        body.dark-mode .bank-info-card {
            background: linear-gradient(135deg, #2a2a4a, #252540);
        }

        .bank-icon {
            font-size: 60px;
            margin-bottom: 15px;
        }

        .bank-detail {
            background: #f0f0f0;
            padding: 12px;
            border-radius: 16px;
            margin: 10px 0;
            direction: ltr;
            text-align: left;
        }

        body.dark-mode .bank-detail {
            background: #1a1a3a;
        }

        input, select {
            width: 100%;
            padding: 14px 16px;
            background: #f8f8f8;
            border: 1px solid #e0e0e0;
            border-radius: 60px;
            color: #333;
            font-size: 16px;
        }

        .success-msg {
            background: #d4edda;
            color: #155724;
            padding: 12px;
            border-radius: 12px;
            margin-top: 15px;
            text-align: center;
        }

        .error-msg {
            background: #f8d7da;
            color: #721c24;
            padding: 12px;
            border-radius: 12px;
            margin-top: 15px;
            text-align: center;
        }

        .balance-display {
            background: linear-gradient(135deg, #000, #333);
            color: gold;
            padding: 10px;
            border-radius: 60px;
            text-align: center;
            margin-bottom: 15px;
            font-weight: bold;
        }

        body.dark-mode .balance-display {
            background: linear-gradient(135deg, #fff, #aaa);
            color: #000;
        }
    </style>
</head>
<body>
<div class="app-wrapper" id="app">
    <div class="main-header">
        <div class="logo">⚡ WARAM</div>
        <div class="header-buttons">
            <a href="admin.html" class="admin-link" target="_blank"><i class="fas fa-user-shield"></i></a>
            <button class="theme-toggle" id="themeToggle">🌙</button>
        </div>
    </div>
    <div class="content-area" id="contentArea"></div>
    <div class="bottom-nav" id="bottomNav" style="display: none;"></div>
</div>

<script>
    // Theme Management
    function initTheme() {
        const savedTheme = localStorage.getItem('waram_theme');
        if (savedTheme === 'dark') {
            document.body.classList.add('dark-mode');
            document.getElementById('themeToggle').innerHTML = '☀️';
        } else {
            document.body.classList.remove('dark-mode');
            document.getElementById('themeToggle').innerHTML = '🌙';
        }
    }

    function toggleTheme() {
        if (document.body.classList.contains('dark-mode')) {
            document.body.classList.remove('dark-mode');
            localStorage.setItem('waram_theme', 'light');
            document.getElementById('themeToggle').innerHTML = '🌙';
        } else {
            document.body.classList.add('dark-mode');
            localStorage.setItem('waram_theme', 'dark');
            document.getElementById('themeToggle').innerHTML = '☀️';
        }
    }

    // STORAGE
    let db = {
        users: JSON.parse(localStorage.getItem('waram_users_final')) || [],
        session: localStorage.getItem('waram_session_final') || null,
        notifications: JSON.parse(localStorage.getItem('waram_notifications_final')) || [],
        charges: JSON.parse(localStorage.getItem('waram_charges_final')) || [],
        withdrawals: JSON.parse(localStorage.getItem('waram_withdrawals_final')) || [],
        vipStatus: JSON.parse(localStorage.getItem('waram_vip_status_final')) || {},
        balances: JSON.parse(localStorage.getItem('waram_balances_final')) || {},
        referralsCount: JSON.parse(localStorage.getItem('waram_refcount_final')) || {},
        userReferralCodes: JSON.parse(localStorage.getItem('waram_refcodes_final')) || {},
        bankInfos: JSON.parse(localStorage.getItem('waram_bankinfos_final')) || {},
        taskCompletions: JSON.parse(localStorage.getItem('waram_tasks_final')) || {},
        userAvatars: JSON.parse(localStorage.getItem('waram_avatars_final')) || {}
    };

    function saveDB() {
        localStorage.setItem('waram_users_final', JSON.stringify(db.users));
        localStorage.setItem('waram_session_final', db.session);
        localStorage.setItem('waram_notifications_final', JSON.stringify(db.notifications));
        localStorage.setItem('waram_charges_final', JSON.stringify(db.charges));
        localStorage.setItem('waram_withdrawals_final', JSON.stringify(db.withdrawals));
        localStorage.setItem('waram_vip_status_final', JSON.stringify(db.vipStatus));
        localStorage.setItem('waram_balances_final', JSON.stringify(db.balances));
        localStorage.setItem('waram_refcount_final', JSON.stringify(db.referralsCount));
        localStorage.setItem('waram_refcodes_final', JSON.stringify(db.userReferralCodes));
        localStorage.setItem('waram_bankinfos_final', JSON.stringify(db.bankInfos));
        localStorage.setItem('waram_tasks_final', JSON.stringify(db.taskCompletions));
        localStorage.setItem('waram_avatars_final', JSON.stringify(db.userAvatars));
    }

    function addNotif(userId, title, msg) {
        db.notifications.unshift({ userId, title, msg, time: new Date().toLocaleString('ar-EG') });
        if (db.notifications.length > 100) db.notifications.pop();
        saveDB();
    }

    function generateRefCode(phone) {
        return phone.slice(-4) + Math.random().toString(36).substring(2, 8).toUpperCase();
    }

    function register(phone, refCode, pass, confirm) {
        if (pass !== confirm) return { success: false, msg: "كلمة المرور غير متطابقة" };
        if (db.users.find(u => u.phone === phone)) return { success: false, msg: "رقم الهاتف مسجل" };
        let referrerId = null;
        if (refCode) {
            let refUser = db.users.find(u => u.referralCode === refCode);
            if (refUser) referrerId = refUser.id;
        }
        let newId = Date.now();
        let newRefCode = generateRefCode(phone);
        let newUser = { id: newId, phone, password: pass, referralCode: newRefCode, referredBy: referrerId, createdAt: new Date().toISOString() };
        db.users.push(newUser);
        db.balances[newId] = 0;
        let expire = new Date();
        expire.setDate(expire.getDate() + 4);
        db.vipStatus[newId] = { level: 'trainee', expires: expire.toISOString() };
        db.userReferralCodes[newId] = newRefCode;
        if (referrerId) {
            if (!db.referralsCount[referrerId]) db.referralsCount[referrerId] = { count: 0, earnings: 0 };
            db.referralsCount[referrerId].count++;
            addNotif(referrerId, "إحالة جديدة", `${phone} سجل عبرك`);
        }
        saveDB();
        return { success: true, msg: "تم التسجيل بنجاح", user: newUser };
    }

    function login(phone, pass) {
        let user = db.users.find(u => u.phone === phone && u.password === pass);
        if (user) {
            db.session = user.id;
            saveDB();
            return { success: true, user };
        }
        return { success: false, msg: "بيانات غير صحيحة" };
    }

    function getCurrentUser() {
        if (!db.session) return null;
        return db.users.find(u => u.id === db.session);
    }

    function logout() {
        db.session = null;
        saveDB();
        render();
    }

    const vipPlans = [
        { key: 'trainee', name: 'المتدرب', price: 0, tasks: 2, daily: 5, days: 4, monthly: 20, yearly: 20, locked: false },
        { key: 'vip1', name: 'VIP 1', price: 224, tasks: 2, daily: 8, days: 360, monthly: 240, yearly: 2880, locked: false },
        { key: 'vip2', name: 'VIP 2', price: 820, tasks: 3, daily: 30, days: 360, monthly: 900, yearly: 10800, locked: false },
        { key: 'vip3', name: 'VIP 3', price: 1100, tasks: 4, daily: 40, days: 360, monthly: 1200, yearly: 14400, locked: false },
        { key: 'vip4', name: 'VIP 4', price: 3100, tasks: 5, daily: 110, days: 360, monthly: 3300, yearly: 39600, locked: false },
        { key: 'vip5', name: 'VIP 5', price: 5000, tasks: 10, daily: 200, days: 360, monthly: 6000, yearly: 72000, locked: true },
        { key: 'vip6', name: 'VIP 6', price: 10000, tasks: 20, daily: 400, days: 360, monthly: 12000, yearly: 144000, locked: true },
        { key: 'vip7', name: 'VIP 7', price: 30000, tasks: 30, daily: 1000, days: 360, monthly: 30000, yearly: 360000, locked: true },
        { key: 'vip8', name: 'VIP 8', price: 40000, tasks: 40, daily: 1500, days: 360, monthly: 45000, yearly: 540000, locked: true }
    ];

    const taskVideos = {
        trainee: [{ url: "https://files.catbox.moe/qytxzh.mp4", reward: 2.5 }, { url: "https://files.catbox.moe/veq9z8.mp4", reward: 2.5 }],
        vip1: [{ url: "https://files.catbox.moe/qytxzh.mp4", reward: 4 }, { url: "https://files.catbox.moe/veq9z8.mp4", reward: 4 }],
        vip2: [{ url: "https://files.catbox.moe/qytxzh.mp4", reward: 10 }, { url: "https://files.catbox.moe/veq9z8.mp4", reward: 10 }, { url: "https://files.catbox.moe/veq9z8.mp4", reward: 10 }],
        vip3: [{ url: "https://files.catbox.moe/qytxzh.mp4", reward: 10 }, { url: "https://files.catbox.moe/veq9z8.mp4", reward: 10 }, { url: "https://files.catbox.moe/qytxzh.mp4", reward: 10 }, { url: "https://files.catbox.moe/veq9z8.mp4", reward: 10 }],
        vip4: Array(5).fill({ url: "https://files.catbox.moe/qytxzh.mp4", reward: 22 }),
        vip5: Array(10).fill({ url: "https://files.catbox.moe/veq9z8.mp4", reward: 20 }),
        vip6: Array(20).fill({ url: "https://files.catbox.moe/qytxzh.mp4", reward: 20 }),
        vip7: Array(30).fill({ url: "https://files.catbox.moe/veq9z8.mp4", reward: 20 }),
        vip8: Array(40).fill({ url: "https://files.catbox.moe/qytxzh.mp4", reward: 20 })
    };

    let currentPage = 'home';

    function render() {
        let user = getCurrentUser();
        if (!user) {
            renderAuth();
            document.getElementById('bottomNav').style.display = 'none';
            return;
        }
        document.getElementById('bottomNav').style.display = 'flex';
        renderBottomNav();
        if (currentPage === 'home') renderHome();
        else if (currentPage === 'vip') renderVIP();
        else if (currentPage === 'tasks') renderTasks();
        else if (currentPage === 'referral') renderReferral();
        else if (currentPage === 'profile') renderProfile();
    }

    function renderBottomNav() {
        const nav = document.getElementById('bottomNav');
        nav.innerHTML = `
            <button class="nav-btn ${currentPage === 'home' ? 'active' : ''}" data-page="home"><i class="fas fa-home"></i><span>الرئيسية</span></button>
            <button class="nav-btn ${currentPage === 'vip' ? 'active' : ''}" data-page="vip"><i class="fas fa-crown"></i><span>VIP</span></button>
            <button class="nav-btn ${currentPage === 'tasks' ? 'active' : ''}" data-page="tasks"><i class="fas fa-play-circle"></i><span>المهام</span></button>
            <button class="nav-btn ${currentPage === 'referral' ? 'active' : ''}" data-page="referral"><i class="fas fa-users"></i><span>الإحالة</span></button>
            <button class="nav-btn ${currentPage === 'profile' ? 'active' : ''}" data-page="profile"><i class="fas fa-user"></i><span>الملف</span></button>
        `;
        document.querySelectorAll('.nav-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                currentPage = btn.dataset.page;
                render();
            });
        });
    }

    function renderAuth() {
        const container = document.getElementById('contentArea');
        container.innerHTML = `
            <div class="glass-card">
                <div class="auth-tabs">
                    <button class="auth-tab active" data-tab="login">تسجيل الدخول</button>
                    <button class="auth-tab" data-tab="register">إنشاء حساب</button>
                </div>
                <div id="loginPanel" class="auth-panel active-panel">
                    <div class="form-group"><input type="text" id="loginPhone" placeholder="رقم الهاتف"></div>
                    <div class="form-group"><input type="password" id="loginPass" placeholder="كلمة المرور"></div>
                    <button class="btn-primary" id="doLogin">دخول</button>
                </div>
                <div id="registerPanel" class="auth-panel">
                    <div class="form-group"><input type="text" id="regPhone" placeholder="رقم الهاتف"></div>
                    <div class="form-group"><input type="text" id="regRef" placeholder="رمز الإحالة (اختياري)"></div>
                    <div class="form-group"><input type="password" id="regPass" placeholder="كلمة المرور"></div>
                    <div class="form-group"><input type="password" id="regConfirm" placeholder="تأكيد كلمة المرور"></div>
                    <button class="btn-primary" id="doRegister">تسجيل</button>
                </div>
            </div>
        `;
        document.querySelectorAll('.auth-tab').forEach(tab => {
            tab.addEventListener('click', () => {
                document.querySelectorAll('.auth-tab').forEach(t => t.classList.remove('active'));
                tab.classList.add('active');
                document.getElementById('loginPanel').classList.toggle('active-panel', tab.dataset.tab === 'login');
                document.getElementById('registerPanel').classList.toggle('active-panel', tab.dataset.tab === 'register');
            });
        });
        document.getElementById('doLogin').onclick = () => {
            let res = login(document.getElementById('loginPhone').value, document.getElementById('loginPass').value);
            if (res.success) render();
            else alert(res.msg);
        };
        document.getElementById('doRegister').onclick = () => {
            let res = register(document.getElementById('regPhone').value, document.getElementById('regRef').value, document.getElementById('regPass').value, document.getElementById('regConfirm').value);
            alert(res.msg);
            if (res.success) {
                db.session = res.user.id;
                saveDB();
                render();
            }
        };
    }

    function renderHome() {
        let user = getCurrentUser();
        let balance = db.balances[user.id] || 0;
        let html = `
            <div class="balance-display">
                <i class="fas fa-wallet"></i> رصيدك: ${balance} درهم
            </div>
            <img class="hero-image" src="https://uploads.onecompiler.io/44npw89f7/44nwbb5pz/7226.png">
            <div class="icon-grid">
                <div class="grid-icon-item" data-action="recharge"><i class="fas fa-upload"></i><span>الشحن</span></div>
                <div class="grid-icon-item" data-action="withdraw"><i class="fas fa-download"></i><span>السحب</span></div>
                <div class="grid-icon-item" data-action="notifications"><i class="fas fa-bell"></i><span>الإشعارات</span></div>
                <div class="grid-icon-item" data-action="ads"><i class="fas fa-bullhorn"></i><span>الإعلانات</span></div>
                <div class="grid-icon-item" data-action="salary"><i class="fas fa-chart-line"></i><span>الراتب</span></div>
                <div class="grid-icon-item" data-action="support"><i class="fas fa-headset"></i><span>الدعم</span></div>
            </div>
        `;
        document.getElementById('contentArea').innerHTML = html;
        document.querySelectorAll('.grid-icon-item').forEach(el => {
            el.onclick = () => {
                let action = el.dataset.action;
                if (action === 'recharge') showRecharge();
                else if (action === 'withdraw') showWithdraw();
                else if (action === 'notifications') showNotifications();
                else if (action === 'ads') showAds();
                else if (action === 'salary') showSalary();
                else if (action === 'support') showSupport();
            };
        });
    }

    function showRecharge() {
        let html = `<div class="glass-card"><h3>💰 شحن الرصيد</h3>
        <select id="amountSelect"><option>224 درهم</option><option>820 درهم</option><option>1100 درهم</option><option>3100 درهم</option></select>
        <input type="number" id="customAmount" placeholder="مبلغ آخر"><select id="bankSelect"><option>سياش بنك</option><option>بريد بنك</option><option>التجاري وفا بنك</option><option>البنك الشعبي</option><option>Binance</option></select>
        <button class="btn-primary" id="chooseBankBtn">اختيار البنك</button></div>`;
        document.getElementById('contentArea').innerHTML = html;
        document.getElementById('chooseBankBtn').onclick = () => {
            let bank = document.getElementById('bankSelect').value;
            let amount = document.getElementById('amountSelect').value.split(' ')[0];
            let custom = document.getElementById('customAmount').value;
            let finalAmount = custom || amount;
            showBankInfo(bank, finalAmount);
        };
    }

    function showBankInfo(bank, amount) {
        let bankData = {
            'سياش بنك': { icon: '🏦', name: 'سياش بنك', accountName: 'ISMAIL NINAR', rib: '5284533211029200', details: 'الحساب البنكي لشركة WARAM' },
            'بريد بنك': { icon: '📮', name: 'بريد بنك', accountName: 'AYYOUB ATIER', rib: '10542791', details: 'حساب بريد بنك' },
            'التجاري وفا بنك': { icon: '🏛️', name: 'التجاري وفا بنك', accountName: 'KHALID HASERI', rib: '007218000297130040308412', details: 'الحساب البنكي التجاري' },
            'البنك الشعبي': { icon: '🏢', name: 'البنك الشعبي', accountName: 'MOUSSA KABAR', rib: '2111155714900002', details: 'حساب البنك الشعبي' },
            'Binance': { icon: '₿', name: 'Binance', network: 'BEP20', address: '0xa6f4badd7cc80680826c79c67d19d03d5373deef', details: 'محفظة عملات رقمية' }
        };
        
        let data = bankData[bank];
        let html = `<div class="glass-card">
            <div class="bank-info-card">
                <div class="bank-icon">${data.icon}</div>
                <h2>${data.name}</h2>
                <div class="bank-detail">
                    <strong>الإسم الكامل:</strong><br>${data.accountName || data.network}
                </div>
                <div class="bank-detail">
                    <strong>${data.rib ? 'RIB / رقم الحساب:' : 'عنوان الإيداع:'}</strong><br>${data.rib || data.address}
                    <button class="copy-btn" data-copy="${data.rib || data.address}" style="margin-top:8px;">📋 نسخ</button>
                </div>
                <div class="bank-detail">
                    <small>${data.details}</small>
                </div>
                <div class="form-group"><input type="file" id="proofImg" accept="image/*"></div>
                <div class="form-group"><input type="text" id="fullNameProof" placeholder="الإسم الكامل"></div>
                <button class="btn-primary" id="submitChargeBtn">إرسال طلب الشحن</button>
                <button class="btn-secondary" id="backToRecharge" style="margin-top:10px;">↩️ رجوع</button>
            </div>
        </div>`;
        document.getElementById('contentArea').innerHTML = html;
        
        document.querySelector('.copy-btn')?.addEventListener('click', (e) => {
            navigator.clipboard.writeText(e.target.dataset.copy);
            alert("تم نسخ المعلومات");
        });
        
        document.getElementById('submitChargeBtn').onclick = () => {
            let file = document.getElementById('proofImg').files[0];
            let fullName = document.getElementById('fullNameProof').value;
            if (!file || !fullName) {
                alert("❌ يرجى رفع صورة الإثبات وكتابة الإسم الكامل");
                return;
            }
            let reader = new FileReader();
            reader.onload = (ev) => {
                let newId = Date.now();
                db.charges.push({
                    id: newId,
                    userId: getCurrentUser().id,
                    amount: amount,
                    bank: bank,
                    proof: ev.target.result,
                    fullName: fullName,
                    status: 'pending'
                });
                addNotif(getCurrentUser().id, "💰 طلب شحن", `تم إرسال طلب شحن بمبلغ ${amount} درهم، في انتظار الموافقة`);
                saveDB();
                alert("✅ تم إرسال طلب الشحن بنجاح، سيتم مراجعته من قبل الإدارة");
                render();
            };
            reader.readAsDataURL(file);
        };
        
        document.getElementById('backToRecharge').onclick = () => showRecharge();
    }

    function showWithdraw() {
        let user = getCurrentUser();
        let balance = db.balances[user.id] || 0;
        let html = `<div class="glass-card"><h3>💸 طلب سحب</h3>
        <div class="info-panel" style="text-align:center;">
            <strong>💰 رصيدك الحالي: ${balance} درهم</strong><br>
            <small>الحد الأدنى للسحب: 40 درهم</small>
        </div>
        <div class="form-group"><input id="fullNameW" placeholder="الإسم الكامل"></div>
        <div class="form-group"><input id="accNum" placeholder="رقم الحساب"></div>
        <div class="form-group"><input id="bankNameW" placeholder="إسم البنك"></div>
        <div class="form-group"><input type="number" id="amountW" placeholder="المبلغ المطلوب سحبه"></div>
        <button class="btn-primary" id="submitWBtn">تقديم طلب السحب</button></div>`;
        document.getElementById('contentArea').innerHTML = html;
        
        document.getElementById('submitWBtn').onclick = () => {
            let amount = parseFloat(document.getElementById('amountW').value);
            let fullName = document.getElementById('fullNameW').value;
            let accNum = document.getElementById('accNum').value;
            let bankName = document.getElementById('bankNameW').value;
            
            if (isNaN(amount) || amount < 40) {
                alert("⚠️ الحد الأدنى للسحب هو 40 درهم");
                return;
            }
            if ((db.balances[user.id] || 0) < amount) {
                alert("⚠️ رصيد غير كافٍ للسحب");
                return;
            }
            if (!fullName || !accNum || !bankName) {
                alert("⚠️ يرجى ملء جميع الحقول");
                return;
            }
            
            db.balances[user.id] -= amount;
            db.withdrawals.push({
                id: Date.now(),
                userId: user.id,
                amount: amount,
                fullName: fullName,
                acc: accNum,
                bank: bankName,
                status: 'pending'
            });
            addNotif(user.id, "💸 طلب سحب", `طلب سحب ${amount} درهم جاري المعالجة`);
            saveDB();
            alert("✅ تم تقديم طلب السحب بنجاح، سيتم مراجعته من قبل الإدارة");
            render();
        };
    }

    function showNotifications() { 
        let user = getCurrentUser(); 
        let notifs = db.notifications.filter(n=>n.userId===user.id); 
        document.getElementById('contentArea').innerHTML = `<div class="glass-card"><h3>🔔 الإشعارات</h3>${notifs.map(n=>`<div class="notification-item"><strong>${n.title}</strong><br>${n.msg}<br><small>${n.time}</small></div>`).join('')||'لا توجد إشعارات'}</div>`; 
    }
    
    function showAds() { 
        let txt=''; 
        for(let i=1;i<=30;i++) txt+=`<p>${i}. شركة WARAM هي شركة حديثة لتقديم خدمات رقمية متطورة.</p>`; 
        document.getElementById('contentArea').innerHTML=`<div class="glass-card"><h3>📢 عن الشركة</h3>${txt}</div>`; 
    }
    
    function showSalary() { 
        document.getElementById('contentArea').innerHTML=`<div class="glass-card"><div style="text-align:center"><i class="fas fa-chart-line" style="font-size: 80px; margin-bottom: 20px; display: inline-block;"></i></div><img src="https://uploads.onecompiler.io/44npw89f7/44pja8x58/8205.jpg" style="width:100%;border-radius:24px"></div>`; 
    }
    
    function showSupport() { 
        let html=`<div class="glass-card"><div class="icon-grid" style="grid-template-columns:repeat(2,1fr)">
            <div class="grid-icon-item" data-link="https://t.me/waramsupport"><i class="fab fa-telegram"></i>دعم تيليجرام</div>
            <div class="grid-icon-item" data-link="https://t.me/warampro"><i class="fab fa-telegram"></i>قناة تيليجرام</div>
            <div class="grid-icon-item" data-link="https://t.me/waramgrop"><i class="fab fa-telegram"></i>مجموعة تيليجرام</div>
            <div class="grid-icon-item" data-link="https://whatsapp.com/channel/0029Vb7mOri2f3EI81XkOL13"><i class="fab fa-whatsapp"></i>قناة واتساب</div>
            <div class="grid-icon-item" data-ws="support"><i class="fab fa-whatsapp"></i>دعم وتساب</div>
        </div></div>`; 
        document.getElementById('contentArea').innerHTML=html; 
        document.querySelectorAll('.grid-icon-item').forEach(el=>{ 
            el.onclick=()=>{ 
                if(el.dataset.link) window.open(el.dataset.link,'_blank'); 
                else alert("غير متوفر الآن"); 
            }; 
        }); 
    }

    function renderVIP() {
        let user = getCurrentUser();
        let currentVip = db.vipStatus[user.id]?.level || 'trainee';
        let html = `<div class="glass-card"><h3>👑 باقات VIP</h3><div class="vip-list">`;
        for (let p of vipPlans) {
            let isActive = currentVip === p.key;
            let locked = p.locked;
            html += `<div class="vip-card ${locked ? 'locked' : ''}" style="position:relative;">`;
            if (locked) html += `<div class="big-lock"><i class="fas fa-lock"></i></div>`;
            html += `<div><strong>${p.name}</strong></div><div class="vip-price">${p.price} درهم</div><div>📊 ${p.tasks} مهام</div><div>💰 ${p.daily} درهم/يوم</div><div>📅 ${p.days} يوم</div>`;
            if (!locked && !isActive && p.price > 0) html += `<button class="btn-secondary buyVip" data-key="${p.key}" style="margin-top:10px">شراء</button>`;
            else if (isActive) html += `<span style="color:#000000;display:block;margin-top:8px;font-weight:bold;">✅ مفعل حالياً</span>`;
            else if (p.price === 0 && !isActive) html += `<button class="btn-secondary buyVip" data-key="${p.key}" style="margin-top:10px">تفعيل مجاني</button>`;
            html += `</div>`;
        }
        html += `</div></div>`;
        document.getElementById('contentArea').innerHTML = html;
        document.querySelectorAll('.buyVip').forEach(btn => {
            btn.onclick = () => {
                let key = btn.dataset.key;
                let plan = vipPlans.find(p => p.key === key);
                if (plan.price > (db.balances[user.id] || 0)) { alert("رصيد غير كاف"); return; }
                if (plan.price > 0) db.balances[user.id] -= plan.price;
                let exp = new Date();
                exp.setDate(exp.getDate() + plan.days);
                db.vipStatus[user.id] = { level: key, expires: exp.toISOString() };
                addNotif(user.id, "ترقية VIP", `تم الترقية إلى ${plan.name}`);
                saveDB();
                render();
            };
        });
    }

    function renderTasks() {
        let user = getCurrentUser();
        let vipLevel = db.vipStatus[user.id]?.level || 'trainee';
        let videos = taskVideos[vipLevel] || [];
        let html = `<div class="glass-card"><h3>🎬 مهام ${vipPlans.find(p=>p.key===vipLevel)?.name || vipLevel}</h3>`;
        videos.forEach((vid, idx) => {
            let taskKey = `${user.id}_${vipLevel}_${idx}`;
            let lastDone = db.taskCompletions[taskKey];
            let canClaim = !lastDone || (new Date() - new Date(lastDone) > 24 * 3600 * 1000);
            html += `<div class="task-item"><video controls src="${vid.url}"></video><div style="padding:12px;display:flex;justify-content:space-between"><span>💰 ${vid.reward} درهم</span>${canClaim ? `<button class="btn-secondary claimTask" data-idx="${idx}" data-reward="${vid.reward}">استلام</button>` : '<span style="color:gray;">✅ تم اليوم</span>'}</div></div>`;
        });
        html += `</div>`;
        document.getElementById('contentArea').innerHTML = html;
        document.querySelectorAll('.claimTask').forEach(btn => {
            btn.onclick = () => {
                let idx = btn.dataset.idx;
                let reward = parseFloat(btn.dataset.reward);
                let taskKey = `${user.id}_${vipLevel}_${idx}`;
                db.taskCompletions[taskKey] = new Date().toISOString();
                db.balances[user.id] = (db.balances[user.id] || 0) + reward;
                addNotif(user.id, "🎬 مكافأة مهام", `+${reward} درهم`);
                saveDB();
                renderTasks();
            };
        });
    }

    function renderReferral() {
        let user = getCurrentUser();
        let link = `https://waram.com/ref/${user.referralCode}`;
        let refStats = db.referralsCount[user.id] || { count: 0, earnings: 0 };
        let html = `
            <div class="glass-card">
                <h3>👥 نظام الإحالة</h3>
                <div class="referral-stats">
                    <div style="font-size: 14px; margin-bottom: 8px;">رابط الإحالة الخاص بك</div>
                    <div style="direction:ltr; text-align:left; font-size:12px;background:#f0f0f0;padding:12px;border-radius:12px;">${link}</div>
                    <div style="margin: 10px 0;"><strong>رمز الإحالة:</strong> ${user.referralCode}</div>
                </div>
                <hr>
                <div class="referral-stats">
                    <div style="font-size: 24px; font-weight: bold;">${refStats.count}</div>
                    <div>عدد المسجلين عبرك</div>
                </div>
                <div class="referral-stats">
                    <div style="font-size: 24px; font-weight: bold;">${refStats.earnings} درهم</div>
                    <div>أرباح الإحالة</div>
                </div>
                <hr>
                <div style="text-align: center; margin: 15px 0;">
                    <strong>نسبة العمولة</strong><br>
                    المستوى الأول: 12%<br>
                    المستوى الثاني: 3%<br>
                    المستوى الثالث: 1%
                </div>
                <img src="https://uploads.onecompiler.io/44npw89f7/44pja8x58/7322.png" style="width:100%;margin-top:16px;border-radius:20px">
            </div>
        `;
        document.getElementById('contentArea').innerHTML = html;
    }

    function renderProfile() {
        let user = getCurrentUser();
        let userIdStr = user.id.toString().slice(-6);
        let personalProfit = db.balances[user.id] || 0;
        let referralProfit = db.referralsCount[user.id]?.earnings || 0;
        let avatar = db.userAvatars[user.id] || 'https://via.placeholder.com/100/000000/white?text=USER';
        
        let html = `
            <div class="glass-card">
                <div class="profile-avatar">
                    <img src="${avatar}" id="profileImg" style="cursor:pointer">
                    <input type="file" id="avatarInput" accept="image/*" style="display:none">
                </div>
                <div class="profile-id">
                    <i class="fas fa-id-card"></i> ID: ${userIdStr}
                </div>
                <div class="stats-row">
                    <div class="stat-card">
                        <i class="fas fa-wallet"></i>
                        <div class="stat-value">${personalProfit} درهم</div>
                        <div>ربح شخصي</div>
                    </div>
                    <div class="stat-card">
                        <i class="fas fa-users"></i>
                        <div class="stat-value">${referralProfit} درهم</div>
                        <div>ربح من الإحالة</div>
                    </div>
                </div>
                <div class="profile-buttons">
                    <div class="profile-action-btn" id="changePassBtn">
                        <i class="fas fa-key"></i> تغيير كلمة المرور
                    </div>
                    <div class="profile-action-btn" id="bankInfoBtn">
                        <i class="fas fa-university"></i> معلومات البنك
                    </div>
                    <div class="profile-action-btn" id="downloadAppBtn">
                        <i class="fas fa-download"></i> تحميل التطبيق
                    </div>
                    <div class="profile-action-btn" id="logoutBtn">
                        <i class="fas fa-sign-out-alt"></i> تسجيل الخروج
                    </div>
                </div>
            </div>
        `;
        document.getElementById('contentArea').innerHTML = html;
        
        document.getElementById('profileImg').onclick = () => document.getElementById('avatarInput').click();
        document.getElementById('avatarInput').onchange = (e) => {
            let file = e.target.files[0];
            if (file) {
                let reader = new FileReader();
                reader.onload = (ev) => {
                    db.userAvatars[user.id] = ev.target.result;
                    saveDB();
                    renderProfile();
                };
                reader.readAsDataURL(file);
            }
        };
        document.getElementById('changePassBtn').onclick = () => { let np = prompt("كلمة المرور الجديدة"); if(np) { user.password = np; saveDB(); alert("تم التغيير"); } };
        document.getElementById('bankInfoBtn').onclick = () => { let name = prompt("الإسم الكامل", db.bankInfos[user.id]?.fullName || ""); let acc = prompt("رقم الحساب", db.bankInfos[user.id]?.account || ""); let bank = prompt("إسم البنك", db.bankInfos[user.id]?.bankName || ""); db.bankInfos[user.id] = { fullName: name, account: acc, bankName: bank }; saveDB(); alert("تم الحفظ"); };
        document.getElementById('downloadAppBtn').onclick = () => alert("جاري تحميل تطبيق WARAM قريباً على متجر التطبيقات");
        document.getElementById('logoutBtn').onclick = () => logout();
    }

    // Initialize
    initTheme();
    document.getElementById('themeToggle').addEventListener('click', toggleTheme);
    render();
</script>
</body>
</html>
