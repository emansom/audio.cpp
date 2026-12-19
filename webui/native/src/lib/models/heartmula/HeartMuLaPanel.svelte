<script lang="ts">
  import type { ParamSpec } from '$lib/types';

  export let lyrics = '';
  export let advancedValues: Record<string, unknown> = {};
  export let paramSpecs: ParamSpec[] = [];
  export let busy = false;
  export let setParameterValue: (spec: ParamSpec, value: unknown) => void = () => {};

  function setTags(value: string) {
    const spec = paramSpecs.find((candidate) => candidate.name === 'tags');
    if (spec) setParameterValue(spec, value);
  }
</script>

<div class="heartmula-form">
  <p class="model-notice" role="note"><strong>Inputs:</strong> HeartMuLa generates songs from lyrics and style tags. Reference audio and cover extraction are not supported by this model.</p>
  <div class="heartmula-field">
    <label for="lyrics">Lyrics <span>required</span></label>
    <textarea id="lyrics" rows="6" bind:value={lyrics} disabled={busy}
      placeholder="[Verse]&#10;The morning light is shining through&#10;[Chorus]&#10;We follow every rising sun"></textarea>
  </div>
  <div class="heartmula-field">
    <label for="heartmula-tags">Style tags <span>required</span></label>
    <input id="heartmula-tags" type="text" value={String(advancedValues.tags ?? '')} disabled={busy}
      placeholder="pop,bright,drums,female vocals"
      on:input={(event) => setTags(event.currentTarget.value)} />
    <small>Comma-separated genre, mood, instrument, and vocal descriptors.</small>
  </div>
</div>

<style>
  .heartmula-form {
    display: grid;
    gap: 12px;
  }

  .heartmula-field {
    display: grid;
    gap: 5px;
  }

  .heartmula-field label {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 8px;
    color: var(--ink);
    font-size: 12px;
    font-weight: 700;
  }

  .heartmula-field label span,
  .heartmula-field small {
    color: var(--muted);
    font-size: 10px;
    font-weight: 500;
    line-height: 1.35;
  }

  .heartmula-field :global(input),
  .heartmula-field :global(textarea) {
    width: 100%;
    min-width: 0;
    font-size: 12px;
    line-height: 1.35;
  }

  .heartmula-field :global(textarea) {
    resize: vertical;
  }
</style>
