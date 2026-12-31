<script lang="ts">
	import ProjectHeader from '$lib/components/ProjectHeader.svelte';
</script>

<ProjectHeader
	name="UE Horde"
	description="My work on the dashboard for Horde, Unreal Engine's CI platform, as an engine programmer intern at Epic Games."
	image="/cardImages/horde.webp"
	gameTags={['Unreal Engine', 'CI/CD', 'DevOps']}
	workTags={['Web Dev', 'React', 'TypeScript', 'ASP.NET Core', 'C#']}
/>

<div class="card variant-filled-primary overflow-hidden">
	<figure class="w-full aspect-video m-0">
		<!-- A picture downloads only the GIF it shows; both are around 2 MB. -->
		<picture>
			<source media="(min-width: 640px)" srcset="/screenshots/gauge.gif" />
			<img
				class="w-full"
				src="/screenshots/gauge_m.gif"
				alt="The build temperature gauge sweeping from green through yellow to red"
			/>
		</picture>
	</figure>
	<p class="m-0 p-4 text-lg">
		While I cannot show much of Horde itself due to NDA, I can share some of my contributions to the
		project as a whole. If you wish to read more about Horde before continuing here, check out
		<a href="https://dev.epicgames.com/documentation/en-us/unreal-engine/horde-in-unreal-engine"
			>the documentation</a
		>.
	</p>
</div>
<p>
	During the summer of 2025, I worked at Epic Games as an "Engine Programmer Intern" on the Horde
	team (a misleading title, I know). The average user interacts with Horde through the Horde
	Dashboard, a web application built with React and TypeScript. This is where I spent most of my
	time during the internship; however, I also got a good taste for server work.
</p>
<p>My primary contributions to Horde were the following:</p>
<ul>
	<li>
		Worked closely with stakeholders to identify their needs, and owned and developed a new build
		temperature gauge feature to indicate the stability of projects. This feature is depicted above.
		It's a simple interface with a lot of complexity under the hood, as it required a new server
		endpoint (ASP.NET Core) accompanied by a backend plugin system for per-project configuration and
		easy extension.
	</li>
	<li>
		Proactively led a cleanup effort to improve React and TypeScript code organization and
		documentation, standardize practices across the project, and streamline developer onboarding.
		This involved scanning the codebase for inconsistencies, drafting a proposal for improvements,
		and creating a Jira epic alongside tickets to document the work.
	</li>
</ul>

<p>As I cannot link to Horde, here's a bonus pic showcasing a tooltip!</p>
<img
	src="/screenshots/gauge.webp"
	alt="The build temperature gauge at 22.3 degrees, with a tooltip on its yellow section"
	loading="lazy"
/>
