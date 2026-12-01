<script>
	import { fly } from 'svelte/transition';

	const skills = [
		'Public speaking',
		'Game Development',
		'Research',
		'Mixed Reality',
		'Lecturing',
		'3D Modelling',
		'TouchDesigner',
		'Motion Graphics'
	];
</script>

<div transition:fly={{ y: 100, duration: 500 }}>
	<h1>Skills</h1>
	<ul class="skills">
		{#each skills as skill}
			<li>{skill}</li>
		{/each}
	</ul>

	<h1 class="section">About</h1>

	<p>
		Joe Hoole is a multimedia artist and researcher whose work focuses on access to technology. In
		his artwork Joe studies into the ethical issues that computerised tools create, showing how tech
		can be maligned by the giants of the sector, utilised to harm and damage the human communities it
		professed to help. His research based art project,
		<a href="/simulated-solidarity">Simulated Solidarity</a>, best exemplifies this crossover, which
		was completed during a Master's in Research at the Creative Computing Institute in University of
		the Arts London.
	</p>
	<p>
		An ardent believer in the freedom of knowledge, Joe teaches digital tools to students aged 6 to
		60 years old. Joe has taught on the Design Museum's digital design programme since 2017 and has
		taken it to many heights, being part of red carpet events for the London Film Festival, and
		teaching online classes to schools as far reaching as Beijing University during the lockdown. He
		is Programme Leader for the Games Art and Games Design degrees at the University of Roehampton,
		and an Associate Lecturer at London College of Communication, University of the Arts London. He
		is the founder of a Community Interest Company,
		<a href="https://www.tinkerstudios.co.uk">Tinker Studios</a>, that keeps to this commitment of
		teaching tech to all.
	</p>
	<p>
		The convergence of design, education, and ethical decision making forms Joe's skillset, on top
		of all that he has a professional ability at 3D Modelling, and front end Web Development. He is a
		games designer with an interest in the world of XR and has a full working knowledge of the Adobe
		Suite. As a freelance Creative Technologist he has made motion graphics for Bastille and worked
		as a VR consultant for the German studio Rocani.
	</p>
	<p>
		Any questions please email <a href="mailto:joe.hoole@gmail.com">joe.hoole@gmail.com</a>
	</p>

	<ul class="links">
		<li><a href="https://www.linkedin.com/in/joe-hoole-3272b61b4/">LinkedIn</a></li>
		<li><a href="https://www.instagram.com/are_souls/">Instagram</a></li>
		<li><a href="https://bsky.app/profile/joehoole.bsky.social">Bluesky</a></li>
	</ul>
</div>

<style>
	.skills {
		list-style: none;
		display: grid;
		grid-template-columns: repeat(2, minmax(0, 1fr));
		gap: 0.4rem 2rem;
		max-width: 40rem;
		margin: 0 0 1rem 10%;
	}
	.skills li {
		margin: 0;
		color: #0477bf;
		font-family: 'Inter', sans-serif;
		font-weight: 500;
	}
	.section {
		margin-top: 3rem !important;
	}
	.links {
		list-style: none;
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem 1.5rem;
		margin: 0 0 0 10%;
	}
	.links li {
		margin: 0;
	}
	.links a {
		color: #0477bf;
		text-decoration: underline;
		text-underline-offset: 0.18em;
	}
	@media (max-width: 768px) {
		.skills {
			grid-template-columns: minmax(0, 1fr);
			margin-left: 0;
		}
		.links {
			margin-left: 0;
		}
	}
</style>
