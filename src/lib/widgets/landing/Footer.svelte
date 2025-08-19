<script lang="ts">
	import { eventsList, navigation } from '$sharedData';

	// import {  } from '$widgets';
	// import {  } from '$entities'

	const otherLinks = [
		{
			title: 'Rozbrat - Radykalny Poznań',
			link: 'https://www.rozbrat.org/'
		},
		{
			title: 'Ruch Społeczeństwa Alternatywnego',
			link: 'https://www.facebook.com/RuchSpoleczenstwaAlternatywnego/'
		},
		{
			title: 'A.D.A. Puławska - Autonomiczne centrum społeczno-kulturalne',
			link: 'https://adapulawska.org/'
		},
		{
			title: '',
			link: ''
		},
		{
			title: '',
			link: ''
		},
		{
			title: '',
			link: ''
		},
		{
			title: '',
			link: ''
		},
		{
			title: '',
			link: ''
		}
	];
</script>

<footer class="section footer">
	<div class="line botton"></div>
	<div class="footer-wrapper">
		<a href="#o-turneju" class="scroll-indicator f w-inline-block">
			<div class="card icon scroll black">↑</div>
		</a>
		<div class="title-wrapper f">
			<img src="images/logo.svg" loading="eager" alt="logo" class="logo-img" />
		</div>
		<div class="footer-content-wrapper">
			<!-- <div class="f-parent">
				<div class="form-wrapper w-form">
					<form
						id="wf-form-subscribe-form"
						name="wf-form-subscribe-form"
						data-name="subscribe form"
						method="post"
						action="https://121.us5.list-manage.com/subscribe/post?u=5bef4481c16cdce5006b16dc0&id=fdf3afd109"
						class="form"
						data-wf-page-id="61a6d3fa3fbd57edda1ba432"
						data-wf-element-id="562f1956-04da-73f1-34fa-06986d3c7f6f"
					>
						<h3 class="h3">KEEP UP TO DATE</h3>
						<input
							class="field w-input"
							maxlength="256"
							name="FNAME"
							data-name="FNAME"
							placeholder="FULL NAME"
							type="text"
							id="FNAME"
							required=""
						/>
						<input
							class="field w-input"
							maxlength="256"
							name="Email"
							data-name="Email"
							placeholder="Email"
							type="email"
							id="Email"
							required=""
						/>
						<input
							type="submit"
							data-wait="Please wait..."
							id="w-node-_562f1956-04da-73f1-34fa-06986d3c7f74-6d3c7f64"
							class="btnn big w-button outline"
							value="subscribe"
						/>
					</form>
					<div class="message w-form-done">
						<div class="field messages small">Thank you! Your submission has been received!</div>
					</div>
					<div class="message w-form-fail">
						<div class="field messages error small">
							Oops! Something went wrong while submitting the form.
						</div>
					</div>
				</div>
				<h4 class="hidden">Download Woov App</h4>
				<div class="woove-grid hidden">
					<a href="https://apps.apple.com/app/woov/id1580044680" target="_blank" class="woove-link">
						<span>⬤</span> Apple
					</a>
					<a
						href="https://play.google.com/store/apps/details?id=com.woov.festivals"
						target="_blank"
						class="woove-link">⬤ Google</a
					>
				</div>
			</div> -->
			<div class="f-parent">
				<div class="f-content-wrapper">
					<h3 class="h3">❥ O turnieju</h3>
					{#each navigation as { title, anchor }}
						<a href="#{anchor}" class="f-link">{title}</a>
					{/each}
					<a href="/" class="f-link">Facebook</a>
					<a href="https://zrzutka.pl/" target="_blank" class="f-link">❖ Zrzutka</a>
				</div>
				<!-- <div class="f-content-wrapper socials">
					<a href="https://www.facebook.com/wontwoone" target="_blank" class="f-link social">⬤ fb</a
					>
					<a href="https://www.instagram.com/121.festival/" target="_blank" class="f-link social"
						>⬤ inst</a
					>
				</div> -->
			</div>
			<div class="f-parent">
				<div class="f-content-wrapper">
					<h3 class="h3">▰ Rozkład</h3>
					{#each eventsList as { town, anchor }}
						<a href="#{anchor}" class="f-link">{town}</a>
					{/each}
					<!-- <div class="wellington-logo-wrapper">
						<img
							src="images/logo.svg"
							loading="lazy"
							alt=""
							class="wellingtonnz-logo"
						/>
					</div> -->
				</div>
			</div>
			<div class="f-parent">
				<div class="f-content-wrapper">
					<h3 class="h3">Inne inicjatywy</h3>
					{#each otherLinks as { title, link }}
						<a href={link} target="_blank" class="f-link">{title}</a>
					{/each}
				</div>
			</div>
		</div>
		<div class="footer-content-wrapper bottom">
			<div class="f-parent">
				<p class="p small">
					Dołącz do turnieju szachowego przeciwko rasistowskim uprzedzeniom, który odbędzie się od
					31 sierpnia do 31 września w różnych miastach Polski.
				</p>
			</div>
			<div id="w-node-_562f1956-04da-73f1-34fa-06986d3c7fb1-6d3c7f64" class="f-parent">
				<div class="f-content-wrapper _3-grid">
					<a href="/" target="_blank" class="f-link bold">Facebook</a>
					<!-- <div class="f-link bold v-line">|</div> -->
					<!-- <a href="/terms-and-conditions" class="f-link bold">Terms and Conditions</a>
					<div class="f-link bold v-line">|</div> -->
				</div>
				<!-- <div
					id="w-node-_562f1956-04da-73f1-34fa-06986d3c7fb9-6d3c7f64"
					class="f-content-wrapper align-right"
				>
					<a
						href=""
						target="_blank"
						class="f-link bold">Website by DarkDev</a
					>
				</div> -->
			</div>
		</div>
	</div>
</footer>

<style lang="postcss">
</style>
