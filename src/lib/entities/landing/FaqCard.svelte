<script lang="ts">
	// import {  } from '$shared';
	// import {  } from '$widgets';
	// import {  } from '$entities'
	let { a, q } = $props();
</script>

<div role="listitem" class="w-dyn-item">
	<div class="faq-question child">
		<div class="question-parent">
			<h4 class="h4 arrow">▼</h4>
			<h4 class="h4">{q}</h4>
		</div>
	</div>
	<div class="faq-answer child">
		<div class="w-richtext">
			{#each a as answer}
				<p>
					{answer}
				</p>
			{/each}
		</div>
	</div>
</div>

<style lang="postcss">
</style>
