# trp-family-solana-pay
Solana Pay integration for TRP Family - Support Trippy J
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TRP Family • Support Trippy J</title>
  <style>
    body {
      font-family: 'Inter', system-ui, sans-serif;
      background: #0a0a0a;
      color: #e0e0e0;
      text-align: center;
      padding: 40px 20px;
      margin: 0;
    }
    .container {
      max-width: 500px;
      margin: 0 auto;
    }
    h1 { font-size: 2.5rem; margin-bottom: 10px; }
    p { opacity: 0.8; line-height: 1.6; }
    .wallet {
      background: #1a1a1a;
      padding: 15px;
      border-radius: 12px;
      font-family: monospace;
      word-break: break-all;
      margin: 20px 0;
    }
    .btn {
      display: inline-block;
      background: #a855f7;
      color: white;
      padding: 16px 32px;
      border-radius: 50px;
      text-decoration: none;
      font-weight: bold;
      font-size: 1.1rem;
      margin: 20px 10px;
      transition: 0.3s;
    }
    .btn:hover {
      background: #9333ea;
      transform: scale(1.05);
    }
    .qr {
      margin: 30px auto;
      padding: 15px;
      background: white;
      border-radius: 16px;
      width: fit-content;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>TRP Family</h1>
    <p><strong>Support Trippy J</strong><br>Send <strong>0.1 SOL</strong> to unlock access / show support</p>

    <div class="wallet">
      <strong>Wallet:</strong><br>
      26eYMxmVCPK4z9qjjTGPH11yVVTjrij76WxQhTu3vFAM
    </div>

    <a href="solana:26eYMxmVCPK4z9qjjTGPH11yVVTjrij76WxQhTu3vFAM?amount=0.1&label=Trippy%20J%20Support&message=TRP%20Family%20Code%20Activation" 
       class="btn">
      🚀 SEND 0.1 SOL NOW
    </a>

    <p><strong>Code:</strong> <code style="background:#1a1a1a; padding:5px 10px; border-radius:8px;">TRP2026</code></p>

    <div class="qr">
      <img src="https://api.qrserver.com/v1/create-qr-code/?size=300x300&data=solana%3A26eYMxmVCPK4z9qjjTGPH11yVVTjrij76WxQhTu3vFAM%3Famount%3D0.1%26label%3DTrippy%2520J%2520Support%26message%3DTRP%2520Family%2520Code%2520Activation" 
           alt="Solana Pay QR Code">
    </div>

    <p style="font-size:0.9rem; opacity:0.7;">
      Scan with any Solana wallet (Phantom, Solflare, etc.)<br>
      All SOL goes directly to Trippy J's wallet.
    </p>
  </div>
</body>
</html>
