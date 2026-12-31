<script lang="ts">
	export let name: string;
	export let src: string;
	export let href: string;
	export let gameTags: string[];
	export let workTags: string[];
</script>

<a {href} class="card card-hover variant-outline-surface group w-full max-w-96 overflow-hidden">
	<div class="aspect-square overflow-hidden">
		<img
			{src}
			alt=""
			class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-150"
		/>
	</div>
	<div class="p-4">
		<h2 class="text-xl mb-2">{name}</h2>
		<ul class="flex flex-wrap gap-2 mb-2">
			{#each gameTags as tag}
				<li class="badge variant-filled-primary">{tag}</li>
			{/each}
		</ul>
		<ul class="flex flex-wrap gap-2">
			{#each workTags as tag}
				<li class="badge variant-filled-secondary">{tag}</li>
			{/each}
		</ul>
	</div>
</a>
