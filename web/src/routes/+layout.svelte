<script lang="ts">
  import '../app.css';
  import 'katex/dist/katex.min.css';
  import { resolve } from '$app/paths';
  import { page } from '$app/state';
  import ThemeToggle from '#lib/components/ThemeToggle.svelte';

  let { children } = $props();

  const links = [
    { href: resolve('/'), route: '/', label: 'Explorer' },
    { href: resolve('/areas'), route: '/areas', label: 'Areas' },
    { href: resolve('/models'), route: '/models', label: 'Models' },
    { href: resolve('/methods'), route: '/methods', label: 'Methods' },
    { href: resolve('/data'), route: '/data', label: 'Data' },
    { href: resolve('/about'), route: '/about', label: 'About' }
  ];

  const current = (route: string) => page.route.id === route;
</script>

<svelte:head>
  <title>Singapore Urban Heat Explorer</title>
  <meta
    name="description"
    content="Surface urban heat in Singapore from every clear Landsat 8 and 9 scene since 2013: maps, trends and spatial regression on urban form."
  />
</svelte:head>

<header class="bar">
  <div class="brand-group">
    <a class="wordmark" href="https://mooofna.github.io/">Maurice Heide</a>
    <span class="sep" aria-hidden="true">/</span>
    <a class="project-name" href={resolve('/')} aria-label="Singapore Urban Heat, explorer home">
      Singapore Urban Heat
    </a>
  </div>
  <nav aria-label="Main">
    {#each links as link (link.href)}
      <a href={link.href} aria-current={current(link.route) ? 'page' : undefined}>{link.label}</a>
    {/each}
    <a href="https://github.com/mooofna/singapore-urban-heat">Code</a>
    <ThemeToggle />
  </nav>
</header>

<main>
  {@render children()}
</main>

<style>
  .bar {
    position: sticky;
    top: 0;
    z-index: 50;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    min-height: var(--header-height, 54px);
    padding: 0 var(--header-gutter, clamp(1rem, 2.5vw, 1.75rem));
    background: var(--bg);
    color: var(--text);
    border-bottom: 1px solid var(--border);
  }

  .brand-group {
    display: flex;
    align-items: baseline;
    gap: 0.65rem;
    min-width: 0;
  }

  .wordmark {
    font-family: var(--font-sans);
    font-size: 0.84375rem;
    font-weight: 500;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--muted);
    text-decoration: none;
    white-space: nowrap;
    transition: color 160ms ease;
    view-transition-name: site-wordmark;
  }

  .wordmark:hover {
    color: var(--text);
  }

  .sep {
    color: var(--border-strong);
    font-size: var(--header-link-size, 0.90625rem);
    user-select: none;
  }

  .project-name {
    font-family: var(--font-serif);
    font-size: 1.06rem;
    font-weight: 500;
    color: var(--text);
    text-decoration: none;
    white-space: nowrap;
    letter-spacing: -0.01em;
  }

  .project-name:hover {
    color: var(--accent);
  }

  nav {
    display: flex;
    align-items: center;
    gap: var(--header-nav-gap, clamp(0.9rem, 0.55rem + 1.2vw, 1.65rem));
    overflow-x: auto;
    scrollbar-width: none;
  }

  nav a {
    font-family: var(--font-sans);
    color: var(--fg-secondary);
    text-decoration: none;
    font-size: var(--header-link-size, 0.90625rem);
    font-weight: 400;
    letter-spacing: -0.01em;
    white-space: nowrap;
    padding: 0.25rem 0;
    transition: color 160ms ease;
  }

  nav a:hover {
    color: var(--text);
    text-decoration-line: underline;
    text-decoration-thickness: 1px;
    text-underline-offset: 0.22em;
    text-decoration-color: color-mix(in srgb, var(--accent) 55%, transparent);
  }

  nav a[aria-current='page'] {
    color: var(--text);
    text-decoration-line: underline;
    text-decoration-thickness: 1px;
    text-underline-offset: 0.22em;
    text-decoration-color: var(--accent);
  }

  main {
    min-height: calc(100dvh - var(--bar-height));
  }

  @media (max-width: 860px) {
    .bar {
      flex-wrap: wrap;
      padding-block: 0.45rem;
      gap: 0.3rem 1rem;
    }

    nav {
      width: 100%;
    }
  }
</style>
