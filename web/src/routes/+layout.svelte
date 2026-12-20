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

<header class="mh-header has-project">
  <div class="mh-bar">
    <div class="mh-brand">
      <a class="mh-wordmark" href="https://mooofna.github.io/">Maurice Heide</a>
      <span class="mh-sep" aria-hidden="true">/</span>
      <a class="mh-project" href={resolve('/')} aria-label="Singapore Urban Heat, explorer home">
        Singapore Urban Heat
      </a>
    </div>
    <nav class="mh-nav" aria-label="Main">
      {#each links as link (link.href)}
        <a href={link.href} aria-current={current(link.route) ? 'page' : undefined}>{link.label}</a>
      {/each}
      <a href="https://github.com/mooofna/singapore-urban-heat">Code</a>
      <ThemeToggle />
    </nav>
  </div>
</header>

<main>
  {@render children()}
</main>

<style>
  main {
    min-height: calc(100dvh - 55px);
  }
</style>
