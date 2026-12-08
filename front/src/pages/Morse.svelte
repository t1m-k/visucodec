<script>
// @ts-nocheck

  import { getContext } from "svelte";
  import CodecPanel from "../lib/CodecPanel.svelte";
  const { wasm, loadPage } = getContext('context');

  async function encode(text) {
    const mod = await wasm;
    if (!mod.ccall('morse_encode_js', 'number', ['string'], [text])) {
      throw new Error('Unsupported character or output too long.');
    }
    return mod.UTF8ToString(mod._morse_out_js());
  }

  async function decode(text) {
    const mod = await wasm;
    if (!mod.ccall('morse_decode_js', 'number', ['string'], [text])) {
      throw new Error('Invalid morse code.');
    }
    return mod.UTF8ToString(mod._morse_out_js());
  }
</script>

<h1>Morse code</h1>

<p>
  A letter becomes a short rhythm of dots and dashes.
  Space separates symbols, a slash separates words.
</p>

<CodecPanel
  {encode}
  {decode}
  leftLabel="Text"
  rightLabel="Morse"
  leftPlaceholder="Hello world"
  rightPlaceholder=".... . .-.. .-.. --- / .-- --- .-. .-.. -.."
/>

<div class="actions">
  <button class="pill-button" onclick={() => loadPage('Home')}>Back</button>
</div>

<style>
  .actions {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 1rem;
  }

  .actions .pill-button {
    margin: 0.5rem 0 0;
  }
</style>
