<script lang="ts">
	import '@fontsource-variable/montserrat/index.css';
	import '@fontsource-variable/nunito/index.css';
	import favicon from '$lib/assets/favicon.ico';
	import '../app.css';
	import { metadata as meta } from '$lib/constants/misc';
	import { prefersReducedMotion } from '$lib/utils/inView';
	import Lenis from 'lenis';
	import 'lenis/dist/lenis.css';
	import { onMount } from 'svelte';
	import { afterNavigate, onNavigate } from '$app/navigation';

	let { children } = $props();

	let lenis: Lenis | undefined;

	// Smooth wheel scrolling across the site. Touch keeps the native feel.
	onMount(() => {
		if (prefersReducedMotion()) return;

		lenis = new Lenis({ autoRaf: true, lerp: 0.12, anchors: true });

		return () => lenis?.destroy();
	});

	// Pages fold into one another: the old page tips back and away while the next rises in.
	onNavigate((navigation) => {
		if (!document.startViewTransition || prefersReducedMotion()) return;

		if (navigation.from?.url.pathname === navigation.to?.url.pathname) return;

		return new Promise((resolve) => {
			document.startViewTransition(async () => {
				resolve();
				await navigation.complete;
			});
		});
	});

	// Lenis keeps its own scroll target; line it up with where the router left the page.
	afterNavigate(() => {
		lenis?.resize();
		lenis?.scrollTo(window.scrollY, { immediate: true, force: true });
	});
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	{#each Object.entries(meta) as [key, value]}
		{#if key === 'description'}
			<meta name="description" content={value} />
		{:else if key.startsWith('twitter:')}
			<meta name={key} content={value} />
		{:else}
			<meta property={key} content={value} />
		{/if}
	{/each}
</svelte:head>

{@render children()}
