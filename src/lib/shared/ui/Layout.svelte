<script lang="ts">
	// import { Header, Footer } from '$widgetsLanding';
	// import { navigation, categories, boardgamesList } from '$sharedData';
	import '../../../app/app.css';

	let { children } = $props();
</script>

<!-- <div class="page-wrapper"> -->
<!-- <Header {navigation} {boardgamesList}/> -->

<div class='body'>
	{@render children()}
</div>

<!-- <Footer {navigation} {categories}/> -->
<!-- </div> -->

<style lang="postcss">
</style>
