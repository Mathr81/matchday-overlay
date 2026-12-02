<script lang="ts">
  import gsap from 'gsap';
  import { getContext, onMount } from 'svelte';
  import type { Config } from '../../shared/types';
  import Backdrop from './Backdrop.svelte';
  import { fit, glint, inkOn, leave, letters, OUT } from './motion';
  import './tigre.css';

  // Affiche du match : les deux équipes foncent l'une vers l'autre et se percutent au centre ; à l'impact l'écran
  // tremble, trois griffes traversent la jointure et le « vs » claque. Compte à rebours en dessous.
  let { config, kickoffAt, offset, leaving, ongone }: { config: Config; kickoffAt?: number; offset: number; leaving: boolean; ongone: () => void } = $props();

  const home = $derived(config.teams.home);
  const away = $derived(config.teams.away);
  const tall = getContext<boolean>('tall') ?? false;
  const size = (name: string) => Math.min(tall ? 104 : 120, Math.round(540 / (name.length * 0.74)));
  let root: HTMLDivElement;
  let tl: gsap.core.Timeline | undefined;
  let remaining = $state<number | null>(null);

  const countdown = $derived.by(() => {
    if (remaining === null) return '';
    if (remaining <= 0) return "C'est parti";
    const s = Math.ceil(remaining / 1000);
    return `${String(Math.floor(s / 60)).padStart(2, '0')}:${String(s % 60).padStart(2, '0')}`;
  });

  onMount(() => {
    const tick = () => (remaining = kickoffAt === undefined ? null : kickoffAt - (Date.now() + offset));
    tick();
    const id = setInterval(tick, 200);
    const q = gsap.utils.selector(root);
    tl = gsap
      .timeline()
      .set(root, { autoAlpha: 1 })
      .fromTo(q('.shade'), { opacity: 0 }, { opacity: 1, duration: 0.4 }, 0)
      // Les deux moitiés accélèrent l'une vers l'autre, se percutent à 0,58 s, reculent un peu et se posent.
      .fromTo(q('.home'), { x: tall ? -1300 : -1400 }, { x: 0, duration: 0.48, ease: 'power3.in' }, 0.1)
      .fromTo(q('.away'), { x: tall ? 1300 : 1400 }, { x: 0, duration: 0.48, ease: 'power3.in' }, 0.1)
      .to(q('.home'), { keyframes: [{ x: -30, duration: 0.07, ease: 'power2.out' }, { x: 0, duration: 0.7, ease: 'elastic.out(1, 0.45)' }] }, 0.58)
      .to(q('.away'), { keyframes: [{ x: 30, duration: 0.07, ease: 'power2.out' }, { x: 0, duration: 0.7, ease: 'elastic.out(1, 0.45)' }] }, 0.58)
      .to(root, { keyframes: [{ x: -14, y: 8 }, { x: 10, y: -6 }, { x: -5, y: 3 }, { x: 0, y: 0 }], duration: 0.3, ease: 'none' }, 0.58)
      .fromTo(q('.impact'), { opacity: 1, scaleX: 1.8 }, { opacity: 0, scaleX: 0.2, duration: 0.3, ease: 'power3.out', immediateRender: false }, 0.58)
      .fromTo(q('.vs'), { '--p': 0 }, { '--p': 1, duration: 0.35, ease: OUT }, 0.62)
      .fromTo(q('.vs span'), { scale: 3, opacity: 0 }, { scale: 1, opacity: 1, duration: 0.45, ease: 'back.out(2)' }, 0.68)
      .add(glint(q('.half .glint')), 1.1)
      .fromTo(q('.half .crest'), { scale: 0.2, rotation: -30, opacity: 0 }, { scale: 1, rotation: 0, opacity: 1, duration: 0.6, ease: 'back.out(1.8)', stagger: 0.1 }, 0.45)
      .fromTo(q('.name .ch > span'), { yPercent: 115 }, { yPercent: 0, duration: 0.6, ease: OUT, stagger: 0.02 }, 0.55)
      .fromTo(q('.name'), { '--wd': 50 }, { '--wd': 100, duration: 1.1, ease: OUT }, 0.55)
      .fromTo(q('.title, .subtitle'), { '--p': 0 }, { '--p': 1, duration: 0.5, ease: OUT, stagger: 0.1 }, 0.3)
      .fromTo(q('.title > *, .subtitle > *'), { x: -24, opacity: 0 }, { x: 0, opacity: 1, duration: 0.35, stagger: 0.1 }, 0.45)
      .fromTo(q('.count-label, .count'), { '--p': 0 }, { '--p': 1, duration: 0.5, ease: OUT, stagger: 0.1 }, 0.9)
      .fromTo(q('.count > *, .count-label > *'), { y: 30, opacity: 0 }, { y: 0, opacity: 1, duration: 0.4, ease: OUT, stagger: 0.08 }, 1)
      .add(glint(q('.count .glint')), 1.35);
    return () => {
      clearInterval(id);
      tl?.kill();
    };
  });

  $effect(() => {
    if (!leaving) return;
    tl?.kill();
    tl = leave(root, ongone);
  });
</script>

<div class="tigre panel" bind:this={root} style:--tfs="{tall ? fit(config.texts.title, 44, 1450) : 44}px">
  <div class="shade"></div>
  <Backdrop {config} strike={0.56} />
  <div class="title para"><span>{config.texts.title}</span></div>
  <div class="subtitle para"><span>{config.texts.subtitle}</span></div>

  <div class="half home para" style:background-color={home.color} style:color={inkOn(home.color)}>
    <div class="crest" class:chip={home.logoOnLight}><img src={home.logo} alt="" /></div>
    <div class="name" style:font-size="{size(home.name)}px">{#each letters(home.name) as c, i (i)}<span class="ch"><span>{c}</span></span>{/each}</div>
    <i class="glint"></i>
  </div>
  <div class="vs para"><span>vs</span></div>
  <div class="half away para" style:background-color={away.color} style:color={inkOn(away.color)}>
    <div class="name" style:font-size="{size(away.name)}px">{#each letters(away.name) as c, i (i)}<span class="ch"><span>{c}</span></span>{/each}</div>
    <div class="crest" class:chip={away.logoOnLight}><img src={away.logo} alt="" /></div>
    <i class="glint"></i>
  </div>
  <i class="impact"></i>

  {#if countdown}
    <div class="count-label para"><span>{remaining !== null && remaining > 0 ? "Coup d'envoi dans" : "Coup d'envoi"}</span></div>
    <div class="count para"><span>{countdown}</span><i class="glint"></i></div>
  {/if}
</div>

<style>
  .title {
    position: absolute;
    left: 190px;
    top: 150px;
    height: 76px;
    --s: 19px;
    padding: 0 46px 0 48px;
    display: flex;
    align-items: center;
    background: var(--o);
    color: var(--k);
    font-size: var(--tfs);
    --wd: 100;
    white-space: nowrap;
  }
  .subtitle {
    position: absolute;
    left: 172px;
    top: 232px;
    height: 44px;
    --s: 11px;
    padding: 0 32px 0 30px;
    display: flex;
    align-items: center;
    background: var(--w);
    color: var(--k);
    font-size: 20px;
    font-weight: 800;
    letter-spacing: 0.12em;
    --wd: 88;
  }
  /* Les deux moitiés ont la même inclinaison et laissent entre elles la place du « vs ». */
  .half {
    position: absolute;
    top: 330px;
    box-sizing: border-box;
    width: 1020px;
    height: 400px;
    --s: 100px;
    display: flex;
    align-items: center;
    gap: 30px;
    background-image: repeating-linear-gradient(104deg, rgba(0, 0, 0, 0.075) 0 3px, transparent 3px 18px);
  }
  .home {
    left: -60px;
    padding: 0 130px 0 110px;
    justify-content: flex-end;
  }
  .away {
    left: 960px;
    padding: 0 110px 0 130px;
  }
  .half .crest {
    width: 200px;
    height: 200px;
  }
  .name {
    white-space: nowrap;
  }
  .half .glint {
    width: 220px;
  }
  /* Éclair blanc sur la jointure au moment du choc. */
  .impact {
    position: absolute;
    left: 900px;
    top: 300px;
    width: 120px;
    height: 460px;
    background: #fff;
    transform: skewX(-14deg);
    opacity: 0;
    pointer-events: none;
  }
  .vs {
    position: absolute;
    left: 860px;
    top: 330px;
    width: 200px;
    height: 400px;
    --s: 100px;
    background: var(--k);
    display: grid;
    place-items: center;
    font-size: 54px;
    --wd: 60;
    color: var(--o);
  }
  .count-label {
    position: absolute;
    left: 742px;
    top: 770px;
    height: 40px;
    --s: 10px;
    padding: 0 30px 0 28px;
    display: flex;
    align-items: center;
    background: var(--o);
    color: var(--k);
    font-size: 19px;
    font-weight: 800;
    letter-spacing: 0.14em;
    --wd: 88;
  }
  .count {
    position: absolute;
    left: 706px;
    top: 816px;
    height: 124px;
    --s: 31px;
    min-width: 470px;
    padding: 0 70px;
    display: grid;
    place-items: center;
    background: var(--w);
    color: var(--k);
    font-size: 84px;
    --wd: 100;
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
  }

  /* Vertical : les deux équipes l'une sous l'autre, chacune venant de son bord, le « vs » entre elles. */
  :global(.tall) .title {
    left: 80px;
    top: var(--safe-top);
  }
  :global(.tall) .subtitle {
    left: 62px;
    top: calc(var(--safe-top) + 82px);
  }
  :global(.tall) .half {
    width: 1160px;
    height: 280px;
    --s: 70px;
    gap: 34px;
    justify-content: center;
  }
  :global(.tall) .home {
    left: -160px;
    top: calc(var(--safe-top) + 190px);
    padding: 0 110px 0 200px;
  }
  :global(.tall) .away {
    left: 80px;
    top: calc(var(--safe-top) + 582px);
    padding: 0 200px 0 110px;
  }
  :global(.tall) .half .crest {
    width: 170px;
    height: 170px;
  }
  :global(.tall) .vs {
    left: 0;
    right: 0;
    margin: 0 auto;
    top: calc(var(--safe-top) + 478px);
    width: 250px;
    height: 96px;
    --s: 24px;
    font-size: 44px;
  }
  :global(.tall) .count-label {
    left: 44px;
    right: 0;
    margin: 0 auto;
    width: max-content;
    top: calc(var(--safe-top) + 916px);
  }
  :global(.tall) .impact {
    left: 0;
    top: calc(var(--safe-top) + 440px);
    width: 1080px;
    height: 170px;
    transform: skewY(-4deg);
  }
  :global(.tall) .count {
    left: 0;
    right: 0;
    margin: 0 auto;
    width: max-content;
    top: calc(var(--safe-top) + 962px);
  }
</style>
