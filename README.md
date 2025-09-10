<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LINK VIPZEXNET</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css">
    <style>
        :root {
            --primary-color: #3498db;
            --secondary-color: #2980b9;
            --light-bg: #f8f9fa;
            --dark-bg: #1a1a2e;
            --light-text: #f8f9fa;
            --dark-text: #2c3e50;
            --card-light: #ffffff;
            --card-dark: #2d2d44;
            --gradient: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
        }

        body {
            font-family: 'Vazir', sans-serif;
            background-color: var(--light-bg);
            color: var(--dark-text);
            margin: 0;
            padding: 0;
            overflow-x: hidden;
        }

        .login-container {
            max-width: 400px;
            margin: 100px auto;
            padding: 25px;
            border-radius: 15px;
            background-color: white;
            box-shadow: 0 5px 20px rgba(0,0,0,0.1);
        }

        .chat-background {
            background: linear-gradient(rgba(255,255,255,0.9), rgba(255,255,255,0.9)), 
                        url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><text x="50%" y="50%" font-family="Arial" font-size="12" fill="%233498db" text-anchor="middle" dominant-baseline="middle">یک دنیای متفاوت از لینک‌ها\nLINK VIPZEXNET</text></svg>');
            background-size: 300px;
            background-attachment: fixed;
            min-height: 100vh;
        }

        .navbar {
            background: var(--gradient);
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .card {
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
            border: none;
            margin-bottom: 20px;
        }

        .card-header {
            border-radius: 12px 12px 0 0 !important;
            background: var(--gradient);
            color: white;
        }

        .btn-primary {
            background: var(--gradient);
            border: none;
        }

        .btn-primary:hover {
            background: linear-gradient(135deg, var(--secondary-color) 0%, var(--primary-color) 100%);
        }

        .banner-card {
            transition: transform 0.3s;
            border-radius: 12px;
            overflow: hidden;
            cursor: pointer;
        }

        .banner-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }

        .banner-image {
            height: 160px;
            object-fit: cover;
        }

        .message {
            padding: 12px 15px;
            margin: 8px 0;
            border-radius: 18px;
            max-width: 80%;
            position: relative;
        }

        .user-message {
            background-color: #e3f2fd;
            margin-left: auto;
        }

        .admin-message {
            background-color: #fce4ec;
            margin-right: auto;
        }

        .chat-container {
            height: 400px;
            overflow-y: auto;
            border-radius: 12px;
            padding: 15px;
            margin-bottom: 15px;
            background-color: rgba(255, 255, 255, 0.8);
        }

        .user-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            object-fit: cover;
        }

        .profile-avatar {
            width: 100px;
            height: 100px;
            border-radius: 50%;
            object-fit: cover;
            border: 3px solid var(--primary-color);
        }

        .notification-badge {
            position: absolute;
            top: -5px;
            right: -5px;
            background-color: #e74c3c;
            color: white;
            border-radius: 50%;
            width: 18px;
            height: 18px;
            font-size: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .verified-badge {
            color: #3498db;
            font-size: 16px;
        }

        .online-status {
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background-color: #2ecc71;
            position: absolute;
            bottom: 0;
            right: 0;
            border: 2px solid white;
        }

        .typing-animation {
            overflow: hidden;
            white-space: nowrap;
            margin: 0 auto;
            letter-spacing: .15em;
            animation: typing 3.5s steps(40, end), blink-caret .75s step-end infinite;
            text-align: center;
            margin-bottom: 30px;
            color: #3498db;
            font-weight: bold;
            font-size: 1.5rem;
        }

        @keyframes typing {
            from { width: 0 }
            to { width: 100% }
        }

        @keyframes blink-caret {
            from, to { border-color: transparent }
            50% { border-color: #3498db; }
        }

        .banner-status {
            position: absolute;
            top: 10px;
            left: 10px;
            width: 24px;
            height: 24px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 10;
        }
        
        .status-blue {
            background-color: #3498db;
            border: 2px solid white;
            color: white;
        }
        
        .status-yellow {
            background-color: #f39c12;
            border: 2px solid white;
            color: white;
        }

        .category-badge {
            position: absolute;
            top: 10px;
            right: 10px;
            z-index: 10;
        }

        .banner-description {
            color: #7f8c8d;
            font-size: 0.9rem;
            margin-top: 8px;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }

        .banner-meta {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 10px;
            font-size: 0.85rem;
        }

        .form-control, .form-select {
            border-radius: 10px;
            padding: 12px 15px;
        }

        .form-control:focus, .form-select:focus {
            box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
            border-color: #3498db;
        }

        .nav-tabs .nav-link {
            border-radius: 10px 10px 0 0;
        }

        .support-link {
            color: #3498db;
            text-decoration: none;
        }

        .support-link:hover {
            text-decoration: underline;
        }
        
        .modal-banner-img {
            width: 100%;
            border-radius: 10px;
            margin-bottom: 15px;
        }
        
        .user-item {
            cursor: pointer;
            transition: background-color 0.2s;
        }
        
        .user-item:hover {
            background-color: #f0f0f0;
        }
        
        .blocked-user {
            opacity: 0.6;
            background-color: #ffe6e6;
        }
        
        .admin-badge {
            background-color: #3498db;
            color: white;
            padding: 2px 8px;
            border-radius: 10px;
            font-size: 0.8rem;
        }
        
        .message-actions {
            position: absolute;
            top: 5px;
            left: 5px;
            opacity: 0;
            transition: opacity 0.2s;
        }
        
        .message:hover .message-actions {
            opacity: 1;
        }
        
        /* استایل دکمه پشتیبانی */
        .support-button {
            position: fixed;
            bottom: 20px;
            left: 20px;
            z-index: 1000;
            background: var(--gradient);
            color: white;
            border: none;
            border-radius: 50px;
            padding: 12px 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            display: flex;
            align-items: center;
            transition: all 0.3s;
            font-family: 'Vazir', sans-serif;
        }
        
        .support-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.25);
        }
        
        .support-button i {
            margin-right: 8px;
        }
        
        /* استایل صفحات */
        .page {
            display: none;
        }
        
        .page.active {
            display: block;
        }
        
        /* استایل پیام خطا */
        .error-message {
            color: #dc3545;
            font-size: 0.875rem;
            margin-top: 0.25rem;
            display: none;
        }
        
        /* استایل بخش‌بندی بنرها */
        .category-section {
            margin-bottom: 30px;
        }
        
        .category-title {
            border-right: 4px solid var(--primary-color);
            padding-right: 15px;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
        }
        
        .category-title i {
            margin-left: 10px;
            font-size: 1.5rem;
        }
        
        /* استایل چت تمام صفحه */
        .chat-fullscreen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 2000;
            background-color: white;
            display: none;
        }
        
        .chat-fullscreen.active {
            display: block;
        }
        
        .chat-header {
            background: var(--gradient);
            color: white;
            padding: 15px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        /* استایل پین شده */
        .pinned-message {
            background-color: #fff3cd;
            border-left: 4px solid #ffc107;
        }
        
        /* استایل اسلایدر بنرها */
        .banners-slider {
            overflow-x: auto;
            white-space: nowrap;
            padding: 10px 0;
            margin-bottom: 20px;
            -webkit-overflow-scrolling: touch;
        }
        
        .banner-slide {
            display: inline-block;
            width: 300px;
            margin-left: 15px;
            white-space: normal;
            vertical-align: top;
        }
        
        .banner-slide:first-child {
            margin-right: 0;
        }
        
        /* استایل بخش‌بندی چت */
        .chat-categories {
            display: flex;
            overflow-x: auto;
            padding: 10px 0;
            margin-bottom: 15px;
            background: #f8f9fa;
            border-radius: 10px;
        }
        
        .chat-category-btn {
            flex: 0 0 auto;
            margin: 0 5px;
            padding: 8px 15px;
            border-radius: 20px;
            background: white;
            border: 1px solid #dee2e6;
            cursor: pointer;
        }
        
        .chat-category-btn.active {
            background: var(--gradient);
            color: white;
            border-color: var(--primary-color);
        }
        
        /* استایل گزارش‌ها */
        .report-item {
            border-left: 4px solid #dc3545;
            margin-bottom: 15px;
        }
        
        .report-resolved {
            border-left-color: #28a745;
        }
    </style>
    <!-- اسکریپت پشتیبانی Goftino -->
    <script type="text/javascript"> 
        !function(){var i="UN9vJh",a=window,d=document;function g(){var g=d.createElement("script"),s="https://www.goftino.com/widget/"+i,l=localStorage.getItem("goftino_"+i);g.async=!0,g.src=l?s+"?o="+l:s;d.getElementsByTagName("head")[0].appendChild(g);}"complete"===d.readyState?g():a.attachEvent?a.attachEvent("onload",g):a.addEventListener("load",g,!1);}(); 
    </script>
</head>
<body class="chat-background">
    <!-- دکمه پشتیبانی ثابت -->
    <button class="support-button" onclick="openSupport()">
        <i class="bi bi-headset"></i> پشتیبانی
    </button>

    <!-- صفحه ورود -->
    <div id="login-page" class="page active">
        <div class="login-container">
            <div class="text-center mb-4">
                <h3 class="typing-animation">یک دنیای متفاوت از لینک‌ها<br>LINK VIPZEXNET</h3>
            </div>
            <ul class="nav nav-tabs mb-3" id="loginTabs" role="tablist">
                <li class="nav-item" role="presentation">
                    <button class="nav-link active" id="login-tab" data-bs-toggle="tab" data-bs-target="#login" type="button" role="tab">ورود</button>
                </li>
                <li class="nav-item" role="presentation">
                    <button class="nav-link" id="register-tab" data-bs-toggle="tab" data-bs-target="#register" type="button" role="tab">ثبت نام</button>
                </li>
            </ul>
            <div class="tab-content" id="loginTabContent">
                <div class="tab-pane fade show active" id="login" role="tabpanel">
                    <form id="login-form">
                        <div class="mb-3">
                            <label for="login-username" class="form-label">نام کاربری</label>
                            <input type="text" class="form-control" id="login-username" required>
                            <div class="error-message" id="login-username-error">لطفا نام کاربری خود را وارد کنید</div>
                        </div>
                        <div class="mb-3">
                            <label for="login-password" class="form-label">رمز عبور</label>
                            <input type="password" class="form-control" id="login-password" required>
                            <div class="error-message" id="login-password-error">لطفا رمز عبور خود را وارد کنید</div>
                        </div>
                        <div class="mb-3 form-check">
                            <input type="checkbox" class="form-check-input" id="remember-login">
                            <label class="form-check-label" for="remember-login">مرا به خاطر بسپار</label>
                        </div>
                        <button type="submit" class="btn btn-primary w-100">ورود</button>
                    </form>
                </div>
                <div class="tab-pane fade" id="register" role="tabpanel">
                    <form id="register-form">
                        <div class="mb-3">
                            <label for="register-username" class="form-label">نام کاربری</label>
                            <input type="text" class="form-control" id="register-username" required>
                            <div class="error-message" id="register-username-error">لطفا یک نام کاربری انتخاب کنید</div>
                        </div>
                        <div class="mb-3">
                            <label for="register-email" class="form-label">ایمیل</label>
                            <input type="email" class="form-control" id="register-email" required>
                            <div class="error-message" id="register-email-error">لطفا یک ایمیل معتبر وارد کنید</div>
                        </div>
                        <div class="mb-3">
                            <label for="register-password" class="form-label">رمز عبور</label>
                            <input type="password" class="form-control" id="register-password" required>
                            <div class="error-message" id="register-password-error">لطفا یک رمز عبور انتخاب کنید</div>
                        </div>
                        <div class="mb-3">
                            <label for="register-confirm-password" class="form-label">تکرار رمز عبور</label>
                            <input type="password" class="form-control" id="register-confirm-password" required>
                            <div class="error-message" id="register-confirm-password-error">رمز عبور و تکرار آن مطابقت ندارند</div>
                        </div>
                        <button type="submit" class="btn btn-primary w-100">ثبت نام</button>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <!-- نوار ناوبری -->
    <nav class="navbar navbar-expand-lg navbar-dark" style="display: none;" id="main-navbar">
        <div class="container">
            <a class="navbar-brand" href="#">
                <i class="bi bi-link-45deg"></i> LINK VIPZEXNET
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav me-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="#" onclick="showPage('home')">
                            <i class="bi bi-house"></i> صفحه اصلی
                        </a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#" onclick="showPage('banner-register')">
                            <i class="bi bi-plus-square"></i> ثبت بنر
                        </a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#" onclick="openFullscreenChat()">
                            <i class="bi bi-chat-dots"></i> چت روم
                            <span class="notification-badge" id="chat-notification">0</span>
                        </a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#" onclick="showPage('message-inbox')">
                            <i class="bi bi-inbox"></i> صندوق پیام
                            <span class="notification-badge" id="message-notification">0</span>
                        </a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#" onclick="showPage('profile')">
                            <i class="bi bi-person"></i> پروفایل
                        </a>
                    </li>
                </ul>
                <div class="d-flex">
                    <div id="admin-nav-item">
                        <button class="btn btn-outline-light me-2" onclick="showPage('admin-login')">
                            <i class="bi bi-shield-lock"></i> ورود ادمین
                        </button>
                    </div>
                    <button class="btn btn-outline-light" onclick="logout()">
                        <i class="bi bi-box-arrow-right"></i> خروج
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <div class="container mt-4" id="main-container" style="display: none;">
        <!-- صفحه اصلی -->
        <div id="home-page" class="page">
            <div class="card">
                <div class="card-header">
                    <h5 class="mb-0"><i class="bi bi-house"></i> صفحه اصلی</h5>
                </div>
                <div class="card-body">
                    <!-- اسلایدر بنرها -->
                    <div class="banners-slider" id="banners-slider">
                        <!-- بنرها اینجا به صورت اسلایدی نمایش داده می شوند -->
                    </div>
                    
                    <div class="d-flex justify-content-between align-items-center mb-3">
                        <h4>بنرهای کاربران</h4>
                        <div class="d-flex">
                            <button class="btn btn-outline-primary me-2" onclick="sortBanners('newest')">
                                <i class="bi bi-sort-down"></i> جدیدترین
                            </button>
                            <button class="btn btn-outline-primary" onclick="sortBanners('popular')">
                                <i class="bi bi-hand-thumbs-up"></i> محبوب‌ترین
                            </button>
                        </div>
                    </div>
                    
                    <!-- بخش‌بندی بنرها -->
                    <div class="category-section">
                        <h4 class="category-title"><i class="bi bi-robot"></i> ربات‌ها</h4>
                        <div class="row" id="robots-container">
                            <!-- بنرهای ربات‌ها اینجا نمایش داده می شوند -->
                        </div>
                    </div>
                    
                    <div class="category-section">
                        <h4 class="category-title"><i class="bi bi-people-fill"></i> گروه‌ها</h4>
                        <div class="row" id="groups-container">
                            <!-- بنرهای گروه‌ها اینجا نمایش داده می شوند -->
                        </div>
                    </div>
                    
                    <div class="category-section">
                        <h4 class="category-title"><i class="bi bi-megaphone"></i> کانال‌ها</h4>
                        <div class="row" id="channels-container">
                            <!-- بنرهای کانال‌ها اینجا نمایش داده می شوند -->
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- سایر صفحات بدون تغییر باقی می‌مانند -->
        <!-- صفحه ثبت بنر -->
        <div id="banner-register-page" class="page">
            <!-- محتوای صفحه ثبت بنر -->
        </div>

        <!-- صفحه چت روم -->
        <div id="chat-room-page" class="page">
            <!-- محتوای صفحه چت روم -->
        </div>

        <!-- صفحه صندوق پیام -->
        <div id="message-inbox-page" class="page">
            <!-- محتوای صفحه صندوق پیام -->
        </div>

        <!-- صفحه پروفایل -->
        <div id="profile-page" class="page">
            <!-- محتوای صفحه پروفایل -->
        </div>

        <!-- صفحه ورود ادمین -->
        <div id="admin-login-page" class="page">
            <!-- محتوای صفحه ورود ادمین -->
        </div>

        <!-- پنل ادمین -->
        <div id="admin-panel-page" class="page">
            <!-- محتوای پنل ادمین -->
        </div>
    </div>

    <!-- چت تمام صفحه -->
    <div id="chat-fullscreen" class="chat-fullscreen">
        <div class="chat-header">
            <h5 class="mb-0"><i class="bi bi-chat-dots"></i> چت روم</h5>
            <button class="btn btn-sm btn-light" onclick="closeFullscreenChat()">
                <i class="bi bi-x-lg"></i>
            </button>
        </div>
        <div class="container-fluid h-100">
            <div class="row h-100">
                <div class="col-md-3 border-left h-100" style="background: #f8f9fa; overflow-y: auto;">
                    <div class="p-3">
                        <h6>کاربران آنلاین</h6>
                        <div class="user-list" id="fullscreen-online-users">
                            <!-- لیست کاربران آنلاین در چت تمام صفحه -->
                        </div>
                    </div>
                </div>
                <div class="col-md-9 h-100 d-flex flex-column">
                    <div class="p-3 border-bottom">
                        <div class="chat-categories">
                            <button class="chat-category-btn active" data-category="all">همه</button>
                            <button class="chat-category-btn" data-category="robots">ربات‌ها</button>
                            <button class="chat-category-btn" data-category="groups">گروه‌ها</button>
                            <button class="chat-category-btn" data-category="channels">کانال‌ها</button>
                        </div>
                        <div id="fullscreen-chat-with" class="p-2 mb-2 rounded text-center" style="background: #f8f9fa;">
                            <small>با <strong id="fullscreen-selected-user">همه کاربران</strong> در حال گفتگو هستید</small>
                        </div>
                    </div>
                    <div id="fullscreen-chat-messages" class="flex-grow-1 p-3" style="overflow-y: auto;">
                        <!-- پیام‌های چت در اینجا نمایش داده می شوند -->
                    </div>
                    <div class="p-3 border-top">
                        <div class="input-group">
                            <input type="text" id="fullscreen-chat-input" class="form-control" placeholder="پیام خود را بنویسید...">
                            <button class="btn btn-primary" onclick="sendFullscreenMessage()">
                                <i class="bi bi-send"></i> ارسال
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- مودال نمایش توضیحات بنر -->
    <div class="modal fade" id="bannerModal" tabindex="-1" aria-labelledby="bannerModalLabel" aria-hidden="true">
        <!-- محتوای مودال بنر -->
    </div>

    <!-- مودال نمایش پروفایل کاربر -->
    <div class="modal fade" id="userProfileModal" tabindex="-1" aria-labelledby="userProfileModalLabel" aria-hidden="true">
        <!-- محتوای مودال پروفایل کاربر -->
    </div>

    <!-- مودال گزارش کاربر -->
    <div class="modal fade" id="reportUserModal" tabindex="-1" aria-labelledby="reportUserModalLabel" aria-hidden="true">
        <div class="modal-dialog">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="reportUserModalLabel">گزارش کاربر</h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div class="modal-body">
                    <form id="report-user-form">
                        <input type="hidden" id="report-user-id">
                        <div class="mb-3">
                            <label for="report-reason" class="form-label">دلیل گزارش</label>
                            <select class="form-select" id="report-reason" required>
                                <option value="">لطفا دلیل گزارش را انتخاب کنید</option>
                                <option value="spam">ارسال اسپم</option>
                                <option value="abuse">رفتار توهین آمیز</option>
                                <option value="harassment">آزار و اذیت</option>
                                <option value="inappropriate">مطالب نامناسب</option>
                                <option value="other">سایر</option>
                            </select>
                        </div>
                        <div class="mb-3">
                            <label for="report-details" class="form-label">توضیحات بیشتر (اختیاری)</label>
                            <textarea class="form-control" id="report-details" rows="3"></textarea>
                        </div>
                    </form>
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">لغو</button>
                    <button type="button" class="btn btn-danger" onclick="submitUserReport()">ارسال گزارش</button>
                </div>
            </div>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        // داده های نمونه
        let banners = [
            {
                id: 1,
                title: "ربات چت ناشناس چتوگرام",
                description: "چتوگرام چیه؟ یک ربات چت ناشناس برای ارتباطات امن و خصوصی",
                image: "https://via.placeholder.com/300x150/3498db/ffffff?text=ربات+چت+ناشناس+چتوگرام",
                url: "#",
                category: "robots",
                likes: 32,
                approved: true,
                status: "blue",
                tags: ["چت بات", "ربات", "ناشناس"],
                date: "1402/05/05",
                userId: 3
            },
            {
                id: 2,
                title: "ربات مدیریت گروه",
                description: "ربات حرفه ای برای مدیریت گروه های تلگرامی",
                image: "https://via.placeholder.com/300x150/2ecc71/ffffff?text=ربات+مدیریت+گروه",
                url: "#",
                category: "robots",
                likes: 24,
                approved: true,
                status: "blue",
                tags: ["مدیریت", "ربات", "گروه"],
                date: "1402/05/15",
                userId: 1
            },
            {
                id: 3,
                title: "گروه برنامه نویسی",
                description: "گروه تخصصی برنامه نویسی و تبادل اطلاعات",
                image: "https://via.placeholder.com/300x150/e74c3c/ffffff?text=گروه+برنامه+نویسی",
                url: "#",
                category: "groups",
                likes: 18,
                approved: true,
                status: "blue",
                tags: ["برنامه نویسی", "کد", "آموزش"],
                date: "1402/05/10",
                userId: 2
            },
            {
                id: 4,
                title: "کانال خبری فناوری",
                description: "اخبار روز فناوری و تکنولوژی",
                image: "https://via.placeholder.com/300x150/f39c12/ffffff?text=کانال+خبری+فناوری",
                url: "#",
                category: "channels",
                likes: 15,
                approved: true,
                status: "blue",
                tags: ["خبر", "فناوری", "تکنولوژی"],
                date: "1402/05/01",
                userId: 4
            },
            {
                id: 5,
                title: "ربات دانلودر",
                description: "ربات دانلود محتوای مختلف از اینترنت",
                image: "https://via.placeholder.com/300x150/9b59b6/ffffff?text=ربات+دانلودر",
                url: "#",
                category: "robots",
                likes: 21,
                approved: true,
                status: "blue",
                tags: ["دانلود", "ربات", "محتوا"],
                date: "1402/05/20",
                userId: 5
            },
            {
                id: 6,
                title: "گروه طراحی گرافیک",
                description: "گروه تخصصی طراحی گرافیک و هنرهای دیجیتال",
                image: "https://via.placeholder.com/300x150/1abc9c/ffffff?text=گروه+طراحی+گرافیک",
                url: "#",
                category: "groups",
                likes: 17,
                approved: true,
                status: "blue",
                tags: ["طراحی", "گرافیک", "هنر"],
                date: "1402/05/25",
                userId: 6
            }
        ];
        
        let adminMessages = [];
        let chatMessages = [];
        let isAdminLoggedIn = false;
        let currentUser = null;
        let selectedChatUser = "all";
        let adminCredentials = { 
            username: "admin", 
            password: "admin123",
            name: "مدیر سیستم",
            email: "admin@vipzexnet.ir"
        };
        
        let userProfile = {
            username: "user123",
            name: "کاربر لینکدونی",
            email: "user@linkoni.ir",
            avatar: "https://ui-avatars.com/api/?name=کاربر+لینکدونی&size=100&background=3498db&color=fff",
            joinDate: "1402/05/01",
            bannersCount: 0,
            messagesCount: 0,
            bio: "من یک کاربر فعال در لینکدونی هستم",
            isAdmin: false,
            isBlocked: false,
            reports: 0,
            isVerified: false
        };

        // مدیریت کاربران
        let users = [
            { 
                id: 1,
                username: "user123", 
                password: "pass123", 
                email: "user@linkoni.ir",
                name: "کاربر نمونه",
                avatar: "https://ui-avatars.com/api/?name=کاربر+نمونه&size=100&background=3498db&color=fff",
                joinDate: "1402/05/01",
                bannersCount: 2,
                messagesCount: 15,
                isAdmin: false,
                isBlocked: false,
                reports: 0,
                isVerified: false,
                lastSeen: new Date()
            },
            { 
                id: 2,
                username: "user2", 
                password: "pass123", 
                email: "user2@linkoni.ir",
                name: "کاربر دوم",
                avatar: "https://ui-avatars.com/api/?name=کاربر+دوم&size=100&background=2ecc71&color=fff",
                joinDate: "1402/05/05",
                bannersCount: 1,
                messagesCount: 8,
                isAdmin: false,
                isBlocked: false,
                reports: 0,
                isVerified: false,
                lastSeen: new Date()
            },
            { 
                id: 3,
                username: "user3", 
                password: "pass123", 
                email: "user3@linkoni.ir",
                name: "کاربر چتوگرام",
                avatar: "https://ui-avatars.com/api/?name=کاربر+چتوگرام&size=100&background=e74c3c&color=fff",
                joinDate: "1402/05/10",
                bannersCount: 1,
                messagesCount: 20,
                isAdmin: false,
                isBlocked: false,
                reports: 0,
                isVerified: true,
                lastSeen: new Date()
            },
            { 
                id: 4,
                username: "user4", 
                password: "pass123", 
                email: "user4@linkoni.ir",
                name: "کاربر خبری",
                avatar: "https://ui-avatars.com/api/?name=کاربر+خبری&size=100&background=f39c12&color=fff",
                joinDate: "1402/05/15",
                bannersCount: 1,
                messagesCount: 5,
                isAdmin: false,
                isBlocked: false,
                reports: 0,
                isVerified: false,
                lastSeen: new Date()
            }
        ];

        // گزارش‌های کاربران
        let userReports = [];
        
        // پیام‌های پین شده
        let pinnedMessages = [];
        
        // کلمات ممنوعه
        const forbiddenWords = ["فحش", "ناسزا", "توهین", "مستحجن", "کسشر", "کصشر", "گوه", "قحب", "کص", "kir", "kos", "گایید"];

        // ذخیره داده‌ها در localStorage
        function saveData() {
            localStorage.setItem('banners', JSON.stringify(banners));
            localStorage.setItem('adminMessages', JSON.stringify(adminMessages));
            localStorage.setItem('chatMessages', JSON.stringify(chatMessages));
            localStorage.setItem('userProfile', JSON.stringify(userProfile));
            localStorage.setItem('users', JSON.stringify(users));
            localStorage.setItem('adminCredentials', JSON.stringify(adminCredentials));
            localStorage.setItem('userReports', JSON.stringify(userReports));
            localStorage.setItem('pinnedMessages', JSON.stringify(pinnedMessages));
        }

        // بارگذاری داده‌ها از localStorage
        function loadData() {
            const savedBanners = localStorage.getItem('banners');
            const savedAdminMessages = localStorage.getItem('adminMessages');
            const savedChatMessages = localStorage.getItem('chatMessages');
            const savedUserProfile = localStorage.getItem('userProfile');
            const savedUsers = localStorage.getItem('users');
            const savedAdminCredentials = localStorage.getItem('adminCredentials');
            const savedUserReports = localStorage.getItem('userReports');
            const savedPinnedMessages = localStorage.getItem('pinnedMessages');
            
            if (savedBanners) banners = JSON.parse(savedBanners);
            if (savedAdminMessages) adminMessages = JSON.parse(savedAdminMessages);
            if (savedChatMessages) chatMessages = JSON.parse(savedChatMessages);
            if (savedUserProfile) userProfile = JSON.parse(savedUserProfile);
            if (savedUsers) users = JSON.parse(savedUsers);
            if (savedAdminCredentials) adminCredentials = JSON.parse(savedAdminCredentials);
            if (savedUserReports) userReports = JSON.parse(savedUserReports);
            if (savedPinnedMessages) pinnedMessages = JSON.parse(savedPinnedMessages);
        }

        // نمایش صفحه مورد نظر و مخفی کردن بقیه
        function showPage(pageId) {
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
                page.style.display = 'none';
            });
            
            const targetPage = document.getElementById(pageId + '-page');
            if (targetPage) {
                targetPage.classList.add('active');
                targetPage.style.display = 'block';
            }
            
            if (pageId === 'home') {
                loadBanners();
                loadBannerSlider();
            } else if (pageId === 'chat-room') {
                loadChatMessages();
                loadOnlineUsers();
                updateAdminIndicator();
            } else if (pageId === 'message-inbox') {
                loadAdminMessages();
            } else if (pageId === 'profile') {
                loadProfile();
            } else if (pageId === 'admin-panel' && isAdminLoggedIn) {
                loadAdminBanners();
                loadAdminUsers();
                loadAdminAdmins();
                loadAdminChatMessages();
                loadAdminProfile();
                loadAdminReports();
            }
        }

        // بارگذاری اسلایدر بنرها
        function loadBannerSlider() {
            const bannersSlider = document.getElementById('banners-slider');
            bannersSlider.innerHTML = '';
            
            banners.filter(banner => banner.approved).forEach(banner => {
                const bannerElement = `
                    <div class="banner-slide">
                        <div class="card banner-card h-100" onclick="showBannerDetails(${banner.id})">
                            <img src="${banner.image}" class="card-img-top" alt="${banner.title}" style="height: 150px; object-fit: cover;">
                            <div class="card-body">
                                <h6 class="card-title">${banner.title}</h6>
                                <p class="card-text banner-description">${banner.description}</p>
                                <div class="banner-meta">
                                    <small class="text-muted"><i class="bi bi-heart-fill text-danger"></i> ${banner.likes}</small>
                                    <small class="text-muted"><i class="bi bi-calendar"></i> ${banner.date}</small>
                                </div>
                            </div>
                        </div>
                    </div>
                `;
                bannersSlider.innerHTML += bannerElement;
            });
        }

        // بارگذاری بنرها در صفحه اصلی با دسته‌بندی
        function loadBanners() {
            const robotsContainer = document.getElementById('robots-container');
            const groupsContainer = document.getElementById('groups-container');
            const channelsContainer = document.getElementById('channels-container');
            
            robotsContainer.innerHTML = '';
            groupsContainer.innerHTML = '';
            channelsContainer.innerHTML = '';
            
            const robots = banners.filter(banner => banner.approved && banner.category === 'robots');
            const groups = banners.filter(banner => banner.approved && banner.category === 'groups');
            const channels = banners.filter(banner => banner.approved && banner.category === 'channels');
            
            // نمایش بنرهای ربات‌ها
            if (robots.length === 0) {
                robotsContainer.innerHTML = `
                    <div class="col-12">
                        <div class="text-center py-3 text-muted">
                            <i class="bi bi-robot display-6"></i>
                            <p class="mt-2">هنوز رباتی ثبت نشده است</p>
                        </div>
                    </div>
                `;
            } else {
                robots.forEach(banner => {
                    const bannerElement = createBannerElement(banner);
                    robotsContainer.innerHTML += bannerElement;
                });
            }
            
            // نمایش بنرهای گروه‌ها
            if (groups.length === 0) {
                groupsContainer.innerHTML = `
                    <div class="col-12">
                        <div class="text-center py-3 text-muted">
                            <i class="bi bi-people-fill display-6"></i>
                            <p class="mt-2">هنوز گروهی ثبت نشده است</p>
                        </div>
                    </div>
                `;
            } else {
                groups.forEach(banner => {
                    const bannerElement = createBannerElement(banner);
                    groupsContainer.innerHTML += bannerElement;
                });
            }
            
            // نمایش بنرهای کانال‌ها
            if (channels.length === 0) {
                channelsContainer.innerHTML = `
                    <div class="col-12">
                        <div class="text-center py-3 text-muted">
                            <i class="bi bi-megaphone display-6"></i>
                            <p class="mt-2">هنوز کانالی ثبت نشده است</p>
                        </div>
                    </div>
                `;
            } else {
                channels.forEach(banner => {
                    const bannerElement = createBannerElement(banner);
                    channelsContainer.innerHTML += bannerElement;
                });
            }
        }

        // ایجاد المان بنر
        function createBannerElement(banner) {
            return `
                <div class="col-md-4 mb-4">
                    <div class="card banner-card h-100" onclick="showBannerDetails(${banner.id})">
                        <img src="${banner.image}" class="card-img-top" alt="${banner.title}" style="height: 150px; object-fit: cover;">
                        <div class="card-body">
                            <h5 class="card-title">${banner.title}</h5>
                            <p class="card-text banner-description">${banner.description}</p>
                            <div class="d-flex justify-content-between align-items-center">
                                <div>
                                    <span class="badge bg-secondary">${banner.category === 'robots' ? 'ربات' : banner.category === 'groups' ? 'گروه' : 'کانال'}</span>
                                    <span class="text-muted me-2"><i class="bi bi-heart-fill text-danger"></i> ${banner.likes}</span>
                                    <span class="text-muted"><i class="bi bi-calendar"></i> ${banner.date}</span>
                                </div>
                                <button class="btn btn-outline-primary btn-sm" onclick="event.stopPropagation(); likeBanner(${banner.id})">
                                    <i class="bi bi-hand-thumbs-up"></i> لایک
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            `;
        }

        // باز کردن چت تمام صفحه
        function openFullscreenChat() {
            document.getElementById('chat-fullscreen').classList.add('active');
            loadFullscreenChatMessages();
            loadFullscreenOnlineUsers();
            updateAdminIndicator();
        }

        // بستن چت تمام صفحه
        function closeFullscreenChat() {
            document.getElementById('chat-fullscreen').classList.remove('active');
        }

        // بارگذاری پیام‌های چت در حالت تمام صفحه
        function loadFullscreenChatMessages() {
            const chatContainer = document.getElementById('fullscreen-chat-messages');
            chatContainer.innerHTML = '';
            
            // اضافه کردن پیام‌های پین شده اول
            pinnedMessages.forEach(msg => {
                const messageElement = createMessageElement(msg, true);
                chatContainer.innerHTML += messageElement;
            });
            
            // اضافه کردن بقیه پیام‌ها
            chatMessages.forEach(msg => {
                if (!pinnedMessages.some(pm => pm.id === msg.id)) {
                    const messageElement = createMessageElement(msg, false);
                    chatContainer.innerHTML += messageElement;
                }
            });
            
            // اسکرول به پایین
            chatContainer.scrollTop = chatContainer.scrollHeight;
        }

        // ایجاد المان پیام
        function createMessageElement(msg, isPinned) {
            const isCurrentUser = currentUser && msg.userId === currentUser.id;
            const messageUser = users.find(u => u.id === msg.userId) || { name: msg.user, avatar: msg.avatar };
            
            return `
                <div class="message ${isPinned ? 'pinned-message' : ''} ${msg.isAdmin ? 'admin-message' : isCurrentUser ? 'user-message' : ''}">
                    ${isAdminLoggedIn ? `
                        <div class="message-actions">
                            ${!isPinned ? `<button class="btn btn-sm btn-success me-1" onclick="pinMessage(${msg.id})">
                                <i class="bi bi-pin"></i>
                            </button>` : ''}
                            <button class="btn btn-sm btn-danger" onclick="deleteChatMessage(${msg.id})">
                                <i class="bi bi-trash"></i>
                            </button>
                        </div>
                    ` : ''}
                    <div class="d-flex align-items-center">
                        <img src="${messageUser.avatar}" class="user-avatar" onclick="showUserProfile(${msg.userId})" style="cursor: pointer;">
                        <div>
                            <strong>${messageUser.name} ${messageUser.isVerified ? '<i class="bi bi-patch-check-fill verified-badge"></i>' : ''} ${msg.isAdmin ? '<span class="badge bg-primary">ادمین</span>' : ''}</strong>
                            ${isPinned ? '<span class="badge bg-warning"><i class="bi bi-pin"></i> پین شده</span>' : ''}
                        </div>
                    </div>
                    <div class="mt-1">${msg.message}</div>
                    <div class="d-flex justify-content-between mt-2">
                        <div class="text-muted small">${msg.time}</div>
                        <button class="btn btn-sm p-0 text-primary" onclick="likeMessage(this, ${msg.id})">
                            <i class="bi bi-hand-thumbs-up"></i> ${msg.likes || 0}
                        </button>
                    </div>
                </div>
            `;
        }

        // گزارش کاربر
        function reportUser(userId) {
            const reportModal = new bootstrap.Modal(document.getElementById('reportUserModal'));
            document.getElementById('report-user-id').value = userId;
            reportModal.show();
        }

        // ارسال گزارش کاربر
        function submitUserReport() {
            const userId = document.getElementById('report-user-id').value;
            const reason = document.getElementById('report-reason').value;
            const details = document.getElementById('report-details').value;
            
            if (!reason) {
                showNotification('لطفا دلیل گزارش را انتخاب کنید', 'error');
                return;
            }
            
            const reportedUser = users.find(u => u.id == userId);
            if (reportedUser) {
                reportedUser.reports = (reportedUser.reports || 0) + 1;
                
                userReports.push({
                    id: userReports.length + 1,
                    reporterId: currentUser ? currentUser.id : 0,
                    reporterName: currentUser ? currentUser.name : 'ناشناس',
                    reportedUserId: userId,
                    reportedUserName: reportedUser.name,
                    reason: reason,
                    details: details,
                    date: new Date().toLocaleDateString('fa-IR'),
                    resolved: false
                });
                
                // اگر کاربر 3 گزارش یا بیشتر داشته باشد، حسابش مسدود شود
                if (reportedUser.reports >= 3) {
                    reportedUser.isBlocked = true;
                    showNotification(`حساب کاربر ${reportedUser.name} به دلیل دریافت 3 گزارش مسدود شد.`, 'warning');
                }
                
                saveData();
                showNotification('گزارش شما با موفقیت ثبت شد.', 'success');
                
                const reportModal = bootstrap.Modal.getInstance(document.getElementById('reportUserModal'));
                reportModal.hide();
                
                // ریست فرم
                document.getElementById('report-reason').value = '';
                document.getElementById('report-details').value = '';
            }
        }

        // پین کردن پیام
        function pinMessage(messageId) {
            const message = chatMessages.find(m => m.id === messageId);
            if (message) {
                pinnedMessages.push(message);
                saveData();
                loadFullscreenChatMessages();
                showNotification('پیام پین شد.', 'success');
            }
        }

        // بررسی محتوای پیام برای کلمات ممنوعه
        function checkForbiddenWords(message) {
            return forbiddenWords.some(word => message.toLowerCase().includes(word.toLowerCase()));
        }

        // ارسال پیام در چت تمام صفحه
        function sendFullscreenMessage() {
            const input = document.getElementById('fullscreen-chat-input');
            const message = input.value.trim();
            
            if (message) {
                // بررسی کلمات ممنوعه
                if (checkForbiddenWords(message)) {
                    if (currentUser) {
                        currentUser.forbiddenCount = (currentUser.forbiddenCount || 0) + 1;
                        
                        if (currentUser.forbiddenCount >= 3) {
                            currentUser.isBlocked = true;
                            showNotification('حساب شما به دلیل استفاده مکرر از کلمات ممنوعه مسدود شد.', 'error');
                            return;
                        } else {
                            showNotification(`شما از کلمات ممنوعه استفاده کرده‌اید. ${3 - currentUser.forbiddenCount} اخطار دیگر حساب شما مسدود خواهد شد.`, 'warning');
                        }
                    }
                }
                
                const now = new Date();
                const time = `${now.getHours()}:${now.getMinutes()}`;
                
                const newMessage = {
                    id: chatMessages.length + 1,
                    user: isAdminLoggedIn ? adminCredentials.name : (currentUser ? currentUser.name : "مهمان"),
                    message: message,
                    time: time,
                    avatar: isAdminLoggedIn ? "https://ui-avatars.com/api/?name=ادمین&background=3498db&color=fff" : (currentUser ? currentUser.avatar : "https://ui-avatars.com/api/?name=مهمان&background=666&color=fff"),
                    likes: 0,
                    isAdmin: isAdminLoggedIn,
                    userId: currentUser ? currentUser.id : 0
                };
                
                chatMessages.push(newMessage);
                
                loadFullscreenChatMessages();
                input.value = '';
                saveData();
                
                // افزایش شمارنده پیام‌های کاربر
                if (currentUser) {
                    const userIndex = users.findIndex(u => u.id === currentUser.id);
                    if (userIndex !== -1) {
                        users[userIndex].messagesCount++;
                        userProfile.messagesCount = users[userIndex].messagesCount;
                    }
                }
                
                document.getElementById('profile-messages-count').textContent = userProfile.messagesCount;
            }
        }

        // بارگذاری گزارش‌های مدیریت
        function loadAdminReports() {
            const adminReportsContainer = document.getElementById('admin-reports-container');
            if (!adminReportsContainer) return;
            
            if (userReports.length === 0) {
                adminReportsContainer.innerHTML = `
                    <div class="text-center py-5 text-muted">
                        <i class="bi bi-flag display-4"></i>
                        <h5 class="mt-3">هیچ گزارشی وجود ندارد</h5>
                        <p>هنوز کاربری گزارشی ارسال نکرده است</p>
                    </div>
                `;
            } else {
                adminReportsContainer.innerHTML = '';
                userReports.forEach(report => {
                    const reportElement = `
                        <div class="card mb-2 report-item ${report.resolved ? 'report-resolved' : ''}">
                            <div class="card-body">
                                <div class="d-flex justify-content-between align-items-center">
                                    <h6 class="card-title mb-0">گزارش از ${report.reportedUserName}</h6>
                                    <span class="badge bg-${report.resolved ? 'success' : 'danger'}">${report.resolved ? 'رسیدگی شده' : 'جدید'}</span>
                                </div>
                                <p class="mb-1 mt-2">توسط: ${report.reporterName}</p>
                                <p class="mb-1">دلیل: ${report.reason}</p>
                                <p class="mb-1">تاریخ: ${report.date}</p>
                                ${report.details ? `<p class="mb-2">توضیحات: ${report.details}</p>` : ''}
                                <div class="btn-group btn-group-sm">
                                    <button class="btn btn-outline-primary" onclick="viewReportedUser(${report.reportedUserId})">مشاهده کاربر</button>
                                    ${!report.resolved ? `
                                        <button class="btn btn-outline-success" onclick="resolveReport(${report.id})">رسیدگی شده</button>
                                        <button class="btn btn-outline-danger" onclick="blockReportedUser(${report.reportedUserId})">مسدود کردن کاربر</button>
                                    ` : ''}
                                </div>
                            </div>
                        </div>
                    `;
                    adminReportsContainer.innerHTML += reportElement;
                });
            }
        }

        // رسیدگی به گزارش
        function resolveReport(reportId) {
            const report = userReports.find(r => r.id === reportId);
            if (report) {
                report.resolved = true;
                saveData();
                loadAdminReports();
                showNotification('گزارش به عنوان رسیدگی شده علامت گذاری شد.', 'success');
            }
        }

        // مسدود کردن کاربر گزارش شده
        function blockReportedUser(userId) {
            const user = users.find(u => u.id === userId);
            if (user) {
                user.isBlocked = true;
                saveData();
                
                // علامت گذاری همه گزارشات مربوط به این کاربر به عنوان رسیدگی شده
                userReports.forEach(report => {
                    if (report.reportedUserId === userId) {
                        report.resolved = true;
                    }
                });
                
                loadAdminReports();
                showNotification(`کاربر ${user.name} مسدود شد و همه گزارشات مربوطه رسیدگی شدند.`, 'success');
            }
        }

        // مشاهده کاربر گزارش شده
        function viewReportedUser(userId) {
            showUserProfile(userId);
        }

        // تایید کاربر (دادن تیک آبی)
        function verifyUser(userId) {
            const user = users.find(u => u.id === userId);
            if (user) {
                user.isVerified = true;
                saveData();
                loadAdminUsers();
                showNotification(`کاربر ${user.name} تایید شد و تیک آبی دریافت کرد.`, 'success');
            }
        }

        // بارگذاری کاربران در پنل ادمین
        function loadAdminUsers() {
            const adminUsersContainer = document.getElementById('admin-users-container');
            if (!adminUsersContainer) return;
            
            if (users.length === 0) {
                adminUsersContainer.innerHTML = `
                    <div class="text-center py-5 text-muted">
                        <i class="bi bi-people display-4"></i>
                        <h5 class="mt-3">هیچ کاربری ثبت نشده است</h5>
                        <p>هنوز کاربری در سیستم ثبت نام نکرده است</p>
                    </div>
                `;
            } else {
                adminUsersContainer.innerHTML = '';
                users.forEach(user => {
                    if (!user.isAdmin) { // فقط کاربران عادی نمایش داده شوند
                        const statusBadge = user.isBlocked ? 
                            '<span class="badge bg-danger">مسدود شده</span>' : 
                            '<span class="badge bg-success">فعال</span>';
                        
                        const verifiedBadge = user.isVerified ?
                            '<span class="badge bg-info">تیک آبی</span>' : '';
                        
                        const userElement = `
                            <div class="card mb-2">
                                <div class="card-body">
                                    <div class="d-flex justify-content-between align-items-center">
                                        <h6 class="card-title mb-0">${user.name} (${user.username})</h6>
                                        <div>${statusBadge} ${verifiedBadge}</div>
                                    </div>
                                    <p class="mb-1 mt-2">ایمیل: ${user.email}</p>
                                    <p class="mb-1">تاریخ عضویت: ${user.joinDate}</p>
                                    <p class="mb-1">بنرها: ${user.bannersCount} | پیام‌ها: ${user.messagesCount}</p>
                                    <p class="mb-2">گزارش‌ها: ${user.reports || 0}</p>
                                    <div class="btn-group btn-group-sm">
                                        <button class="btn btn-outline-primary" onclick="makeAdmin(${user.id})">تبدیل به ادمین</button>
                                        <button class="btn btn-outline-info" onclick="verifyUser(${user.id})" ${user.isVerified ? 'disabled' : ''}>اعطای تیک آبی</button>
                                        <button class="btn btn-outline-warning" onclick="viewUserProfile(${user.id})">مشاهده پروفایل</button>
                                        ${user.isBlocked ? 
                                            `<button class="btn btn-outline-success" onclick="toggleBlockUser(${user.id})">رفع مسدودیت</button>` : 
                                            `<button class="btn btn-outline-danger" onclick="toggleBlockUser(${user.id})">مسدود کردن</button>`
                                        }
                                    </div>
                                </div>
                            </div>
                        `;
                        adminUsersContainer.innerHTML += userElement;
                    }
                });
            }
        }

        // مقداردهی اولیه
        document.addEventListener('DOMContentLoaded', function() {
            loadData();
            updateNavbar();
            
            // نمایش صفحه ورود به عنوان پیش فرض
            document.getElementById('login-page').style.display = 'block';
            
            // بارگذاری بنرها
            loadBanners();
            loadBannerSlider();
            
            // راه‌اندازی تب‌ها
            const triggerTabList = [].slice.call(document.querySelectorAll('#loginTabs button'));
            triggerTabList.forEach(function (triggerEl) {
                triggerEl.addEventListener('click', function (event) {
                    event.preventDefault();
                    const target = this.getAttribute('data-bs-target');
                    const tabTrigger = new bootstrap.Tab(this);
                    tabTrigger.show();
                    
                    // پاک کردن خطاها هنگام تغییر تب
                    document.querySelectorAll('.error-message').forEach(el => {
                        el.style.display = 'none';
                    });
                });
            });
            
            // راه‌اندازی دسته‌بندی‌های چت
            const chatCategoryButtons = document.querySelectorAll('.chat-category-btn');
            chatCategoryButtons.forEach(button => {
                button.addEventListener('click', function() {
                    chatCategoryButtons.forEach(btn => btn.classList.remove('active'));
                    this.classList.add('active');
                    const category = this.getAttribute('data-category');
                    filterChatMessages(category);
                });
            });
        });
    </script>
</body>
</html>
