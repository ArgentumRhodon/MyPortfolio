<script lang="ts">
	import { page } from '$app/stores';

	export let title: string;
	export let description: string;
	/** Path of the link preview image, from the site root. */
	export let image: string = '/lucas_home.png';
</script>

<svelte:head>
	<title>Lucas C. | {title}</title>
	<meta name="description" content={description} />
	<meta property="og:type" content="website" />
	<meta property="og:title" content="Lucas C. | {title}" />
	<meta property="og:description" content={description} />
	<meta property="og:image" content="{$page.url.origin}{image}" />
</svelte:head>
