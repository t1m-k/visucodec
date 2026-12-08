<script>
  // @ts-nocheck
  // Reusable two-pane codec template.
  // encode(text) -> encoded string (may throw)
  // decode(encoded) -> text (may throw)
  export let encode;
  export let decode;
  export let leftLabel = 'Text';
  export let rightLabel = 'Encoded';
  export let leftPlaceholder = '';
  export let rightPlaceholder = '';

  let left = '';
  let right = '';
  let leftError = '';
  let rightError = '';

  // Guards against async races: only the latest request updates the twin pane.
  let leftToken = 0;
  let rightToken = 0;

  async function handleLeft(e) {
    left = e.currentTarget.value;
    leftError = '';
    const token = ++leftToken;
    if (left === '') {
      right = '';
      rightError = '';
      return;
    }
    try {
      const out = await encode(left);
      if (token !== leftToken) return;
      right = out;
      rightError = '';
    } catch (err) {
      if (token !== leftToken) return;
      rightError = String(err?.message ?? err);
    }
  }

  async function handleRight(e) {
    right = e.currentTarget.value;
    rightError = '';
    const token = ++rightToken;
    if (right === '') {
      left = '';
      leftError = '';
      return;
    }
    try {
      const out = await decode(right);
      if (token !== rightToken) return;
      left = out;
      leftError = '';
    } catch (err) {
      if (token !== rightToken) return;
      leftError = String(err?.message ?? err);
    }
  }
</script>

<div class="codec">
  <div class="pane">
    <label for="codec-left">{leftLabel}</label>
    <textarea
      id="codec-left"
      value={left}
      oninput={handleLeft}
      placeholder={leftPlaceholder}
      rows="6"
    ></textarea>
    {#if leftError}
      <p class="error">{leftError}</p>
    {/if}
  </div>

  <div class="pane">
    <label for="codec-right">{rightLabel}</label>
    <textarea
      id="codec-right"
      value={right}
      oninput={handleRight}
      placeholder={rightPlaceholder}
      rows="6"
    ></textarea>
    {#if rightError}
      <p class="error">{rightError}</p>
    {/if}
  </div>
</div>

<style>
  .codec {
    display: flex;
    flex-wrap: wrap;
    gap: 1.5rem;
    width: 100%;
    max-width: 900px;
    margin: 1.5rem auto;
  }

  .pane {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    flex: 1 1 360px;
  }

  .pane label {
    font-size: 14px;
    color: var(--green);
    font-weight: 500;
  }

  .pane textarea {
    font-family: "IBM Plex Mono", monospace;
    font-size: 16px;
    color: #ffffff;
    background: #111111;
    border: 1px solid var(--green);
    border-radius: 8px;
    padding: 0.6rem 0.75rem;
    resize: vertical;
    word-break: break-all;
  }

  .pane .error {
    color: #ff5252;
    font-size: 14px;
    margin: 0;
  }
</style>
