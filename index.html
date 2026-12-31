"""
Una carta que se abre conectando estrellas.

1. Cambia los textos de la sección "PERSONALIZA AQUÍ".
2. Ejecuta:  python carta.py
3. Se crea carta.html, que funciona en cualquier celular o computadora.

No necesitas instalar nada: solo Python 3.
"""

import json
import webbrowser
from datetime import date
from pathlib import Path

# ------------------------------------------------------------------
# PERSONALIZA AQUÍ
# ------------------------------------------------------------------

NOMBRE = ""          # Su nombre o apodo. Vacío: dirá "Para ti".
FIRMA = ""           # Tu nombre o como te diga ella. Vacío: sin nombre.
FECHA_INICIO = ""    # Cuándo empezaron, "AAAA-MM-DD". Vacío: sin contador.

# Una frase por estrella (de 4 a 12). El corazón se ajusta solo.
ESTRELLAS = [
    "Te hice un cielo.",
    "Cada estrella guarda algo que quiero decirte.",
    "Contigo el tiempo se me va sin darme cuenta.",
    "Me gusta tu risa, sobre todo cuando te gana.",
    "Me gusta contarte mi día, hasta las partes aburridas.",
    "Hay días pesados que se arreglan con un mensaje tuyo.",
    "Si me preguntan por un buen plan, el plan eres tú.",
    "Y ahora mira lo que forman todas juntas.",
]

# La carta completa: un texto por párrafo.
CARTA = [
    "Pude haberte escrito esto en una hoja, pero quería dártelo "
    "de la forma en que yo sé hacer las cosas: con código.",
    "Cada estrella que tocaste la puse ahí pensando en ti. Sola, cada una "
    "es solo un punto. Lo bonito aparece cuando se conectan, y eso es justo "
    "lo que siento contigo: las cosas de siempre, juntas, se vuelven algo "
    "que quiero cuidar.",
    "Gracias por tu paciencia, por tu cariño y por ser tú. Quiero seguir "
    "sumando estrellas contigo.",
    "Te quiero mucho.",
]

# ------------------------------------------------------------------
# LA PÁGINA (no hace falta tocar esto para cambiar los textos)
# ------------------------------------------------------------------

PLANTILLA = r"""<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Un cielo para ti</title>
<meta name="claude:search" content="Una carta interactiva en español. Se tocan estrellas en un cielo nocturno, cada una muestra una frase, y al conectarlas forman un corazón que abre la carta completa al amanecer. Carta digital, constelación, tarjeta romántica.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;600&family=Young+Serif&display=swap">
<style>
:root{--noche:#06282f;--mar:#1c6a6e;--alba:#f2a07b;--luz:#ffd9c4;--monte:#041a1f;--claro:#fff3e4;--coral:#ff7d66}
*{box-sizing:border-box;min-width:0}
html,body{height:100%}
body{margin:0;color-scheme:dark;background:var(--noche);color:var(--claro);font:17px/1.6 Figtree,system-ui,sans-serif;overflow-x:clip}
h1,.frase{font-family:"Young Serif",Georgia,serif;font-weight:400;line-height:1.1;margin:0;text-wrap:balance}
button{font:600 16px Figtree,system-ui,sans-serif;min-height:48px;padding:0 26px;border:0;border-radius:24px;background:var(--coral);color:var(--monte);cursor:pointer}
button:focus-visible,.e:focus-visible .toque{outline:3px solid var(--claro);outline-offset:3px}
[hidden]{display:none!important}
.monte{position:relative;background:var(--monte);color:var(--claro);border-radius:50% 50% 0 0/70px 70px 0 0;margin-inline:-12vw;padding:44px calc(12vw + 24px) max(24px,env(safe-area-inset-bottom))}
.pareja{position:absolute;bottom:calc(100% - 9px);left:50%;width:104px;margin-left:-52px;display:block}
</style>
</head>
<body>

<style>
#cielo{position:relative;height:100%;min-height:540px;display:flex;flex-direction:column;overflow:hidden;background:linear-gradient(var(--noche),var(--mar) 58%,var(--alba) 84%)}
#polvo{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
#cielo header{position:relative;text-align:center;padding:max(28px,env(safe-area-inset-top)) 20px 0}
#cielo h1{font-size:clamp(34px,9vw,50px);overflow-wrap:anywhere}
#cielo header p{margin:8px 0 0}
#mapa{position:relative;flex:1;min-height:0;width:100%;max-width:560px;margin:4px auto 66px;display:block;overflow:visible}
#cielo .monte{text-align:center;min-height:176px;display:grid;justify-items:center;align-content:center;gap:16px}
.frase{font-size:clamp(21px,5.6vw,28px);line-height:1.25;max-width:22em}
.frase.sale{animation:sale .6s both}
.e circle{transition:opacity .5s,r .5s}
.e .punto{fill:var(--claro);opacity:.4}
.e .halo{fill:var(--claro);opacity:0}
.e .toque{fill:transparent}
.e.sigue{cursor:pointer;outline:0}
.e.sigue .punto,.e.lista .punto{opacity:1}
.e.sigue .halo{opacity:.3;transform-box:fill-box;transform-origin:center;animation:late 1.6s ease-in-out infinite}
.e.lista .halo{opacity:.16}
.linea{stroke:var(--claro);stroke-width:1.6;stroke-linecap:round;opacity:.8;animation:traza .7s both}
#corazon{fill:var(--coral);stroke:var(--claro);stroke-width:2;opacity:0;transition:opacity 1.6s}
.completo #corazon{opacity:.92}
.fugaz{stroke:var(--claro);stroke-width:2;stroke-linecap:round;stroke-dasharray:70 500;stroke-dashoffset:70;animation:fugaz 1.3s ease-in both}
@keyframes late{50%{transform:scale(1.5);opacity:.12}}
@keyframes traza{from{stroke-dashoffset:var(--l)}to{stroke-dashoffset:0}}
@keyframes fugaz{to{stroke-dashoffset:-430}}
@keyframes sale{from{opacity:0;transform:translateY(10px)}}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}.fugaz{display:none}}
</style>
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <symbol id="dos" viewBox="0 0 104 72">
    <path fill="#041a1f" d="M10 72C10 50 16 38 30 36c13 0 20 9 23 20 3-10 9-17 20-17 14 1 21 13 22 33Z"/>
    <circle cx="35" cy="22" r="12.5" fill="#041a1f"/>
    <path fill="#041a1f" d="M29 32h13l3 10H26Z"/>
    <path fill="#041a1f" d="M59 13c-10 3-13 12-11 21 1 8-1 14-4 20 9 4 26 4 33-1-4-7-3-13-3-20 0-13-6-21-15-20Z"/>
  </symbol>
</svg>
<main id="cielo">
  <svg id="polvo" aria-hidden="true"></svg>
  <header>
    <h1 class="para">Para ti</h1>
    <p id="ayuda">Toca la estrella que late</p>
  </header>
  <svg id="mapa" viewBox="0 0 340 310" role="group" aria-label="Constelación">
    <path id="corazon"/><g id="lineas"></g><g id="puntos"></g>
  </svg>
  <div class="monte">
    <svg class="pareja" viewBox="0 0 104 72" aria-hidden="true"><use href="#dos"/></svg>
    <p class="frase" id="frase" aria-live="polite">Este cielo es tuyo</p>
    <button id="abrir" hidden>Leer la carta</button>
  </div>
</main>

<style>
#carta{min-height:100%;display:flex;flex-direction:column;overflow:hidden;color:var(--noche);background:linear-gradient(var(--alba),var(--luz) 320px)}
#carta article{flex:1;width:100%;max-width:620px;margin:0 auto;padding:max(48px,env(safe-area-inset-top)) 24px 112px;font-size:19px}
#carta h1{font-size:clamp(38px,10vw,52px);margin-bottom:28px;outline:0;overflow-wrap:anywhere}
#carta article p{margin:0 0 1.1em;animation:sale .9s both;animation-delay:calc(var(--i)*.5s)}
#carta .firma{font:400 28px/1.2 "Young Serif",Georgia,serif}
#carta .monte{display:grid;justify-items:center;gap:14px;text-align:center}
#carta .monte p{margin:0}
#dias{font:400 24px/1.25 "Young Serif",Georgia,serif}
</style>
<section id="carta" hidden>
  <article>
    <h1 class="para" tabindex="-1">Para ti</h1>
    <div id="texto"></div>
  </article>
  <div class="monte">
    <svg class="pareja" viewBox="0 0 104 72" aria-hidden="true"><use href="#dos"/></svg>
    <p id="dias" hidden></p>
    <button id="otra">Volver a ver el cielo</button>
  </div>
</section>

<script>
{
  const D = __DATOS__;
  const $ = id => document.getElementById(id);
  const N = D.estrellas.length;
  const nuevo = (tipo, atr, padre) => {
    const n = document.createElementNS('http://www.w3.org/2000/svg', tipo);
    for (const k in atr) n.setAttribute(k, atr[k]);
    padre.append(n);
    return n;
  };

  if (D.nombre) document.querySelectorAll('.para').forEach(h => h.textContent = 'Para ' + D.nombre);

  // Curva paramétrica del corazón, recorrida a distancias iguales.
  const curva = [];
  for (let i = 0; i <= 400; i++) {
    const t = i / 400 * 2 * Math.PI;
    curva.push([
      170 + 8.6 * 16 * Math.sin(t) ** 3,
      140 - 8.6 * (13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t))
    ]);
  }
  const largo = [0];
  for (let i = 1; i < curva.length; i++)
    largo.push(largo[i - 1] + Math.hypot(curva[i][0] - curva[i - 1][0], curva[i][1] - curva[i - 1][1]));
  const P = D.estrellas.map((_, k) => curva[largo.findIndex(l => l >= largo[400] * k / N)]);
  $('corazon').setAttribute('d', 'M' + curva.map(p => p.map(v => v.toFixed(1)).join(' ')).join('L') + 'Z');

  // Estrellas de fondo.
  for (let i = 0; i < 90; i++)
    nuevo('circle', {cx: Math.random() * 100 + '%', cy: Math.random() ** 1.4 * 62 + '%',
      r: (Math.random() * 1.1 + .4).toFixed(1), fill: '#fff3e4', opacity: (Math.random() * .5 + .2).toFixed(2)}, $('polvo'));

  let paso = 0, grupos = [];

  const linea = (a, b) => {
    const l = Math.hypot(a[0] - b[0], a[1] - b[1]);
    const n = nuevo('line', {x1: a[0], y1: a[1], x2: b[0], y2: b[1], class: 'linea', 'stroke-dasharray': l}, $('lineas'));
    n.style.setProperty('--l', l);
  };

  const decir = texto => {
    const f = $('frase');
    f.classList.remove('sale');
    void f.getBoundingClientRect();
    f.textContent = texto;
    f.classList.add('sale');
  };

  const marcar = conFoco => grupos.forEach((g, i) => {
    g.setAttribute('class', 'e' + (i < paso ? ' lista' : i === paso ? ' sigue' : ''));
    if (i === paso) {
      g.setAttribute('tabindex', '0');
      g.setAttribute('role', 'button');
      if (conFoco) g.focus({preventScroll: true});
    } else {
      g.removeAttribute('tabindex');
      g.removeAttribute('role');
    }
  });

  const fugaces = () => {
    for (let i = 0; i < 6; i++) setTimeout(() => {
      const x = Math.random() * innerWidth * .8, y = Math.random() * innerHeight * .3;
      const n = nuevo('line', {x1: x, y1: y, x2: x + 340, y2: y + 170, class: 'fugaz'}, $('polvo'));
      setTimeout(() => n.remove(), 1500);
    }, i * 350);
  };

  const tocar = (i, teclado) => {
    if (i !== paso) return;
    if (i) linea(P[i - 1], P[i]);
    decir(D.estrellas[i]);
    paso++;
    marcar(teclado);
    $('ayuda').textContent = paso < N ? paso + ' de ' + N + ' estrellas' : 'Completaste la constelación';
    if (paso === N) {
      linea(P[N - 1], P[0]);
      $('mapa').classList.add('completo');
      $('abrir').hidden = false;
      if (teclado) $('abrir').focus();
      fugaces();
    }
  };

  const empezar = () => {
    paso = 0;
    $('lineas').replaceChildren();
    $('puntos').replaceChildren();
    $('mapa').classList.remove('completo');
    $('abrir').hidden = true;
    $('ayuda').textContent = 'Toca la estrella que late';
    decir('Este cielo es tuyo');
    grupos = P.map(([x, y], i) => {
      const g = nuevo('g', {'aria-label': 'Estrella ' + (i + 1)}, $('puntos'));
      nuevo('circle', {cx: x, cy: y, r: 13, class: 'halo'}, g);
      nuevo('circle', {cx: x, cy: y, r: 5, class: 'punto'}, g);
      nuevo('circle', {cx: x, cy: y, r: 30, class: 'toque'}, g);
      g.addEventListener('click', () => tocar(i, false));
      g.addEventListener('keydown', e => {
        if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); tocar(i, true); }
      });
      return g;
    });
    marcar(false);
  };

  // La estrella activa va encima, para que ninguna vecina le robe el toque.
  const encima = document.createElement('style');
  encima.textContent = '.e:not(.sigue){pointer-events:none}';
  document.head.append(encima);

  $('abrir').addEventListener('click', () => {
    const parrafos = D.carta.map((t, i) => {
      const p = document.createElement('p');
      p.textContent = t;
      p.style.setProperty('--i', i);
      return p;
    });
    if (D.firma) {
      const p = document.createElement('p');
      p.className = 'firma';
      p.textContent = D.firma;
      p.style.setProperty('--i', parrafos.length);
      parrafos.push(p);
    }
    $('texto').replaceChildren(...parrafos);
    if (D.inicio) {
      const [a, m, d] = D.inicio.split('-').map(Number), h = new Date();
      const dias = Math.round((Date.UTC(h.getFullYear(), h.getMonth(), h.getDate()) - Date.UTC(a, m - 1, d)) / 864e5);
      if (dias > 0) {
        $('dias').textContent = dias.toLocaleString('es-MX') + (dias === 1 ? ' día juntos' : ' días juntos');
        $('dias').hidden = false;
      }
    }
    $('cielo').hidden = true;
    $('carta').hidden = false;
    scrollTo(0, 0);
    $('carta').querySelector('h1').focus({preventScroll: true});
  });

  $('otra').addEventListener('click', () => {
    $('carta').hidden = true;
    $('cielo').hidden = false;
    scrollTo(0, 0);
    empezar();
  });

  empezar();
}
</script>
</body>
</html>
"""


def generar(destino="carta.html"):
    if not 4 <= len(ESTRELLAS) <= 12:
        raise SystemExit("ESTRELLAS debe tener entre 4 y 12 frases.")
    if FECHA_INICIO:
        try:
            date.fromisoformat(FECHA_INICIO)
        except ValueError:
            raise SystemExit('FECHA_INICIO debe ir así: "2024-02-14"')

    datos = {
        "nombre": NOMBRE.strip(),
        "firma": FIRMA.strip(),
        "inicio": FECHA_INICIO,
        "estrellas": ESTRELLAS,
        "carta": CARTA,
    }
    # "<" se escapa para que ningún texto pueda romper la página.
    texto = json.dumps(datos, ensure_ascii=False).replace("<", "\\u003c")
    archivo = Path(destino).resolve()
    archivo.write_text(PLANTILLA.replace("__DATOS__", texto), encoding="utf-8")
    return archivo


if __name__ == "__main__":
    archivo = generar()
    print("Listo:", archivo)
    webbrowser.open(archivo.as_uri())
