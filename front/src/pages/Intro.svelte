<script>
  import { getContext } from "svelte";
  const { loadPage } = getContext('context');
</script>

<h1>About the project</h1>

<p>
  Every message that reaches you is a story that survived a journey.
  VisuCodec lets you follow that journey with your own eyes.
</p>

<p>
  Here you can learn how information is encoded, protect that knowledge from noise,
  and see every idea come alive on screen — clear, visual, and hands-on.
</p>

<p>
  We start with the classic Morse code, move through the ideas of Fano and Shannon,
  and finish with modern coding theory, such as LDPC codes.
  Step by step, you go from a simple to the codes that keep our world connected.
</p>

<p>
  The project is only at its beginning, and that is the best part:
  there is still so much left to explore.
</p>

<h2 class="section">Encryption, compression, coding</h2>

<p>
  Three words that sound alike but solve different problems.
  Here is the simplest way to tell them apart.
</p>

<div class="cards">
  <section class="card">
    <h2>Encryption</h2>
    <p class="goal">Hide the information.</p>
    <p>
      The meaning is deliberately concealed.
      To anyone without the right knowledge, the message looks like noise;
      with it, the message returns exactly as it was.
      Unlike coding, the point is not to reformat the data
      but to keep it away from the wrong hands.
    </p>
    <code>cat → fdw</code>
  </section>

  <section class="card">
    <h2>Compression</h2>
    <p class="goal">Take less space.</p>
    <p>
      The same content, stored or sent in fewer bits.
      Lossy compression throws away what is not critical to perception.
      Lossless compression keeps everything and restores it perfectly,
      bit for bit, with no loss of meaning at all.
    </p>
    <code>aaaaabbb → 5a3b</code>
  </section>

  <section class="card">
    <h2>Coding</h2>
    <p class="goal">Change the form, keep the meaning.</p>
    <p>
      Encoding is reversible by everyone — no key needed.
      It rewrites information into another representation,
      and anyone with the same rules can read it back.
      And here is the quiet twist: lossless compression
      is also a form of coding.
    </p>
    <code>cat → 01100011 01100001 01110100</code>
  </section>
</div>

<p class="bridge">
  So encryption hides, compression shrinks, and coding rewrites.
  Lossless compression lives on both sides of the line:
  it is coding that also happens to shrink.
</p>

<h2 class="section">Why do we need coding?</h2>

<p>
  Picture a satellite photographing the stars and sending the image down.
  Everything between the camera and your screen is a channel,
  and every channel imposes its own rules.
  Coding is how the picture survives the trip.
</p>

<p>
  A channel is rarely generous. It has a limited rate, it adds noise,
  and it does not care whether the bits it carries mean anything.
  Left alone, raw measurements arrive either too slowly, too damaged,
  or in a language the receiver cannot read.
  Coding is the set of decisions that makes the journey possible anyway.
</p>

<div class="cards">
  <section class="card">
    <h2>Agreeing on meaning</h2>
    <p class="goal">Both sides must speak the same language.</p>
    <p>
      A satellite and a ground station cannot negotiate on the fly.
      The code is a contract fixed in advance: this pattern means this value,
      this header names this image, this marker ends the frame.
      Break the contract and the data arrives, but says nothing.
    </p>
    <code>header | payload | checksum</code>
  </section>

  <section class="card">
    <h2>Living on a tight budget</h2>
    <p class="goal">Bandwidth and power are scarce in orbit.</p>
    <p>
      A satellite has limited power and a short window above the station.
      Fewer bits mean faster downlink and less energy spent.
      A compact code lets more images fit into the same pass over the horizon.
    </p>
    <code>image → fewer bits → same picture</code>
  </section>

  <section class="card">
    <h2>Surviving the atmosphere</h2>
    <p class="goal">The signal arrives damaged.</p>
    <p>
      Over thousands of kilometres the signal weakens and picks up noise.
      Bits flip. Some codes add redundancy so the station can detect
      a corrupted frame and correct it, instead of losing the whole image.
    </p>
    <code>10110 → 101?? → 10110</code>
  </section>
</div>

<p>
  These three demands pull in different directions.
  A compact code saves bandwidth but leaves less room for protection;
  a robust code survives noise but spends bits on redundancy.
  Good engineering is the art of choosing where on that scale
  a particular mission can afford to stand.
</p>

<p>
  The same reasoning appears far beyond orbit.
  A photo on your phone, a message on the network, a file on disk —
  each is encoded, compressed and protected before it reaches you.
  The satellite story is simply the clearest place to see the trade-offs at work.
</p>

<p class="bridge">
  The picture is only as good as its journey.
  Coding turns a fragile signal into information that arrives intact —
  and that is the whole point of everything that follows.
</p>

<div class="actions">
  <button class="pill-button" onclick={() => loadPage('Home')}>Back</button>
  <button class="pill-button" onclick={() => loadPage('Morse')}>Lesson 1</button>
</div>

<style>
  h2.section {
    font-size: clamp(22px, 2.2vw, 34px);
    font-weight: 200;
    text-align: center;
    margin: 2.5rem auto 1rem;
  }

  .cards {
    display: flex;
    flex-wrap: wrap;
    align-items: stretch;
    justify-content: center;
    gap: 1.5rem;
    margin: 2rem auto;
    max-width: 1100px;
  }

  .card h2 {
    font-size: 24px;
    font-weight: 300;
    color: #ffffff;
    margin: 0 0 0.5rem;
  }

  .card .goal {
    font-size: 16px;
    font-weight: 500;
    color: var(--green);
    margin-bottom: 1rem;
  }

  .card p {
    max-width: none;
    font-size: 16px;
    margin-bottom: 1rem;
  }

  .card code {
    margin-top: auto;
    display: block;
    font-size: 12px;
    padding: 0.4rem 0.5rem;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .bridge {
    margin-top: 1rem;
  }

  .actions {
    display: flex;
    justify-content: center;
    gap: 1rem;
  }

  .actions .pill-button {
    margin: 1.5rem 0 0;
  }
</style>
