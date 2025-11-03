<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dành cho Cẩm Tú</title>
    <style>
        /* Thiết lập chung cho body */
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            margin: 0;
            background-color: #fce4ec; /* Màu nền hồng nhạt lãng mạn */
            overflow: hidden; /* Ẩn các hiệu ứng vượt ra ngoài */
            font-family: 'Arial', sans-serif;
        }

        /* Container của trái tim */
        .heart-container {
            position: relative;
            width: 200px;
            height: 200px;
            cursor: pointer;
            transition: transform 0.3s ease;
        }

        /* Hình dạng trái tim */
        .heart {
            position: absolute;
            width: 100%;
            height: 100%;
            background-color: #e91e63; /* Màu đỏ hồng */
            transform: rotate(-45deg);
            box-shadow: 0 0 20px rgba(233, 30, 99, 0.7);
            z-index: 10;
            animation: pulse 1s infinite alternate; /* Hiệu ứng nhấp nháy */
        }

        /* Hai nửa hình tròn của trái tim */
        .heart::before,
        .heart::after {
            content: "";
            position: absolute;
            width: 100%;
            height: 100%;
            background-color: #e91e63;
            border-radius: 50%;
        }

        .heart::before {
            top: -50%;
            left: 0;
        }

        .heart::after {
            top: 0;
            right: -50%;
        }

        /* Hiệu ứng nhấp nháy cho trái tim */
        @keyframes pulse {
            0% { transform: scale(1) rotate(-45deg); }
            100% { transform: scale(1.05) rotate(-45deg); }
        }

        /* Chữ bên trong trái tim */
        .love-text {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 20;
            color: white;
            font-size: 1.5em;
            font-weight: bold;
            text-shadow: 0 0 5px rgba(0, 0, 0, 0.5);
            pointer-events: none; /* Không ngăn cản click vào trái tim */
        }

        /* Hiệu ứng lan rộng (vòng tròn) */
        .ripple {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 0;
            height: 0;
            border-radius: 50%;
            background-color: rgba(255, 105, 180, 0.7); /* Màu hồng nhạt */
            pointer-events: none; /* Không ngăn cản click */
            opacity: 0;
            z-index: 5;
        }

        /* Keyframes cho hiệu ứng lan rộng */
        @keyframes expand {
            to {
                width: 400px; /* Kích thước tối đa của vòng lan rộng */
                height: 400px;
                opacity: 0;
            }
        }
    </style>
</head>
<body>

    <div class="heart-container" onclick="createRipple(event)">
        <div class="heart"></div>
        <div class="love-text">YÊU CẨM TÚ</div>
    </div>

    <script>
        function createRipple(event) {
            const container = event.currentTarget;
            
            // Tạo phần tử hiệu ứng lan rộng
            const ripple = document.createElement('div');
            ripple.classList.add('ripple');
            container.appendChild(ripple);

            // Thiết lập vị trí và kích thước ban đầu (tâm điểm trái tim)
            // Lấy kích thước và vị trí của container để tính toán tâm
            const containerRect = container.getBoundingClientRect();
            const centerX = containerRect.width / 2;
            const centerY = containerRect.height / 2;

            ripple.style.left = centerX + 'px';
            ripple.style.top = centerY + 'px';

            // Bắt đầu animation
            ripple.style.animation = 'expand 1s ease-out forwards';

            // Xóa phần tử ripple sau khi animation kết thúc
            ripple.addEventListener('animationend', () => {
                ripple.remove();
            });
        }
    </script>

</body>
</html>
