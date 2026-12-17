<script>
// import { onMount } from 'svelte';
import {
	fetch_role_detail,
	get_refs,
	get_role_url_without_proxy,
	get_role_url_from_git,
} from '$lib/fetch-data.js';
import { resize_img } from '$lib/u.js';
import { browser } from '$app/environment';
import { handle_skills } from './skill.js';
// import { link } from '$lib/u.js';

import Role from '../Role.svelte';
import Icon from '../Icon.svelte';
import Skills from './Skills.svelte';
import Inherent from './Inherent.svelte';
import Weapon from './Weapon.svelte';
import Summons from './Summons.svelte';
import StateHint from '$lib/State.svelte';
import Skin from './Skin.svelte';
import Strategy from './Strategy.svelte';
import Header from '$lib/Header.svelte';
import NavItem from '$lib/NavItem.svelte';
import Footer from '$lib/Footer.svelte';

export let data;

let promise;

$: {
	if (browser) {
		promise = fetch_role_detail(data.role);
	}
}

</script>

<Header parent_path="/role" title="英靈：{data.role?.name}" />

<StateHint />

<Role data={data.role} type="card" />

<NavItem prev={data.role.siblings.prev} next={data.role.siblings.next} cate="role" />

<div class="hr">
	<small class="text-center">
		{data.role.prop}
		<br>
		{data.role.career}
	</small>

	<Icon role={data.role} />

	<small>
		射程 🏹 {data.role.range}
		<br />
		移動 👣 {data.role.speed}
	</small>
</div>

<Skin skins={data.role.skins} name={data.role.name} />

{#if browser}
	{#await promise}
		<div style="min-height: 80vh;">
			<div class="mb-2"></div>
			<div class="hr">...waiting ⏳</div>
			<div class="mb-2"></div>
		</div>
	{:then detail_data}
		{#if detail_data}
			<div class="mb-2" />

			<div class="hr" style="--ratio: 0.125;">天賦</div>

			<Inherent
				img={detail_data.inherent}
				name={detail_data.inherent_name}
				stars={[
					detail_data.star1,
					detail_data.star2,
					detail_data.star3,
					detail_data.star4,
					detail_data.star5,
					detail_data.star6,
				]}
			/>

			{#if detail_data.godclass_weapon}
				<div class="hr" style="--ratio: 0.125;">神兵</div>
				<Weapon weapon={detail_data.godclass_weapon} />
			{/if}

			{#if detail_data.strategy}
				<div class="hr" style="--ratio: 0.125;">戰陣</div>
				<Strategy rolename={detail_data.name} />
			{/if}

			<div class="mb-2" />

			<Skills
				pinyin={data.role.pinyin}
				basic_skills={handle_skills(detail_data.skill)}
				lang={data.role.pinyin_tw ? 'tw' : 'cn'}
				fallback_img={detail_data.inherent}
			/>
		{/if}

		{#if data.role?.summons}
			<Summons summons={data.role.summons} />
		{/if}


		{#if data.role.tags}
			<div class="hr">🏷️</div>
			<div class="text-center">
				{#each data.role.tags as tag}
					<small class="inline-flex">
						<sup>#</sup>{tag}⠀
					</small>
				{/each}
			</div>
		{/if}

		<hr />
		<details>
			<summary>raw data source:</summary>
			<div class="details-ctx">
				<ul>
					{#if data.role.pinyin_tw}
						<li>
							<a
								href={get_role_url_without_proxy(data.role.pinyin_tw, 'tw')}
								rel="noopener"
								target="_blank"
							>official (tw)</a>
						</li>
					{/if}
					<li>
						<a
							href={get_role_url_without_proxy(data.role.pinyin, 'cn')}
							rel="noopener"
							target="_blank"
						>official (cn)</a>
					</li>
					<li>
						<a href={get_role_url_from_git(data.role, 'github')} rel="noopener" target="_blank">github</a>
					</li>
					<li>
						<a href={get_role_url_from_git(data.role, 'cdn')} rel="noopener" target="_blank">cdn</a>
					</li>
					<li>
						<a
							href={resize_img(
								`https://media.zlongame.com/media/news/cn/tdj/info/data/hero/${data.role.pic}.png`,
								960,
							)}
							rel="noopener"
							target="_img"
						>
							large avater img
						</a>
					</li>
				</ul>
				<details>
					<pre>{JSON.stringify(detail_data, null, 2)}</pre>
				</details>
			</div>
		</details>
	{:catch error}
		<p style="color: red">{error.message}</p>
	{/await}
{/if}

<Footer time={true} refs={get_refs([1, 1, 1])} />

<style>
details:not(:hover, :focus-within, [open]) {
	opacity: 0.1;
	transition: opacity .3s;
}

details:not([open]) .details-ctx {
	display: none;
}

pre {
	overflow: auto;
}
</style>
