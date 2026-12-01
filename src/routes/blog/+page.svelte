<script>
	import he from 'he';
	import { fly } from 'svelte/transition';

	export let data;

	const fmt = (d) => {
		const date = d ? new Date(d) : null;
		return date && !isNaN(date)
			? date.toLocaleDateString('en-GB', { day: 'numeric', month: 'short', year: 'numeric' })
			: '';
	};

	const articles = data.articles.map((article) => ({
		...article,
		description: article.description ? he.decode(article.description) : '',
		date: fmt(article.pubDate)
	}));
</script>

<div transition:fly={{ y: 100, duration: 500 }}>
	<h1>Blog Posts</h1>
	<ul class="rows">
		{#each articles as { title, link, description, date }}
			<li>
				<a href={link} target="_blank" rel="noopener">
					<span class="text">
						<span class="t">{title}</span>
						{#if description}<span class="s">{description}</span>{/if}
					</span>
					<span class="d">{date}</span>
				</a>
			</li>
		{/each}
	</ul>
</div>

<style>
	.rows {
		list-style: none;
		margin: 0 0 0 10%;
		max-width: 52rem;
		border-top: 1px solid #e3cfa9;
	}
	.rows li,
	.rows span {
		margin: 0;
	}
	.rows a {
		display: grid;
		grid-template-columns: minmax(0, 1fr) 7rem;
		gap: 1rem;
		align-items: baseline;
		padding: 0.9rem 0.5rem;
		margin: 0;
		border-bottom: 1px solid #e3cfa9;
		text-decoration: none;
	}
	.rows a:hover {
		background: #f2e2c4;
	}
	.text,
	.t,
	.s {
		display: block;
	}
	.t {
		color: #0477bf;
		font-weight: 500;
		font-size: 1.0625rem;
	}
	.s {
		margin-top: 0.15rem;
		font-family: 'Inter', sans-serif;
		font-weight: 400;
		font-size: 0.9375rem;
		color: #6b5e4c;
	}
	.d {
		font-family: 'Inter', sans-serif;
		font-size: 0.875rem;
		color: #6b5e4c;
		text-align: right;
		font-variant-numeric: tabular-nums;
		white-space: nowrap;
	}
	@media (max-width: 768px) {
		.rows {
			margin-left: 0;
		}
		.rows a {
			grid-template-columns: minmax(0, 1fr);
		}
		.d {
			text-align: left;
		}
	}
</style>
