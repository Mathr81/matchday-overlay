<script lang="ts">
  import gsap from 'gsap';
  import { getContext, onMount } from 'svelte';
  import type { Config, TeamConfig } from '../../shared/types';
  import Backdrop from './Backdrop.svelte';
  import { fit, glint, inkOn, leave, OUT } from './motion';
  import './tigre.css';

  // Composition : les lignes descendent en suivant l'inclinaison du thème, titulaires puis remplaçants.
  let { team, config, leaving, ongone }: { team: TeamConfig; config: Config; leaving: boolean; ongone: () => void } = $props();

  const starters = $derived(team.players.filter((p) => p.starter));
  const bench = $derived(team.players.filter((p) => !p.starter));
  // Vertical : une seule colonne, les remplaçants à la suite des titulaires, toujours sur la même pente.
  const tall = getContext<boolean>('tall') ?? false;
  const drift = tall ? 13.75 : 15.5;
  const benchDrift = tall ? 11.25 : 13;
  // Effectifs nombreux (une trentaine d'élèves) : au-delà de 7 remplaçants, ils passent en étiquettes qui vont à la ligne,
  // et au-delà de 11 titulaires les lignes se resserrent pour tenir dans l'écran.
  const flow = $derived(bench.length > 7);
  const squeeze = $derived(Math.min(1, 11 / Math.max(starters.length, 1)));
  const chipSize = $derived(bench.length > 20 ? (tall ? 21 : 19) : tall ? 24 : 22);
  // La plaque de l'équipe reste tant qu'elle ne gêne pas : plus bas sous les étiquettes, absente au-delà de 20 remplaçants.
  const hero = $derived(!tall && bench.length <= 20);
  let root: HTMLDivElement;
  let tl: gsap.core.Timeline | undefined;

  onMount(() => {
    const q = gsap.utils.selector(root);
    tl = gsap
      .timeline()
      .set(root, { autoAlpha: 1 })
      .fromTo(q('.shade'), { opacity: 0 }, { opacity: 1, duration: 0.4 }, 0)
      .fromTo(q('.tile, .heading'), { '--p': 0 }, { '--p': 1, duration: 0.6, ease: OUT, stagger: 0.08 }, 0.1)
      .fromTo(q('.tile .crest'), { scale: 0.2, rotation: -30 }, { scale: 1, rotation: 0, duration: 0.6, ease: 'back.out(2)' }, 0.25)
      .fromTo(q('.heading > *'), { y: 40, opacity: 0 }, { y: 0, opacity: 1, duration: 0.45, ease: OUT, stagger: 0.07 }, 0.3)
      .fromTo(q('.heading b'), { '--wd': 50 }, { '--wd': 100, duration: 1, ease: OUT }, 0.3)
      .fromTo(q('.starters .row'), { '--p': 0 }, { '--p': 1, duration: 0.5, ease: OUT, stagger: 0.045 }, 0.45)
      .fromTo(q('.starters .row > *'), { x: -24, opacity: 0 }, { x: 0, opacity: 1, duration: 0.35, ease: OUT, stagger: 0.0225 }, 0.55)
      .fromTo(q('.label, .bench .row, .benchtag'), { '--p': 0 }, { '--p': 1, duration: 0.45, ease: OUT, stagger: { amount: Math.min(0.6, bench.length * 0.045) } }, 0.8)
      .fromTo(q('.label > *, .bench .row > *, .benchtag > *'), { x: -20, opacity: 0 }, { x: 0, opacity: 1, duration: 0.3, stagger: { amount: Math.min(0.7, bench.length * 0.04) } }, 0.9)
      // Plaque de l'équipe en bas à droite : elle glisse depuis le bord, le blason tombe dedans avec son anneau.
      .fromTo(q('.hero'), { '--p': 0, x: 260 }, { '--p': 1, x: 0, duration: 0.8, ease: OUT }, 0.35)
      .fromTo(q('.hero .big'), { scale: 2.4, rotation: -24, opacity: 0 }, { scale: 1, rotation: 0, opacity: 1, duration: 0.6, ease: 'back.out(1.6)' }, 0.62)
      .fromTo(q('.hero .ring'), { scale: 0.6, opacity: 1 }, { scale: 2.2, opacity: 0, duration: 0.8, ease: 'power2.out', immediateRender: false }, 0.75)
      .add(glint(q('.heading .glint, .hero .glint')), 1.1)
      .to(q('.hero .big'), { y: -10, duration: 3, ease: 'sine.inOut', yoyo: true, repeat: -1 }, 1.4);
    return () => tl?.kill();
  });

  $effect(() => {
    if (!leaving) return;
    tl?.kill();
    tl = leave(root, ongone);
  });
</script>

<div class="tigre panel" bind:this={root} style:--team={team.color} style:--ink={inkOn(team.color)} style:--hfs="{tall ? fit(team.name, 72, 900) : 92}px">
  <div class="shade"></div>
  <Backdrop {config} />
  <div class="tile para"><div class="crest" class:chip={team.logoOnLight}><img src={team.logo} alt="" /></div></div>
  <div class="heading para hatch"><span>Composition</span><b>{team.name}</b><i class="glint"></i></div>
  {#if hero}
    <div class="hero para hatch" class:low={flow}>
      <i class="glint"></i>
      <div class="ring"></div>
      <div class="big crest" class:chip={team.logoOnLight}><img src={team.logo} alt="" /></div>
    </div>
  {/if}

  <div class="starters" style:--fit={squeeze}>
    {#each starters as p, i (p.id)}
      <div class="row para hatch" style:margin-left="{-i * drift * squeeze}px"><span class="num">{p.number}</span><span>{p.name}</span></div>
    {/each}
  </div>

  {#if bench.length}
    <div
      class="bench"
      class:flow
      style:left={tall ? (flow ? '60px' : `${266 - starters.length * drift * squeeze}px`) : undefined}
      style:top={tall ? `calc(var(--safe-top) + ${174 + starters.length * 55 * squeeze}px)` : undefined}
    >
      <div class="label para"><span>Remplaçants</span></div>
      {#if flow}
        <div class="benchtags" style:font-size="{chipSize}px">
          {#each bench as p (p.id)}<div class="benchtag para"><span class="num">{p.number}</span><span>{p.name}</span></div>{/each}
        </div>
      {:else}
        {#each bench as p, i (p.id)}
          <div class="row para" style:margin-left="{-(i + 1) * benchDrift}px"><span class="num">{p.number}</span><span>{p.name}</span></div>
        {/each}
      {/if}
    </div>
  {/if}
</div>

<style>
  .tile {
    position: absolute;
    left: 200px;
    top: 96px;
    width: 230px;
    height: 170px;
    --s: 42px;
    background: var(--team);
    display: grid;
    place-items: center;
  }
  .tile .crest {
    width: 130px;
    height: 130px;
  }
  .heading {
    position: absolute;
    left: 396px;
    top: 96px;
    height: 170px;
    --s: 42px;
    padding: 0 110px 0 84px;
    background-color: var(--k);
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 6px;
  }
  .heading span {
    font-size: 24px;
    font-weight: 800;
    letter-spacing: 0.16em;
    --wd: 88;
    color: var(--o);
  }
  .heading b {
    font-size: var(--hfs);
    white-space: nowrap;
  }
  /* Grande plaque de l'équipe, coupée par le bord droit de l'écran. */
  .hero {
    position: absolute;
    left: 1240px;
    top: 650px;
    width: 760px;
    height: 360px;
    --s: 90px;
    background-color: var(--team);
    display: grid;
    place-items: center;
  }
  .hero.low {
    top: 790px;
    height: 250px;
    --s: 62px;
  }
  .hero.low .big {
    width: 190px;
    height: 190px;
  }
  .hero .big {
    width: 270px;
    height: 270px;
    filter: drop-shadow(0 16px 26px rgba(0, 0, 0, 0.35));
  }
  .hero .big.chip {
    width: 250px;
    height: 250px;
  }
  .hero.low .big.chip {
    width: 180px;
    height: 180px;
  }
  .hero .ring {
    position: absolute;
    left: 50%;
    top: 50%;
    width: 260px;
    height: 260px;
    margin: -130px 0 0 -130px;
    border: 8px solid var(--w);
    border-radius: 50%;
    opacity: 0;
  }
  .starters {
    position: absolute;
    left: 420px;
    top: 300px;
  }
  .row {
    width: max-content;
    display: flex;
    align-items: center;
    white-space: nowrap;
  }
  .starters .row {
    height: calc(56px * var(--fit));
    --s: calc(14px * var(--fit));
    min-width: 640px;
    margin-bottom: calc(6px * var(--fit));
    padding: 0 60px 0 34px;
    gap: 22px;
    background-color: rgba(10, 10, 10, 0.96);
    font-size: calc(33px * var(--fit));
    --wd: 92;
  }
  .starters .num {
    width: 56px;
    text-align: right;
    color: var(--o);
    font-variation-settings: 'wdth' 70;
  }
  .bench {
    position: absolute;
    left: 1180px;
    top: 300px;
  }
  .label {
    height: 40px;
    --s: 10px;
    width: max-content;
    padding: 0 30px 0 28px;
    display: flex;
    align-items: center;
    background: var(--team);
    color: var(--ink);
    font-size: 19px;
    font-weight: 800;
    letter-spacing: 0.14em;
    --wd: 88;
    margin-bottom: 6px;
  }
  .bench .row {
    height: 46px;
    --s: 11.5px;
    min-width: 440px;
    margin-bottom: 6px;
    padding: 0 44px 0 28px;
    gap: 18px;
    background: var(--w);
    color: var(--k);
    font-size: 25px;
    font-weight: 800;
    --wd: 88;
  }
  .bench .num {
    width: 40px;
    text-align: right;
    opacity: 0.55;
  }
  /* Banc nombreux : étiquettes inclinées qui vont à la ligne. */
  .bench.flow {
    left: 1130px;
  }
  /* « benchtag » et pas « chip » : chip est déjà le disque clair derrière un logo sombre. */
  .benchtags {
    display: flex;
    flex-wrap: wrap;
    gap: 6px 2px;
    width: 720px;
  }
  .benchtag {
    height: 1.85em;
    --s: 0.46em;
    padding: 0 0.95em 0 0.85em;
    display: flex;
    align-items: center;
    gap: 0.45em;
    background: var(--w);
    color: var(--k);
    font-weight: 800;
    --wd: 84;
    white-space: nowrap;
  }
  .benchtag .num {
    width: auto;
  }

  :global(.tall) .tile {
    left: 60px;
    top: var(--safe-top);
    width: 176px;
    height: 132px;
    --s: 33px;
  }
  :global(.tall) .tile .crest {
    width: 100px;
    height: 100px;
  }
  :global(.tall) .heading {
    left: 210px;
    top: var(--safe-top);
    height: 132px;
    --s: 33px;
    padding: 0 76px 0 62px;
  }
  :global(.tall) .heading span {
    font-size: 20px;
  }
  :global(.tall) .starters {
    left: 270px;
    top: calc(var(--safe-top) + 160px);
  }
  :global(.tall) .starters .row {
    height: calc(50px * var(--fit));
    --s: calc(12.5px * var(--fit));
    min-width: 620px;
    margin-bottom: calc(5px * var(--fit));
    padding: 0 50px 0 30px;
    font-size: calc(30px * var(--fit));
  }
  :global(.tall) .benchtags {
    width: 960px;
  }
  :global(.tall) .bench .row {
    height: 40px;
    --s: 10px;
    min-width: 430px;
    margin-bottom: 5px;
    font-size: 22px;
  }
</style>
