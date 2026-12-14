<script>
	import { scaleLinear, scaleTime } from 'd3-scale';

	let { narrativesUpper = [], narrativesMiddle = [], narrativesLower = [] } = $props();
	let activeTooltip = $state(null);
	let activeLine = $state(null);
	let activeIntersection = $state(null);
	let tooltipHideTimeout;

	const arrowId = $props.id();

	const width = 1100;
	const height = 900;
	const margin = { top: 200, right: 400, bottom: 200, left: 400 };

	const textAtLineEndingPadding = 5;
	const lineEndingLength = 40;
	const labelCircleGap = 30;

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

	const lineLength = $derived(xScale(5) - xScale(0) + lineEndingLength);

	function labelOffsetFor(group, distance) {
		const lineStartOffset =
			group === 'middle' ? lineEndingLength * 2 : lineEndingLength;
		return distance + textAtLineEndingPadding + lineStartOffset - labelCircleGap;
	}

	function getIntersectingLines(x, y, sourceGroup, sourceIndex, sourceDistance) {
		const lines = [
			{
				group: sourceGroup,
				index: sourceIndex,
				offset: labelOffsetFor(sourceGroup, sourceDistance)
			}
		];
		const xOrigin = xScale(0);
		const xDistance = x - xOrigin;
		const isIncluded = (group, index) =>
			lines.some((line) => line.group === group && line.index === index);

		narrativesMiddle.forEach((narrative, index) => {
			const yPosition = yScale(index * 2 + 1);
			if (
				narrative.title &&
				Math.abs(y - yPosition) < 1 &&
				xDistance >= -lineEndingLength * 2 &&
				xDistance <= lineLength + lineEndingLength
			) {
				lines.push({
					group: 'middle',
					index,
					offset: labelOffsetFor('middle', xDistance)
				});
			}
		});

		narrativesUpper.forEach((narrative, index) => {
			const yPosition = yScale(index + 3);
			const distance = (xDistance + y - yPosition) / Math.SQRT2;
			if (
				narrative.title &&
				!isIncluded('upper', index) &&
				Math.abs(y - yPosition - xDistance) < 1 &&
				distance >= -lineEndingLength &&
				distance <= Math.hypot(lineLength, lineLength)
			) {
				lines.push({
					group: 'upper',
					index,
					offset: labelOffsetFor('upper', distance)
				});
			}
		});

		narrativesLower.forEach((narrative, index) => {
			const yPosition = yScale(index);
			const distance = (xDistance - (y - yPosition)) / Math.SQRT2;
			if (
				narrative.title &&
				!isIncluded('lower', index) &&
				Math.abs(y - yPosition + xDistance) < 1 &&
				distance >= -lineEndingLength &&
				distance <= Math.hypot(lineLength, lineLength)
			) {
				lines.push({
					group: 'lower',
					index,
					offset: labelOffsetFor('lower', distance)
				});
			}
		});

		return lines;
	}

	function isLineDimmed(group, index) {
		return activeLine !== null &&
			!activeLine.lines.some((line) => line.group === group && line.index === index);
	}

	function isIntersectionDimmed(group, index, intersectionIndex) {
		return activeIntersection !== null &&
			!(
				activeIntersection.group === group &&
				activeIntersection.index === index &&
				activeIntersection.intersectionIndex === intersectionIndex
			);
	}

	function getLabelWidth(group, index) {
		return 200 + getLineOffset(group, index);
	}

	function getLineOffset(group, index) {
		const line = activeLine?.lines.find(
			(line) => line.group === group && line.index === index
		);
		return line?.offset ?? 0;
	}

	function showTooltip(
		type,
		text,
		transform,
		group,
		index,
		intersectionIndex,
		distance,
		x,
		y
	) {
		clearTimeout(tooltipHideTimeout);
		const title =
			type === 'contra' ? 'Contradiction:' : type === 'align' ? 'Alignment:' : '';
		activeTooltip = { title, text, transform };
		activeIntersection = { group, index, intersectionIndex };
		activeLine = { lines: getIntersectingLines(x, y, group, index, distance) };
	}

	function scheduleTooltipHide() {
		clearTimeout(tooltipHideTimeout);
		tooltipHideTimeout = setTimeout(() => {
			activeTooltip = null;
			activeLine = null;
			activeIntersection = null;
		}, 100);
	}

	function keepTooltipVisible() {
		clearTimeout(tooltipHideTimeout);
	}
</script>

<div class="chart-container  -my-40">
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
		{#each narrativesMiddle as narrative, i}
			{#if narrative.title}
				{@const dashOffset = -getLineOffset('middle', i)}
				<g transform="translate({xScale(0)}, {yScale(i * 2 + 1)})">
					<line
						x1={-lineEndingLength * 2}
						y1={0}
						x2={lineLength + lineEndingLength}
						y2={0}
						stroke-dasharray={lineLength + lineEndingLength * 3}
						stroke-dashoffset={dashOffset}
						style:stroke-dashoffset={`${dashOffset}px`}
						stroke-width="1.5"
						class="narrative-line stroke-secondary"
						class:dimmed={isLineDimmed('middle', i)}
						marker-end={`url(#${arrowId})`}
					/>
				</g>
			{/if}
		{/each}

		{#each narrativesUpper as narrative, i}
			{#if narrative.title}
				{@const dashOffset = -getLineOffset('upper', i)}
				<g transform="translate({xScale(0)}, {yScale(i + 3)}) rotate(45)">
					<line
						x1={-lineEndingLength}
						y1={0}
						x2={Math.hypot(lineLength, lineLength)}
						y2={0}
						stroke-dasharray={Math.hypot(lineLength, lineLength) + lineEndingLength}
						stroke-dashoffset={dashOffset}
						style:stroke-dashoffset={`${dashOffset}px`}
						stroke-width="1.5"
						class="narrative-line stroke-secondary"
						class:dimmed={isLineDimmed('upper', i)}
						marker-end={`url(#${arrowId})`}
					/>
				</g>
			{/if}
		{/each}

		{#each narrativesLower as narrative, i}
			{#if narrative.title}
				{@const dashOffset = -getLineOffset('lower', i)}
				<g transform="translate({xScale(0)}, {yScale(i)}) rotate(-45)">
					<line
						x1={-lineEndingLength}
						y1={0}
						x2={Math.hypot(lineLength, lineLength)}
						y2={0}
						stroke-dasharray={Math.hypot(lineLength, lineLength) + lineEndingLength}
						stroke-dashoffset={dashOffset}
						style:stroke-dashoffset={`${dashOffset}px`}
						stroke-width="1.5"
						class="narrative-line stroke-secondary"
						class:dimmed={isLineDimmed('lower', i)}
						marker-end={`url(#${arrowId})`}
					/>
				</g>
			{/if}
		{/each}

		<!-- draw contra dots -->

		{#each narrativesUpper as narrative, i}
			{#if narrative.title}
				<g transform="translate({xScale(0)}, {yScale(i + 3)}) rotate(45)">
					{#each narrative.intersections as inter, j}
						{@const hyp = Math.sqrt((yScale(1) - yScale(2)) ** 2 + (yScale(1) - yScale(2)) ** 2)}
						{@const distance = inter.pos * hyp + hyp * i}
						<g
							class="intersection"
							class:dimmed={isIntersectionDimmed('upper', i, j)}
							transform="translate({distance}, 0), rotate(-45)"
							onmouseenter={() =>
								showTooltip(
									inter.type,
									inter.text,
									`translate(${xScale(1)}, ${yScale(i + 3)}) rotate(45) translate(${inter.pos * hyp + hyp * i}, 0) rotate(-45)`,
									'upper',
									i,
									j,
									distance,
									xScale(0) + distance / Math.SQRT2,
									yScale(i + 3) + distance / Math.SQRT2
								)}
							onmouseleave={scheduleTooltipHide}
						>
							{#if inter.type !== 'none'}
								<circle cx={0} cy={0} r={10} class="fill-secondary stroke-secondary stroke-2" />
									<foreignObject x={-10} y={-10} width={20} height={20}>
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
				<g transform="translate({xScale(0)}, {yScale(i)}) rotate(-45)">
					{#each narrative.intersections as inter, j}
						{@const hyp = Math.sqrt((yScale(1) - yScale(2)) ** 2 + (yScale(1) - yScale(2)) ** 2)}
						{@const distance = inter.pos * hyp}
						<g
							class="intersection"
							class:dimmed={isIntersectionDimmed('lower', i, j)}
							transform="translate({distance}, 0), rotate(45)"
							onmouseenter={() =>
								showTooltip(
									inter.type,
									inter.text,
									`translate(${xScale(1)}, ${yScale(i)}) rotate(-45) translate(${inter.pos * hyp}, 0) rotate(45)`,
									'lower',
									i,
									j,
									distance,
									xScale(0) + distance / Math.SQRT2,
									yScale(i) - distance / Math.SQRT2
								)}
							onmouseleave={scheduleTooltipHide}
						>
							{#if inter.type !== 'none'}
								<circle cx={0} cy={0} r={10} class="fill-secondary stroke-secondary stroke-2" />
									<foreignObject x={-10} y={-10} width={20} height={20}>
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

		{#each narrativesMiddle as narrative, i}
			{#if narrative.title}
				{@const labelWidth = getLabelWidth('middle', i)}
				<g transform="translate({xScale(0)}, {yScale(i * 2 + 1)})">
					<foreignObject
						class="line-label"
						class:dimmed={isLineDimmed('middle', i)}
						x={-textAtLineEndingPadding - lineEndingLength * 2 - 190}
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
							<p
								class="max-w-100px fill-secondary text-right text-xs leading-4 font-semibold bg-primary p-1 pl-3"
							>
								{narrative.title}
							</p>
						</div>
					</foreignObject>
				</g>
			{/if}
		{/each}
		{#each narrativesUpper as narrative, i}
			{#if narrative.title}
				{@const labelWidth = getLabelWidth('upper', i)}
				<g transform="translate({xScale(0)}, {yScale(i + 3)}) rotate(45)">
					<foreignObject
						class="line-label"
						class:dimmed={isLineDimmed('upper', i)}
						x={-textAtLineEndingPadding - lineEndingLength - 190}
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
							<p
								class="max-w-100px fill-secondary text-right text-xs leading-4 font-semibold bg-primary p-1 pl-3"
							>
								{narrative.title}
							</p>
						</div>
					</foreignObject>
				</g>
			{/if}
		{/each}
		{#each narrativesLower as narrative, i}
			{#if narrative.title}
				{@const labelWidth = getLabelWidth('lower', i)}
				<g transform="translate({xScale(0)}, {yScale(i)}) rotate(-45)">
					<foreignObject
						class="line-label"
						class:dimmed={isLineDimmed('lower', i)}
						x={-textAtLineEndingPadding - lineEndingLength - 190}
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
							<p
								class="max-w-100px fill-secondary text-right text-xs leading-4 font-semibold bg-primary p-1 pl-3"
							>
								{narrative.title}
							</p>
						</div>
					</foreignObject>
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
					x={-45}
					y={15}
					width={300}
					height={Math.ceil((activeTooltip.title.length + activeTooltip.text.length) / 12) * 20 + 16}
				>
					<div xmlns="http://www.w3.org/1999/xhtml" class="tooltip-content bg-tooltip shadow">
						{#if activeTooltip.title}
						<p class="text-xs font-bold">{activeTooltip.title}</p>
						{/if}
						<p class="text-xs">
							{activeTooltip.text ? ` ${activeTooltip.text}` : ''}
						</p>
					</div>
				</foreignObject>
			</g>
		{/if}
	</svg>
</div>

<style>
	.narrative-line {
		transition:
			opacity var(--chart-transition),
			stroke-dashoffset var(--chart-transition);
	}

	.intersection {
		transition: opacity var(--chart-transition);
	}

	.line-label {
		transition:
			opacity var(--chart-transition),
			width var(--chart-transition);
	}

	.line-label-content {
		transition: width var(--chart-transition);
	}

	.narrative-line.dimmed,
	.line-label.dimmed,
	.intersection.dimmed {
		opacity: 0.1;
	}

	.tooltip-content {
		box-sizing: border-box;
		width: max-content;
		max-width: 300px;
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
