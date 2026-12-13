<script>
	import TimelineChart from '#lib/charts/TrendsAppeals.svelte';
	import { trends, appeals } from '#lib/data/trends-appeals.js';

	import NarrativesChart from '#lib/charts/Narratives.svelte';
	import { narrativesUpper, narrativesMiddle, narrativesLower } from '#lib/data/narratives.js';
</script>

<div class="flex min-h-screen flex-col items-center justify-center bg-primary text-secondary">
	<h1 class="mb-4 text-4xl font-bold">Narrative Conflict</h1>
	<p class="text-md mb-8">Hover over the circles to how narratives are at odds.</p>
	<NarrativesChart {narrativesUpper} {narrativesMiddle} {narrativesLower} />
</div>




<div class="flex min-h-screen flex-col items-center justify-center bg-primary text-secondary">
	<h1 class="mb-4 text-4xl font-bold">Appeals and Trends</h1>
	<p class="text-md mb-8">Hover over the circles to see why they conflict.</p>
	<TimelineChart {trends} {appeals} />
</div>
