# RokLaur-Trans
Website modern pentru firma de transport persoane ROK LAUR TRANS. Rute România – Italia – Sardegna cu microbuze, confort maxim, amabilitate și disponibilitate.
<!doctype html>
<html lang="ro">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>ROK LAUR TRANS — Transport România ↔ Italia (Sardegna)</title>
  <meta name="description" content="ROK LAUR TRANS — transport persoane România–Italia–Sardegna. Confort maxim, amabilitate și disponibilitate. Rezervă microbuz pentru rute din Moldova, Brașov, Sibiu, Deva, Onești, Timișoara, Arad și alte orașe." />
  <link rel="stylesheet" href="styles.css" />
  <link rel="icon" href="data:;base64,iVBORw0KGgo=">
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <a class="brand" href="#">ROK LAUR TRANS</a>
      <nav class="nav">
        <button class="nav-toggle" aria-expanded="false" aria-controls="main-nav">Meniu ☰</button>
        <ul id="main-nav" class="nav-list">
          <li><a href="#acasa">Acasă</a></li>
          <li><a href="#despre">Despre</a></li>
          <li><a href="#rute">Rute & Plecări</a></li>
          <li><a href="#servicii">Servicii</a></li>
          <li><a href="#rezervari">Rezervări</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
      <div class="contact-quick">
        <a class="btn small" href="tel:+393200770695">Sună: +39 320 077 0695</a>
      </div>
    </div>
  </header>

  <main>
    <!-- HERO -->
    <section id="acasa" class="hero">
      <div class="container hero-inner">
        <div class="hero-text">
          <h1>ROK LAUR TRANS — Transport România ↔ Italia (Sardegna)</h1>
          <p class="lead">Confort maxim, amabilitate și disponibilitate. Plecări regulate din majoritatea orașelor din România către toate orașele din Sardegna.</p>
          <div class="hero-cta">
            <a class="btn" href="#rezervari">Rezervă acum</a>
            <a class="btn ghost" href="#rute">Vezi rutele</a>
          </div>
        </div>
        <div class="hero-image" aria-hidden="true">
          <!-- înlocuiește cu o imagine reală a microbuzului -->
          <div class="image-placeholder">Microbuze confortabile</div>
        </div>
      </div>
    </section>

    <!-- USP -->
    <section class="values container">
      <div class="value">
        <h3>Confort de top</h3>
        <p>Microbuze moderne, scaune confortabile și spațiu pentru bagaje.</p>
      </div>
      <div class="value">
        <h3>Amabilitate</h3>
        <p>Echipa noastră pune politetea și grijă pentru pasageri pe primul loc.</p>
      </div>
      <div class="value">
        <h3>Disponibilitate</h3>
        <p>Plecări regulate și flexibilitate pentru rezervări speciale.</p>
      </div>
    </section>

    <!-- About -->
    <section id="despre" class="about container">
      <h2>Despre ROK LAUR TRANS</h2>
      <p>ROK LAUR TRANS oferă servicii profesionale de transport persoane între România, Italia și Sardegna. Avem ani de experiență pe rutele internaționale și ne mândrim cu flota noastră de microbuze întreținute, șoferi profesioniști și atenție la fiecare detaliu pentru călătoria ta.</p>
      <ul>
        <li>Microbuze moderne și sigure</li>
        <li>Șoferi profesioniști și verificați</li>
        <li>Serviciu clienți prietenos și disponibil</li>
      </ul>
    </section>

    <!-- Routes -->
    <section id="rute" class="routes container">
      <h2>Rute & Plecări</h2>
      <p>Plecări din:</p>
      <div class="routes-grid">
        <div class="route-card">
          <h4>Regiunea Moldovei</h4>
          <p>Plecări din principalele orașe: (Iași, Bacău, Onești etc.).</p>
        </div>
        <div class="route-card">
          <h4>Vest & Centru</h4>
          <p>Brașov, Sibiu, Deva, Timișoara, Arad și multe altele.</p>
        </div>
        <div class="route-card">
          <h4>Destinații în Sardegna</h4>
          <p>Ajungem în toate orașele din Sardegna — contactează-ne pentru ora exactă a plecării din zona ta.</p>
        </div>
      </div>
      <p class="note">Pentru program și tarife exacte folosește formularul de rezervare sau sună direct la numerele afișate mai jos.</p>
    </section>

    <!-- Services -->
    <section id="servicii" class="services container">
      <h2>Servicii</h2>
      <ul>
        <li>Transport persoane pe rute internaționale</li>
        <li>Transferuri aeroport / port în Sardegna</li>
        <li>Transport pentru grupuri și excursii</li>
        <li>Posibilitate de rezervare bagaje suplimentare</li>
      </ul>
    </section>

    <!-- Booking -->
    <section id="rezervari" class="booking container">
      <h2>Rezervări</h2>
      <p>Completează formularul de mai jos iar noi te contactăm pentru confirmare. Formularul va crea un mesaj pe care îl poți trimite prin e-mail imediat.</p>

      <form id="booking-form" class="form">
        <div class="form-row">
          <label for="nume">Nume complet</label>
          <input id="nume" name="nume" required placeholder="Ex: Ion Popescu" />
        </div>

        <div class="form-row">
          <label for="telefon">Telefon</label>
          <input id="telefon" name="telefon" required placeholder="+40 7xx xxx xxx" />
        </div>

        <div class="form-row">
          <label for="plecare">Oraș plecare</label>
          <input id="plecare" name="plecare" required placeholder="Ex: Onești" />
        </div>

        <div class="form-row">
          <label for="destinatie">Destinație</label>
          <input id="destinatie" name="destinatie" required placeholder="Ex: Cagliari, Sardegna" />
        </div>

        <div class="form-row">
          <label for="data">Data dorită</label>
          <input id="data" name="data" type="date" required />
        </div>

        <div class="form-row">
          <label for="pers">Număr persoane</label>
          <input id="pers" name="pers" type="number" min="1" value="1" required />
        </div>

        <div class="form-row">
          <label for="mesaj">Mesaj / Observații</label>
          <textarea id="mesaj" name="mesaj" placeholder="Bagaje, preferințe, etc."></textarea>
        </div>

        <div class="form-actions">
          <button type="submit" class="btn">Trimite rezervare (email)</button>
          <a class="btn ghost" id="wa-book" href="#">Trimite pe WhatsApp</a>
        </div>
      </form>

      <p class="small-note">Vom folosi numerele: +39 320 077 0695, +39 329 8914923, +40 767 969 227</p>
    </section>

    <!-- Gallery -->
    <section class="gallery container">
      <h2>Galerie</h2>
      <div class="gallery-grid" aria-hidden="true">
        <div class="img-ph">Microbuz 1</div>
        <div class="img-ph">Microbuz 2</div>
        <div class="img-ph">Interior</div>
      </div>
      <p class="caption">Înlocuiește imaginile cu pozele microbuzelor voastre pentru un impact mai mare.</p>
    </section>

    <!-- Contact -->
    <section id="contact" class="contact container">
      <h2>Contact</h2>
      <p>Sună sau scrie-ne direct:</p>
      <ul class="contact-list">
        <li><strong>Italia:</strong> <a href="tel:+393200770695">+39 320 077 0695</a> — <a href="https://wa.me/393200770695" target="_blank" rel="noopener">WhatsApp</a></li>
        <li><strong>Italia:</strong> <a href="tel:+393298914923">+39 329 891 4923</a> — <a href="https://wa.me/393298914923" target="_blank" rel="noopener">WhatsApp</a></li>
        <li><strong>România:</strong> <a href="tel:+40767969227">+40 767 969 227</a> — <a href="https://wa.me/40767969227" target="_blank" rel="noopener">WhatsApp</a></li>
      </ul>

      <div class="map-note">
        <p>Dacă vrei, pot încorpora o hartă (Google Maps) cu locația sediului / punctele de plecare.</p>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-inner">
      <p>© <span id="year"></span> ROK LAUR TRANS — Toate drepturile rezervate.</p>
      <p class="small">Design & dezvoltare de către <strong>ROK LAUR TRANS</strong> (template generat)</p>
    </div>
  </footer>

  <script src="script.js"></script>
</body>
</html>:root{
  --accent:#0b6efd;
  --bg:#f8f9fb;
  --text:#1a1a1a;
  --muted:#666;
  --container:1100px;
  --radius:10px;
  font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  color-scheme: light;
}

*{box-sizing:border-box}
html,body{height:100%}
body{
  margin:0;
  background:var(--bg);
  color:var(--text);
  line-height:1.5;
  -webkit-font-smoothing:antialiased;
  -moz-osx-font-smoothing:grayscale;
}

.container{
  max-width:var(--container);
  margin:0 auto;
  padding:1.25rem;
}

/* Header */
.site-header{
  background:#fff;
  border-bottom:1px solid #eceff3;
  position:sticky;
  top:0;
  z-index:40;
}
.header-inner{
  display:flex;
  gap:1rem;
  align-items:center;
  justify-content:space-between;
}
.brand{
  font-weight:700;
  color:var(--text);
  text-decoration:none;
  font-size:1.1rem;
}
.nav{display:flex;align-items:center;gap:1rem}
.nav-list{list-style:none;margin:0;padding:0;display:flex;gap:0.5rem}
.nav-list a{display:block;padding:0.5rem 0.75rem;text-decoration:none;color:var(--muted)}
.nav-toggle{display:none;background:none;border:0;font-weight:600}

/* Hero */
.hero{
  background:linear-gradient(180deg, white 0%, #f6fbff 100%);
  padding:2.5rem 0;
}
.hero-inner{
  display:flex;
  gap:2rem;
  align-items:center;
  justify-content:space-between;
  flex-wrap:wrap;
}
.hero-text{flex:1 1 420px}
.hero h1{margin:0 0 0.5rem;font-size:1.8rem}
.lead{color:var(--muted);margin-bottom:1rem}
.hero-image{flex:0 0 360px;min-height:200px;display:flex;align-items:center;justify-content:center}
.image-placeholder{
  width:100%;
  height:100%;
  border-radius:12px;
  background:linear-gradient(90deg,#e6f3ff,#ffffff);
  display:flex;
  align-items:center;
  justify-content:center;
  border:1px solid #e6f0f7;
  color:var(--muted);
  font-weight:600;
  padding:2rem;
}

/* Values */
.values{display:flex;gap:1rem;margin:1.5rem 0;flex-wrap:wrap}
.value{flex:1 1 200px;background:#fff;padding:1rem;border-radius:8px;border:1px solid #eef3fb}

/* Sections */
.about, .routes, .services, .booking, .gallery, .contact{
  margin:1.5rem 0;
  background:#fff;
  padding:1.25rem;
  border-radius:12px;
  border:1px solid #eceff3;
}

/* Routes grid */
.routes-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:1rem;margin-top:1rem}

/* Buttons */
.btn{
  display:inline-block;
  background:var(--accent);
  color:#fff;
  padding:0.6rem 1rem;
  border-radius:8px;
  text-decoration:none;
  border:0;
  cursor:pointer;
  font-weight:600;
}
.btn.ghost, .btn.ghost:link{background:transparent;color:var(--accent);border:1px solid rgba(11,110,253,.12)}

/* Forms */
.form-row{margin-bottom:0.75rem;display:flex;flex-direction:column}
.form-row label{font-size:0.9rem;margin-bottom:0.25rem;color:var(--muted)}
.form-row input, .form-row textarea{
  padding:0.6rem;
  border-radius:8px;
  border:1px solid #e6eef8;
  font-size:1rem;
}
.form-actions{display:flex;gap:0.5rem;align-items:center;margin-top:0.75rem}

/* Gallery */
.gallery-grid{display:flex;gap:0.5rem;flex-wrap:wrap}
.img-ph{flex:1 1 220px;height:140px;background:#f1f5f9;border-radius:8px;display:flex;align-items:center;justify-content:center;color:var(--muted);border:1px dashed #e6eef8}

/* Footer */
.site-footer{padding:1rem 0;background:#fff;border-top:1px solid #eceff3;margin-top:1.5rem}
.footer-inner{display:flex;justify-content:space-between;gap:1rem;flex-wrap:wrap}

/* Utilities */
.small{font-size:0.9rem;color:var(--muted)}
.small-note{font-size:0.85rem;color:var(--muted);margin-top:0.5rem}

/* Responsive */
@media (max-width:880px){
  .nav-list{display:none;flex-direction:column;background:#fff;position:absolute;right:1rem;top:64px;padding:0.5rem;border-radius:8px;box-shadow:0 6px 20px rgba(20,20,40,0.05)}
  .nav-toggle{display:inline-block}
  .hero-inner{flex-direction:column-reverse;align-items:flex-start}
  .hero-image{width:100%}
}// small interaction for menu and booking form
document.addEventListener('DOMContentLoaded', function() {
  // year
  const y = new Date().getFullYear();
  document.getElementById('year').textContent = y;

  // nav toggle
  const navToggle = document.querySelector('.nav-toggle');
  const navList = document.getElementById('main-nav');
  if(navToggle){
    navToggle.addEventListener('click', () => {
      const open = navToggle.getAttribute('aria-expanded') === 'true';
      navToggle.setAttribute('aria-expanded', String(!open));
      if(navList.style.display === 'block') navList.style.display = '';
      else navList.style.display = 'block';
    });
  }

  // booking form that composes an email (no backend required)
  const form = document.getElementById('booking-form');
  const waBtn = document.getElementById('wa-book');

  function makeMessage(data){
    return [
      `Rezervare ROK LAUR TRANS`,
      `Nume: ${data.nume}`,
      `Telefon: ${data.telefon}`,
      `Plecarea din: ${data.plecare}`,
      `Destinatie: ${data.destinatie}`,
      `Data: ${data.data}`,
      `Persoane: ${data.pers}`,
      `Observații: ${data.mesaj || '-'}`,
      ``,
      `— Trimis de pe site`
    ].join('\n');
  }

  form.addEventListener('submit', function(e){
    e.preventDefault();
    const data = {
      nume: form.nume.value.trim(),
      telefon: form.telefon.value.trim(),
      plecare: form.plecare.value.trim(),
      destinatie: form.destinatie.value.trim(),
      data: form.data.value,
      pers: form.pers.value,
      mesaj: form.mesaj.value.trim()
    };
    // basic validation
    if(!data.nume || !data.telefon || !data.plecare || !data.destinatie || !data.data){
      alert('Completează te rog toate câmpurile obligatorii.');
      return;
    }
    const subject = encodeURIComponent('Cerere rezervare ROK LAUR TRANS');
    const body = encodeURIComponent(makeMessage(data));
    // you can add more emails separated by comma
    const mailto = `mailto:roklaurtrans@example.com?subject=${subject}&body=${body}`;
    // open user's email client
    window.location.href = mailto;
  });

  // WhatsApp quick send - uses primul număr italian (adjust if needed)
  waBtn.addEventListener('click', function(e){
    e.preventDefault();
    const phone = '393200770695'; // primul număr +39 320 077 0695 (international format, no +)
    const data = {
      nume: form.nume.value.trim() || '[Nume]',
      telefon: form.telefon.value.trim() || '[Telefon]',
      plecare: form.plecare.value.trim() || '[Plecarea]',
      destinatie: form.destinatie.value.trim() || '[Destinatia]',
      data: form.data.value || '[Data]',
      pers: form.pers.value || '[Persoane]',
      mesaj: form.mesaj.value.trim() || ''
    };
    const text = encodeURIComponent(
      `Cerere rezervare ROK LAUR TRANS\nNume: ${data.nume}\nTelefon: ${data.telefon}\nPlecarea: ${data.plecare}\nDestinatie: ${data.destinatie}\nData: ${data.data}\nPersoane: ${data.pers}\nObservații: ${data.mesaj}`
    );
    const url = `https://wa.me/${phone}?text=${text}`;
    window.open(url, '_blank');
  });

});
