<script lang="ts">
	import ProjectCard from '$lib/components/ProjectCard.svelte';
	import Seo from '$lib/components/Seo.svelte';
</script>

<Seo
	title="Projects"
	description="Games, web apps, and tools by Lucas Corey, including Heaven's Ascent, Unreal Engine's Horde dashboard, and ThenToMeet."
/>

<h1 class="text-center text-6xl h1 font-bold mb-12">My Work</h1>

<div class="grid sm:grid-cols-2 md:grid-cols-3 justify-items-center gap-8">
	<ProjectCard
		name="Heaven's Ascent"
		href="/projects/project-view/heavens-ascent"
		src="/cardImages/heavens-ascent.webp"
		gameTags={['Roguelite', 'Shooter', 'In Development']}
	    workTags={['Unity C#', 'DOTS / ECS', 'Tools', 'React', 'TypeScript']}
	/>
	<ProjectCard
		name="UE Horde"
		href="/projects/project-view/horde"
		src="/cardImages/horde.webp"
		gameTags={['Unreal Engine', 'CI/CD', 'DevOps']}
		workTags={['Web Dev', 'React', 'TypeScript', 'ASP.NET Core', 'C#']}
	/>
	<ProjectCard
		name="ThenToMeet"
		href="/projects/project-view/then-to-meet"
		src="/cardImages/then-to-meet.png"
		gameTags={['Scheduling', 'Time Management']}
		workTags={['Web Dev', 'Svelte', 'TypeScript', 'Firebase', 'Full Stack']}
	/>
	<ProjectCard
		name="Bat Bots"
		href="/projects/project-view/bat-bots"
		src="/cardImages/bat-bots.png"
		gameTags={['Arcade', 'Retro Shooter', 'Couch Co-op']}
		workTags={['Web Dev', 'Unity C#', 'Art']}
	/>
	<ProjectCard
		name="echoes"
		href="/projects/project-view/echoes"
		src="/cardImages/echoes.png"
		gameTags={['Community', 'Reflection', 'Connection']}
		workTags={['Web Dev', 'Svelte', 'JavaScript', 'VIP']}
	/>
	<ProjectCard
		name="Grim's Coffin"
		href="/projects/project-view/grims-coffin"
		src="/cardImages/grims-coffin.webp"
		gameTags={['Metroidvania', 'Themes of Grief']}
		workTags={['Unity C#', 'Game Dev', 'Pixel Art', 'Tech Art']}
	/>
</div>
