<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Pizza Alejo | Cursos, Talleres y Consultoría en Masa Napolitana</title>
  <meta name="description" content="Soy Alejandro Díaz (Pizza Alejo), maestro pizzero especializado en masa napolitana. Doy cursos, talleres y consultoría uno a uno para personas, empresas y pizzerías que quieran optimizar su línea de productos y procesos." />
  <meta name="theme-color" content="#e63946" />

  <!-- Open Graph -->
  <meta property="og:title" content="Pizza Alejo | Cursos y Consultoría en Pizza Napolitana" />
  <meta property="og:description" content="Aprende pizza napolitana desde cero o optimiza tu pizzería con sesiones uno a uno con Pizza Alejo." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://tudominio.com" />
  <meta property="og:image" content="https://tudominio.com/og-image.jpg" />

  <!-- Favicon simple (emoji) -->
  <link rel="icon" href="data:image/svg+xml,
    %3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E
    %3Ctext y='0.9em' font-size='90'%3E%F0%9F%8D%95%3C/text%3E%3C/svg%3E" />
  
  <!-- Tipografía (opcional, carga desde Google Fonts) -->
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;600;800&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg: #0b0b0c;
      --paper: #fff8ea; /* crema */
      --red: #e63946;   /* tomate */
      --green:#2a9d8f;  /* albahaca */
      --ink:#1a1a1a;
      --muted:#686868;
      --ring: rgba(230,57,70,.4);
      --radius:16px;
      --maxw:1100px;
      --shadow: 0 10px 30px rgba(0,0,0,.15);
    }
    *{box-sizing:border-box}
    html,body{margin:0;padding:0;background:var(--bg);color:#111;font-family:Manrope,system-ui,-apple-system,Segoe UI,Roboto,Ubuntu,Arial,sans-serif}
    a{color:inherit}
    .wrap{max-width:var(--maxw);margin:auto;padding:24px}
    header.nav{
      position:sticky; top:0; z-index:50;
      backdrop-filter:saturate(160%) blur(10px);
      background:linear-gradient(180deg, rgba(15,15,16,.8), rgba(15,15,16,.5));
      border-bottom:1px solid rgba(255,255,255,.06);
    }
    .nav__inner{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;align-items:center;gap:12px;color:#fff}
    .logo{
      width:40px;height:40px;border-radius:12px;
      display:grid;place-items:center;background:conic-gradient(from 210deg, var(--red), #f4a261, #e9c46a, var(--green));
      box-shadow:0 4px 12px rgba(0,0,0,.25);
    }
    .brand h1{font-size:1.05rem;margin:0;letter-spacing:.2px}
    .nav__links a{color:#eaeaea;text-decoration:none;font-weight:600;opacity:.9}
    .nav__links{display:flex;gap:20px;align-items:center}
    .btn{
      display:inline-flex;align-items:center;justify-content:center;gap:10px;
      padding:12px 18px;border-radius:12px;font-weight:800;text-decoration:none;cursor:pointer;border:2px solid transparent;
      transition:transform .12s ease, box-shadow .2s ease, background .2s ease, border-color .2s ease;
      will-change:transform;
    }
    .btn:focus{outline:none;box-shadow:0 0 0 6px var(--ring)}
    .btn--primary{background:var(--red);color:white}
    .btn--primary:hover{transform:translateY(-1px);box-shadow:0 10px 20px rgba(230,57,70,.35)}
    .btn--ghost{border-color:rgba(255,255,255,.2);color:#fff;background:transparent}
    .btn--ghost:hover{border-color:rgba(255,255,255,.4);transform:translateY(-1px)}
    .hero{
      position:relative;overflow:hidden;color:#fff;isolation:isolate
    }
    /* Fondo con patrón sutil */
    .hero::before{
      content:"";position:absolute;inset:-10%;
      background:
        radial-gradient(1200px 400px at 10% 0%, rgba(230,57,70,.25), transparent 60%),
        radial-gradient(800px 300px at 100% 10%, rgba(42,157,143,.25), transparent 60%),
        linear-gradient(180deg, rgba(255,255,255,.04), transparent 25%);
      z-index:-2;
    }
    .hero__grid{display:grid;grid-template-columns:1.1fr .9fr;gap:28px;align-items:center;padding:56px 24px}
    @media (max-width:900px){.hero__grid{grid-template-columns:1fr;padding:32px 12px}}
    .card{
      background:var(--paper);color:var(--ink);border-radius:var(--radius);box-shadow:var(--shadow);padding:28px
    }
    .badge{display:inline-block;background:#111;color:#fff;padding:6px 12px;border-radius:999px;font-size:.9rem;font-weight:800;letter-spacing:.3px}
    .h1{font-size:clamp(2rem, 4vw + .6rem, 3.2rem);line-height:1.05;margin:.3em 0 .2em}
    .lead{font-size:1.1rem;color:#333;max-width:50ch}
    .kpis{display:flex;gap:16px;flex-wrap:wrap;margin:18px 0}
    .kpi{background:#fff;border-radius:12px;padding:12px 14px;min-width:120px;text-align:center;box-shadow:0 4px 10px rgba(0,0,0,.06)}
    .kpi b{display:block;font-size:1.2rem}
    .hero-img{
      aspect-ratio:4/3;border-radius:20px;overflow:hidden;border:10px solid rgba(255,255,255,.08);
      box-shadow:0 20px 50px rgba(0,0,0,.35);background:
        linear-gradient(180deg, rgba(0,0,0,.25), rgba(0,0,0,.4)),
        url('https://images.unsplash.com/photo-1601924578370-6813d0d3d4f1?q=80&w=1600&auto=format&fit=crop') center/cover no-repeat;
    }
    section{scroll-margin-top:80px}
    .section{padding:64px 24px}
    .section h2{color:#fff;font-size:clamp(1.6rem, 2vw + .6rem, 2.2rem);margin:0 0 12px}
    .muted{color:#cfcfcf;opacity:.9;max-width:70ch}
    .grid{display:grid;gap:18px}
    .grid-3{grid-template-columns:repeat(3, 1fr)}
    @media (max-width:1000px){.grid-3{grid-template-columns:1fr 1fr}}
    @media (max-width:700px){.grid-3{grid-template-columns:1fr}}
    .service{background:#111;border:1px solid rgba(255,255,255,.08);border-radius:16px;padding:22px;color:#eaeaea}
    .service h3{margin-top:0}
    .service ul{padding-left:18px}
    .cta-block{display:flex;flex-wrap:wrap;gap:12px;margin-top:12px}
    .list-check{list-style:none;padding-left:0}
    .list-check li{padding-left:28px;position:relative;margin:10px 0}
    .list-check li::before{content:"✔";position:absolute;left:0;top:0;color:var(--green);font-weight:800}
    .faq{background:#111;border:1px solid rgba(255,255,255,.08);border-radius:16px}
    details{border-bottom:1px solid rgba(255,255,255,.08);padding:16px 18px}
    details:last-child{border-bottom:0}
    summary{cursor:pointer;font-weight:700;color:#fff}
    .contact{display:grid;grid-template-columns:1.1fr .9fr;gap:18px}
    @media (max-width:900px){.contact{grid-template-columns:1fr}}
    .contact-card{background:#111;border:1px solid rgba(255,255,255,.08);border-radius:16px;padding:22px;color:#eaeaea}
    footer{padding:40px 24px;border-top:1px solid rgba(255,255,255,.06);color:#bbb}
    .pill{display:inline-block;padding:8px 12px;border-radius:999px;background:#fff;color:#111;font-weight:800}
    .note{font-size:.95rem;color:#333;background:#fff;border-radius:12px;padding:10px 14px;margin-top:10px}
    .sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0,0,0,0);white-space:nowrap;border:0}
  </style>

  <!-- Estructurados: negocio/servicio + FAQ -->
  <script type="application/ld+json">
  {
    "@context":"https://schema.org",
    "@type":"ProfessionalService",
    "name":"Pizza Alejo",
    "image":"https://tudominio.com/og-image.jpg",
    "description":"Cursos, talleres y consultoría uno a uno sobre pizza napolitana.",
    "url":"https://tudominio.com",
    "sameAs":["https://instagram.com/pizzaalejo"],
    "areaServed":"ES",
    "brand":"Pizza Alejo",
    "founder":{
      "@type":"Person",
      "name":"Alejandro Díaz",
      "jobTitle":"Maestro pizzero"
    }
  }
  </script>

  <script type="application/ld+json">
  {
    "@context":"https://schema.org",
    "@type":"FAQPage",
    "mainEntity":[
      {"@type":"Question","name":"¿Quién puede tomar los cursos?","acceptedAnswer":{"@type":"Answer","text":"Cualquier persona amante de la pizza, con o sin experiencia. Adapto el contenido al nivel de cada alumno o equipo."}},
      {"@type":"Question","name":"¿Qué formato tienen los talleres?","acceptedAnswer":{"@type":"Answer","text":"Pueden ser individuales, grupales, para empresas o para pizzerías que quieran mejorar procesos y recetas. También ofrezco sesiones uno a uno."}},
      {"@type":"Question","name":"¿En qué te especializas?","acceptedAnswer":{"@type":"Answer","text":"En masa napolitana: formulación, fermentación, manejo, estirado, horneado y estandarización de tiempos y producto."}},
      {"@type":"Question","name":"¿Cómo reservo?","acceptedAnswer":{"@type":"Answer","text":"Escríbeme por Instagram en @pizzaalejo para coordinar fechas y necesidades."}}
    ]
  }
  </script>
</head>
<body>
  <a class="sr-only" href="#contenido">Saltar al contenido principal</a>

  <!-- NAV -->
  <header class="nav">
    <div class="wrap nav__inner">
      <div class="brand">
        <div class="logo" aria-hidden="true">🍕</div>
        <h1>PIZZA ALEJO</h1>
      </div>
      <nav class="nav__links" aria-label="Navegación principal">
        <a href="#servicios">Servicios</a>
        <a href="#metodologia">Metodología</a>
        <a href="#faq">FAQ</a>
        <a href="#contacto" class="btn btn--primary">Reservar por Instagram</a>
      </nav>
    </div>
  </header>

  <!-- HERO -->
  <main id="contenido" class="hero">
    <div class="wrap hero__grid">
      <div class="card">
        <span class="badge">Masa Napolitana • Cursos • Consultoría</span>
        <h2 class="h1">Soy Alejandro Díaz, <span style="color:var(--red)">pizzero profesional</span> con 5 años de experiencia</h2>
        <p class="lead">
          Trabajo todo tipo de masas y me especializo en <strong>masa napolitana</strong>. 
          Doy <strong>cursos y talleres personalizados</strong> para personas y grupos, 
          y <strong>consultoría uno a uno</strong> para empresas y pizzerías que quieran mejorar recetas, 
          horneado, tiempos y su línea de productos.
        </p>
        <div class="kpis" aria-label="Datos destacados">
          <div class="kpi"><b>5+</b><small>años de oficio</small></div>
          <div class="kpi"><b>1 a 1</b><small>mentoría personalizada</small></div>
          <div class="kpi"><b>Napolitana</b><small>especialización</small></div>
        </div>
        <div class="cta-block">
          <a class="btn btn--primary" href="https://instagram.com/pizzaalejo" target="_blank" rel="noopener noreferrer" aria-label="Abrir Instagram de Pizza Alejo">
            Reservar por Instagram
          </a>
          <a class="btn btn--ghost" href="#servicios">Ver servicios</a>
        </div>
        <p class="note">¿Eres pizzería? Te ayudo a <b>estandarizar procesos</b>, <b>optimizar tiempos</b> y <b>elevar la calidad</b>.</p>
      </div>
      <div class="hero-img" role="img" aria-label="Pizza napolitana saliendo del horno"></div>
    </div>
  </main>

  <!-- SERVICIOS -->
  <section id="servicios" class="section">
    <div class="wrap">
      <h2>Servicios</h2>
      <p class="muted">Aprende desde cero o lleva tu pizza al siguiente nivel. Programas a medida para individuos, grupos, empresas y pizzerías.</p>
      <div class="grid grid-3" style="margin-top:18px">
        <article class="service">
          <h3>Curso Individual</h3>
          <p>Sesiones 1:1 enfocadas en tus objetivos. Ideal para principiantes o aficionados que quieran bases sólidas.</p>
          <ul class="list-check">
            <li>Masa napolitana: formulación y fermentación</li>
            <li>Estirado, topping balanceado y horneado</li>
            <li>Horno doméstico y profesional</li>
          </ul>
          <div class="cta-block">
            <a class="btn btn--primary" href="https://instagram.com/pizzaalejo" target="_blank" rel="noopener">Reservar</a>
            <span class="pill" aria-label="Nivel: todos los niveles">Todos los niveles</span>
          </div>
        </article>

        <article class="service">
          <h3>Talleres Grupales</h3>
          <p>Experiencias prácticas para amigos, equipos o eventos de empresa. Aprendizaje colaborativo y divertido.</p>
          <ul class="list-check">
            <li>Grupos reducidos y dinámicos</li>
            <li>Recetas reproducibles y estandarizadas</li>
            <li>Certificado de participación</li>
          </ul>
          <div class="cta-block">
            <a class="btn btn--primary" href="https://instagram.com/pizzaalejo" target="_blank" rel="noopener">Coordinar</a>
            <span class="pill">Grupal</span>
          </div>
        </article>

        <article class="service">
          <h3>Consultoría para Pizzerías</h3>
          <p>Optimiza tu operación, eleva la calidad y mejora la consistencia del producto con acompañamiento experto.</p>
          <ul class="list-check">
            <li>Optimización de tiempos y mise en place</li>
            <li>Estándares de horneado y salida</li>
            <li>Diseño y mejora de línea de productos</li>
          </ul>
          <div class="cta-block">
            <a class="btn btn--primary" href="https://instagram.com/pizzaalejo" target="_blank" rel="noopener">Agendar diagnóstico</a>
            <span class="pill">B2B</span>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- METODOLOGÍA -->
  <section id="metodologia" class="section">
    <div class="wrap">
      <h2>Metodología</h2>
      <p class="muted">Aprendizaje práctico con enfoque en resultados. El contenido se adapta a tu nivel y objetivos.</p>
      <div class="grid grid-3" style="margin-top:18px">
        <div class="service">
          <h3>1) Diagnóstico</h3>
          <p>Conozco tu contexto, equipamiento, objetivos y tiempos para armar un plan realista.</p>
        </div>
        <div class="service">
          <h3>2) Manos en la masa</h3>
          <p>Práctica guiada: amasado, boleado, fermentación, estirado, armado y horneado.</p>
        </div>
        <div class="service">
          <h3>3) Estandarización</h3>
          <p>Documentos, recetas y tiempos claros para repetir calidad una y otra vez.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- FAQ -->
  <section id="faq" class="section">
    <div class="wrap">
      <h2>Preguntas frecuentes</h2>
      <div class="faq">
        <details>
          <summary>¿Necesito experiencia previa?</summary>
          <p>No. Trabajo con personas sin experiencia y con profesionales que desean perfeccionarse.</p>
        </details>
        <details>
          <summary>¿Incluyes recetas y fichas técnicas?</summary>
          <p>Sí. Entrego recetas, parámetros de fermentación y guías de horneado para replicar en casa o en pizzería.</p>
        </details>
        <details>
          <summary>¿Puedes adaptar el contenido a mi horno?</summary>
          <p>Claro. Ajustamos a horno doméstico, eléctrico, a gas o leña para lograr el mejor resultado posible.</p>
        </details>
        <details>
          <summary>¿Cómo reservo fecha y lugar?</summary>
          <p>Escríbeme por Instagram <a href="https://instagram.com/pizzaalejo" target="_blank" rel="noopener">@pizzaalejo</a> y coordinamos.</p>
        </details>
      </div>
    </div>
  </section>

  <!-- CONTACTO -->
  <section id="contacto" class="section">
    <div class="wrap contact">
      <div class="contact-card">
        <h2>Contacto y reservas</h2>
        <p>La forma más rápida de coordinar es por Instagram. Cuéntame qué quieres lograr y tu disponibilidad.</p>
        <div class="cta-block" style="margin-top:10px">
          <a class="btn btn--primary" href="https://instagram.com/pizzaalejo" target="_blank" rel="noopener" aria-label="Abrir Instagram @pizzaalejo">
            Hablar por Instagram (@pizzaalejo)
          </a>
          <!-- Si algún día quieres agregar WhatsApp, sustituye # por tu link -->
          <!-- <a class="btn btn--ghost" href="https://wa.me/TUNUMERO" target="_blank" rel="noopener">WhatsApp</a> -->
        </div>
        <p class="note">También puedo emitir <b>talleres para empresas</b> y <b>capacitaciones in-house</b>.</p>
      </div>
      <div class="card">
        <h3 style="margin-top:0">Sobre mí</h3>
        <p>Soy <b>Alejandro Díaz</b>, mejor conocido como <b>Pizza Alejo</b>. Hace 5 años que vivo entre harina, agua y hornos. Trabajo todo tipo de masas, con especial foco en la <b>napolitana</b>.</p>
        <ul class="list-check">
          <li>Experiencia real en producción y servicio</li>
          <li>Docencia clara y práctica</li>
          <li>Obsesión por la consistencia del producto</li>
        </ul>
      </div>
    </div>
  </section>

  <footer>
    <div class="wrap" style="display:flex;flex-wrap:wrap;align-items:center;gap:12px;justify-content:space-between">
      <div>© <span id="y"></span> Pizza Alejo — Todos los derechos reservados</div>
      <div>Instagram: <a href="https://instagram.com/pizzaalejo" target="_blank" rel="noopener">@pizzaalejo</a></div>
    </div>
  </footer>

  <script>
    // Año dinámico
    document.getElementById('y').textContent = new Date().getFullYear();

    // Scroll suave
    document.querySelectorAll('a[href^="#"]').forEach(a=>{
      a.addEventListener('click', e=>{
        const id = a.getAttribute('href').slice(1);
        if(!id) return;
        const el = document.getElementById(id);
        if(el){
          e.preventDefault();
          el.scrollIntoView({behavior:'smooth', block:'start'});
          history.replaceState(null, '', '#'+id);
        }
      })
    });
  </script>
</body>
</html>
