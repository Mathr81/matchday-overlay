<script lang="ts">
  import gsap from 'gsap';
  import { getContext, onMount } from 'svelte';
  import type { Config } from '../../shared/types';

  // Fond des panneaux plein écran : voile sombre, lueur de chaque équipe sur son bord, nom de l'événement en contour
  // qui dérive lentement en biais, et trois griffes qui traversent l'écran à l'ouverture (`strike`, en secondes).
  let { config, strike = 0.05 }: { config: Config; strike?: number } = $props();

  const tall = getContext<boolean>('tall') ?? false;
  const W = tall ? 1080 : 1920;
  const H = tall ? 1920 : 1080;
  // Griffes : lames effilées du haut à droite vers le bas à gauche, centrées sur l'écran.
  const run = tall ? 700 : 620;
  const len = Math.hypot(run, H + 240);
  const angle = (Math.atan2(H + 240, -run) * 180) / Math.PI;
  const blades = [-150, 0, 150].map((dx, i) => ({
    x: W / 2 + run / 2 + dx,
    y: -120,
    d: `M0 0Q${len * 0.55} ${-(i === 1 ? 58 : 40)} ${len} 0Q${len * 0.5} ${(i === 1 ? 58 : 40) * -0.18} 0 0Z`,
  }));
  const rows = Array.from({ length: tall ? 12 : 7 }, (_, i) => i);
  let root: HTMLDivElement;

  onMount(() => {
    const q = gsap.utils.selector(root);
    const tl = gsap
      .timeline()
      .fromTo(q('.glow'), { opacity: 0 }, { opacity: 1, duration: 1.2, ease: 'power2.out' }, 0)
      .fromTo(q('.row'), { opacity: 0, x: (i) => (i % 2 ? 160 : -160) }, { opacity: 1, x: 0, duration: 1.4, ease: 'expo.out', stagger: 0.04 }, 0.1)
      .fromTo(q('.blade'), { scaleX: 0, transformOrigin: '0% 50%' }, { scaleX: 1, duration: 0.2, ease: 'power4.out', stagger: 0.045 }, strike)
      .to(q('.blade'), { scaleX: 0, transformOrigin: '100% 50%', duration: 0.3, ease: 'power2.in', stagger: 0.045 }, strike + 0.22);
    // Dérive lente et sans fin : un panneau peut rester des minutes à l'antenne.
    const drift = gsap.to(q('.row'), { xPercent: (i) => (i % 2 ? 6 : -6), duration: 40, ease: 'sine.inOut', yoyo: true, repeat: -1 });
    return () => {
      tl.kill();
      drift.kill();
    };
  });
</script>

<div class="backdrop" bind:this={root} style:--home={config.teams.home.color} style:--away={config.teams.away.color}>
  <div class="glow"></div>
  <div class="rows">
    {#each rows as i (i)}<div class="row">{#each Array(6) as _, j (j)}<span>{config.texts.title}</span><em>///</em>{/each}</div>{/each}
  </div>
  <svg class="claws" viewBox="0 0 {W} {H}" width={W} height={H}>
    {#each blades as b, i (i)}<g transform="translate({b.x} {b.y}) rotate({angle})"><path class="blade" d={b.d} /></g>{/each}
  </svg>
</div>

<style>
  .backdrop {
    position: absolute;
    inset: 0;
    overflow: hidden;
    pointer-events: none;
  }
  .glow {
    position: absolute;
    inset: 0;
    background:
      radial-gradient(45% 70% at 0% 55%, color-mix(in srgb, var(--home) 34%, transparent), transparent 70%),
      radial-gradient(45% 70% at 100% 45%, color-mix(in srgb, var(--away) 40%, transparent), transparent 70%);
    opacity: 0;
  }
  .rows {
    position: absolute;
    left: -30%;
    right: -30%;
    top: 50%;
    display: flex;
    flex-direction: column;
    gap: 12px;
    transform: translateY(-50%) rotate(-8deg);
  }
  .row {
    white-space: nowrap;
    font-size: 150px;
    line-height: 1;
    --wd: 120;
    color: transparent;
    -webkit-text-stroke: 1.5px rgba(243, 238, 228, 0.075);
    opacity: 0;
    will-change: transform;
  }
  .row em {
    font-style: inherit;
    margin: 0 0.3em;
    -webkit-text-stroke-color: rgba(239, 84, 7, 0.16);
  }
  .claws {
    position: absolute;
    left: 0;
    top: 0;
    overflow: visible;
  }
  .blade {
    fill: #fff;
    transform: scaleX(0);
  }
  :global(.tall) .row {
    font-size: 120px;
  }
</style>
