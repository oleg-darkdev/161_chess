<script lang="ts">
	import { navigation } from '$sharedData';
	// import {  } from '$widgets';
	// import {  } from '$entities'

	
</script>

<header class="nav-wrapper top">
	<div class="nav-parent">
		<a href="/" aria-current="page" class="logo-wrapper w-inline-block w--current">
			<img src="images/logo.svg" loading="eager" alt="logo" class="logo-img" />
		</a>
		<img
			src="images/header_date.svg"
			loading="eager"
			alt="Tournament date"
			class="img date navbar"
		/>
	</div>
	<div class="nav-parent _4-gird">
		{#each navigation as { title, anchor }}
			<a href={anchor} class="nav-items desktop w-inline-block">
				<div class="nav-text">{title}</div>
			</a>
		{/each}
		<a href="https://zrzutka.pl/" target="_blank" class="nav-items desktop w-inline-block">
			<div class="nav-text">❖ Zrzutka</div>
		</a>

		<!-- <div data-w-id="21df8d6d-f9de-0f41-b9a1-2fca7fc9f754" class="close burger">
			<div class="nav-text moble rel">☰</div>
			<div class="nav-text moble abs">✕</div>
		</div> -->
	</div>
	<div class="line"></div>
</header>

<div class="nav-wrapper bottom">
	<div class="nav-parent h">
		<img
			src="images/header_bottom.svg"
			loading="eager"
			alt="Tournament details"
			class="img detail"
		/>
	</div>
	<!-- <div class="nav-parent socials desktop">
		<a
			href="https://www.facebook.com/wontwoone"
			target="_blank"
			class="nav-items social w-inline-block"
		>
			<div class="nav-text">⬤ fb</div>
		</a>
		<a
			href="https://www.instagram.com/121.festival/"
			target="_blank"
			class="nav-items social w-inline-block"
		>
			<div class="nav-text">⬤ inst</div>
		</a>
	</div> -->
	<div class="line botton"></div>
</div>


<style lang="postcss">
</style>
