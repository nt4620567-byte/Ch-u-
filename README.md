<html lang="vi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Trang giới thiệu - Mẫu</title>
  <style>
    :root{
      --card-w: 340px;
      --accent: #e6f7ff;
      --glass-bg: rgba(255,255,255,0.12);
      --glass-border: rgba(255,255,255,0.18);
      --rounded: 20px;
      --shadow: 0 10px 30px rgba(2,6,23,0.45);
      font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }

    *{box-sizing:border-box}
    body{
      margin:0;
      min-height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      background-image: url('C.jpg');
      background-size:cover;
      background-position:center;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }

    /* Optional dark overlay to make text readable */
    .overlay{
      position:fixed; inset:0; background:linear-gradient(180deg, rgba(2,6,23,0.25), rgba(2,6,23,0.25));
      pointer-events:none;
    }

    .card-wrap{
      width:calc(var(--card-w) + 40px);
      max-width:95vw;
      padding:28px 20px 26px;
      border-radius:calc(var(--rounded) + 6px);
      box-shadow:var(--shadow);
      background: linear-gradient(135deg, rgba(255,255,255,0.06), rgba(255,255,255,0.03));
      border:1px solid rgba(255,255,255,0.06);
      position:relative;
      overflow:visible;
      backdrop-filter: blur(8px) saturate(120%);
    }

    /* The frosted glass inner panel */
    .card{
      width:var(--card-w);
      margin:0 auto;
      border-radius:var(--rounded);
      background:var(--glass-bg);
      border:1px solid var(--glass-border);
      padding:34px 22px 22px;
      color:#f7fafc;
      text-align:center;
      box-shadow: 0 6px 20px rgba(0,0,0,0.35);
      backdrop-filter: blur(10px);
    }

    .avatar{
      width:110px; height:110px;
      border-radius:50%;
      margin:-72px auto 8px;
      overflow:hidden;
      border:6px solid #ffffffc2;
      background:linear-gradient(180deg,#fff,#e6f7ff);
      box-shadow:0 5px 18px rgba(2,6,23,0.45);
      display:flex;align-items:center;justify-content:center;
    }
    .avatar img{width:100%;height:100%;object-fit:cover;display:block}

    h1{
      margin:8px 0 4px;
      font-size:20px;
      line-height:1.1;
      letter-spacing:0.2px;
    }
    h1 small{display:block;font-weight:600; font-size:14px; color:#eaf6ff}

    .divider{
      height:1px; background:linear-gradient(90deg, transparent, rgba(255,255,255,0.12), transparent);
      margin:14px 22px;
      border-radius:2px;
    }

    p.bio{
      font-size:13px;
      margin:8px 18px 14px;
      color: rgba(240,248,255,0.9);
      line-height:1.5;
    }

    .links{
      display:flex; gap:8px; justify-content:center; flex-wrap:wrap; padding: 0 12px 12px;
    }
    .pill{
      padding:8px 12px; min-width:80px; text-align:center;
      border-radius:12px; background:rgba(255,255,255,0.06); font-size:13px;
      border:1px solid rgba(255,255,255,0.06); overflow:hidden; text-overflow:ellipsis; white-space:nowrap;
    }

    .back-btn{
      display:inline-block; margin-top:6px; padding:6px 12px; font-size:13px; text-decoration:none;
      border-radius:8px; border:1px solid rgba(255,255,255,0.2); background:rgba(255,255,255,0.02);
    }

    /* mobile tweaks */
    @media (max-width:420px){
      :root{--card-w: 320px}
      .avatar{width:96px;height:96px;margin:-60px auto 8px}
    }
  </style>
</head>
<body>
  <div class="overlay" aria-hidden="true"></div>

  <div class="card-wrap" role="region" aria-label="Thông tin cá nhân">
    <div class="card">
      <div class="avatar">
        <!-- Thay bằng ảnh của bạn -->
        <img src="Ngọc Châu.png" alt="Avatar" />
      </div>

      <h1>
        Nguyễn Huỳnh Ngọc Châu 
        <small>Học sinh lớp 12 Văn</small>
      </h1>

      <div class="divider" aria-hidden="true"></div>

      <p class="bio">Xin chào! Mình là học sinh lớp 12 Văn. Người yêu mèo full time  ♡✨</p>

      <div class="links">
        <div class="pill">/p/7toGvZN4PS/?</div>
        <div class="pill">ngocchau_nguyenhuynh</div>
        <div class="pill">nguyenhuynhngocchau258@gmail.com</div>
      </div>

     <!-- Quay lại trang chủ -->
  <a class="back-home" href="https://nt4620567-byte.github.io/Nhom4-12van/">
    ← Quay lại trang chủ
  </a>

</div>

</body>
</html>
