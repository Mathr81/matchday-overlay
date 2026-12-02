<script lang="ts">
  import gsap from 'gsap';
  import { getContext, onMount, untrack } from 'svelte';
  import type { TeamConfig } from '../../shared/types';
  import { inkOn, OUT } from './motion';
  import './tigre.css';

  // Plein écran « coup de griffe » : trois griffes déchirent l'image, la couleur de l'équipe s'ouvre dans la déchirure
  // et couvre tout l'écran (on peut couper vers un ralenti dessous sans que ça se voie), le mot claque en s'étirant,
  // le blason tombe avec ses éclats, puis tout se resserre en une bande inclinée qui laisse revoir l'image.
  let {
    word,
    team,
    marquee,
    fontSize = 360,
    width = 150,
    hold = 2.5,
    full = 1.15,
    tallFontSize = 270,
    onexit,
    ondone,
  }: {
    word: string;
    team: TeamConfig;
    marquee: string;
    fontSize?: number;
    /** Largeur de police à l'arrivée (50 à 150), réduite si le mot ne tient pas. */
    width?: number;
    /** Temps avant la sortie, en secondes. */
    hold?: number;
    /** Moment où la couleur plein écran se resserre en bande. */
    full?: number;
    tallFontSize?: number;
    /** Appelé quand le plein écran commence à sortir. */
    onexit?: () => void;
    ondone?: () => void;
  } = $props();

  const tall = getContext<boolean>('tall') ?? false;
  const W = tall ? 1080 : 1920;
  const H = tall ? 1920 : 1080;
  // Repère de la bande : tout le décor y est dessiné, puis tourné d'un bloc.
  const R = tall ? { left: -310, top: 760, w: 1700, h: 440, a: -12 } : { left: -240, top: 300, w: 2400, h: 440, a: -8 };
  const BAND = { top: 34, bottom: 374 };
  const K = 2000; // marge du calque de couleur autour du repère
  const SLANT = Math.tan((22 * Math.PI) / 180);

  // Coins de l'écran dans le repère tourné : la couleur doit les couvrir tous.
  const box = (() => {
    const cx = R.left + R.w / 2;
    const cy = R.top + R.h / 2;
    const r = (-R.a * Math.PI) / 180;
    const pts = [[0, 0], [W, 0], [W, H], [0, H]].map(([x, y]) => [
      (x - cx) * Math.cos(r) - (y - cy) * Math.sin(r) + R.w / 2,
      (x - cx) * Math.sin(r) + (y - cy) * Math.cos(r) + R.h / 2,
    ]);
    const xs = pts.map((p) => p[0]);
    const ys = pts.map((p) => p[1]);
    return { x0: Math.min(...xs) - 60, x1: Math.max(...xs) + 60, y0: Math.min(...ys) - 60, y1: Math.max(...ys) + 60 };
  })();
  const o = (box.y1 - box.y0) * SLANT;
  const mid = (box.x0 + box.x1) / 2;

  type Quad = { ax: number; ay: number; bx: number; by: number; cx: number; cy: number; dx: number; dy: number };
  const quad = (ax: number, ay: number, bx: number, by: number, cx: number, cy: number, dx: number, dy: number): Quad => ({ ax, ay, bx, by, cx, cy, dx, dy });
  /** Fente le long de la griffe du milieu : la déchirure avant qu'elle s'ouvre. */
  const slit = quad(mid + o / 2, box.y0, mid + o / 2, box.y0, mid - o / 2, box.y1, mid - o / 2, box.y1);
  const cover = quad(box.x0, box.y0, box.x1 + o, box.y0, box.x1, box.y1, box.x0 - o, box.y1);
  const band = (t: number, b: number) => quad(box.x0, t, box.x1, t, box.x1, b, box.x0, b);
  const gone = (t: number, b: number) => quad(box.x1 + 40, t, box.x1 + 40, t, box.x1, b, box.x1, b);
  const paint = (el: HTMLElement, q: Quad) =>
    (el.style.clipPath = `polygon(${q.ax + K}px ${q.ay + K}px, ${q.bx + K}px ${q.by + K}px, ${q.cx + K}px ${q.cy + K}px, ${q.dx + K}px ${q.dy + K}px)`);

  // Griffes : lames effilées parallèles à la déchirure.
  const blade = (dx: number, w: number) => {
    const len = Math.hypot(o, box.y1 - box.y0);
    const angle = (Math.atan2(box.y1 - box.y0, -o) * 180) / Math.PI;
    return { x: mid + dx + o / 2 + K, y: box.y0 + K, angle, d: `M0 0Q${len * 0.55} ${-w} ${len} 0Q${len * 0.5} ${w * -0.18} 0 0Z` };
  };
  const claws = [blade(-170, 44), blade(0, 64), blade(170, 44)];

  // Rangées de mots en contour qui défilent derrière, sur toute la hauteur couverte.
  const rowH = tall ? 210 : 230;
  const rows = Array.from({ length: Math.ceil((box.y1 - box.y0) / rowH) + 1 }, (_, i) => box.y0 + i * rowH - 40);
  const shards = Array.from({ length: 14 }, (_, i) => {
    const a = (i / 14) * Math.PI * 2 + (i % 3) * 0.21;
    const d = 230 + ((i * 53) % 4) * 55;
    return { x: Math.cos(a) * d, y: Math.sin(a) * d, r: (a * 180) / Math.PI + 90, h: 26 + ((i * 7) % 4) * 14, light: i % 3 !== 0 };
  });

  const ink = $derived(inkOn(team.color));
  const size = untrack(() => (tall ? tallFontSize : fontSize));
  let root: HTMLDivElement;
  let field: HTMLDivElement;
  let under: HTMLDivElement;
  let wordEl: HTMLDivElement;
  let crestEl: HTMLDivElement;

  onMount(() => {
    const q = gsap.utils.selector(root);
    // Mise en place mesurée : le mot à sa largeur finale, réduite s'il ne tient pas, puis mot et blason centrés ensemble.
    const room = tall ? 900 : 1560;
    const crestW = tall ? 0 : 330;
    const gap = tall ? 0 : 70;
    let wd = width;
    wordEl.style.setProperty('--wd', String(wd));
    while (wd > 60 && wordEl.offsetWidth + gap + crestW > room) wordEl.style.setProperty('--wd', String((wd -= 10)));
    if (wordEl.offsetWidth + gap + crestW > room) wordEl.style.fontSize = `${(size * (room - gap - crestW)) / wordEl.offsetWidth}px`;
    const total = wordEl.offsetWidth + gap + crestW;
    const left = mid - total / 2;
    gsap.set(q('.word'), { left, '--wd': wd });
    if (tall) gsap.set(crestEl, { left: mid + 130, top: -250 });
    else gsap.set(crestEl, { left: left + wordEl.offsetWidth + gap - 15, top: BAND.top + (BAND.bottom - BAND.top) / 2 - 180 });

    const f = { ...slit };
    const u = { ...slit };
    paint(field, f);
    paint(under, u);
    const morph = (el: HTMLElement, state: Quad, to: Quad, vars: gsap.TweenVars) => gsap.to(state, { ...to, ...vars, onUpdate: () => paint(el, state) });

    const tl = gsap
      .timeline({ onComplete: () => ondone?.() })
      .set(root, { autoAlpha: 1 })
      .fromTo(q('.shade'), { opacity: 0 }, { opacity: 1, duration: 0.35 }, 0)
      // Coup de griffe.
      .fromTo(q('.in .blade'), { scaleX: 0, transformOrigin: '0% 50%' }, { scaleX: 1, duration: 0.2, ease: 'power4.out', stagger: 0.045 }, 0)
      .to(q('.in .blade'), { scaleX: 0, transformOrigin: '100% 50%', duration: 0.3, ease: 'power2.in', stagger: 0.045 }, 0.22)
      // La déchirure s'ouvre : le noir d'abord, la couleur juste derrière.
      .add(morph(under, u, cover, { duration: 0.5, ease: 'expo.out' }), 0.03)
      .add(morph(field, f, cover, { duration: 0.5, ease: 'expo.out' }), 0.07)
      .fromTo(q('.flash'), { opacity: 0.22 }, { opacity: 0, duration: 0.3, ease: 'power2.out', immediateRender: false }, 0.16)
      .fromTo(q('.row'), { opacity: 0, x: (i) => (i % 2 ? 260 : -260) }, { opacity: 1, x: 0, duration: 0.8, ease: OUT, stagger: 0.025 }, 0.16)
      .to(q('.row'), { xPercent: (i) => (i % 2 ? 9 : -9), duration: hold + 1.2, ease: 'none' }, 0.16)
      // Le mot claque en s'étirant, ses échos partent en onde.
      .fromTo(q('.word'), { scale: 1.9, '--wd': 50, opacity: 0, skewX: -14 }, { scale: 1, '--wd': wd, opacity: 1, skewX: 0, duration: 0.6, ease: OUT }, 0.26)
      .to(q('.ghost'), { scale: (i) => 1.2 + i * 0.22, opacity: 0, duration: 0.7, ease: 'power2.out', stagger: 0.06 }, 0.66)
      .to(q('.cam'), { keyframes: [{ x: -16, y: 9 }, { x: 12, y: -7 }, { x: -7, y: 4 }, { x: 3, y: -2 }, { x: 0, y: 0 }], duration: 0.36, ease: 'none' }, 0.34)
      // Le blason tombe, onde et éclats.
      .fromTo(q('.crest .logo'), { scale: 3.2, rotation: -30, opacity: 0 }, { scale: 1, rotation: 0, opacity: 1, duration: 0.5, ease: 'back.out(1.7)' }, 0.42)
      .fromTo(q('.ring'), { scale: 0.6, opacity: 1 }, { scale: 2.5, opacity: 0, duration: 0.8, ease: 'power2.out', immediateRender: false }, 0.56)
      .fromTo(q('.shard'), { x: 0, y: 0, scale: 0 }, { x: (i) => shards[i].x, y: (i) => shards[i].y, scale: 1, duration: 0.7, ease: OUT }, 0.56)
      .to(q('.shard'), { scale: 0, duration: 0.4, ease: 'power2.in' }, 1.0)
      .to(q('.word.main'), { x: 46, duration: hold - 0.8, ease: 'none' }, 0.86)
      .to(q('.crest .logo'), { y: -8, duration: hold - 1, ease: 'sine.inOut' }, 0.95)
      // La couleur se resserre en bande : l'image revient autour.
      .add(morph(field, f, band(BAND.top, BAND.bottom), { duration: 0.65, ease: 'expo.inOut' }), full)
      .add(morph(under, u, band(-12, 440), { duration: 0.65, ease: 'expo.inOut' }), full + 0.06)
      .to(q('.row'), { opacity: 0.55, duration: 0.5 }, full + 0.05)
      .fromTo(q('.stripe'), { scaleX: 0 }, { scaleX: 1, duration: 0.55, ease: OUT }, full + 0.35)
      .fromTo(q('.marq'), { opacity: 0 }, { opacity: 1, duration: 0.4 }, full + 0.4)
      .fromTo(q('.marq'), { x: 0 }, { x: -620, duration: hold, ease: 'none' }, full + 0.15)
      // Sortie : nouveau coup de griffe, la bande file vers la droite.
      .fromTo(q('.out .blade'), { scaleX: 0, transformOrigin: '0% 50%' }, { scaleX: 1, duration: 0.18, ease: 'power4.out', stagger: 0.04 }, hold)
      .to(q('.out .blade'), { scaleX: 0, transformOrigin: '100% 50%', duration: 0.28, ease: 'power2.in', stagger: 0.04 }, hold + 0.2)
      .to(q('.word.main'), { x: 1300, '--wd': 150, opacity: 0, skewX: -18, duration: 0.42, ease: 'power3.in' }, hold + 0.04)
      .to(q('.crest .logo'), { scale: 0, rotation: 30, duration: 0.35, ease: 'back.in(1.7)' }, hold)
      .to(q('.stripe'), { scaleX: 0, transformOrigin: '100% 50%', duration: 0.35, ease: 'expo.in' }, hold + 0.06)
      .add(morph(field, f, gone(BAND.top, BAND.bottom), { duration: 0.5, ease: 'expo.in' }), hold + 0.1)
      .add(morph(under, u, gone(-12, 440), { duration: 0.5, ease: 'expo.in' }), hold + 0.17)
      .call(() => onexit?.(), [], hold + 0.2)
      .to(q('.shade'), { opacity: 0, duration: 0.45 }, hold + 0.3)
      .set(root, { autoAlpha: 0 }, hold + 0.8);
    return () => tl.kill();
  });
</script>

<div class="tigre tk" bind:this={root} style:--band={team.color} style:--ink={ink} style:--fs="{size}px">
  <div class="shade"></div>
  <div class="cam">
    <div class="rot" style:left="{R.left}px" style:top="{R.top}px" style:width="{R.w}px" style:height="{R.h}px" style:transform="rotate({R.a}deg)">
      <!-- Le liseré et le défilant vivent dans le calque noir : ils sont découpés avec lui et partent avec lui. -->
      <div class="layer under" bind:this={under}>
        <div class="stripe" style:left="{K - 400}px" style:top="{7 + K}px" style:width="{R.w + 800}px"></div>
        <div class="strip" style:left="{K}px" style:top="{386 + K}px" style:width="{R.w}px">
          <div class="marq">
            {#each Array(8) as _, i (i)}<span>{marquee}</span><em>///</em>{/each}
          </div>
        </div>
      </div>
      <div class="layer field" bind:this={field}>
        {#each rows as y, i (i)}
          <div class="row" style:top="{y + K}px" style:left="{box.x0 - 400 + K}px">{#each Array(9) as _, j (j)}<span>{word}</span>{/each}</div>
        {/each}
      </div>
      <div class="word ghost" aria-hidden="true">{word}</div>
      <div class="word ghost" aria-hidden="true">{word}</div>
      <div class="word main" bind:this={wordEl}>{word}</div>
      <div class="crest" bind:this={crestEl}>
        <div class="ring"></div>
        {#each shards as s, i (i)}<i class="shard" class:light={s.light} style:height="{s.h}px" style:rotate="{s.r}deg"></i>{/each}
        <div class="logo" class:chip={team.logoOnLight}><img src={team.logo} alt="" /></div>
      </div>
      <svg class="claws" width={R.w + 2 * K} height={R.h + 2 * K}>
        {#each ['in', 'out'] as set (set)}
          <g class={set}>
            {#each claws as c, i (i)}<g transform="translate({c.x} {c.y}) rotate({c.angle})"><path class="blade" d={c.d} /></g>{/each}
          </g>
        {/each}
      </svg>
    </div>
    <div class="flash"></div>
  </div>
</div>

<style>
  .tk {
    position: absolute;
    inset: 0;
    visibility: hidden;
    pointer-events: none;
  }
  .shade {
    position: absolute;
    inset: 0;
    background: radial-gradient(90% 80% at 50% 50%, rgba(0, 0, 0, 0.3), rgba(0, 0, 0, 0.7));
  }
  .cam {
    position: absolute;
    inset: 0;
  }
  .rot {
    position: absolute;
  }
  .layer {
    position: absolute;
    left: -2000px;
    top: -2000px;
    right: -2000px;
    bottom: -2000px;
    overflow: hidden;
  }
  .under {
    background: var(--k);
  }
  .field {
    background-color: var(--band);
    background-image:
      radial-gradient(60% 50% at 50% 50%, rgba(255, 255, 255, 0.14), transparent 70%),
      repeating-linear-gradient(104deg, rgba(0, 0, 0, 0.07) 0 3px, transparent 3px 18px);
    background-position: center;
  }
  .row {
    position: absolute;
    white-space: nowrap;
    font-size: 230px;
    line-height: 1;
    --wd: 120;
    color: transparent;
    -webkit-text-stroke: 2px var(--ink);
    opacity: 0;
    /* Calque à part : quand la découpe de la couleur bouge, le texte n'est pas redessiné. */
    will-change: transform;
  }
  .row span {
    margin-right: 0.35em;
    opacity: 0.3;
  }
  .stripe {
    position: absolute;
    height: 16px;
    background: var(--w);
    transform-origin: 0 50%;
    transform: scaleX(0);
  }
  .strip {
    position: absolute;
    height: 54px;
    overflow: hidden;
  }
  .marq {
    position: absolute;
    left: 0;
    top: 0;
    white-space: nowrap;
    font-size: 26px;
    line-height: 54px;
    font-weight: 800;
    letter-spacing: 0.16em;
    --wd: 88;
    opacity: 0;
  }
  .marq em {
    color: var(--o);
    font-style: inherit;
    margin: 0 22px;
  }
  .word {
    position: absolute;
    top: 34px;
    height: 340px;
    display: flex;
    align-items: center;
    white-space: nowrap;
    padding: 0.04em 0.06em 0;
    font-size: var(--fs);
    letter-spacing: -0.01em;
    color: var(--ink);
    opacity: 0;
    transform-origin: 50% 55%;
  }
  .ghost {
    color: transparent;
    -webkit-text-stroke: 3px var(--ink);
  }
  .crest {
    position: absolute;
    width: 360px;
    height: 360px;
  }
  .logo {
    position: relative;
    width: 100%;
    height: 100%;
    display: grid;
    place-items: center;
    opacity: 0;
    filter: drop-shadow(0 18px 28px rgba(0, 0, 0, 0.35));
  }
  .logo img {
    display: block;
    max-width: 100%;
    max-height: 100%;
  }
  .logo.chip {
    background: var(--w);
    border-radius: 50%;
    width: 280px;
    height: 280px;
    margin: 40px;
  }
  .logo.chip img {
    max-width: 62%;
    max-height: 62%;
  }
  .ring {
    position: absolute;
    inset: 40px;
    border: 10px solid var(--w);
    border-radius: 50%;
    opacity: 0;
  }
  .shard {
    position: absolute;
    left: 50%;
    top: 50%;
    width: 12px;
    margin: -20px 0 0 -6px;
    background: var(--k);
    transform: scale(0);
  }
  .shard.light {
    background: var(--w);
  }
  .claws {
    position: absolute;
    left: -2000px;
    top: -2000px;
    overflow: visible;
  }
  .blade {
    fill: #fff;
    transform: scaleX(0);
  }
  .flash {
    position: absolute;
    inset: 0;
    background: #fff;
    opacity: 0;
  }

  /* Vertical : le blason se pose à cheval sur le haut de la bande. */
  :global(.tall) .row {
    font-size: 200px;
  }
  :global(.tall) .crest {
    width: 300px;
    height: 300px;
  }
  :global(.tall) .logo.chip {
    width: 230px;
    height: 230px;
    margin: 35px;
  }
  :global(.tall) .ring {
    inset: 35px;
  }
</style>
