<script>
	import { onMount } from 'svelte';
	import {
		csvParse,
		group,
		path,
		rollup,
		scaleOrdinal,
		scaleUtc,
		schemeCategory10
	} from 'd3';

	/** @typedef {{ key: string, name: string, country: string }} Leader */
	/** @typedef {{ startDate: Date, year: number, name: string, country: string, leaders: Leader[] }} RawSummitEvent */
	/** @typedef {Leader & { leaderRank?: number }} RankedLeader */
	/** @typedef {{ startDate: Date, year: number, name: string, country: string, leaders: RankedLeader[] }} SummitEvent */
	/** @typedef {RankedLeader & { eventIndex: number, eventName: string, year: number, leaderRank: number, x: number, y: number, isFirstAppearance: boolean, isLastAppearance: boolean }} PositionedLeader */
	/** @typedef {SummitEvent & { eventIndex: number, x: number, leaders: PositionedLeader[], pillY: number, pillHeight: number, labelX: number, labelY: number }} PositionedEvent */
	/** @typedef {{ key: string, source: PositionedLeader, target: PositionedLeader }} LeaderLink */
	/** @typedef {LeaderLink} UnroutedLeaderLink */

	const minimumWidth = 1440;
	const margin = { top: 16, right: 40, bottom: 12, left: 40 };
	const columnWidth = 100;

	const columnGap = -85;
	const rowHeight = 30;
	// 1 uses the base time range; larger values zoom in horizontally.
	const xScaleZoom = 1;

	const eventPillRadius = 5;
	const eventPillHeight = 30;
	const eventFooterHeight = 50;

	const routeNodeGap = 8;
	const nodeFooterGap = 4;

	// Set to 0 to show all leaders without applying a leader-name filter.
	/** @type {number} */
	const maxLeadersToShow = 10000;
	const displayYearRange = { start: 2000, end: 2025 };
    /** Populate with names to override the default appearance ranking. */
    /** @type {string[]} */
    const leaderNamesToShow = [];

    /** Use exact event names from the CSV; leave empty to include all events. */
    /** @type {string[]} */
    const eventNamesToShow = ["Asia-Pacific Economic Cooperation (APEC) Summit"];
    
    
    
	const showNamesAtEachNode = false;
	const showNamesAtEndNode = false;

	const formatSummitDate = new Intl.DateTimeFormat('en-US', {
		month: 'short',
		year: 'numeric',
		timeZone: 'UTC'
	});

	const leaderColor = scaleOrdinal(schemeCategory10);

	/** @type {SummitEvent[]} */
	let events = $state([]);
	let loading = $state(true);
	let loadError = $state('');
	let activeLeader = $state('');
	let activeEventIndex = $state(-1);

	let layoutRows = $derived.by(() => {
		return events.reduce(
			(maximum, event) =>
				Math.max(
					maximum,
					event.leaders.length,
					event.leaders.reduce(
						(maximumRank, leader) =>
							Math.max(maximumRank, (leader.leaderRank ?? 0) + 1),
						0
					)
				),
			0
		);
	});
	let chartHeight = $derived.by(() => {
		return Math.max(
			220,
			margin.top +
				routeNodeGap +
				layoutRows * rowHeight +
				nodeFooterGap +
				eventFooterHeight +
				margin.bottom
		);
	});

	/** @type {PositionedEvent[]} */
	let positionedEvents = $derived.by(() => {
		if (events.length === 0) return [];

		const firstDate = events[0].startDate;
		const lastDate = events[events.length - 1].startDate;
		const spacingWidth = Math.max(
			0,
			(events.length - 1) * (columnWidth + columnGap)
		);
		const timeRangeWidth =
			Math.max(
				minimumWidth - margin.left - margin.right - columnWidth,
				spacingWidth
			) * xScaleZoom;
		const dateScale = scaleUtc()
			.domain([firstDate, lastDate])
			.range([margin.left, margin.left + timeRangeWidth]);
		const lastNodeY =
			chartHeight - margin.bottom - eventFooterHeight - nodeFooterGap - rowHeight / 2;
		const appearancesByLeader = group(
			events.flatMap((event, eventIndex) =>
				event.leaders.map((leader) => ({ key: leader.key, eventIndex }))
			),
			(/** @type {{ key: string, eventIndex: number }} */ appearance) =>
				appearance.key
		);

		return events.map((/** @type {SummitEvent} */ event, eventIndex) => {
			const x = dateScale(event.startDate);
			const leaders = event.leaders.map((/** @type {RankedLeader} */ leader) => {
				const appearances = appearancesByLeader.get(leader.key) ?? [];
				return {
					...leader,
					eventIndex,
					eventName: event.name,
					year: event.year,
					leaderRank: leader.leaderRank ?? 0,
					x: x + 10,
					y: lastNodeY - (leader.leaderRank ?? 0) * rowHeight,
					isFirstAppearance: appearances[0]?.eventIndex === eventIndex,
					isLastAppearance: appearances.at(-1)?.eventIndex === eventIndex
				};
			});
			const topNodeY = Math.min(...leaders.map((leader) => leader.y));
			const bottomNodeY = Math.max(...leaders.map((leader) => leader.y));
			const hasVerticalSpan = bottomNodeY > topNodeY;
			// Single-row pills grow symmetrically; multi-node caps stay centered on endpoint nodes.
			const pillHeight = hasVerticalSpan
				? bottomNodeY - topNodeY + eventPillRadius * 2
				: Math.max(eventPillHeight, eventPillRadius * 2);
			const pillY = hasVerticalSpan
				? topNodeY - eventPillRadius
				: topNodeY - pillHeight / 2;
			const labelX = x + eventPillRadius;
			const labelY = pillY + pillHeight + 14;

			return {
				...event,
				eventIndex,
				x,
				leaders,
				pillY,
				pillHeight,
				labelX,
				labelY
			};
		});
	});
	let width = $derived(
		Math.max(
			minimumWidth,
			(positionedEvents.at(-1)?.x ?? margin.left) + columnWidth + margin.right
		)
	);
	/** @type {LeaderLink[]} */
	let leaderLinks = $derived.by(() => {
		const allLeaders = positionedEvents.flatMap(
			(/** @type {PositionedEvent} */ event) => event.leaders
		);
		/** @type {Map<string, PositionedLeader[]>} */
		const appearances = group(
			allLeaders,
			(/** @type {PositionedLeader} */ leader) => leader.key
		);

		/** @type {UnroutedLeaderLink[]} */
		const links = Array.from(appearances, ([key, leaderAppearances]) => {
			const orderedAppearances = leaderAppearances.toSorted(
				(a, b) => a.eventIndex - b.eventIndex
			);
			return orderedAppearances.slice(1).map((target, index) => ({
				key,
				source: orderedAppearances[index],
				target
			}));
		})
			.flat()
			.toSorted(
				(a, b) =>
					a.source.eventIndex - b.source.eventIndex ||
					a.target.eventIndex - b.target.eventIndex ||
					a.key.localeCompare(b.key)
			);
		return links.map((link) => ({
			key: link.key,
			source: link.source,
			target: link.target
		}));
	});

	onMount(async () => {
		try {
			const response = await fetch('/processed-data/multilat_events_and_leaders.csv');
			if (!response.ok) {
				throw new Error(`CSV request failed (${response.status})`);
			}

			const rows = csvParse(await response.text());
			/** @type {RawSummitEvent[]} */
			const allEvents = rows
				.map((row) => {
					const startDateValue = row.SummitStartDate?.trim();
					if (!startDateValue) {
						throw new Error('Summit CSV is missing SummitStartDate.');
					}
					const startDate = new Date(`${startDateValue}T00:00:00Z`);
					if (Number.isNaN(startDate.getTime())) {
						throw new Error(`Invalid SummitStartDate in summit CSV: ${startDateValue}`);
					}

					return {
						startDate,
						year: startDate.getUTCFullYear(),
						name: row.NameMultilatEvent.trim(),
						country: row.SummitCountry || 'Unknown',
						leaders: uniqueLeaders(
							row.LeadersPresent ? parsePythonList(row.LeadersPresent) : []
						)
					};
				})
				.filter((event) => Number.isFinite(event.year) && event.name)
				.sort(
					(a, b) =>
						a.startDate.getTime() - b.startDate.getTime() ||
						a.name.localeCompare(b.name)
				);
			const selectedEventNames = new Set(eventNamesToShow.map(normalizeEventName));
			const queriedEvents =
				selectedEventNames.size === 0
					? allEvents
					: allEvents.filter((event) =>
							selectedEventNames.has(normalizeEventName(event.name))
						);

			const appearanceCounts = rollup(
				queriedEvents.flatMap((event) => event.leaders),
				(/** @type {Leader[]} */ leaders) => leaders.length,
				(/** @type {Leader} */ leader) => leader.key
			);
			const showAllLeaders = maxLeadersToShow === 0;
			const rankedLeaderKeys = Array.from(appearanceCounts, ([key, count]) => ({ key, count }))
				.sort((a, b) => b.count - a.count || a.key.localeCompare(b.key))
				.map(({ key }) => key);
			const topLeaderKeys = showAllLeaders
				? rankedLeaderKeys
				: rankedLeaderKeys.slice(0, maxLeadersToShow);
			const configuredLeaderKeys = Array.from(
				new Set(leaderNamesToShow.map(normalizeLeaderName))
			).slice(0, showAllLeaders ? 0 : maxLeadersToShow);
			const selectedLeaderKeys =
				showAllLeaders
					? topLeaderKeys
					: configuredLeaderKeys.length > 0
						? configuredLeaderKeys
						: topLeaderKeys;
			const selectedLeaderSet = new Set(selectedLeaderKeys);

			const displayedEvents = queriedEvents
				.filter(
					(event) =>
						event.year >= displayYearRange.start && event.year <= displayYearRange.end
				)
				.map((event) => ({
					...event,
					leaders: showAllLeaders
						? event.leaders
						: event.leaders.filter((leader) => selectedLeaderSet.has(leader.key))
				}))
				.filter((event) => event.leaders.length > 0);
			const displayedLeaderKeys = new Set(
				displayedEvents.flatMap((event) => event.leaders.map((leader) => leader.key))
			);
			// Ignore ranks absent from this chart; preserve event-specific row gaps.
			const displayedLeaderRanks = new Map(
				selectedLeaderKeys
					.filter((key) => displayedLeaderKeys.has(key))
					.map((key, index) => [key, index])
			);
			events = displayedEvents.map((event) => ({
				...event,
				leaders: event.leaders.map((leader) => ({
					...leader,
					leaderRank: displayedLeaderRanks.get(leader.key) ?? 0
				}))
			}));

			if (events.length === 0) {
				loadError = 'No events found for the configured leaders and events.';
			}
		} catch (error) {
			console.error('Unable to load summit visualization data.', error);
			loadError = error instanceof Error ? error.message : String(error);
		} finally {
			loading = false;
		}
	});

	/** @param {string[]} labels @returns {Leader[]} */
	function uniqueLeaders(labels) {
		const parsedLeaders = labels.map(parseLeader).filter((leader) => leader.name);
		return Array.from(
			group(parsedLeaders, (/** @type {Leader} */ leader) => leader.key).values(),
			([leader]) => leader
		).sort((a, b) => a.name.localeCompare(b.name));
	}

	/** @param {string} name */
	function normalizeLeaderName(name) {
		return name.trim().toLocaleLowerCase();
	}

	/** @param {string} name */
	function normalizeEventName(name) {
		return name.trim().toLocaleLowerCase();
	}

	/** @param {string} value @returns {string[]} */
	function parsePythonList(value) {
		const text = value.trim();
		if (text === '[]') return [];
		if (!text.startsWith('[') || !text.endsWith(']')) {
			throw new Error('Unexpected leader list format in summit CSV');
		}

		const values = [];
		/** @type {Record<string, string>} */
		const escapedCharacters = { n: '\n', r: '\r', t: '\t' };
		let index = 1;
		while (index < text.length - 1) {
			while (/\s|,/.test(text[index] ?? '') && index < text.length - 1) index += 1;
			if (index >= text.length - 1) break;

			const quote = text[index];
			if (quote !== "'" && quote !== '"') {
				throw new Error('Unexpected leader entry format in summit CSV');
			}
			index += 1;

			let value = '';
			let closed = false;
			while (index < text.length - 1) {
				const character = text[index++];
				if (character === quote) {
					closed = true;
					break;
				}
				if (character === '\\' && index < text.length - 1) {
					const escaped = text[index++];
					value += escapedCharacters[escaped] ?? escaped;
				} else {
					value += character;
				}
			}
			if (!closed) throw new Error('Unterminated leader entry in summit CSV');
			values.push(value);
		}

		return values;
	}

	/** @param {string} label @returns {Leader} */
	function parseLeader(label) {
		const separator = label.lastIndexOf(' (');
		const hasCountry = separator >= 0 && label.endsWith(')');
		const name = hasCountry ? label.slice(0, separator) : label;
		const country = hasCountry ? label.slice(separator + 2, -1) : 'Unknown';
		return {
			key: normalizeLeaderName(name),
			name: name.trim(),
			country
		};
	}

	/** @param {LeaderLink} link */
	function linkPath(link) {
		const route = path();
		route.moveTo(link.source.x + 2.5, link.source.y);
		route.lineTo(link.target.x - 2.5, link.target.y);
		return route.toString();
	}
</script>

<div class="chart-container  -my-20">
	<svg
		{width}
		height={chartHeight}
		viewBox={`0 0 ${width} ${chartHeight}`}
		role="group"
		aria-label="Tangled tree of the 50 leaders with the most event appearances from 2021 to 2025"
		style="max-width: none; height: auto; background-color: white; color: #111;"
	>
		<rect width={width} height={chartHeight} fill="white" />
		{#if loading || loadError}
			<text x={width / 2} y={chartHeight / 2} text-anchor="middle" class="chart-message">
				{loading ? 'Loading summit data…' : `Unable to load summit data: ${loadError}`}
			</text>
		{:else}
			<g class="event-pills">
				{#each positionedEvents as event (event.eventIndex)}
					<rect
						x={event.x + 10 - eventPillRadius}
						y={event.pillY}
						width={eventPillRadius * 2}
						height={event.pillHeight}
						rx={eventPillRadius}
						class:highlighted={activeEventIndex === event.eventIndex}
						class="event-pill"
						role="button"
						tabindex="0"
						aria-label={`${event.name}, ${formatSummitDate.format(event.startDate)}`}
						aria-pressed={activeEventIndex === event.eventIndex}
						onmouseenter={() => (activeEventIndex = event.eventIndex)}
						onmouseleave={() => (activeEventIndex = -1)}
						onfocusin={() => (activeEventIndex = event.eventIndex)}
						onfocusout={() => (activeEventIndex = -1)}
					/>
				{/each}
			</g>

			<g class="links">
				{#each leaderLinks as link (`${link.key}-${link.source.eventIndex}-${link.target.eventIndex}`)}
					<path
						d={linkPath(link)}
						class:highlighted={activeLeader === link.key}
						class="leader-link"
						style={`--leader-color: ${leaderColor(link.key)}`}
						role="button"
						tabindex="0"
						aria-label={`${link.source.name} connection from ${link.source.eventName} to ${link.target.eventName}`}
						aria-pressed={activeLeader === link.key}
						onmouseenter={() => (activeLeader = link.key)}
						onmouseleave={() => (activeLeader = '')}
						onfocusin={() => (activeLeader = link.key)}
						onfocusout={() => (activeLeader = '')}
					>
						<title>
							{link.source.name}: {link.source.eventName}, {link.source.year} ({link.source.country}) → {link.target.eventName}, {link.target.year} ({link.target.country})
						</title>
					</path>
				{/each}
			</g>

			{#each positionedEvents as event (event.eventIndex)}
				<g class="event-leaders">
					{#each event.leaders as leader (leader.key)}
						<g
							class:highlighted={activeLeader === leader.key}
							class="leader"
							role="button"
							tabindex="0"
							aria-label={`${leader.name} (${leader.country})`}
							aria-pressed={activeLeader === leader.key}
							onmouseenter={() => (activeLeader = leader.key)}
							onmouseleave={() => (activeLeader = '')}
							onfocusin={() => (activeLeader = leader.key)}
							onfocusout={() => (activeLeader = '')}
						>
							<circle
								cx={leader.x}
								cy={leader.y}
								r="2.5"
								fill="white"
								stroke="#111"
								stroke-width="1.25"
							/>
							{#if
								leader.isFirstAppearance ||
								(leader.isLastAppearance && showNamesAtEndNode) ||
								(!leader.isLastAppearance && showNamesAtEachNode)
							}
								<text
									x={leader.x + eventPillRadius + 5}
									y={leader.y - 4}
									text-anchor="start"
									class="leader-name"
								>
									{leader.name}
								</text>
							{/if}
							<title>{leader.name}</title>
						</g>
					{/each}
				</g>
			{/each}

			{#each positionedEvents as event (event.eventIndex)}
				<g
					class:highlighted={activeEventIndex === event.eventIndex}
					class="event-cluster"
				>
					<text
						x={event.labelX}
						y={event.labelY+16}
						text-anchor="start"
						class="text-xs"
					>
						{formatSummitDate.format(event.startDate)}
					</text>
					<text
						x={event.labelX}
						y={event.labelY}
						text-anchor="start"
						class="text-xs"
						// class="event-name"
					>
						{event.name}
					</text>
					<!-- <text
						x={event.labelX}
						y={event.labelY + 32}
						text-anchor="start"
						class="event-country"
					>
						Hosted in {event.country}
					</text> -->
				</g>
			{/each}
		{/if}
	</svg>
</div>

<style>
	.chart-container {
		overflow-x: auto;
	}

	.chart-message {
		fill: currentColor;
		font-size: 14px;
	}

	.event-cluster text {
		fill: #d9d9d9;
		transition: fill 120ms ease;
	}

	.leader-link {
		fill: none;
		stroke: var(--leader-color);
		pointer-events: stroke;
		stroke-opacity: 0.85;
		stroke-width: 1.4;
		transition: stroke-opacity 120ms ease, stroke-width 120ms ease;
	}

	.leader-link.highlighted {
		stroke-opacity: 0.95;
		stroke-width: 2.5;
	}

	.event-pill {
		fill: #e2e2e2;
		stroke: #111;
		stroke-width: 0;
		pointer-events: all;
		cursor: pointer;
		transition: stroke-width 120ms ease;
	}

	.event-pill.highlighted {
		stroke-width: 1.5;
	}

	.event-cluster.highlighted text {
		fill: #000;
	}

	.leader {
		transition: opacity 120ms ease;
	}

	.leader.highlighted {
		opacity: 1;
	}

	.leader-name {
		fill: #111;
		font-family: sans-serif;
		font-size: 9px;
		paint-order: stroke;
		stroke: white;
		stroke-linejoin: round;
		stroke-width: 3px;
	}

	.leader.highlighted .leader-name {
		font-weight: 700;
	}
</style>
