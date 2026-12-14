<script>
	import { onMount } from 'svelte';
	import { csvParse, scaleLinear } from 'd3';

	const themes = [
		'Political aestheticization',
		'Capital preservation',
		'Social hierarchy',
		'Elite coalition',
		'Racialized exclusion',
		'Democratic capture',
		'Mass mobilization',
		'Ideological opportunism',
		'Anti-left counterrevolution',
		'Totalizing state',
		'Nationalist renewal',
		'Imperial expansion',
		'Militarism',
		'Violent repression',
		'Propaganda / mythmaking',
		'Leader cult',
		'Historical sanitization'
	];
	const allowedStances = new Set(['align', 'contra', 'neutral']);

	const width = 1700;
	const rowHeight = 42;
	const margin = { top: 110, right: 330, bottom: 280, left: 330 };
	const height = margin.top + themes.length * rowHeight + margin.bottom;
	const plotBottom = height - margin.bottom;
	const tooltipWidth = 440;
	const tooltipHeight = 250;
	const themeLabelX = margin.left - 18;
	const yearAxisStart = margin.left + 30;
	const compressedPeriod = { start: 1940, end: 2000, displayLength: 5 };
	const minimumNodeSpacing = 26;

	function compressYear(year) {
		if (year <= compressedPeriod.start) return year;
		if (year < compressedPeriod.end) {
			return (
				compressedPeriod.start +
				((year - compressedPeriod.start) / (compressedPeriod.end - compressedPeriod.start)) *
					compressedPeriod.displayLength
			);
		}
		return year - (compressedPeriod.end - compressedPeriod.start - compressedPeriod.displayLength);
	}

	/** @typedef {{ author: string, year: number, referencePeriod: string, fullText: string, stances: Record<string, string> }} Definition */
	/** @type {Definition[]} */
	let definitions = $state([]);
	let loading = $state(true);
	let loadError = $state('');
	let activeDefinition = $state(null);
	let tooltipHideTimeout = null;

	function showDefinition(definition) {
		if (tooltipHideTimeout) clearTimeout(tooltipHideTimeout);
		tooltipHideTimeout = null;
		activeDefinition = definition;
	}

	function hideDefinitionSoon() {
		if (tooltipHideTimeout) clearTimeout(tooltipHideTimeout);
		tooltipHideTimeout = setTimeout(() => {
			activeDefinition = null;
			tooltipHideTimeout = null;
		}, 150);
	}

	onMount(async () => {
		try {
			const response = await fetch('/processed-data/definitions.csv');
			if (!response.ok) {
				throw new Error(`Request failed with status ${response.status}`);
			}

			const csv = csvParse(await response.text());
			const missingThemes = themes.filter((theme) => !csv.columns.includes(theme));
			if (missingThemes.length > 0) {
				throw new Error(`Missing theme columns: ${missingThemes.join(', ')}`);
			}

			definitions = csv
				.filter((row) => row.Author?.trim())
				.map((row) => {
					const yearText = row.Year?.trim() ?? '';
					const year = Number(yearText);
					if (!yearText || !Number.isInteger(year)) {
						throw new Error(`Invalid publication year for ${row.Author}: ${yearText}`);
					}

					const stances = Object.fromEntries(
						themes.map((theme) => {
							const stance = row[theme]?.trim() ?? '';
							if (!allowedStances.has(stance)) {
								throw new Error(`Invalid ${theme} stance for ${row.Author}: ${stance}`);
							}
							return [theme, stance];
						})
					);

					return {
						author: row.Author.trim(),
						year,
						referencePeriod: row['Reference Period']?.trim() ?? '',
						fullText: row['Definition Full Text']?.trim() ?? '',
						stances
					};
				});
		} catch (error) {
			console.error('Unable to load definition visualization data.', error);
			loadError = error instanceof Error ? error.message : String(error);
		} finally {
			loading = false;
		}
	});

	let yearDomain = $derived.by(() => {
		const years = definitions.map((definition) => definition.year);
		if (years.length === 0) return [1920, 2030];
		return [Math.floor(Math.min(...years) / 10) * 10, Math.ceil(Math.max(...years) / 10) * 10];
	});
	let xScale = $derived.by(() => {
		const scale = scaleLinear()
			.domain(yearDomain.map(compressYear))
			.range([yearAxisStart, width - margin.right]);
		return (year) => scale(compressYear(year));
	});
	const yScale = scaleLinear()
		.domain([0, themes.length - 1])
		.range([margin.top + rowHeight / 2, plotBottom - rowHeight / 2]);
	let orderedDefinitions = $derived.by(() =>
		[...definitions].sort((a, b) => {
			const periodRange = (period) => {
				const [start, end] = period.split('-');
				return [
					Number(start) || Number.POSITIVE_INFINITY,
					end ? Number(end) : Number.POSITIVE_INFINITY
				];
			};
			const [aStart, aEnd] = periodRange(a.referencePeriod);
			const [bStart, bEnd] = periodRange(b.referencePeriod);
			if (aStart !== bStart) return aStart - bStart;
			if (aEnd !== bEnd) return aEnd - bEnd;
			return (a.year ?? Number.POSITIVE_INFINITY) - (b.year ?? Number.POSITIVE_INFINITY);
		})
	);

	let definitionLabels = $derived.by(() => {
		const labels = [];
		const definitionsByYear = new Map();
		for (const definition of orderedDefinitions) {
			const year = definition.year;
			const group = definitionsByYear.get(year) ?? [];
			group.push(definition);
			definitionsByYear.set(year, group);
		}

		const groups = [...definitionsByYear.entries()].sort(([yearA], [yearB]) => yearA - yearB);
		let previousGroupRight = Number.NEGATIVE_INFINITY;
		for (const [year, group] of groups) {
			const center = xScale(year);
			const halfNodeSpan = ((group.length - 1) * minimumNodeSpacing) / 2;
			const groupShift = Math.max(
				0,
				previousGroupRight + minimumNodeSpacing - (center - halfNodeSpan)
			);
			const adjustedCenter = center + groupShift;
			for (const [index, definition] of group.entries()) {
				const centeredIndex = index - (group.length - 1) / 2;
				const nodeX = adjustedCenter + centeredIndex * minimumNodeSpacing;
				const topThemeIndex = themes.findIndex(
					(theme) => definition.stances[theme] !== 'neutral'
				);
				labels.push({
					definition,
					text: definition.author,
					nodeX,
					x: nodeX + 22,
					y: yScale(Math.max(0, topThemeIndex)) - 30,
					yearY: plotBottom + 10
				});
			}
			previousGroupRight = adjustedCenter + halfNodeSpan;
		}
		return labels.sort((a, b) => a.x - b.x);
	});
	let activeLabel = $derived.by(
		() => definitionLabels.find((label) => label.definition === activeDefinition) ?? null
	);
	let labelPositions = $derived.by(
		() =>
			new Map(
				definitionLabels.map((label) => [
					label.definition,
					{
						nodeX: label.nodeX,
						labelX: label.x,
						labelY: label.y,
						yearY: label.yearY
					}
				])
			)
	);
	let points = $derived.by(() => {
		const pointsByCell = new Map();
		for (const definition of definitions) {
			const x = labelPositions.get(definition)?.nodeX ?? xScale(definition.year);
			for (const [themeIndex, theme] of themes.entries()) {
				const stance = definition.stances[theme];
				if (stance === 'neutral') continue;

				const cell = `${definition.year}:${theme}`;
				const entries = pointsByCell.get(cell) ?? [];
				entries.push({ definition, theme, themeIndex, stance, x });
				pointsByCell.set(cell, entries);
			}
		}

		return [...pointsByCell.entries()].flatMap(([cell, entries]) =>
			entries.map((entry) => ({
				...entry,
				offset: 0,
				key: `${cell}:${entry.definition.author}:${entry.definition.referencePeriod}`
			}))
		);
	});

	let definitionLines = $derived.by(() => {
		const pointsByDefinition = new Map();
		for (const point of points) {
			const definitionPoints = pointsByDefinition.get(point.definition) ?? [];
			definitionPoints.push(point);
			pointsByDefinition.set(point.definition, definitionPoints);
		}

		return [...pointsByDefinition.entries()].map(([definition, definitionPoints]) => {
			const topPoint = definitionPoints.reduce((top, point) =>
				point.themeIndex < top.themeIndex ? point : top
			);
			const bottomPoint = definitionPoints.reduce((bottom, point) =>
				point.themeIndex > bottom.themeIndex ? point : bottom
			);
			const labelPosition = labelPositions.get(definition);
			return {
				definition,
				x: labelPosition?.nodeX ?? xScale(definition.year),
				segments: definitionPoints.slice(1).map((point, index) => {
					const previousPoint = definitionPoints[index];
					return {
						y1: yScale(previousPoint.themeIndex) + previousPoint.offset,
						y2: yScale(point.themeIndex) + point.offset
					};
				}),
				authorStem: labelPosition
					? {
							y: yScale(topPoint.themeIndex) + topPoint.offset - 9,
							labelY: labelPosition.labelY + 9,
							labelX: labelPosition.labelX - 5
						}
					: null,
				yearStem: labelPosition
					? {
							y: yScale(bottomPoint.themeIndex) + bottomPoint.offset + 9,
							labelY: labelPosition.yearY
						}
					: null
			};
		});
	});
</script>

<div class="chart-container">
	{#if loading || loadError}
		<p class="chart-status text-sm">
			{loading ? 'Loading definitions…' : `Unable to load definitions: ${loadError}`}
		</p>
	{:else}
		<div class="chart-frame">
			<svg
				{width}
				{height}
				viewBox={`0 0 ${width} ${height}`}
				role="img"
				aria-label="Definitions by publication year and theme"
				style="--chart-transition: 350ms ease-out;"
			>
				{#each themes as theme, i}
					<line
						x1={margin.left}
						y1={yScale(i)}
						x2={width - margin.right}
						y2={yScale(i)}
						class="theme-gridline"
					/>
					<text
						x={themeLabelX}
						y={yScale(i)}
						text-anchor="end"
						dominant-baseline="middle"
						class="theme-label text-sm font-semibold"
					>
						{theme}
					</text>
				{/each}

				<line
					x1={margin.left}
					y1={plotBottom}
					x2={width - margin.right}
					y2={plotBottom}
					class="axis-line"
				/>
				<text
					x={(margin.left + width - margin.right) / 2}
					y={plotBottom + 100}
					text-anchor="middle"
					class="axis-title uppercase text-md"
				>
					Year
				</text>

				{#each definitionLines as series}
					{@const x = series.x}
					{#each series.segments as segment}
						<line
							x1={x}
							y1={segment.y1}
							x2={x}
							y2={segment.y2}
							stroke-width="2"
							class="definition-connector stroke-secondary"
						/>
					{/each}
					{#if series.authorStem}
						<line
							x1={x}
							y1={series.authorStem.y}
							x2={x}
							y2={series.authorStem.labelY}
							stroke-width="2"
							class="definition-connector stroke-secondary"
						/>
						{#if series.authorStem.labelX !== x}
							<line
								x1={x}
								y1={series.authorStem.labelY}
								x2={series.authorStem.labelX}
								y2={series.authorStem.labelY}
								stroke-width="2"
								class="definition-connector stroke-secondary"
							/>
						{/if}
					{/if}
					{#if series.yearStem}
						<line
							x1={x}
							y1={series.yearStem.y}
							x2={x}
							y2={series.yearStem.labelY}
							stroke-width="2"
							class="definition-connector stroke-secondary"
						/>
					{/if}
				{/each}

				{#each points as point (point.key)}
					<g
						class="definition-point"
						transform="translate({point.x}, {yScale(point.themeIndex) + point.offset})"
						aria-label={`${point.definition.author}, ${point.definition.year}, ${point.theme}: ${point.stance}`}
					>
						<circle cx="0" cy="0" r="9" class="fill-secondary stroke-secondary stroke-2" />
						<foreignObject x="-9" y="-9" width="18" height="18">
							<div xmlns="http://www.w3.org/1999/xhtml" class="circle-icon">
								{#if point.stance === 'align'}
									<i class="fa-solid fa-check" aria-hidden="true"></i>
								{:else}
									<i class="fa-solid fa-xmark" aria-hidden="true"></i>
								{/if}
							</div>
						</foreignObject>
					</g>
				{/each}

				{#each definitionLabels as label}
					<text
						x={label.nodeX}
						y={label.yearY+15}
						text-anchor="start"
						transform={`rotate(45 ${label.nodeX} ${label.yearY})`}
						class="author-year text-sm font-semibold"
					>
						{label.definition.year}
					</text>
				{/each}

				{#each definitionLabels as label}
					<g
						class="author-label"
						tabindex="0"
						role="button"
						aria-label={`Show definition by ${label.text}, reference period ${label.definition.referencePeriod}`}
						onmouseenter={() => showDefinition(label.definition)}
						onmouseleave={hideDefinitionSoon}
						onfocus={() => showDefinition(label.definition)}
						onblur={hideDefinitionSoon}
					>
						<text
							x={label.x}
							y={label.y+14}
							text-anchor="start"
							stroke-width="8"
							paint-order="stroke"
							class="author-text text-sm font-semibold stroke-primary"
						>
							{label.text}
						</text>
					</g>
				{/each}
				{#if activeDefinition && activeLabel}
					<foreignObject
						x={Math.min(activeLabel.x, width - tooltipWidth)-8}
						y={activeLabel.y + 20}
						width={tooltipWidth}
						height={tooltipHeight}
						onpointerenter={() => showDefinition(activeLabel.definition)}
						onpointerleave={hideDefinitionSoon}
					>
						<div xmlns="http://www.w3.org/1999/xhtml" class="tooltip-content bg-tooltip shadow">
							<!-- <p class="text-xs font-bold">{activeDefinition.author}</p> -->
							<p class="definition-text text-xs">{activeDefinition.fullText}</p>
						</div>
					</foreignObject>
				{/if}
			</svg>
		</div>
	{/if}
</div>

<style>
	.chart-container {
		width: 100%;
		max-width: 100%;
		margin-inline: auto;
		color: currentColor;
	}

	.chart-frame {
		width: 100%;
		max-width: 100%;
		margin-inline: auto;
	}

	svg {
		display: block;
		width: 100%;
		max-width: 100%;
		height: auto;
		margin-inline: auto;
	}

	.chart-status {
		text-align: center;
	}

	.theme-gridline {
		stroke: currentColor;
		stroke-opacity: 0.15;
		stroke-width: 1;
	}

	.axis-line {
		stroke: currentColor;
		stroke-width: 1;
	}

	.theme-label {
		fill: currentColor;
		/* font-size: 12px;
		font-weight: 600; */
	}

	.axis-title {
		fill: currentColor;
		/* font-size: 13px; */
		/* font-weight: 600; */
	}

	.author-label {
		cursor: help;
		outline: none;
	}

	.author-text {
		fill: currentColor;
	}

	.author-year {
		fill: currentColor;
	}

	.definition-point {
		pointer-events: none;
	}

	.circle-icon {
		display: flex;
		width: 100%;
		height: 100%;
		align-items: center;
		justify-content: center;
		color: white;
		font-size: 11px;
	}

	.tooltip-content {
		box-sizing: border-box;
		width: 390px;
		max-height: 250px;
		overflow: auto;
		padding: 6px 8px;
		border-radius: 2px;
		font-size: 14px;
		line-height: 1.25;
		white-space: normal;
		overflow-wrap: anywhere;
	}

	.definition-text {
		white-space: pre-wrap;
	}
</style>
