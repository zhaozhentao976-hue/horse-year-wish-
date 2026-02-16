# horse-year-wish-
some codes
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2026马年除夕快乐</title>
    <style>
        /* 整体样式：喜庆红色调，适配手机/电脑 */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: "微软雅黑", "PingFang SC", sans-serif;
            background: linear-gradient(to bottom, #fdf2f8, #fef7fb);
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }
        .card {
            background: white;
            border-radius: 20px;
            padding: 40px 30px;
            box-shadow: 0 10px 30px rgba(220, 38, 38, 0.1);
            text-align: center;
            max-width: 500px;
            width: 100%;
            border: 2px solid #ef4444;
        }
        /* 马年专属图标/文字样式 */
        .horse-icon {
            font-size: 80px;
            margin-bottom: 20px;
        }
        .title {
            color: #b91c1c;
            font-size: 32px;
            margin-bottom: 15px;
            font-weight: bold;
        }
        .subtitle {
            color: #dc2626;
            font-size: 20px;
            margin-bottom: 30px;
        }
        /* 通用祝福语样式 */
        .blessing {
            font-size: 18px;
            line-height: 1.8;
            color: #374151;
            margin-bottom: 30px;
        }
        /* 跳转按钮样式（点击跳转到指定链接） */
        .jump-btn {
            display: inline-block;
            background: #ef4444;
            color: white;
            padding: 12px 30px;
            border-radius: 50px;
            text-decoration: none;
            font-size: 16px;
            font-weight: 600;
            transition: background 0.3s;
        }
        .jump-btn:hover {
            background: #dc2626;
        }
        /* 底部版权/备注 */
        .footer {
            margin-top: 30px;
            font-size: 14px;
            color: #9ca3af;
        }
    </style>
</head>
<body>
    <div class="card">
        <!-- 马年图标（Unicode小马符号） -->
        <div class="horse-icon">🐴</div>
        <!-- 标题 -->
        <h1 class="title">2026丙午马年</h1>
        <h2 class="subtitle">除夕快乐 · 阖家团圆</h2>
        <!-- 通用版新年祝福语 -->
        <div class="blessing">
            辞旧迎新除夕夜，灯火万家庆团圆！<br>
            愿你马年行大运，万事“马”上成，一马平川；<br>
            愿日子红红火火，家人平平安安，龙马精神；<br>
            新岁新程，所念皆如愿，所行皆坦途！
        </div>
        <!-- 跳转按钮（修改href里的链接为你想跳转的网址） -->
        <a href="https://yanhua.aitool.cfd/" class="jump-btn" target="_blank">
            点击开启马年好运 🧧
        </a>
        <div class="footer">
            除夕安康 · 马年大吉
        </div>
    </div>
</body>
</html>