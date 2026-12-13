<script>
	import { scaleLinear, scaleTime } from 'd3-scale';

	let { narrativesUpper = [], narrativesMiddle = [], narrativesLower = [] } = $props();
	let activeTooltip = $state(null);
	let tooltipHideTimeout;

	const arrowId = $props.id();

	const width = 700;
	const height = 700;
	const margin = { top: 200, right: 200, bottom: 200, left: 200 };

	const textAtLineEndingPadding = 5;
	const lineEndingLength = 40;

	// const axesFontSize = "14px";

	let xScale = $derived(
		scaleTime()
			.domain([0, 5])
			.range([margin.left, width - margin.right])
	);

	let yScale = $derived(
		scaleLinear()
			.domain([0, 5])
			.nice()
			.range([height - margin.bottom, margin.top])
	);

	const lineLength = $derived(xScale(3) - xScale(0) + lineEndingLength);

	function showTooltip(text, transform) {
		clearTimeout(tooltipHideTimeout);
		activeTooltip = { text, transform };
	}

	function scheduleTooltipHide() {
		clearTimeout(tooltipHideTimeout);
		tooltipHideTimeout = setTimeout(() => {
			activeTooltip = null;
		}, 100);
	}

	function keepTooltipVisible() {
		clearTimeout(tooltipHideTimeout);
	}
</script>

<div class="chart-container  -my-20">
	<svg {width} {height} viewBox={`0 0 ${width} ${height}`} style="max-width: 100%; height: auto;">
		<defs>
			<marker
				id={arrowId}
				viewBox="0 0 18 18"
				refX="5"
				refY="9"
				markerWidth="8"
				markerHeight="10"
				orient="auto-start-reverse"
				class="fill-secondary"
			>
				<path d="M 0 0 L 18 9 L 0 18 z" />
			</marker>
		</defs>
		{#each narrativesMiddle as narrative, i}
			{#if narrative.title}
				<g transform="translate({xScale(1)}, {yScale(i * 2 + 1)})">
					<line
						x1={-lineEndingLength * 2}
						y1={0}
						x2={lineLength + lineEndingLength}
						y2={0}
						stroke-width="1.5"
						class="stroke-secondary"
						marker-end={`url(#${arrowId})`}
					/>
					<foreignObject
						class=""
						x={-textAtLineEndingPadding - lineEndingLength * 2 - 200}
						y={-10}
						width={200}
						height={200}
					>
						<div xmlns="http://www.w3.org/1999/xhtml" class="max-w-100px">
							<p class="fill-secondary text-right text-xs leading-4 font-bold">
								{narrative.title}
							</p>
						</div>
					</foreignObject>
				</g>
			{/if}
		{/each}

		{#each narrativesUpper as narrative, i}
			{#if narrative.title}
				<g transform="translate({xScale(1)}, {yScale(i + 3)}) rotate(45)">
					<line
						x1={-lineEndingLength}
						y1={0}
						x2={Math.hypot(lineLength, lineLength)}
						y2={0}
						stroke-width="1.5"
						class="stroke-secondary"
						marker-end={`url(#${arrowId})`}
					/>
					<foreignObject
						class=""
						x={-textAtLineEndingPadding - lineEndingLength - 200}
						y={-10}
						width={200}
						height={200}
					>
						<div xmlns="http://www.w3.org/1999/xhtml" class="max-w-100px">
							<p class="fill-secondary text-right text-xs leading-4 font-bold">
								{narrative.title}
							</p>
						</div>
					</foreignObject>
				</g>
			{/if}
		{/each}

		{#each narrativesLower as narrative, i}
			{#if narrative.title}
				<g transform="translate({xScale(1)}, {yScale(i)}) rotate(-45)">
					<line
						x1={-lineEndingLength}
						y1={0}
						x2={Math.hypot(lineLength, lineLength)}
						y2={0}
						stroke-width="1.5"
						class="stroke-secondary"
						marker-end={`url(#${arrowId})`}
					/>
					<foreignObject
						class=""
						x={-textAtLineEndingPadding - lineEndingLength - 200}
						y={-10}
						width={200}
						height={200}
					>
						<div xmlns="http://www.w3.org/1999/xhtml" class="max-w-100px">
							<p class="fill-secondary text-right text-xs leading-4 font-bold">
								{narrative.title}
							</p>
						</div>
					</foreignObject>
				</g>
			{/if}
		{/each}

		<!-- draw contra dots -->

		{#each narrativesUpper as narrative, i}
			{#if narrative.title}
				<g transform="translate({xScale(1)}, {yScale(i + 3)}) rotate(45)">
					{#each narrative.intersections as inter, j}
						{@const hyp = Math.sqrt((yScale(1) - yScale(2)) ** 2 + (yScale(1) - yScale(2)) ** 2)}
						<g
							class="intersection"
							transform="translate({inter.pos * hyp + hyp * i}, 0), rotate(-45)"
							onmouseenter={() =>
								showTooltip(
									inter.text,
									`translate(${xScale(1)}, ${yScale(i + 3)}) rotate(45) translate(${inter.pos * hyp + hyp * i}, 0) rotate(-45)`
								)}
							onmouseleave={scheduleTooltipHide}
						>
							{#if inter.type !== 'none'}
								<circle cx={0} cy={0} r={9} class="fill-secondary" />
								<foreignObject x={-5} y={-5} width={10} height={10}>
									<div xmlns="http://www.w3.org/1999/xhtml" class="circle-icon">
										{#if inter.type === 'contra'}
											<i class="fa-solid fa-xmark" aria-hidden="true"></i>
										{:else if inter.type === 'align'}
											<i class="fa-solid fa-check" aria-hidden="true"></i>
										{/if}
									</div>
								</foreignObject>
							{/if}
						</g>
					{/each}
				</g>
			{/if}
		{/each}

		{#each narrativesLower as narrative, i}
			{#if narrative.title}
				<g transform="translate({xScale(1)}, {yScale(i)}) rotate(-45)">
					{#each narrative.intersections as inter, j}
						{@const hyp = Math.sqrt((yScale(1) - yScale(2)) ** 2 + (yScale(1) - yScale(2)) ** 2)}
						<g
							class="intersection"
							transform="translate({inter.pos * hyp}, 0), rotate(45)"
							onmouseenter={() =>
								showTooltip(
									inter.text,
									`translate(${xScale(1)}, ${yScale(i)}) rotate(-45) translate(${inter.pos * hyp}, 0) rotate(45)`
								)}
							onmouseleave={scheduleTooltipHide}
						>
							{#if inter.type !== 'none'}
								<circle cx={0} cy={0} r={9} class="fill-secondary" />
								<foreignObject x={-5} y={-5} width={10} height={10}>
									<div xmlns="http://www.w3.org/1999/xhtml" class="circle-icon">
										{#if inter.type === 'contra'}
											<i class="fa-solid fa-xmark" aria-hidden="true"></i>
										{:else if inter.type === 'align'}
											<i class="fa-solid fa-check" aria-hidden="true"></i>
										{/if}
									</div>
								</foreignObject>
							{/if}
						</g>
					{/each}
				</g>
			{/if}
		{/each}

		{#if activeTooltip}
			<g
				class="tooltip-layer"
				transform={activeTooltip.transform}
				onmouseenter={keepTooltipVisible}
				onmouseleave={scheduleTooltipHide}
			>
				<foreignObject
					x={10}
					y={10}
					width={200}
					height={Math.ceil(activeTooltip.text.length / 12) * 20 + 16}
				>
					<div xmlns="http://www.w3.org/1999/xhtml" class="tooltip-content bg-tooltip shadow">
						<p class="text-xs">{activeTooltip.text}</p>
					</div>
				</foreignObject>
			</g>
		{/if}
	</svg>
</div>

<style>
	.tooltip-content {
		box-sizing: border-box;
		width: max-content;
		max-width: 200px;
		padding: 6px 8px;
		border-radius: 2px;
		font-size: 14px;
		line-height: 1.25;
		white-space: normal;
		overflow-wrap: anywhere;
	}

	.circle-icon {
		display: flex;
		width: 100%;
		height: 100%;
		align-items: center;
		justify-content: center;
		color: white;
		font-size: 12px;
	}
</style>
