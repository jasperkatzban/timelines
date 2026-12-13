<script>
	import { intersection } from 'd3';
	import { scaleLinear, scaleTime } from 'd3-scale';

	let { trends = [], appeals = [] } = $props();

	const arrowId = $props.id();

	const width = 1440;
	const height = 600;
	const margin = { top: 50, right: 450, bottom: 200, left: 200 };

	const textAtLineEndingPadding = 5;
	const lineEndingLength = 40;

	// const axesFontSize = "14px";

	let xScale = $derived(
		scaleTime()
			.domain([0, trends.length - 1])
			.range([margin.left, width - margin.right])
	);

	let yScale = $derived(
		scaleLinear()
			.domain([0, appeals.length - 1])
			.nice()
			.range([height - margin.bottom, margin.top])
	);
</script>

<div class="chart-container">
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

		<foreignObject x={margin.left + 175} y={yScale(0) + margin.bottom - 40} width={200} height={50}>
			<div>
				<p class="text-s fill-secondary text-center font-bold">Trends</p>
			</div>
		</foreignObject>

		<foreignObject x={margin.left - 25} y={yScale(appeals.length - 1) - 20} width={200} height={50}>
			<div>
				<p class="text-s fill-secondary text-left font-bold">Appeals</p>
			</div>
		</foreignObject>

		<foreignObject x={margin.left + 40} y={yScale(appeals.length - 1) - 15} width={100} height={50}>
			<div>
				<p class="fill-secondary text-right text-xs font-bold">Workers</p>
			</div>
		</foreignObject>
		<g transform="translate({margin.left + 170}, {yScale(appeals.length - 1) - 10}) rotate(135)">
			<line
				x1={0}
				y1={0}
				x2={Math.sqrt(yScale(appeals.length - 1) ** 2 + yScale(appeals.length - 1) ** 2)}
				y2={0}
				stroke-width="2"
				class="stroke-secondary"
			/>
		</g>
		<foreignObject x={margin.left - 45} y={yScale(7) - 15} width={100} height={50}>
			<div>
				<p class="fill-secondary text-right text-xs font-bold">Both Classes</p>
			</div>
		</foreignObject>
		<g transform="translate({margin.left + 85}, {yScale(appeals.length - 4) - 10}) rotate(135)">
			<line
				x1={0}
				y1={0}
				x2={Math.sqrt(yScale(appeals.length - 2) ** 2 + yScale(appeals.length - 2) ** 2)}
				y2={0}
				stroke-width="2"
				class="stroke-secondary"
			/>
		</g>

		<foreignObject x={margin.left - 175} y={yScale(3) - 15} width={100} height={50}>
			<div class=" w-full">
				<p class="fill-secondary text-right text-xs font-bold">Elite</p>
			</div>
		</foreignObject>
		<g transform="translate({margin.left - 50}, {yScale(appeals.length - 8) - 10}) rotate(135)">
			<line
				x1={0}
				y1={0}
				x2={Math.sqrt(yScale(appeals.length - 3) ** 2 + yScale(appeals.length - 3) ** 2)}
				y2={0}
				stroke-width="2"
				class="stroke-secondary"
			/>
		</g>

		{#each trends as trend, i}
			{#if trend.title}
				<g transform="translate({xScale(i)}, {yScale(0)}) rotate(-45)">
					<line
						x1={-lineEndingLength}
						y1={0}
						x2={Math.sqrt((yScale(0) - margin.top) ** 2 + (yScale(0) - margin.top) ** 2) +
							lineEndingLength}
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
								{trend.title}
							</p>
						</div>
					</foreignObject>
				</g>
			{/if}
		{/each}

		{#each appeals as appeal, i}
			{#if appeal.title}
				<g transform="translate({yScale(-i) - yScale(0)}, {yScale(i)})">
					<line
						x1={xScale(0) - lineEndingLength}
						y1={0}
						x2={xScale(trends.length - 1) + lineEndingLength}
						y2={0}
						stroke-width="1.5"
						class="stroke-secondary"
						marker-end={`url(#${arrowId})`}
					/>
					<foreignObject
						class="flex bg-amber-800"
						x={xScale(0) - lineEndingLength - textAtLineEndingPadding - 118}
						y={-15}
						width={118}
						height={30}
					>
						<div xmlns="http://www.w3.org/1999/xhtml" class="flex h-full items-center">
							<div class="w-full">
								<p class="text-right text-xs/3.5 font-bold">
									{appeal.title}
								</p>
							</div>
						</div>
					</foreignObject>
					{#each trends as trend, j}
						{#if trend.title}
							{@const inter = appeal.intersections.filter((intersection) => {
								return intersection.trendUuid === trend.uuid;
							})[0]}
							<g class="intersection" transform="translate({xScale(j)}, 0)">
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
								<foreignObject
									class="intersection-label"
									x={(xScale(j) > 800 && yScale(i) < 250? -210 : 10)}
									y={10}
									width={200}
									height={Math.ceil(inter.text.length / 12) * 20 + 16}
								>
									<div
										xmlns="http://www.w3.org/1999/xhtml"
										class="tooltip-content bg-tooltip shadow"
									>
										<p class="text-xs">
											{inter.text}
										</p>
									</div>
								</foreignObject>
							{/if}
						</g>
						
						{/if}
					{/each}
					{#each appeal.intersections as intersection, j}
						<!-- <g class="intersection" transform="translate({xScale(j)}, 0)">
							{#if intersection.type !== 'none'}
								<circle cx={0} cy={0} r={9} class="fill-secondary" />
								<foreignObject x={-5} y={-5} width={10} height={10}>
									<div xmlns="http://www.w3.org/1999/xhtml" class="circle-icon">
										{#if intersection.type === 'contra'}
											<i class="fa-solid fa-xmark" aria-hidden="true"></i>
										{:else if intersection.type === 'align'}
											<i class="fa-solid fa-check" aria-hidden="true"></i>
										{/if}
									</div>
								</foreignObject>
								<foreignObject
									class="intersection-label"
									x={10}
									y={10}
									width={200}
									height={Math.ceil(intersection.text.length / 12) * 20 + 16}
								>
									<div
										xmlns="http://www.w3.org/1999/xhtml"
										class="tooltip-content bg-tooltip shadow"
									>
										<p class="text-xs">
											{intersection.text}
										</p>
									</div>
								</foreignObject>
							{/if}
						</g> -->
					{/each}
				</g>
			{/if}
		{/each}
	</svg>
</div>

<style>
	.intersection-label {
		visibility: hidden;
	}

	.intersection:hover .intersection-label {
		visibility: visible;
	}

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
