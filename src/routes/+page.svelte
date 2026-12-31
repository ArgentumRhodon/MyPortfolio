<script lang="ts">
	import { Avatar } from '@skeletonlabs/skeleton';
	import Seo from '$lib/components/Seo.svelte';
</script>

<Seo
	title="Home"
	description="Lucas Corey is a software engineer working in games and on the web with Unity, C#, TypeScript, React, and Svelte."
/>

<header class="flex flex-col-reverse md:flex-row md:items-center justify-between gap-8">
	<div class="max-w-2xl space-y-8">
		<h1 class="h1 text-7xl">Hi, I'm Lucas.</h1>
		<p class="text-2xl opacity-75">
			I'm a software engineer working in games and on the web. Right now, I'm a gameplay programmer
			on <a href="/projects/project-view/heavens-ascent" class="italic underline">Heaven's Ascent</a
			>.
		</p>
		<a href="/resume.pdf" download="Corey_L_Resume.pdf" class="btn variant-filled-primary">
			<i class="fa-solid fa-download" aria-hidden="true"></i>
			<span>Download Resume</span>
		</a>
	</div>
	<Avatar
		class="w-32 md:min-w-[400px] shadow-2xl"
		src="/lucas_home.png"
		alt="Lucas Corey"
		rounded="rounded-token"
	/>
</header>

<main>
	<div class="grid grid-cols-1 md:grid-cols-3 gap-4 lg:gap-8 mt-12">
		<div class="card variant-outline-surface p-4 md:p-8 space-y-4">
			<i class="fa-solid fa-star text-3xl" aria-hidden="true"></i>
			<h2 class="h3">Fun</h2>
			<p class="opacity-75">
				When developers have fun creating a product, it often reflects in the quality of what's
				produced. Work hard and work smart, but remember to leave room for fun.
			</p>
		</div>
		<div class="card variant-outline-surface p-4 md:p-8 space-y-4">
			<i class="fa-solid fa-comments text-3xl" aria-hidden="true"></i>
			<h2 class="h3">Communication</h2>
			<p class="opacity-75">
				It's a tale as old as time, but communication is key. Whether it's feedback, a schedule
				notice, or a deadline issue, be prompt, clear, and honest.
			</p>
		</div>
		<div class="card variant-outline-surface p-4 md:p-8 space-y-4">
			<i class="fa-solid fa-pencil text-3xl" aria-hidden="true"></i>
			<h2 class="h3">Learning</h2>
			<p class="opacity-75">
				"If everything you try works, you aren't trying hard enough." - Gordon Moore
			</p>
			<p class="opacity-75">Never stop learning; the tech industry won't wait up.</p>
		</div>
	</div>

	<div class="flex items-center my-12">
		<hr class="flex-grow" />
		<h2 class="text-center text-4xl h1 mx-4">About Me</h2>
		<hr class="flex-grow" />
	</div>

	<section class="mx-auto md:text-xl space-y-8">
		<header class="flex flex-col lg:flex-row items-center justify-between gap-8">
			<div class="space-y-8 *:opacity-75">
				<p>
					I received my Master of Science in Game Design and Development from Rochester Institute of
					Technology in May 2025. At RIT, I specialized in gameplay programming, web development,
					and pixel art, working on many projects ranging from small prototypes to polished vertical
					slices.
				</p>

				<p>
					Since then, I've built developer tools as an intern on the
					<a href="/projects/project-view/horde" class="underline">Horde</a> team at Epic Games, and
					joined
					<a href="/projects/project-view/heavens-ascent" class="italic underline"
						>Heaven's Ascent</a
					>
					as a contract gameplay programmer.
				</p>

				<p>
					Most of my experience has been in small cross-functional teams following scrum-like
					processes while prioritizing agile principles. One of those many teams evolved into what
					is now Yesteryear Games, an indie game studio I co-founded with a few of my classmates. In
					the summer of 2024, we released our first game, <a
						href="/projects/project-view/bat-bots"
						class="italic underline">Bat Bots</a
					>, for free on Steam.
				</p>

				<p>
					While my degree is in games, I have a strong passion for front-end web development. I have
					experience with frameworks like Svelte and React, which I typically use alongside
					TypeScript for scripting and Tailwind for styling. I also have some experience with
					backend technologies using Node.js and C#, including Firebase, MongoDB, Redis, and Docker.
				</p>

				<p>
					To learn more about the things I've worked on, check out <a
						href="/projects"
						class="underline">my projects</a
					> or download my resume.
				</p>
			</div>
		</header>
	</section>
</main>
