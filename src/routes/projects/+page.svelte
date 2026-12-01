<script>
	import { fly } from 'svelte/transition';

	const postsModules = import.meta.glob('../../posts/*.md', { eager: true });

	// Newest first; ongoing work (sort: '9999') stays at the top
	const posts = Object.values(postsModules).sort((a, b) =>
		String(b.metadata.sort ?? '').localeCompare(String(a.metadata.sort ?? ''))
	);
</script>

<div transition:fly={{ y: 100, duration: 500 }}>
	<h1>Projects</h1>

	<ul class="rows">
		{#each posts as post}
			<li>
				<a href={'/' + encodeURI(post.metadata.slug)}>
					<span class="t">{post.metadata.title}</span>
					<span class="k">{post.metadata.type}</span>
					<span class="d">{post.metadata.date}</span>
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
	.rows li {
		margin: 0;
	}
	.rows a {
		display: grid;
		grid-template-columns: minmax(0, 1fr) 9rem 9rem;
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
	.rows span {
		margin: 0;
	}
	.t {
		color: #0477bf;
		font-weight: 500;
		font-size: 1.0625rem;
	}
	.k,
	.d {
		font-family: 'Inter', sans-serif;
		font-size: 0.875rem;
		color: #6b5e4c;
	}
	.d {
		text-align: right;
		font-variant-numeric: tabular-nums;
		white-space: nowrap;
	}
	@media (max-width: 768px) {
		.rows {
			margin-left: 0;
		}
		.rows a {
			grid-template-columns: minmax(0, 1fr) auto;
			padding: 0.8rem 0.25rem;
		}
		.k {
			display: none;
		}
	}
</style>
