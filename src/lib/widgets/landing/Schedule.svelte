<script lang="ts">
	import { eventsList } from '$sharedData';
	// import {  } from '$widgets';
	// import {  } from '$entities'
</script>

<div id="schedule" class="section auto-height">
	<div class="title-wrapper">
		<h2 class="h2">▰ Rozkład według miast</h2>
	</div>
	<div class="cms-wrapper w-dyn-list">
		<div role="list" class="card-container w-dyn-items">
			{#each eventsList as { town, anchor, addres, date, facebook, schedule }}
				<div role="listitem" id='{anchor}' class="cms-item w-dyn-item">
					<a
						href={facebook}
						target="_blank"
						rel="noopener noreferrer"
						class="card-wrapper f-link w-inline-block"
					>
						<div class="home-card-wrapper">
							<div class="top-wrapper">
								<div class="card-title">
									<div class="card label">{town}</div>
									<div class="card icon">✦</div>
								</div>
								<!-- <div style="background-image:url(" https:="" cdn.prod.website-files.com="" 612314a3c8ee4cc8e3593b18="" 614008e0c12a5e06e3763059_121-festival-3-day-min.jpg")"="" class="card-img"></div> -->
							</div>
							<div class="card-content">
								<h3>{date}</h3>
								<div class="card label extra">{addres}</div>
								<!-- <div class="card blurb home">
								Lorem Ipsum jest tekstem stosowanym jako przykładowy wypełniacz w przemyśle
								poligraficznym. Został po raz pierwszy użyty w XV w. przez nieznanego drukarza do
								wypełnienia tekstem próbnej książki.
							</div> -->
								<div class="faq-answer child">
									<div class="w-richtext">
										<p>
											<strong>Rozkład jazdy:</strong>
										</p>
										{#each schedule as { title, time }}
											<p>{title}: <strong>{time}</strong></p>
										{/each}
									</div>
								</div>
							</div>
						</div>
						<div
							id="w-node-aa1bbe14-a83e-a05a-1792-40de67489168-da1ba432"
							class="arrow-wrapper home"
						>
							<div>→</div>
						</div>
					</a>
				</div>
			{/each}
		</div>
	</div>
</div>

<style lang="postcss">
</style>
