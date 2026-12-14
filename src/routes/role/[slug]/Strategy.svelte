<script>
	import Lineup from '../../strategy/Lineup.svelte';
	import { find_strategy_with_role } from '../../strategy/strategy.js';

	export let rolename = '';

	let strategy = find_strategy_with_role(rolename);
	if (!strategy) {
		console.error('wrong strategy: ', rolename);
	}
</script>

{#if strategy}
	<Lineup {strategy} search_kwd='' />
{/if}