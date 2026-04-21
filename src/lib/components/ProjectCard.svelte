<svelte:options runes={false} />

<script>
	export let project;
</script>

<a href={project.url} target="_blank" class="card">
	<div class="image">
		<img src={project.image} alt={project.name} loading="lazy" />
		<div class="overlay">
			<span>View Project →</span>
		</div>
	</div>

	<div class="content">
		<h3>{project.name}</h3>
		<p>{project.description}</p>
	</div>
</a>