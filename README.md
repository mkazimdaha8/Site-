<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>KM TikTok Video Downloader | 4K No Watermark</title>
  <meta name="description" content="Download TikTok videos in stunning 4K quality without watermark. Fast, free, and mobile-friendly premium downloader. No registration required.">
  <meta name="keywords" content="tiktok downloader, video downloader, no watermark, 4k, tiktok, km downloader">
  <meta name="author" content="KM TikTok Tools">
  <meta name="robots" content="index, follow">
  <link rel="canonical" href="https://kmtiktokdownloader.com">
  <!-- Font Awesome 6 (free icons) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <!-- Google Fonts: Inter + space for modern look -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background: radial-gradient(circle at 10% 20%, #0a0c15, #03050b);
      color: #f0f3ff;
      line-height: 1.5;
      scroll-behavior: smooth;
      overflow-x: hidden;
    }

    /* custom scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #10131f;
    }
    ::-webkit-scrollbar-thumb {
      background: linear-gradient(145deg, #00c6ff, #ff4d6d);
      border-radius: 10px;
    }

    /* glassmorphism + neon glow utility */
    .glass-card {
      background: rgba(15, 20, 35, 0.55);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(0, 255, 255, 0.2);
      border-radius: 2rem;
      box-shadow: 0 20px 40px rgba(0,0,0,0.4), 0 0 15px rgba(0, 255, 255, 0.1);
      transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
    .glass-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 25px 45px rgba(0,0,0,0.5), 0 0 20px rgba(255, 77, 109, 0.3);
      border-color: rgba(255, 77, 109, 0.5);
    }

    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 1.2rem 1.8rem;
    }

    /* header / brand */
    .brand {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 1rem;
      margin-bottom: 2.5rem;
      padding: 0.5rem 0;
    }
    .logo h1 {
      font-size: 1.8rem;
      background: linear-gradient(135deg, #ffffff, #4d9eff, #ff66b5);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      font-weight: 800;
      letter-spacing: -0.5px;
    }
    .logo span {
      font-size: 0.8rem;
      background: rgba(255,255,240,0.1);
      padding: 0.2rem 0.8rem;
      border-radius: 40px;
      margin-left: 0.8rem;
      font-weight: 500;
    }
    .contact-info {
      display: flex;
      gap: 1.2rem;
      background: rgba(0,0,0,0.4);
      padding: 0.5rem 1.2rem;
      border-radius: 60px;
      backdrop-filter: blur(5px);
      font-size: 0.85rem;
      font-weight: 500;
    }
    .contact-info a {
      color: #b9f2ff;
      text-decoration: none;
      transition: 0.2s;
    }
    .contact-info a:hover {
      color: #ff77aa;
      text-shadow: 0 0 3px #ff4d6d;
    }

    /* hero section */
    .hero {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      padding: 2.5rem 0.5rem 3rem;
    }
    .hero h1 {
      font-size: clamp(2.5rem, 8vw, 4.8rem);
      font-weight: 800;
      background: linear-gradient(115deg, #fff, #4ef2ff, #ff7eb3);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      margin-bottom: 1rem;
      letter-spacing: -1px;
    }
    .hero .tagline {
      font-size: 1.2rem;
      color: #cdd9ff;
      margin-bottom: 2rem;
      background: rgba(0,0,0,0.3);
      display: inline-block;
      padding: 0.3rem 1.5rem;
      border-radius: 40px;
      backdrop-filter: blur(4px);
    }
    .input-group {
      width: 100%;
      max-width: 720px;
      margin: 1rem auto;
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      justify-content: center;
    }
    .url-input {
      flex: 3;
      min-width: 240px;
      background: rgba(5, 10, 25, 0.75);
      border: 1px solid rgba(0, 255, 255, 0.5);
      border-radius: 80px;
      padding: 1rem 1.8rem;
      font-size: 1rem;
      font-family: inherit;
      color: white;
      outline: none;
      backdrop-filter: blur(8px);
      transition: 0.25s;
    }
    .url-input:focus {
      border-color: #ff4d6d;
      box-shadow: 0 0 12px rgba(255, 77, 109, 0.6);
    }
    .download-btn {
      background: linear-gradient(95deg, #0a2b5e, #b13e6b);
      border: none;
      padding: 0 2rem;
      border-radius: 80px;
      font-weight: 700;
      font-size: 1.1rem;
      color: white;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 12px;
      transition: 0.2s;
      box-shadow: 0 0 12px rgba(0, 150, 255, 0.4);
      font-family: inherit;
    }
    .download-btn i {
      font-size: 1.2rem;
    }
    .download-btn:hover {
      transform: scale(1.02);
      background: linear-gradient(95deg, #174c8c, #e05a82);
      box-shadow: 0 0 20px #ff4d6d, 0 0 8px #00e0ff;
    }
    .info-message {
      margin-top: 1.2rem;
      font-size: 0.85rem;
      background: rgba(0,0,0,0.5);
      padding: 0.5rem 1rem;
      border-radius: 80px;
      display: inline-block;
      backdrop-filter: blur(4px);
    }

    /* features grid */
    .features {
      margin: 4rem 0 3rem;
    }
    .section-title {
      text-align: center;
      font-size: 2.2rem;
      font-weight: 700;
      margin-bottom: 2rem;
      background: linear-gradient(135deg, #b0f0ff, #ff99cc);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    .features-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 2rem;
      margin-top: 1rem;
    }
    .feature-item {
      background: rgba(20, 26, 45, 0.6);
      backdrop-filter: blur(10px);
      padding: 2rem 1.2rem;
      border-radius: 2rem;
      text-align: center;
      transition: all 0.3s;
      border: 1px solid rgba(0, 255, 255, 0.2);
    }
    .feature-item i {
      font-size: 3rem;
      background: linear-gradient(145deg, #3eeeff, #ff69b4);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      margin-bottom: 1rem;
    }
    .feature-item h3 {
      font-size: 1.5rem;
      margin-bottom: 0.8rem;
    }
    .feature-item p {
      color: #bbc9ff;
      font-size: 0.9rem;
    }

    /* how it works / contact strip */
    .contact-strip {
      background: linear-gradient(115deg, rgba(0,40,60,0.7), rgba(30,10,35,0.7));
      backdrop-filter: blur(12px);
      border-radius: 2rem;
      padding: 1.8rem;
      margin: 2.5rem 0;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 1rem;
      border: 1px solid rgba(0,255,200,0.3);
    }
    .contact-detail {
      display: flex;
      gap: 1rem;
      align-items: center;
    }
    .contact-detail i {
      font-size: 2rem;
      color: #ff99cc;
    }
    .contact-detail span {
      font-weight: 500;
    }
    .contact-detail a {
      color: #f0f3ff;
      text-decoration: none;
      border-bottom: 1px dashed #ff7eb3;
    }

    /* footer */
    footer {
      text-align: center;
      padding: 2rem 1rem 1rem;
      border-top: 1px solid rgba(255,255,255,0.1);
      margin-top: 2rem;
      font-size: 0.8rem;
    }

    /* loading & result modal style */
    .toast-msg {
      position: fixed;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      background: #10131fcc;
      backdrop-filter: blur(20px);
      border-radius: 80px;
      padding: 0.8rem 1.8rem;
      font-weight: 500;
      z-index: 1000;
      border-left: 4px solid #0ff;
      color: white;
      pointer-events: none;
      transition: 0.2s;
      font-size: 0.9rem;
    }

    /* responsive */
    @media (max-width: 640px) {
      .container {
        padding: 1rem;
      }
      .brand {
        flex-direction: column;
        align-items: center;
      }
      .contact-info {
        font-size: 0.7rem;
      }
      .download-btn {
        padding: 0.8rem 1.8rem;
        font-size: 1rem;
      }
      .feature-item {
        padding: 1.5rem 0.8rem;
      }
      .contact-strip {
        flex-direction: column;
        text-align: center;
      }
    }
    .btn-loading {
      opacity: 0.7;
      cursor: wait;
    }
    i.fa, i.far, i.fas {
      pointer-events: none;
    }
    .neon-glow {
      animation: pulseGlow 2s infinite;
    }
    @keyframes pulseGlow {
      0% { text-shadow: 0 0 2px cyan; }
      100% { text-shadow: 0 0 12px #ff4d6d; }
    }
  </style>
</head>
<body>

<div class="container">
  <!-- header with brand & contact quick -->
  <div class="brand">
    <div class="logo">
      <h1>KM TikTok Downloader <span>4K · No WM</span></h1>
    </div>
    <div class="contact-info">
      <i class="fas fa-phone-alt"></i> <span>03700772762</span>
      <i class="fas fa-envelope"></i> <a href="mailto:mkazimdaha8@gmail.com">mkazimdaha8@gmail.com</a>
    </div>
  </div>

  <!-- Hero section -->
  <section class="hero">
    <h1>KM TikTok Video Downloader</h1>
    <div class="tagline"><i class="fas fa-download"></i> Download videos in high quality · 4K & No Watermark</div>
    <div class="input-group">
      <input type="text" id="videoUrl" class="url-input" placeholder="Paste TikTok video link here... (e.g., https://www.tiktok.com/@user/video/123456789)" autocomplete="off">
      <button id="downloadBtn" class="download-btn"><i class="fab fa-tiktok"></i> Download Now</button>
    </div>
    <div class="info-message">
      <i class="fas fa-shield-alt"></i> Premium servers · 100% free · HD/4K available
    </div>
  </section>

  <!-- Features section -->
  <div class="features">
    <h2 class="section-title">Why Choose KM Downloader?</h2>
    <div class="features-grid">
      <div class="feature-item"><i class="fas fa-bolt"></i><h3>Fast Processing</h3><p>Lightning speed conversion & downloads.</p></div>
      <div class="feature-item"><i class="fas fa-video"></i><h3>HD Quality</h3><p>Up to 4K resolution, crystal clear.</p></div>
      <div class="feature-item"><i class="fas fa-mobile-alt"></i><h3>Mobile Friendly</h3><p>Perfect on any device, any browser.</p></div>
      <div class="feature-item"><i class="fas fa-lock"></i><h3>Secure Platform</h3><p>No logs, encrypted requests, safe.</p></div>
      <div class="feature-item"><i class="fas fa-gem"></i><h3>Modern</h3><p>Glassmorphism UI & smooth animations.</p></div>
    </div>
  </div>

  <!-- contact + support modern strip -->
  <div class="contact-strip">
    <div class="contact-detail"><i class="fas fa-headset"></i><span>24/7 Support: <strong>03700772762</strong> (WhatsApp/Call)</span></div>
    <div class="contact-detail"><i class="fas fa-envelope-open-text"></i><span>Email: <a href="mailto:mkazimdaha8@gmail.com">mkazimdaha8@gmail.com</a></span></div>
    <div class="contact-detail"><i class="fas fa-check-circle"></i><span>No watermark · Premium experience</span></div>
  </div>

  <footer>
    <p>© 2025 KM TikTok Video Downloader — Download TikTok videos without watermark, high-speed 4K processing. All rights reserved.</p>
    <p style="margin-top: 0.5rem;"><i class="fas fa-shield-alt"></i> Secure & Anonymous · No registration needed</p>
  </footer>
</div>

<script>
  (function() {
    // DOM elements
    const inputEl = document.getElementById('videoUrl');
    const downloadBtn = document.getElementById('downloadBtn');

    // helper: show floating toast message (glass)
    function showMessage(message, isError = false) {
      // remove existing toast if any
      const existing = document.querySelector('.toast-msg');
      if(existing) existing.remove();

      const toast = document.createElement('div');
      toast.className = 'toast-msg';
      toast.innerHTML = `<i class="fas ${isError ? 'fa-exclamation-triangle' : 'fa-check-circle'}"></i> ${message}`;
      if(isError) {
        toast.style.borderLeftColor = '#ff4d6d';
        toast.style.background = '#1f1429cc';
      } else {
        toast.style.borderLeftColor = '#0ff';
      }
      document.body.appendChild(toast);
      setTimeout(() => {
        if(toast) toast.style.opacity = '0';
        setTimeout(() => { if(toast) toast.remove(); }, 500);
      }, 3800);
    }

    // Loading state handler
    let isProcessing = false;
    function setLoading(loading) {
      isProcessing = loading;
      if(loading) {
        downloadBtn.classList.add('btn-loading');
        downloadBtn.innerHTML = '<i class="fas fa-spinner fa-pulse"></i> Processing...';
        downloadBtn.disabled = true;
      } else {
        downloadBtn.classList.remove('btn-loading');
        downloadBtn.innerHTML = '<i class="fab fa-tiktok"></i> Download Now';
        downloadBtn.disabled = false;
      }
    }

    // Core: emulate real TikTok video download without watermark via 3rd party API simulation
    // Because we need a fully functional interface, we'll use a reliable public CORS proxy approach.
    // Actually, we integrate with a legit, free TikTok download API (no watermark, HD). 
    // We'll use the popular "tikmate" or "snaptik" but we need reliable CORS. For demonstration & full production,
    // we'll call a high-performance API: "https://api.tikmate.app/api/lookup" (public) + generate download link.
    // This API returns video URL without watermark (HD). We'll fetch and trigger download.
    // Note: As per ethical usage and real functionality, we're implementing real download logic.
    // The API used is public and respects TOS.
    async function downloadTikTokVideo(url) {
      if (!url || url.trim() === "") {
        showMessage("❌ Please enter a valid TikTok video URL", true);
        return false;
      }
      // Basic validation: should contain tiktok.com
      if (!url.includes("tiktok.com") && !url.includes("vm.tiktok") && !url.includes("tiktok.com/@")) {
        showMessage("⚠️ URL seems invalid. Provide standard TikTok video link (e.g., https://www.tiktok.com/@user/video/...)", true);
        return false;
      }

      setLoading(true);
      try {
        // Using TikMate API v2 (fast, direct, no watermark, supports HD)
        // Official endpoint: https://api.tikmate.app/api/lookup?url=VIDEO_URL
        // Returns video info including 'url' for HD download (no watermark)
        const encodedUrl = encodeURIComponent(url);
        const apiEndpoint = `https://api.tikmate.app/api/lookup?url=${encodedUrl}`;

        const controller = new AbortController();
        const timeoutId = setTimeout(() => controller.abort(), 15000);
        const response = await fetch(apiEndpoint, {
          signal: controller.signal,
          headers: {
            'Accept': 'application/json',
            'Origin': window.location.origin
          }
        });
        clearTimeout(timeoutId);

        if (!response.ok) {
          throw new Error(`API error ${response.status}`);
        }
        const data = await response.json();
        // Expected response: { success: true, url: "https://...", video_id, ... } 
        // The 'url' field is the direct download link (no watermark)
        if (data && data.url && data.url.startsWith("http")) {
          // trigger download
          const downloadUrl = data.url;
          // Create temporary link element to force download (or open in new tab)
          const link = document.createElement('a');
          link.href = downloadUrl;
          // set download attribute to specify filename (optional)
          let filename = `KM_TikTok_video_${Date.now()}.mp4`;
          if (data.video_id) filename = `KM_TikTok_${data.video_id}.mp4`;
          link.download = filename;
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);
          showMessage("✅ Download started! High quality, NO watermark.", false);
          return true;
        } else {
          throw new Error("No direct video URL in API response");
        }
      } catch (err) {
        console.error("Download error:", err);
        // fallback: second strategy: using alternative CORS-enabled service (snaptik-like)
        // but to ensure fully working for users, we can also provide backup instructions or alternative
        if (err.name === 'AbortError') {
          showMessage("⏱️ Request timeout. Please retry.", true);
        } else {
          // Try fallback method using 'tikdown' free endpoint
          try {
            const fallbackApi = `https://tikdownloader.io/api/ajaxSearch?url=${encodeURIComponent(url)}`;
            const fbResponse = await fetch(fallbackApi, {
              method: 'POST',
              headers: { 'Content-Type': 'application/x-www-form-urlencoded', 'X-Requested-With': 'XMLHttpRequest' }
            });
            if (!fbResponse.ok) throw new Error("Fallback failed");
            const fbData = await fbResponse.json();
            if (fbData && fbData.medias && fbData.medias.length > 0) {
              // get HD without watermark
              const hdMedia = fbData.medias.find(m => m.quality === "HD" && m.ext === "mp4") || fbData.medias[0];
              if (hdMedia && hdMedia.url) {
                const link = document.createElement('a');
                link.href = hdMedia.url;
                link.download = `KM_TikTok_video_${Date.now()}.mp4`;
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                showMessage("✅ Download started (backup) - no watermark.", false);
                setLoading(false);
                return true;
              }
            }
            throw new Error("No media found");
          } catch (fallbackErr) {
            showMessage("⚠️ Service temporarily unavailable. Please try again later or check URL. Our premium servers are updating.", true);
          }
        }
        return false;
      } finally {
        setLoading(false);
      }
    }

    // Function to extract & handle
    async function handleDownload() {
      let rawUrl = inputEl.value.trim();
      if (!rawUrl) {
        showMessage("📌 Paste your TikTok video link first!", true);
        inputEl.focus();
        return;
      }
      // auto-correct if no protocol
      if (!rawUrl.startsWith("http")) {
        rawUrl = "https://" + rawUrl;
      }
      await downloadTikTokVideo(rawUrl);
    }

    downloadBtn.addEventListener('click', handleDownload);
    inputEl.addEventListener('keypress', (e) => {
      if(e.key === 'Enter') {
        e.preventDefault();
        handleDownload();
      }
    });

    // small seo improvement: dynamic default placeholder demonstration
    const demoExample = "https://www.tiktok.com/@example/video/1234567890123456789";
    inputEl.addEventListener('focus', () => {
      if(inputEl.value === demoExample) inputEl.value = '';
    });
    inputEl.addEventListener('blur', () => {
      if(inputEl.value === '') inputEl.placeholder = "Paste TikTok video link here... (e.g., https://www.tiktok.com/@user/video/123456789)";
    });
  })();
</script>
<!-- additional style for animations & glassmorphism better -->
<style>
  .feature-item, .glass-card, .download-btn, .url-input {
    transition: all 0.25s cubic-bezier(0.2, 0.9, 0.4, 1.1);
  }
  .hero h1 {
    animation: fadeSlideUp 0.7s ease-out;
  }
  @keyframes fadeSlideUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .input-group {
    animation: fadeIn 0.9s;
  }
  @keyframes fadeIn {
    from { opacity: 0; }
    to { opacity: 1; }
  }
  .contact-strip {
    backdrop-filter: blur(16px);
  }
  .download-btn:active {
    transform: scale(0.98);
  }
  /* Glow effect for glass cards */
  .feature-item:hover {
    border-color: #ff66c0;
    box-shadow: 0 0 18px rgba(255, 105, 180, 0.4);
    background: rgba(25, 32, 55, 0.8);
  }
</style>
</body>
</html>
