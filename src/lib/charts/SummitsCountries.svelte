<script>
	import { onMount, tick } from 'svelte';
	import { csvParse, group, path, rollup, scaleOrdinal, scaleUtc, schemeCategory10 } from 'd3';

	/** @typedef {{ key: string, name: string }} ParticipantCountry */
	/** @typedef {{ startDate: Date, year: number, name: string, country: string, countries: ParticipantCountry[] }} RawSummitEvent */
	/** @typedef {ParticipantCountry & { countryRank?: number }} RankedCountry */
	/** @typedef {{ startDate: Date, year: number, name: string, country: string, countries: RankedCountry[] }} SummitEvent */
	/** @typedef {RankedCountry & { eventIndex: number, eventName: string, year: number, countryRank: number, x: number, y: number, isFirstAppearance: boolean, isLastAppearance: boolean }} PositionedCountry */
	/** @typedef {SummitEvent & { eventIndex: number, x: number, countries: PositionedCountry[], pillY: number, pillHeight: number, labelX: number, labelY: number, labelLines: string[] }} PositionedEvent */
	/** @typedef {{ key: string, source: PositionedCountry, target: PositionedCountry, routeLane: number, routeY: number, sourceLaneX?: number, targetLaneX?: number }} CountryLink */
	/** @typedef {Omit<CountryLink, 'routeLane' | 'routeY'>} UnroutedCountryLink */
	/** @typedef {{ d: string, underlayD: string, minX: number, maxX: number }} CountryLinkSegment */
	/** @typedef {CountryLink & CountryLinkSegment & { id: string, isFocusable: boolean }} RenderedCountryLinkSegment */
	/** @typedef {{ start: number, end: number }} DisplayYearRange */
	/** @typedef {{ displayYearRange?: DisplayYearRange, initialCenterYear?: number, countryNamesToShow?: string[], eventNamesToShow?: string[], countryNameToRequireInEvent?: string }} SummitsCountriesProps */

	const routeLinksAroundSkippedEvents = true;
	const connectorCornerRadius = 10;
	const connectorLaneGridSize = 2;
	const preferredConnectorLaneSpacing = 8;
	const connectorUnderlayNodeGap = 6;
	const connectorUnderlayStrokeWidth = 6;
	const connectorUnderlayEndpointOffset =
		connectorUnderlayNodeGap + connectorUnderlayStrokeWidth / 2;

	// Set to 0 to show all participating countries without applying a country-name filter.
	/** @type {number} */
	const maxCountriesToShow = 1000;
	const defaultCountryNamesToShow = [
		'Israel',
		'India',
		'Argentina',
		'Romania',
		'Hungary',
		'Sweden',
		'France',
		'Austria',
		'United States of America',
		'Chile',
		'Japan'
	];
	/** @type {Record<string, string>} */
	const countryTooltipText = {
		India:
			"Military-industrial cooperation even though MS Golwalkar of the RSS (ideological parent of ruling BJP), explicitly praised Nazi Germany's \"purging\" of Jews as a model for how India should treat its non Hindu minorities.",
		Argentina:
			'Awarded state Genesis Prize to Milei, despite his downplaying of the former military dictatorships, which disproportionately persecuted Jewish activists.',
		Romania:
			'Israeli meetings with far-right party leaders George Simion and Calin Georgescu despite their praise for the antisemitic Iron Guard.',
		Hungary:
			'Netanyahu state visit, provided American political advisors who created antisemitic campaigns against Soros.',
		Sweden: 'Formalised relations with former neo-Nazi Sweden Democrats.',
		France:
			'Formalised relations with the National Rally, founded by avowed antisemite Jean-Marie Le Pen.',
		Austria:
			'Netanyahu has hosted representatives of the FPÖ party, which has Nazi roots and was founded by an ex-SS officer.',
		'United States of America':
			'Open embrace of antisemitic evangelical Christian nationalists.',
		USA: 'Open embrace of antisemitic evangelical Christian nationalists.',
		Chile:
			'Support for José Antonio Kast, son of a Nazi party member and affiliated with the antisemitic Catholic group El Yunque.',
		Japan: 'Support for PM Sanae Takaichi despite her endorsement of Nazi book.'
	};

	/** @type {SummitsCountriesProps} */
	let {
		displayYearRange = { start: 2020, end: 2025 },
		initialCenterYear = 2023,
		countryNamesToShow = defaultCountryNamesToShow,
		eventNamesToShow = [],
		countryNameToRequireInEvent = ''
	} = $props();
	let requiredCountryKey = $derived(normalizeCountryName(countryNameToRequireInEvent));

	const showCountryNamesAtEachNode = true;
	const showCountryNamesAtEndNode = true;

	const minimumWidth = 1440;
	const margin = { top: 0, right: 40, bottom: 200, left: 100 };
	const columnWidth = 70;

	const columnGap = 0;

	const rowHeight = 60;
	const aboveRowHeight = rowHeight / 10

	// 1 uses the base time range; larger values zoom in horizontally.
	const xScaleZoom = .69;

	const eventPillRadius = 6;
	const eventPillHeight = 30;
	const eventFooterHeight = 50;
	const eventLabelMaxCharacters = 38;
	const eventLabelLineHeight = 14;
	const scrollHintWidth = 200;

	const routeNodeGap = 10;
	const nodeFooterGap = 4;

	const formatSummitDate = new Intl.DateTimeFormat('en-US', {
		month: 'short',
		year: 'numeric',
		timeZone: 'UTC'
	});

	const countryColor = scaleOrdinal(schemeCategory10);

	/** @type {SummitEvent[]} */
	let events = $state([]);
	let loading = $state(true);
	let loadError = $state('');
	let activeCountry = $state('');
	let activeLinkCountry = $state('');
	let activeEventIndex = $state(-1);
	let activeCountryTooltip = $state('');
	let countryTooltipAnchorX = $state(0);
	let countryTooltipLeft = $state(0);
	const hoverActivationDelay = 50;
	const hoverResetDelay = 0;
	/** @type {ReturnType<typeof setTimeout> | undefined} */
	let hoverActivationTimeout;
	/** @type {ReturnType<typeof setTimeout> | undefined} */
	let hoverResetTimeout;
	/** @type {string | undefined} */
	let pendingHoverKey;
	/** @type {(() => void) | null} */
	let pendingHoverAction = null;
	/** @type {HTMLDivElement | undefined} */
	let chartFrame;
	/** @type {HTMLDivElement | undefined} */
	let chartContainer;
	let visibleXRange = $state({ left: 0, right: Number.POSITIVE_INFINITY });
	let connectorLaneCount = $derived.by(() => getConnectorLaneCount(events));

	let layoutRows = $derived.by(() => {
		return events.reduce(
			(maximum, event) =>
				Math.max(
					maximum,
					event.countries.length,
					event.countries.reduce(
						(maximumRank, participantCountry) =>
							Math.max(maximumRank, (participantCountry.countryRank ?? 0) + 1),
						0
					)
				),
			0
		);
	});
	let chartHeight = $derived.by(() => {
		return Math.max(
			100,
			margin.top +
				(routeLinksAroundSkippedEvents ? connectorLaneCount * (aboveRowHeight) : 0) +
				routeNodeGap +
				layoutRows * rowHeight +
				nodeFooterGap +
				eventFooterHeight +
				margin.bottom - 50
		);
	});

	/** @type {PositionedEvent[]} */
	let positionedEvents = $derived.by(() => {
		if (events.length === 0) return [];

		const firstDate = events[0].startDate;
		const lastDate = events[events.length - 1].startDate;
		const spacingWidth = Math.max(0, (events.length - 1) * (columnWidth + columnGap));
		const timeRangeWidth =
			Math.max(minimumWidth - margin.left - margin.right - columnWidth, spacingWidth) * xScaleZoom;
		const dateScale = scaleUtc()
			.domain([firstDate, lastDate])
			.range([margin.left, margin.left + timeRangeWidth]);
		const lastNodeY =
			chartHeight - margin.bottom - eventFooterHeight - nodeFooterGap - aboveRowHeight;
		const appearancesByCountry = group(
			events.flatMap((event, eventIndex) =>
				event.countries.map((country) => ({ key: country.key, eventIndex }))
			),
			(/** @type {{ key: string, eventIndex: number }} */ appearance) => appearance.key
		);
		let previousEventX = margin.left - columnWidth - columnGap;

		return events.map((/** @type {SummitEvent} */ event, eventIndex) => {
			const x = Math.max(dateScale(event.startDate), previousEventX + columnWidth + columnGap);
			previousEventX = x;
			const countries = event.countries.map((/** @type {RankedCountry} */ country) => {
				const appearances = appearancesByCountry.get(country.key) ?? [];
				return {
					...country,
					eventIndex,
					eventName: event.name,
					year: event.year,
					countryRank: country.countryRank ?? 0,
					x: x + 10,
					y: lastNodeY - (country.countryRank ?? 0) * rowHeight,
					isFirstAppearance: appearances[0]?.eventIndex === eventIndex,
					isLastAppearance: appearances.at(-1)?.eventIndex === eventIndex
				};
			});
			const topNodeY = Math.min(...countries.map((country) => country.y));
			const bottomNodeY = Math.max(...countries.map((country) => country.y));
			const hasVerticalSpan = bottomNodeY > topNodeY;
			// Single-row pills grow symmetrically; multi-node caps stay centered on endpoint nodes.
			const pillHeight = hasVerticalSpan
				? bottomNodeY - topNodeY + eventPillRadius * 2
				: Math.max(eventPillHeight, eventPillRadius * 2);
			const pillY = hasVerticalSpan ? topNodeY - eventPillRadius : topNodeY - pillHeight / 2;
			const labelX = x + eventPillRadius;
			const labelY = pillY + pillHeight + 14;

			return {
				...event,
				eventIndex,
				x,
				countries,
				pillY,
				pillHeight,
				labelX,
				labelY,
				labelLines: wrapEventLabel(event.name)
			};
		});
	});
	let activeEventCountryKeys = $derived.by(() => {
		const activeEvent = positionedEvents.find((event) => event.eventIndex === activeEventIndex);
		return new Set(activeEvent?.countries.map((country) => country.key) ?? []);
	});
	let visibleEvents = $derived.by(() => positionedEvents.filter(isEventInViewport));
	let width = $derived(
		Math.max(minimumWidth, (positionedEvents.at(-1)?.x ?? margin.left) + columnWidth + margin.right)
	);
	let viewportWidth = $derived(visibleXRange.right - visibleXRange.left);
	let scrollHintX = $derived((viewportWidth - scrollHintWidth) / 2);
	let showScrollHint = $derived(width > viewportWidth);
	let scrollHintY = $derived(chartHeight - margin.bottom / 4 - 16);
	/** @type {CountryLink[]} */
	let countryLinks = $derived.by(() => {
		const allCountries = positionedEvents.flatMap(
			(/** @type {PositionedEvent} */ event) => event.countries
		);
		/** @type {Map<string, PositionedCountry[]>} */
		const appearances = group(
			allCountries,
			(/** @type {PositionedCountry} */ country) => country.key
		);

		/** @type {UnroutedCountryLink[]} */
		const links = Array.from(appearances, ([key, countryAppearances]) => {
			const orderedAppearances = countryAppearances.toSorted((a, b) => a.eventIndex - b.eventIndex);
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
		const routeLanes = getConnectorRouteLanes(
			links.map((link) => ({
				startEventIndex: link.source.eventIndex,
				targetEventIndex: link.target.eventIndex
			}))
		);
		/** @type {CountryLink[]} */
		const routedLinks = [];
		for (const [index, link] of links.entries()) {
			const skippedEvents = positionedEvents.filter(
				(event) =>
					event.eventIndex > link.source.eventIndex && event.eventIndex < link.target.eventIndex
			);
			let routeY = link.target.y;
			if (skippedEvents.length > 0) {
				const endpointEventIndices = new Set([link.source.eventIndex, link.target.eventIndex]);
				const endpointNodeYs = new Set(
					positionedEvents
						.filter((event) => endpointEventIndices.has(event.eventIndex))
						.flatMap((event) =>
							event.countries
								.filter((country) => country !== link.source && country !== link.target)
								.map((country) => country.y)
						)
				);
				const overlappingRouteYs = new Set(
					routedLinks
						.filter(
							(previousLink) =>
								previousLink.source.eventIndex < link.target.eventIndex &&
								link.source.eventIndex < previousLink.target.eventIndex
						)
						.map((previousLink) => previousLink.routeY)
				);
				const clearance = 3;
				const topOfSkippedEvents = Math.min(...skippedEvents.map((event) => event.pillY));
				const canStayAtNodeHeight =
					link.source.y === link.target.y &&
					quantizeConnectorY(link.source.y) === link.source.y &&
					link.source.y <= topOfSkippedEvents - clearance;
				routeY = canStayAtNodeHeight
					? link.source.y
					: quantizeConnectorY(topOfSkippedEvents - clearance);
				const laneStep = aboveRowHeight;
				while (endpointNodeYs.has(routeY) || overlappingRouteYs.has(routeY)) {
					routeY -= laneStep;
				}
			}
			routedLinks.push({ ...link, routeLane: routeLanes[index], routeY });
		}

		/** @type {{ link: CountryLink, side: 'source' | 'target' }[][]} */
		const verticalSegmentsByGap = Array.from(
			{ length: Math.max(0, positionedEvents.length - 1) },
			() => []
		);
		/** @param {number} gapIndex @param {CountryLink} link @param {'source' | 'target'} side */
		function addVerticalSegment(gapIndex, link, side) {
			const segments = verticalSegmentsByGap[gapIndex];
			if (!segments) throw new Error(`Missing connector gap ${gapIndex}`);
			segments.push({ link, side });
		}

		for (const link of routedLinks) {
			const isSkippedRoute = link.target.eventIndex > link.source.eventIndex + 1;
			if (!isSkippedRoute) {
				if (link.source.y !== link.target.y) {
					addVerticalSegment(link.source.eventIndex, link, 'source');
				}
				continue;
			}

			if (link.source.y !== link.routeY) {
				addVerticalSegment(link.source.eventIndex, link, 'source');
			}
			if (link.target.y !== link.routeY) {
				addVerticalSegment(link.target.eventIndex - 1, link, 'target');
			}
		}

		for (const [gapIndex, segments] of verticalSegmentsByGap.entries()) {
			if (segments.length === 0) continue;
			const leftEvent = positionedEvents[gapIndex];
			const rightEvent = positionedEvents[gapIndex + 1];
			if (!leftEvent || !rightEvent) {
				throw new Error(`Missing events around connector gap ${gapIndex}`);
			}

			segments.sort(
				(a, b) =>
					a.link.routeLane - b.link.routeLane ||
					a.link.key.localeCompare(b.link.key) ||
					a.side.localeCompare(b.side)
			);
			const clearance = 3;
			const minimumLaneOffset = connectorCornerRadius + clearance;
			const gapStartX = leftEvent.x + 10 + eventPillRadius;
			const gapEndX = rightEvent.x + 10 - eventPillRadius;
			const maximumLaneOffset = gapEndX - gapStartX - clearance;
			const maximumLaneSpacing =
				(maximumLaneOffset - minimumLaneOffset) / Math.max(segments.length - 1, 1);
			const laneSpacing = Math.max(
				connectorLaneGridSize,
				Math.min(
					preferredConnectorLaneSpacing,
					Math.floor(maximumLaneSpacing / connectorLaneGridSize) * connectorLaneGridSize
				)
			);
			const availableLaneSpan = maximumLaneOffset - minimumLaneOffset;
			const laneGroupWidth = (segments.length - 1) * laneSpacing;
			const firstLaneOffset = minimumLaneOffset + (availableLaneSpan - laneGroupWidth) / 2;

			for (const [laneIndex, segment] of segments.entries()) {
				const laneX = gapStartX + firstLaneOffset + laneIndex * laneSpacing;
				if (segment.side === 'source') segment.link.sourceLaneX = laneX;
				else segment.link.targetLaneX = laneX;
			}
		}
		return routedLinks;
	});
	/** @type {RenderedCountryLinkSegment[]} */
	let countryLinkSegments = $derived.by(() =>
		countryLinks.flatMap((link) =>
			linkSegments(link).map((segment, segmentIndex) => ({
				...link,
				...segment,
				id: `${link.key}-${link.source.eventIndex}-${link.target.eventIndex}-${segmentIndex}`,
				isFocusable: segmentIndex === 0
			}))
		)
	);
	let visibleCountryLinkSegments = $derived.by(() =>
		countryLinkSegments.filter(
			(segment) => segment.maxX >= visibleXRange.left && segment.minX <= visibleXRange.right
		)
	);

	onMount(() => {
		updateVisibleXRange();
		const handleResize = () => {
			updateVisibleXRange();
			updateCountryTooltipPosition();
		};
		window.addEventListener('resize', handleResize);
		return () => {
			window.removeEventListener('resize', handleResize);
			cancelHoverTimers();
		};
	});

	/** @param {string} countryName @param {number} localX */
	function showCountryTooltip(countryName, localX) {
		if (!requiredCountryKey || !countryTooltipText[countryName]) return;
		countryTooltipAnchorX = localX;
		activeCountryTooltip = countryName;
		updateCountryTooltipPosition();
	}

	/** @param {string} hoverKey @param {() => void} activate */
	function scheduleHoverActivation(hoverKey, activate) {
		if (hoverResetTimeout !== undefined) clearTimeout(hoverResetTimeout);
		hoverResetTimeout = undefined;

		if (hoverActivationTimeout !== undefined && pendingHoverKey === hoverKey) {
			const pendingAction = pendingHoverAction;
			pendingHoverAction = () => {
				pendingAction?.();
				activate();
			};
			return;
		}

		if (hoverActivationTimeout !== undefined) clearTimeout(hoverActivationTimeout);
		pendingHoverKey = hoverKey;
		pendingHoverAction = activate;
		hoverActivationTimeout = setTimeout(() => {
			const pendingAction = pendingHoverAction;
			hoverActivationTimeout = undefined;
			pendingHoverKey = undefined;
			pendingHoverAction = null;
			pendingAction?.();
		}, hoverActivationDelay);
	}

	function cancelHoverTimers() {
		if (hoverActivationTimeout !== undefined) clearTimeout(hoverActivationTimeout);
		if (hoverResetTimeout !== undefined) clearTimeout(hoverResetTimeout);
		hoverActivationTimeout = undefined;
		hoverResetTimeout = undefined;
		pendingHoverKey = undefined;
		pendingHoverAction = null;
	}

	function scheduleHoverReset() {
		cancelHoverTimers();
		hoverResetTimeout = setTimeout(() => {
			activeCountry = '';
			activeLinkCountry = '';
			activeEventIndex = -1;
			activeCountryTooltip = '';
			hoverResetTimeout = undefined;
		}, hoverResetDelay);
	}

	function updateCountryTooltipPosition() {
		if (!chartFrame || !activeCountryTooltip) return;

		const frameWidth = chartFrame.clientWidth;
		const tooltipWidth = Math.min(200, Math.max(0, frameWidth - 16));
		const gap = 16;
		const preferredLeft =
			countryTooltipAnchorX + gap + tooltipWidth <= frameWidth - 8
				? countryTooltipAnchorX + gap
				: countryTooltipAnchorX - gap - tooltipWidth;
		const maximumLeft = Math.max(8, frameWidth - tooltipWidth - 8);
		countryTooltipLeft = Math.max(8, Math.min(preferredLeft, maximumLeft));
	}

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
						countries: uniqueCountries(
							row.LeadersCountriesPresent ? parsePythonStringList(row.LeadersCountriesPresent) : []
						)
					};
				})
				.filter((event) => Number.isFinite(event.year) && event.name)
				.sort(
					(a, b) => a.startDate.getTime() - b.startDate.getTime() || a.name.localeCompare(b.name)
				);
			const selectedEventNames = new Set(eventNamesToShow.map(normalizeEventName));
			const queriedEvents = allEvents.filter(
				(event) =>
					(selectedEventNames.size === 0 ||
						selectedEventNames.has(normalizeEventName(event.name))) &&
					(!requiredCountryKey ||
						event.countries.some((country) => country.key === requiredCountryKey))
			);

			const appearanceCounts = rollup(
				queriedEvents.flatMap((event) => event.countries),
				(/** @type {ParticipantCountry[]} */ countries) => countries.length,
				(/** @type {ParticipantCountry} */ country) => country.key
			);
			const showAllCountries = maxCountriesToShow === 0;
			const rankedCountryKeys = Array.from(appearanceCounts, ([key, count]) => ({ key, count }))
				.sort((a, b) => b.count - a.count || a.key.localeCompare(b.key))
				.map(({ key }) => key);
			const topCountryKeys = showAllCountries
				? rankedCountryKeys
				: rankedCountryKeys.slice(0, maxCountriesToShow);
			const configuredCountryKeys = Array.from(
				new Set(countryNamesToShow.map(normalizeCountryName))
			).slice(0, showAllCountries ? 0 : maxCountriesToShow);
			const selectedCountryKeys = showAllCountries
				? topCountryKeys
				: configuredCountryKeys.length > 0
					? configuredCountryKeys
					: topCountryKeys;
			const selectedCountrySet = new Set(selectedCountryKeys);

			const displayedEvents = queriedEvents
				.filter(
					(event) => event.year >= displayYearRange.start && event.year <= displayYearRange.end
				)
				.map((event) => ({
					...event,
					countries: showAllCountries
						? event.countries
						: event.countries.filter((country) => selectedCountrySet.has(country.key))
				}))
				.filter((event) => event.countries.length >= 2);
			const displayedCountryKeys = new Set(
				displayedEvents.flatMap((event) => event.countries.map((country) => country.key))
			);
			// Keep selected-country ordering so compact stacks preserve their relative order.
			const displayedCountryRanks = new Map(
				selectedCountryKeys
					.filter((key) => displayedCountryKeys.has(key))
					.map((key, index) => [key, index])
			);
			events = routeLinksAroundSkippedEvents
				? optimizeCountryOrdering(displayedEvents, displayedCountryRanks)
				: displayedEvents.map((event) => ({
						...event,
						countries: event.countries.map((country) => ({
							...country,
							countryRank: displayedCountryRanks.get(country.key) ?? 0
						}))
					}));

			if (events.length === 0) {
				loadError = 'No events found for the configured filters.';
			}
		} catch (error) {
			console.error('Unable to load summit visualization data.', error);
			loadError = error instanceof Error ? error.message : String(error);
		} finally {
			loading = false;
		}
		await tick();
		centerChartOnInitialYear();
	});

	function updateVisibleXRange() {
		if (!chartContainer) return;

		const left = chartContainer.scrollLeft;
		visibleXRange = { left, right: left + chartContainer.clientWidth };
	}

	function centerChartOnInitialYear() {
		const firstEvent = positionedEvents[0];
		if (!chartContainer || !firstEvent) return;

		const targetEvent = positionedEvents.reduce(
			(closest, event) =>
				Math.abs(event.year - initialCenterYear) < Math.abs(closest.year - initialCenterYear)
					? event
					: closest,
			firstEvent
		);
		const maximumScrollLeft = Math.max(
			0,
			chartContainer.scrollWidth - chartContainer.clientWidth
		);
		chartContainer.scrollLeft = Math.max(
			0,
			Math.min(maximumScrollLeft, targetEvent.x + 10 - chartContainer.clientWidth / 2)
		);
		updateVisibleXRange();
	}

	/** @param {PositionedEvent} event */
	function isEventInViewport(event) {
		// Conservative character-width estimates keep partially visible labels in the render window.
		const countryLabelWidth = Math.max(
			0,
			...event.countries.map((country) => country.name.length * 9)
		);
		const longestLabelLine = Math.max(...event.labelLines.map((line) => line.length));
		const eventLabelWidth = longestLabelLine * 10 * Math.SQRT1_2;
		const dateLabelWidth =
			formatSummitDate.format(event.startDate).length * 10 * Math.SQRT1_2;
		const left = event.x + 10 - eventPillRadius - 2;
		const right = Math.max(
			event.x + 10 + eventPillRadius + 2,
			event.labelX + eventLabelWidth + 2,
			event.labelX + dateLabelWidth + 2,
			event.x + 10 + eventPillRadius + 5 + countryLabelWidth + 2
		);

		return right >= visibleXRange.left && left <= visibleXRange.right;
	}

	/** @param {string} label */
	function wrapEventLabel(label) {
		const words = label.trim().split(/\s+/).filter(Boolean);
		/** @type {string[]} */
		const lines = [];
		let line = '';

		for (const word of words) {
			if (word.length > eventLabelMaxCharacters) {
				if (line) lines.push(line);
				for (let offset = 0; offset < word.length; offset += eventLabelMaxCharacters) {
					lines.push(word.slice(offset, offset + eventLabelMaxCharacters));
				}
				line = '';
				continue;
			}

			const candidate = line ? `${line} ${word}` : word;
			if (line && candidate.length > eventLabelMaxCharacters) {
				lines.push(line);
				line = word;
			} else {
				line = candidate;
			}
		}

		if (line) lines.push(line);
		return lines.length > 0 ? lines : [''];
	}

	/** @param {string[]} labels @returns {ParticipantCountry[]} */
	function uniqueCountries(labels) {
		const parsedCountries = labels.map(parseCountry).filter((country) => country.name);
		return Array.from(
			group(parsedCountries, (/** @type {ParticipantCountry} */ country) => country.key).values(),
			([country]) => country
		).sort((a, b) => a.name.localeCompare(b.name));
	}

	/** @param {string} name */
	function normalizeCountryName(name) {
		return name.trim().toLocaleLowerCase();
	}

	/** @param {string} name */
	function normalizeEventName(name) {
		return name.trim().toLocaleLowerCase();
	}

	/** @param {string} countryKey */
	function isCountryDimmed(countryKey) {
		return (
			countryKey !== requiredCountryKey &&
			((activeLinkCountry !== '' && activeLinkCountry !== countryKey) ||
				(activeEventIndex !== -1 && !activeEventCountryKeys.has(countryKey)))
		);
	}

	/**
	 * Reorder event nodes with best-improvement swaps to reduce linked rank distances.
	 * @param {SummitEvent[]} sourceEvents
	 * @param {Map<string, number>} preferredRanks
	 * @returns {SummitEvent[]}
	 */
	function optimizeCountryOrdering(sourceEvents, preferredRanks) {
		const orderedCountries = sourceEvents.map((event) =>
			event.countries.toSorted(
				(a, b) =>
					(preferredRanks.get(a.key) ?? 0) - (preferredRanks.get(b.key) ?? 0) ||
					a.name.localeCompare(b.name)
			)
		);
		const ranksByEvent = orderedCountries.map((countries) => {
			/** @type {Record<string, number>} */
			const ranks = Object.create(null);
			countries.forEach((country, rank) => {
				ranks[country.key] = rank;
			});
			return ranks;
		});
		/** @type {Record<string, number[]>} */
		const eventIndicesByCountry = Object.create(null);
		for (const [eventIndex, countries] of orderedCountries.entries()) {
			for (const country of countries) {
				const eventIndices = eventIndicesByCountry[country.key] ?? [];
				eventIndices.push(eventIndex);
				eventIndicesByCountry[country.key] = eventIndices;
			}
		}

		const neighborsByEvent = orderedCountries.map(() => new Map());
		for (const [countryKey, eventIndices] of Object.entries(eventIndicesByCountry)) {
			for (let index = 1; index < eventIndices.length; index += 1) {
				const sourceEventIndex = eventIndices[index - 1];
				const targetEventIndex = eventIndices[index];
				if (sourceEventIndex === undefined || targetEventIndex === undefined) {
					throw new Error(`Missing appearance index for ${countryKey}`);
				}

				for (const [eventIndex, otherEventIndex] of [
					[sourceEventIndex, targetEventIndex],
					[targetEventIndex, sourceEventIndex]
				]) {
					const eventNeighbors = neighborsByEvent[eventIndex];
					if (!eventNeighbors) {
						throw new Error(`Missing event neighbors for ${countryKey} in event ${eventIndex}`);
					}
					const neighbors = eventNeighbors.get(countryKey) ?? [];
					neighbors.push(otherEventIndex);
					eventNeighbors.set(countryKey, neighbors);
				}
			}
		}

		/** @param {number} eventIndex @param {RankedCountry} country @param {number} oldRank @param {number} newRank */
		function getRankChangeCost(eventIndex, country, oldRank, newRank) {
			const eventNeighbors = neighborsByEvent[eventIndex];
			if (!eventNeighbors) {
				throw new Error(`Missing event neighbors for ${country.name} in event ${eventIndex}`);
			}
			const otherEventIndices = eventNeighbors.get(country.key) ?? [];
			return otherEventIndices.reduce((cost, otherEventIndex) => {
				const otherRank = ranksByEvent[otherEventIndex]?.[country.key];
				if (otherRank === undefined) {
					throw new Error(`Missing rank for ${country.name} in event ${otherEventIndex}`);
				}
				return cost + Math.abs(newRank - otherRank) - Math.abs(oldRank - otherRank);
			}, 0);
		}

		while (true) {
			let bestDelta = 0;
			/** @type {{ eventIndex: number, firstIndex: number, secondIndex: number } | undefined} */
			let bestSwap;
			for (const [eventIndex, countries] of orderedCountries.entries()) {
				for (let firstIndex = 0; firstIndex < countries.length; firstIndex += 1) {
					const firstCountry = countries[firstIndex];
					if (!firstCountry) continue;
					for (let secondIndex = firstIndex + 1; secondIndex < countries.length; secondIndex += 1) {
						const secondCountry = countries[secondIndex];
						if (!secondCountry) continue;
						const delta =
							getRankChangeCost(eventIndex, firstCountry, firstIndex, secondIndex) +
							getRankChangeCost(eventIndex, secondCountry, secondIndex, firstIndex);
						if (delta < bestDelta) {
							bestDelta = delta;
							bestSwap = { eventIndex, firstIndex, secondIndex };
						}
					}
				}
			}

			if (!bestSwap) break;
			const countries = orderedCountries[bestSwap.eventIndex];
			const eventRanks = ranksByEvent[bestSwap.eventIndex];
			if (!countries || !eventRanks) {
				throw new Error(`Missing country ordering for event ${bestSwap.eventIndex}`);
			}
			const firstCountry = countries[bestSwap.firstIndex];
			const secondCountry = countries[bestSwap.secondIndex];
			if (!firstCountry || !secondCountry) {
				throw new Error(`Missing country in event ${bestSwap.eventIndex}`);
			}
			countries[bestSwap.firstIndex] = secondCountry;
			countries[bestSwap.secondIndex] = firstCountry;
			eventRanks[firstCountry.key] = bestSwap.secondIndex;
			eventRanks[secondCountry.key] = bestSwap.firstIndex;
		}

		return sourceEvents.map((event, eventIndex) => {
			const countries = orderedCountries[eventIndex];
			if (!countries) throw new Error(`Missing country ordering for event ${eventIndex}`);
			return {
				...event,
				countries: countries.map((country, countryRank) => ({
					...country,
					countryRank
				}))
			};
		});
	}

	/** @param {string} value @returns {string[]} */
	function parsePythonStringList(value) {
		const text = value.trim();
		if (text === '[]') return [];
		if (!text.startsWith('[') || !text.endsWith(']')) {
			throw new Error('Unexpected country list format in summit CSV');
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
				throw new Error('Unexpected country entry format in summit CSV');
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
			if (!closed) throw new Error('Unterminated country entry in summit CSV');
			values.push(value);
		}

		return values;
	}

	/** @param {string} label @returns {ParticipantCountry} */
	function parseCountry(label) {
		const name = label.trim();
		return {
			key: normalizeCountryName(name),
			name
		};
	}

	/** @param {SummitEvent[]} sourceEvents */
	function getConnectorLaneCount(sourceEvents) {
		/** @type {Map<string, number[]>} */
		const eventIndicesByCountry = new Map();
		for (const [eventIndex, event] of sourceEvents.entries()) {
			for (const country of event.countries) {
				const eventIndices = eventIndicesByCountry.get(country.key) ?? [];
				eventIndices.push(eventIndex);
				eventIndicesByCountry.set(country.key, eventIndices);
			}
		}

		const intervals = Array.from(eventIndicesByCountry.values())
			.flatMap((eventIndices) =>
				eventIndices.slice(1).map((targetEventIndex, index) => ({
					startEventIndex: eventIndices[index],
					targetEventIndex
				}))
			)
			.toSorted(
				(a, b) => a.startEventIndex - b.startEventIndex || a.targetEventIndex - b.targetEventIndex
			);
		const routeLanes = getConnectorRouteLanes(intervals);
		return routeLanes.reduce((count, routeLane) => Math.max(count, routeLane + 1), 0);
	}

	/**
	 * @param {{ startEventIndex: number, targetEventIndex: number }[]} intervals
	 * @returns {number[]}
	 */
	function getConnectorRouteLanes(intervals) {
		/** @type {number[]} */
		const routeLaneEnds = [];
		return intervals.map((interval) => {
			let routeLane = routeLaneEnds.findIndex(
				(targetEventIndex) => targetEventIndex <= interval.startEventIndex
			);
			if (routeLane === -1) routeLane = routeLaneEnds.length;
			routeLaneEnds[routeLane] = interval.targetEventIndex;
			return routeLane;
		});
	}

	/** @param {{ x: number, y: number }} start @param {{ x: number, y: number }} end */
	function orthogonalPoints(start, end) {
		if (start.x === end.x || start.y === end.y) return [start, end];
		const middleX = (start.x + end.x) / 2;
		return [start, { x: middleX, y: start.y }, { x: middleX, y: end.y }, end];
	}

	/** @param {number} y */
	function quantizeConnectorY(y) {
		const step = aboveRowHeight;
		const bottomNodeY =
			chartHeight - margin.bottom - eventFooterHeight - nodeFooterGap - aboveRowHeight;
		return bottomNodeY + Math.floor((y - bottomNodeY) / step) * step;
	}

	/** @param {{ x: number, y: number }[]} points */
	function pathFromPoints(points) {
		const route = path();
		const [firstPoint, ...remainingPoints] = points;
		if (!firstPoint) return '';
		route.moveTo(firstPoint.x, firstPoint.y);
		const cornerRadius = routeLinksAroundSkippedEvents ? connectorCornerRadius : 0;

		for (let index = 0; index < remainingPoints.length; index += 1) {
			const point = remainingPoints[index];
			const nextPoint = remainingPoints[index + 1];
			if (!nextPoint || cornerRadius === 0) {
				route.lineTo(point.x, point.y);
				continue;
			}

			const previousPoint = points[index];
			const incomingLength = Math.hypot(point.x - previousPoint.x, point.y - previousPoint.y);
			const outgoingLength = Math.hypot(nextPoint.x - point.x, nextPoint.y - point.y);
			const turn =
				(point.x - previousPoint.x) * (nextPoint.y - point.y) -
				(point.y - previousPoint.y) * (nextPoint.x - point.x);

			if (incomingLength === 0 || outgoingLength === 0 || Math.abs(turn) < 1e-6) {
				route.lineTo(point.x, point.y);
				continue;
			}

			const radius = Math.min(cornerRadius, incomingLength / 2, outgoingLength / 2);
			const entryPoint = {
				x: point.x + ((previousPoint.x - point.x) / incomingLength) * radius,
				y: point.y + ((previousPoint.y - point.y) / incomingLength) * radius
			};
			const exitPoint = {
				x: point.x + ((nextPoint.x - point.x) / outgoingLength) * radius,
				y: point.y + ((nextPoint.y - point.y) / outgoingLength) * radius
			};

			route.lineTo(entryPoint.x, entryPoint.y);
			route.quadraticCurveTo(point.x, point.y, exitPoint.x, exitPoint.y);
		}
		return route.toString();
	}

	/** @param {{ x: number, y: number }[]} points */
	function getSegmentXBounds(points) {
		const xCoordinates = points.map((point) => point.x);
		const strokePadding = connectorUnderlayStrokeWidth / 2;
		return {
			minX: Math.min(...xCoordinates) - strokePadding,
			maxX: Math.max(...xCoordinates) + strokePadding
		};
	}

	/** @param {CountryLink} link @returns {CountryLinkSegment[]} */
	function linkSegments(link) {
		const startPoint = { x: link.source.x + 2.5, y: link.source.y };
		const endPoint = { x: link.target.x - 2.5, y: link.target.y };
		const underlayStartPoint = {
			x: link.source.x + connectorUnderlayEndpointOffset,
			y: link.source.y
		};
		const underlayEndPoint = {
			x: link.target.x - connectorUnderlayEndpointOffset,
			y: link.target.y
		};
		const skippedEvents = positionedEvents.filter(
			(event) =>
				event.eventIndex > link.source.eventIndex && event.eventIndex < link.target.eventIndex
		);
		const sourcePillRight = link.source.x + eventPillRadius;
		const targetPillLeft = link.target.x - eventPillRadius;
		const middleStart = { x: sourcePillRight, y: link.source.y };
		const middleEnd = { x: targetPillLeft, y: link.target.y };
		/** @type {{ x: number, y: number }[]} */
		let middlePoints;

		if (routeLinksAroundSkippedEvents) {
			if (skippedEvents.length === 0) {
				if (link.source.y === link.target.y) {
					middlePoints = [middleStart, middleEnd];
				} else {
					if (link.sourceLaneX === undefined) {
						throw new Error(`Missing vertical lane for ${link.key}`);
					}
					middlePoints = [
						middleStart,
						{ x: link.sourceLaneX, y: link.source.y },
						{ x: link.sourceLaneX, y: link.target.y },
						middleEnd
					];
				}
			} else {
				/** @type {{ x: number, y: number }[]} */
				const points = [middleStart];
				if (link.source.y !== link.routeY) {
					if (link.sourceLaneX === undefined) {
						throw new Error(`Missing source vertical lane for ${link.key}`);
					}
					points.push(
						{ x: link.sourceLaneX, y: link.source.y },
						{ x: link.sourceLaneX, y: link.routeY }
					);
				}
				if (link.target.y !== link.routeY) {
					if (link.targetLaneX === undefined) {
						throw new Error(`Missing target vertical lane for ${link.key}`);
					}
					points.push(
						{ x: link.targetLaneX, y: link.routeY },
						{ x: link.targetLaneX, y: link.target.y }
					);
				}
				points.push(middleEnd);
				middlePoints = points;
			}
		} else {
			middlePoints = orthogonalPoints(middleStart, middleEnd);
		}

		const sourceStub = pathFromPoints([startPoint, middleStart]);
		const targetStub = pathFromPoints([middleEnd, endPoint]);
		const underlayMiddlePoints = [
			underlayStartPoint,
			...middlePoints.slice(1, -1),
			underlayEndPoint
		];
		if (skippedEvents.length === 0) {
			const mainPoints = [startPoint, ...middlePoints.slice(1, -1), endPoint];
			return [
				{
					d: pathFromPoints(mainPoints),
					underlayD: pathFromPoints(underlayMiddlePoints),
					...getSegmentXBounds([...mainPoints, ...underlayMiddlePoints])
				}
			];
		}
		const sourcePoints = [startPoint, middleStart];
		const targetPoints = [middleEnd, endPoint];
		return [
			{ d: sourceStub, underlayD: '', ...getSegmentXBounds(sourcePoints) },
			{
				d: pathFromPoints(middlePoints),
				underlayD: pathFromPoints(underlayMiddlePoints),
				...getSegmentXBounds([...middlePoints, ...underlayMiddlePoints])
			},
			{ d: targetStub, underlayD: '', ...getSegmentXBounds(targetPoints) }
		];
	}
</script>

<div class="chart-frame" bind:this={chartFrame}>
	<div
		class="chart-container"
		bind:this={chartContainer}
		onscroll={updateVisibleXRange}
	>
	<svg
		{width}
		height={chartHeight}
		viewBox={`0 0 ${width} ${chartHeight}`}
		role="group"
		aria-label={`Tangled tree of participating countries in summits from ${displayYearRange.start} to ${displayYearRange.end}`}
		style="max-width: none; height: auto;"
	>
		<!-- <rect {width} height={chartHeight} /> -->
		{#if loading || loadError}
			<text x={width / 2} y={chartHeight / 2} text-anchor="middle" class="chart-message">
				{loading ? 'Loading summit data…' : `Unable to load summit data: ${loadError}`}
			</text>
		{:else}
			<g class="event-pills">
				{#each visibleEvents as event (event.eventIndex)}
					<rect
						x={event.x + 10 - eventPillRadius}
						y={event.pillY}
						width={eventPillRadius * 2}
						height={event.pillHeight}
						rx={eventPillRadius}
						class:highlighted={activeEventIndex === event.eventIndex}
						class:dimmed={(activeLinkCountry !== '' &&
							!event.countries.some((country) => country.key === activeLinkCountry)) ||
							(activeEventIndex !== -1 &&
								!event.countries.some((country) => activeEventCountryKeys.has(country.key)))}
						class="event-pill stroke-secondary"
						role="button"
						tabindex="0"
						aria-label={`${event.name}, ${formatSummitDate.format(event.startDate)}`}
						aria-pressed={activeEventIndex === event.eventIndex}
						onmouseenter={() =>
							scheduleHoverActivation(`event:${event.eventIndex}`, () => {
								activeEventIndex = event.eventIndex;
							})}
						onmouseleave={scheduleHoverReset}
						onfocusin={() => {
							cancelHoverTimers();
							activeEventIndex = event.eventIndex;
						}}
						onfocusout={() => {
							cancelHoverTimers();
							activeEventIndex = -1;
						}}
					/>
				{/each}
			</g>

			<g class="links-over-event-pills">
				{#each visibleCountryLinkSegments as segment (segment.id)}
					{#if segment.underlayD}
						<path
							d={segment.underlayD}
							class:dimmed={isCountryDimmed(segment.key)}
							class="country-link-underlay"
							stroke-width={connectorUnderlayStrokeWidth}
							aria-hidden="true"
						/>
					{/if}
					<path
						d={segment.d}
						class:highlighted={activeCountry === segment.key ||
							activeLinkCountry === segment.key ||
							segment.key === requiredCountryKey ||
							activeEventCountryKeys.has(segment.key)}
						class:dimmed={isCountryDimmed(segment.key)}
						class="country-link"
						style={`--country-color: ${countryColor(segment.key)}`}
						role={segment.isFocusable ? 'button' : 'presentation'}
						tabindex={segment.isFocusable ? 0 : -1}
						aria-label={segment.isFocusable
							? `${segment.source.name} country connection from ${segment.source.eventName} to ${segment.target.eventName}`
							: undefined}
						aria-pressed={segment.isFocusable ? activeCountry === segment.key : undefined}
						aria-hidden={segment.isFocusable ? undefined : 'true'}
						onmouseenter={() =>
							scheduleHoverActivation(`country:${segment.key}`, () => {
								activeCountry = segment.key;
								activeLinkCountry = segment.key;
							})}
						onmouseleave={scheduleHoverReset}
						onfocusin={() => {
							cancelHoverTimers();
							activeCountry = segment.key;
							activeLinkCountry = segment.key;
						}}
						onfocusout={() => {
							cancelHoverTimers();
							activeCountry = '';
							activeLinkCountry = '';
						}}
					>
						{#if segment.isFocusable}
							<title>
								{segment.source.name}: {segment.source.eventName}, {segment.source.year} (hosted in
								{segment.source.country}) → {segment.target.eventName}, {segment.target.year} (hosted in
								{segment.target.country})
							</title>
						{/if}
					</path>
				{/each}
			</g>

			{#each visibleEvents as event (event.eventIndex)}
				<g
					class:dimmed={!event.countries.some((country) => country.key === requiredCountryKey) &&
						((activeLinkCountry !== '' &&
							!event.countries.some((country) => country.key === activeLinkCountry)) ||
							(activeEventIndex !== -1 &&
								!event.countries.some((country) => activeEventCountryKeys.has(country.key))))}
					class="event-countries"
				>
					{#each event.countries as country (country.key)}
						<g
							class:highlighted={activeCountry === country.key ||
								country.key === requiredCountryKey}
							class:event-highlighted={activeEventIndex === country.eventIndex}
							class="country"
							role="button"
							tabindex="0"
							aria-label={`${country.name}, participating in ${country.eventName}`}
							aria-describedby={requiredCountryKey && countryTooltipText[country.name]
								? 'country-description-tooltip'
								: undefined}
							aria-pressed={activeCountry === country.key}
							onmouseenter={(event) => {
								const localX =
									event.clientX - (chartFrame?.getBoundingClientRect().left ?? 0);
								scheduleHoverActivation(`country:${country.key}`, () => {
									activeCountry = country.key;
									showCountryTooltip(country.name, localX);
								});
							}}
							onmouseleave={scheduleHoverReset}
							onfocusin={() => {
								cancelHoverTimers();
								activeCountry = country.key;
								showCountryTooltip(country.name, viewportWidth / 2);
							}}
							onfocusout={() => {
								cancelHoverTimers();
								activeCountry = '';
								activeCountryTooltip = '';
							}}
						>
							<circle
								cx={country.x}
								cy={country.y}
								r="3"
								class="fill-tooltip stroke-secondary"
								class:dimmed={isCountryDimmed(country.key)}
								stroke-width="1.25"
							/>
							{#if country.isFirstAppearance || (country.isLastAppearance && showCountryNamesAtEndNode) || (!country.isLastAppearance && showCountryNamesAtEachNode)}
								<text
									x={country.x + eventPillRadius + 5}
									y={country.y - 4}
									text-anchor="start"
									class:dimmed={isCountryDimmed(country.key)}
									class="country-name"
									onmouseenter={() =>
										scheduleHoverActivation(`country:${country.key}`, () => {
											activeLinkCountry = country.key;
										})}
								>
									{country.name}
								</text>
							{/if}
							<title>{country.name}</title>
						</g>
					{/each}
				</g>
			{/each}

			{#each visibleEvents as event (event.eventIndex)}
				<g
					class:highlighted={activeEventIndex === event.eventIndex}
					class:dimmed={(activeLinkCountry !== '' &&
						!event.countries.some((country) => country.key === activeLinkCountry)) ||
						(activeEventIndex !== -1 &&
							!event.countries.some((country) => activeEventCountryKeys.has(country.key)))}
					class="event-cluster"
					onmouseenter={() =>
						scheduleHoverActivation(`event:${event.eventIndex}`, () => {
							activeEventIndex = event.eventIndex;
						})}
					onmouseleave={scheduleHoverReset}
				>
					<g transform="rotate(45, {event.labelX}, {event.labelY})">
						<text
							x={event.labelX + 12 + (event.labelLines.length - 1) * (eventLabelLineHeight / Math.SQRT2)}
							y={event.labelY + 12 + (event.labelLines.length - 1) * (eventLabelLineHeight / Math.SQRT2)}
							text-anchor="start"
							class="text-[10px]"
						>
							{formatSummitDate.format(event.startDate)}
						</text>
					</g>
					<g transform="rotate(45, {event.labelX}, {event.labelY})">
						<text x={event.labelX} y={event.labelY} text-anchor="start" class="text-[10px]">
							{#each event.labelLines as line, lineIndex}
								<tspan
									x={event.labelX + lineIndex * (eventLabelLineHeight / Math.SQRT2)}
									y={event.labelY + lineIndex * (eventLabelLineHeight / Math.SQRT2)}
								>
									{line}
								</tspan>
							{/each}
						</text>
					</g>
				</g>
			{/each}
		{/if}
	</svg>
	</div>
	{#if requiredCountryKey && activeCountryTooltip}
		<div
			id="country-description-tooltip"
			class="country-tooltip-layer"
			style:left={`${countryTooltipLeft}px`}
			role="tooltip"
		>
			<div class="tooltip-content bg-tooltip shadow">
				<p class="text-xs">{countryTooltipText[activeCountryTooltip]}</p>
			</div>
		</div>
	{/if}
	{#if showScrollHint && !loading && !loadError}
		<svg
			class="scroll-hint-overlay"
			width={viewportWidth}
			height={chartHeight}
			viewBox={`0 0 ${viewportWidth} ${chartHeight}`}
			role="img"
			aria-label="Scroll horizontally"
		>
			<line
				x1={scrollHintX + 8}
				y1={scrollHintY}
				x2={scrollHintX + scrollHintWidth - 8}
				y2={scrollHintY}
				stroke="var(--color-primary)"
				stroke-width="16"
			/>
			<line
				x1={scrollHintX + 8}
				y1={scrollHintY}
				x2={scrollHintX + scrollHintWidth - 8}
				y2={scrollHintY}
				stroke="var(--color-secondary)"
				stroke-width="1"
			/>
			<path
				d={`M ${scrollHintX + 9} ${scrollHintY - 5} L ${scrollHintX} ${scrollHintY} L ${scrollHintX + 9} ${scrollHintY + 5}`}
				fill="none"
				stroke="var(--color-primary)"
				stroke-width="3"
				stroke-linecap="round"
				stroke-linejoin="round"
			/>
			<path
				d={`M ${scrollHintX + 9} ${scrollHintY - 5} L ${scrollHintX} ${scrollHintY} L ${scrollHintX + 9} ${scrollHintY + 5}`}
				fill="none"
				stroke="var(--color-secondary)"
				stroke-width="1"
			/>
			<path
				d={`M ${scrollHintX + scrollHintWidth - 9} ${scrollHintY - 5} L ${scrollHintX + scrollHintWidth} ${scrollHintY} L ${scrollHintX + scrollHintWidth - 9} ${scrollHintY + 5}`}
				fill="none"
				stroke="var(--color-primary)"
				stroke-width="3"
				stroke-linecap="round"
				stroke-linejoin="round"
			/>
			<path
				d={`M ${scrollHintX + scrollHintWidth - 9} ${scrollHintY - 5} L ${scrollHintX + scrollHintWidth} ${scrollHintY} L ${scrollHintX + scrollHintWidth - 9} ${scrollHintY + 5}`}
				fill="none"
				stroke="var(--color-secondary)"
				stroke-width="1"
			/>
			<foreignObject
				class="line-label"
				x={scrollHintX + (scrollHintWidth - 100) / 2}
				y={scrollHintY - 12}
				width="100"
				height="24"
			>
				<div xmlns="http://www.w3.org/1999/xhtml" class="line-label-content flex justify-center">
					<p class="context-label bg-primary fill-secondary p-1 text-right text-xs font-semibold uppercase">
						SCROLL
					</p>
				</div>
			</foreignObject>
		</svg>
	{/if}
</div>

<style>
	.chart-frame {
		position: relative;
		width: 100%;
		min-width: 0;
	}

	.chart-container {
		width: 100%;
		max-width: 100%;
		min-width: 0;
		overflow-x: auto;
		scrollbar-width: none;
		-ms-overflow-style: none;
	}

	.chart-container::-webkit-scrollbar {
		display: none;
	}

	.scroll-hint-overlay {
		position: absolute;
		top: 0;
		left: 0;
		z-index: 1;
		max-width: none;
		pointer-events: none;
	}

	.country-tooltip-layer {
		position: absolute;
		top: 50%;
		z-index: 2;
		width: 200px;
		max-width: calc(100% - 16px);
		transform: translateY(-50%);
		pointer-events: none;
	}

	.tooltip-content {
		box-sizing: border-box;
		width: max-content;
		max-width: 100%;
		padding: 6px 8px;
		border-radius: 2px;
		font-size: 14px;
		line-height: 1.25;
		white-space: normal;
		overflow-wrap: anywhere;
	}

	.chart-message {
		fill: currentColor;
		font-size: 14px;
	}

	/* .event-cluster text {
		fill: #b20d0d;
		transition: fill 120ms ease;
	} */

	.country-link {
		fill: none;
		stroke: var(--color-secondary);
		pointer-events: stroke;
		stroke-opacity: 0.85;
		stroke-width: 1.4;
		transition:
			opacity 120ms ease,
			stroke-opacity 120ms ease,
			stroke-width 120ms ease;
	}

	.country-link-underlay {
		fill: none;
		stroke: var(--color-primary);
		stroke-linecap: round;
		stroke-linejoin: round;
		pointer-events: none;
		transition: opacity 120ms ease;
	}

	.country-link.dimmed,
	.country-link-underlay.dimmed,
	.country-name.dimmed {
		opacity: 0.2;
	}

	.country-link.highlighted {
		stroke-opacity: 0.95;
		stroke-width: 2.5;
	}

	.event-pill {
		fill: var(--color-medium);
		/* stroke: var(--color-primary-100); */
		stroke-width: 0;
		pointer-events: all;
		cursor: pointer;
		transition:
			opacity 120ms ease,
			stroke-width 120ms ease;
	}

	.event-pill.highlighted {
		stroke-width: 1.5;
	}

	.event-pill.dimmed,
	.event-cluster.dimmed {
		opacity: 0.2;
	}

	.event-cluster {
		transition: opacity 120ms ease;
	}

	.event-cluster.highlighted text {
		fill: #000;
		font-weight: 600;
	}

	.country {
		transition: opacity 120ms ease;
	}

	.country circle {
		transition:
			opacity 120ms ease,
			stroke-width 120ms ease;
	}

	.event-countries.dimmed circle,
	.country circle.dimmed {
		opacity: 0.2;
	}

	.country.highlighted {
		opacity: 1;
	}

	.country.event-highlighted circle {
		stroke-width: 2px;
	}

	.country-name {
		fill: #111;
		font-family: sans-serif;
		font-size: 9px;
		paint-order: stroke;
		stroke: var(--color-primary);
		stroke-linejoin: round;
		stroke-width: 3px;
		transition: opacity 120ms ease;
	}

	.country.highlighted .country-name,
	.country.event-highlighted .country-name {
		font-weight: 600;
	}
</style>
