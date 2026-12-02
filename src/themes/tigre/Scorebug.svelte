<script lang="ts">
  import gsap from 'gsap';
  import { getContext, onMount } from 'svelte';
  import { formatClock, periodLabel } from '../../shared/clock';
  import type { Config, MatchState } from '../../shared/types';
  import { glint } from './motion';
  import RollNumber from './RollNumber.svelte';
  import './tigre.css';

  let { config, match, visible, offset }: { config: Config; match: MatchState; visible: boolean; offset: number } = $props();

  const OUT = 'expo.out';
  // Vertical : score centré en haut, chrono et période sur une deuxième ligne.
  const tall = getContext<boolean>('tall') ?? false;
  let root: HTMLDivElement;
  let addTag: HTMLDivElement;
  let penTag: HTMLDivElement;
  let timeline: gsap.core.Timeline | null = null;
  let shown = false;
  let last: { home: number; away: number } | null = null;
  let clockText = $state('00:00');
  // Garde la dernière valeur pendant que l'étiquette se referme.
  let addedText = $state(0);

  const home = $derived(config.teams.home);
  const away = $derived(config.teams.away);
  const readClock = () => formatClock(match.clock, config.format, Date.now() + offset);

  onMount(() => {
    const id = setInterval(() => (clockText = readClock()), 200);
    return () => {
      clearInterval(id);
      timeline?.kill();
    };
  });

  $effect(() => {
    clockText = readClock();
  });

  function enter() {
    const q = gsap.utils.selector(root);
    return gsap
      .timeline()
      .set(root, { autoAlpha: 1 })
      .set(q('.seg, .t-per'), { '--q': 0 })
      .fromTo(q('.seg'), { '--p': 0 }, { '--p': 1, duration: 0.6, ease: OUT, stagger: 0.07 }, 0)
      .fromTo(q('.seg > span, .seg > .slash'), { y: 46, opacity: 0 }, { y: 0, opacity: 1, duration: 0.5, ease: OUT, stagger: 0.035 }, 0.16)
      .fromTo(q('.s-home .logo'), { rotation: -40, scale: 0.2 }, { rotation: 0, scale: 1, duration: 0.6, ease: 'back.out(2.2)' }, 0.2)
      .fromTo(q('.t-per'), { '--p': 0 }, { '--p': 1, duration: 0.45, ease: OUT }, 0.55)
      .fromTo(q('.t-per > *'), { x: -14, opacity: 0 }, { x: 0, opacity: 1, duration: 0.3 }, 0.68)
      .add(glint(q('.row .glint'), 0.9), 0.62);
  }

  function exit() {
    const q = gsap.utils.selector(root);
    return gsap
      .timeline()
      .to(q('.t-per'), { '--q': 1, duration: 0.3, ease: 'power3.in' }, 0)
      .to(q('.seg > span, .seg > .slash'), { y: -40, opacity: 0, duration: 0.25, ease: 'power3.in', stagger: 0.02 }, 0)
      .to(q('.seg'), { '--q': 1, duration: 0.45, ease: 'expo.inOut', stagger: 0.05 }, 0.1)
      .set(root, { autoAlpha: 0 });
  }

  $effect(() => {
    const want = visible;
    if (!root || want === shown) return;
    shown = want;
    timeline?.kill();
    timeline = want ? enter() : exit();
  });

  // Temps additionnel : l'étiquette « +3 » s'ouvre et se referme toute seule.
  $effect(() => {
    const minutes = match.clock.addedMinutes;
    const open = visible && minutes !== null && minutes > 0;
    if (open) addedText = minutes;
    if (addTag) gsap.to(addTag, { '--p': open ? 1 : 0, duration: 0.45, ease: open ? OUT : 'power3.in', delay: open ? 0.3 : 0 });
  });

  // Pendant et après la séance, le score des tirs au but s'affiche à côté de la période.
  const pens = $derived(match.shootout?.score ?? null);
  $effect(() => {
    const open = visible && pens !== null;
    if (penTag) gsap.to(penTag, { '--p': open ? 1 : 0, duration: 0.45, ease: open ? OUT : 'power3.in', delay: open ? 0.3 : 0 });
  });

  // But : la case de l'équipe s'illumine et un reflet la traverse, le bloc du score passe à l'orange, le chiffre rebondit.
  $effect(() => {
    const now = { home: match.score.home, away: match.score.away };
    if (last && root && shown) {
      const q = gsap.utils.selector(root);
      for (const team of ['home', 'away'] as const) {
        if (now[team] <= last[team]) continue;
        gsap
          .timeline({ delay: 0.2 })
          .fromTo(q(`.s-${team} .flare`), { opacity: 0.85 }, { opacity: 0, duration: 0.9, ease: 'power2.out' }, 0)
          .add(glint(q(`.s-${team} .glint, .s-score .glint`), 0.7), 0.05)
          .fromTo(q('.s-score'), { backgroundColor: '#EF5407' }, { backgroundColor: '#0A0A0A', duration: 0.9, ease: 'power2.in' }, 0)
          .fromTo(q(`.s-score .n-${team}`), { scale: 1.35 }, { scale: 1, duration: 0.7, ease: 'elastic.out(1.1, 0.45)' }, 0.45)
          .fromTo(root, { x: 0 }, { keyframes: [{ x: 5 }, { x: -4 }, { x: 2 }, { x: 0 }], duration: 0.24, ease: 'none' }, 0.2);
      }
    }
    last = now;
  });
</script>

<div class="tigre bug" bind:this={root} style:--home={home.color} style:--away={away.color}>
  <div class="row">
    <div class="seg para s-home">
      <i class="flare"></i>
      <span class="logo" class:chip={home.logoOnLight}><img src={home.logo} alt="" /></span>
      <span>{home.code}</span>
      <i class="glint"></i>
    </div>
    <div class="seg para hatch s-score">
      <span class="n-home"><RollNumber value={match.score.home} /></span>
      <i class="slash"></i>
      <span class="n-away"><RollNumber value={match.score.away} /></span>
      <i class="glint"></i>
    </div>
    <div class="seg para s-away">
      <i class="flare"></i>
      <span>{away.code}</span>
      <span class="logo" class:chip={away.logoOnLight}><img src={away.logo} alt="" /></span>
      <i class="glint"></i>
    </div>
    {#if !tall}<div class="seg para s-clock"><span>{clockText}</span><i class="glint"></i></div>{/if}
  </div>
  <div class="sub">
    {#if tall}<div class="seg para s-clock"><span>{clockText}</span></div>{/if}
    <div class="tag para t-per"><span>{periodLabel(match.clock, config.format)}</span></div>
    <div class="tag para t-add" bind:this={addTag}><span>+{addedText}</span></div>
    <div class="tag para t-add t-pen" bind:this={penTag}><span>{pens?.home ?? 0} – {pens?.away ?? 0}</span></div>
  </div>
</div>

<style>
  .bug {
    position: absolute;
    left: 80px;
    top: 60px;
    visibility: hidden;
    transform-origin: 0 0;
    filter: drop-shadow(0 12px 20px rgba(0, 0, 0, 0.5));
  }
  .row {
    display: flex;
  }
  .seg {
    height: 64px;
    --s: 16px;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 0 30px 0 32px;
    margin-right: -10px;
    font-size: 31px;
    font-weight: 800;
    --wd: 80;
  }
  .seg {
    position: relative;
  }
  .s-home {
    background: var(--home);
  }
  /* Éclat blanc sur la case de l'équipe qui marque. */
  .flare {
    position: absolute;
    inset: 0;
    background: #fff;
    opacity: 0;
  }
  .n-home,
  .n-away {
    display: block;
  }
  .s-away {
    background: var(--away);
  }
  .logo {
    display: grid;
    place-items: center;
    width: 44px;
    height: 44px;
  }
  .logo img {
    display: block;
    max-width: 100%;
    max-height: 100%;
  }
  /* Logo sombre : posé sur une pastille claire inclinée. */
  .logo.chip {
    width: 50px;
    height: 42px;
    background: var(--w);
    clip-path: polygon(10px 0, 100% 0, calc(100% - 10px) 100%, 0 100%);
  }
  .logo.chip img {
    max-width: 30px;
    max-height: 34px;
  }
  .s-score {
    background-color: var(--k);
    gap: 10px;
    padding: 0 26px 0 28px;
    font-size: 50px;
    font-weight: 900;
    --wd: 100;
  }
  .slash {
    width: 6px;
    height: 30px;
    background: var(--o);
    transform: skewX(-14deg);
  }
  .s-clock {
    background: var(--w);
    color: var(--k);
    margin-left: 8px;
    min-width: 156px;
    justify-content: center;
    font-size: 32px;
    --wd: 92;
    font-variant-numeric: tabular-nums;
  }
  .sub {
    display: flex;
    margin: 6px 0 0 -9px;
  }
  .tag {
    height: 30px;
    --s: 7.5px;
    display: flex;
    align-items: center;
    padding: 0 20px 0 22px;
    margin-right: -3px;
    font-size: 15px;
    font-weight: 800;
    letter-spacing: 0.13em;
    --wd: 88;
  }
  .t-per {
    background: rgba(10, 10, 10, 0.94);
  }
  /* Les deux étiquettes orange ne sont jamais ouvertes ensemble : fermée, une étiquette ne prend pas de place. */
  .t-pen {
    margin-left: -46px;
  }
  .t-add {
    --p: 0;
    background: var(--o);
    color: var(--k);
    font-size: 18px;
    letter-spacing: 0.04em;
  }

  :global(.tall) .bug {
    left: 0;
    right: 0;
    top: calc(var(--safe-top) / 1.5);
    zoom: 1.5;
    display: flex;
    flex-direction: column;
    align-items: center;
    transform-origin: 50% 0;
  }
  :global(.tall) .s-away {
    margin-right: 0;
  }
  :global(.tall) .sub {
    position: relative;
    margin: 5px 0 0 -34px;
  }
  :global(.tall) .s-clock {
    height: 40px;
    --s: 10px;
    min-width: 118px;
    margin: 0 -4px 0 0;
    padding: 0 20px 0 22px;
    font-size: 25px;
  }
  :global(.tall) .tag {
    height: 40px;
    --s: 10px;
    font-size: 16px;
  }
  /* Les étiquettes orange s'ouvrent au bout de la ligne sans la décentrer. */
  :global(.tall) .t-add {
    position: absolute;
    left: 100%;
    top: 0;
    margin-left: -3px;
    font-size: 21px;
    white-space: nowrap;
  }
</style>
