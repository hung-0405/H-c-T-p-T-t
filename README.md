<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StudyGen - Tạo Đề Ôn Tập Thông Minh Đa Môn</title>
    <!-- Tải Tailwind CSS qua CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f8fafc; /* slate-50 */
        }

        /* Hiệu ứng giấy vở kẻ dòng ngang rõ nét cho phần tự luận */
        .lined-paper {
            background-color: #ffffff;
            background-image: linear-gradient(transparent 31px, #cbd5e1 31px, #cbd5e1 32px);
            background-size: 100% 32px;
            line-height: 32px !important;
            padding-top: 0px !important;
            padding-bottom: 0px !important;
            padding-left: 16px;
            padding-right: 16px;
            resize: none;
            overflow-y: hidden;
            font-size: 16px;
            color: #1e293b;
            background-attachment: local;
            min-height: 160px; /* Tương ứng 5 dòng tối thiểu */
        }

        .lined-paper:focus {
            outline: none;
            background-image: linear-gradient(transparent 31px, #93c5fd 31px, #93c5fd 32px);
        }

        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }

        /* Animation fade in */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .animate-fade-in {
            animation: fadeIn 0.3s ease-out forwards;
        }

        /* Hide scrollbar for subject chip row on mobile if needed */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="text-slate-800 min-h-screen flex flex-col">

    <!-- Header -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3 cursor-pointer" onclick="confirmGoHome()">
                <div class="w-10 h-10 rounded-xl bg-blue-600 text-white flex items-center justify-center shadow-md shadow-blue-200">
                    <i class="fa-solid fa-graduation-cap text-lg"></i>
                </div>
                <div>
                    <h1 class="text-lg sm:text-xl font-bold text-slate-900 leading-tight">StudyGen</h1>
                    <p class="text-xs text-slate-500 hidden sm:block">Tạo Đề Ôn Tập Đa Môn Thông Minh với AI</p>
                </div>
            </div>

            <!-- Điều hướng chính & Đồng hồ -->
            <div class="flex items-center gap-2 sm:gap-3">
                <nav class="flex items-center gap-1 bg-slate-100 p-1 rounded-xl border border-slate-200">
                    <button id="nav-tab-setup" onclick="confirmGoHome()" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition bg-white text-blue-700 shadow-sm">
                        <i class="fa-solid fa-file-pen"></i>
                        <span class="hidden md:inline">Tạo đề</span>
                    </button>
                    <button id="nav-tab-photo" onclick="openPhotoView()" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-blue-700">
                        <i class="fa-solid fa-camera"></i>
                        <span class="hidden md:inline">Chụp ảnh & Giải</span>
                    </button>
                    <button id="history-nav-btn" onclick="openHistoryView()" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-blue-700">
                        <i class="fa-solid fa-clock-rotate-left"></i>
                        <span class="hidden md:inline">Lịch sử</span>
                        <span id="history-count-badge" class="bg-blue-100 text-blue-700 text-xs font-bold px-1.5 py-0.5 rounded-full hidden">0</span>
                    </button>
                </nav>

                <!-- Thanh đồng hồ bấm giờ (Chỉ hiện khi đang làm bài) -->
                <div id="exam-header-controls" class="hidden flex items-center gap-2">
                    <div class="flex items-center gap-2 bg-blue-50 text-blue-700 border border-blue-200 px-3 py-1.5 rounded-lg font-mono font-semibold text-sm">
                        <i class="fa-regular fa-clock"></i>
                        <span id="timer-display">00:00</span>
                    </div>
                    <button id="toggle-timer-btn" onclick="toggleTimer()" class="p-2 text-slate-600 hover:text-blue-600 hover:bg-blue-50 rounded-lg border border-slate-200 transition" title="Tạm dừng / Tiếp tục">
                        <i class="fa-solid fa-pause"></i>
                    </button>
                    <button onclick="scrollToSection('submit-section')" class="hidden sm:inline-flex items-center gap-1.5 bg-blue-600 hover:bg-blue-700 text-white text-sm font-medium px-3.5 py-2 rounded-lg transition shadow-sm">
                        <i class="fa-solid fa-paper-plane"></i> Nộp bài
                    </button>
                </div>
            </div>
        </div>
    </header>

    <!-- Main Container -->
    <main class="flex-1 max-w-5xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

        <!-- Notification Toast Container -->
        <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 max-w-sm w-full px-4 pointer-events-none"></div>

        <!-- VIEW 1: NHẬP TÀI LIỆU & CẤU HÌNH ĐỀ -->
        <section id="setup-view" class="animate-fade-in space-y-6">
            <div class="text-center">
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-2">Biến tài liệu thành đề ôn tập đa môn</h2>
                <p class="text-slate-600 text-sm sm:text-base max-w-2xl mx-auto">
                    Chọn môn học, dán nội dung bài giảng hoặc tải tệp <code class="bg-slate-200/70 px-1.5 py-0.5 rounded text-xs font-mono">.txt</code>. AI sẽ tự động sinh đề 4 phần bám sát đặc thù từng môn học.
                </p>
            </div>

            <!-- Card Chọn Môn Học -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-6">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                    <h3 class="font-bold text-slate-800 flex items-center gap-2 text-sm sm:text-base">
                        <i class="fa-solid fa-layer-group text-blue-600"></i>
                        Bước 1: Chọn môn học ôn tập
                    </h3>
                    <span id="selected-subject-indicator" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-blue-50 text-blue-700 border border-blue-200">
                        Đang chọn: Toán học
                    </span>
                </div>

                <!-- Grid thẻ chọn môn học -->
                <div id="subject-grid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-2.5">
                    <!-- Sẽ được render động bằng JS -->
                </div>

                <!-- Ô tự nhập tên môn khi chọn "Khác" -->
                <div id="custom-subject-wrapper" class="hidden mt-4 p-3.5 bg-slate-50 rounded-xl border border-slate-200 flex flex-col sm:flex-row sm:items-center gap-3 animate-fade-in">
                    <label for="custom-subject-input" class="text-sm font-medium text-slate-700 shrink-0">
                        <i class="fa-solid fa-pen text-blue-600 mr-1"></i> Nhập tên môn học của bạn:
                    </label>
                    <input type="text" id="custom-subject-input"
                        placeholder="Ví dụ: Kinh tế học, Tâm lý học, Pháp luật..."
                        class="flex-1 px-3.5 py-2 rounded-lg border border-slate-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-100 outline-none text-sm bg-white">
                </div>
            </div>

            <!-- Card Nhập Tài Liệu & Cấu Hình Đề -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
                <!-- Thanh công cụ trên khung nhập -->
                <div class="bg-slate-50 border-b border-slate-200 px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-2">
                    <label for="material-input" class="font-bold text-slate-800 flex items-center gap-2 text-sm sm:text-base">
                        <i class="fa-solid fa-book-open text-blue-600"></i>
                        Bước 2: Nội dung tài liệu / Bài học
                    </label>
                    <div class="flex flex-wrap items-center gap-2">
                        <!-- Nút tải file .txt -->
                        <label class="cursor-pointer inline-flex items-center gap-1.5 text-xs sm:text-sm font-medium text-slate-700 bg-white hover:bg-slate-100 border border-slate-300 px-3 py-1.5 rounded-lg transition">
                            <i class="fa-solid fa-file-arrow-up text-blue-600"></i> Tải file .txt
                            <input type="file" id="txt-file-input" accept=".txt" class="hidden" onchange="handleFileUpload(event)">
                        </label>
                        <!-- Nút nạp tài liệu mẫu theo môn -->
                        <button type="button" onclick="loadSampleMaterial()" class="inline-flex items-center gap-1.5 text-xs sm:text-sm font-medium text-blue-700 bg-blue-50 hover:bg-blue-100 border border-blue-200 px-3 py-1.5 rounded-lg transition">
                            <i class="fa-solid fa-wand-magic-sparkles"></i> Dùng tài liệu mẫu
                        </button>
                        <button type="button" onclick="clearMaterial()" class="inline-flex items-center gap-1.5 text-xs sm:text-sm font-medium text-slate-600 hover:text-red-600 hover:bg-red-50 border border-slate-200 px-3 py-1.5 rounded-lg transition">
                            <i class="fa-regular fa-trash-can"></i> Xóa
                        </button>
                    </div>
                </div>

                <!-- Khung Textarea -->
                <div class="p-4 sm:p-6">
                    <textarea id="material-input" rows="8"
                        class="w-full p-4 rounded-xl border border-slate-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-100 outline-none text-slate-700 text-sm sm:text-base leading-relaxed transition"
                        placeholder="Dán đoạn văn, ghi chú bài giảng, tóm tắt chương học... vào đây hoặc nhấn 'Dùng tài liệu mẫu' để thử ngay."></textarea>
                    <div class="flex items-center justify-between mt-1.5 text-xs text-slate-400">
                        <span id="subject-tip-text">Mẹo: Chọn đúng môn học để AI sinh câu hỏi đúng phong cách bộ môn.</span>
                        <span id="char-count">0 ký tự</span>
                    </div>
                </div>

                <!-- Cấu hình số lượng & độ khó -->
                <div class="bg-slate-50 border-t border-slate-200 p-4 sm:p-6 space-y-5">
                    <div class="flex flex-wrap items-center justify-between gap-3">
                        <h3 class="font-bold text-slate-800 flex items-center gap-2 text-sm sm:text-base">
                            <i class="fa-solid fa-sliders text-blue-600"></i>
                            Bước 3: Cấu hình số lượng & mức độ khó
                        </h3>

                        <!-- Chọn mức độ khó -->
                        <div class="flex items-center gap-1.5 bg-white p-1 rounded-xl border border-slate-200">
                            <button type="button" data-diff="Cơ bản" onclick="selectDifficulty('Cơ bản')" class="diff-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition text-slate-600 hover:bg-slate-100">
                                Cơ bản
                            </button>
                            <button type="button" data-diff="Thông hiểu" onclick="selectDifficulty('Thông hiểu')" class="diff-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition bg-blue-600 text-white shadow-sm">
                                Thông hiểu
                            </button>
                            <button type="button" data-diff="Vận dụng" onclick="selectDifficulty('Vận dụng')" class="diff-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition text-slate-600 hover:bg-slate-100">
                                Vận dụng
                            </button>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
                        <!-- Trắc nghiệm -->
                        <div class="bg-white p-3.5 rounded-xl border border-slate-200 flex items-center justify-between">
                            <div>
                                <div class="font-semibold text-slate-800 text-sm">Trắc nghiệm</div>
                                <div class="text-xs text-slate-500">Chọn A, B, C, D</div>
                            </div>
                            <input type="number" id="count-mcq" min="0" max="15" value="4"
                                class="w-16 text-center font-bold text-blue-700 bg-blue-50 border border-blue-200 rounded-lg py-1.5 focus:outline-none focus:ring-2 focus:ring-blue-400">
                        </div>

                        <!-- Đúng / Sai -->
                        <div class="bg-white p-3.5 rounded-xl border border-slate-200 flex items-center justify-between">
                            <div>
                                <div class="font-semibold text-slate-800 text-sm">Đúng / Sai</div>
                                <div class="text-xs text-slate-500">Nhận định mệnh đề</div>
                            </div>
                            <input type="number" id="count-tf" min="0" max="10" value="3"
                                class="w-16 text-center font-bold text-blue-700 bg-blue-50 border border-blue-200 rounded-lg py-1.5 focus:outline-none focus:ring-2 focus:ring-blue-400">
                        </div>

                        <!-- Trả lời ngắn -->
                        <div class="bg-white p-3.5 rounded-xl border border-slate-200 flex items-center justify-between">
                            <div>
                                <div class="font-semibold text-slate-800 text-sm">Trả lời ngắn</div>
                                <div class="text-xs text-slate-500">Điền vào ô trống</div>
                            </div>
                            <input type="number" id="count-short" min="0" max="10" value="2"
                                class="w-16 text-center font-bold text-blue-700 bg-blue-50 border border-blue-200 rounded-lg py-1.5 focus:outline-none focus:ring-2 focus:ring-blue-400">
                        </div>

                        <!-- Tự luận -->
                        <div class="bg-white p-3.5 rounded-xl border border-slate-200 flex items-center justify-between">
                            <div>
                                <div class="font-semibold text-slate-800 text-sm">Tự luận</div>
                                <div class="text-xs text-slate-500">Viết giấy kẻ dòng</div>
                            </div>
                            <input type="number" id="count-essay" min="0" max="5" value="1"
                                class="w-16 text-center font-bold text-blue-700 bg-blue-50 border border-blue-200 rounded-lg py-1.5 focus:outline-none focus:ring-2 focus:ring-blue-400">
                        </div>
                    </div>

                    <!-- Nút Tạo Đề -->
                    <div class="pt-2 flex justify-center">
                        <button id="generate-btn" onclick="generateExam()"
                            class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-blue-600 hover:bg-blue-700 text-white font-bold px-8 py-3.5 rounded-xl shadow-md shadow-blue-200 transition transform active:scale-95 text-base">
                            <i class="fa-solid fa-sparkles"></i>
                            Tạo đề ôn tập ngay
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- VIEW 2: LOADING OVERLAY -->
        <section id="loading-view" class="hidden py-20 text-center animate-fade-in">
            <div class="inline-flex items-center justify-center w-16 h-16 rounded-2xl bg-blue-100 text-blue-600 mb-5 shadow-inner">
                <i class="fa-solid fa-circle-notch fa-spin text-3xl"></i>
            </div>
            <h3 id="loading-title" class="text-xl font-bold text-slate-800 mb-2">Đang phân tích tài liệu & tạo đề...</h3>
            <p id="loading-subtitle" class="text-slate-500 text-sm max-w-md mx-auto">
                AI đang biên soạn các câu hỏi bám sát đặc thù môn học kèm đáp án và lời giải chi tiết. Vui lòng đợi trong giây lát.
            </p>
        </section>

        <!-- VIEW 3: KHU VỰC LÀM BÀI & KẾT QUẢ -->
        <section id="exam-view" class="hidden animate-fade-in space-y-6">

            <!-- Bảng Tổng Quan Kết Quả (Chỉ hiện sau khi Nộp bài) -->
            <div id="result-summary" class="hidden bg-white rounded-2xl shadow-sm border border-blue-200 overflow-hidden">
                <div class="bg-gradient-to-r from-blue-600 to-indigo-700 px-6 py-4 text-white flex flex-wrap items-center justify-between gap-3">
                    <div>
                        <h2 class="text-lg sm:text-xl font-bold flex items-center gap-2">
                            <i class="fa-solid fa-award"></i> Kết quả bài làm của bạn
                        </h2>
                        <p class="text-blue-100 text-xs sm:text-sm">Thời gian hoàn thành: <span id="final-time" class="font-mono font-semibold">00:00</span></p>
                    </div>
                    <div class="flex flex-wrap items-center gap-2">
                        <button onclick="retryExam()" class="bg-white/15 hover:bg-white/25 text-white border border-white/30 text-xs sm:text-sm font-medium px-3.5 py-2 rounded-lg transition">
                            <i class="fa-solid fa-rotate-right mr-1"></i> Làm lại đề này
                        </button>
                        <button onclick="goHome()" class="bg-white text-blue-700 hover:bg-blue-50 text-xs sm:text-sm font-semibold px-3.5 py-2 rounded-lg transition shadow-sm">
                            <i class="fa-solid fa-plus mr-1"></i> Tạo đề mới
                        </button>
                    </div>
                </div>
                <div class="p-6 space-y-4">
                    <div class="grid grid-cols-2 sm:grid-cols-5 gap-3 text-center">
                        <div class="p-3 bg-slate-50 rounded-xl border border-slate-100">
                            <div class="text-xs text-slate-500 mb-1">Trắc nghiệm</div>
                            <div id="score-mcq" class="text-lg sm:text-xl font-bold text-slate-800">-/-</div>
                        </div>
                        <div class="p-3 bg-slate-50 rounded-xl border border-slate-100">
                            <div class="text-xs text-slate-500 mb-1">Đúng / Sai</div>
                            <div id="score-tf" class="text-lg sm:text-xl font-bold text-slate-800">-/-</div>
                        </div>
                        <div class="p-3 bg-slate-50 rounded-xl border border-slate-100">
                            <div class="text-xs text-slate-500 mb-1">Trả lời ngắn</div>
                            <div id="score-short" class="text-lg sm:text-xl font-bold text-slate-800">-/-</div>
                        </div>
                        <div class="p-3 bg-indigo-50 rounded-xl border border-indigo-100">
                            <div class="text-xs text-indigo-600 mb-1 font-medium">Tự luận (AI)</div>
                            <div id="score-essay" class="text-lg sm:text-xl font-bold text-indigo-700">—</div>
                        </div>
                        <div class="p-3 bg-blue-50 rounded-xl border border-blue-200 col-span-2 sm:col-span-1">
                            <div class="text-xs text-blue-600 font-medium mb-1">Tổng điểm (Thang 10)</div>
                            <div id="score-total" class="text-2xl font-extrabold text-blue-700">--</div>
                        </div>
                    </div>
                    <div id="result-overall-comment" class="text-sm text-slate-700 bg-slate-50 border border-slate-200 rounded-xl p-3.5 flex items-start gap-2.5">
                        <i class="fa-solid fa-comment-dots text-blue-600 mt-0.5"></i>
                        <span id="overall-comment-text">Hãy xem phần sửa lỗi chi tiết bên dưới để cải thiện kiến thức.</span>
                    </div>
                    <!-- Bộ lọc kết quả: Xem tất cả / Chỉ xem câu sai -->
                    <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
                        <div class="flex items-center gap-2">
                            <button type="button" id="filter-result-all" onclick="filterExamResults('all')" class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-blue-600 text-white shadow-sm transition">
                                Xem tất cả
                            </button>
                            <button type="button" id="filter-result-wrong" onclick="filterExamResults('wrong')" class="px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-red-50 hover:text-red-700 transition">
                                <i class="fa-solid fa-filter mr-1"></i> Chỉ xem câu sai / cần sửa
                            </button>
                        </div>
                        <span id="wrong-count-label" class="text-xs font-medium text-slate-500"></span>
                    </div>
                </div>
            </div>

            <!-- Thanh điều hướng nhanh giữa các phần -->
            <div class="bg-white rounded-xl p-2 border border-slate-200 shadow-sm flex flex-wrap items-center justify-between gap-2 sticky top-[69px] z-20">
                <div class="flex flex-wrap gap-1.5">
                    <button id="nav-mcq" onclick="scrollToSection('section-mcq')" class="hidden text-xs sm:text-sm font-medium px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">
                        1. Trắc nghiệm
                    </button>
                    <button id="nav-tf" onclick="scrollToSection('section-tf')" class="hidden text-xs sm:text-sm font-medium px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">
                        2. Đúng / Sai
                    </button>
                    <button id="nav-short" onclick="scrollToSection('section-short')" class="hidden text-xs sm:text-sm font-medium px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">
                        3. Trả lời ngắn
                    </button>
                    <button id="nav-essay" onclick="scrollToSection('section-essay')" class="hidden text-xs sm:text-sm font-medium px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-blue-50 hover:text-blue-700 text-slate-700 transition">
                        4. Tự luận
                    </button>
                </div>
                <span id="exam-badge-meta" class="text-xs font-semibold px-2.5 py-1 rounded-md bg-slate-100 text-slate-600 hidden sm:inline-block"></span>
            </div>

            <!-- Tiêu đề đề thi -->
            <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm">
                <div class="flex flex-wrap items-center gap-2 mb-2">
                    <span id="exam-subject-badge" class="inline-flex items-center gap-1.5 text-xs font-semibold px-2.5 py-1 rounded-md bg-blue-50 text-blue-700 border border-blue-200">
                        Môn học
                    </span>
                    <span id="exam-diff-badge" class="inline-block text-xs font-semibold px-2.5 py-1 rounded-md bg-amber-50 text-amber-700 border border-amber-200">
                        Thông hiểu
                    </span>
                </div>
                <h2 id="exam-title" class="text-xl sm:text-2xl font-bold text-slate-900">Đề ôn tập tổng hợp</h2>
                <p class="text-slate-500 text-sm mt-1">Hãy đọc kỹ từng câu hỏi và chọn/điền câu trả lời chính xác nhất. Phần tự luận sẽ tự động thêm dòng khi bạn gõ.</p>
            </div>

            <!-- PHẦN 1: TRẮC NGHIỆM -->
            <div id="section-mcq" class="hidden space-y-4">
                <h3 class="text-lg font-bold text-slate-800 flex items-center gap-2 border-l-4 border-blue-600 pl-3">
                    Phần 1: Trắc nghiệm khách quan
                </h3>
                <div id="mcq-container" class="space-y-4"></div>
            </div>

            <!-- PHẦN 2: ĐÚNG / SAI -->
            <div id="section-tf" class="hidden space-y-4 pt-2">
                <h3 class="text-lg font-bold text-slate-800 flex items-center gap-2 border-l-4 border-blue-600 pl-3">
                    Phần 2: Câu hỏi Đúng / Sai
                </h3>
                <div id="tf-container" class="space-y-3"></div>
            </div>

            <!-- PHẦN 3: TRẢ LỜI NGẮN -->
            <div id="section-short" class="hidden space-y-4 pt-2">
                <h3 class="text-lg font-bold text-slate-800 flex items-center gap-2 border-l-4 border-blue-600 pl-3">
                    Phần 3: Trả lời ngắn
                </h3>
                <div id="short-container" class="space-y-4"></div>
            </div>

            <!-- PHẦN 4: TỰ LUẬN -->
            <div id="section-essay" class="hidden space-y-4 pt-2">
                <h3 class="text-lg font-bold text-slate-800 flex items-center gap-2 border-l-4 border-blue-600 pl-3">
                    Phần 4: Tự luận (Khung viết kẻ dòng tự giãn)
                </h3>
                <div id="essay-container" class="space-y-5"></div>
            </div>

            <!-- Khu vực nút Nộp bài -->
            <div id="submit-section" class="pt-4 pb-10 flex flex-col sm:flex-row items-center justify-center gap-3">
                <button id="submit-exam-btn" onclick="submitExam()"
                    class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-blue-600 hover:bg-blue-700 text-white font-semibold px-10 py-3.5 rounded-xl shadow-lg shadow-blue-200 transition transform active:scale-95 text-base">
                    <i class="fa-solid fa-check-double"></i>
                    Nộp bài & Chữa đề
                </button>
                <button id="retry-bottom-btn" onclick="retryExam()" class="hidden w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-white hover:bg-slate-50 text-slate-700 border border-slate-300 font-semibold px-6 py-3.5 rounded-xl transition text-base">
                    <i class="fa-solid fa-rotate-right"></i> Làm lại đề này
                </button>
            </div>
        </section>

        <!-- VIEW 4: LỊCH SỬ LÀM BÀI (LƯU TRONG LOCALSTORAGE) -->
        <section id="history-view" class="hidden animate-fade-in space-y-6">
            <!-- Thanh lọc theo loại & môn học -->
            <div class="bg-white rounded-xl p-3 border border-slate-200 shadow-sm space-y-2.5">
                <div class="flex items-center gap-2 overflow-x-auto no-scrollbar" id="history-type-filter-bar">
                    <button type="button" onclick="filterHistoryType('all')" data-htype="all" class="htype-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 text-white transition">Tất cả loại</button>
                    <button type="button" onclick="filterHistoryType('exam')" data-htype="exam" class="htype-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-600 hover:bg-slate-200 transition"><i class="fa-solid fa-file-pen mr-1"></i>Đề ôn tập</button>
                    <button type="button" onclick="filterHistoryType('photo')" data-htype="photo" class="htype-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-600 hover:bg-slate-200 transition"><i class="fa-solid fa-camera mr-1"></i>Chụp ảnh & Giải bài</button>
                </div>
                <div class="flex items-center gap-2 overflow-x-auto no-scrollbar" id="history-filter-bar">
                    <!-- Render bằng JS -->
                </div>
            </div>

            <!-- Danh sách lịch sử -->
            <div id="history-list" class="space-y-3">
                <!-- Render bằng JS -->
            </div>
        </section>

        <!-- VIEW 5: CHỤP ẢNH & GIẢI BÀI (GEMINI VISION) -->
        <section id="photo-view" class="hidden animate-fade-in space-y-6">
            <div class="text-center">
                <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-2">Chụp ảnh & Giải bài thông minh</h2>
                <p class="text-slate-600 text-sm sm:text-base max-w-2xl mx-auto">
                    Chụp trực tiếp hoặc tải ảnh bài tập / bài làm viết tay. AI sẽ nhận diện nội dung, giải chi tiết từng bước hoặc chấm & sửa lỗi cụ thể cho bạn.
                </p>
            </div>

            <!-- Chọn môn học cho ảnh -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-6">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                    <h3 class="font-bold text-slate-800 flex items-center gap-2 text-sm sm:text-base">
                        <i class="fa-solid fa-layer-group text-blue-600"></i> Chọn môn học
                    </h3>
                    <span id="photo-subject-indicator" class="text-xs font-semibold px-2.5 py-1 rounded-full bg-blue-50 text-blue-700 border border-blue-200">Toán học</span>
                </div>
                <div id="photo-subject-grid" class="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-6 gap-2">
                    <!-- Render bằng JS -->
                </div>
            </div>

            <!-- Khu vực Camera / Tải ảnh -->
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-4 sm:p-6 space-y-4">
                <div class="flex flex-wrap items-center gap-2.5">
                    <label class="cursor-pointer inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white font-semibold px-4 py-2.5 rounded-xl text-sm transition shadow-sm">
                        <i class="fa-solid fa-cloud-arrow-up"></i> Tải ảnh lên
                        <input type="file" id="photo-file-input" accept="image/jpeg,image/png,image/webp" class="hidden" onchange="handlePhotoFileSelect(event)">
                    </label>
                    <button type="button" onclick="openCamera()" class="inline-flex items-center gap-2 bg-indigo-600 hover:bg-indigo-700 text-white font-semibold px-4 py-2.5 rounded-xl text-sm transition shadow-sm">
                        <i class="fa-solid fa-camera"></i> Mở Camera chụp ảnh
                    </button>
                    <label class="cursor-pointer sm:hidden inline-flex items-center gap-2 bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold px-4 py-2.5 rounded-xl text-sm transition border border-slate-300">
                        <i class="fa-solid fa-mobile-screen"></i> Camera máy
                        <input type="file" accept="image/*" capture="environment" class="hidden" onchange="handlePhotoFileSelect(event)">
                    </label>
                </div>

                <!-- Khung kéo thả khi chưa có ảnh -->
                <div id="photo-dropzone"
                    ondragover="event.preventDefault(); this.classList.add('border-blue-500','bg-blue-50/50');"
                    ondragleave="this.classList.remove('border-blue-500','bg-blue-50/50');"
                    ondrop="handlePhotoDrop(event)"
                    class="border-2 border-dashed border-slate-300 rounded-2xl p-8 text-center text-slate-500 transition">
                    <i class="fa-regular fa-image text-4xl text-slate-300 mb-2"></i>
                    <p class="font-medium text-sm sm:text-base">Kéo thả ảnh bài tập vào đây (JPG, PNG, WebP)</p>
                    <p class="text-xs text-slate-400 mt-1">Hoặc sử dụng nút "Tải ảnh lên" / "Mở Camera chụp ảnh" ở trên</p>
                </div>

                <!-- Khung Camera trực tiếp -->
                <div id="camera-container" class="hidden space-y-3">
                    <div class="relative rounded-2xl overflow-hidden bg-slate-900 aspect-video max-h-[420px] flex items-center justify-center">
                        <video id="camera-video" autoplay playsinline class="w-full h-full object-contain"></video>
                    </div>
                    <div class="flex flex-wrap items-center justify-center gap-2.5">
                        <button type="button" onclick="capturePhotoFromCamera()" class="inline-flex items-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white font-bold px-6 py-2.5 rounded-xl shadow-md transition">
                            <i class="fa-solid fa-circle-dot"></i> Chụp ảnh
                        </button>
                        <button type="button" onclick="switchCameraFacing()" class="inline-flex items-center gap-2 bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold px-4 py-2.5 rounded-xl border border-slate-300 transition text-sm">
                            <i class="fa-solid fa-rotate"></i> Đổi camera trước/sau
                        </button>
                        <button type="button" onclick="closeCamera()" class="inline-flex items-center gap-2 bg-red-50 hover:bg-red-100 text-red-600 font-semibold px-4 py-2.5 rounded-xl border border-red-200 transition text-sm">
                            <i class="fa-solid fa-xmark"></i> Đóng
                        </button>
                    </div>
                </div>

                <!-- Khung xem trước ảnh đã chọn/chụp -->
                <div id="photo-preview-wrapper" class="hidden space-y-3">
                    <div class="relative bg-slate-100 rounded-2xl border border-slate-200 p-3 flex items-center justify-center overflow-hidden min-h-[200px] max-h-[460px]">
                        <img id="photo-preview-img" src="" alt="Ảnh bài tập xem trước" class="max-h-[420px] max-w-full object-contain rounded-xl transition-transform duration-200">
                    </div>
                    <div class="flex flex-wrap items-center justify-center gap-2">
                        <button type="button" onclick="rotatePhoto()" class="inline-flex items-center gap-1.5 bg-white hover:bg-slate-50 text-slate-700 border border-slate-300 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium transition">
                            <i class="fa-solid fa-rotate-right"></i> Xoay ảnh 90°
                        </button>
                        <button type="button" onclick="openCamera()" class="inline-flex items-center gap-1.5 bg-white hover:bg-slate-50 text-indigo-700 border border-indigo-200 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium transition">
                            <i class="fa-solid fa-camera-rotate"></i> Chụp lại
                        </button>
                        <button type="button" onclick="clearPhoto()" class="inline-flex items-center gap-1.5 bg-white hover:bg-red-50 text-red-600 border border-red-200 px-3.5 py-2 rounded-lg text-xs sm:text-sm font-medium transition">
                            <i class="fa-regular fa-trash-can"></i> Xóa ảnh
                        </button>
                    </div>
                </div>

                <!-- Ô ghi chú tùy chọn -->
                <div>
                    <label for="photo-note-input" class="block text-sm font-semibold text-slate-700 mb-1.5">
                        <i class="fa-regular fa-note-sticky text-blue-600 mr-1"></i> Ghi chú yêu cầu (tùy chọn)
                    </label>
                    <input type="text" id="photo-note-input"
                        placeholder="Ví dụ: Chỉ giải câu 2, giải thích dễ hiểu cho lớp 10, hoặc kiểm tra xem mình biến đổi dòng 3 đúng chưa..."
                        class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-100 outline-none text-sm transition">
                </div>

                <!-- Hai nút hành động chính -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                    <button type="button" id="btn-photo-solve" onclick="analyzePhoto('solve')" class="inline-flex items-center justify-center gap-2 bg-blue-600 hover:bg-blue-700 text-white font-bold px-6 py-3.5 rounded-xl shadow-md shadow-blue-200 transition text-sm sm:text-base">
                        <i class="fa-solid fa-wand-magic-sparkles"></i> Giải bài từng bước
                    </button>
                    <button type="button" id="btn-photo-grade" onclick="analyzePhoto('grade')" class="inline-flex items-center justify-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white font-bold px-6 py-3.5 rounded-xl shadow-md shadow-emerald-200 transition text-sm sm:text-base">
                        <i class="fa-solid fa-spell-check"></i> Chấm & sửa lỗi bài trong ảnh
                    </button>
                </div>
            </div>

            <!-- Khung kết quả AI Vision -->
            <div id="photo-result-card" class="hidden bg-white rounded-2xl shadow-sm border border-blue-200 overflow-hidden animate-fade-in">
                <div id="photo-result-header" class="bg-gradient-to-r from-blue-600 to-indigo-700 px-5 py-3.5 text-white flex flex-wrap items-center justify-between gap-2">
                    <h3 id="photo-result-title" class="font-bold text-base sm:text-lg flex items-center gap-2">
                        <i class="fa-solid fa-robot"></i> Kết quả từ AI
                    </h3>
                    <button type="button" onclick="saveCurrentPhotoToHistory()" id="save-photo-history-btn" class="bg-white/20 hover:bg-white/30 text-white text-xs font-semibold px-3 py-1.5 rounded-lg transition">
                        <i class="fa-regular fa-bookmark mr-1"></i> Lưu vào lịch sử
                    </button>
                </div>
                <div id="photo-result-body" class="p-5 sm:p-6 text-slate-800 text-sm sm:text-base leading-relaxed space-y-3"></div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-slate-200 py-4 text-center text-xs text-slate-500">
        StudyGen &copy; 2026 — Ứng dụng ôn thi đa môn thông minh hỗ trợ bởi Gemini AI.
    </footer>

    <!-- Modal Xác nhận (Thay thế confirm()) -->
    <div id="confirm-modal" class="hidden fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl animate-fade-in">
            <h3 id="modal-title" class="text-lg font-bold text-slate-900 mb-2">Xác nhận</h3>
            <p id="modal-message" class="text-sm text-slate-600 mb-5">Bạn có chắc muốn thực hiện thao tác này?</p>
            <div class="flex justify-end gap-2">
                <button onclick="closeConfirmModal()" class="px-4 py-2 text-sm font-medium text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-lg transition">Hủy</button>
                <button id="modal-confirm-btn" class="px-4 py-2 text-sm font-medium text-white bg-blue-600 hover:bg-blue-700 rounded-lg transition">Đồng ý</button>
            </div>
        </div>
    </div>

    <script>
        // ==========================================
        // DANH MỤC 11 MÔN HỌC & TÀI LIỆU MẪU RIÊNG
        // ==========================================
        const SUBJECTS = [
            {
                id: "toan",
                name: "Toán học",
                icon: "fa-square-root-variable",
                color: "blue",
                promptGuide: "Ưu tiên câu hỏi có công thức, tính toán rõ ràng, định lý và bài tập vận dụng ngắn gọn. Dùng ký hiệu toán học dễ đọc (ví dụ: x^2, căn bậc hai viết là √x).",
                tip: "AI sẽ ưu tiên sinh bài tập tính toán, công thức và định lý rõ ràng.",
                sample: `Hàm số bậc hai và Phương trình bậc hai một ẩn:
Phương trình bậc hai có dạng tổng quát: ax^2 + bx + c = 0 (với a ≠ 0).
Biệt thức Delta: Δ = b^2 - 4ac.
- Nếu Δ > 0: phương trình có hai nghiệm phân biệt x1 = (-b + √Δ) / (2a) và x2 = (-b - √Δ) / (2a).
- Nếu Δ = 0: phương trình có nghiệm kép x1 = x2 = -b / (2a).
- Nếu Δ < 0: phương trình vô nghiệm thực.

Hệ thức Vi-ét: Nếu x1, x2 là hai nghiệm của phương trình ax^2 + bx + c = 0 thì:
- Tổng hai nghiệm: S = x1 + x2 = -b / a
- Tích hai nghiệm: P = x1 * x2 = c / a

Đồ thị hàm số y = ax^2 + bx + c là một đường parabol có đỉnh I(-b/(2a); -Δ/(4a)). Nếu a > 0 bề lõm hướng lên trên, nếu a < 0 bề lõm hướng xuống dưới.`
            },
            {
                id: "van",
                name: "Ngữ văn",
                icon: "fa-feather-pointed",
                color: "rose",
                promptGuide: "Chú trọng đọc hiểu, giá trị nội dung, nghệ thuật, biện pháp tu từ, cảm thụ văn học và câu hỏi tự luận viết đoạn văn ngắn nghị luận/cảm nhận.",
                tip: "AI sẽ chú trọng biện pháp tu từ, ý nghĩa nghệ thuật và câu hỏi viết đoạn văn.",
                sample: `Biện pháp tu từ Ẩn dụ và Nhân hóa trong văn học:
1. Ẩn dụ là gọi tên sự vật, hiện tượng này bằng tên sự vật, hiện tượng khác có nét tương đồng với nó nhằm tăng sức gợi hình, gợi cảm cho sự diễn đạt.
Ví dụ trong thơ Hồ Chí Minh: "Ngày ngày mặt trời đi qua trên lăng / Thấy một mặt trời trong lăng rất đỏ". "Mặt trời" ở câu 1 là mặt trời tự nhiên, "mặt trời" ở câu 2 là ẩn dụ chỉ Bác Hồ - người soi sáng con đường cách mạng cho dân tộc.
Các kiểu ẩn dụ thường gặp: ẩn dụ hình thức, ẩn dụ cách thức, ẩn dụ phẩm chất, ẩn dụ chuyển đổi cảm giác.

2. Nhân hóa là gọi hoặc tả con vật, cây cối, đồ vật... bằng những từ ngữ vốn dùng để gọi hoặc tả con người; làm cho thế giới loài vật, đồ vật trở nên gần gũi với con người, biểu thị được những suy nghĩ, tình cảm của con người.
Ví dụ: "Trời nắng gắt, bác trâu già cần mẫn kéo cày trên cánh đồng."`
            },
            {
                id: "anh",
                name: "Tiếng Anh",
                icon: "fa-language",
                color: "indigo",
                promptGuide: "Kết hợp câu hỏi tiếng Anh (ngữ pháp, từ vựng, chọn đáp án điền vào chỗ trống, đọc hiểu) kèm giải thích rõ ràng bằng tiếng Việt.",
                tip: "AI sẽ tạo câu hỏi ngữ pháp/từ vựng/đọc hiểu bằng tiếng Anh kèm giải thích tiếng Việt.",
                sample: `Present Perfect Tense (Thì hiện tại hoàn thành) vs Past Simple (Thì quá khứ đơn):
1. Present Perfect: S + have/has + V3/ed.
   - Cách dùng: Diễn tả hành động bắt đầu trong quá khứ và còn tiếp diễn đến hiện tại, hoặc trải nghiệm không rõ thời gian.
   - Dấu hiệu: already, yet, just, ever, never, since (+ mốc thời gian), for (+ khoảng thời gian), recently.
   - Ví dụ: I have lived in Hue for five years.

2. Past Simple: S + V2/ed.
   - Cách dùng: Diễn tả hành động đã xảy ra và kết thúc hoàn toàn tại một thời điểm xác định trong quá khứ.
   - Dấu hiệu: yesterday, last week/month/year, ago, in 2020.
   - Ví dụ: I visited Hanoi last summer.

Lưu ý: Không dùng thì hiện tại hoàn thành với các trạng từ chỉ thời gian xác định trong quá khứ như "yesterday" hay "last year".`
            },
            {
                id: "ly",
                name: "Vật lý",
                icon: "fa-atom",
                color: "cyan",
                promptGuide: "Ưu tiên hiện tượng vật lý, định luật, đơn vị đo lường và bài tập vận dụng công thức tính toán cụ thể.",
                tip: "AI sẽ chú trọng định luật, đơn vị đo và bài tập áp dụng công thức.",
                sample: `Định luật Ôm và Công suất điện:
1. Định luật Ôm: Cường độ dòng điện (I) chạy qua dây dẫn tỉ lệ thuận với hiệu điện thế (U) đặt vào hai đầu dây dẫn và tỉ lệ nghịch với điện trở (R) của dây.
   Công thức: I = U / R (trong đó I tính bằng Ampe - A, U tính bằng Vôn - V, R tính bằng Ôm - Ω).

2. Đoạn mạch nối tiếp: I = I1 = I2; U = U1 + U2; R_tđ = R1 + R2.
3. Đoạn mạch song song: I = I1 + I2; U = U1 = U2; 1/R_tđ = 1/R1 + 1/R2.

4. Công suất điện: P = U * I = I^2 * R = U^2 / R (đơn vị: Oát - W).
   Điện năng tiêu thụ (công của dòng điện): A = P * t = U * I * t (đơn vị: Jun - J hoặc kWh).`
            },
            {
                id: "hoa",
                name: "Hóa học",
                icon: "fa-flask-vial",
                color: "emerald",
                promptGuide: "Chú trọng phương trình hóa học, tính chất chất hóa học, phản ứng đặc trưng và bài tập tính mol/khối lượng.",
                tip: "AI sẽ tập trung vào phương trình phản ứng, tính chất hóa học và bài tập mol.",
                sample: `Axit (Acid) và Bazơ (Base) - Phản ứng trung hòa:
- Axit là hợp chất mà phân tử gồm một hay nhiều nguyên tử hiđrô liên kết với gốc axit. Dung dịch axit làm quỳ tím chuyển sang màu đỏ. Ví dụ: HCl, H2SO4.
- Bazơ là hợp chất mà phân tử gồm một nguyên tử kim loại liên kết với một hay nhiều nhóm hiđrôxit (-OH). Dung dịch bazơ (kiềm) làm quỳ tím chuyển sang màu xanh, phenolphtalein không màu chuyển sang màu hồng. Ví dụ: NaOH, Ca(OH)2.

Phản ứng trung hòa: Là phản ứng giữa axit và bazơ tạo thành muối và nước.
Ví dụ: HCl + NaOH -> NaCl + H2O.
Lưu ý về nồng độ mol: C_M = n / V (với n là số mol chất tan, V là thể tích dung dịch tính bằng lít).`
            },
            {
                id: "sinh",
                name: "Sinh học",
                icon: "fa-dna",
                color: "green",
                promptGuide: "Chú trọng cơ chế sinh học, cấu tạo tế bào/cơ quan, quá trình sinh lý và ý nghĩa thực tiễn.",
                tip: "AI sẽ tập trung vào cơ chế sinh học, cấu tạo và quá trình trao đổi chất.",
                sample: `Quang hợp là quá trình sinh học quan trọng bậc nhất trên Trái Đất, diễn ra chủ yếu ở lục lạp của tế bào thực vật, tảo và một số vi khuẩn lam. Thực vật sử dụng năng lượng ánh sáng mặt trời để tổng hợp chất hữu cơ (glucozo - C6H12O6) từ H2O và CO2, giải phóng khí O2.

Phương trình tổng quát: 6CO2 + 12H2O + Ánh sáng -> C6H12O6 + 6O2 + 6H2O.

Quang hợp gồm 2 pha:
1. Pha sáng: Diễn ra trên màng tilacoit, cần ánh sáng. Thực hiện quang phân li nước giải phóng O2, tạo ATP và NADPH cho pha tối.
2. Pha tối (chu trình Calvin): Diễn ra trong chất nền (stroma), cố định CO2 thành đường glucozo nhờ ATP và NADPH từ pha sáng.`
            },
            {
                id: "su",
                name: "Lịch sử",
                icon: "fa-landmark",
                color: "amber",
                promptGuide: "Chú trọng mốc thời gian, sự kiện lịch sử, nhân vật lịch sử, nguyên nhân, diễn biến và ý nghĩa lịch sử.",
                tip: "AI sẽ nhấn mạnh các mốc thời gian, sự kiện, nhân vật và ý nghĩa lịch sử.",
                sample: `Cách mạng tháng Tám năm 1945 tại Việt Nam:
- Hoàn cảnh: Giữa tháng 8/1945, Nhật Bản đầu hàng Đồng minh không điều kiện, tạo ra thời cơ "ngàn năm có một" cho nhân dân Việt Nam đứng lên giành độc lập.
- Diễn biến chính:
  + Ngày 14 đến 18/8/1945: Bốn tỉnh giành chính quyền sớm nhất là Bắc Giang, Hải Dương, Hà Tĩnh, Quảng Nam.
  + Ngày 19/8/1945: Khởi nghĩa giành chính quyền thành công ở Hà Nội.
  + Ngày 23/8/1945: Khởi nghĩa thắng lợi ở Huế.
  + Ngày 25/8/1945: Khởi nghĩa thắng lợi ở Sài Gòn.
  + Ngày 2/9/1945: Tại Quảng trường Ba Đình (Hà Nội), Chủ tịch Hồ Chí Minh đọc bản Tuyên ngôn Độc lập, khai sinh ra nước Việt Nam Dân chủ Cộng hòa.`
            },
            {
                id: "dia",
                name: "Địa lý",
                icon: "fa-earth-asia",
                color: "teal",
                promptGuide: "Chú trọng vị trí địa lý, đặc điểm khí hậu/địa hình, phân bố dân cư, kinh tế và mối quan hệ tự nhiên - xã hội.",
                tip: "AI sẽ chú trọng vị trí địa lý, khí hậu, vùng kinh tế và đặc điểm tự nhiên.",
                sample: `Đặc điểm khí hậu Việt Nam:
Việt Nam có khí hậu nhiệt đới ẩm gió mùa.
- Tính chất nhiệt đới: Tổng bức xạ lớn, nhiệt độ trung bình năm trên 20°C (trừ vùng núi cao), số giờ nắng đạt từ 1400 - 3000 giờ/năm.
- Tính chất ẩm: Lượng mưa trung bình năm lớn từ 1500 - 2000 mm, độ ẩm không khí cao trên 80%.
- Tính chất gió mùa: Chịu ảnh hưởng của 2 mùa gió chính là gió mùa mùa đông (hướng Đông Bắc, lạnh khô nửa đầu mùa, lạnh ẩm nửa sau mùa) và gió mùa mùa hạ (hướng Tây Nam, nóng ẩm gây mưa lớn).

Sự phân hóa khí hậu: Khí hậu có sự phân hóa rõ rệt theo chiều Bắc - Nam (miền Bắc có mùa đông lạnh, miền Nam nóng quanh năm), theo chiều Đông - Tây và theo độ cao địa hình.`
            },
            {
                id: "tin",
                name: "Tin học",
                icon: "fa-laptop-code",
                color: "violet",
                promptGuide: "Chú trọng khái niệm khoa học máy tính, thuật toán, cấu trúc điều khiển/lập trình, logic và an toàn thông tin.",
                tip: "AI sẽ tập trung vào thuật toán, tư duy lập trình, logic và kiến thức công nghệ.",
                sample: `Cấu trúc rẽ nhánh và Vòng lặp trong lập trình Python:
1. Cấu trúc rẽ nhánh (if - elif - else): Cho phép chương trình thực hiện các khối lệnh khác nhau dựa trên điều kiện đúng (True) hoặc sai (False).
   Ví dụ:
   if diem >= 8.0: print("Giỏi")
   elif diem >= 6.5: print("Khá")
   else: print("Cần cố gắng")

2. Vòng lặp for: Dùng khi biết trước số lần lặp (thường kết hợp với hàm range(n) để lặp n lần từ 0 đến n-1).
3. Vòng lặp while: Dùng khi không biết trước số lần lặp, khối lệnh sẽ chạy cho đến khi điều kiện trở thành False. Cần chú ý cập nhật biến điều kiện để tránh lặp vô hạn.`
            },
            {
                id: "gdcd",
                name: "GDCD",
                icon: "fa-scale-balanced",
                color: "orange",
                promptGuide: "Chú trọng quy định pháp luật, quyền và nghĩa vụ công dân, chuẩn mực đạo đức và bài tập tình huống thực tế.",
                tip: "AI sẽ ưu tiên quyền/nghĩa vụ công dân, đạo đức và câu hỏi xử lý tình huống.",
                sample: `Quyền và nghĩa vụ cơ bản của công dân trong Hiến pháp:
1. Quyền được pháp luật bảo hộ về tính mạng, sức khỏe, danh dự và nhân phẩm: Không ai được xâm phạm tới tính mạng, sức khỏe, danh dự của người khác. Mọi hành vi bạo lực học đường hay xúc phạm trên mạng xã hội đều vi phạm pháp luật.
2. Quyền bất khả xâm phạm về chỗ ở: Không ai được tự ý vào chỗ ở của người khác nếu không được người đó đồng ý, trừ trường hợp do luật định (ví dụ khám xét theo lệnh của cơ quan có thẩm quyền).
3. Nghĩa vụ tuân thủ Hiến pháp và pháp luật: Công dân có trách nhiệm sống và làm việc theo pháp luật, tôn trọng quyền của người khác và đóng góp vào lợi ích chung của cộng đồng.`
            },
            {
                id: "khac",
                name: "Khác (tự nhập)",
                icon: "fa-shapes",
                color: "slate",
                promptGuide: "Bám sát thuật ngữ, khái niệm cốt lõi và cấu trúc kiến thức trong tài liệu người dùng cung cấp.",
                tip: "Hãy nhập tên môn học cụ thể của bạn ở ô phía trên để AI hiểu rõ ngữ cảnh.",
                sample: `Kỹ năng quản lý thời gian hiệu quả - Phương pháp Pomodoro:
Phương pháp Pomodoro là kỹ thuật quản lý thời gian do Francesco Cirillo phát triển vào cuối những năm 1980. Kỹ thuật này sử dụng bộ đếm thời gian để chia công việc thành các khoảng thời gian tập trung cao độ, thường dài 25 phút (gọi là 1 Pomodoro), cách nhau bằng những khoảng nghỉ ngắn 5 phút. Sau khi hoàn thành 4 Pomodoro liên tiếp, bạn sẽ được nghỉ dài hơn từ 15 đến 30 phút.
Lợi ích: Giúp giảm sự mệt mỏi tinh thần, hạn chế xao nhãng từ điện thoại/mạng xã hội và cải thiện khả năng ước lượng thời gian hoàn thành công việc.`
            }
        ];

        // ==========================================
        // CẤU HÌNH API & TRẠNG THÁI ỨNG DỤNG
        // ==========================================
        const apiKey = ""; // Canvas sẽ tự động cung cấp khóa API trong runtime
        const GEMINI_MODEL = "gemini-3-flash-preview";
        const HISTORY_KEY = "studygen_history_v1";

        let selectedSubjectId = "toan";
        let selectedDifficulty = "Thông hiểu";
        let currentMaterial = "";
        let currentExam = null;
        let userAnswers = { mcq: {}, tf: {}, short: {}, essay: {} };
        let isSubmitted = false;
        let currentHistoryFilter = "all";
        let currentHistoryTypeFilter = "all";
        let essayScores = {};

        // State cho tính năng Chụp ảnh & Giải bài
        let photoSubjectId = "toan";
        let currentPhotoBase64 = "";
        let currentPhotoMime = "image/jpeg";
        let currentPhotoRotation = 0;
        let cameraStream = null;
        let currentFacingMode = "environment";
        let lastPhotoResult = null;
        let currentWrongCount = 0;

        // Timer state
        let timerInterval = null;
        let elapsedSeconds = 0;
        let isTimerPaused = false;

        // ==========================================
        // KHỞI TẠO GIAO DIỆN CHỌN MÔN HỌC
        // ==========================================
        function getActiveSubject() {
            const sub = SUBJECTS.find(s => s.id === selectedSubjectId) || SUBJECTS[0];
            if (sub.id === "khac") {
                const customName = document.getElementById("custom-subject-input").value.trim();
                return { ...sub, displayName: customName || "Môn học khác" };
            }
            return { ...sub, displayName: sub.name };
        }

        function renderSubjectGrid() {
            const grid = document.getElementById("subject-grid");
            grid.innerHTML = SUBJECTS.map(s => {
                const isActive = s.id === selectedSubjectId;
                return `
                    <button type="button" onclick="selectSubject('${s.id}')"
                        class="flex flex-col items-center justify-center gap-1.5 p-3 rounded-xl border transition text-center ${
                            isActive
                                ? "border-blue-600 bg-blue-50 text-blue-700 ring-2 ring-blue-100 shadow-sm"
                                : "border-slate-200 bg-white text-slate-700 hover:border-blue-300 hover:bg-slate-50"
                        }">
                        <i class="fa-solid ${s.icon} text-lg ${isActive ? "text-blue-600" : "text-slate-500"}"></i>
                        <span class="text-xs font-semibold leading-tight">${s.name}</span>
                    </button>
                `;
            }).join("");

            const active = SUBJECTS.find(s => s.id === selectedSubjectId);
            document.getElementById("selected-subject-indicator").textContent = `Đang chọn: ${active.name}`;
            document.getElementById("subject-tip-text").textContent = `Mẹo (${active.name}): ${active.tip}`;

            const customWrap = document.getElementById("custom-subject-wrapper");
            if (selectedSubjectId === "khac") {
                customWrap.classList.remove("hidden");
            } else {
                customWrap.classList.add("hidden");
            }
        }

        function selectSubject(id) {
            selectedSubjectId = id;
            renderSubjectGrid();
        }

        function selectDifficulty(diff) {
            selectedDifficulty = diff;
            document.querySelectorAll(".diff-btn").forEach(btn => {
                if (btn.dataset.diff === diff) {
                    btn.className = "diff-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition bg-blue-600 text-white shadow-sm";
                } else {
                    btn.className = "diff-btn px-3 py-1.5 rounded-lg text-xs font-semibold transition text-slate-600 hover:bg-slate-100";
                }
            });
        }

        // Xử lý tải file .txt
        function handleFileUpload(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            if (!file.name.toLowerCase().endsWith(".txt")) {
                showToast("Vui lòng chỉ chọn tệp văn bản có đuôi .txt", "warning");
                return;
            }
            const reader = new FileReader();
            reader.onload = e => {
                document.getElementById("material-input").value = e.target.result || "";
                updateCharCount();
                showToast(`Đã tải nội dung từ tệp "${file.name}"`, "success");
            };
            reader.onerror = () => {
                showToast("Không thể đọc tệp đã chọn.", "error");
            };
            reader.readAsText(file, "UTF-8");
            event.target.value = "";
        }

        // ==========================================
        // TIỆN ÍCH GIAO DIỆN (TOAST, MODAL, TIMER)
        // ==========================================
        function showToast(message, type = "info") {
            const container = document.getElementById("toast-container");
            const colors = {
                info: "bg-slate-800 text-white",
                success: "bg-emerald-600 text-white",
                warning: "bg-amber-500 text-white",
                error: "bg-red-600 text-white"
            };
            const icons = {
                info: "fa-circle-info",
                success: "fa-circle-check",
                warning: "fa-triangle-exclamation",
                error: "fa-circle-xmark"
            };
            const toast = document.createElement("div");
            toast.className = `${colors[type]} px-4 py-3 rounded-xl shadow-lg flex items-center gap-2.5 text-sm font-medium pointer-events-auto animate-fade-in`;
            toast.innerHTML = `<i class="fa-solid ${icons[type]}"></i><span>${message}</span>`;
            container.appendChild(toast);
            setTimeout(() => {
                toast.style.opacity = "0";
                toast.style.transition = "opacity 0.3s ease";
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        function showConfirmModal(title, message, onConfirm) {
            document.getElementById("modal-title").textContent = title;
            document.getElementById("modal-message").textContent = message;
            const confirmBtn = document.getElementById("modal-confirm-btn");
            confirmBtn.onclick = () => {
                closeConfirmModal();
                onConfirm();
            };
            document.getElementById("confirm-modal").classList.remove("hidden");
        }

        function closeConfirmModal() {
            document.getElementById("confirm-modal").classList.add("hidden");
        }

        function updateCharCount() {
            const val = document.getElementById("material-input").value;
            document.getElementById("char-count").textContent = `${val.length.toLocaleString("vi-VN")} ký tự`;
        }

        document.getElementById("material-input").addEventListener("input", updateCharCount);

        function loadSampleMaterial() {
            const active = getActiveSubject();
            document.getElementById("material-input").value = active.sample;
            updateCharCount();
            showToast(`Đã nạp tài liệu mẫu môn ${active.displayName}!`, "success");
        }

        function clearMaterial() {
            document.getElementById("material-input").value = "";
            updateCharCount();
        }

        function scrollToSection(id) {
            const el = document.getElementById(id);
            if (el) {
                const offset = 125;
                const y = el.getBoundingClientRect().top + window.scrollY - offset;
                window.scrollTo({ top: y, behavior: "smooth" });
            }
        }

        function formatTime(totalSeconds) {
            const mins = Math.floor(totalSeconds / 60).toString().padStart(2, "0");
            const secs = (totalSeconds % 60).toString().padStart(2, "0");
            return `${mins}:${secs}`;
        }

        function startTimer() {
            stopTimer();
            elapsedSeconds = 0;
            isTimerPaused = false;
            document.getElementById("timer-display").textContent = "00:00";
            document.getElementById("toggle-timer-btn").innerHTML = `<i class="fa-solid fa-pause"></i>`;
            timerInterval = setInterval(() => {
                if (!isTimerPaused) {
                    elapsedSeconds++;
                    document.getElementById("timer-display").textContent = formatTime(elapsedSeconds);
                }
            }, 1000);
        }

        function stopTimer() {
            if (timerInterval) {
                clearInterval(timerInterval);
                timerInterval = null;
            }
        }

        function toggleTimer() {
            isTimerPaused = !isTimerPaused;
            const btn = document.getElementById("toggle-timer-btn");
            if (isTimerPaused) {
                btn.innerHTML = `<i class="fa-solid fa-play text-blue-600"></i>`;
                showToast("Đã tạm dừng đồng hồ", "info");
            } else {
                btn.innerHTML = `<i class="fa-solid fa-pause"></i>`;
                showToast("Tiếp tục tính giờ", "info");
            }
        }

        function confirmGoHome() {
            if (!document.getElementById("exam-view").classList.contains("hidden") && !isSubmitted) {
                showConfirmModal(
                    "Quay về trang tạo đề?",
                    "Bài làm hiện tại của bạn chưa được nộp. Bạn có chắc muốn thoát?",
                    goHome
                );
            } else {
                goHome();
            }
        }

        function hideAllViews() {
            stopCameraIfActive();
            document.getElementById("setup-view").classList.add("hidden");
            document.getElementById("loading-view").classList.add("hidden");
            document.getElementById("exam-view").classList.add("hidden");
            document.getElementById("history-view").classList.add("hidden");
            document.getElementById("photo-view").classList.add("hidden");
            document.getElementById("exam-header-controls").classList.add("hidden");
            updateNavActiveState("");
        }

        function updateNavActiveState(activeTab) {
            const tabs = {
                setup: document.getElementById("nav-tab-setup"),
                photo: document.getElementById("nav-tab-photo"),
                history: document.getElementById("history-nav-btn")
            };
            Object.entries(tabs).forEach(([key, el]) => {
                if (!el) return;
                if (key === activeTab) {
                    el.className = "inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition bg-white text-blue-700 shadow-sm";
                } else {
                    el.className = "inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition text-slate-600 hover:text-blue-700";
                }
            });
        }

        function goHome() {
            stopTimer();
            hideAllViews();
            document.getElementById("setup-view").classList.remove("hidden");
            updateNavActiveState("setup");
            window.scrollTo({ top: 0, behavior: "smooth" });
        }

        function openPhotoView() {
            stopTimer();
            hideAllViews();
            renderPhotoSubjectGrid();
            document.getElementById("photo-view").classList.remove("hidden");
            updateNavActiveState("photo");
            window.scrollTo({ top: 0, behavior: "smooth" });
        }

        // Auto-grow cho textarea kẻ dòng
        function autoGrow(textarea) {
            textarea.style.height = "auto";
            const minH = 160;
            const scrollH = Math.max(minH, Math.ceil(textarea.scrollHeight / 32) * 32);
            textarea.style.height = `${scrollH}px`;
        }

        // ==========================================
        // GỌI GEMINI API (VỚI EXPONENTIAL BACKOFF)
        // ==========================================
        async function callGeminiAPI(payload, maxRetries = 3) {
            const url = `https://generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent?key=${apiKey}`;
            let delay = 1000;

            for (let attempt = 0; attempt <= maxRetries; attempt++) {
                try {
                    const response = await fetch(url, {
                        method: "POST",
                        headers: { "Content-Type": "application/json" },
                        body: JSON.stringify(payload)
                    });

                    if (!response.ok) throw new Error(`HTTP ${response.status}`);
                    const result = await response.json();
                    const text = result?.candidates?.[0]?.content?.parts?.[0]?.text;
                    if (!text) throw new Error("Không nhận được dữ liệu từ AI");
                    return text;
                } catch (err) {
                    if (attempt === maxRetries) throw err;
                    await new Promise(res => setTimeout(res, delay));
                    delay *= 2;
                }
            }
        }

        // ==========================================
        // 1. TẠO ĐỀ ÔN TẬP THEO ĐẶC THÙ MÔN HỌC
        // ==========================================
        async function generateExam() {
            const material = document.getElementById("material-input").value.trim();
            const cMcq = parseInt(document.getElementById("count-mcq").value) || 0;
            const cTf = parseInt(document.getElementById("count-tf").value) || 0;
            const cShort = parseInt(document.getElementById("count-short").value) || 0;
            const cEssay = parseInt(document.getElementById("count-essay").value) || 0;

            if (material.length < 40) {
                showToast("Vui lòng nhập nội dung tài liệu dài hơn (hoặc bấm 'Dùng tài liệu mẫu').", "warning");
                return;
            }
            if (cMcq + cTf + cShort + cEssay === 0) {
                showToast("Vui lòng chọn ít nhất 1 câu hỏi cho đề thi.", "warning");
                return;
            }

            const activeSubject = getActiveSubject();
            currentMaterial = material;

            hideAllViews();
            document.getElementById("loading-title").textContent = `Đang tạo đề môn ${activeSubject.displayName}...`;
            document.getElementById("loading-subtitle").textContent = `Mức độ: ${selectedDifficulty}. AI đang biên soạn câu hỏi bám sát đặc thù bộ môn kèm đáp án chi tiết.`;
            document.getElementById("loading-view").classList.remove("hidden");

            const prompt = `Bạn là giáo viên giàu kinh nghiệm môn "${activeSubject.displayName}".
Hãy tạo một đề ôn tập ở mức độ khó: "${selectedDifficulty}".
Đặc thù bộ môn cần tuân thủ: ${activeSubject.promptGuide}

Dựa trên nội dung tài liệu sau đây, hãy biên soạn đề thi gồm:
- ${cMcq} câu trắc nghiệm (4 lựa chọn A, B, C, D)
- ${cTf} câu Đúng / Sai
- ${cShort} câu trả lời ngắn (đáp án ngắn gọn 1-5 từ, một con số hoặc biểu thức)
- ${cEssay} câu tự luận (kèm các ý chính/dàn ý chấm điểm)

Tài liệu gốc:
"""
${material}
"""`;

            const schema = {
                type: "OBJECT",
                properties: {
                    title: { type: "STRING", description: "Tiêu đề ngắn gọn của đề ôn tập" },
                    mcq: {
                        type: "ARRAY",
                        items: {
                            type: "OBJECT",
                            properties: {
                                question: { type: "STRING" },
                                options: { type: "ARRAY", items: { type: "STRING" }, description: "Đúng 4 phương án trả lời" },
                                correctIndex: { type: "INTEGER", description: "Chỉ số đáp án đúng từ 0 đến 3" },
                                explanation: { type: "STRING" }
                            },
                            required: ["question", "options", "correctIndex", "explanation"]
                        }
                    },
                    trueFalse: {
                        type: "ARRAY",
                        items: {
                            type: "OBJECT",
                            properties: {
                                statement: { type: "STRING" },
                                isTrue: { type: "BOOLEAN" },
                                explanation: { type: "STRING" }
                            },
                            required: ["statement", "isTrue", "explanation"]
                        }
                    },
                    shortAnswer: {
                        type: "ARRAY",
                        items: {
                            type: "OBJECT",
                            properties: {
                                question: { type: "STRING" },
                                correctAnswer: { type: "STRING" },
                                explanation: { type: "STRING" }
                            },
                            required: ["question", "correctAnswer", "explanation"]
                        }
                    },
                    essay: {
                        type: "ARRAY",
                        items: {
                            type: "OBJECT",
                            properties: {
                                question: { type: "STRING" },
                                keyPoints: { type: "STRING", description: "Dàn ý hoặc các ý chính cần đạt" }
                            },
                            required: ["question", "keyPoints"]
                        }
                    }
                },
                required: ["title", "mcq", "trueFalse", "shortAnswer", "essay"]
            };

            try {
                const jsonText = await callGeminiAPI({
                    contents: [{ parts: [{ text: prompt }] }],
                    generationConfig: {
                        responseMimeType: "application/json",
                        responseSchema: schema
                    }
                });

                const examData = JSON.parse(jsonText);
                currentExam = {
                    ...examData,
                    subjectId: activeSubject.id,
                    subjectName: activeSubject.displayName,
                    subjectIcon: activeSubject.icon,
                    difficulty: selectedDifficulty
                };
                isSubmitted = false;
                userAnswers = { mcq: {}, tf: {}, short: {}, essay: {} };
                renderExam();
                hideAllViews();
                document.getElementById("exam-view").classList.remove("hidden");
                document.getElementById("exam-header-controls").classList.remove("hidden");
                startTimer();
                window.scrollTo({ top: 0, behavior: "smooth" });
                showToast(`Tạo đề môn ${activeSubject.displayName} thành công!`, "success");
            } catch (error) {
                console.error(error);
                goHome();
                showToast("Có lỗi xảy ra khi gọi AI tạo đề. Vui lòng thử lại!", "error");
            }
        }

        // ==========================================
        // 2. HIỂN THỊ ĐỀ THI
        // ==========================================
        function renderExam() {
            document.getElementById("exam-title").textContent = currentExam.title || "Đề ôn tập tổng hợp";
            document.getElementById("exam-subject-badge").innerHTML = `<i class="fa-solid ${currentExam.subjectIcon || 'fa-book'}"></i> ${currentExam.subjectName || "Tổng hợp"}`;
            document.getElementById("exam-diff-badge").textContent = `Mức độ: ${currentExam.difficulty || "Thông hiểu"}`;
            document.getElementById("exam-badge-meta").textContent = `${currentExam.subjectName || ""} • ${currentExam.difficulty || ""}`;

            document.getElementById("result-summary").classList.add("hidden");
            document.getElementById("submit-exam-btn").classList.remove("hidden");
            document.getElementById("retry-bottom-btn").classList.add("hidden");

            const letters = ["A", "B", "C", "D"];

            // Phần 1: Trắc nghiệm
            const mcqList = currentExam.mcq || [];
            const secMcq = document.getElementById("section-mcq");
            const navMcq = document.getElementById("nav-mcq");
            const mcqContainer = document.getElementById("mcq-container");
            mcqContainer.innerHTML = "";
            if (mcqList.length > 0) {
                secMcq.classList.remove("hidden");
                navMcq.classList.remove("hidden");
                mcqList.forEach((q, idx) => {
                    const card = document.createElement("div");
                    card.id = `mcq-card-${idx}`;
                    card.className = "exam-q-card bg-white rounded-2xl p-5 border border-slate-200 shadow-sm";
                    let optionsHtml = q.options.map((opt, oIdx) => `
                        <button type="button" id="mcq-opt-${idx}-${oIdx}" onclick="selectMcq(${idx}, ${oIdx})"
                            class="w-full text-left p-3.5 rounded-xl border border-slate-200 hover:border-blue-400 hover:bg-blue-50/50 transition flex items-start gap-3 text-sm sm:text-base">
                            <span class="w-7 h-7 rounded-lg bg-slate-100 text-slate-700 font-bold flex items-center justify-center shrink-0 text-xs sm:text-sm">${letters[oIdx] || oIdx + 1}</span>
                            <span class="pt-0.5 text-slate-800">${opt}</span>
                        </button>
                    `).join("");

                    card.innerHTML = `
                        <div class="font-semibold text-slate-900 mb-3.5 text-sm sm:text-base">
                            <span class="text-blue-600 mr-1.5">Câu ${idx + 1}:</span>${q.question}
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">${optionsHtml}</div>
                        <div id="mcq-feedback-${idx}" class="hidden mt-3.5 p-3 rounded-xl text-sm"></div>
                    `;
                    mcqContainer.appendChild(card);
                });
            } else {
                secMcq.classList.add("hidden");
                navMcq.classList.add("hidden");
            }

            // Phần 2: Đúng / Sai
            const tfList = currentExam.trueFalse || [];
            const secTf = document.getElementById("section-tf");
            const navTf = document.getElementById("nav-tf");
            const tfContainer = document.getElementById("tf-container");
            tfContainer.innerHTML = "";
            if (tfList.length > 0) {
                secTf.classList.remove("hidden");
                navTf.classList.remove("hidden");
                tfList.forEach((q, idx) => {
                    const card = document.createElement("div");
                    card.id = `tf-card-${idx}`;
                    card.className = "exam-q-card bg-white rounded-2xl p-5 border border-slate-200 shadow-sm";
                    card.innerHTML = `
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <div class="font-medium text-slate-900 text-sm sm:text-base flex-1">
                                <span class="text-blue-600 font-semibold mr-1.5">Câu ${idx + 1}:</span>${q.statement}
                            </div>
                            <div class="flex items-center gap-2 shrink-0">
                                <button type="button" id="tf-btn-${idx}-true" onclick="selectTf(${idx}, true)"
                                    class="px-5 py-2 rounded-xl border border-slate-200 font-semibold text-sm text-slate-700 hover:border-blue-400 hover:bg-blue-50 transition">
                                    Đúng
                                </button>
                                <button type="button" id="tf-btn-${idx}-false" onclick="selectTf(${idx}, false)"
                                    class="px-5 py-2 rounded-xl border border-slate-200 font-semibold text-sm text-slate-700 hover:border-blue-400 hover:bg-blue-50 transition">
                                    Sai
                                </button>
                            </div>
                        </div>
                        <div id="tf-feedback-${idx}" class="hidden mt-3.5 p-3 rounded-xl text-sm"></div>
                    `;
                    tfContainer.appendChild(card);
                });
            } else {
                secTf.classList.add("hidden");
                navTf.classList.add("hidden");
            }

            // Phần 3: Trả lời ngắn
            const shortList = currentExam.shortAnswer || [];
            const secShort = document.getElementById("section-short");
            const navShort = document.getElementById("nav-short");
            const shortContainer = document.getElementById("short-container");
            shortContainer.innerHTML = "";
            if (shortList.length > 0) {
                secShort.classList.remove("hidden");
                navShort.classList.remove("hidden");
                shortList.forEach((q, idx) => {
                    const card = document.createElement("div");
                    card.id = `short-card-${idx}`;
                    card.className = "exam-q-card bg-white rounded-2xl p-5 border border-slate-200 shadow-sm";
                    card.innerHTML = `
                        <div class="font-semibold text-slate-900 mb-3 text-sm sm:text-base">
                            <span class="text-blue-600 mr-1.5">Câu ${idx + 1}:</span>${q.question}
                        </div>
                        <input type="text" id="short-input-${idx}" oninput="userAnswers.short[${idx}] = this.value"
                            placeholder="Nhập câu trả lời ngắn của bạn..."
                            class="w-full sm:max-w-md px-4 py-2.5 rounded-xl border border-slate-300 focus:border-blue-500 focus:ring-2 focus:ring-blue-100 outline-none text-sm sm:text-base transition">
                        <div id="short-feedback-${idx}" class="hidden mt-3.5 p-3 rounded-xl text-sm"></div>
                    `;
                    shortContainer.appendChild(card);
                });
            } else {
                secShort.classList.add("hidden");
                navShort.classList.add("hidden");
            }

            // Phần 4: Tự luận (Giấy vở kẻ dòng tự giãn)
            const essayList = currentExam.essay || [];
            const secEssay = document.getElementById("section-essay");
            const navEssay = document.getElementById("nav-essay");
            const essayContainer = document.getElementById("essay-container");
            essayContainer.innerHTML = "";
            if (essayList.length > 0) {
                secEssay.classList.remove("hidden");
                navEssay.classList.remove("hidden");
                essayList.forEach((q, idx) => {
                    const card = document.createElement("div");
                    card.id = `essay-card-${idx}`;
                    card.className = "exam-q-card bg-white rounded-2xl p-5 border border-slate-200 shadow-sm";
                    card.innerHTML = `
                        <div class="font-semibold text-slate-900 mb-2 text-sm sm:text-base">
                            <span class="text-blue-600 mr-1.5">Câu ${idx + 1}:</span>${q.question}
                        </div>
                        <p class="text-xs text-slate-500 mb-3"><i class="fa-solid fa-pen-nib mr-1"></i> Trang giấy kẻ dòng sẽ tự động mở rộng khi bạn viết dài hơn.</p>
                        <div class="border border-slate-300 rounded-xl overflow-hidden shadow-inner focus-within:border-blue-500 focus-within:ring-2 focus-within:ring-blue-100 transition">
                            <textarea id="essay-input-${idx}" rows="5"
                                oninput="autoGrow(this); userAnswers.essay[${idx}] = this.value;"
                                class="w-full lined-paper block"
                                placeholder="Bắt đầu viết bài làm tự luận của bạn tại đây..."></textarea>
                        </div>
                        <div id="essay-feedback-${idx}" class="hidden mt-4 p-4 rounded-xl bg-blue-50 border border-blue-200 text-sm text-slate-800 space-y-2"></div>
                    `;
                    essayContainer.appendChild(card);
                });
            } else {
                secEssay.classList.add("hidden");
                navEssay.classList.add("hidden");
            }
        }

        function selectMcq(qIdx, oIdx) {
            if (isSubmitted) return;
            userAnswers.mcq[qIdx] = oIdx;
            const opts = currentExam.mcq[qIdx].options;
            opts.forEach((_, i) => {
                const btn = document.getElementById(`mcq-opt-${qIdx}-${i}`);
                const badge = btn.querySelector("span");
                if (i === oIdx) {
                    btn.className = "w-full text-left p-3.5 rounded-xl border-2 border-blue-600 bg-blue-50 transition flex items-start gap-3 text-sm sm:text-base shadow-sm";
                    badge.className = "w-7 h-7 rounded-lg bg-blue-600 text-white font-bold flex items-center justify-center shrink-0 text-xs sm:text-sm";
                } else {
                    btn.className = "w-full text-left p-3.5 rounded-xl border border-slate-200 hover:border-blue-400 hover:bg-blue-50/50 transition flex items-start gap-3 text-sm sm:text-base";
                    badge.className = "w-7 h-7 rounded-lg bg-slate-100 text-slate-700 font-bold flex items-center justify-center shrink-0 text-xs sm:text-sm";
                }
            });
        }

        function selectTf(qIdx, value) {
            if (isSubmitted) return;
            userAnswers.tf[qIdx] = value;
            const btnTrue = document.getElementById(`tf-btn-${qIdx}-true`);
            const btnFalse = document.getElementById(`tf-btn-${qIdx}-false`);
            if (value === true) {
                btnTrue.className = "px-5 py-2 rounded-xl border-2 border-blue-600 bg-blue-600 text-white font-semibold text-sm shadow-sm transition";
                btnFalse.className = "px-5 py-2 rounded-xl border border-slate-200 font-semibold text-sm text-slate-700 hover:border-blue-400 hover:bg-blue-50 transition";
            } else {
                btnFalse.className = "px-5 py-2 rounded-xl border-2 border-blue-600 bg-blue-600 text-white font-semibold text-sm shadow-sm transition";
                btnTrue.className = "px-5 py-2 rounded-xl border border-slate-200 font-semibold text-sm text-slate-700 hover:border-blue-400 hover:bg-blue-50 transition";
            }
        }

        // ==========================================
        // 3. CHẤM ĐIỂM, CHỮA BÀI & LƯU LỊCH SỬ
        // ==========================================
        async function submitExam() {
            if (isSubmitted) return;
            isSubmitted = true;
            stopTimer();
            const finishedTimeText = formatTime(elapsedSeconds);
            document.getElementById("final-time").textContent = finishedTimeText;

            const submitBtn = document.getElementById("submit-exam-btn");
            submitBtn.disabled = true;
            submitBtn.innerHTML = `<i class="fa-solid fa-circle-notch fa-spin"></i> Đang chấm bài...`;

            const letters = ["A", "B", "C", "D"];
            let totalObjective = 0;
            let correctObjective = 0;
            currentWrongCount = 0;
            essayScores = {};

            // 1. Chấm Trắc nghiệm
            const mcqList = currentExam.mcq || [];
            let mcqCorrect = 0;
            mcqList.forEach((q, idx) => {
                totalObjective++;
                const picked = userAnswers.mcq[idx];
                const isRight = picked === q.correctIndex;
                const card = document.getElementById(`mcq-card-${idx}`);
                if (card) card.dataset.status = isRight ? "correct" : "wrong";
                if (isRight) {
                    mcqCorrect++;
                    correctObjective++;
                } else {
                    currentWrongCount++;
                }

                q.options.forEach((_, i) => {
                    const btn = document.getElementById(`mcq-opt-${idx}-${i}`);
                    btn.disabled = true;
                    const badge = btn.querySelector("span");
                    if (i === q.correctIndex) {
                        btn.className = "w-full text-left p-3.5 rounded-xl border-2 border-emerald-500 bg-emerald-50 flex items-start gap-3 text-sm sm:text-base";
                        badge.className = "w-7 h-7 rounded-lg bg-emerald-600 text-white font-bold flex items-center justify-center shrink-0 text-xs sm:text-sm";
                    } else if (i === picked && !isRight) {
                        btn.className = "w-full text-left p-3.5 rounded-xl border-2 border-red-400 bg-red-50 flex items-start gap-3 text-sm sm:text-base";
                        badge.className = "w-7 h-7 rounded-lg bg-red-500 text-white font-bold flex items-center justify-center shrink-0 text-xs sm:text-sm";
                    } else {
                        btn.className = "w-full text-left p-3.5 rounded-xl border border-slate-100 bg-slate-50/60 opacity-75 flex items-start gap-3 text-sm sm:text-base";
                    }
                });

                const fb = document.getElementById(`mcq-feedback-${idx}`);
                fb.classList.remove("hidden");
                fb.className = `mt-3.5 p-3.5 rounded-xl text-sm border ${isRight ? "bg-emerald-50 border-emerald-200 text-emerald-900" : "bg-red-50 border-red-200 text-red-900"}`;
                fb.innerHTML = `
                    <div class="font-semibold mb-1">
                        ${isRight ? '<i class="fa-solid fa-circle-check text-emerald-600 mr-1"></i> Chính xác!' : `<i class="fa-solid fa-circle-xmark text-red-600 mr-1"></i> Chưa đúng! Đáp án đúng là <strong>${letters[q.correctIndex]}</strong>.`}
                    </div>
                    <div class="text-slate-700"><strong>Giải thích:</strong> ${q.explanation}</div>
                `;
            });

            // 2. Chấm Đúng / Sai
            const tfList = currentExam.trueFalse || [];
            let tfCorrect = 0;
            tfList.forEach((q, idx) => {
                totalObjective++;
                const picked = userAnswers.tf[idx];
                const isRight = picked === q.isTrue;
                const card = document.getElementById(`tf-card-${idx}`);
                if (card) card.dataset.status = isRight ? "correct" : "wrong";
                if (isRight) {
                    tfCorrect++;
                    correctObjective++;
                } else {
                    currentWrongCount++;
                }

                const btnTrue = document.getElementById(`tf-btn-${idx}-true`);
                const btnFalse = document.getElementById(`tf-btn-${idx}-false`);
                btnTrue.disabled = true;
                btnFalse.disabled = true;

                const markBtn = (btn, isThisBtnCorrect, isThisBtnPicked) => {
                    if (isThisBtnCorrect) {
                        btn.className = "px-5 py-2 rounded-xl border-2 border-emerald-500 bg-emerald-600 text-white font-semibold text-sm";
                    } else if (isThisBtnPicked && !isThisBtnCorrect) {
                        btn.className = "px-5 py-2 rounded-xl border-2 border-red-500 bg-red-500 text-white font-semibold text-sm";
                    } else {
                        btn.className = "px-5 py-2 rounded-xl border border-slate-200 bg-slate-50 text-slate-400 font-semibold text-sm";
                    }
                };
                markBtn(btnTrue, q.isTrue === true, picked === true);
                markBtn(btnFalse, q.isTrue === false, picked === false);

                const fb = document.getElementById(`tf-feedback-${idx}`);
                fb.classList.remove("hidden");
                fb.className = `mt-3.5 p-3.5 rounded-xl text-sm border ${isRight ? "bg-emerald-50 border-emerald-200 text-emerald-900" : "bg-red-50 border-red-200 text-red-900"}`;
                fb.innerHTML = `
                    <div class="font-semibold mb-1">
                        ${isRight ? '<i class="fa-solid fa-circle-check text-emerald-600 mr-1"></i> Chính xác!' : `<i class="fa-solid fa-circle-xmark text-red-600 mr-1"></i> Chưa đúng! Đáp án đúng là <strong>${q.isTrue ? "Đúng" : "Sai"}</strong>.`}
                    </div>
                    <div class="text-slate-700"><strong>Giải thích:</strong> ${q.explanation}</div>
                `;
            });

            // 3. Chấm Trả lời ngắn
            const shortList = currentExam.shortAnswer || [];
            let shortCorrect = 0;
            shortList.forEach((q, idx) => {
                totalObjective++;
                const input = document.getElementById(`short-input-${idx}`);
                input.disabled = true;
                const rawUserVal = (input.value || "").trim();
                const userVal = rawUserVal.toLowerCase();
                const correctVal = (q.correctAnswer || "").trim().toLowerCase();
                const isRight = userVal !== "" && (userVal === correctVal || (correctVal.includes(userVal) && userVal.length >= Math.min(3, correctVal.length)));
                const card = document.getElementById(`short-card-${idx}`);
                if (card) card.dataset.status = isRight ? "correct" : "wrong";
                if (isRight) {
                    shortCorrect++;
                    correctObjective++;
                    input.classList.add("border-emerald-500", "bg-emerald-50");
                } else {
                    currentWrongCount++;
                    input.classList.add("border-red-400", "bg-red-50", "line-through", "text-red-700");
                }

                const fb = document.getElementById(`short-feedback-${idx}`);
                fb.classList.remove("hidden");
                fb.className = `mt-3.5 p-3.5 rounded-xl text-sm border ${isRight ? "bg-emerald-50 border-emerald-200 text-emerald-900" : "bg-amber-50 border-amber-200 text-amber-900"}`;
                fb.innerHTML = `
                    <div class="font-semibold mb-1">
                        ${isRight ? '<i class="fa-solid fa-circle-check text-emerald-600 mr-1"></i> Khớp đáp án!' : '<i class="fa-solid fa-circle-xmark text-red-500 mr-1"></i> Chưa khớp — đối chiếu đáp án chuẩn:'}
                    </div>
                    <div class="mb-1 flex flex-wrap items-center gap-2">
                        ${!isRight && rawUserVal ? `<span class="line-through text-red-600 bg-red-100/70 px-2 py-0.5 rounded">${escapeHtml(rawUserVal)}</span> <i class="fa-solid fa-arrow-right text-slate-400 text-xs"></i>` : ''}
                        <span class="font-semibold text-emerald-700 bg-emerald-100/80 px-2 py-0.5 rounded">Đáp án: ${escapeHtml(q.correctAnswer)}</span>
                    </div>
                    <div class="text-slate-700"><strong>Giải thích:</strong> ${q.explanation}</div>
                `;
            });

            // 4. Hiển thị gợi ý & chấm Tự luận bằng AI
            const essayList = currentExam.essay || [];
            for (let idx = 0; idx < essayList.length; idx++) {
                const q = essayList[idx];
                const textarea = document.getElementById(`essay-input-${idx}`);
                textarea.disabled = true;
                const studentAns = (textarea.value || "").trim();
                const card = document.getElementById(`essay-card-${idx}`);
                const fb = document.getElementById(`essay-feedback-${idx}`);
                fb.classList.remove("hidden");

                if (!studentAns) {
                    if (card) card.dataset.status = "wrong";
                    currentWrongCount++;
                    fb.innerHTML = `
                        <div class="font-semibold text-slate-700"><i class="fa-solid fa-circle-info text-blue-600 mr-1"></i> Bạn chưa nhập bài làm cho câu tự luận này.</div>
                        <div class="text-slate-700 bg-white p-3 rounded-lg border border-blue-100"><strong>Gợi ý đáp án / dàn ý:</strong> ${q.keyPoints}</div>
                    `;
                } else {
                    if (card) card.dataset.status = "wrong";
                    fb.innerHTML = `
                        <div class="text-slate-700 bg-white p-3 rounded-lg border border-blue-100 mb-2"><strong>Gợi ý ý chính:</strong> ${q.keyPoints}</div>
                        <div id="essay-ai-slot-${idx}" class="text-blue-700 font-medium">
                            <button type="button" onclick="gradeEssayWithAI(${idx})" class="inline-flex items-center gap-1.5 bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold px-3.5 py-2 rounded-lg transition shadow-sm">
                                <i class="fa-solid fa-robot"></i> Nhờ AI chấm, sửa lỗi & gợi ý nâng cấp
                            </button>
                        </div>
                    `;
                }
            }

            // Cập nhật bảng tổng quan điểm
            const score10 = totalObjective > 0 ? ((correctObjective / totalObjective) * 10).toFixed(1) : "—";
            document.getElementById("score-mcq").textContent = mcqList.length > 0 ? `${mcqCorrect}/${mcqList.length}` : "—";
            document.getElementById("score-tf").textContent = tfList.length > 0 ? `${tfCorrect}/${tfList.length}` : "—";
            document.getElementById("score-short").textContent = shortList.length > 0 ? `${shortCorrect}/${shortList.length}` : "—";
            document.getElementById("score-essay").textContent = essayList.length > 0 ? "Chờ chấm AI" : "—";
            document.getElementById("score-total").textContent = score10;
            updateOverallComment(parseFloat(score10));
            document.getElementById("wrong-count-label").textContent = `Cần sửa / xem lại: ${currentWrongCount} câu`;
            filterExamResults("all");

            // Lưu vào lịch sử localStorage
            saveHistoryRecord({
                id: Date.now(),
                type: "exam",
                date: new Date().toLocaleString("vi-VN"),
                subjectId: currentExam.subjectId,
                subjectName: currentExam.subjectName,
                subjectIcon: currentExam.subjectIcon,
                difficulty: currentExam.difficulty,
                title: currentExam.title,
                time: finishedTimeText,
                score10: score10,
                mcqScore: mcqList.length > 0 ? `${mcqCorrect}/${mcqList.length}` : "—",
                tfScore: tfList.length > 0 ? `${tfCorrect}/${tfList.length}` : "—",
                shortScore: shortList.length > 0 ? `${shortCorrect}/${shortList.length}` : "—",
                examSnapshot: currentExam
            });

            document.getElementById("result-summary").classList.remove("hidden");
            submitBtn.classList.add("hidden");
            submitBtn.disabled = false;
            submitBtn.innerHTML = `<i class="fa-solid fa-check-double"></i> Nộp bài & Chữa đề`;
            document.getElementById("retry-bottom-btn").classList.remove("hidden");

            window.scrollTo({ top: 0, behavior: "smooth" });
            showToast("Đã chấm điểm & lưu vào Lịch sử!", "success");
        }

        function updateOverallComment(scoreNum) {
            const el = document.getElementById("overall-comment-text");
            if (!el || isNaN(scoreNum)) return;
            if (scoreNum >= 9) {
                el.textContent = "Xuất sắc! Bạn nắm bài rất chắc. Hãy xem qua phần tự luận để đạt điểm tối đa.";
            } else if (scoreNum >= 7.5) {
                el.textContent = "Khá tốt! Chỉ còn một vài lỗi nhỏ, bấm 'Chỉ xem câu sai / cần sửa' để ôn nhanh nhé.";
            } else if (scoreNum >= 5) {
                el.textContent = "Đạt yêu cầu cơ bản. Bạn nên tập trung đọc lại giải thích ở các câu sai để củng cố kiến thức.";
            } else {
                el.textContent = "Cần cố gắng thêm! Đừng nản nhé — hãy đọc kỹ phần sửa lỗi và làm lại đề này sau khi ôn lại bài.";
            }
        }

        function filterExamResults(mode) {
            const allBtn = document.getElementById("filter-result-all");
            const wrongBtn = document.getElementById("filter-result-wrong");
            if (mode === "wrong") {
                allBtn.className = "px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-blue-50 hover:text-blue-700 transition";
                wrongBtn.className = "px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-red-600 text-white shadow-sm transition";
            } else {
                allBtn.className = "px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-blue-600 text-white shadow-sm transition";
                wrongBtn.className = "px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-red-50 hover:text-red-700 transition";
            }
            document.querySelectorAll(".exam-q-card").forEach(card => {
                if (mode === "wrong" && card.dataset.status === "correct") {
                    card.classList.add("hidden");
                } else {
                    card.classList.remove("hidden");
                }
            });
        }

        // Gọi AI chấm riêng từng câu tự luận + chỉ ra ý đúng/thiếu + nâng cấp câu trả lời
        async function gradeEssayWithAI(idx) {
            const q = currentExam.essay[idx];
            const studentAns = (document.getElementById(`essay-input-${idx}`).value || "").trim();
            const slot = document.getElementById(`essay-ai-slot-${idx}`);
            if (!slot) return;

            slot.innerHTML = `<div class="text-blue-700 font-medium text-sm"><i class="fa-solid fa-circle-notch fa-spin mr-1.5"></i> AI đang đọc và chấm bài tự luận môn ${currentExam.subjectName}...</div>`;

            try {
                const evalPrompt = `Bạn là giáo viên chấm thi môn "${currentExam.subjectName}". Hãy chấm câu trả lời tự luận của học sinh.
Câu hỏi: "${q.question}"
Các ý chính cần đạt: "${q.keyPoints}"
Bài làm của học sinh: """${studentAns}"""

Trả về JSON gồm:
- score: điểm trên thang 10
- correctPoints: các ý học sinh đã làm đúng (chuỗi ngắn gọn)
- missingPoints: lỗi sai hoặc ý còn thiếu cần bổ sung (chuỗi ngắn gọn)
- feedback: nhận xét tổng quan tích cực
- sampleAnswer: bài làm gợi ý / đáp án mẫu hoàn chỉnh`;

                const evalSchema = {
                    type: "OBJECT",
                    properties: {
                        score: { type: "NUMBER" },
                        correctPoints: { type: "STRING" },
                        missingPoints: { type: "STRING" },
                        feedback: { type: "STRING" },
                        sampleAnswer: { type: "STRING" }
                    },
                    required: ["score", "correctPoints", "missingPoints", "feedback", "sampleAnswer"]
                };

                const evalJson = await callGeminiAPI({
                    contents: [{ parts: [{ text: evalPrompt }] }],
                    generationConfig: {
                        responseMimeType: "application/json",
                        responseSchema: evalSchema
                    }
                });
                const evalRes = JSON.parse(evalJson);
                essayScores[idx] = Number(evalRes.score) || 0;
                const vals = Object.values(essayScores);
                const avgEssay = (vals.reduce((a, b) => a + b, 0) / vals.length).toFixed(1);
                document.getElementById("score-essay").textContent = `${avgEssay}/10`;

                slot.innerHTML = `
                    <div class="p-3.5 bg-white rounded-xl border border-blue-200 space-y-2.5 mt-2">
                        <div class="flex items-center justify-between flex-wrap gap-2">
                            <span class="font-bold text-blue-800"><i class="fa-solid fa-robot mr-1"></i> Nhận xét chi tiết từ AI</span>
                            <span class="px-2.5 py-1 rounded-lg bg-blue-600 text-white font-bold text-xs">Điểm: ${evalRes.score}/10</span>
                        </div>
                        <div class="text-emerald-800 bg-emerald-50 border border-emerald-200 p-2.5 rounded-lg text-xs sm:text-sm">
                            <strong><i class="fa-solid fa-check mr-1"></i> Ý đã làm đúng:</strong> ${escapeHtml(evalRes.correctPoints)}
                        </div>
                        <div class="text-amber-900 bg-amber-50 border border-amber-200 p-2.5 rounded-lg text-xs sm:text-sm">
                            <strong><i class="fa-solid fa-triangle-exclamation mr-1"></i> Lỗi sai / ý còn thiếu:</strong> ${escapeHtml(evalRes.missingPoints)}
                        </div>
                        <div class="text-slate-800 text-xs sm:text-sm"><strong>Đánh giá:</strong> ${escapeHtml(evalRes.feedback)}</div>
                        <div class="text-slate-700 text-xs sm:text-sm bg-blue-50/70 p-2.5 rounded-lg"><strong>Bài mẫu gợi ý:</strong> ${escapeHtml(evalRes.sampleAnswer)}</div>
                        <div id="essay-upgrade-slot-${idx}">
                            <button type="button" onclick="upgradeEssayAnswer(${idx})" class="inline-flex items-center gap-1.5 bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-semibold px-3 py-1.5 rounded-lg transition">
                                <i class="fa-solid fa-arrow-up-right-dots"></i> Nâng cấp câu trả lời của tôi
                            </button>
                        </div>
                    </div>
                `;
            } catch (e) {
                slot.innerHTML = `<div class="text-amber-700 text-xs font-medium">Không thể kết nối AI lúc này. Bạn hãy thử bấm lại sau nhé!</div>`;
            }
        }

        async function upgradeEssayAnswer(idx) {
            const q = currentExam.essay[idx];
            const studentAns = (document.getElementById(`essay-input-${idx}`).value || "").trim();
            const slot = document.getElementById(`essay-upgrade-slot-${idx}`);
            if (!slot) return;
            slot.innerHTML = `<div class="text-indigo-700 text-xs font-medium"><i class="fa-solid fa-circle-notch fa-spin mr-1"></i> Đang nâng cấp diễn đạt...</div>`;
            try {
                const prompt = `Môn "${currentExam.subjectName}". Dựa trên câu hỏi "${q.question}" và bài làm gốc của học sinh: """${studentAns}""", hãy viết lại phiên bản NÂNG CẤP (giữ ý của học sinh nhưng sửa lỗi, bổ sung ý thiếu và diễn đạt mạch lạc, đạt điểm cao hơn). Trình bày ngắn gọn, rõ ràng bằng tiếng Việt.`;
                const upgraded = await callGeminiAPI({ contents: [{ parts: [{ text: prompt }] }] });
                slot.innerHTML = `
                    <div class="p-3 bg-indigo-50 border border-indigo-200 rounded-lg text-xs sm:text-sm text-indigo-950 space-y-1">
                        <div class="font-bold text-indigo-800"><i class="fa-solid fa-sparkles mr-1"></i> Phiên bản nâng cấp:</div>
                        <div>${formatMarkdownSimple(upgraded)}</div>
                    </div>
                `;
            } catch {
                slot.innerHTML = `<div class="text-red-600 text-xs">Lỗi kết nối khi nâng cấp câu trả lời.</div>`;
            }
        }

        function retryExam() {
            isSubmitted = false;
            userAnswers = { mcq: {}, tf: {}, short: {}, essay: {} };
            renderExam();
            startTimer();
            window.scrollTo({ top: 0, behavior: "smooth" });
            showToast("Đã làm mới bài làm. Chúc bạn đạt điểm cao hơn!", "info");
        }

        // ==========================================
        // 4. QUẢN LÝ LỊCH SỬ BÀI LÀM (LOCALSTORAGE)
        // ==========================================
        function getHistory() {
            try {
                return JSON.parse(localStorage.getItem(HISTORY_KEY) || "[]");
            } catch {
                return [];
            }
        }

        function saveHistoryRecord(record) {
            const list = getHistory();
            list.unshift(record);
            // Giữ tối đa 50 bài gần nhất
            localStorage.setItem(HISTORY_KEY, JSON.stringify(list.slice(0, 50)));
            updateHistoryBadge();
        }

        function updateHistoryBadge() {
            const count = getHistory().length;
            const badge = document.getElementById("history-count-badge");
            if (count > 0) {
                badge.textContent = count;
                badge.classList.remove("hidden");
            } else {
                badge.classList.add("hidden");
            }
        }

        function openHistoryView() {
            stopTimer();
            hideAllViews();
            currentHistoryFilter = "all";
            currentHistoryTypeFilter = "all";
            renderHistoryView();
            document.getElementById("history-view").classList.remove("hidden");
            updateNavActiveState("history");
            window.scrollTo({ top: 0, behavior: "smooth" });
        }

        function filterHistoryType(type) {
            currentHistoryTypeFilter = type;
            document.querySelectorAll(".htype-btn").forEach(btn => {
                if (btn.dataset.htype === type) {
                    btn.className = "htype-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 text-white transition";
                } else {
                    btn.className = "htype-btn shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-100 text-slate-600 hover:bg-slate-200 transition";
                }
            });
            renderHistoryView();
        }

        function renderHistoryView() {
            const all = getHistory();
            const filterBar = document.getElementById("history-filter-bar");
            const listEl = document.getElementById("history-list");

            // Lấy danh sách môn học có trong lịch sử
            const uniqueSubjects = Array.from(new Map(all.map(item => [item.subjectId, item.subjectName])).entries());

            filterBar.innerHTML = `
                <button type="button" onclick="filterHistory('all')" class="shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold transition ${currentHistoryFilter === 'all' ? 'bg-blue-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}">
                    Tất cả môn (${all.length})
                </button>
                ${uniqueSubjects.map(([id, name]) => `
                    <button type="button" onclick="filterHistory('${id}')" class="shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold transition ${currentHistoryFilter === id ? 'bg-blue-600 text-white shadow-sm' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'}">
                        ${name}
                    </button>
                `).join("")}
            `;

            const filtered = all.filter(i => {
                const matchSubject = currentHistoryFilter === "all" || i.subjectId === currentHistoryFilter;
                const itemType = i.type || "exam";
                const matchType = currentHistoryTypeFilter === "all" || itemType === currentHistoryTypeFilter;
                return matchSubject && matchType;
            });

            if (filtered.length === 0) {
                listEl.innerHTML = `
                    <div class="bg-white rounded-2xl border border-slate-200 p-10 text-center text-slate-500">
                        <i class="fa-regular fa-folder-open text-4xl text-slate-300 mb-3"></i>
                        <p class="font-medium">Chưa có bài ôn tập nào được lưu ở mục này.</p>
                        <button onclick="goHome()" class="mt-4 text-sm font-semibold text-blue-600 hover:underline">Tạo đề ôn tập đầu tiên ngay</button>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = filtered.map(item => {
                if (item.type === "photo") {
                    return `
                        <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4 hover:border-indigo-300 transition">
                            <div class="space-y-1">
                                <div class="flex flex-wrap items-center gap-2">
                                    <span class="inline-flex items-center gap-1 text-xs font-semibold px-2 py-0.5 rounded bg-indigo-50 text-indigo-700 border border-indigo-100">
                                        <i class="fa-solid fa-camera"></i> ${item.mode === "grade" ? "Chấm ảnh" : "Giải bài"}
                                    </span>
                                    <span class="inline-flex items-center gap-1 text-xs font-semibold px-2 py-0.5 rounded bg-blue-50 text-blue-700 border border-blue-100">
                                        <i class="fa-solid ${item.subjectIcon || 'fa-book'}"></i> ${item.subjectName}
                                    </span>
                                    <span class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${item.date}</span>
                                </div>
                                <h4 class="font-bold text-slate-900 text-sm sm:text-base">${escapeHtml(item.title)}</h4>
                                <p class="text-xs text-slate-500 line-clamp-2">${escapeHtml((item.note || "Phân tích từ ảnh bài tập").slice(0, 120))}</p>
                            </div>
                            <button onclick="viewPhotoHistoryItem(${item.id})" class="shrink-0 px-3.5 py-2 text-xs font-semibold text-indigo-700 bg-white hover:bg-indigo-50 border border-indigo-200 rounded-lg transition">
                                <i class="fa-regular fa-eye mr-1"></i> Xem lại lời giải
                            </button>
                        </div>
                    `;
                }
                return `
                    <div class="bg-white rounded-2xl border border-slate-200 p-4 sm:p-5 shadow-sm flex flex-col sm:flex-row sm:items-center justify-between gap-4 hover:border-blue-300 transition">
                        <div class="space-y-1">
                            <div class="flex flex-wrap items-center gap-2">
                                <span class="inline-flex items-center gap-1 text-xs font-semibold px-2 py-0.5 rounded bg-blue-50 text-blue-700 border border-blue-100">
                                    <i class="fa-solid ${item.subjectIcon || 'fa-book'}"></i> ${item.subjectName}
                                </span>
                                <span class="text-xs font-medium px-2 py-0.5 rounded bg-amber-50 text-amber-700 border border-amber-100">${item.difficulty || "Thông hiểu"}</span>
                                <span class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${item.date}</span>
                            </div>
                            <h4 class="font-bold text-slate-900 text-sm sm:text-base">${item.title}</h4>
                            <div class="flex flex-wrap gap-x-4 gap-y-1 text-xs text-slate-600">
                                <span>Trắc nghiệm: <strong>${item.mcqScore}</strong></span>
                                <span>Đúng/Sai: <strong>${item.tfScore}</strong></span>
                                <span>Trả lời ngắn: <strong>${item.shortScore}</strong></span>
                                <span>Thời gian: <strong class="font-mono">${item.time}</strong></span>
                            </div>
                        </div>
                        <div class="flex items-center gap-3 shrink-0 justify-between sm:justify-end">
                            <div class="text-center px-3.5 py-2 rounded-xl bg-blue-50 border border-blue-100">
                                <div class="text-[10px] uppercase font-bold text-blue-600">Điểm</div>
                                <div class="text-lg font-extrabold text-blue-700 leading-none">${item.score10}</div>
                            </div>
                            <button onclick="retakeFromHistory(${item.id})" class="px-3.5 py-2 text-xs font-semibold text-blue-700 bg-white hover:bg-blue-50 border border-blue-200 rounded-lg transition">
                                <i class="fa-solid fa-rotate-right mr-1"></i> Làm lại
                            </button>
                        </div>
                    </div>
                `;
            }).join("");
        }

        function viewPhotoHistoryItem(id) {
            const record = getHistory().find(r => r.id === id);
            if (!record) return;
            openPhotoView();
            document.getElementById("photo-result-card").classList.remove("hidden");
            document.getElementById("photo-result-title").innerHTML = `<i class="fa-solid fa-robot"></i> ${escapeHtml(record.title)}`;
            document.getElementById("photo-result-body").innerHTML = formatMarkdownSimple(record.resultText || "");
            document.getElementById("save-photo-history-btn").classList.add("hidden");
            document.getElementById("photo-result-card").scrollIntoView({ behavior: "smooth" });
        }

        // ==========================================
        // 5. TÍNH NĂNG CHỤP ẢNH & GIẢI BÀI (VISION)
        // ==========================================
        function escapeHtml(str) {
            return String(str || "")
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;");
        }

        function formatMarkdownSimple(md) {
            let html = escapeHtml(md);
            // Code block
            html = html.replace(/```([\s\S]*?)```/g, '<pre class="bg-slate-900 text-slate-100 p-3.5 rounded-xl overflow-x-auto text-xs font-mono my-2">$1</pre>');
            // Inline code
            html = html.replace(/`([^`]+)`/g, '<code class="bg-slate-100 text-blue-700 px-1.5 py-0.5 rounded font-mono text-xs">$1</code>');
            // Bold & Italic
            html = html.replace(/\*\*([^*]+)\*\*/g, '<strong class="font-bold text-slate-900">$1</strong>');
            html = html.replace(/\*([^*]+)\*/g, '<em>$1</em>');
            // Headings
            html = html.replace(/^### (.+)$/gm, '<h4 class="font-bold text-blue-800 text-base mt-3 mb-1">$1</h4>');
            html = html.replace(/^## (.+)$/gm, '<h3 class="font-bold text-slate-900 text-lg mt-4 mb-1.5">$1</h3>');
            // Lists
            html = html.replace(/^- (.+)$/gm, '<div class="pl-4 relative"><span class="absolute left-1 text-blue-600">•</span>$1</div>');
            html = html.replace(/\n/g, "<br>");
            return html;
        }

        function renderPhotoSubjectGrid() {
            const grid = document.getElementById("photo-subject-grid");
            if (!grid) return;
            grid.innerHTML = SUBJECTS.map(s => {
                const isActive = s.id === photoSubjectId;
                return `
                    <button type="button" onclick="selectPhotoSubject('${s.id}')"
                        class="flex items-center justify-center gap-1.5 px-2.5 py-2 rounded-xl border text-xs font-semibold transition ${
                            isActive
                                ? "border-blue-600 bg-blue-50 text-blue-700 ring-2 ring-blue-100"
                                : "border-slate-200 bg-white text-slate-700 hover:border-blue-300"
                        }">
                        <i class="fa-solid ${s.icon}"></i>
                        <span class="truncate">${s.name}</span>
                    </button>
                `;
            }).join("");
            const active = SUBJECTS.find(s => s.id === photoSubjectId) || SUBJECTS[0];
            document.getElementById("photo-subject-indicator").textContent = active.name;
        }

        function selectPhotoSubject(id) {
            photoSubjectId = id;
            renderPhotoSubjectGrid();
        }

        function handlePhotoFileSelect(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            loadPhotoFile(file);
            event.target.value = "";
        }

        function handlePhotoDrop(event) {
            event.preventDefault();
            event.currentTarget.classList.remove("border-blue-500", "bg-blue-50/50");
            const file = event.dataTransfer.files?.[0];
            if (file && file.type.startsWith("image/")) {
                loadPhotoFile(file);
            } else {
                showToast("Vui lòng kéo thả tệp hình ảnh (JPG, PNG, WebP).", "warning");
            }
        }

        function loadPhotoFile(file) {
            stopCameraIfActive();
            const reader = new FileReader();
            reader.onload = e => {
                const dataUrl = e.target.result;
                currentPhotoMime = file.type || "image/jpeg";
                currentPhotoBase64 = dataUrl.split(",")[1] || "";
                currentPhotoRotation = 0;
                showPhotoPreview(dataUrl);
            };
            reader.readAsDataURL(file);
        }

        function showPhotoPreview(dataUrl) {
            const img = document.getElementById("photo-preview-img");
            img.src = dataUrl;
            img.style.transform = `rotate(${currentPhotoRotation}deg)`;
            document.getElementById("photo-dropzone").classList.add("hidden");
            document.getElementById("camera-container").classList.add("hidden");
            document.getElementById("photo-preview-wrapper").classList.remove("hidden");
        }

        function rotatePhoto() {
            currentPhotoRotation = (currentPhotoRotation + 90) % 360;
            document.getElementById("photo-preview-img").style.transform = `rotate(${currentPhotoRotation}deg)`;
        }

        function clearPhoto() {
            currentPhotoBase64 = "";
            currentPhotoRotation = 0;
            document.getElementById("photo-preview-wrapper").classList.add("hidden");
            document.getElementById("photo-dropzone").classList.remove("hidden");
            document.getElementById("photo-result-card").classList.add("hidden");
        }

        async function openCamera() {
            if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
                showToast("Trình duyệt không hỗ trợ Camera trực tiếp. Hãy dùng nút Tải ảnh lên.", "warning");
                return;
            }
            stopCameraIfActive();
            try {
                cameraStream = await navigator.mediaDevices.getUserMedia({
                    video: { facingMode: currentFacingMode },
                    audio: false
                });
                const video = document.getElementById("camera-video");
                video.srcObject = cameraStream;
                document.getElementById("photo-dropzone").classList.add("hidden");
                document.getElementById("photo-preview-wrapper").classList.add("hidden");
                document.getElementById("camera-container").classList.remove("hidden");
            } catch (err) {
                showToast("Không thể mở Camera (kiểm tra quyền truy cập camera).", "error");
            }
        }

        function stopCameraIfActive() {
            if (cameraStream) {
                cameraStream.getTracks().forEach(t => t.stop());
                cameraStream = null;
            }
        }

        function closeCamera() {
            stopCameraIfActive();
            document.getElementById("camera-container").classList.add("hidden");
            if (currentPhotoBase64) {
                document.getElementById("photo-preview-wrapper").classList.remove("hidden");
            } else {
                document.getElementById("photo-dropzone").classList.remove("hidden");
            }
        }

        async function switchCameraFacing() {
            currentFacingMode = currentFacingMode === "environment" ? "user" : "environment";
            await openCamera();
        }

        function capturePhotoFromCamera() {
            const video = document.getElementById("camera-video");
            if (!video.videoWidth) return;
            const canvas = document.createElement("canvas");
            canvas.width = video.videoWidth;
            canvas.height = video.videoHeight;
            canvas.getContext("2d").drawImage(video, 0, 0);
            const dataUrl = canvas.toDataURL("image/jpeg", 0.9);
            currentPhotoMime = "image/jpeg";
            currentPhotoBase64 = dataUrl.split(",")[1];
            currentPhotoRotation = 0;
            stopCameraIfActive();
            showPhotoPreview(dataUrl);
            showToast("Đã chụp ảnh thành công!", "success");
        }

        async function analyzePhoto(mode) {
            if (!currentPhotoBase64) {
                showToast("Vui lòng tải ảnh hoặc chụp ảnh bài tập trước!", "warning");
                return;
            }
            const activeSub = SUBJECTS.find(s => s.id === photoSubjectId) || SUBJECTS[0];
            const note = (document.getElementById("photo-note-input").value || "").trim();

            const resultCard = document.getElementById("photo-result-card");
            const resultTitle = document.getElementById("photo-result-title");
            const resultBody = document.getElementById("photo-result-body");
            const header = document.getElementById("photo-result-header");

            resultCard.classList.remove("hidden");
            document.getElementById("save-photo-history-btn").classList.remove("hidden");
            header.className = mode === "grade"
                ? "bg-gradient-to-r from-emerald-600 to-teal-700 px-5 py-3.5 text-white flex flex-wrap items-center justify-between gap-2"
                : "bg-gradient-to-r from-blue-600 to-indigo-700 px-5 py-3.5 text-white flex flex-wrap items-center justify-between gap-2";

            resultTitle.innerHTML = `<i class="fa-solid fa-circle-notch fa-spin"></i> ${mode === "grade" ? "AI đang chấm & sửa lỗi bài trong ảnh..." : "AI đang đọc đề & giải từng bước..."}`;
            resultBody.innerHTML = `<p class="text-slate-500 text-sm">Đang phân tích hình ảnh môn <strong>${activeSub.name}</strong> bằng Gemini Vision...</p>`;
            resultCard.scrollIntoView({ behavior: "smooth" });

            const prompt = mode === "grade"
                ? `Bạn là giáo viên môn "${activeSub.name}". Hãy đọc kỹ bài làm (có thể viết tay) trong ảnh.
Ghi chú của học sinh: "${note || "Không có"}".
Hãy trình bày bằng tiếng Việt rõ ràng, dùng Markdown:
### 1. Nhận diện đề bài & bài làm của học sinh
### 2. Đánh giá từng dòng / bước (chỉ rõ bước nào ĐÚNG, bước nào SAI)
### 3. Giải thích lỗi sai & cách sửa đúng
### 4. Lời giải chuẩn & Điểm gợi ý (thang 10)`
                : `Bạn là giáo viên môn "${activeSub.name}". Hãy đọc đề bài trong ảnh và giải chi tiết từng bước thật dễ hiểu.
Ghi chú của học sinh: "${note || "Không có"}".
Hãy trình bày bằng tiếng Việt rõ ràng, dùng Markdown:
### 1. Nhận diện đề bài
### 2. Phân tích & Lời giải chi tiết từng bước
### 3. Đáp án cuối cùng`;

            try {
                const text = await callGeminiAPI({
                    contents: [{
                        parts: [
                            { text: prompt },
                            { inlineData: { mimeType: currentPhotoMime, data: currentPhotoBase64 } }
                        ]
                    }]
                });

                const titleLabel = mode === "grade"
                    ? `Chấm & sửa lỗi bài ${activeSub.name}`
                    : `Lời giải từng bước - ${activeSub.name}`;
                resultTitle.innerHTML = `<i class="fa-solid ${mode === "grade" ? "fa-spell-check" : "fa-wand-magic-sparkles"}"></i> ${titleLabel}`;
                resultBody.innerHTML = formatMarkdownSimple(text);

                lastPhotoResult = {
                    id: Date.now(),
                    type: "photo",
                    mode,
                    date: new Date().toLocaleString("vi-VN"),
                    subjectId: activeSub.id,
                    subjectName: activeSub.name,
                    subjectIcon: activeSub.icon,
                    title: titleLabel,
                    note,
                    resultText: text
                };
                showToast("Phân tích ảnh hoàn tất!", "success");
            } catch (e) {
                resultTitle.innerHTML = `<i class="fa-solid fa-triangle-exclamation"></i> Không thể phân tích ảnh`;
                resultBody.innerHTML = `<p class="text-red-600 text-sm">Có lỗi xảy ra khi gọi Gemini Vision API. Vui lòng thử lại với ảnh rõ nét hơn!</p>`;
            }
        }

        function saveCurrentPhotoToHistory() {
            if (!lastPhotoResult) return;
            saveHistoryRecord(lastPhotoResult);
            document.getElementById("save-photo-history-btn").classList.add("hidden");
            showToast("Đã lưu lời giải ảnh vào Lịch sử ôn tập!", "success");
        }

        // Khởi chạy ban đầu
        renderSubjectGrid();
        updateHistoryBadge();
