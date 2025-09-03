<script lang="ts">
	import "../app.css";
	import favicon from "$lib/assets/favicon.svg";

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<title>17+8 Tuntutan Rakyat - Transparansi. Reformasi. Empati.</title>
</svelte:head>

{@render children?.()}
