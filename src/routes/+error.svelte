<script lang="ts">
	import { page } from '$app/stores';

	$: notFound = $page.status === 404;
</script>

<svelte:head>
	<title>Lucas C. | {notFound ? 'Page Not Found' : 'Error'}</title>
</svelte:head>

<div class="flex flex-col items-center text-center space-y-8 py-12">
	<h1 class="h1 text-5xl sm:text-6xl font-bold">{notFound ? 'Page Not Found' : 'Oops!'}</h1>
	<p class="text-xl opacity-75">
		{notFound ? "There's nothing at this address." : 'Something went wrong. Please try again.'}
	</p>
	<a href="/projects" class="btn variant-filled-primary">See My Projects</a>
</div>
