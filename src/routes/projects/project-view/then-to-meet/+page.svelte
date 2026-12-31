<script lang="ts">
	import ProjectHeader from '$lib/components/ProjectHeader.svelte';
</script>

<ProjectHeader
	name="ThenToMeet"
	description="ThenToMeet is a scheduling platform I built with Svelte 5 and Firebase that finds the best meeting times for a whole group or any part of it."
	image="/screenshots/then-to-meet.webp"
	gameTags={['Scheduling', 'Time Management']}
	workTags={['Web Dev', 'Svelte', 'TypeScript', 'Firebase', 'Full Stack']}
/>

<div class="card variant-filled-primary overflow-hidden">
	<figure class="w-full aspect-video m-0">
		<img
			src="/screenshots/then-to-meet.webp"
			alt="A ThenToMeet event: the people who responded, a heatmap of when they're free, and the best time to meet"
		/>
	</figure>
	<p class="m-0 p-4 text-lg">
		Tired of peeking through large When2Meet events to find meeting times for subteams? No? I was,
		so I made ThenToMeet!
	</p>
</div>
<p>
	ThenToMeet is a scheduling platform. Create an event, share the link, and everyone marks when
	they're free. ThenToMeet then ranks the best times to meet, for the whole group or just part of
	it.
</p>
<p>
	It started in August 2024 as something much smaller. I was trying to schedule subteam meetings for
	<a href="/projects/project-view/echoes"><i>echoes</i></a>, a project course at Rochester Institute
	of Technology, and When2Meet couldn't show me when specific people overlapped. So I built a web
	app in TypeScript and Svelte 4 that read existing When2Meet polls and filtered them by subgroup.
</p>
<p>
	Back then, I didn't see the point of user accounts and a database when I could just parse a
	When2Meet page with RegEx. But, as the echoes project continued to grow long past my involvement,
    it became clear ThenToMeet 1.0 needed some proper revitalization. So, I rebuilt ThenToMeet to stand on its own, and
	the original class still uses it semester to semester.
</p>
<p>Highlights of the rebuild:</p>
<ul>
	<li>
		Rewrote the app with Svelte 5 and Firebase, adding user accounts, event creation, and responses
		that update live as people add their times.
	</li>
	<li>
		Ranks meeting times by who has to be there. People can be required, optional, or skipped, and
		teams can be saved as groups to see just their overlap.
	</li>
	<li>
		Plans meetings that repeat two or three times a week, and exports them to Google Calendar or any
		other calendar app.
	</li>
	<li>Still supports When2Meet.</li>
</ul>

<a
	href="https://www.then2meet.com/"
	class="btn variant-filled-primary w-full not-prose"
	target="_blank"
>
	<span><i class="fa-solid fa-link" aria-hidden="true"></i></span>
	<span>Open ThenToMeet</span>
</a>
