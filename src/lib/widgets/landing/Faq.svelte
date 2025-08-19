<script lang="ts">
	import { faqData } from '$sharedData';
	// import {  } from '$widgets';
	import { FaqCard } from '$entitiesLanding'
</script>

<section id="faq" class="section auto-height">
	<div class="title-wrapper">
		<h2 class="h2">✿ F.A.Q.</h2>
	</div>
	<div class="faqs">
		<div class="faq-wrapper">
			<div class="faq-question parent">
				<div class="question-parent">
					<h3 class="h3 bigger gt">01</h3>
					<h3 class="h3 bigger">Ogólne pytania</h3>
				</div>
				<h3 class="h3 bigger arrow">▼</h3>
			</div>
			<div class="faq-answer parent">
				<div class="cms-wrapper w-dyn-list">
					<div role="list" class="cms-parent w-dyn-items">
						{#each faqData as a, q}
							<FaqCard {a} {q}/>
						{/each}

						<!-- <div role="listitem" class="w-dyn-item">
							<div class="faq-question child">
								<div class="question-parent">
									<h4 class="h4 arrow">▼</h4>
									<h4 class="h4">What time do gates open and close?</h4>
								</div>
							</div>
							<div class="faq-answer child">
								<div class="w-richtext">
									<p>
										<strong>Friday:</strong>
									</p>
									<p>Car park: 10:00am - 11.30pm</p>
									<p>Check-in: 11:00am - 7:45pm</p>
									<p>
										Access between general campgrounds: Begins 6pm (or when most campers are set up)
									</p>
									<p>Last re-entry: 11:00pm</p>
									<p>
										<br />
									</p>
									<p>
										<strong>Saturday:</strong>
									</p>
									<p>Car park: 10:00am - 11.30pm</p>
									<p>Check-in: 10:00am - 7:45pm</p>
									<p>Access between general campgrounds: 24hr</p>
									<p>Last re-entry: 11:00pm</p>
									<p>
										<br />
									</p>
									<p>
										<strong>Sunday:</strong>
									</p>
									<p>Car park: 10:00am - 7.30pm</p>
									<p>Check-in: 10:00pm - 2:45pm</p>
									<p>
										The festival ends at 6:00pm with campers needing to be off site by 7:30pm <br />
									</p>
								</div>
							</div>
						</div> -->
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<style lang="postcss">
</style>
