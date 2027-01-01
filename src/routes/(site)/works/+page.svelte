<script lang="ts">
	let { data } = $props();
</script>

<svelte:head>
	<title>works - Alex Rennie</title>
</svelte:head>

<h1>selected works</h1>

<div class="my-8 flex flex-col">
	{#each data.works as work, i (work.slug)}
		<div class="flex gap-8 lg:gap-16">
			<div class="flex min-w-12 flex-col items-center gap-0.5">
				{#if i > 0}
					{#if new Date(work.date).getFullYear() != new Date(data.works[i - 1].date).getFullYear()}
						<h3>{new Date(work.date).getFullYear()}</h3>
					{:else}
						<h3>&#8226;</h3>
					{/if}
				{:else}
					<h3>{new Date(work.date).getFullYear()}</h3>
				{/if}
				{#if i != data.works.length - 1}
					<div class="w-0 grow rounded-full border"></div>
				{/if}
			</div>
			<div class="flex flex-col gap-1 pb-4">
				{#if work.page}
					<a href="/works/{work.slug}" rel="external" class="">
						<h3 class="leading-6 transition hover:translate-x-1">
							{work.title}
						</h3>
					</a>
				{:else}
					<h3 class="leading-6">
						{work.title}
					</h3>
				{/if}
				{#if work.caption}
					<p class="ml-3 text-left text-sm leading-4 italic">{work.caption}</p>
				{/if}
				<div class="ml-3 flex flex-wrap gap-x-4">
					<p class="text-left text-sm leading-4">{work.instrumentation}</p>
					<p class="text-left text-sm leading-4">/</p>
					<p class="text-left text-sm leading-4">{work.duration}</p>
				</div>
			</div>
		</div>
	{/each}
</div>
