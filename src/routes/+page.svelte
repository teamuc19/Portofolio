<svelte:options runes={false} />

<script>
	import { projects } from '$lib/data/projects';
	import ProjectCard from '$lib/components/ProjectCard.svelte';
</script>

<svelte:head>
	<title>Tea Mucmeraj | Portfolio</title>
	<meta name="description" content="Modern Svelte Developer Portfolio" />
</svelte:head>

<section class="hero">
	<h1>Tea Muçmeraj</h1>
	<p>Svelte Developer • Frontend • UI Design</p>
</section>

<section class="projects">
	<h2>My Projects</h2>

	<div class="grid">
		{#each projects as project}
			<ProjectCard {project} />
		{/each}
	</div>
</section>

<footer class="footer">
	<h2>Contact</h2>
	<p>Let’s work together</p>

	<a href="mailto:TeaMuc19@htl-shkoder.com">
		TeaMuc19@htl-shkoder.com
	</a>
</footer>