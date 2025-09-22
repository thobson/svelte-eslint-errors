<script lang="ts">
	import { home } from '$lib/routes';
	import { resolve } from '$app/paths';
	const localHome = resolve('/');
</script>

<a href={resolve('/')}>this works</a>

<a href={localHome}>this also works</a>

<a href={home}>this doesnt work</a>
