<script lang="ts">
  import type { PublicCollection, PublicPlace } from '@showcase/shared';
  import { plural } from './api';
  import { href, link } from './router';

  let {
    siteTitle,
    collections,
    places,
  }: {
    siteTitle: string;
    collections: PublicCollection[];
    places: PublicPlace[];
  } = $props();

  // 4+ photos: 2×2 grid; 2–3: two side by side; 1: one image.
  const tiles = (c: PublicCollection) => c.covers.slice(0, c.covers.length >= 4 ? 4 : c.covers.length >= 2 ? 2 : 1);
</script>

<h1 class="title">{siteTitle}</h1>

<section aria-labelledby="collections">
  <h2 id="collections" class="label">Collections</h2>
  <ul class="cards">
    {#each collections as c (c.id)}
      <li>
        <a class="card" href={href({ view: 'collection', id: c.slug ?? c.id })} use:link>
          <span class="cover">
            <span class="tiles tiles-{tiles(c).length}">
              {#each tiles(c) as src (src)}<img {src} alt="" loading="lazy" decoding="async" />{/each}
            </span>
          </span>
          <span class="text">
            <span class="row"><span class="name">{c.title}</span><span class="go" aria-hidden="true">→</span></span>
            <span class="count">{plural(c.count, 'photo')}</span>
            {#if c.description}<span class="desc">{c.description}</span>{/if}
          </span>
        </a>
      </li>
    {/each}
  </ul>
</section>

<section aria-labelledby="browse">
  <h2 id="browse" class="label">{collections.length ? 'More ways to look' : 'Photos'}</h2>
  <ul class="cards nav">
    <li>
      <a class="card plain" href={href({ view: 'all' })} use:link>
        <span class="icon" aria-hidden="true">▦</span>
        <span class="text"><span class="name">All photos</span><span class="count">Everything, newest first</span></span>
        <span class="go" aria-hidden="true">→</span>
      </a>
    </li>
    {#if places.length}
      <li>
        <a class="card plain" href={href({ view: 'map' })} use:link>
          <span class="icon" aria-hidden="true">⌖</span>
          <span class="text"><span class="name">Map</span><span class="count">{plural(places.length, 'place')}</span></span>
          <span class="go" aria-hidden="true">→</span>
        </a>
      </li>
    {/if}
  </ul>
</section>

<style>
  .title {
    font-size: clamp(2.5rem, 1.5rem + 4.5vw, 5.5rem);
    letter-spacing: -0.045em; line-height: 0.98;
    margin: 0.5rem 0 3rem; max-width: 14ch;
  }
  section { margin-bottom: 3.5rem; }
  h2.label { margin-bottom: 1.25rem; }

  .cards {
    list-style: none; margin: 0; padding: 0;
    display: grid; gap: 2.25rem 1.5rem; grid-template-columns: repeat(auto-fill, minmax(min(100%, 20rem), 1fr));
  }
  .card {
    display: flex; flex-direction: column; height: 100%;
    color: var(--fg); text-decoration: none;
    border-radius: var(--radius);
  }
  /* A 4:3 box of up to four photos. overflow: hidden stops tall photos stretching it. */
  .cover {
    display: block; aspect-ratio: 4 / 3; overflow: hidden;
    border-radius: var(--radius);
    background: var(--surface);
  }
  /* The tiles zoom together inside the cover on hover. */
  .tiles {
    display: grid; gap: 0.25rem; width: 100%; height: 100%;
    transition: transform 0.9s var(--ease), filter 0.6s var(--ease);
  }
  .tiles-2 { grid-template-columns: 1fr 1fr; }
  .tiles-4 { grid-template-columns: 1fr 1fr; grid-template-rows: 1fr 1fr; }
  .tiles img { width: 100%; height: 100%; min-height: 0; object-fit: cover; display: block; }
  .card:hover .tiles { transform: scale(1.05); filter: brightness(1.04) saturate(1.05); }
  .text { display: grid; gap: 0.1rem; padding: 0.9rem 0.1rem 0; }
  .row { display: flex; align-items: baseline; justify-content: space-between; gap: 1rem; }
  .name { font-size: 1.4rem; font-weight: 500; letter-spacing: -0.02em; line-height: 1.25; }
  .count { color: var(--muted); }
  .desc {
    margin-top: 0.35rem; max-width: 34rem;
    display: -webkit-box; -webkit-line-clamp: 3; line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden;
  }
  .go {
    flex: none; font-size: 1.4rem; line-height: 1;
    transition: transform 0.4s var(--ease);
  }
  .card:hover .go { transform: translateX(0.35rem); }

  .cards.nav { gap: 0.75rem; grid-template-columns: repeat(auto-fill, minmax(min(100%, 20rem), 1fr)); }
  .card.plain {
    flex-direction: row; align-items: center; gap: 1rem; min-height: 5.5rem;
    padding: 0.75rem 1.25rem 0.75rem 0.75rem;
    background: var(--surface);
    transition: background-color 0.3s var(--ease);
  }
  .card.plain:hover { background: var(--surface-hover); }
  .card.plain .text { padding: 0; flex: 1; }
  .icon {
    flex: none; display: grid; place-items: center; width: 4rem; height: 4rem;
    border-radius: 999px; background: var(--bg); font-size: 1.6rem;
  }
  @media (max-width: 40rem) {
    .title { margin-bottom: 2rem; }
  }
</style>
