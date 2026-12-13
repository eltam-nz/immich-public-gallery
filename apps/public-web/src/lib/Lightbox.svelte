<script lang="ts">
  import { formatDuration, type PublicPhoto } from '@showcase/shared';
  import { formatDate, formatExposure } from './format';
  import Icon from './Icon.svelte';

  let {
    photos,
    index,
    onnavigate,
    onclose,
    onplace,
  }: {
    photos: PublicPhoto[];
    index: number;
    onnavigate: (i: number) => void;
    onclose: () => void;
    onplace: (placeId: string) => void;
  } = $props();

  let dialog: HTMLDialogElement;
  let closeBtn = $state<HTMLButtonElement>();
  const photo = $derived(photos[index]!);
  const date = $derived(formatDate(photo.takenAt));
  const exposure = $derived(formatExposure(photo.exposure));
  const hasPrev = $derived(index > 0);
  const hasNext = $derived(index < photos.length - 1);
  const kind = $derived(photo.type === 'video' ? 'Video' : 'Photo');

  $effect(() => {
    dialog.showModal();
    // Start on Close: predictable for keyboard and screen-reader users.
    closeBtn?.focus({ preventScroll: true });
    return () => dialog.close();
  });

  // Preload neighbours so Next/Previous feel instant.
  $effect(() => {
    for (const i of [index - 1, index + 1]) {
      const p = photos[i];
      if (p) new Image().src = p.src.preview;
    }
  });

  const prev = () => hasPrev && onnavigate(index - 1);
  const next = () => hasNext && onnavigate(index + 1);

  function onkeydown(e: KeyboardEvent) {
    if (e.key === 'ArrowLeft') prev();
    else if (e.key === 'ArrowRight') next();
  }

  // Swipe left/right on the photo.
  let startX = 0;
  let startY = 0;
  let onVideo = false; // dragging on a video moves through it; it isn't a swipe
  function touchstart(e: TouchEvent) {
    onVideo = !!(e.target as Element | null)?.closest?.('video');
    startX = e.touches[0]!.clientX;
    startY = e.touches[0]!.clientY;
  }
  function touchend(e: TouchEvent) {
    if (onVideo) return;
    const dx = e.changedTouches[0]!.clientX - startX;
    const dy = e.changedTouches[0]!.clientY - startY;
    if (Math.abs(dx) > 60 && Math.abs(dx) > Math.abs(dy) * 1.5) {
      if (dx < 0) next();
      else prev();
    }
  }
</script>

<dialog
  bind:this={dialog}
  {onkeydown}
  oncancel={(e) => { e.preventDefault(); onclose(); }}
  aria-label={`${kind} ${index + 1} of ${photos.length}`}
>
  <div class="layout">
    <div class="stage" role="group" aria-label={`${kind}. Swipe left or right for the next or previous one.`} ontouchstart={touchstart} ontouchend={touchend}>
      {#key photo.id}
        {#if photo.type === 'video' && photo.video}
          <!-- A new player per item, so moving on or closing always stops playback. -->
          <!-- svelte-ignore a11y_media_has_caption -->
          <video src={photo.video.src} poster={photo.src.preview} controls playsinline preload="metadata"
            aria-label={photo.caption ?? photo.description ?? `Video ${index + 1}`}></video>
        {:else}
          <img src={photo.src.preview} alt={photo.caption ?? photo.description ?? `Photo ${index + 1}`} />
        {/if}
      {/key}
    </div>

    <section class="info" aria-label="About this photo">
      <p class="pos">{kind} {index + 1} of {photos.length}</p>
      {#if photo.caption}<p class="caption">{photo.caption}</p>{/if}
      {#if photo.description && photo.description !== photo.caption}<p>{photo.description}</p>{/if}
      <dl>
        {#if date}<dt>Taken</dt><dd>{date}</dd>{/if}
        {#if photo.video?.duration}<dt>Length</dt><dd>{formatDuration(photo.video.duration)}</dd>{/if}
        {#if photo.location}
          <dt>Place</dt>
          <dd>
            <button class="linkish" onclick={() => onplace(photo.location!.placeId)}>
              <Icon name="pin" />{photo.location.name}, {photo.location.country}
            </button>
          </dd>
        {/if}
        {#if photo.collections.length}
          <dt>{photo.collections.length > 1 ? 'Collections' : 'Collection'}</dt>
          <dd>{photo.collections.map((c) => c.title).join(', ')}</dd>
        {/if}
        {#if photo.camera}<dt>Camera</dt><dd>{photo.camera}</dd>{/if}
        {#if exposure.length}<dt>Settings</dt><dd>{exposure.join(' · ')}</dd>{/if}
      </dl>
      {#if photo.tags.length}
        <ul class="tags" aria-label="Tags">{#each photo.tags as t}<li>{t}</li>{/each}</ul>
      {/if}
    </section>

    <nav class="controls" aria-label={`${kind} controls`}>
      <button class="ctl" onclick={prev} disabled={!hasPrev}><span aria-hidden="true">‹</span> Previous</button>
      <button class="ctl close" onclick={onclose} bind:this={closeBtn}><span aria-hidden="true">✕</span> Close</button>
      <button class="ctl" onclick={next} disabled={!hasNext}>Next <span aria-hidden="true">›</span></button>
    </nav>
  </div>
</dialog>

<style>
  dialog {
    border: 0; padding: 0; margin: 0;
    width: 100vw; height: 100dvh; max-width: none; max-height: none;
    background: var(--photo-bg); color: #f2f0eb;
    animation: fade 0.35s var(--ease) both;
  }
  .stage img, .stage video { border-radius: 0.2rem; }
  .stage img { animation: fade 0.5s var(--ease) both; }
  dialog::backdrop { background: var(--photo-bg); }
  .layout {
    height: 100%;
    display: grid;
    grid-template-columns: 1fr;
    grid-template-rows: minmax(0, 1fr) auto auto;
    grid-template-areas: 'stage' 'info' 'controls';
  }
  .stage {
    grid-area: stage;
    display: flex; align-items: center; justify-content: center;
    min-height: 0; padding: 0.5rem;
    touch-action: pan-y;
  }
  .stage img, .stage video { max-width: 100%; max-height: 100%; object-fit: contain; }
  .stage video { width: 100%; height: 100%; background: #000; }
  .info {
    grid-area: info;
    padding: 0.75rem 1.25rem 0.5rem;
    max-height: 34dvh; overflow-y: auto;
    background: var(--photo-bg);
    border-top: 0.0625rem solid #2a2a28;
  }
  .pos {
    display: inline-block; margin: 0; color: #bcb8b0; font-variant-numeric: tabular-nums;
  }
  .caption { font-size: 1.6rem; font-weight: 500; letter-spacing: -0.02em; line-height: 1.2; margin: 0.4rem 0 0.75rem; }
  dl { display: grid; grid-template-columns: auto 1fr; gap: 0.25rem 1rem; margin: 0.5rem 0; }
  dt { color: #bcb8b0; }
  dd { margin: 0; overflow-wrap: anywhere; }
  .linkish {
    background: none; border: 0; padding: 0; color: #f2f0eb; text-decoration: underline; text-underline-offset: 0.2em;
    cursor: pointer; text-align: left; min-height: 2.75rem;
    display: inline-flex; align-items: center; gap: 0.35rem;
  }
  .tags { list-style: none; padding: 0; margin: 0.5rem 0; display: flex; flex-wrap: wrap; gap: 0.5rem; }
  .tags li { background: #1d1c1a; border: 0.0625rem solid #4a4844; padding: 0.15rem 0.8rem; border-radius: 999px; }
  .controls {
    grid-area: controls;
    display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 0.5rem;
    padding: 0.6rem 0.75rem;
    padding-bottom: max(0.6rem, env(safe-area-inset-bottom));
    background: var(--photo-bg);
  }
  .ctl {
    min-height: 3.25rem;
    border: 0.0625rem solid #6f6b64; border-radius: 999px;
    background: #1d1c1a; color: #f2f0eb;
    font-weight: 500; font-size: 1rem; cursor: pointer;
    transition: background-color 0.25s var(--ease), color 0.25s var(--ease);
    display: inline-flex; align-items: center; justify-content: center; gap: 0.4rem;
  }
  .ctl:not(:disabled):hover { background: #f2f0eb; color: #0b0b0b; }
  .ctl.close { background: #f2f0eb; border-color: #f2f0eb; color: #0b0b0b; }
  .ctl.close:hover { background: #ffffff; }
  .ctl:disabled { opacity: 0.3; cursor: default; }
  .ctl span { font-size: 1.4rem; line-height: 1; }

  /* Wide screens: details beside the photo. */
  @media (min-width: 62rem) {
    .layout {
      grid-template-columns: minmax(0, 1fr) 24rem;
      grid-template-rows: minmax(0, 1fr) auto;
      grid-template-areas: 'stage info' 'controls info';
    }
    .info { max-height: none; border-top: 0; border-left: 0.0625rem solid #2a2a28; padding: 1.5rem; }
    .controls { max-width: 40rem; width: 100%; justify-self: center; background: transparent; }
  }
</style>
