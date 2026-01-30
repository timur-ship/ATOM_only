<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ATOM 🔧 | Ремонт электровелосипедов</title>
    
    <!-- ВСЕ СКРИПТЫ ОДНОЙ СТРОКОЙ -->
    <script src="https://www.gstatic.com/firebasejs/9.6.0/firebase-app-compat.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.6.0/firebase-auth-compat.js"></script>
    <script src="https://unpkg.com/@supabase/supabase-js@2"></script>
    
    <style>
        /* СБРОС СТИЛЕЙ И БАЗОВЫЕ НАСТРОЙКИ */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
        }
        
        /* ОСНОВНОЙ ФОН И ЦВЕТА */
        :root {
            --primary: #6366f1;      /* Современный индиго */
            --primary-dark: #4f46e5;
            --secondary: #f8fafc;    /* Светло-серый фон */
            --text: #1e293b;         /* Темно-серый текст */
            --text-light: #64748b;
            --white: #ffffff;
            --gray-100: #f1f5f9;
            --gray-200: #e2e8f0;
            --gray-300: #cbd5e1;
            --success: #10b981;
            --error: #ef4444;
            --warning: #f59e0b;
            --shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.1);
            --radius: 16px;
        }
        
        body {
            background: linear-gradient(135deg, var(--secondary) 0%, #e2e8f0 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            color: var(--text);
        }
        
        /* КОНТЕЙНЕР ПРИЛОЖЕНИЯ */
        .app {
            width: 100%;
            max-width: 440px;
            background: var(--white);
            border-radius: var(--radius);
            box-shadow: var(--shadow);
            overflow: hidden;
            position: relative;
        }
        
        /* ШАПКА */
        .header {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: var(--white);
            padding: 32px 24px;
            text-align: center;
            position: relative;
        }
        
        .logo {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            font-size: 28px;
            font-weight: 700;
            margin-bottom: 8px;
        }
        
        .logo-icon {
            background: rgba(255, 255, 255, 0.2);
            width: 48px;
            height: 48px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            backdrop-filter: blur(10px);
        }
        
        .subtitle {
            opacity: 0.9;
            font-size: 15px;
            font-weight: 400;
        }
        
        /* КОНТЕНТ */
        .content {
            padding: 32px;
        }
        
        /* ЭКРАНЫ */
        .screen {
            display: none;
        }
        
        .screen.active {
            display: block;
            animation: slideUp 0.4s ease;
        }
        
        @keyframes slideUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        /* ТИТУЛЫ ЭКРАНОВ */
        .screen-title {
            font-size: 24px;
            font-weight: 700;
            text-align: center;
            margin-bottom: 8px;
            color: var(--text);
        }
        
        .screen-description {
            text-align: center;
            color: var(--text-light);
            margin-bottom: 32px;
            font-size: 15px;
            line-height: 1.5;
        }
        
        /* ИКОНКА ЭКРАНА */
        .screen-icon {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 24px;
            color: white;
            font-size: 32px;
            box-shadow: 0 8px 20px rgba(99, 102, 241, 0.3);
        }
        
        /* ПОЛЕ ВВОДА ТЕЛЕФОНА */
        .phone-input-group {
            display: flex;
            margin-bottom: 24px;
            border-radius: 12px;
            overflow: hidden;
            border: 2px solid var(--gray-200);
            transition: border-color 0.3s;
        }
        
        .phone-input-group:focus-within {
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
        }
        
        .phone-prefix {
            background: var(--gray-100);
            padding: 16px 20px;
            display: flex;
            align-items: center;
            gap: 10px;
            font-weight: 600;
            color: var(--text);
            border-right: 1px solid var(--gray-200);
        }
        
        /* ЦВЕТНОЙ ФЛАГ РОССИИ */
        .flag-russia {
            display: inline-flex;
            flex-direction: column;
            width: 24px;
            height: 16px;
            border-radius: 3px;
            overflow: hidden;
            box-shadow: 0 1px 3px rgba(0,0,0,0.1);
        }
        
        .flag-russia .white { height: 33.33%; background: white; }
        .flag-russia .blue { height: 33.33%; background: #0039A6; }
        .flag-russia .red { height: 33.33%; background: #D52B1E; }
        
        .phone-input {
            flex: 1;
            padding: 16px 20px;
            border: none;
            font-size: 16px;
            outline: none;
            background: var(--white);
            color: var(--text);
        }
        
        .phone-input::placeholder {
            color: var(--text-light);
        }
        
        /* КНОПКИ */
        .btn {
            width: 100%;
            padding: 16px 24px;
            border: none;
            border-radius: 12px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            margin-bottom: 16px;
        }
        
        .btn-primary {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: white;
            box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
        }
        
        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(99, 102, 241, 0.4);
        }
        
        .btn-secondary {
            background: var(--gray-100);
            color: var(--text);
            border: 1px solid var(--gray-200);
        }
        
        .btn-secondary:hover {
            background: var(--gray-200);
            transform: translateY(-1px);
        }
        
        .btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none !important;
        }
        
        /* КОДЫ OTP */
        .otp-container {
            display: flex;
            gap: 12px;
            justify-content: center;
            margin: 32px 0;
        }
        
        .otp-input {
            width: 52px;
            height: 60px;
            text-align: center;
            font-size: 24px;
            font-weight: 600;
            border: 2px solid var(--gray-200);
            border-radius: 10px;
            background: var(--white);
            color: var(--text);
            transition: all 0.3s;
        }
        
        .otp-input:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
        }
        
        /* СООБЩЕНИЯ ОБ ОШИБКАХ/УСПЕХЕ */
        .message {
            padding: 12px 16px;
            border-radius: 10px;
            margin: 16px 0;
            text-align: center;
            font-size: 14px;
            display: none;
        }
        
        .message.error {
            background: #fee;
            color: var(--error);
            border-left: 4px solid var(--error);
            display: block;
        }
        
        .message.success {
            background: #ecfdf5;
            color: var(--success);
            border-left: 4px solid var(--success);
            display: block;
        }
        
        /* ИНФО-КАРТОЧКА */
        .info-card {
            background: var(--gray-100);
            padding: 20px;
            border-radius: 12px;
            margin: 24px 0;
            border-left: 4px solid var(--primary);
        }
        
        .info-card p {
            color: var(--text-light);
            font-size: 14px;
            line-height: 1.5;
            text-align: center;
        }
        
        /* ПРОФИЛЬ */
        .profile-avatar {
            width: 100px;
            height: 100px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 36px;
            color: white;
            box-shadow: 0 8px 25px rgba(99, 102, 241, 0.3);
        }
        
        .user-id {
            background: linear-gradient(135deg, #8b5cf6, #6366f1);
            color: white;
            padding: 8px 20px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 16px;
            display: inline-block;
            margin: 12px 0;
            letter-spacing: 0.5px;
        }
        
        .discount-badge {
            background: linear-gradient(135deg, #f59e0b, #f97316);
            color: white;
            padding: 10px 24px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 18px;
            display: inline-block;
            margin: 16px 0;
            box-shadow: 0 4px 15px rgba(245, 158, 11, 0.3);
            animation: pulse 2s infinite;
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        /* ПРОМОКОД */
        .promo-section {
            background: linear-gradient(135deg, #fffbeb, #fef3c7);
            padding: 24px;
            border-radius: 16px;
            margin: 24px 0;
            text-align: center;
            border: 2px dashed #f59e0b;
        }
        
        .promo-code {
            font-size: 32px;
            font-weight: 800;
            color: #b45309;
            letter-spacing: 3px;
            margin: 16px 0;
            padding: 16px;
            background: white;
            border-radius: 12px;
            border: 2px solid #f59e0b;
            font-family: 'Courier New', monospace;
        }
        
        /* КНОПКИ НАВИГАЦИИ */
        .nav-btn {
            position: absolute;
            top: 24px;
            background: rgba(255, 255, 255, 0.2);
            border: none;
            color: white;
            padding: 10px 14px;
            border-radius: 10px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 6px;
            backdrop-filter: blur(10px);
            transition: background 0.3s;
        }
        
        .nav-btn:hover {
            background: rgba(255, 255, 255, 0.3);
        }
        
        .nav-btn.back {
            left: 20px;
        }
        
        .nav-btn.logout {
            right: 20px;
        }
        
        /* ЛОАДЕР */
        .loader {
            display: inline-block;
            width: 18px;
            height: 18px;
            border: 2px solid rgba(255, 255, 255, 0.3);
            border-top: 2px solid white;
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }
        
        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }
        
        /* QR КОД */
        .qr-container {
            text-align: center;
            margin-top: 24px;
            padding: 20px;
            background: var(--gray-100);
            border-radius: 12px;
            display: none;
        }
        
        .qr-code {
            width: 160px;
            height: 160px;
            background: white;
            margin: 16px auto;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 48px;
            color: var(--text-light);
            border: 2px solid var(--gray-200);
        }
        
        /* ФУТЕР */
        .footer {
            text-align: center;
            padding: 20px;
            color: var(--text-light);
            font-size: 13px;
            border-top: 1px solid var(--gray-200);
        }
    </style>
</head>
<body>
    <div class="app">
        <!-- ЭКРАН 1: ВВОД ТЕЛЕФОНА -->
        <div class="screen active" id="phoneScreen">
            <div class="header">
                <div class="logo">
                    <div class="logo-icon">🔧</div>
                    Service ATOM
                </div>
                <div class="subtitle">Ремонт электровелосипедов</div>
            </div>
            
            <div class="content">
                <div class="screen-icon">📱</div>
                
                <h2 class="screen-title">Вход по номеру телефона</h2>
                <p class="screen-description">
                    Введите номер, мы отправим SMS с кодом подтверждения
                </p>
                
                <div class="phone-input-group">
                    <div class="phone-prefix">
                        <div class="flag-russia">
                            <div class="white"></div>
                            <div class="blue"></div>
                            <div class="red"></div>
                        </div>
                        +7
                    </div>
                    <input 
                        type="tel" 
                        id="phoneInput" 
                        class="phone-input" 
                        placeholder="999 123 45 67" 
                        maxlength="10"
                        autofocus
                    >
                </div>
                
                <button class="btn btn-primary" onclick="sendSMS()" id="sendSmsBtn">
                    <span>📨 Отправить код по SMS</span>
                </button>
                
                <div class="info-card">
                    <p>Первый раз? Аккаунт создастся автоматически</p>
                </div>
            </div>
            
            <div class="footer">
                <p>©  Service ATOM. Все права защищены</p>
            </div>
        </div>
        
        <!-- ЭКРАН 2: ВВОД КОДА -->
        <div class="screen" id="codeScreen">
            <div class="header">
                <button class="nav-btn back" onclick="goBackToPhone()">
                    ← Назад
                </button>
                <div class="logo">
                    <div class="logo-icon">🔐</div>
                    Подтверждение
                </div>
                <div class="subtitle">Код из SMS</div>
            </div>
            
            <div class="content">
                <div class="screen-icon">✉️</div>
                
                <h2 class="screen-title">Введите код</h2>
                <p class="screen-description">
                    Код отправлен на номер<br>
                    <strong id="phoneNumberDisplay">+7 (999) 123-45-67</strong>
                </p>
                
                <div class="otp-container">
                    <input type="number" class="otp-input" maxlength="1" oninput="moveToNext(this, 1)">
                    <input type="number" class="otp-input" maxlength="1" oninput="moveToNext(this, 2)">
                    <input type="number" class="otp-input" maxlength="1" oninput="moveToNext(this, 3)">
                    <input type="number" class="otp-input" maxlength="1" oninput="moveToNext(this, 4)">
                    <input type="number" class="otp-input" maxlength="1" oninput="moveToNext(this, 5)">
                    <input type="number" class="otp-input" maxlength="1" oninput="moveToNext(this, 6)">
                </div>
                
                <div id="codeMessage" class="message"></div>
                
                <button class="btn btn-primary" onclick="verifyCode()" id="verifyBtn">
                    <span>✅ Подтвердить код</span>
                </button>
                
                <button class="btn btn-secondary" onclick="resendSMS()">
                    <span>🔄 Отправить код снова</span>
                </button>
                
                <div class="info-card">
                    <p>Код действителен 5 минут. Не получили? Проверьте спам</p>
                </div>
            </div>
        </div>
        
        <!-- ЭКРАН 3: ВВОД ИМЕНИ -->
        <div class="screen" id="nameScreen">
            <div class="header">
                <button class="nav-btn back" onclick="goBackToCode()">
                    ← Назад
                </button>
                <div class="logo">
                    <div class="logo-icon">👤</div>
                    Регистрация
                </div>
                <div class="subtitle">Как вас зовут?</div>
            </div>
            
            <div class="content">
                <div class="screen-icon">🎉</div>
                
                <h2 class="screen-title">Добро пожаловать!</h2>
                <p class="screen-description">
                    Осталось ввести ваше имя для завершения регистрации
                </p>
                
                <input 
                    type="text" 
                    id="nameInput" 
                    class="phone-input" 
                    placeholder="Иван Иванов"
                    style="width: 100%; margin-bottom: 20px;"
                >
                
                <div id="nameMessage" class="message"></div>
                
                <button class="btn btn-primary" onclick="saveUser()" id="saveBtn">
                    <span>💾 Сохранить и войти</span>
                </button>
                
                <div class="info-card">
                    <p>После регистрации вы получите промокод на 10% скидку!</p>
                </div>
            </div>
        </div>
        
        <!-- ЭКРАН 4: ПРОФИЛЬ -->
        <div class="screen" id="profileScreen">
            <div class="header">
                <button class="nav-btn logout" onclick="logoutUser()">
                    🚪 Выйти
                </button>
                <div class="logo">
                    <div class="logo-icon">👋</div>
                    Ваш профиль
                </div>
                <div class="subtitle">Service ATOM</div>
            </div>
            
            <div class="content">
                <div class="profile-avatar">
                    <span>👤</span>
                </div>
                
                <h2 class="screen-title" id="profileName">Иван Иванов</h2>
                <div class="user-id" id="profileId">ATM-123456</div>
                <div class="discount-badge">СКИДКА 10%</div>
                
                <div class="info-card" style="text-align: left;">
                    <p style="margin-bottom: 10px;">
                        <strong style="color: var(--text);">📱 Телефон:</strong><br>
                        <span id="profilePhone">+7 (999) 123-45-67</span>
                    </p>
                    <p>
                        <strong style="color: var(--text);">📅 Зарегистрирован:</strong><br>
                        <span id="profileDate">15 января 2024</span>
                    </p>
                </div>
                
                <div class="promo-section">
                    <h3 style="color: #b45309; margin-bottom: 16px;">🎁 Ваш промокод</h3>
                    <div class="promo-code" id="promoCode">ATOM-XXXXXX</div>
                    <p style="color: #92400e;">Покажите этот код мастеру для скидки 10%</p>
                </div>
                
                <button class="btn btn-primary" onclick="copyPromo()">
                    <span>📋 Скопировать промокод</span>
                </button>
                
                <button class="btn btn-secondary" onclick="toggleQR()">
                    <span>📱 Показать QR-код</span>
                </button>
                
                <div class="qr-container" id="qrContainer">
                    <div class="qr-code">
                        <span>⚡</span>
                    </div>
                    <p style="color: var(--text-light);">
                        Покажите мастеру для сканирования
                    </p>
                </div>
            </div>
            
            <div class="footer">
                <p>Приходите к нам за качественным ремонтом! 🔧</p>
            </div>
        </div>
    </div>
    
    <!-- Контейнер для reCAPTCHA (невидимый) -->
    <div id="recaptchaContainer" style="display: none;"></div>

    <script>
        // ========== КОНФИГУРАЦИЯ ==========
        const CONFIG = {
            firebase: {
                apiKey: "AIzaSyC4inMCP26i4iStNqK6f5ldpjR-zNg2soU",
                authDomain: "servise-atom.firebaseapp.com",
                projectId: "servise-atom",
                storageBucket: "servise-atom.firebasestorage.app",
                messagingSenderId: "984207450924",
                appId: "1:984207450924:web:c41325eb1320935db40289"
            },
            supabase: {
                url: 'https://pnbuhjrkzvblnsbuhfcm.supabase.co',
                key: 'sb_publishable_hrROLBPHhtOSbD9X2Bpdw_ezaJjsHN'
            }
        };

        // ========== ГЛОБАЛЬНЫЕ ПЕРЕМЕННЫЕ ==========
        let app = null;
        let auth = null;
        let supabase = null;
        let confirmation = null;
        let currentPhone = '';
        let currentUser = null;
        let currentPromo = '';

        // ========== ИНИЦИАЛИЗАЦИЯ ==========
        function initApp() {
            try {
                // Инициализируем Firebase
                app = firebase.initializeApp(CONFIG.firebase);
                auth = firebase.auth();
                console.log('✅ Firebase инициализирован');
                
                // Инициализируем Supabase
                supabase = window.supabase.createClient(CONFIG.supabase.url, CONFIG.supabase.key);
                console.log('✅ Supabase инициализирован');
                
                // Настраиваем слушатели событий
                setupEventListeners();
                
                // Проверяем авторизацию
                checkAuthState();
                
                console.log('🚀 Приложение готово к работе!');
            } catch (error) {
                console.error('❌ Ошибка инициализации:', error);
                showError('phoneScreen', 'Ошибка загрузки приложения');
            }
        }

        // ========== УТИЛИТЫ ==========
        function showScreen(screenId) {
            document.querySelectorAll('.screen').forEach(screen => {
                screen.classList.remove('active');
            });
            document.getElementById(screenId).classList.add('active');
        }

        function showMessage(elementId, text, type = 'error') {
            const element = document.getElementById(elementId);
            if (element) {
                element.textContent = text;
                element.className = 'message ' + type;
                element.style.display = 'block';
            }
        }

        function hideMessage(elementId) {
            const element = document.getElementById(elementId);
            if (element) {
                element.style.display = 'none';
            }
        }

        function formatPhone(phone) {
            return phone.replace(/(\+7)(\d{3})(\d{3})(\d{2})(\d{2})/, '$1 ($2) $3-$4-$5');
        }

        function setButtonLoading(buttonId, isLoading) {
            const button = document.getElementById(buttonId);
            if (button) {
                if (isLoading) {
                    button.innerHTML = '<div class="loader"></div>';
                    button.disabled = true;
                } else {
                    button.innerHTML = button.getAttribute('data-original') || button.innerHTML;
                    button.disabled = false;
                }
            }
        }

        // ========== НАВИГАЦИЯ ==========
        window.goBackToPhone = function() {
            showScreen('phoneScreen');
            hideMessage('codeMessage');
            document.querySelectorAll('.otp-input').forEach(input => input.value = '');
        };

        window.goBackToCode = function() {
            showScreen('codeScreen');
            hideMessage('nameMessage');
        };

        // ========== SMS ФУНКЦИИ ==========
        window.sendSMS = async function() {
            const phoneInput = document.getElementById('phoneInput');
            if (!phoneInput) return;
            
            const phone = phoneInput.value.replace(/\D/g, '');
            
            if (!phone || phone.length < 10) {
                showMessage('codeMessage', 'Введите корректный номер телефона', 'error');
                return;
            }
            
            currentPhone = '+7' + phone;
            console.log('📱 Отправка SMS на:', currentPhone);
            
            setButtonLoading('sendSmsBtn', true);
            
            try {
                const recaptcha = new firebase.auth.RecaptchaVerifier('recaptchaContainer', {
                    size: 'invisible'
                });
                
                confirmation = await auth.signInWithPhoneNumber(currentPhone, recaptcha);
                
                // Показываем экран кода
                document.getElementById('phoneNumberDisplay').textContent = formatPhone(currentPhone);
                showScreen('codeScreen');
                
                // Автофокус на первое поле
                setTimeout(() => document.querySelector('.otp-input')?.focus(), 100);
                
                console.log('✅ SMS отправлено');
                
            } catch (error) {
                console.error('❌ Ошибка отправки SMS:', error);
                
                let message = 'Ошибка отправки SMS';
                if (error.code === 'auth/invalid-phone-number') {
                    message = 'Неверный формат номера';
                } else if (error.code === 'auth/too-many-requests') {
                    message = 'Слишком много попыток. Подождите 5 минут';
                }
                
                showMessage('codeMessage', message, 'error');
            } finally {
                setButtonLoading('sendSmsBtn', false);
            }
        };

        window.moveToNext = function(input, nextIndex) {
            if (input.value.length === 1) {
                const inputs = document.querySelectorAll('.otp-input');
                if (nextIndex < inputs.length) {
                    inputs[nextIndex].focus();
                }
            }
        };

        window.verifyCode = async function() {
            let code = '';
            document.querySelectorAll('.otp-input').forEach(input => {
                code += input.value;
            });
            
            if (code.length !== 6) {
                showMessage('codeMessage', 'Введите все 6 цифр кода', 'error');
                return;
            }
            
            setButtonLoading('verifyBtn', true);
            hideMessage('codeMessage');
            
            try {
                const result = await confirmation.confirm(code);
                console.log('✅ Код подтверждён');
                
                // Проверяем пользователя в базе
                const { data, error } = await supabase
                    .from('users')
                    .select('*')
                    .eq('phone', currentPhone)
                    .limit(1);
                
                if (error) throw error;
                
                if (data && data.length > 0) {
                    // Пользователь существует
                    currentUser = data[0];
                    await showProfile();
                } else {
                    // Новый пользователь
                    showScreen('nameScreen');
                    document.getElementById('nameInput')?.focus();
                }
                
            } catch (error) {
                console.error('❌ Ошибка проверки кода:', error);
                showMessage('codeMessage', 'Неверный код. Попробуйте снова.', 'error');
                
                // Очищаем поля
                document.querySelectorAll('.otp-input').forEach(input => {
                    input.value = '';
                });
                document.querySelector('.otp-input')?.focus();
            } finally {
                setButtonLoading('verifyBtn', false);
            }
        };

        window.resendSMS = async function() {
            if (!currentPhone) return;
            
            try {
                const recaptcha = new firebase.auth.RecaptchaVerifier('recaptchaContainer', {
                    size: 'invisible'
                });
                
                confirmation = await auth.signInWithPhoneNumber(currentPhone, recaptcha);
                showMessage('codeMessage', '✅ Новый код отправлен!', 'success');
                
                // Очищаем поля
                document.querySelectorAll('.otp-input').forEach(input => {
                    input.value = '';
                });
                document.querySelector('.otp-input')?.focus();
                
            } catch (error) {
                showMessage('codeMessage', 'Ошибка отправки кода', 'error');
            }
        };

        // ========== РЕГИСТРАЦИЯ ==========
        window.saveUser = async function() {
            const nameInput = document.getElementById('nameInput');
            if (!nameInput) return;
            
            const name = nameInput.value.trim();
            
            if (!name) {
                showMessage('nameMessage', 'Введите ваше имя', 'error');
                return;
            }
            
            setButtonLoading('saveBtn', true);
            
            try {
                const firebaseUser = auth.currentUser;
                if (!firebaseUser) throw new Error('Не авторизован');
                
                // Генерируем ID и промокод
                const userId = 'ATM-' + Math.floor(100000 + Math.random() * 900000);
                currentPromo = 'ATOM' + Math.floor(1000 + Math.random() * 9000);
                
                // Сохраняем в базу
                const { error } = await supabase
                    .from('users')
                    .insert([{
                        name: name,
                        phone: currentPhone,
                        user_id: userId,
                        promo_code: currentPromo,
                        firebase_uid: firebaseUser.uid,
                        created_at: new Date().toISOString()
                    }]);
                
                if (error) throw error;
                
                // Создаем объект пользователя
                currentUser = {
                    name: name,
                    phone: currentPhone,
                    user_id: userId,
                    promo_code: currentPromo,
                    created_at: new Date().toISOString()
                };
                
                // Сохраняем в localStorage
                localStorage.setItem('atom_user', JSON.stringify(currentUser));
                
                // Показываем профиль
                await showProfile();
                
                console.log('✅ Пользователь зарегистрирован:', currentUser);
                
            } catch (error) {
                console.error('❌ Ошибка регистрации:', error);
                
                let message = 'Ошибка регистрации';
                if (error.code === '23505') {
                    message = 'Этот номер уже зарегистрирован';
                }
                
                showMessage('nameMessage', message, 'error');
            } finally {
                setButtonLoading('saveBtn', false);
            }
        };

        // ========== ПРОФИЛЬ ==========
        async function showProfile() {
            if (!currentUser) {
                // Загружаем из базы
                const { data } = await supabase
                    .from('users')
                    .select('*')
                    .eq('phone', currentPhone)
                    .limit(1);
                
                if (data && data.length > 0) {
                    currentUser = data[0];
                }
            }
            
            if (!currentUser) return;
            
            // Обновляем данные на экране
            document.getElementById('profileName').textContent = currentUser.name;
            document.getElementById('profileId').textContent = currentUser.user_id;
            document.getElementById('profilePhone').textContent = formatPhone(currentUser.phone);
            document.getElementById('profileDate').textContent = 
                new Date(currentUser.created_at).toLocaleDateString('ru-RU');
            
            currentPromo = currentUser.promo_code || 'ATOM' + currentUser.user_id.slice(-6);
            document.getElementById('promoCode').textContent = currentPromo;
            
            // Сохраняем в localStorage
            localStorage.setItem('atom_user', JSON.stringify(currentUser));
            localStorage.setItem('atom_phone', currentPhone);
            
            showScreen('profileScreen');
        }

        window.copyPromo = function() {
            navigator.clipboard.writeText(currentPromo)
                .then(() => alert('✅ Промокод скопирован: ' + currentPromo))
                .catch(() => alert('❌ Не удалось скопировать'));
        };

        window.toggleQR = function() {
            const qrContainer = document.getElementById('qrContainer');
            if (qrContainer) {
                qrContainer.style.display = qrContainer.style.display === 'block' ? 'none' : 'block';
            }
        };

        window.logoutUser = async function() {
            try {
                await auth.signOut();
                localStorage.removeItem('atom_user');
                localStorage.removeItem('atom_phone');
                
                currentUser = null;
                currentPhone = '';
                currentPromo = '';
                
                // Очищаем поля
                document.getElementById('phoneInput').value = '';
                document.getElementById('nameInput').value = '';
                document.querySelectorAll('.otp-input').forEach(input => {
                    input.value = '';
