<script>
	import Table from '$lib/Table.svelte';
	// $state declares a reactive variable (frontend state)
	let count = $state(0);

	// $derived updates automatically when 'count' changes
	let double = $derived(count * 2);

	function increment() {
		count += 1;
	}

    let projects = [
    { col1: "SamanAshoori.com", col2: "My portfolio website, made entirely using Svelte / SvelteKit, coded by yours truly", col3: "Svelte / SvelteKit, Typescript" },
    { col2: "Caffeine Tracker", col1: "A full stack Svelte and FastAPI web app - to track my energy drink consumption", col3: "Svelte, Python (FastAPI), PostgreSQL" }, // Order in object doesn't matter
  ];
</script>

<main>
	<h1>Counter</h1>
	<p>Count is: {count}</p>
	<p>Double is: {double}</p>

	<button onclick={increment}> Increment </button>

    <Table rows={projects} />
</main>

<style>
	/* CSS here is scoped to this component only */
	button {
		font-weight: bold;
	}
</style>
