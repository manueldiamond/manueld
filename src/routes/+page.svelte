<script lang="ts">
	import ProjectsSection from '$lib/components/ProjectsSection.svelte';
	import HeroSection from '$lib/components/HeroSection.svelte';
	import Buzzbanner from '$lib/components/Buzzbanner.svelte';
	import AboutSection from '$lib/components/AboutSection.svelte';
	import TechstackCard from '$lib/components/TechstackCard.svelte';
	import Footer from '$lib/components/Footer.svelte';
	import ScrollNext from '$lib/components/ScrollNext.svelte';
	import Navbar from '$lib/components/Navbar.svelte';
</script>

<svelte:head>
	<title>Manuel Diamond · Software engineer</title>
</svelte:head>

<main class="scroll-smooth">
	<Navbar />
	<HeroSection />
	<ProjectsSection />
	<AboutSection />
	<TechstackCard />
	<Footer />
	<ScrollNext href="/about" label="Read the full story" kicker="Next: About" />
</main>
