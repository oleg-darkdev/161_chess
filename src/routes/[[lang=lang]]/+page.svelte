<script lang="ts">
	import {} from '$sharedData';
	import {} from '$sharedUi';
	import { Header, Footer, Hero, About, FreeBlock, Faq, Schedule, Gallery } from '$widgetsLanding';
	// import { SEO } from '$sharedUtils';
</script>

<svelte:head>
	<title>| Home</title>
	<meta name="description" content="" />
</svelte:head>

<!-- <SEO title="Home" /> -->

<Header />

<Hero />

<!-- <FreeBlock /> -->

<About />

<!-- <div id="ticket-info" class="section auto-height">
	<div class="title-wrapper">
		<h2 class="h2">
			2 <span class="span">o</span>2 <span class="span">o</span> f <span class="span">e</span>stiv
			<span class="span">a</span>l <span class="span"></span>
			<span class="span"></span>
		</h2>
	</div>
	<div class="video-wrapper">
		<div style="padding-top:56.17021276595745%" class="w-embed-youtubevideo vid">
			<iframe
				src="https://www.youtube.com/embed/shrloNjh2SA?rel=0&controls=1&autoplay=0&mute=0&start=0"
				frameborder="0"
				style="position:absolute;left:0;top:0;width:100%;height:100%;pointer-events:auto"
				allow="autoplay; encrypted-media"
				allowfullscreen=""
				title="121 FESTIVAL 2020"
			></iframe>
		</div>
	</div>
</div> -->

<Schedule />

<!-- <Gallery /> -->

<!-- <Faq /> -->

<Footer />

<style lang="postcss">
</style>
