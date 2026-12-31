<script lang="ts">
	import ProjectHeader from '$lib/components/ProjectHeader.svelte';
</script>

<ProjectHeader
	name="Heaven's Ascent"
	description="My work as a gameplay programmer on Heaven's Ascent: a 10,000-enemy horde system, a visual scripting tool, and a telemetry dashboard."
	image="/screenshots/heavens-ascent.webp"
	gameTags={['Roguelite', 'Shooter', 'In Development']}
	workTags={['Unity C#', 'DOTS / ECS', 'Tools', 'React', 'TypeScript']}
/>

<div class="card variant-filled-primary overflow-hidden">
	<figure class="w-full aspect-video m-0">
		<img
			src="/screenshots/heavens-ascent.webp"
			alt="The Heaven's Ascent title screen: the game's name between two pairs of wings, over cracked stone"
		/>
	</figure>
	<p class="m-0 p-4 text-lg">
		<i>Heaven's Ascent</i> is an upcoming game that throws thousands of enemies at you at once. I've
		been a contract game developer on the (very small) team since February 2026.
	</p>
</div>
<p>
	My work spans the game itself, the tools our designers use to build it, and the web services that
	tell us how it's playing and performing.
</p>
<p>My greatest contributions:</p>
<ul>
	<li>
		<strong>Horde system.</strong> Built with Unity DOTS (Burst, Jobs, and ECS) to handle movement and
		crowd behavior. It supports 10,000 enemies at 80+ fps that chase, surround, and pile up to reach
		the player.
	</li>
	<li>
		<strong>Visual scripting tool.</strong> A designer-friendly, node-based tool made in Unity's Graph
		Toolkit. It compiles reusable triggers, targeting rules, and actions into runtime data, and powers
		45+ weapon, enemy, and boss behaviors.
	</li>
	<li>
		<strong>Telemetry server and dashboard.</strong> Created with TypeScript, React, and Cloudflare Workers
		to collect per-second gameplay and performance data, helping the team tune combat and diagnose slowdowns
		across builds.
	</li>
</ul>
