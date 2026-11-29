<script lang="ts">
	import ContactSection from '$lib/components/ContactSection.svelte';
	import Navbar from '$lib/components/Navbar.svelte';
</script>

<svelte:head>
	<title>Contact · Manuel Diamond</title>
	<meta name="description" content="Send Manuel Diamond a message about a website, an app or a system." />
</svelte:head>

<main class="flex min-h-svh flex-col">
	<Navbar />
	<div class="flex-1 pt-[8vh]">
		<ContactSection />
	</div>
</main>
