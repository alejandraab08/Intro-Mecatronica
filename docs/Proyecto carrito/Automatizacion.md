---
title: "Práctica: Automatización de un carrito robótico"
---

<style>
.md-sidebar--secondary { display: none !important; }
.md-content__button { display: none; }
.md-typeset .p8 {
  --ink: #1d1d1f;
  --mut: #6e6e73;
  --bg: #f5f5f7;
  --line: #e5e5ea;
  --acc: #ff3b30;
  font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  font-size: 17px;
  line-height: 1.5;
  color: var(--ink);
  -webkit-font-smoothing: antialiased;
}
.p8 * { box-sizing: border-box; }
.md-typeset .p8 h1, .md-typeset .p8 h2, .md-typeset .p8 h3 { font-family: inherit; color: inherit; margin: 0; letter-spacing: -.02em; }
.md-typeset .p8 p { margin: 0; }
.md-typeset .p8 a { color: #0066cc; }
.p8 section { background: var(--bg); border-radius: 28px; padding: 3.4em 2.6em; margin: 0 0 1.1em; overflow: hidden; }
.p8 section.white { background: #fff; border: 1px solid var(--line); }
.p8 section.dark { background: #000; color: #f5f5f7; }
.p8 .eyebrow { font-size: .78em; font-weight: 600; letter-spacing: .12em; text-transform: uppercase; color: var(--acc); margin-bottom: .7em; }
.p8 .dark .eyebrow { color: #ff6961; }
.md-typeset .p8 h2 { font-size: clamp(1.9em, 4.2vw, 2.9em); font-weight: 700; line-height: 1.07; margin-bottom: .55em; }
.md-typeset .p8 h3 { font-size: 1.15em; font-weight: 700; line-height: 1.25; margin-bottom: .35em; }
.p8 .lead { font-size: 1.15em; color: var(--mut); max-width: 44em; }
.p8 .dark .lead { color: #a1a1a6; }
.p8 .grad { background: linear-gradient(90deg, #ff9f0a, #ff3b30 55%, #ff2d55); -webkit-background-clip: text; background-clip: text; color: transparent; }
.md-typeset .p8 .note { font-size: .82em; color: #86868b; margin-top: 1.1em; line-height: 1.45; }
.md-typeset .p8 .sub { font-size: 1.25em; font-weight: 700; letter-spacing: -.01em; margin: 2.2em 0 .3em; }

/* portada */
.p8 .hero { background: linear-gradient(180deg, #fbfbfd 0%, #eeeef1 100%); text-align: center; padding: 4em 1.6em 2.6em; }
.md-typeset .p8 .hero h1 { font-size: clamp(3em, 9vw, 5.6em); font-weight: 800; line-height: .98; letter-spacing: -.045em; }
.p8 .hero .tag { font-size: clamp(1.2em, 2.6vw, 1.6em); font-weight: 600; margin: .7em auto 0; max-width: 30em; line-height: 1.25; letter-spacing: -.01em; }
.p8 .hero .meta { color: #86868b; margin-top: .8em; font-size: .9em; }
.p8 .hero-img { margin: 2.2em auto 0; max-width: 46em; aspect-ratio: 4 / 3; border-radius: 28px; overflow: hidden; box-shadow: 0 40px 80px -34px rgba(170, 30, 0, .5); }
.p8 .hero-img img { width: 100%; height: 100%; object-fit: cover; display: block; }
.p8 .stats { display: grid; grid-template-columns: repeat(4, 1fr); gap: 1em; max-width: 46em; margin: 2.4em auto 0; }
.p8 .stats div { display: flex; flex-direction: column; align-items: center; }
.p8 .stats b { font-size: 2.3em; font-weight: 800; letter-spacing: -.03em; line-height: 1.05; }
.p8 .stats b small { font-size: .5em; font-weight: 700; margin-left: .1em; }
.p8 .stats div > span { font-size: .8em; color: var(--mut); margin-top: .3em; line-height: 1.3; }
.p8 .ficha { display: grid; grid-template-columns: repeat(4, 1fr); gap: .6em; max-width: 46em; margin: 2.4em auto 0; text-align: left; }
.p8 .ficha div { background: #fff; border-radius: 16px; padding: .8em 1em; }
.p8 .ficha small { display: block; font-size: .7em; font-weight: 600; letter-spacing: .08em; text-transform: uppercase; color: #86868b; }
.p8 .ficha strong { font-size: .88em; line-height: 1.3; display: block; margin-top: .2em; }

/* tarjetas */
.p8 .tgrid { display: grid; gap: .9em; grid-template-columns: repeat(auto-fit, minmax(14.5em, 1fr)); margin-top: 2em; }
.p8 .tgrid.two { grid-template-columns: repeat(2, 1fr); }
.p8 .tgrid.three { grid-template-columns: repeat(auto-fit, minmax(13em, 1fr)); }
.p8 .tile { background: #fff; border-radius: 22px; padding: 1.5em 1.4em; }
.p8 .white .tile { background: var(--bg); }
.p8 .dark .tile { background: #1c1c1e; }
.p8 .tile .ico { font-size: 1.9em; line-height: 1; margin-bottom: .55em; }
.p8 .tile .k { font-size: .72em; font-weight: 700; letter-spacing: .1em; text-transform: uppercase; color: var(--acc); margin-bottom: .3em; }
.p8 .tile p { font-size: .93em; color: #424245; }
.p8 .dark .tile p { color: #c7c7cc; }
.p8 .tile .fix { margin-top: .8em; padding-top: .8em; border-top: 1px solid var(--line); }
.p8 .tile .fix b { color: #248a3d; }
.p8 .goal { margin-top: 1.6em; background: #fff; border-radius: 22px; padding: 1.3em 1.5em; border-left: 5px solid var(--acc); font-size: 1em; }

/* fotos y videos */
.p8 .gal { display: grid; grid-template-columns: repeat(auto-fit, minmax(12em, 1fr)); gap: .8em; margin-top: 2em; }
.p8 .gal.four { grid-template-columns: repeat(4, 1fr); }
.md-typeset .p8 figure { display: block; width: auto; max-width: none; margin: 0; text-align: left; }
.p8 figure img, .p8 figure video { width: 100%; height: 19em; object-fit: cover; border-radius: 20px; display: block; background: #000; }
.p8 figure video { object-fit: contain; }
.md-typeset .p8 figcaption { font-style: normal; font-size: .82em; color: #86868b; margin: .6em .3em 0; max-width: none; text-align: left; }
.p8 .dark figcaption { color: #a1a1a6; }
.p8 figcaption b { color: var(--ink); display: block; }
.p8 .dark figcaption b { color: #f5f5f7; }

/* tablas */
.p8 .tw { overflow-x: auto; margin-top: 1.6em; border-radius: 20px; background: #fff; }
.p8 .white .tw { background: var(--bg); }
.p8 table.t { width: 100%; border-collapse: collapse; font-size: .92em; }
.p8 table.t th { text-align: left; font-size: .75em; font-weight: 700; letter-spacing: .08em; text-transform: uppercase; color: #86868b; padding: 1em 1.1em .7em; border-bottom: 1px solid var(--line); }
.p8 table.t td { padding: .85em 1.1em; border-bottom: 1px solid var(--line); vertical-align: top; }
.p8 table.t tr:last-child td { border-bottom: 0; }
.p8 table.t td.n { text-align: right; font-variant-numeric: tabular-nums; white-space: nowrap; }
.p8 table.t th.n { text-align: right; }
.p8 table.t td.nw { white-space: nowrap; }
.p8 table.t.wide { min-width: 36em; }
.p8 table.t tr.sum td { font-weight: 700; background: rgba(0, 0, 0, .025); }
.p8 table.t tr.total td { font-weight: 800; font-size: 1.08em; }
.md-typeset .p8 code { background: #ececf0; color: #d70015; padding: .12em .42em; border-radius: 7px; font-size: .86em; word-break: normal; }
.p8 .pills { display: flex; flex-wrap: wrap; gap: .5em; margin-top: 1.4em; align-items: center; }
.md-typeset .p8 a.pill { display: inline-block; padding: .5em 1.1em; border-radius: 99px; background: #fff; color: var(--ink); font-size: .88em; font-weight: 600; border: 1px solid var(--line); }
.md-typeset .p8 a.pill:hover { border-color: var(--acc); color: var(--acc); }
.md-typeset .p8 a.btn { display: inline-block; padding: .7em 1.4em; border-radius: 99px; background: var(--acc); color: #fff; font-weight: 600; }
.md-typeset .p8 a.btn.alt { background: #fff; color: var(--ink); border: 1px solid #d2d2d7; }
.md-typeset .p8 a.btn:hover { opacity: .85; }

/* pasos del programa */
.p8 .steps { display: grid; grid-template-columns: repeat(3, 1fr); gap: .9em; margin-top: 1.2em; counter-reset: st; }
.p8 .step { background: #fff; border-radius: 22px; padding: 1.3em 1.3em 1.4em; position: relative; }
.p8 .step .num { font-size: .8em; font-weight: 800; color: var(--acc); letter-spacing: .06em; margin-bottom: .5em; }
.p8 .step p { font-size: .92em; color: #424245; }
.p8 .step.hot { background: linear-gradient(135deg, #fff4e5, #ffe9e7); }

/* punto crítico */
.p8 .split { display: grid; grid-template-columns: 1fr 1.15fr; gap: 2.4em; align-items: center; margin-top: 1.6em; }
.p8 .quote { margin: 1.4em 0; padding: 1.1em 1.3em; border-radius: 18px; background: #1c1c1e; font-size: 1.05em; font-weight: 600; color: #f5f5f7; }
.p8 .dark .txt p { color: #c7c7cc; }
.p8 .dark .txt p b { color: #fff; }
.p8 .chart-box { margin-top: 2.4em; background: #0d0d0f; border-radius: 22px; padding: 1.6em 1.4em 1.3em; }
.p8 .chart { width: 100%; height: auto; display: block; }
.p8 .legend { display: flex; flex-wrap: wrap; gap: 1.2em; font-size: .85em; color: #c7c7cc; margin-top: .6em; }
.p8 .legend i { display: inline-block; width: 1.6em; height: 4px; border-radius: 4px; vertical-align: middle; margin-right: .45em; }

/* número grande */
.p8 .big-n { font-size: clamp(3em, 7vw, 4.6em); font-weight: 800; letter-spacing: -.045em; line-height: 1; }

/* barras de resultados */
.p8 .bars { margin-top: 2em; display: grid; gap: 1.8em; }
.p8 .bars h3 { font-size: 1em; margin-bottom: .7em; }
.p8 .bars h3 small { font-weight: 500; color: #86868b; }
.p8 .row { display: grid; grid-template-columns: 10.5em 1fr 5.5em; gap: .9em; align-items: center; margin-top: .55em; font-size: .93em; }
.p8 .row .lbl { color: var(--mut); }
.p8 .row b { text-align: right; font-variant-numeric: tabular-nums; }
.p8 .bar { height: 14px; background: #e5e5ea; border-radius: 99px; overflow: hidden; }
.p8 .bar span { display: block; height: 100%; width: var(--w); border-radius: 99px; background: #aeaeb2; transition: width 1.3s cubic-bezier(.2, .7, .2, 1); }
.p8 .bar span.best { background: linear-gradient(90deg, #ff9f0a, #ff3b30); }

/* equipo */
.p8 .pers .av { width: 3em; height: 3em; border-radius: 50%; display: grid; place-items: center; font-weight: 800; color: #fff; background: linear-gradient(135deg, #ff9f0a, #ff3b30); margin-bottom: .8em; }
.p8 .pers em { display: block; font-style: normal; font-size: .82em; font-weight: 600; color: var(--acc); margin-bottom: .5em; }

/* diccionario */
.p8 .dict { display: grid; grid-template-columns: repeat(auto-fit, minmax(17em, 1fr)); gap: 0 2em; margin-top: 1.6em; }
.p8 .dict div { padding: .85em 0; border-bottom: 1px solid var(--line); font-size: .93em; }
.p8 .dict strong { display: block; font-size: 1.02em; margin-bottom: .15em; }
.p8 .dict span { color: var(--mut); }

/* referencias */
.p8 .refs p { padding-left: 2.2em; text-indent: -2.2em; margin: 0 0 .9em; font-size: .9em; color: #424245; overflow-wrap: anywhere; }

/* animación al bajar */
.p8.js .rv { opacity: 0; transform: translateY(26px); transition: opacity .8s cubic-bezier(.2, .7, .2, 1), transform .8s cubic-bezier(.2, .7, .2, 1); }
.p8.js .rv.in { opacity: 1; transform: none; }
.p8.js .rv:not(.in) .bar span { width: 0; }

@media (max-width: 760px) {
  .md-typeset .p8 { font-size: 16px; }
  .p8 section { padding: 2.3em 1.3em; border-radius: 22px; }
  .p8 .hero { padding: 3em 1.1em 2em; }
  .p8 .stats, .p8 .ficha { grid-template-columns: repeat(2, 1fr); }
  .p8 .steps, .p8 .tgrid.two { grid-template-columns: 1fr; }
  .p8 .split { grid-template-columns: 1fr; gap: 1.4em; }
  .p8 .row { grid-template-columns: 1fr 5em; }
  .p8 .row .lbl { grid-column: 1 / -1; margin-bottom: -.4em; }
  .p8 .gal.four { grid-template-columns: repeat(2, 1fr); }
  .p8 figure img, .p8 figure video { height: 15em; }
}
</style>

<div class="p8">

<!-- ============ PORTADA ============ -->
<section class="hero">
  <div class="eyebrow">Práctica · Introducción a la Mecatrónica</div>
  <h1>Carro Miranda.</h1>
  <p class="tag">Un carrito que juega fútbol <span class="grad">sin que nadie lo maneje.</span></p>
  <p class="meta">Universidad Iberoamericana Puebla · Miranda's Team</p>
  <div class="hero-img">
    <img src="../../imVS/carro_vision/carro_detalle.jpg" alt="El Carro Miranda con su pinza en V al frente y su paleta para patear">
  </div>
  <div class="stats rv">
    <div><b><span data-to="4.2">4.2</span><small>s</small></b><span>su gol más rápido</span></div>
    <div><b><span data-to="45">45</span></b><span>versiones del programa</span></div>
    <div><b><span data-to="30">30</span></b><span>decisiones por segundo</span></div>
    <div><b><span data-to="0.13">0.13</span><small>s</small></b><span>de retraso corregido</span></div>
  </div>
  <div class="ficha">
    <div><small>Materia</small><strong>Introducción a la Mecatrónica</strong></div>
    <div><small>Institución</small><strong>Ibero Puebla</strong></div>
    <div><small>Proyecto</small><strong>Carro Miranda</strong></div>
    <div><small>Equipo</small><strong>Miranda's Team</strong></div>
  </div>
</section>

<!-- ============ RESUMEN ============ -->
<section class="white rv">
  <div class="eyebrow">En pocas palabras</div>
  <h2>Ve. Piensa. <span class="grad">Anota.</span></h2>
  <p class="lead">Construimos un carrito robótico que juega fútbol por su cuenta. Una cámara mira la cancha desde arriba, una computadora decide qué hacer y el carrito obedece. Su trabajo es encontrar una pelota verde y empujarla hasta la portería rival, sin control remoto y sin nadie que lo maneje.</p>
  <div class="tgrid three">
    <div class="tile"><div class="ico">👁️</div><div class="k">Paso 1</div><h3>Ver</h3><p>Un celular colocado arriba de la cancha funciona como cámara. Desde ahí ve al carrito, a la pelota y las porterías.</p></div>
    <div class="tile"><div class="ico">🧠</div><div class="k">Paso 2</div><h3>Pensar</h3><p>Un programa en la computadora revisa cada imagen y decide si conviene avanzar, girar o patear.</p></div>
    <div class="tile"><div class="ico">🛞</div><div class="k">Paso 3</div><h3>Moverse</h3><p>La orden viaja por Bluetooth hasta el carrito, que mueve sus ruedas o patea la pelota.</p></div>
  </div>
  <div class="goal"><b>Objetivo de la práctica:</b> automatizar el carrito para que anote un gol solo, juntando tres áreas de la mecatrónica: la visión por computadora (que la computadora "entienda" lo que ve una cámara), la electrónica de control y el diseño mecánico.</div>
</section>

<!-- ============ 1. ELECTRÓNICA ============ -->
<section class="rv">
  <div class="eyebrow">1 · Electrónica y hardware</div>
  <h2>Cada pieza, <span class="grad">explicada fácil.</span></h2>
  <p class="lead">Estas son las partes que lleva el carrito. Junto a cada nombre técnico va lo que significa en palabras simples.</p>
  <div class="tgrid two">
    <div class="tile"><div class="ico">🧠</div><div class="k">El cerebro</div><h3>ESP32</h3><p>Es un <b>microcontrolador</b>: una computadora diminuta en una sola tarjeta, hecha para controlar motores, luces y sensores. Lo elegimos porque ya trae Bluetooth y es lo bastante rápido para recibir muchas órdenes por segundo.</p></div>
    <div class="tile"><div class="ico">🛟</div><div class="k">El seguro</div><h3>Bluetooth y failsafe</h3><p>El ESP32 recibe las órdenes por <b>Bluetooth</b> (la misma conexión inalámbrica de unos audífonos) con el nombre <code>CARRO_VISION</code>. Tiene un <b>failsafe</b>: si pasa medio segundo sin recibir órdenes, apaga los motores. Así, si se pierde la conexión, el carrito no sale disparado.</p></div>
    <div class="tile"><div class="ico">⚡</div><div class="k">El intermediario</div><h3>Driver TB6612FNG</h3><p>Las señales del ESP32 son muy débiles y no alcanzan para mover un motor. El <b>driver</b> recibe esas órdenes y les pone la energía de las baterías. Es el puente entre el cerebro y los músculos.</p></div>
    <div class="tile"><div class="ico">🎚️</div><div class="k">El acelerador</div><h3>PWM a 20 kHz</h3><p>Para cambiar la velocidad, el driver prende y apaga el motor muchísimas veces por segundo: entre más tiempo esté prendido, más rápido gira. A eso se le llama <b>PWM</b>. Aquí pasa 20,000 veces por segundo (20 kHz), tan rápido que el motor ni lo nota.</p></div>
    <div class="tile"><div class="ico">🛞</div><div class="k">Gira como tanque</div><h3>2 motores TT</h3><p>El carrito no tiene volante. Usa <b>tracción diferencial</b>: si las dos ruedas van a la misma velocidad, avanza derecho; si una va más rápido que la otra, gira hacia el lado de la más lenta, igual que un tanque.</p></div>
    <div class="tile"><div class="ico">🦵</div><div class="k">La pierna</div><h3>Servo SG90</h3><p>Un <b>servomotor</b> es un motor que se mueve a un ángulo exacto en lugar de girar sin parar. Aquí mueve una paleta que patea la pelota: gira 90° en 0.12 segundos y tarda 0.3 segundos en estar listo otra vez.</p></div>
    <div class="tile"><div class="ico">🔋</div><div class="k">La energía</div><h3>2 baterías LiPo</h3><p>Pilas recargables de 3.7 V y 1200 mAh, parecidas a las de un celular. Se cargan con un módulo <b>TP4056</b> (un cargador pequeñito) y se pueden apagar con un interruptor.</p></div>
    <div class="tile"><div class="ico">📷</div><div class="k">Los ojos</div><h3>Cámara y marcador ArUco</h3><p>Un celular en un soporte, arriba de la cancha. En el techo del carrito va un <b>marcador ArUco</b>: un cuadro blanco y negro parecido a un código QR. Con él, la computadora sabe dónde está el carrito y hacia dónde mira. La pelota verde de 8 cm la reconoce por su color.</p></div>
  </div>
  <div class="gal">
    <figure><img src="../../imVS/solcar.jpg" alt="Motores, servo y cables soldados" loading="lazy"><figcaption><b>La electrónica</b>Motores, servo y cables ya soldados, antes de meterlos al carrito.</figcaption></figure>
    <figure><img src="../../imVS/servito.jpg" alt="Servo SG90 en la mano" loading="lazy"><figcaption><b>El servo SG90</b>El motorcito que hace la patada.</figcaption></figure>
  </div>
</section>

<!-- ============ 2. MECÁNICA ============ -->
<section class="white rv">
  <div class="eyebrow">2 · Mecánica y armado</div>
  <h2>Diseñado en computadora. <span class="grad">Impreso en 3D.</span></h2>
  <p class="lead">Las piezas se dibujaron en <b>SolidWorks</b>, un programa para diseñar objetos en 3D, y se imprimieron en <b>PLA</b>, el plástico más usado en las impresoras 3D.</p>
  <div class="tw">
    <table class="t wide">
      <thead><tr><th>Pieza</th><th>Medidas</th><th>Para qué sirve</th></tr></thead>
      <tbody>
        <tr><td class="nw"><b>Base</b></td><td class="nw">130 × 150 × 4 mm</td><td>Es el "piso" del carrito. Ahí van el ESP32, el driver y el resto de la electrónica.</td></tr>
        <tr><td class="nw"><b>Carrocería</b></td><td class="nw">193 × 111 × 131 mm</td><td>La cubierta. Protege los componentes de golpes.</td></tr>
        <tr><td class="nw"><b>Paleta de tiro</b></td><td class="nw">86 × 35 × 6 mm</td><td>Va unida al servo y es la que golpea la pelota.</td></tr>
        <tr><td class="nw"><b>Pinza frontal en V</b></td><td class="nw">Para pelota de 8 cm</td><td>Dos brazos al frente que atrapan la pelota y la mantienen centrada antes de patear.</td></tr>
      </tbody>
    </table>
  </div>
  <p class="note">El carrito completo ocupa 20 × 15 cm en la cancha. Para ahorrar, reutilizamos el ESP32, el driver, los motores, el servo y la base de un proyecto anterior del curso.</p>
  <div class="gal four">
    <figure><img src="../../imVS/carsld.jpg" alt="Base del carrito en SolidWorks" loading="lazy"><figcaption><b>La base en SolidWorks</b>Primero se dibuja con medidas exactas.</figcaption></figure>
    <figure><img src="../../imVS/carhoyo.jpg" alt="Base recién impresa en PLA azul" loading="lazy"><figcaption><b>La base impresa</b>Recién salida de la impresora.</figcaption></figure>
    <figure><img src="../../imVS/Carfin.jpg" alt="Carrocería impresa y pintada" loading="lazy" style="object-position:40% 78%"><figcaption><b>La carrocería</b>Impresa en 3D y pintada a mano.</figcaption></figure>
    <figure><img src="../../imVS/llanm.jpg" alt="Midiendo la llanta con vernier" loading="lazy"><figcaption><b>Medir antes de todo</b>La llanta, medida con un vernier.</figcaption></figure>
  </div>
  <div class="pills">
    <b style="font-size:.88em">Modelos 3D (STL):</b>
    <a class="pill" href="../../Archi/carro/base.stl" download>Base</a>
    <a class="pill" href="../../Archi/carro/carroceria.stl" download>Carrocería</a>
    <a class="pill" href="../../Archi/carro/empujador.stl" download>Empujador</a>
  </div>
</section>

<!-- ============ 3. SOFTWARE ============ -->
<section class="rv">
  <div class="eyebrow">3 · Software y lógica de control</div>
  <h2>De la foto al motor <span class="grad">en 33 milisegundos.</span></h2>
  <p class="lead">El programa que manda todo corre en una computadora. Está escrito en <b>Python</b>, un lenguaje de programación fácil de leer, y usa dos <b>librerías</b> (cajas de herramientas con código ya hecho): <b>OpenCV</b>, para analizar imágenes, y <b>pySerial</b>, para hablar con el ESP32 por Bluetooth.</p>
  <p class="sub">Lo que pasa con cada foto</p>
  <div class="steps">
    <div class="step"><div class="num">01</div><h3>Tomar la foto</h3><p>La cámara toma 30 fotos por segundo de 640 × 360 píxeles (los puntitos de color que forman una imagen).</p></div>
    <div class="step"><div class="num">02</div><h3>¿Dónde estoy?</h3><p>Busca el marcador ArUco para saber dónde está el carrito y hacia dónde apunta.</p></div>
    <div class="step"><div class="num">03</div><h3>¿Dónde está la pelota?</h3><p>Busca el color verde de la pelota en la imagen.</p></div>
    <div class="step hot"><div class="num">04</div><h3>¿Dónde voy a estar?</h3><p>Calcula hacia dónde se va a mover el carrito en los próximos instantes. Más abajo explicamos por qué este paso es tan importante.</p></div>
    <div class="step"><div class="num">05</div><h3>¿Qué hago?</h3><p>Decide la jugada: avanzar, girar o patear.</p></div>
    <div class="step"><div class="num">06</div><h3>Mandar la orden</h3><p>Envía la decisión al ESP32 por Bluetooth.</p></div>
  </div>
  <p class="note">Todo esto se repite 30 veces por segundo, o sea, una vuelta completa cada 33 milisegundos (milésimas de segundo).</p>
  <p class="sub">Las órdenes que recibe el carrito</p>
  <p style="color:var(--mut)">Son mensajes de texto muy cortos. El ESP32 los lee y hace lo que dicen.</p>
  <div class="tw">
    <table class="t wide">
      <thead><tr><th>Comando</th><th>Qué significa</th><th>Ejemplo</th></tr></thead>
      <tbody>
        <tr><td><code>M,izq,der</code></td><td><b>Muévete.</b> Indica la velocidad de la rueda izquierda y de la derecha, de -255 a 255. Los números negativos son reversa y el 0 es quedarse quieto.</td><td><code>M,200,200</code> avanza derecho.<br><code>M,-150,150</code> gira sobre su lugar.</td></tr>
        <tr><td><code>K</code></td><td><b>Patea</b> (de <i>kick</i>, patada en inglés).</td><td>El servo mueve la paleta.</td></tr>
        <tr><td><code>S</code></td><td><b>Alto</b> (de <i>stop</i>). Se detiene de inmediato.</td><td>Frena en seco.</td></tr>
      </tbody>
    </table>
  </div>
</section>

<!-- ============ PUNTO CRÍTICO ============ -->
<section class="dark rv">
  <div class="eyebrow">El punto crítico</div>
  <h2>0.13 segundos <span class="grad">lo cambiaban todo.</span></h2>
  <div class="split">
    <div class="txt">
      <p class="lead">Entre que la cámara ve algo y el carrito reacciona pasan unos 0.13 segundos. Suena a nada, pero el carrito es rápido. Cuando le llegaba la orden de dejar de girar, ya se había pasado; entonces corregía hacia el otro lado y se volvía a pasar.</p>
    </div>
    <div class="txt">
      <div class="quote" style="margin-top:0">Es como manejar viendo la calle en un video con retraso: siempre frenas tarde.</div>
      <p><b>La solución fue predecir.</b> El programa ya no decide con la posición que ve la cámara, sino con la que el carrito va a tener un instante después. Para calcularla, suma los movimientos que ya ordenó y que la cámara todavía no alcanza a ver. Este fue el cambio que más mejoró el control.</p>
    </div>
  </div>
  <div class="chart-box">
    <svg class="chart" viewBox="0 0 740 290" role="img" aria-label="Gráfica de un giro de 90 grados: sin predicción se pasa hasta unos 134 grados y oscila; con predicción llega casi directo">
      <defs><linearGradient id="p8g" x1="0" x2="1"><stop offset="0" stop-color="#ff9f0a"/><stop offset="1" stop-color="#ff3b30"/></linearGradient></defs>
      <g stroke="#2c2c2e" stroke-width="1">
        <line x1="60" y1="250" x2="700" y2="250"/><line x1="60" y1="205" x2="700" y2="205"/><line x1="60" y1="160" x2="700" y2="160"/><line x1="60" y1="70" x2="700" y2="70"/><line x1="60" y1="25" x2="700" y2="25"/>
      </g>
      <g fill="#8e8e93" font-size="14" font-family="inherit" text-anchor="end">
        <text x="50" y="254">0°</text><text x="50" y="209">30°</text><text x="50" y="164">60°</text><text x="50" y="119">90°</text><text x="50" y="74">120°</text><text x="50" y="29">150°</text>
      </g>
      <g fill="#8e8e93" font-size="14" font-family="inherit" text-anchor="middle">
        <text x="167" y="272">0.5 s</text><text x="273" y="272">1.0 s</text><text x="380" y="272">1.5 s</text><text x="487" y="272">2.0 s</text><text x="593" y="272">2.5 s</text><text x="690" y="272">3.0 s</text>
      </g>
      <line x1="60" y1="115" x2="700" y2="115" stroke="#f5f5f7" stroke-opacity=".55" stroke-width="1.5" stroke-dasharray="6 6"/>
      <text x="696" y="107" fill="#f5f5f7" fill-opacity=".7" font-size="14" text-anchor="end">meta: 90°</text>
      <path d="M60.0 250.0 L67.1 241.1 L74.2 224.9 L81.3 205.7 L88.4 185.5 L95.6 164.8 L102.7 143.9 L109.8 122.9 L116.9 101.9 L124.0 82.9 L131.1 67.4 L138.2 56.4 L145.3 50.0 L152.4 48.5 L159.6 51.6 L166.7 58.9 L173.8 69.6 L180.9 82.7 L188.0 97.3 L195.1 112.1 L202.2 126.2 L209.3 138.6 L216.4 148.6 L223.6 155.7 L230.7 159.5 L237.8 160.0 L244.9 157.4 L252.0 152.1 L259.1 144.5 L266.2 135.4 L273.3 125.5 L280.4 115.4 L287.6 106.0 L294.7 97.8 L301.8 91.3 L308.9 86.9 L316.0 84.6 L323.1 84.6 L330.2 86.7 L337.3 90.6 L344.4 95.9 L351.6 102.2 L358.7 109.0 L365.8 115.7 L372.9 122.0 L380.0 127.4 L387.1 131.6 L394.2 134.4 L401.3 135.7 L408.4 135.5 L415.6 133.9 L422.7 131.1 L429.8 127.3 L436.9 123.0 L444.0 118.4 L451.1 113.8 L458.2 109.6 L465.3 106.1 L472.4 103.3 L479.6 101.6 L486.7 100.9 L493.8 101.2 L500.9 102.4 L508.0 104.4 L515.1 107.1 L522.2 110.1 L529.3 113.2 L536.4 116.3 L543.6 119.1 L550.7 121.4 L557.8 123.1 L564.9 124.2 L572.0 124.6 L579.1 124.3 L586.2 123.4 L593.3 121.9 L600.4 120.1 L607.6 118.0 L614.7 115.9 L621.8 113.8 L628.9 112.0 L636.0 110.4 L643.1 109.3 L650.2 108.7 L657.3 108.5 L664.4 108.8 L671.6 109.5 L678.7 110.5 L685.8 111.8 L692.9 113.2 L700.0 114.6" fill="none" stroke="#8e8e93" stroke-width="3" stroke-linejoin="round" stroke-linecap="round"/>
      <path d="M60.0 250.0 L67.1 241.1 L74.2 224.9 L81.3 205.7 L88.4 187.3 L95.6 171.4 L102.7 157.5 L109.8 145.1 L116.9 134.5 L124.0 126.1 L131.1 119.8 L138.2 115.4 L145.3 112.3 L152.4 110.4 L159.6 109.3 L166.7 108.9 L173.8 109.1 L180.9 109.6 L188.0 110.2 L195.1 110.9 L202.2 111.7 L209.3 112.4 L216.4 113.0 L223.6 113.6 L230.7 114.1 L237.8 114.4 L244.9 114.7 L252.0 114.9 L259.1 115.1 L266.2 115.2 L273.3 115.2 L280.4 115.3 L287.6 115.3 L294.7 115.2 L301.8 115.2 L308.9 115.2 L316.0 115.1 L323.1 115.1 L330.2 115.1 L337.3 115.1 L344.4 115.0 L351.6 115.0 L358.7 115.0 L365.8 115.0 L372.9 115.0 L380.0 115.0 L387.1 115.0 L394.2 115.0 L401.3 115.0 L408.4 115.0 L415.6 115.0 L422.7 115.0 L429.8 115.0 L436.9 115.0 L444.0 115.0 L451.1 115.0 L458.2 115.0 L465.3 115.0 L472.4 115.0 L479.6 115.0 L486.7 115.0 L493.8 115.0 L500.9 115.0 L508.0 115.0 L515.1 115.0 L522.2 115.0 L529.3 115.0 L536.4 115.0 L543.6 115.0 L550.7 115.0 L557.8 115.0 L564.9 115.0 L572.0 115.0 L579.1 115.0 L586.2 115.0 L593.3 115.0 L600.4 115.0 L607.6 115.0 L614.7 115.0 L621.8 115.0 L628.9 115.0 L636.0 115.0 L643.1 115.0 L650.2 115.0 L657.3 115.0 L664.4 115.0 L671.6 115.0 L678.7 115.0 L685.8 115.0 L692.9 115.0 L700.0 115.0" fill="none" stroke="url(#p8g)" stroke-width="4" stroke-linejoin="round" stroke-linecap="round"/>
    </svg>
    <div class="legend"><span><i style="background:#8e8e93"></i>Sin predicción</span><span><i style="background:linear-gradient(90deg,#ff9f0a,#ff3b30)"></i>Con predicción</span></div>
    <p class="note">Simulación ilustrativa de un giro de 90° con 0.13 s de retraso. Sin predicción, el carrito se pasa hasta unos 134° y tarda en acomodarse; con predicción llega casi directo.</p>
  </div>
</section>

<!-- ============ 4. VERSIONES Y SIMULADOR ============ -->
<section class="white rv">
  <div class="eyebrow">4 · Cómo evolucionó el programa</div>
  <h2>45 versiones. <span class="grad">Cada una, un error menos.</span></h2>
  <div class="tgrid">
    <div class="tile">
      <div class="big-n grad">1,500</div>
      <p style="margin:.4em 0 1em;font-weight:600;color:var(--ink)">líneas de código llegó a tener una versión</p>
      <p>Llegó un punto en que el programa era tan largo que ya era muy difícil ajustarlo. Lo reescribimos más simple y con una unidad de medida propia: <b>L</b>, el tamaño del marcador ArUco (unos 5.3 cm). Como todo se mide en L y no en píxeles, el programa funciona igual con cualquier cámara y a cualquier altura.</p>
    </div>
    <div class="tile">
      <figure><img src="../../imVS/carro_vision/simulador.jpg" alt="Pantalla del simulador con el carrito y la pelota" loading="lazy" style="height:13em"></figure>
      <h3 style="margin-top:1em">Un simulador</h3>
      <p>Es una copia del carrito y la pelota dentro de la computadora. Ahí probamos y ajustamos la estrategia sin gastar baterías ni desgastar el carrito real.</p>
    </div>
  </div>
</section>

<!-- ============ 5. RESULTADOS ============ -->
<section class="rv">
  <div class="eyebrow">5 · Pruebas y resultados</div>
  <h2>Cuatro veces <span class="grad">más rápido.</span></h2>
  <p class="lead">Medimos cuánto tardaba el carrito en anotar con una versión intermedia del programa y con la versión final. También corrimos 80 partidos completos en el simulador.</p>
  <div class="bars">
    <div>
      <h3>Tiempo para anotar en la cancha real <small>(menos es mejor)</small></h3>
      <div class="row"><span class="lbl">Versión intermedia</span><div class="bar"><span style="--w:100%"></span></div><b>16.9 s</b></div>
      <div class="row"><span class="lbl">Versión final</span><div class="bar"><span class="best" style="--w:24.9%"></span></div><b>4.2 s</b></div>
    </div>
    <div>
      <h3>Goles en 80 partidos simulados <small>(más es mejor)</small></h3>
      <div class="row"><span class="lbl">Versión intermedia</span><div class="bar"><span style="--w:88.75%"></span></div><b>71 de 80</b></div>
      <div class="row"><span class="lbl">Versión final</span><div class="bar"><span class="best" style="--w:100%"></span></div><b>80 de 80</b></div>
    </div>
    <div>
      <h3>Balones perdidos en esos 80 partidos <small>(menos es mejor)</small></h3>
      <div class="row"><span class="lbl">Versión intermedia</span><div class="bar"><span style="--w:100%"></span></div><b>421</b></div>
      <div class="row"><span class="lbl">Versión final</span><div class="bar"><span class="best" style="--w:23%"></span></div><b>97</b></div>
    </div>
  </div>
  <p class="note">Un balón perdido cuenta cada vez que la pelota se le escapó al carrito.</p>
  <div class="gal">
    <figure><video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/n3_primer_gol_poster.jpg" src="../../imVS/carro_vision/n3_primer_gol.mp4"></video><figcaption><b>Antes · gol en 16.9 s</b>Versión intermedia (20 de noviembre).</figcaption></figure>
    <figure><video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/gol_v45_poster.jpg" src="../../imVS/carro_vision/gol_v45.mp4"></video><figcaption><b>Después · gol en 4.2 s</b>Versión final: rodea la pelota, se alinea, la lleva y anota (27 de noviembre).</figcaption></figure>
  </div>
</section>

<!-- ============ 6. PROBLEMAS ============ -->
<section class="white rv">
  <div class="eyebrow">6 · Problemas en las pruebas</div>
  <h2>Lo que salió mal, <span class="grad">y cómo lo arreglamos.</span></h2>
  <p class="lead">Probar con el carrito real sacó a la luz fallas que en papel no se veían. Estas fueron las más importantes.</p>
  <div class="tgrid two">
    <div class="tile"><div class="ico">🌀</div><h3>Se pasaba al girar</h3><p>Con las baterías LiPo quedó más rápido, se pasaba de largo, corregía al revés y se quedaba bailando.</p><p class="fix"><b>Solución:</b> predecir su posición (el punto crítico de arriba) y ajustar el frenado.</p></div>
    <div class="tile"><div class="ico">🥅</div><h3>Autogol</h3><p>Llevando la pelota en la pinza, la empujó hasta nuestra propia portería.</p><p class="fix"><b>Solución:</b> solo acomoda la pelota si está mirando hacia la portería rival. Si mira hacia la nuestra, la suelta.</p></div>
    <div class="tile"><div class="ico">🚧</div><h3>Se atoró con el tripié</h3><p>Chocó con el tripié de la cámara, lo tomó por una pared y se quedó encerrado.</p><p class="fix"><b>Solución:</b> si no logra avanzar, deja de intentarlo, y las "paredes" que aprende se borran a los 5 segundos.</p></div>
    <div class="tile"><div class="ico">💥</div><h3>Le pegaba de lado</h3><p>Golpeaba la pelota con un brazo de la pinza y la sacaba de la cancha.</p><p class="fix"><b>Solución:</b> solo empuja cuando está alineado con la pelota y la portería. Si no, primero se acomoda detrás.</p></div>
    <div class="tile"><div class="ico">🧹</div><h3>Barría la pelota</h3><p>Con la pelota pegada a un costado, giraba en su lugar y la aventaba.</p><p class="fix"><b>Solución:</b> si un giro lo va a hacer chocar con la pelota, primero se aleja en línea recta.</p></div>
    <div class="tile"><div class="ico">🔄</div><h3>La sacaba al rodearla</h3><p>Una de cada cinco veces la tocaba con el costado mientras le daba la vuelta.</p><p class="fix"><b>Solución:</b> ahora la rodea dejando espacio según su ancho real.</p></div>
    <div class="tile"><div class="ico">🟢</div><h3>No veía la pelota</h3><p>La pelota nueva era de un verde más opaco y el programa casi no la encontraba.</p><p class="fix"><b>Solución:</b> el programa aprende el color de la pelota con un clic (a esto se le llama calibrar).</p></div>
    <div class="tile"><div class="ico">📷</div><h3>Se perdía la cámara</h3><p>Windows le cambiaba el número a la cámara y el programa se quedaba sin imagen.</p><p class="fix"><b>Solución:</b> prueba todas las cámaras y usa la que de verdad manda imagen.</p></div>
  </div>
  <div class="gal">
    <figure><video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/depuracion_autogol_poster.jpg" src="../../imVS/carro_vision/depuracion_autogol.mp4"></video><figcaption><b>Buscando el autogol</b>El programa y sus mensajes, lado a lado.</figcaption></figure>
    <figure><video controls muted playsinline preload="metadata" poster="../../imVS/carro_vision/tripie_atasco_poster.jpg" src="../../imVS/carro_vision/tripie_atasco.mp4"></video><figcaption><b>El tripié como obstáculo</b>Las líneas rojas son las "paredes" que aprende al atorarse.</figcaption></figure>
  </div>
</section>

<!-- ============ 7. COSTOS ============ -->
<section class="rv">
  <div class="eyebrow">7 · Costos</div>
  <h2>Todo por <span class="grad">560 pesos.</span></h2>
  <div class="tw">
    <table class="t">
      <thead><tr><th>Concepto</th><th class="n">Costo (MXN)</th></tr></thead>
      <tbody>
        <tr><td>Soporte de celular para la cámara</td><td class="n">150</td></tr>
        <tr><td>Pelota verde de 8 cm y una de repuesto</td><td class="n">40</td></tr>
        <tr><td>Impresión 3D de la pinza en V</td><td class="n">45</td></tr>
        <tr><td>Marcadores ArUco impresos y enmicados</td><td class="n">25</td></tr>
        <tr><td>Cables, termofit y cinta doble cara</td><td class="n">40</td></tr>
        <tr class="sum"><td>Subtotal de la parte de visión</td><td class="n">300</td></tr>
        <tr><td>2 baterías LiPo de 3.7 V y 1200 mAh</td><td class="n">220</td></tr>
        <tr><td>Cargador TP4056</td><td class="n">40</td></tr>
        <tr class="total"><td>Total aproximado</td><td class="n">560</td></tr>
      </tbody>
    </table>
  </div>
  <p class="note">No incluye el ESP32, el driver, los motores, el servo ni la base, porque se reutilizaron del proyecto anterior.</p>
</section>

<!-- ============ 8. CONCLUSIONES ============ -->
<section class="white rv">
  <div class="eyebrow">8 · Conclusiones</div>
  <h2>Lo que <span class="grad">aprendimos.</span></h2>
  <div class="tgrid three">
    <div class="tile"><div class="ico">📏</div><h3>Medir antes de ajustar</h3><p>La mayoría de las fallas no eran errores de lógica, sino medidas mal tomadas: el carrito era más ancho de un lado, la cámara estaba chueca o la pelota era más opaca de lo que creíamos.</p></div>
    <div class="tile"><div class="ico">⏱️</div><h3>Un retraso pequeño importa</h3><p>En un carrito rápido, 0.13 segundos bastan para descontrolarlo. Corregirlo con predicción fue la mejora más grande.</p></div>
    <div class="tile"><div class="ico">✂️</div><h3>Simplificar es avanzar</h3><p>Quitarle cosas al código, en lugar de seguir agregándole, nos dejó avanzar más rápido.</p></div>
    <div class="tile"><div class="ico">🖥️</div><h3>Primero, el simulador</h3><p>Un simulador que se comporta como el carrito real nos ahorró baterías y horas de pruebas.</p></div>
    <div class="tile"><div class="ico">🔩</div><h3>Mecánica y programa van juntos</h3><p>No se pueden pensar por separado. Como la pinza en V es corta, el programa tuvo que aprender a empujar solo cuando el carrito está bien alineado.</p></div>
    <div class="tile"><div class="ico">🚀</div><h3>Lo que sigue</h3><p>Alargar los brazos de la pinza en V, colocar la cámara bien vertical (viendo derecho hacia abajo) y agregarle al carrito un modo de defensa.</p></div>
  </div>
  <div class="pills" style="margin-top:2em">
    <a class="btn" href="../../Archi/Carro_Miranda_codigo.zip" download>Descargar el código</a>
    <a class="btn alt" href="../../Archi/Carro%20Proyecto.zip" download>Descargar los modelos 3D</a>
  </div>
</section>

<!-- ============ EQUIPO ============ -->
<section class="rv">
  <div class="eyebrow">Miranda's Team</div>
  <h2>Cuatro personas. <span class="grad">Un carrito.</span></h2>
  <div class="tgrid two">
    <div class="tile pers"><div class="av">RC</div><h3>Roberto Alejandro Cruz Ortiz</h3><em>Líder técnico · Software</em><p>Programa de visión y control, código del ESP32, simulador y pruebas en la cancha.</p></div>
    <div class="tile pers"><div class="av">AA</div><h3>Alejandra Aguirre Beirana</h3><em>Diseño mecánico</em><p>Chasis en SolidWorks, pinza en V, montaje de motores y servo, y medidas del carrito.</p></div>
    <div class="tile pers"><div class="av">PG</div><h3>Paola Ana Gómez Jaramillo</h3><em>Pruebas y cancha</em><p>Armado de la cancha y las porterías, soporte de la cámara, iluminación y grabación de pruebas.</p></div>
    <div class="tile pers"><div class="av">BM</div><h3>Belem Mixcoatl Palestino</h3><em>Electrónica y documentación</em><p>Soldadura y cableado, alimentación con baterías LiPo, interruptor y bitácora.</p></div>
  </div>
  <div class="gal">
    <figure><img src="../../imVS/carro_vision/carro_equipo.jpg" alt="Los carritos de Miranda's Team con sus banderines" loading="lazy" style="height:24em;object-position:50% 40%"><figcaption><b>Listos para el torneo</b>Los carritos de Miranda's Team con sus banderines.</figcaption></figure>
  </div>
</section>

<!-- ============ DICCIONARIO ============ -->
<section class="white rv">
  <div class="eyebrow">Diccionario rápido</div>
  <h2>Las palabras raras, <span class="grad">en una línea.</span></h2>
  <div class="dict">
    <div><strong>ArUco</strong><span>Marcador cuadrado blanco y negro, parecido a un código QR, que una cámara ubica muy fácil.</span></div>
    <div><strong>Bluetooth</strong><span>Conexión inalámbrica de corto alcance, como la de unos audífonos.</span></div>
    <div><strong>Calibrar</strong><span>Enseñarle al programa cómo se ve algo, por ejemplo el color exacto de la pelota.</span></div>
    <div><strong>Cuadros por segundo</strong><span>Cuántas fotos toma la cámara cada segundo. Aquí son 30.</span></div>
    <div><strong>Driver de motores</strong><span>Circuito que toma las órdenes débiles del microcontrolador y les da la fuerza de las baterías.</span></div>
    <div><strong>Failsafe</strong><span>Seguro que detiene el carrito si deja de recibir órdenes.</span></div>
    <div><strong>kHz (kilohertz)</strong><span>Miles de veces por segundo. 20 kHz son 20,000 veces por segundo.</span></div>
    <div><strong>Latencia</strong><span>El retraso entre que algo pasa y el sistema reacciona. Aquí son unos 0.13 s.</span></div>
    <div><strong>Librería</strong><span>Código ya hecho que se puede usar en un programa sin escribirlo desde cero.</span></div>
    <div><strong>LiPo</strong><span>Batería recargable de polímero de litio, como la de un celular.</span></div>
    <div><strong>mAh</strong><span>Cuánta carga guarda una batería. Más mAh, más tiempo de uso.</span></div>
    <div><strong>Microcontrolador</strong><span>Computadora diminuta en un solo chip, hecha para controlar aparatos.</span></div>
    <div><strong>OpenCV</strong><span>Librería gratuita para que la computadora analice imágenes y video.</span></div>
    <div><strong>Píxel</strong><span>Cada puntito de color que forma una imagen digital.</span></div>
    <div><strong>PLA</strong><span>El plástico que usan la mayoría de las impresoras 3D.</span></div>
    <div><strong>Python</strong><span>Lenguaje de programación muy popular y fácil de leer.</span></div>
    <div><strong>PWM</strong><span>Prender y apagar un motor muy rápido para controlar su velocidad.</span></div>
    <div><strong>Servomotor</strong><span>Motor que se mueve a un ángulo exacto y se queda ahí.</span></div>
    <div><strong>Simulador</strong><span>Programa que imita al carrito real para hacer pruebas sin usarlo.</span></div>
    <div><strong>SolidWorks</strong><span>Programa para diseñar piezas en 3D.</span></div>
    <div><strong>STL</strong><span>Archivo con la forma 3D de una pieza; es el que se manda a la impresora.</span></div>
    <div><strong>Tracción diferencial</strong><span>Girar haciendo que una rueda vaya más rápido que la otra.</span></div>
    <div><strong>Visión por computadora</strong><span>Lograr que una computadora "entienda" lo que ve una cámara.</span></div>
    <div><strong>Voltaje (V)</strong><span>Qué tanto "empuja" la electricidad. Cada batería da 3.7 V.</span></div>
  </div>
</section>

<!-- ============ REFERENCIAS ============ -->
<section class="rv">
  <div class="eyebrow">Referencias</div>
  <h2 style="font-size:1.8em">Fuentes consultadas</h2>
  <div class="refs" style="margin-top:1.2em">
    <p>Bradski, G. (2000). The OpenCV library. <i>Dr. Dobb's Journal of Software Tools, 25</i>(11), 120–125.</p>
    <p>Espressif Systems. (2023). <i>ESP32 series datasheet</i>. <a href="https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf">https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf</a></p>
    <p>Garrido-Jurado, S., Muñoz-Salinas, R., Madrid-Cuevas, F. J., &amp; Marín-Jiménez, M. J. (2014). Automatic generation and detection of highly reliable fiducial markers under occlusion. <i>Pattern Recognition, 47</i>(6), 2280–2292. <a href="https://doi.org/10.1016/j.patcog.2014.01.005">https://doi.org/10.1016/j.patcog.2014.01.005</a></p>
    <p>OpenCV. (s. f.). <i>Detection of ArUco markers</i>. <a href="https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html">https://docs.opencv.org/4.x/d5/dae/tutorial_aruco_detection.html</a></p>
    <p>pySerial. (s. f.). <i>pySerial documentation</i>. <a href="https://pyserial.readthedocs.io/">https://pyserial.readthedocs.io/</a></p>
    <p>Toshiba. (s. f.). <i>TB6612FNG driver IC for dual DC motor</i> [Hoja de datos]. Toshiba Electronic Devices &amp; Storage Corporation.</p>
  </div>
</section>

</div>

<script>
(function () {
  var root = document.querySelector('.p8');
  if (!root || !('IntersectionObserver' in window)) return;
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
  root.classList.add('js');
  function count(n) {
    var raw = n.getAttribute('data-to'), to = parseFloat(raw);
    var dec = (raw.split('.')[1] || '').length, t0 = null;
    function frame(t) {
      if (!t0) t0 = t;
      var p = Math.min((t - t0) / 1400, 1), e = 1 - Math.pow(1 - p, 3);
      n.textContent = (to * e).toFixed(dec);
      if (p < 1) requestAnimationFrame(frame);
    }
    requestAnimationFrame(frame);
  }
  var io = new IntersectionObserver(function (entries) {
    entries.forEach(function (en) {
      if (!en.isIntersecting) return;
      en.target.classList.add('in');
      en.target.querySelectorAll('[data-to]').forEach(count);
      io.unobserve(en.target);
    });
  }, { threshold: 0.12 });
  root.querySelectorAll('.rv').forEach(function (el) { io.observe(el); });
})();
</script>
