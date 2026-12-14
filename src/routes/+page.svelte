<script>
	import TimelineChart from '#lib/charts/TrendsAppeals.svelte';
	import { trends, appeals } from '#lib/data/trends-appeals.js';

	import DefinitionsChart from '#lib/charts/Definitions.svelte';
	import NarrativesChart from '#lib/charts/Narratives.svelte';
	import { narrativesUpper, narrativesMiddle, narrativesLower } from '#lib/data/narratives.js';

	import SummitsChart from '#lib/charts/SummitsCountries.svelte';
	const displayYearRange1 = { start: 2020, end: 2025 };
	const initialCenterYear1 = 2023; // Initial horizontal viewport center.
	/** Populate with names to override the default country appearance ranking. */
	/** @type {string[]} */
	const countryNamesToShow1 = [
		'Israel',
		'India',
		'Argentina',
		'Turkey',
		'Netherlands',
		'Denmark',
		'Germany',
		'Italy',
		'France',
		'Russia',
		'Sweden',
		'France',
		'Austria',
		'United States of America',
		'Chile',
		'Japan'
	];

	const eventNamesToShow1 = [];

	/** Set to a country name (e.g. "France") to show only events where it is present. */
	const countryNameToRequireInEvent1 = '';

	const displayYearRange2 = { start: 2000, end: 2025 };
	const initialCenterYear2 = 2023; // Initial horizontal viewport center.
	/** Populate with names to override the default country appearance ranking. */
	/** @type {string[]} */
	const countryNamesToShow2 = [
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

	const eventNamesToShow2 = [];

	/** Set to a country name (e.g. "France") to show only events where it is present. */
	const countryNameToRequireInEvent2 = 'Israel';
</script>

<div class="flex min-h-screen bg-secondary">
	<div class="m-auto flex w-full flex-col items-center gap-4 p-12 text-primary">
		<div
			class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 py-2 pr-0 sm:px-12 md:grid-cols-3"
		>
			<div class="self-start">
				<h1 class="text-right text-4xl font-bold">Process Breakdown:</h1>
			</div>
			<div>
				<h2 class="text-left text-4xl font-light">Contradiction in Technofascist Timelines</h2>
			</div>
			<div class="flex h-full items-end space-y-2 md:col-span-2"></div>
		</div>
		<svg
			class="-mx-12 block h-[2px] w-[calc(100%+6rem)]"
			viewBox="0 0 100 2"
			preserveAspectRatio="none"
			aria-hidden="true"
		>
			<line x1="0" y1="1" x2="100" y2="1" stroke-width="2" class="stroke-primary" />
		</svg>
		<div
			class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 px-10 py-2 sm:px-12 md:grid-cols-3"
		>
			<div class="flex h-full items-start justify-end"></div>
			<div class="space-y-2 pr-[8em] md:col-span-2">
				<p class="text-lg">
					As the crisis of capitalism deepens, we are witnessing powers mobilize to uphold the
					system amidst its own decline. Like the crises it emerges from, fascism is an
					ever-shifting process ripe with contradictions.
				</p>
				<p class="text-lg">
					But how do these contradictions play out over time? If conditions of change become
					apparent before they become critical, what can timing reveal about the present?
				</p>
				<p class="text-lg">
					By compiling, arranging and comparing (techno)fascisms into a website of timelines, this
					project invites exploration into power as a contradictory process. It asks how timelines
					could support strategic resistance, while grappling with the impossibility of representing
					singular truths about political economy.
				</p>
			</div>
		</div>
		<div class="-mb-10 flex w-full flex-col items-center">
			<p class="m-auto max-w-[20em] pt-15 text-center text-sm">Scroll to see the tensions</p>
			<svg class="mt-2 h-6 w-6 stroke-primary" viewBox="0 0 24 24" fill="none" aria-hidden="true">
				<path
					d="M12 3v17m-7-7 7 7 7-7"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
				/>
			</svg>
		</div>
	</div>
</div>

<div class="bg-primary">
	<div id="definitions">
		<div class="flex pt-[6em]">
			<div class="m-auto flex w-full flex-col items-center gap-4 p-12 text-secondary">
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 py-2 sm:px-12 md:grid-cols-3"
				>
					<div>
						<h1 class="text-right text-4xl font-bold">Fascism: Shifting Definitions</h1>
					</div>
					<div class="flex h-full items-end space-y-2 md:col-span-2"></div>
				</div>
				<svg
					class="-mx-12 block h-[2px] w-[calc(100%+6rem)]"
					viewBox="0 0 100 2"
					preserveAspectRatio="none"
					aria-hidden="true"
				>
					<line x1="0" y1="1" x2="100" y2="1" stroke-width="2" class="stroke-secondary" />
				</svg>
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 px-10 py-2 sm:px-12 md:grid-cols-3"
				>
					<div class="flex h-full items-start justify-end">
						<h1 class="text-right text-lg tracking-widest">01</h1>
					</div>
					<div class="space-y-2 pr-[8em] md:col-span-2">
						<p class="text-lg">
							Fascism is hard to pin down. As a multi-faceted conglomerate of ideas, it has no single definition. Continually renewed and context-dependent, it seems to mean something different to everybody who tries to define it. 
						</p>
					</div>
				</div>
			</div>
		</div>
		<div class="flex w-full">
			<p class="m-auto max-w-[20em] pt-[5em] text-center text-sm">
				Hover over the chart below to explore how definitions contradict and align.
			</p>
		</div>
		<div class="flex flex-col items-center justify-center bg-primary text-secondary">
			<div class="-mt-[4em] pb-[0rem]">
				<DefinitionsChart />
			</div>
		</div>
	</div>

	<div id="narratives">
		<div class="flex">
			<div class="m-auto flex w-full flex-col items-center gap-4 p-12 text-secondary">
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 py-2 sm:px-12 md:grid-cols-3"
				>
					<div>
						<h1 class="text-right text-4xl font-bold">Conflicting Narratives</h1>
					</div>
					<div class="flex h-full items-end space-y-2 md:col-span-2"></div>
				</div>
				<svg
					class="-mx-12 block h-[2px] w-[calc(100%+6rem)]"
					viewBox="0 0 100 2"
					preserveAspectRatio="none"
					aria-hidden="true"
				>
					<line x1="0" y1="1" x2="100" y2="1" stroke-width="2" class="stroke-secondary" />
				</svg>
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 px-10 py-2 sm:px-12 md:grid-cols-3"
				>
					<div class="flex h-full items-start justify-end">
						<h1 class="text-right text-lg tracking-widest">02</h1>
					</div>
					<div class="space-y-2 pr-[8em] md:col-span-2">
						<p class="text-lg">
							Fascism's appeals are complex and contradictory. To gain power, would-be fascist
							leaders need to appeal to the masses, — but popular opinion changes, and there is no
							single popular ideology.
						</p>
						<p class="text-lg">
							At the core of fascism are a collection of narratives which attract mass sympathy. To
							appeal to a broad constituency, multiple narratives within the same movement can be in
							tension or even oppose each other.
						</p>
					</div>
				</div>
			</div>
		</div>
		<div class="flex w-full">
			<p class="m-auto max-w-[20em] pt-10 text-center text-sm">
				Hover over the intersection points to see where narratives line up or diverge.
			</p>
		</div>

		<div class="flex flex-col items-center justify-center bg-primary text-secondary">
			<div class="-mt-12 pb-[15rem]">
				<NarrativesChart {narrativesUpper} {narrativesMiddle} {narrativesLower} />
			</div>
		</div>

		<div class="flex">
			<div class="m-auto flex flex-col items-center gap-4 text-secondary">
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 px-10 py-2 sm:px-12 md:grid-cols-3"
				>
					<div class="flex h-full items-start justify-end">
						<h1 class="text-right text-lg tracking-widest">Contradictory Appeals</h1>
					</div>
					<div class="space-y-2 pr-[8em] md:col-span-2">
						<p class="text-lg">
							Fascism doesn't exist in a vacuum. To connect with the masses, it needs to be rooted
							in the lived experiences and desires of different social class strata. With the rise
							of capitalism's many crises, trends emerge that are used as support for fascist
							movements. But they frequently conflict with each other, often along the boundary
							between ruling class and workers.
						</p>
					</div>
				</div>
			</div>
		</div>

		<div class="my-10 flex w-full">
			<p class="m-auto max-w-[26em] pt-10 text-center text-sm">
				Hover over the chart below to see how fascism's appeals match or contradict the trends of
				current times.
			</p>
		</div>

		<div class="flex flex-col items-center justify-center bg-primary text-secondary">
			<TimelineChart {trends} {appeals} />
		</div>
	</div>

	<div id="leadership">
		<div class="flex pt-[12em]">
			<div class="m-auto flex w-full flex-col items-center gap-4 p-12 text-secondary">
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 py-2 sm:px-12 md:grid-cols-3"
				>
					<div>
						<h1 class="text-right text-4xl font-bold">Leadership at Odds</h1>
					</div>
					<div class="flex h-full items-end space-y-2 md:col-span-2"></div>
				</div>
				<svg
					class="-mx-12 block h-[2px] w-[calc(100%+6rem)]"
					viewBox="0 0 100 2"
					preserveAspectRatio="none"
					aria-hidden="true"
				>
					<line x1="0" y1="1" x2="100" y2="1" stroke-width="2" class="stroke-secondary" />
				</svg>
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 px-10 py-2 sm:px-12 md:grid-cols-3"
				>
					<div class="flex h-full items-start justify-end">
						<h1 class="text-right text-lg tracking-widest">03</h1>
					</div>
					<div class="space-y-2 pr-[8em] md:col-span-2">
						<p class="text-lg">
							Fascist leaders make exceptions to gain power and keep it. International relations are
							complex and multi-faceted, and navigating a rise to power in that complexity can mean
							going at odds the public-facing facade of national leadership.
						</p>
					</div>
				</div>
			</div>
		</div>

		<div class="flex w-full">
			<p class="m-auto max-w-[26em] pt-10 text-center text-sm">
				Hover over the timeline to see how national leadership is interwoven through summits and
				conferences.
			</p>
		</div>

		<div class="-mt-12 flex flex-col items-center justify-center bg-primary text-secondary">
			<SummitsChart
				displayYearRange={displayYearRange1}
				initialCenterYear={initialCenterYear1}
				countryNamesToShow={countryNamesToShow1}
				eventNamesToShow={eventNamesToShow1}
				countryNameToRequireInEvent={countryNameToRequireInEvent1}
			/>
		</div>

		<div class="flex pt-[11em] pb-[4em]">
			<div class="m-auto flex flex-col items-center gap-4 text-secondary">
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 px-10 py-2 sm:px-12 md:grid-cols-3"
				>
					<div class="flex h-full items-start justify-end">
						<h1 class="text-right text-lg tracking-widest">Impunity through Diplomacy</h1>
					</div>
					<div class="space-y-2 pr-[8em] md:col-span-2">
						<p class="text-lg">
							Fascists must continues to build diplomatic ties with other nations, despite past and
							present tensions or conflicts.
						</p>
						<p class="text-lg">
							A clear example of this is the hard-right imperialist power of Israel, who has forged
							relations with numerous groups and countries with antisemitic views, past and present.
							Fascist power corrupts, and to hold it requires an abandoning of coherent logic or
							humanity.
						</p>
					</div>
				</div>
			</div>
		</div>

		<div class="flex w-full">
			<p class="m-auto max-w-[26em] pt-10 text-center text-sm">
				Hover over the timeline below to see where interests and history are at odds.
			</p>
		</div>
		<div class="-mt-5 flex flex-col items-center justify-center bg-primary text-secondary">
			<SummitsChart
				displayYearRange={displayYearRange2}
				initialCenterYear={initialCenterYear2}
				countryNamesToShow={countryNamesToShow2}
				eventNamesToShow={eventNamesToShow2}
				countryNameToRequireInEvent={countryNameToRequireInEvent2}
			/>
		</div>
	</div>

	<div id="resources">
		<div class="flex pt-[5em]">
			<div class="m-auto flex w-full flex-col items-center gap-4 p-12 text-secondary">
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 py-2 sm:px-12 md:grid-cols-4"
				>
					<div>
						<h1 class="text-md text-right">Resources</h1>
					</div>
					<div class="flex h-full items-end space-y-2 md:col-span-3"></div>
				</div>
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 px-10 py-2 sm:px-12 md:grid-cols-4"
				>
					<div class="flex h-full items-start justify-end">
						<p class="text-right text-sm tracking-widest">Definitions of Fascism</p>
					</div>
					<div class="space-y-2 pr-[8em] md:col-span-3">
						<p class="text-sm">
							<a
								href="https://archive.org/details/in.ernet.dli.2015.217879/mode/2up"
								target="_blank"
								rel="noopener noreferrer"
							>
								The Doctrine of Fascism
							</a>
						</p>

						<p class="text-sm">
							Interview with Henri Massis Griffiths, Richard (2005). Fascism. New York: Continuum.
							p. 103. ISBN 978-0826478566.
						</p>
						<p class="text-sm">
							Griffiths, Richard (2005). Fascism. New York: Continuum. p. 103. ISBN 978-0826478566.
						</p>
						<p class="text-sm">
							<a
								href="https://www.marxists.org/reference/subject/philosophy/works/ge/benjamin.htm"
								target="_blank"
								rel="noopener noreferrer"
							>
								Walter Benjamin (1935) "The Work of Art in the Age of Mechanical Reproduction",
								ch.XIX/Epilogue, link to full translated text (published by Schocken/Random House,
								ed. by Hannah Arendt.
							</a>
						</p>
						<p class="text-sm">
							<a
								href="https://ruthbenghiat.com/2022/12/what-is-fascism-2/"
								target="_blank"
								rel="noopener noreferrer"
							>
								Ruth Ben-Ghiat, What is Fascism
							</a>
						</p>
						<p class="text-sm">Robert Paxton, Anatomy of Fascism</p>
						<p class="text-sm">
							<a
								href="https://www.marxists.org/glossary/terms/f/a.htm"
								target="_blank"
								rel="noopener noreferrer"
							>
								Encyclopedia of Marxism
							</a>
						</p>
						<p class="text-sm">
							<a
								href="https://www.nytimes.com/2022/05/19/opinion/russia-fascism-ukraine-putin.html"
								target="_blank"
								rel="noopener noreferrer"
							>
								We Should Say It. Russia Is Fascist.
							</a>
						</p>
						<p class="text-sm">
							<a
								href="https://archive.org/details/encyclopediaofeu02stea/page/509/mode/1up"
								target="_blank"
								rel="noopener noreferrer"
							>
								Alexander De Grand (2001). "Fascism and Nazism". In Stearns, Peter (ed.).
								Encyclopedia of European Social History from 1350 to 2000. Vol. 2. New York: Charles
								Scribner's Sons. pp. 509–510. ISBN 978-0-684-80582-5.
							</a>
						</p>
						<p class="text-sm">
							<a
								href="https://www.britannica.com/topic/fascism"
								target="_blank"
								rel="noopener noreferrer"
							>
								Soucy, Robert (3 December 2026) "Fascism". Encyclopaedia Britannica. Retrieved 13
								June 2022.
							</a>
						</p>
						<p class="text-sm">
							<a
								href="https://languagemuseum.ca/books/canadian-oxford-dictionary-2nd-edition/"
								target="_blank"
								rel="noopener noreferrer"
							>
								Barber, Katherine (2004-06-30). The Canadian Oxford Dictionary (2nd ed.). Oxford
								University Press. p. 539. ISBN 0195418166.
							</a>
						</p>
					</div>
				</div>
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 px-10 py-2 sm:px-12 md:grid-cols-4"
				>
					<div class="flex h-full items-start justify-end">
						<p class="text-right text-sm tracking-widest">National Leadership Data</p>
					</div>
					<div class="space-y-2 pr-[8em] md:col-span-3">
						<p class="text-sm">
							<a
								href="https://www.tni.org/en/mapping-fascism#deal-with-the-devil"
								target="_blank"
								rel="noopener noreferrer"
							>
								Mapping Fascism, Reactionary International
							</a>
						</p>
						<p class="text-sm">
							<a
								href="https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/HJK7DN"
								target="_blank"
								rel="noopener noreferrer"
							>
								Country and Organization Leader Travel (COLT) Database and Codebook
							</a>
						</p>
					</div>
				</div>
			</div>
		</div>
	</div>

	<div id="credits">
		<div class="flex pb-[10em]">
			<div class="m-auto flex w-full flex-col items-center gap-4 p-12 text-secondary">
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 py-2 sm:px-12 md:grid-cols-4"
				>
					<div>
						<h1 class="text-md text-right">Credits</h1>
					</div>
					<div class="flex h-full items-end space-y-2 md:col-span-3"></div>
				</div>
				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 px-10 py-2 sm:px-12 md:grid-cols-4"
				>
					<div class="flex h-full items-start justify-end">
						<p class="text-right text-sm tracking-widest">Design & Development</p>
					</div>
					<div class="space-y-2 pr-[8em] md:col-span-3">
						<p class="text-sm">Jasper Katzban 2026</p>
					</div>
				</div>

				<div
					class="mx-auto grid w-full max-w-7xl grid-cols-1 items-center gap-12 px-10 py-2 sm:px-12 md:grid-cols-4"
				>
					<div class="flex h-full items-start justify-end">
						<p class="text-right text-sm tracking-widest">Context</p>
					</div>
					<div class="space-y-2 pr-[8em] md:col-span-3">
						<p class="text-sm">
							T1 Design Studio with Arthur Roeloffzen at Design Academy Eindhoven
						</p>
						<p class="text-sm">Information Design MA</p>
						<p class="text-sm">Design Academy Eindhoven</p>
					</div>
				</div>
			</div>
		</div>
	</div>
</div>

<style>
	p {
		line-height: 1.4;
	}
</style>
