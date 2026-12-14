<script>
	import { scaleLinear, scaleTime } from 'd3-scale';

	let { trends = [], appeals = [] } = $props();
	let activeIntersection = $state(null);
	let intersectionHideTimeout;

	const arrowId = $props.id();

	const width = 1440;
	const height = 600;
	const margin = { top: 100, right: 425, bottom: 150, left: 200 };

	const textAtLineEndingPadding = 5;
	const lineEndingLength = 40;
	const labelCircleGap = 30;
	const categoryArchCurveRatio = 0.12;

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

	function getCategoryArchPath(index, lengthAdjustment = 0) {
		const y = yScale(index);
		const length = Math.sqrt(y ** 2 + y ** 2) + lengthAdjustment;
		return `M 0 0 Q ${length / 2} ${length * categoryArchCurveRatio} ${length} 0`;
	}

	function getTrendLabelOffset(index) {
		if (activeIntersection?.trendIndex !== index) return 0;
		const rowDistance = yScale(0) - yScale(activeIntersection.appealIndex);
		const lineDistance = Math.SQRT2 * rowDistance;
		return lineDistance + textAtLineEndingPadding + lineEndingLength - labelCircleGap;
	}

	function getAppealLabelOffset(index) {
		if (activeIntersection?.appealIndex !== index) return 0;
		return (
			xScale(activeIntersection.trendIndex) -
			xScale(0) +
			textAtLineEndingPadding +
			lineEndingLength -
			labelCircleGap
		);
	}

	function showIntersection(appealIndex, trendIndex) {
		clearTimeout(intersectionHideTimeout);
		activeIntersection = { appealIndex, trendIndex };
	}

	function scheduleIntersectionHide() {
		clearTimeout(intersectionHideTimeout);
		intersectionHideTimeout = setTimeout(() => {
			activeIntersection = null;
		}, 100);
	}
</script>

<div class="chart-container">
	<svg
		{width}
		{height}
		viewBox={`0 0 ${width} ${height}`}
		style="--chart-transition: 350ms ease-out; max-width: 100%; height: auto;"
	>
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

		<!-- trends -->
		{#each trends as trend, i}
			{#if trend.title}
				{@const lineEndX =
					Math.sqrt((yScale(0) - margin.top) ** 2 + (yScale(0) - margin.top) ** 2) +
					lineEndingLength}
				{@const labelOffset = getTrendLabelOffset(i)}
				{@const dashOffset = -labelOffset}
				{@const labelWidth = 200 + labelOffset}
				<g transform="translate({xScale(i)}, {yScale(0)}) rotate(-45)">
					<line
						x1={-lineEndingLength}
						y1={0}
						x2={lineEndX}
						y2={0}
						stroke-dasharray={lineEndX + lineEndingLength}
						stroke-dashoffset={dashOffset}
						style:stroke-dashoffset={`${dashOffset}px`}
						stroke-width="1.5"
						class="chart-line stroke-secondary"
						class:dimmed={activeIntersection !== null && activeIntersection.trendIndex !== i}
						marker-end={`url(#${arrowId})`}
					/>
					<foreignObject
						class="line-label"
						class:dimmed={activeIntersection !== null && activeIntersection.trendIndex !== i}
						x={-textAtLineEndingPadding - lineEndingLength - 200}
						y={-13}
						width={labelWidth}
						height={200}
						style={`width: ${labelWidth}px`}
					>
						<div
							xmlns="http://www.w3.org/1999/xhtml"
							class="line-label-content flex justify-end"
							style={`width: ${labelWidth}px`}
						>
							<p class="bg-primary p-1 text-right text-xs/3.5 font-semibold fill-secondary">
								{trend.title}
							</p>
						</div>
					</foreignObject>
				</g>
			{/if}
		{/each}

		<!-- appeals -->
		{#each appeals as appeal, i}
			{#if appeal.title}
				{@const labelOffset = getAppealLabelOffset(i)}
				{@const dashOffset = -labelOffset}
				{@const labelWidth = 118 + labelOffset}
				<g transform="translate({yScale(-i) - yScale(0)}, {yScale(i)})">
					<line
						x1={xScale(0) - lineEndingLength}
						y1={0}
						x2={xScale(trends.length - 1) + lineEndingLength}
						y2={0}
						stroke-dasharray={xScale(trends.length - 1) - xScale(0) + lineEndingLength * 2}
						stroke-dashoffset={dashOffset}
						style:stroke-dashoffset={`${dashOffset}px`}
						stroke-width="1.5"
						class="chart-line stroke-secondary"
						class:dimmed={activeIntersection !== null && activeIntersection.appealIndex !== i}
						marker-end={`url(#${arrowId})`}
					/>
					<foreignObject
						class="line-label"
						class:dimmed={activeIntersection !== null && activeIntersection.appealIndex !== i}
						x={xScale(0) - lineEndingLength - textAtLineEndingPadding - 118}
						y={-15}
						width={labelWidth}
						height={30}
						style={`width: ${labelWidth}px`}
					>
						<div
							xmlns="http://www.w3.org/1999/xhtml"
							class="line-label-content flex h-full items-center justify-end"
							style={`width: ${labelWidth}px`}
						>
							<div class="flex w-full justify-end">
								<p class="max-w-[120px] bg-primary p-1 text-right text-xs/3.5 font-[500] fill-secondary">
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
							{@const tooltipTitle =
								inter.type === 'contra'
									? 'Contradiction:'
									: inter.type === 'align'
										? 'Alignment:'
										: inter.type ==='mix' 
										? "It's Complicated:" : ''}
							<g
								class="intersection"
								class:dimmed={activeIntersection !== null &&
									(activeIntersection.appealIndex !== i || activeIntersection.trendIndex !== j)}
								transform="translate({xScale(j)}, 0)"
								onmouseenter={() => showIntersection(i, j)}
								onmouseleave={scheduleIntersectionHide}
							>
								{#if inter.type !== 'none'}
									<circle cx={0} cy={0} r={10} class="fill-secondary stroke-secondary stroke-2" />
									<foreignObject x={-10} y={-10} width={20} height={20}>
										<div xmlns="http://www.w3.org/1999/xhtml" class="circle-icon">
											{#if inter.type === 'contra'}
												<i class="fa-solid fa-xmark text-white" aria-hidden="true"></i>
											{:else if inter.type === 'align'}
												<i class="fa-solid fa-check text-white" aria-hidden="true"></i>
												{:else if inter.type === 'mix'}
												<i class="fa-solid fa-shuffle text-white" aria-hidden="true"></i>
											{/if}
										</div>
									</foreignObject>
									<foreignObject
										class="intersection-label"
										x={xScale(j) > 800 && yScale(i) < 250 ? -210 : 10}
										y={10}
										width={200}
										height={Math.ceil((tooltipTitle.length + inter.text.length) / 12) * 20 + 16}
									>
										<div
											xmlns="http://www.w3.org/1999/xhtml"
											class="tooltip-content bg-tooltip shadow"
										>
											{#if tooltipTitle}
												<p class="text-xs font-bold">{tooltipTitle}</p>
											{/if}
											<p class="text-xs">
												{inter.text ? ` ${inter.text}` : ''}
											</p>
										</div>
									</foreignObject>
								{/if}
							</g>
						{/if}
					{/each}
				</g>
			{/if}
		{/each}

		<!-- labels -->

		<foreignObject x={margin.left + 40} y={yScale(appeals.length - 1) - 15} width={100} height={50}>
			<div>
				<p
					class="context-label fill-secondary text-right text-xs"
					class:dimmed={activeIntersection !== null}
				>
					Appeals to Workers &nbsp;&nbsp;&nbsp;
				</p>
			</div>
		</foreignObject>
		<g
			class="context-line"
			class:dimmed={activeIntersection !== null}
			transform="translate({margin.left + 170}, {yScale(appeals.length - 1) - 10}) rotate(135)"
		>
			<path
				d={getCategoryArchPath(appeals.length + 1)}
				fill="none"
				stroke-width="1"
				stroke-opacity="1"
				class="stroke-secondary"
			/>
		</g>
		<foreignObject x={margin.left - 65} y={yScale(7) - 15} width={100} height={50}>
			<div>
				<p
					class="context-label fill-secondary text-right text-xs"
					class:dimmed={activeIntersection !== null}
				>
					Appeals to <br> Both Classes &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
				</p>
			</div>
		</foreignObject>
		<g
			class="context-line"
			class:dimmed={activeIntersection !== null}
			transform="translate({margin.left + 70}, {yScale(appeals.length - 4) - 10}) rotate(135)"
		>
			<path
				d={getCategoryArchPath(appeals.length)}
				fill="none"
				stroke-width="1"
				stroke-opacity="1"
				class="stroke-secondary"
			/>
		</g>

		<foreignObject x={margin.left - 200} y={yScale(3) - 15} width={100} height={50}>
			<div class=" w-full">
				<p
					class="context-label fill-secondary text-right text-xs"
					class:dimmed={activeIntersection !== null}
				>
					Appeals to <br>The Elite &nbsp;&nbsp;&nbsp;&nbsp;
				</p>
			</div>
		</foreignObject>
		<g
			class="context-line"
			class:dimmed={activeIntersection !== null}
			transform="translate({margin.left - 65}, {yScale(appeals.length - 8) - 10}) rotate(135)"
		>
			<path
				d={getCategoryArchPath(appeals.length - 1, -20)}
				fill="none"
				stroke-width="1"
				stroke-opacity="1"
				class="stroke-secondary"
			/>
		</g>

		<g transform="translate({xScale(18)}, {yScale(0)})">
			<line
				x1={0}
				y1={0}
				x2={200}
				y2={0}
				stroke-width="1"
				class="chart-line stroke-secondary"
				class:dimmed={activeIntersection !== null}
				marker-end={`url(#${arrowId})`}
			/>
			<foreignObject
				class="line-label"
				// class:dimmed={activeIntersection !== null && activeIntersection.trendIndex !== i}
				x={35}
				y={-12}
				width={100}
				height={200}
			>
				<div xmlns="http://www.w3.org/1999/xhtml" class="line-label-content flex justify-end">
					<p
						class="context-label bg-primary fill-secondary p-1 text-right leading-4 text-sm uppercase"
						class:dimmed={activeIntersection !== null}
					>
						Appeals
					</p>
				</div>
			</foreignObject>
		</g>

		<g transform="translate({xScale(18)}, {yScale(0)}) rotate(-45)">
			<line
				x1={0}
				y1={0}
				x2={200}
				y2={0}
				stroke-width="1"
				class="chart-line stroke-secondary"
				class:dimmed={activeIntersection !== null}
				marker-end={`url(#${arrowId})`}
			/>
			<foreignObject
				class="line-label"
				// class:dimmed={activeIntersection !== null && activeIntersection.trendIndex !== i}
				x={35}
				y={-12}
				width={100}
				height={200}
			>
				<div xmlns="http://www.w3.org/1999/xhtml" class="line-label-content flex justify-end">
					<p
						class="context-label bg-primary fill-secondary p-1 text-right leading-4 uppercase text-sm"
						class:dimmed={activeIntersection !== null}
					>
						Trends
					</p>
				</div>
			</foreignObject>
		</g>
	</svg>
</div>

<style>
	.chart-line {
		transition:
			opacity var(--chart-transition),
			stroke-dashoffset var(--chart-transition);
	}

	.line-label {
		transition:
			opacity var(--chart-transition),
			width var(--chart-transition);
	}

	.line-label-content {
		transition: width var(--chart-transition);
	}

	.context-label,
	.intersection {
		transition: opacity var(--chart-transition);
	}

	.context-line {
		transition: opacity var(--chart-transition);
	}

	.chart-line.dimmed,
	.line-label.dimmed,
	.context-label.dimmed,
	.intersection.dimmed,
	.context-line.dimmed {
		opacity: 0.1;
	}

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
