<script>
	// Getting the site config
	import { config } from '../site.config';

	// Importing the global css
	import '../global.css';

	import { onMount } from 'svelte';

	// Yellow cursor blob. It ignores the pointer (pointer-events: none), so
	// links, hovers and text selection work normally underneath it.
	let x = -50,
		y = -50,
		r = 10;

	onMount(() => {
		let tx = -50,
			ty = -50,
			vx = 0,
			vy = 0,
			tr = 10,
			frame;
		const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
		const move = (e) => {
			tx = e.clientX;
			ty = e.clientY;
		};
		const down = () => (tr = 30);
		const up = () => (tr = 10);
		addEventListener('mousemove', move);
		addEventListener('mousedown', down);
		addEventListener('mouseup', up);

		const loop = () => {
			if (reduce) {
				x = tx;
				y = ty;
				r = tr;
			} else {
				vx = (vx + (tx - x) * 0.1) * 0.75;
				vy = (vy + (ty - y) * 0.1) * 0.75;
				x += vx;
				y += vy;
				r += (tr - r) * 0.2;
			}
			frame = requestAnimationFrame(loop);
		};
		loop();

		return () => {
			cancelAnimationFrame(frame);
			removeEventListener('mousemove', move);
			removeEventListener('mousedown', down);
			removeEventListener('mouseup', up);
		};
	});
</script>

<svelte:head>
	<title>{config.title}</title>
	<meta name="description" content={config.description} />
</svelte:head>

<nav class="flex items-center justify-between">
	<h1 class="text-4xl">
	  <a href="/" style="font-family: 'deuterium-variable', sans-serif; font-variation-settings: 'wght' 700">{config.title}</a>
	</h1>
	<a href="/projects" style="font-family: 'deuterium-variable', sans-serif; font-variation-settings: 'wght' 700">Projects</a>
	<a href="/about" style="font-family: 'deuterium-variable', sans-serif; font-variation-settings: 'wght' 700">About</a>
	<a href="/blog" style="font-family: 'deuterium-variable', sans-serif; font-variation-settings: 'wght' 700">Blog</a>
  </nav>
  



<main id="content">
	<slot />
</main>




<svg class="blob" aria-hidden="true">
	<circle cx={x} cy={y} r={r} />
</svg>

<style>
	.blob {
		position: fixed;
		z-index: 1000;
		top: 0;
		left: 0;
		width: 100vw;
		height: 100vh;
		pointer-events: none;
	}
	circle {
		fill: #f2b705;
		mix-blend-mode: multiply;
	}
	/* Hide the blob on small screens and touch devices */
	@media (max-width: 768px), (hover: none) {
		.blob {
			display: none;
		}
	}
</style>
