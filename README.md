<!doctype html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>ZackMC-Mods — Fabric Mod</title>
<style>
:root{--bg:#08090c;--card:#111318;--text:#f5f6f8;--muted:#a3a8b2;--line:#272a32;--gold:#f2b84b;--gold2:#ffda7c}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,sans-serif;line-height:1.6}
a{color:inherit;text-decoration:none}
.nav{position:sticky;top:0;z-index:5;height:72px;display:flex;align-items:center;justify-content:space-between;padding:0 6%;border-bottom:1px solid var(--line);background:#08090cdd;backdrop-filter:blur(15px)}
.brand{font-size:18px;font-weight:800;display:flex;align-items:center;gap:9px}
.logo{display:grid;place-items:center;width:32px;height:32px;border-radius:9px;background:var(--gold);color:#17120a;font-weight:900}
.navlinks{display:flex;gap:25px;color:var(--muted);font-size:14px}
.navlinks a:hover{color:white}
.btn{display:inline-flex;align-items:center;justify-content:center;padding:12px 18px;border-radius:11px;border:1px solid var(--line);font-weight:700;font-size:14px}
.primary{background:var(--gold);color:#17120a;border-color:var(--gold)}
.primary:hover{background:var(--gold2)}
.hero{max-width:900px;margin:auto;text-align:center;padding:105px 24px 65px}
.tag,.eyebrow{color:var(--gold);font-size:11px;font-weight:800;letter-spacing:.16em}
h1{font-size:clamp(50px,8vw,90px);line-height:.97;letter-spacing:-.055em;margin:20px 0}
h1 span{color:var(--gold)}
.hero p{max-width:670px;margin:auto;color:var(--muted);font-size:18px}
.actions{display:flex;justify-content:center;gap:12px;flex-wrap:wrap;margin:30px 0 16px}
.small{font-size:12px;color:#707680}
.small b{color:#69d391}
.preview{display:flex;justify-content:center;padding:10px 24px 90px}
.balance{width:min(620px,100%);padding:35px;text-align:center;border:1px solid #343944;border-radius:18px;background:linear-gradient(145deg,#191c23,#0e1015);box-shadow:0 25px 80px #0008}
.money{font-size:clamp(42px,7vw,68px);font-weight:850;color:var(--gold)}
section{max-width:1050px;margin:auto;padding:85px 24px}
.title{font-size:40px;line-height:1.1;letter-spacing:-.04em;margin:10px 0 35px}
.cards{display:grid;grid-template-columns:repeat(4,1fr);gap:14px}
.card{background:var(--card);border:1px solid var(--line);border-radius:15px;padding:25px}
.icon{font-size:23px;color:var(--gold);margin-bottom:15px}
.card h3{margin:0 0 8px}
.card p{margin:0;color:var(--muted);font-size:14px}
.dark{max-width:none;padding-left:calc((100% - 1050px)/2 + 24px);padding-right:calc((100% - 1050px)/2 + 24px);background:#0d0f13;border-top:1px solid var(--line);border-bottom:1px solid var(--line)}
.commands{display:grid;gap:10px}
.command{display:flex;justify-content:space-between;gap:20px;background:var(--card);border:1px solid var(--line);border-radius:15px;padding:18px 20px}
.command span{color:var(--muted);font-size:13px}
code{font-family:monospace;color:var(--gold);background:#090a0d;padding:3px 7px;border-radius:6px}
.downloadbox{display:flex;justify-content:space-between;align-items:center;gap:30px;padding:35px;border-radius:20px;border:1px solid #3b3324;background:linear-gradient(120deg,#17130c,#111318)}
.downloadbox p{color:var(--muted);max-width:650px}
.steps{list-style:none;padding:0;margin:0;display:grid;gap:12px;counter-reset:s}
.steps li{counter-increment:s;position:relative;padding:19px 20px 19px 63px;background:var(--card);border:1px solid var(--line);border-radius:13px;color:var(--muted)}
.steps li:before{content:counter(s);position:absolute;left:19px;top:19px;width:28px;height:28px;display:grid;place-items:center;border-radius:8px;background:#211b0e;color:var(--gold);font-weight:800}
.steps b{color:white}
.notice{max-width:1050px;margin:0 auto 75px;padding:18px 20px;border-radius:12px;background:#12100b;border:1px solid #3a3325;color:#c4c8cf;font-size:13px}
.notice strong{color:var(--gold)}
footer{border-top:1px solid var(--line);padding:28px 6%;display:flex;justify-content:space-between;color:#696e77;font-size:11px}
@media(max-width:800px){.navlinks{display:none}.cards{grid-template-columns:1fr 1fr}.downloadbox{flex-direction:column;align-items:flex-start}.command{flex-direction:column;gap:7px}.dark{padding-left:24px;padding-right:24px}}
@media(max-width:520px){.cards{grid-template-columns:1fr}.title{font-size:33px}footer{flex-direction:column;gap:10px}}
</style>
</head>
<body>
<header class="nav">
<a class="brand" href="#home"><span class="logo">Z</span>ZackMC-Mods</a>
<nav class="navlinks">
<a href="#features">Features</a>
<a href="#commands">Befehle</a>
<a href="#install">Installation</a>
</nav>
<a class="btn primary" href="#download">Download</a>
</header>

<main id="home">
<section class="hero">
<div class="tag">FABRIC • MINECRAFT JAVA • 1.21.11</div>
<h1>Deine Balance.<br><span>Deine Anzeige.</span></h1>
<p>ZackMC-Mods ist eine clientseitige Anzeige- und Simulations-Mod. FakePayments sieht wie eine Zahlung aus, überträgt aber kein echtes Geld.</p>
<div class="actions">
<a class="btn primary" href="#download">↓ Mod herunterladen</a>
<a class="btn" href="#commands">Befehle</a>
</div>
<div class="small"><b>●</b> Client-only • Keine echten Zahlungen</div>
</section>

<div class="preview">
<div class="balance">
<div class="tag">ZACKMC-MODS • FAKEBALANCE</div>
<div class="money">$1,000,000</div>
<div class="small">Nur lokale Anzeige</div>
</div>
</div>

<section id="features">
<div class="eyebrow">NEUE VERSION</div>
<h2 class="title">Mehr Funktionen, trotzdem unsichtbar.</h2>
<div class="cards">
<article class="card"><div class="icon">◈</div><h3>Fake Balance</h3><p>Setze einen beliebigen Betrag, der nur lokal angezeigt wird.</p></article>
<article class="card"><div class="icon">💸</div><h3>FakePayments</h3><p>Aktiviere FakePayments und benutze danach <code>/pay Name Betrag</code>. Die Zahlung wird nur lokal simuliert.</p></article>
<article class="card"><div class="icon">👁</div><h3>Unsichtbar</h3><p>Keine sichtbare Mod-Anzeige. Der Status wird erst mit dem Status-Befehl angezeigt.</p></article>
<article class="card"><div class="icon">🛡</div><h3>Client-only</h3><p>Keine echte Zahlungs- oder Server-Transaktion wird ausgeführt.</p></article>
</div>
</section>

<section id="commands" class="dark">
<div class="eyebrow">BEFEHLE</div>
<h2 class="title">Alles über den Chat.</h2>
<div class="commands">
<div class="command"><code>/fakebalance 1000000</code><span>Fake-Guthaben setzen</span></div>
<div class="command"><code>/fakebalance off</code><span>Fake-Anzeige deaktivieren</span></div>
<div class="command"><code>/fakebalance status</code><span>Status nur im Chat anzeigen</span></div>
<div class="command"><code>/fakebalance fakepayments on</code><span>FakePayments dauerhaft aktivieren</span></div>
<div class="command"><code>/pay Max Mustermann 10000</code><span>Fake-Zahlung simulieren, solange FakePayments aktiv ist</span></div>
<div class="command"><code>/fakebalance fakepayments off</code><span>FakePayments manuell deaktivieren</span></div>
</div>
</section>

<section id="download">
<div class="downloadbox">
<div>
<div class="eyebrow">DOWNLOAD</div>
<h2 class="title">ZackMC-Mods 1.21.11</h2>
<p>Die aktuelle Mod-Version. Klicke auf den Button, um die JAR direkt herunterzuladen.</p>
</div>
<a class="btn primary" href="#" download="ZackMC-Mods-1.21.11.jar" id="modDownloadBtn">↓ Neue .JAR</a>
</div>
</section>

<section id="install">
<div class="eyebrow">INSTALLATION</div>
<h2 class="title">In 4 Schritten startklar.</h2>
<ol class="steps">
<li><b>Fabric für 1.21.11 installieren.</b><br>Starte Minecraft Java anschließend mit dem Fabric-Profil.</li>
<li><b>ZackMC-Mods-JAR herunterladen.</b><br>Nutze den Download-Button auf dieser Seite.</li>
<li><b>JAR in den mods-Ordner legen.</b><br>Windows: <code>%appdata%\.minecraft\mods</code></li>
<li><b>Mit Fabric starten.</b><br>Mit <code>/fakebalance status</code> kannst du den Status im Chat sehen.</li>
</ol>
</section>

<div class="notice">
<strong>Wichtig:</strong> ZackMC-Mods/FakeBalance/FakePayments sind lokale Anzeige- und Simulationsfunktionen. Es wird kein echtes Guthaben verändert, kein Geld übertragen und keine echte Server-Transaktion ausgeführt. Nicht offiziell mit Mojang, Microsoft oder DonutSMP verbunden.
</div>
</main>

<footer>
<div>© 2026 ZackMC-Mods</div>
<div>Unofficial community project • Fabric 1.21.11</div>
</footer>

<script>
(() => {
    const fileName = "ZackMC-Mods-1.21.11.jar";
    const base64 = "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";

    document.getElementById("modDownloadBtn").addEventListener("click", (event) => {
        event.preventDefault();

        try {
            const binary = atob(base64);
            const chunkSize = 1024 * 1024;
            const chunks = [];

            for (let offset = 0; offset < binary.length; offset += chunkSize) {
                const slice = binary.slice(offset, offset + chunkSize);
                const bytes = new Uint8Array(slice.length);
                for (let i = 0; i < slice.length; i++) {
                    bytes[i] = slice.charCodeAt(i);
                }
                chunks.push(bytes);
            }

            const blob = new Blob(chunks, { type: "application/java-archive" });
            const url = URL.createObjectURL(blob);
            const link = document.createElement("a");
            link.href = url;
            link.download = fileName;
            document.body.appendChild(link);
            link.click();
            link.remove();

            setTimeout(() => URL.revokeObjectURL(url), 5000);
        } catch (error) {
            console.error(error);
            alert("Der Download konnte nicht gestartet werden.");
        }
    });
})();
</script>

</body>
</html>
