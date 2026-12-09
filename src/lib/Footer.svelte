<script>
import { sync_time, } from '$lib/data/version.json';
import { clear_caches, } from '$lib/fetch-data.js';

export let refs = [];
export let time = false;
</script>

<!-- -->
<!-- -->
<!-- -->

<hr />

<footer class="footer">
	{#if time}
		<time class="update-time">{time === true ? sync_time : time}</time>
		<button on:click={clear_caches} class="clear-btn">clear cache</button>
	{/if}

	<slot />

	{#if refs?.length}
		<ul>
			Data Sources:
			{#each refs as item}
				<li>
					{item.title}
					<br />
					<a href={item.link} rel="noopener" target={item.target || '_blank'}>
						{item.link}
					</a>
				</li>
			{/each}
			<li>
				Compiled and supplemented by Rplus
			</li>
		</ul>
	{/if}
</footer>

<!-- -->
<!-- -->
<!-- -->

<style>
.footer {
	position: relative;
	align-items: center;
	font-family: monospace;
	word-break: break-all;
	padding-bottom: 1em;

	& ul {
		float: right;
		padding: 1em 0 1em 1em;
		opacity: 0.75;
		font-size: smaller;
	}

	& li {
		margin-top: 0.25em;
		margin-bottom: 0.5em;
	}
}

.update-time {
	/* position: absolute; */
	opacity: 0.5;
	font-family: monospace;
	font-size: small;
	padding-bottom: 2em;

	&::before {
		content: 'Latest update: ';
	}
}

.clear-btn:not(:hover) {
	opacity: 0.5;
}
</style>
