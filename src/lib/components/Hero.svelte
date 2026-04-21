<svelte:options runes={false} />

<script>
	export let name = 'Tea Mucmeraj';
	export let role = 'Svelte Developer Student';
</script>

<section class="hero section">
	<div class="hero__content">
		<p class="eyebrow">Portfolio 2026</p>
		<h1>{name}</h1>
		<p class="hero__role">{role}</p>

		<p class="hero__text">
			I build fast and modern web interfaces using Svelte. My focus is clean design,
			practical usability and strong visual presentation.
		</p>

		<div class="hero__actions">
			<a class="btn btn--primary" href="#projects">View Projects</a>
			<a class="btn btn--ghost" href="#contact">Contact</a>
		</div>
	</div>

	<div class="hero__panel">
		<div class="hero__panel-inner">
			<div class="hero__chip">Svelte</div>
			<div class="hero__chip">Frontend</div>
			<div class="hero__chip">UI Design</div>
			<div class="hero__chip">Vercel</div>
		</div>
	</div>
</section>