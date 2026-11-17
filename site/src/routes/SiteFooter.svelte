<script lang="ts">
  import GithubIcon from "$lib/icons/GithubIcon.svelte";
</script>

<footer>
  <a href="https://github.com/Zumurrud/riva" target="_blank"><GithubIcon /></a>
  <span>Site version 0.99</span>
  <span>Data last updated: 2026-11-17 (Thunder in the Azure Dream on global)</span>
</footer>

<style>
  footer {
    background-color: var(--color-lighterbg);
    color: #a9a9a9;
    font-size: 1rem;
    line-height: 1rem;

    display: flex;
    align-items: center;
    justify-content: center;
    gap: 2em;
    padding: 12px 23px;
    margin-top: 100px;
    margin-bottom: 0;
  }

  a {
    color: inherit;
  }
  a:hover {
    color: #fff;
  }

  a :global(svg) {
    font-size: 2em;
  }
</style>
