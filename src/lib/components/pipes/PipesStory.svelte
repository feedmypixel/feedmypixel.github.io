<script lang="ts">
  import { pipesChromeUrl, pipesFirefoxUrl, pipesSourceUrl } from '#lib/config.js'
  import { framed } from '#lib/data/pipes.js'
  import Carousel from '../Carousel.svelte'
  import ExternalLink from '../ExternalLink.svelte'
  import BuildStory from '../product/BuildStory.svelte'
  import Button from '../Button.svelte'
  import HeadingLink from '../HeadingLink.svelte'
</script>

<BuildStory
  heading="How and why I built Pipes, with Claude"
  sections={[
    { id: 'why', label: 'Why I built it' },
    { id: 'how', label: "How it's built" },
    { id: 'claude', label: 'Built with Claude' },
    { id: 'try', label: 'Try it' },
    { id: 'thanks', label: 'Thanks' }
  ]}
>
  {#snippet stack()}
    <div>
      <dt>Extension</dt>
      <dd>
        <ExternalLink href="https://svelte.dev">Svelte 5</ExternalLink>,
        <ExternalLink href="https://www.typescriptlang.org">TypeScript</ExternalLink>,
        <ExternalLink
          href="https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3"
        >
          Manifest V3
        </ExternalLink>
      </dd>
    </div>
    <div>
      <dt>Build</dt>
      <dd>
        <ExternalLink href="https://vite.dev">Vite</ExternalLink>,
        <ExternalLink href="https://crxjs.dev">crxjs</ExternalLink>
      </dd>
    </div>
    <div>
      <dt>Stores</dt>
      <dd>
        <ExternalLink href={pipesChromeUrl}>Chrome Web Store</ExternalLink>,
        <ExternalLink href={pipesFirefoxUrl}>Firefox Add-ons</ExternalLink>
      </dd>
    </div>
    <div>
      <dt>Source</dt>
      <dd><ExternalLink href={pipesSourceUrl}>GitHub</ExternalLink>, public for reference</dd>
    </div>
    <div>
      <dt>Built with</dt>
      <dd>
        <ExternalLink href="https://claude.ai/design">Claude Design</ExternalLink>,
        <ExternalLink href="https://claude.com/product/claude-code">Claude Code</ExternalLink>
      </dd>
    </div>
  {/snippet}

  <HeadingLink level={3} size="xl" id="why" text="Why I built it" />
  <p>
    I use <ExternalLink href="https://about.gitlab.com">GitLab</ExternalLink> at work and
    <ExternalLink href="https://github.com">GitHub</ExternalLink> for my own projects. GitHub shows me
    GitHub and GitLab shows me GitLab. I wanted one place to keep an eye on both.
  </p>
  <p>
    So that's Pipes: one eye on all your CI. Add as many GitHub and GitLab repos as you like and see
    how main, your pull requests (PRs) and your merge requests (MRs) are doing. You can see your
    teammates work too and get alerted when main fails and who broke it.
  </p>

  <HeadingLink level={3} size="xl" id="how" text="How it's built" />
  <p>
    The browser is where I am a lot when I'm making applications, so something on the side that I
    can easily read out of the corner of my eye felt ideal. I had always wanted to build a browser
    extension as I use them a lot, so this ticked all the boxes.
  </p>
  <p>
    Then the stack: <ExternalLink href="https://svelte.dev">Svelte 5</ExternalLink>,
    <ExternalLink href="https://www.typescriptlang.org">TypeScript</ExternalLink>,
    <ExternalLink href="https://vite.dev">Vite</ExternalLink> and the
    <ExternalLink href="https://crxjs.dev">crxjs</ExternalLink> plugin on
    <ExternalLink href="https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3">
      Manifest V3
    </ExternalLink>, with Chrome and Firefox from one codebase
  </p>
  <p>
    The tricky part was keeping watch. Chrome stops an extension's background code after about 30
    seconds if it has nothing to do. So Pipes saves what it knows, sets an alarm and wakes up to
    check again.
  </p>

  <div class="framed">
    <Carousel items={framed} label="Pipes store screenshots">
      {#snippet slide(shot)}
        <div class="card" style:aspect-ratio="{shot.width} / {shot.height}">
          <img
            src={shot.src}
            alt={shot.alt}
            width={shot.width}
            height={shot.height}
            loading="lazy"
            decoding="async"
          />
        </div>
      {/snippet}
    </Carousel>
  </div>

  <HeadingLink level={3} size="xl" id="claude" text="Built with Claude" />
  <p>
    Requirements first, a task list with <ExternalLink
      href="https://github.com/snarktank/ai-dev-tasks"
    >
      ai-dev-tasks
    </ExternalLink>, a design pass in <ExternalLink href="https://claude.ai/design">
      Claude Design
    </ExternalLink>, then the build in <ExternalLink href="https://claude.com/product/claude-code">
      Claude Code
    </ExternalLink> with <ExternalLink href="https://github.com/feedmypixel/principles">
      my own skills
    </ExternalLink>
  </p>

  <HeadingLink level={3} size="xl" id="try" text="Try it" />
  <p>
    I use it daily. It's incredibly useful, especially when working with multiple repositories and
    multiple developers.
  </p>
  <p>There's no server and no tracking. Your tokens stay in your browser.</p>
  <div class="actions">
    <Button variant="solid" external href={pipesChromeUrl}>Chrome Web Store</Button>
    <Button variant="ghost" external href={pipesFirefoxUrl}>Firefox Add-ons</Button>
  </div>

  <HeadingLink level={3} size="xl" id="thanks" text="Thanks" />
  <ul class="thanks">
    <li><ExternalLink href="https://svelte.dev">Svelte</ExternalLink></li>
    <li><ExternalLink href="https://crxjs.dev">crxjs</ExternalLink></li>
    <li>
      <ExternalLink href="https://claude.com">Claude</ExternalLink> by
      <ExternalLink href="https://www.anthropic.com">Anthropic</ExternalLink>
    </li>
    <li>
      <ExternalLink href="https://github.com/snarktank">Ryan Carson</ExternalLink> for
      <ExternalLink href="https://github.com/snarktank/ai-dev-tasks">ai-dev-tasks</ExternalLink>
    </li>
  </ul>
</BuildStory>

<style>
  .framed {
    margin-top: var(--space-6);
  }

  .card {
    flex: 1;
    overflow: hidden;
    background: var(--surface-inset);
    border: 1px solid var(--border-default);
    border-radius: var(--radius-lg);
  }

  .card img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
  }
</style>
