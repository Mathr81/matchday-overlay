<script lang="ts">
  import gsap from 'gsap';
  import { getContext, onMount } from 'svelte';
  import type { TeamConfig } from '../../shared/types';
  import { decode, fit, inkOn, OUT } from './motion';
  import './regie.css';

  // Grand bandeau sur toute la largeur. Deux traits partent en sens opposés, la bande s'ouvre entre eux,
  // un viseur se verrouille sur le blason, le mot se construit en tranches qui glissent en sens alternés,
  // un trait de balayage le traverse et les chiffres se décodent. Un filet compte le temps d'affichage.
  // À la sortie tout se replie vers la gauche, là où le bandeau du buteur prend le relais.
  let {
    word,
    team,
    kicker,
    line,
    note = '',
    center = false,
    hold = 2.6,
    onexit,
    ondone,
  }: {
    word: string;
    team: TeamConfig;
    kicker: string;
    line: string;
    note?: string;
    /** Au milieu de l'écran et plus haut : pour l'annonce du vainqueur. */
    center?: boolean;
    hold?: number;
    /** Appelé quand le bandeau commence à sortir. */
    onexit?: () => void;
    ondone?: () => void;
  } = $props();

  const SLICES = 6;
  const tall = getContext<boolean>('tall') ?? false;
  let root: HTMLDivElement;

  onMount(() => {
    const q = gsap.utils.selector(root);
    const side = (i: number) => (i % 2 ? 1 : -1);
    const tl = gsap
      .timeline({ onComplete: () => ondone?.() })
      .set(root, { autoAlpha: 1 })
      .fromTo(q('.shade'), { opacity: 0 }, { opacity: 1, duration: 0.4 }, 0)
      .fromTo(q('.r1'), { scaleX: 0 }, { scaleX: 1, duration: 0.5, ease: OUT, transformOrigin: '0 50%' }, 0)
      .fromTo(q('.r2'), { scaleX: 0 }, { scaleX: 1, duration: 0.5, ease: OUT, transformOrigin: '100% 50%' }, 0.06)
      .fromTo(q('.band'), { '--o': 0 }, { '--o': 1, duration: 0.5, ease: OUT }, 0.16)
      .fromTo(q('.block'), { scaleX: 0 }, { scaleX: 1, duration: 0.55, ease: OUT, transformOrigin: '0 50%' }, 0.22)
      // Viseur : quatre coins se resserrent sur le blason.
      .fromTo(q('.corner'), { opacity: 0, x: (i) => (i % 2 ? 46 : -46), y: (i) => (i < 2 ? -46 : 46) }, { opacity: 1, x: 0, y: 0, duration: 0.5, ease: 'expo.out', stagger: 0.03 }, 0.3)
      .fromTo(q('.block .chip'), { scale: 0.2, opacity: 0 }, { scale: 1, opacity: 1, duration: 0.5, ease: 'back.out(1.6)' }, 0.44)
      .fromTo(q('.flash'), { opacity: 0.7 }, { opacity: 0, duration: 0.6, ease: 'power2.out', immediateRender: false }, 0.62)
      // Le mot en tranches.
      .fromTo(q('.slice'), { x: (i) => side(i) * 280, opacity: 0 }, { x: 0, opacity: 1, duration: 0.62, ease: 'expo.out', stagger: 0.035 }, 0.3)
      .fromTo(q('.word'), { '--wd': 125 }, { '--wd': 100, duration: 1.1, ease: OUT }, 0.3)
      .fromTo(q('.scan'), { yPercent: 0, opacity: 1 }, { yPercent: 100, duration: 0.7, ease: 'power2.inOut', immediateRender: false }, 0.78)
      .to(q('.scan'), { opacity: 0, duration: 0.2 }, 1.3)
      .fromTo(q('.link'), { scaleX: 0 }, { scaleX: 1, duration: 0.8, ease: OUT, transformOrigin: '0 50%' }, 0.5)
      .fromTo(q('.info .rise'), { yPercent: 115 }, { yPercent: 0, duration: 0.55, ease: OUT, stagger: 0.09 }, 0.55)
      .call(() => decode(q('.line')[0], 0.7), [], 0.62)
      .fromTo(q('.sweep'), { xPercent: -120 }, { xPercent: 520, duration: 1.3, ease: 'power2.inOut' }, 0.5)
      .fromTo(q('.timer'), { scaleX: 0 }, { scaleX: 1, duration: hold - 0.6, ease: 'none' }, 0.6)
      // Sortie.
      .to(q('.info .rise'), { yPercent: -115, duration: 0.28, ease: 'power3.in', stagger: 0.03 }, hold)
      .to(q('.slice'), { x: (i) => side(i) * -240, opacity: 0, duration: 0.34, ease: 'power3.in', stagger: 0.02 }, hold)
      .to(q('.corner'), { opacity: 0, x: (i) => (i % 2 ? 30 : -30), y: (i) => (i < 2 ? -30 : 30), duration: 0.25, ease: 'power2.in' }, hold)
      .to(q('.block .chip'), { scale: 0, duration: 0.25, ease: 'power2.in' }, hold)
      .to(q('.link, .timer'), { scaleX: 0, duration: 0.3, ease: 'power3.in', transformOrigin: '100% 50%' }, hold)
      .to(q('.block'), { scaleX: 0, duration: 0.4, ease: 'expo.inOut' }, hold + 0.12)
      .to(q('.band'), { '--o': 0, duration: 0.4, ease: 'expo.inOut' }, hold + 0.2)
      .call(() => onexit?.(), [], hold + 0.3)
      .to(q('.r1, .r2'), { scaleX: 0, duration: 0.4, ease: 'expo.in', transformOrigin: '0 50%' }, hold + 0.38)
      .to(q('.shade'), { opacity: 0, duration: 0.4 }, hold + 0.3)
      .set(root, { autoAlpha: 0 }, hold + 0.85);
    return () => tl.kill();
  });
</script>

<div class="regie strap" class:center bind:this={root} style:--c={team.color} style:--ink={inkOn(team.color)} style:--ws="{tall ? fit(word, center ? 120 : 150, 760) : center ? 150 : 132}px">
  <div class="shade"></div>
  <div class="frame">
    <div class="rule r1"></div>
    <div class="band">
      <div class="block">
        <span class="chip" class:light={team.logoOnLight}><img src={team.logo} alt="" /></span>
        <i class="flash"></i>
        <i class="corner tl"></i><i class="corner tr"></i><i class="corner bl"></i><i class="corner br"></i>
      </div>
      <div class="word">
        <span class="sizer">{word}</span>
        {#each Array(SLICES) as _, i (i)}<span class="slice" aria-hidden="true" style:--a="{(i / SLICES) * 100}%" style:--b="{((SLICES - 1 - i) / SLICES) * 100}%">{word}</span>{/each}
      </div>
      <i class="link"></i>
      <div class="info">
        <span class="up"><span class="rise lab">{kicker}</span></span>
        <span class="up"><span class="rise line">{line}</span></span>
        {#if note}<span class="up"><span class="rise lab note">{note}</span></span>{/if}
      </div>
      <i class="sweep"></i>
      <i class="scan"></i>
      <i class="timer"></i>
    </div>
    <div class="rule r2"></div>
  </div>
</div>

<style>
  .strap {
    position: absolute;
    inset: 0;
    visibility: hidden;
  }
  .shade {
    position: absolute;
    inset: 0;
    background: linear-gradient(transparent 35%, rgba(5, 7, 10, 0.6));
  }
  .center .shade {
    background: rgba(5, 7, 10, 0.62);
  }
  .frame {
    position: absolute;
    left: 0;
    right: 0;
    bottom: 84px;
  }
  .center .frame {
    bottom: auto;
    top: 50%;
    transform: translateY(-50%);
  }
  /* La bande s'ouvre du milieu vers ses deux traits. */
  .band {
    position: relative;
    display: flex;
    align-items: center;
    height: 168px;
    margin: 3px 0;
    background: var(--bg);
    clip-path: inset(calc((1 - var(--o, 1)) * 50%) 0);
    overflow: hidden;
  }
  .center .band {
    height: 240px;
  }
  .block {
    position: relative;
    align-self: stretch;
    width: 250px;
    display: grid;
    place-items: center;
    background: var(--c);
    flex: none;
  }
  .flash {
    position: absolute;
    inset: 0;
    background: #fff;
    opacity: 0;
  }
  /* Coins du viseur, posés dans l'aplat de l'équipe. */
  .corner {
    position: absolute;
    width: 22px;
    height: 22px;
    border: 0 solid var(--ink);
    opacity: 0;
  }
  .tl {
    left: 16px;
    top: 16px;
    border-width: 3px 0 0 3px;
  }
  .tr {
    right: 16px;
    top: 16px;
    border-width: 3px 3px 0 0;
  }
  .bl {
    left: 16px;
    bottom: 16px;
    border-width: 0 0 3px 3px;
  }
  .br {
    right: 16px;
    bottom: 16px;
    border-width: 0 3px 3px 0;
  }
  .block .chip {
    width: 112px;
    height: 112px;
  }
  .center .block {
    width: 330px;
  }
  .center .block .chip {
    width: 160px;
    height: 160px;
  }
  .word {
    position: relative;
    margin-left: 56px;
    font-size: var(--ws);
    font-weight: 900;
    --wd: 100;
    white-space: nowrap;
  }
  .sizer {
    visibility: hidden;
  }
  /* Une tranche horizontale du mot : elles s'assemblent en glissant. */
  .slice {
    position: absolute;
    left: 0;
    top: 0;
    clip-path: inset(calc(var(--a) - 1px) -0.2em calc(var(--b) - 1px) -0.2em);
  }
  /* Trait de balayage qui descend sur la bande. */
  .scan {
    position: absolute;
    left: 250px;
    right: 0;
    top: 0;
    height: 100%;
    border-top: 2px solid var(--ac);
    opacity: 0;
    pointer-events: none;
  }
  /* Filet qui compte le temps d'affichage. */
  .timer {
    position: absolute;
    left: 250px;
    right: 0;
    bottom: 0;
    height: 3px;
    background: var(--ac);
    transform-origin: 0 50%;
    transform: scaleX(0);
  }
  .center .scan,
  .center .timer {
    left: 330px;
  }
  /* Filet qui relie le mot au détail, à l'autre bout de la bande. */
  .link {
    flex: 1;
    height: 1px;
    margin: 0 48px 0 56px;
    background: var(--hair);
  }
  .info {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 12px;
    padding-right: 84px;
    text-align: right;
  }
  .lab {
    font-size: 17px;
    color: var(--ac);
  }
  .line {
    font-size: 52px;
    font-weight: 800;
  }
  .center .line {
    font-size: 60px;
  }
  .note {
    color: var(--mut);
  }
  /* Reflet qui traverse la bande une fois. */
  .sweep {
    position: absolute;
    top: 0;
    bottom: 0;
    left: 0;
    width: 24%;
    background: linear-gradient(100deg, transparent, rgba(255, 255, 255, 0.07), transparent);
    pointer-events: none;
  }

  /* Vertical : l'aplat de couleur à gauche, le mot et le détail empilés à droite. */
  :global(.tall) .frame {
    bottom: var(--safe-bottom);
  }
  :global(.tall) .center .frame {
    bottom: auto;
    top: 46%;
  }
  :global(.tall) .band {
    height: 300px;
    flex-wrap: wrap;
    align-content: center;
    column-gap: 0;
    padding-left: 210px;
  }
  :global(.tall) .center .band {
    height: 380px;
  }
  :global(.tall) .block {
    position: absolute;
    left: 0;
    top: 0;
    bottom: 0;
    width: 170px;
  }
  :global(.tall) .block .chip {
    width: 104px;
    height: 104px;
  }
  :global(.tall) .scan,
  :global(.tall) .timer {
    left: 170px;
  }
  :global(.tall) .word {
    margin-left: 0;
    width: 100%;
  }
  :global(.tall) .link {
    display: none;
  }
  :global(.tall) .info {
    margin: 18px 0 0;
    padding-right: 0;
    align-items: flex-start;
    text-align: left;
    gap: 10px;
  }
  :global(.tall) .line {
    font-size: 40px;
  }
</style>
