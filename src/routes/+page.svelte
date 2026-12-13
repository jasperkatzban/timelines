<script>
	import TimelineChart from '#lib/charts/TrendsAppeals.svelte';
	import { trends, appeals } from '#lib/data/trends-appeals.js';

	// import NarrativesChart from '#lib/charts/NarrativeChart.svelte';
	import { narrativesUpper, narrativesMiddle, narrativesLower } from '#lib/data/narratives.js';

</script>

<div class="flex flex-col items-center justify-center min-h-screen bg-primary text-secondary">
    <h1 class="text-4xl font-bold mb-4">Appeals and Trends</h1>
    <p class="text-md mb-8">Hover over the circles to see why they conflict.</p>
    <TimelineChart {trends} {appeals} />
</div>

<!-- <div class="flex flex-col items-center justify-center min-h-screen bg-primary text-secondary">
    <NarrativesChart {trends} {appeals} />
</div> -->