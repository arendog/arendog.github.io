<script lang="ts">
	import { onMount } from 'svelte';
	import contours from '#lib/assets/logo-contours.json';

	function toPath(phase: number) {
		return contours
			.map((points) => {
				const coords = points.map(({ x, y }) => {
					phase += 0.2;
					return `${(x + Math.cos(phase) * 0.6).toFixed(1)} ${(y + Math.sin(phase) * 0.6).toFixed(1)}`;
				});
				return `M${coords.join('L')}Z`;
			})
			.join('');
	}

	let d = $state(toPath(0));

	onMount(() => {
		let frame = requestAnimationFrame(function tick(ms) {
			d = toPath(ms * 0.0024); // same speed as 0.04 per frame at 60fps
			frame = requestAnimationFrame(tick);
		});
		return () => cancelAnimationFrame(frame);
	});
</script>

<svelte:head>
	<title>Alex Rennie - composer</title>
</svelte:head>

<div class="flex min-h-screen min-w-screen flex-col items-center justify-center gap-12">
	<svg width="330" height="80" viewBox="0 0 330 80" role="img" aria-label="Alex Rennie Composer">
		<path {d} />
	</svg>
	<img
		alt="placeholder"
		class="w-150 rounded-lg drop-shadow-lg"
		src="https://upload.wikimedia.org/wikipedia/commons/f/f8/Pure_Data_with_many_patches_open_%28showing_netpd_project%29.png?utm_source=en.wikipedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled"
	/>
	<h2 class="mb-8 text-3xl">
		<a title="Set language to English" rel="external" href="/about"> Enter </a>
		/
		<!-- <a title="Set language to French" rel="external" href="/about"> --> Entrez <!-- </a> -->
		/
		<!-- <a title="Set language to German" rel="external" href="/about"> --> Weiter <!-- </a> -->
	</h2>
</div>
