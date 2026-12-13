<script lang="ts">
  import type { PublicCollection, PublicFeatured, PublicPlace } from '@showcase/shared';
  import { formatRange, mediaCount, plural } from './api';
  import Icon from './Icon.svelte';
  import { href, link } from './router';

  let {
    siteTitle,
    collections,
    places,
    featured,
  }: {
    siteTitle: string;
    collections: PublicCollection[];
    places: PublicPlace[];
    featured: PublicFeatured | null;
  } = $props();

  // 4+ photos: 2×2 grid; 2–3: two side by side; 1: one image.
  const tiles = (covers: string[]) => covers.slice(0, covers.length >= 4 ? 4 : covers.length >= 2 ? 2 : 1);
  const hasFeatured = $derived(!!featured && featured.count > 0);
</script>

<header class="intro">
  <h1>{siteTitle}</h1>
  <p class="sub">
    {[plural(collections.length, 'collection'), places.length ? plural(places.length, 'place') : ''].filter(Boolean).join(' · ')}
  </p>
</header>

<!-- Photography (photos ticked Featured) comes first, as a distinct dark panel. -->
{#if hasFeatured && featured}
  <section class="featured" aria-labelledby="photography">
    <a class="feature-card" href={href({ view: 'featured' })} use:link>
      <span class="mosaic">
        <span class="tiles tiles-{tiles(featured.covers).length}">
          {#each tiles(featured.covers) as src (src)}<img {src} alt="" loading="lazy" decoding="async" />{/each}
        </span>
      </span>
      <span class="feature-text">
        <span class="kicker">Selected favourites</span>
        <h2 id="photography">Photography</h2>
        <span class="feature-meta">{mediaCount(featured.count, featured.videos)}</span>
        <span class="btn primary go">View photography <Icon name="chevron" /></span>
      </span>
    </a>
  </section>
{/if}

{#if collections.length}
  <section aria-labelledby="collections">
    <div class="section-head"><h2 id="collections">Collections</h2><span class="chip">{collections.length}</span></div>
    <ul class="cards">
      {#each collections as c (c.id)}
        {@const range = formatRange(c.dateRange)}
        <li>
          <a class="card" href={href({ view: 'collection', id: c.slug ?? c.id })} use:link>
            <span class="cover">
              <span class="tiles tiles-{tiles(c.covers).length}">
                {#each tiles(c.covers) as src (src)}<img {src} alt="" loading="lazy" decoding="async" />{/each}
              </span>
            </span>
            <span class="text">
              <span class="row"><span class="name">{c.title}</span><span class="arrow" aria-hidden="true">→</span></span>
              <span class="meta">
                <span><Icon name="photo" />{mediaCount(c.count, c.videos)}</span>
                {#if range}<span><Icon name="calendar" />{range}</span>{/if}
              </span>
              {#if c.description}<span class="desc">{c.description}</span>{/if}
            </span>
          </a>
        </li>
      {/each}
    </ul>
  </section>
{/if}

<!-- Other ways in, at the bottom: big labelled tiles -->
<section aria-labelledby="browse">
  <div class="section-head"><h2 id="browse">Browse</h2></div>
  <nav class="quick" aria-label="Ways to browse">
    <a href={href({ view: 'all' })} use:link><span class="ico"><Icon name="grid" size="1.6rem" /></span><span>All photos</span></a>
    {#if places.length}
      <a href={href({ view: 'map' })} use:link><span class="ico"><Icon name="map" size="1.6rem" /></span><span>Map</span></a>
    {/if}
  </nav>
</section>

<style>
  .intro { margin: 0.5rem 0 2.5rem; }
  h1 {
    font-size: clamp(2.5rem, 1.5rem + 4.5vw, 5.5rem);
    letter-spacing: -0.045em; line-height: 0.98; max-width: 14ch;
  }
  .sub { margin: 0.75rem 0 0; color: var(--muted); }
  section { margin-bottom: 3.5rem; }

  /* Browse: soft filled tiles, icon in a circle, label underneath */
  .quick {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(7rem, 1fr)); gap: 0.6rem;
    max-width: 30rem;
  }
  .quick a {
    display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 0.5rem;
    min-height: 7rem; padding: 0.9rem 0.5rem;
    background: var(--surface); border-radius: var(--radius);
    color: var(--fg); text-decoration: none; font-weight: 500;
    text-align: center; line-height: 1.25;
    transition: background-color 0.3s var(--ease);
  }
  .quick a:hover { background: var(--surface-2); }
  .ico {
    display: grid; place-items: center; width: 3.25rem; height: 3.25rem; border-radius: 50%;
    background: var(--bg); color: var(--fg);
    transition: transform 0.4s var(--ease);
  }
  .quick a:hover .ico { transform: scale(1.06); }

  .cards {
    list-style: none; margin: 0; padding: 0;
    display: grid; gap: 2.25rem 1.5rem; grid-template-columns: repeat(auto-fill, minmax(min(100%, 20rem), 1fr));
  }
  .card {
    display: flex; flex-direction: column; height: 100%;
    color: var(--fg); text-decoration: none; border-radius: var(--radius);
  }

  /* A box of up to four photos; the tiles zoom together inside it on hover. */
  .cover, .mosaic {
    display: block; aspect-ratio: 4 / 3; overflow: hidden;
    border-radius: var(--radius); background: var(--surface);
  }
  .tiles {
    display: grid; gap: 0.25rem; width: 100%; height: 100%;
    transition: transform 0.9s var(--ease), filter 0.6s var(--ease);
  }
  .tiles-2 { grid-template-columns: 1fr 1fr; }
  .tiles-4 { grid-template-columns: 1fr 1fr; grid-template-rows: 1fr 1fr; }
  .tiles img { width: 100%; height: 100%; min-height: 0; object-fit: cover; display: block; }
  .card:hover .tiles, .feature-card:hover .tiles { transform: scale(1.05); filter: brightness(1.04) saturate(1.05); }

  .text { display: grid; gap: 0.15rem; padding: 0.9rem 0.1rem 0; }
  .row { display: flex; align-items: baseline; justify-content: space-between; gap: 1rem; }
  .name { font-size: 1.4rem; font-weight: 500; letter-spacing: -0.02em; line-height: 1.25; }
  .arrow { flex: none; font-size: 1.4rem; line-height: 1; transition: transform 0.4s var(--ease); }
  .card:hover .arrow { transform: translateX(0.35rem); }
  .text .meta { font-size: 1rem; }
  .desc {
    margin-top: 0.35rem; max-width: 34rem;
    display: -webkit-box; -webkit-line-clamp: 2; line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden;
  }

  /* Photography: a distinct near-black panel at the top */
  .feature-card {
    display: grid; grid-template-columns: minmax(0, 1.3fr) minmax(0, 1fr); gap: 2rem; align-items: end;
    padding: 0.75rem; border-radius: var(--radius);
    background: #141414; color: #f2f0eb; text-decoration: none;
  }
  .mosaic { aspect-ratio: 3 / 2; background: #1d1c1a; border-radius: var(--radius-sm); }
  .feature-text { display: grid; gap: 0.6rem; justify-items: start; padding: 1rem 1rem 1.25rem 0; }
  .kicker {
    display: block; width: 100%; padding-top: 0.75rem; border-top: 0.0625rem solid #3a3936;
    color: #bcb8b0; font-weight: 500;
  }
  .featured h2 { font-size: clamp(2.25rem, 1.5rem + 3vw, 4rem); letter-spacing: -0.04em; line-height: 1; color: #f2f0eb; }
  .feature-meta { color: #bcb8b0; }
  .feature-card .go {
    margin-top: 0.75rem; background: #f2f0eb; border-color: #f2f0eb; color: #141414;
  }
  .go :global(svg) { transition: transform 0.4s var(--ease); }
  .feature-card:hover .go { background: #ffffff; border-color: #ffffff; }
  .feature-card:hover .go :global(svg) { transform: translateX(0.25rem); }
  @media (prefers-color-scheme: dark) {
    .feature-card { background: #1f1e1c; }
    .mosaic { background: #2a2926; }
  }
  @media (max-width: 48rem) {
    .feature-card { grid-template-columns: 1fr; gap: 0.5rem; }
    .feature-text { padding: 0.5rem 0.5rem 0.75rem; }
    .feature-card .go { width: 100%; }
  }
</style>
