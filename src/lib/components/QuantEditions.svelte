<script lang="ts">
  import { quantEditions } from '$lib/packt';
</script>

<nav aria-label="AI Quant Trading with Python · English editions" class="flex flex-wrap gap-2 text-sm">
  {#each quantEditions as edition}
    <a href={edition.href} class="rounded-lg border border-border px-4 py-2 font-medium hover:bg-muted focus-visible:underline">{edition.label} ↗</a>
  {/each}
</nav>
