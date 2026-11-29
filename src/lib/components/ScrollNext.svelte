<script lang="ts">
	import { goto } from '$app/navigation';
	import { ArrowDown } from 'lucide-svelte';
	import { onMount } from 'svelte';

	// The last screen of a page. Scrolling through it fills the button;
	// reaching the bottom carries on to the next page.
	let { href, label, kicker }: { href: string; label: string; kicker: string } = $props();

	let zone: HTMLElement;

	let progress = $state(0);

	let leaving = $state(false);

	onMount(() => {
		let frame = 0;
		let timer = 0;

		// Only arms once the reader has seen the button part-filled, so landing
		// at the bottom of a fresh page never skips it.
		let armed = false;

		const measure = () => {
			frame = 0;
			const rect = zone.getBoundingClientRect();
			const travel = rect.height;
			const p = Math.min(1, Math.max(0, (window.innerHeight - rect.top) / travel));

			progress = p;

			if (p < 0.6) armed = true;

			// Hold at the bottom for a moment so a fast flick doesn't jump pages by accident.
			if (armed && p > 0.985 && !leaving && !timer) {
				timer = window.setTimeout(() => {
					timer = 0;

					if (progress > 0.985) {
						leaving = true;
						goto(href);
					}
				}, 320);
			}

			if (p <= 0.985 && timer) {
				clearTimeout(timer);
				timer = 0;
			}
		};

		const onScroll = () => {
			if (!frame) frame = requestAnimationFrame(measure);
		};

		measure();
		window.addEventListener('scroll', onScroll, { passive: true });
		window.addEventListener('resize', onScroll);

		return () => {
			cancelAnimationFrame(frame);
			clearTimeout(timer);
			window.removeEventListener('scroll', onScroll);
			window.removeEventListener('resize', onScroll);
		};
	});
</script>

<section
	bind:this={zone}
	class="next relative flex h-[90vh] min-h-[520px] flex-col items-center justify-center overflow-hidden"
	style="--p: {progress}"
>
	<div aria-hidden="true" class="glow pointer-events-none absolute inset-0"></div>

	<div class="relative flex flex-col items-center gap-8 px-4 text-center">
		<span aria-hidden="true" class="gem"></span>
		<p class="text-sm font-semibold uppercase text-pewter">{kicker}</p>

		<a {href} class="pill relative block overflow-hidden" aria-label={label}>
			<span aria-hidden="true" class="fill absolute inset-0"></span>
			<span class="label relative flex items-center gap-3">
				{label}
				<ArrowDown class="size-5 arrow" />
			</span>
		</a>

		<p class="text-xs text-cream/40" aria-live="polite">
			{leaving ? 'Opening' : 'Keep scrolling'}
		</p>
	</div>
</section>

<style>
	.glow {
		background: radial-gradient(
			ellipse 60% 45% at 50% 55%,
			hsl(33.3 39.3% 95.1% / calc(var(--p) * 0.09)),
			transparent 70%
		);
	}

	.gem {
		width: 18px;
		height: 18px;
		border: 2px solid var(--color-cream);
		rotate: calc(45deg + var(--p) * 180deg);
		scale: calc(0.8 + var(--p) * 0.5);
		background: hsl(33.3 39.3% 95.1% / var(--p));
		box-shadow: 0 0 calc(var(--p) * 22px) hsl(33.3 39.3% 95.1% / 0.55);
	}

	.pill {
		min-width: min(320px, 80vw);
		padding: 18px 28px;
		border: 1px solid hsl(33.3 39.3% 95.1% / 0.6);
		color: var(--color-cream);
		font-size: 1.125rem;
		box-shadow: 0 10px 30px -10px rgb(0 0 0 / 0.7);
	}

	.fill {
		background: var(--color-cream);
		transform-origin: left;
		transform: scaleX(var(--p));
	}

	/* The text flips to dark where the fill has passed under it. */
	.label {
		justify-content: center;
		mix-blend-mode: difference;
	}

	.label :global(.arrow) {
		rotate: calc(var(--p) * -90deg);
	}
</style>
