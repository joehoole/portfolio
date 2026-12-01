<script>
	// Importing site config
	import { config } from '../../site.config';

	export let data;
	let { post } = data;
</script>

<svelte:head>
	<!-- Shorthand for - If the post exists, return the string, else return 404 -->
	<title>{post ? `${post.metadata.title} | ${config.title}` : '404'}</title>
</svelte:head>

<div class="post-content">
	<svelte:component this={post.default} />
</div>

<a class="back" href="/projects">← All projects</a>

<style>
	.back {
		display: inline-block;
		margin: 3rem 0 0 10%;
		color: #0477bf;
		text-decoration: none;
	}
	.back:hover {
		text-decoration: underline;
	}
	@media (max-width: 768px) {
		.back {
			margin-left: 0;
		}
	}
</style>
