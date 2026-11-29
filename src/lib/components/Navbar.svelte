<script lang="ts">
	import { nav } from '$lib/constants/misc';
	import { page } from '$app/state';
	import { onMount } from 'svelte';

	// Shown at the top, at the bottom and while scrolling up; out of the way while reading down.
	// 'idle' means no animation has run yet, so the first paint never plays one.
	let mode = $state<'idle' | 'on' | 'off'>('idle');

	const setShown = (show: boolean) => {
		if (show && mode !== 'off') return;

		if (!show && mode === 'off') return;

		mode = show ? 'on' : 'off';
	};

	onMount(() => {
		let last = scrollY;

		let frame = 0;

		const check = () => {
			frame = 0;
			const y = scrollY;
			const atTop = y < 80;
			const atBottom = y + innerHeight >= document.documentElement.scrollHeight - 80;
			const delta = y - last;

			if (atTop || atBottom) {
				setShown(true);
				last = y;

				return;
			}

			if (Math.abs(delta) < 8) return;

			setShown(delta < 0);
			last = y;
		};

		const onScroll = () => {
			if (!frame) frame = requestAnimationFrame(check);
		};

		addEventListener('scroll', onScroll, { passive: true });

		return () => {
			cancelAnimationFrame(frame);
			removeEventListener('scroll', onScroll);
		};
	});
</script>

<!-- HEADER -->
<nav
	class="bar sticky top-0 backdrop-blur-sm border-cream/50 border-t border-b flex flex-col gap-5 relative z-50 justify-center overflow-hidden shadow-black shadow-xl bg-mblack/85"
	class:on={mode === 'on'}
	class:off={mode === 'off'}
	onfocusin={() => setShown(true)}
>
	<div
		class="screen uppercase flex-1 w-full h-full flex py-1 container mx-auto font-medium justify-between items-center text-sm max-sm:text-xs max-sm:justify-center"
	>
		<a
			href="/"
			class="group text-pewter hover:bg-white transition-colors hover:font-semibold cursor-pointer hover:text-black max-sm:hidden shadow-xl shadow-black/50"
		>
			<img
				src="M.png"
				alt="Manuel Logo"
				class=" group-hover:invert-0 invert h-[40px] object-contain transition-all"
			/>
		</a>
		<ul class="flex">
			{#each nav as item}
				<li class="flex text-pewter group">
					<a
						href={item.url}
						aria-current={item.url === page.url.pathname ? 'page' : undefined}
						class="aria-[current=page]:text-cream max-sm:py-2 max-sm:mt-1 border-cream block px-0.5 hover:text-cream hover-font-semibold text-pewter"
					>
						<span class="group-hover:opacity-100 transition-opacity duration-700 opacity-0">[</span>
						<span>{item.label}</span>
						<span class="group-hover:opacity-100 transition-opacity duration-700 opacity-0">]</span>
					</a>
				</li>
			{/each}
		</ul>
	</div>
</nav>

<style>
	/* Leaving: the contents switch off like an old monitor (squash to a bright line, then a dot),
	   then the bar flashes and folds up out of view. Coming back plays it in reverse. */
	.bar {
		transform-origin: 50% 0%;
	}
	.bar.off {
		pointer-events: none;
		animation: bar-fold 0.38s cubic-bezier(0.6, 0, 0.8, 0.4) 0.26s both;
	}
	.bar.off .screen {
		animation: crt-off 0.3s ease-in both;
	}
	.bar.on {
		animation: bar-unfold 0.38s cubic-bezier(0.2, 0.6, 0.4, 1) reverse both;
	}
	.bar.on .screen {
		animation: crt-on 0.34s ease-out 0.3s reverse both;
	}

	@keyframes crt-off {
		0% {
			transform: none;
			filter: none;
			opacity: 1;
		}
		20% {
			transform: translateX(3px) skewX(-6deg);
			filter: brightness(1.8) blur(0.5px) drop-shadow(0 0 6px rgb(255 255 255 / 0.6));
		}
		30% {
			transform: translateX(-2px);
		}
		55% {
			transform: scale(1, 0.06);
			filter: brightness(4) blur(1px) drop-shadow(0 0 10px rgb(255 255 255 / 0.9));
			opacity: 1;
		}
		80% {
			transform: scale(0.25, 0.03);
			filter: brightness(6) blur(1.5px) drop-shadow(0 0 14px rgb(255 255 255 / 1));
			opacity: 0.9;
		}
		100% {
			transform: scale(0, 0.02);
			filter: brightness(6) blur(2px);
			opacity: 0;
		}
	}

	/* Same frames, own name: reusing one name would not replay when the bar comes back. */
	@keyframes crt-on {
		0% {
			transform: none;
			filter: none;
			opacity: 1;
		}
		20% {
			transform: translateX(3px) skewX(-6deg);
			filter: brightness(1.8) blur(0.5px) drop-shadow(0 0 6px rgb(255 255 255 / 0.6));
		}
		30% {
			transform: translateX(-2px);
		}
		55% {
			transform: scale(1, 0.06);
			filter: brightness(4) blur(1px) drop-shadow(0 0 10px rgb(255 255 255 / 0.9));
			opacity: 1;
		}
		80% {
			transform: scale(0.25, 0.03);
			filter: brightness(6) blur(1.5px) drop-shadow(0 0 14px rgb(255 255 255 / 1));
			opacity: 0.9;
		}
		100% {
			transform: scale(0, 0.02);
			filter: brightness(6) blur(2px);
			opacity: 0;
		}
	}

	@keyframes bar-fold {
		0% {
			transform: none;
			opacity: 1;
			box-shadow: 0 20px 25px -5px rgb(0 0 0);
		}
		25% {
			box-shadow:
				0 0 22px rgb(245 238 228 / 0.35),
				inset 0 0 18px rgb(245 238 228 / 0.25);
			filter: brightness(1.6);
		}
		40% {
			transform: translateX(-3px) perspective(700px) rotateX(-20deg);
			filter: brightness(1.2) hue-rotate(-12deg);
		}
		50% {
			transform: translateX(2px) perspective(700px) rotateX(-35deg);
		}
		100% {
			transform: translateY(-40%) perspective(700px) rotateX(-90deg);
			opacity: 0;
			filter: brightness(2) blur(2px);
		}
	}

	/* Same frames, own name: reusing one name would not replay when the bar comes back. */
	@keyframes bar-unfold {
		0% {
			transform: none;
			opacity: 1;
			box-shadow: 0 20px 25px -5px rgb(0 0 0);
		}
		25% {
			box-shadow:
				0 0 22px rgb(245 238 228 / 0.35),
				inset 0 0 18px rgb(245 238 228 / 0.25);
			filter: brightness(1.6);
		}
		40% {
			transform: translateX(-3px) perspective(700px) rotateX(-20deg);
			filter: brightness(1.2) hue-rotate(-12deg);
		}
		50% {
			transform: translateX(2px) perspective(700px) rotateX(-35deg);
		}
		100% {
			transform: translateY(-40%) perspective(700px) rotateX(-90deg);
			opacity: 0;
			filter: brightness(2) blur(2px);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.bar.off,
		.bar.on,
		.bar.off .screen,
		.bar.on .screen {
			animation: none;
		}
		.bar.off {
			opacity: 0;
		}
	}
</style>
