<script lang="ts">
	import Seo from '$lib/components/Seo.svelte';

	export let name: string;
	export let description: string;
	export let image: string;
	export let gameTags: string[];
	export let workTags: string[];
</script>

<Seo title={name} {description} {image} />

<!-- not-prose keeps the page's article styles from shifting the text inside the badges -->
<div class="not-prose mb-12 space-y-2">
	<h1 class="text-center text-5xl sm:text-6xl h1 font-bold !mb-4 text-token">
		<slot>{name}</slot>
	</h1>
	<ul class="flex flex-wrap gap-2 justify-center">
		{#each gameTags as tag}
			<li class="badge variant-filled-primary">{tag}</li>
		{/each}
	</ul>
	<ul class="flex flex-wrap gap-2 justify-center">
		{#each workTags as tag}
			<li class="badge variant-filled-secondary">{tag}</li>
		{/each}
	</ul>
</div>
