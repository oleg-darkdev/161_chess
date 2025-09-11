<script lang="ts">
	// import {  } from '$shared';
	// import {  } from '$widgets';
	// import {  } from '$entities'

	import { eventsList } from '$sharedData';
</script>

<section id="o-turneju" class="section">
	<div class="info-content-wrapper">
		<div class="title-wrapper info">
			<h1 class="h1">
				Inf❥rmacija

				<!-- <div class="info-text">o</div> -->
			</h1>
		</div>
	</div>
	<div class="info-content-wrapper">
		<!-- info-content-parent -->
		<div class="">
			<p class="p">
				Turniej szachowy dla wszystkich, którzy grają rzetelnie – <span class="bold-text"
					>bez używek</span
				>, <span class="bold-text">bez uprzedzeń</span>, <span class="bold-text">bez rasizmu</span>.
			</p>

			<p class="">"Wszystkie pionki równe" to przestrzeń dla tych, którzy:</p>
			<p class="">✦ odrzucają faszyzm, rasizm i ksenofobię</p>
			<p class="">
				<span class="">✦</span> sprzeciwiają się kapitalistyczno-politycznych rozgrywek, <br />
				które podsycają nienawiść na tle narodowościowym
			</p>
			<p class="">
				✦ wybierają trzeźwość, świadomość i solidarność <br /> jako wartości codziennego życia
			</p>
			<p class=" text-left">
				To nie tylko zawody – to akt oporu przeciwko nienawiśći na tle narodowościowym, to miejsce
				spotkania i wspólnoty.
			</p>
			<!-- 			
			<p class="p">
				Zapraszamy na turniej szachowy, który łączy pasję z jasnym stanowiskiem społecznym i
				etycznym.
			</p> -->

			<!-- <a href="/" class="btnn w-button outline">lOREM IMPSUM</a> -->
			<!-- <div class="card icon info">⧗</div> -->
		</div>
		<!-- <div class="info-content-parent">
			<img
				src="images/61245047e1deec58b303bea0_general%20info.jpg"
				loading="lazy"
				alt=""
				class="info-img"
			/>
		</div> -->
	</div>
	<!-- <div class="info-number r rest">
		<div class="info-text">♫</div>
	</div> -->
</section>
<section class="section info rest">
	<div class="info-content-wrapper img-on-left">
		<div class="dummy"></div>
		<div class="title-wrapper info">
			<h2 class="h2">Szachy i muzyka</h2>
		</div>
	</div>
	<div class="info-content-wrapper img-on-left">
		<div class="info-content-parent">
			<img
				src="images/concert_2.jpeg"
				loading="lazy"
				alt=""
				sizes="(max-width: 479px) 84vw, (max-width: 991px) 92vw, 42vw"
				class="info-img"
			/>
		</div>
		<div class="info-content-parent">
			<p class="p">
				W dniu turnieju odbędzie się koncert. <strong>
					<!-- wchodzą za darmo. -->
					Zwycięzcy (miejsca 1-3) otrzymają pamiątkowe nagrody.
				</strong> Szczegóły - na stronach wydarzeń na Facebooku.
			</p>

			<div class="">
				{#each eventsList as { town, facebook, date }}
					<!-- <p> -->
					<a
						href={facebook}
						class="f-link undreline flex flex-row flex-wrap items-center justify-start"
						target="_blank"
					>
						<div class="arrow-wrapper home mb-2 mr-4">
							<div>→</div>
						</div>
						<span class=""> {town} - <strong>{date}</strong></span>
					</a>
					<!-- </p> -->
				{/each}
			</div>
			<!-- <a href="/music" class="btnn w-button outline">Learn More</a> -->
			<!-- <img
				src="images/music-glyph.svg"
				loading="lazy"
				alt=""
				class="card icon info r"
			/> -->
		</div>
	</div>
	<div class="info-number l rest">
		<div class="info-text">♫</div>
	</div>
</section>

<!-- ✷ ✿  ❊-->
<section class="section info rest">
	<div class="info-content-wrapper">
		<div class="title-wrapper info">
			<h2 class="h2 bigger">Regulamin ⧗</h2>
		</div>
	</div>
	<div class="info-content-wrapper">
		<div class="info-content-parent">
			<p class="p">
				Turniej szachowy w systemie szwajcarskim na 5 rund. Każdy gracz ma 10 minut na każdą partię.
			</p>
			<p class="p">Zwycięzcy (miejsca 1-3) otrzymają pamiątkowe nagrody.</p>

			<p class="p">
				Turniej szachowy dla wszystkich, którzy grają rzetelnie – <span class="bold-text"
					>bez używek</span
				>, <span class="bold-text">bez uprzedzeń</span>, <span class="bold-text">bez rasizmu</span>.
			</p>
			<!-- <a href="/s" class="btnn w-button outline">Learn more</a> -->
			<!-- <div class="card icon info">♫</div> -->
		</div>
		<div class="info-content-parent">
			<!-- <div data-poster-url="https://cdn.prod.website-files.com/60f0cf2f453db4959bcdc2ef/61401b161b44a0b6a4e5f46b_121_Info-art-install_1-poster-00001.jpg" data-video-urls="https://cdn.prod.website-files.com/60f0cf2f453db4959bcdc2ef/61401b161b44a0b6a4e5f46b_121_Info-art-install_1-transcode.mp4,https://cdn.prod.website-files.com/60f0cf2f453db4959bcdc2ef/61401b161b44a0b6a4e5f46b_121_Info-art-install_1-transcode.webm" data-autoplay="true" data-loop="true" data-wf-ignore="true" class="info-img w-background-video w-background-video-atom">
            <video id="69fa8464-0943-c5f7-a8e9-7f0c7eb48fef-video" autoplay="" loop="" style="background-image:url(" https:="" cdn.prod.website-files.com="" 60f0cf2f453db4959bcdc2ef="" 61401b161b44a0b6a4e5f46b_121_info-art-install_1-poster-00001.jpg")"="" muted="" playsinline="" data-wf-ignore="true" data-object-fit="cover">
              <source src="media/61401b161b44a0b6a4e5f46b_121_Info-art-install_1-transcode.mp4" data-wf-ignore="true">
              <source src="media/61401b161b44a0b6a4e5f46b_121_Info-art-install_1-transcode.webm" data-wf-ignore="true">
            </video>
          </div> -->
		</div>
	</div>
	<!-- <div class="info-number r rest">
		<div class="info-text">⧗</div>
	</div> -->
</section>

<style lang="postcss">
	/* .info-number {
		width: 6vw;
		height: 6vw;
		background-color: var(--lavender-blush);
		border-radius: 100vw;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		display: flex;
		position: absolute;
		top: 10vw;
		bottom: auto;
		left: auto;
		right: auto;
	}

	.info-number.r.rest {
		top: 2vw;
	}

	.info-number.l {
		top: 2vw;
		left: 4vw;
		right: auto;
	}

	@media screen and (max-width: 991px) {
		.info-number.r {
			width: 8vw;
			height: 8vw;
			top: 15vw;
		}

		.info-number.r.rest {
			width: 8vw;
			height: 8vw;
			top: 5vw;
		}

		.info-number.l {
			width: 8vw;
			height: 8vw;
			top: 5vw;
			bottom: auto;
			left: auto;
			right: 4vw;
		}
	}

	@media screen and (max-width: 479px) {
		.info-number.r {
			width: 10vw;
			height: 10vw;
			top: 25vw;
			right: 8vw;
		}

		.info-number.r.rest {
			width: 10vw;
			height: 10vw;
			top: 10vw;
		}

		.info-number.l {
			width: 10vw;
			height: 10vw;
			top: 10vw;
			right: 8vw;
		}
	} */
</style>
