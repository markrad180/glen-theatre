<script lang="ts">
	import { AFTER, BEFORE, BRYAN, CONDITION, EVENTS, FACTS, HISTORY, HISTORY_PHOTO, MADDIE, PROGRESS, SHOW_PROGRESS, THEATER } from '#lib/content';
	import Header from '#lib/components/Header.svelte';
	import Lights from '#lib/components/Lights.svelte';
	import Reveal from '#lib/components/Reveal.svelte';
	import SectionHead from '#lib/components/SectionHead.svelte';
	import SlotImage from '#lib/components/SlotImage.svelte';
	import Compare from '#lib/components/Compare.svelte';
	import Donate from '#lib/components/Donate.svelte';

	const BEAMS = [
		{ x: '14%', rest: '-16deg', from: '42deg', d: '0s' },
		{ x: '50%', rest: '0deg', from: '-32deg', d: '0.25s' },
		{ x: '86%', rest: '16deg', from: '-42deg', d: '0.5s' }
	];

	// Marquee light effect: 'chase' (comets sweep the perimeter) or 'blink' (static alternating).
	const MARQUEE = { effect: 'chase', heads: 6 };

	type SideKey = 'top' | 'right' | 'bottom' | 'left';

	// Perimeter sides, in chase-loop order (top→right→bottom→left). `reverse`/`flip`
	// shape each side's lamp order and corner alternation; `count`/`start` are computed
	// live from the frame size (marquee state) so the lamp pitch stays even at any width.
	// The left/right columns are inset by one lamp pitch (22px = LAMP_PITCH) top and bottom so
	// the top/bottom rows own the four corner lamps — no two lamps stack on a corner.
	const SIDES: { key: SideKey; cls: string; reverse: boolean; flip: boolean; vertical: boolean }[] = [
		{ key: 'top', cls: 'absolute inset-x-0 top-0', reverse: false, flip: false, vertical: false },
		{ key: 'right', cls: 'absolute inset-y-[22px] right-0', reverse: false, flip: false, vertical: true },
		{ key: 'bottom', cls: 'absolute inset-x-0 bottom-0', reverse: true, flip: true, vertical: false },
		{ key: 'left', cls: 'absolute inset-y-[22px] left-0', reverse: true, flip: true, vertical: true }
	];

	// Constant lamp pitch in px (11px lamp + 11px gap). Each side renders round(len/pitch)
	// lamps so the spacing is identical on all four sides regardless of frame size.
	const LAMP_PITCH = 22;

	let lit = $state(false);
	let signed = $state(false);
	let visionEl: HTMLElement | undefined = $state();
	let frameEl: HTMLElement | undefined = $state();
	let marquee = $state<{ counts: Record<SideKey, number>; starts: Record<SideKey, number>; total: number }>({
		counts: { top: 36, right: 12, bottom: 36, left: 12 },
		starts: { top: 0, right: 36, bottom: 48, left: 84 },
		total: 96
	});

	$effect(() => {
		if (!visionEl) return;
		const io = new IntersectionObserver(([e]) => (lit = e.isIntersecting), {
			rootMargin: '-20% 0px -20% 0px'
		});
		io.observe(visionEl);
		return () => io.disconnect();
	});

	$effect(() => {
		if (!frameEl) return;
		const el = frameEl;
		const compute = () => {
			const w = el.clientWidth;
			const h = el.clientHeight;
			// Even-pitch counts, then round the total to a multiple of 12. The chase keyframes
			// (chase-flash-6) are tuned for 8-lamp comets on a 96-lamp loop, so a comet spans
			// T/12 lamps; a whole-lamp comet width keeps the sweep crisp instead of the comets
			// flickering in/out at sub-lamp edges. The side columns are inset by one lamp pitch
			// (22px) top and bottom (they don't own the corner lamps), so count them over the
			// reduced height. Redistribute to preserve the frame's W:H ratio.
			const sideLen = h - 2 * LAMP_PITCH;
			const topRaw = Math.max(4, Math.round(w / LAMP_PITCH));
			const sideRaw = Math.max(1, Math.round(sideLen / LAMP_PITCH));
			const total = Math.max(12, Math.round((2 * (topRaw + sideRaw)) / 12) * 12);
			const half = total / 2;
			const top = Math.round((half * w) / (w + sideLen));
			const side = half - top;
			marquee = {
				counts: { top, right: side, bottom: top, left: side },
				// Strip order is top(top), right(side), bottom(top), left(side), so the left
				// offset accumulates the *bottom* strip's `top` lamps, not `side`.
				starts: { top: 0, right: top, bottom: top + side, left: 2 * top + side },
				total
			};
		};
		compute();
		const ro = new ResizeObserver(compute);
		ro.observe(el);
		return () => ro.disconnect();
	});
</script>

<Header />

<main id="top">
	<!-- HERO: marquee -->
	<section class="velvet relative flex min-h-[100svh] items-center justify-center px-5 pt-28 pb-16">
		<div class="w-full max-w-5xl">
			<div class="border border-gold/70 bg-ink/90 p-3 shadow-[0_0_60px_rgba(242,185,59,0.18)] md:p-5">
				<div class="relative border border-gold/30 p-4 md:p-6" bind:this={frameEl}>
					{#each SIDES as s}
						<Lights
							{...s}
							count={marquee.counts[s.key]}
							start={marquee.starts[s.key]}
							chaseCount={marquee.total}
							chase={MARQUEE.effect === 'chase'}
							heads={MARQUEE.heads}
							flip={MARQUEE.effect === 'blink' && s.flip}
							className={s.cls}
						/>
					{/each}
					<div class="px-2 py-10 text-center md:py-16">
						<p class="font-ticket text-xs uppercase tracking-[0.3em] text-cream/80 sm:text-sm sm:tracking-[0.4em]">
							{THEATER.town} · Coming Soon
						</p>
						<h1 class="font-display marquee-glow my-6 text-4xl leading-[1.08] text-gold-soft sm:text-6xl md:text-8xl">
							{THEATER.name}
						</h1>
						<p class="font-display text-xl italic text-cream/90 sm:text-2xl md:text-4xl">{THEATER.tagline}</p>
					</div>
				</div>
			</div>
			<div class="mt-10 flex flex-col items-stretch justify-center gap-4 sm:flex-row sm:items-center">
				<a
					href="#vision"
					class="font-display border border-gold px-8 py-3 text-center text-lg text-gold-soft transition hover:bg-gold hover:text-ink"
				>
					See the Vision
				</a>
				<a
					href="#give"
					class="font-display bg-curtain px-8 py-3 text-center text-lg text-cream transition hover:bg-gold hover:text-ink"
				>
					Help Restore It
				</a>
			</div>
		</div>
	</section>

	<!-- HISTORY -->
	<section id="history" class="scroll-mt-16 px-5 py-20 md:py-28">
		<SectionHead kicker="Feature Presentation" title="A Century of Show Business">
			Entertaining families in Glen Rock for over a century with music, movies, and magic.
		</SectionHead>

		<div class="mx-auto grid max-w-6xl gap-16 lg:grid-cols-[1fr_360px]">
			<ol class="relative space-y-12 border-l-2 border-gold/40 pl-8">
				{#each HISTORY as h, i}
					<Reveal delay={i * 80}>
						<li class="relative list-none">
							<span class="absolute top-2 -left-[41px] h-4 w-4 rounded-full bg-gold shadow-[0_0_14px_#f2b93b]"></span>
							<p class="font-ticket text-gold">{h.year}</p>
							<h3 class="font-display mt-1 text-3xl text-cream">{h.title}</h3>
							<p class="mt-3 max-w-xl text-lg font-light leading-relaxed text-cream/80">{h.text}</p>
						</li>
					</Reveal>
				{/each}
			</ol>
			<Reveal>
				<aside class="space-y-8 lg:sticky lg:top-28">
					<div class="relative">
						<div class="absolute -inset-3 border-2 border-gold/60"></div>
						<SlotImage
							src={HISTORY_PHOTO.src}
							alt={HISTORY_PHOTO.alt}
							label="The facade"
							className="relative aspect-[137/100] w-full grayscale"
							loading="eager"
						/>
					</div>
					<div class="grid grid-cols-2 gap-px bg-gold/40 border border-gold/40">
						{#each FACTS as f}
							<div class="bg-ink p-6 text-center">
								<p class="font-display marquee-glow text-4xl text-gold-soft">{f.value}</p>
								<p class="font-ticket mt-2 text-xs uppercase tracking-widest text-cream/70">{f.label}</p>
							</div>
						{/each}
					</div>
				</aside>
			</Reveal>
		</div>
	</section>

	<!-- BEFORE -->
	<section id="today" class="scroll-mt-16 bg-ink px-5 py-20 md:py-28">
		<SectionHead kicker="The Way It Is" title="Intermission">
			Years of quiet have taken their toll. This is the building today, in its honest, unpolished condition.
		</SectionHead>
		<div class="mx-auto grid max-w-6xl gap-6 md:grid-cols-2">
			{#each BEFORE as b, i}
				<Reveal delay={(i % 2) * 100}>
					<figure>
						<SlotImage
							src={b.src}
							alt={b.alt}
							label={b.label}
							className="aspect-[4/3] w-full border-4 border-cream/80 grayscale-[35%] sepia-[20%]"
						/>
						<figcaption class="font-ticket mt-2 text-sm uppercase tracking-[0.25em] text-cream/60">
							Fig. {i + 1} — {b.label}
						</figcaption>
					</figure>
				</Reveal>
			{/each}
		</div>
		<Reveal className="mx-auto mt-12 max-w-4xl">
			<div class="grid gap-8 border border-gold/30 p-6 md:grid-cols-[1fr_auto] md:items-center md:p-10">
				<div>
					<p class="font-ticket text-sm uppercase tracking-[0.3em] text-gold">Condition report</p>
					<ul class="mt-4 grid gap-y-3 text-xl font-light text-cream/85">
						{#each CONDITION as c}
							<li>— {c}</li>
						{/each}
					</ul>
				</div>
				<div class="text-center md:border-l md:border-gold/30 md:pl-10">
					<p class="font-display marquee-glow text-5xl text-gold-soft">$500,000</p>
					<p class="font-ticket mt-2 text-xs uppercase tracking-widest text-cream/70">
						Estimated for restoration
					</p>
				</div>
			</div>
		</Reveal>
	</section>

	<!-- AFTER (spotlight beams inline — single use) -->
	<section
		id="vision"
		bind:this={visionEl}
		class="relative overflow-hidden velvet-flat scroll-mt-16 px-5 py-20 md:py-28 {lit ? 'lit' : ''}"
	>
		<div class="spots" aria-hidden="true">
			{#each BEAMS as b}
				<i class="beam" style="--x: {b.x}; --rest: {b.rest}; --from: {b.from}; --d: {b.d}"></i>
			{/each}
		</div>
		<div class="relative z-10">
			<SectionHead kicker="Coming Attractions" title="The Grand Reopening">
				Renderings of what the theater could become. Drag the slider to pull back the curtain. Our restoration is built on real local craftsmanship, historic preservation, and real live artistry. While the physical work is underway, this is a digital concept rendering so you can picture where we're headed.
			</SectionHead>
			<div class="mx-auto grid max-w-6xl gap-10 lg:grid-cols-2">
				{#each AFTER as a}
					<Reveal className="mx-auto w-full max-w-2xl lg:max-w-none">
						<Compare
							before={a.before}
							after={a.after}
							label={a.label}
							beforePos={a.beforePos}
							afterPos={a.afterPos}
						/>
					</Reveal>
				{/each}
			</div>
		</div>
	</section>

	<!-- STARRING -->
	<section id="starring" class="scroll-mt-16 px-5 py-20 md:py-28">
		<div class="mx-auto max-w-6xl">
			<div class="text-center">
				<p class="font-ticket mb-3 text-sm uppercase tracking-[0.35em] text-gold">Starring</p>
				<h2 class="font-display marquee-glow text-5xl text-gold-soft md:text-7xl">Maddie and Bryan Parnell</h2>
			</div>
			<div class="mt-14 grid items-start gap-10 lg:grid-cols-3">
				<Reveal delay={120} className="mx-auto w-full max-w-sm lg:order-2">
					<div class="relative">
						<div class="absolute -inset-3 border-2 border-gold/60"></div>
						<SlotImage src={BRYAN.photo} alt="Maddie and Bryan standing together outdoors" label="Maddie and Bryan" className="relative aspect-square w-full" />
					</div>
				</Reveal>
				<Reveal className="lg:order-1">
					<p class="font-display text-2xl italic text-cream">Designer – Cake Decorator – Travel Enthusiast</p>
					<ul class="font-ticket mt-6 space-y-2 text-cream/80">
						<li>★ Founder, Mad Sweets (since 2017)</li>
						<li>★ Based in Hampstead, MD</li>
						<li>★ Sculpted cakes, sugar cookies, pastries</li>
						<li>★ Culinary trained – food-service management - catering & retail facilities</li>
						<li>★ Johnson & Wales Alum – Charlotte</li>
					</ul>
					<div class="mt-6 flex justify-start lg:justify-end">
						<a
							href={MADDIE.instagram}
							target="_blank"
							rel="noreferrer"
							aria-label="Connect on Instagram (Mad Sweets)"
							class="font-display inline-block border-2 border-gold px-3 py-1.5 text-xs text-gold-soft transition hover:bg-gold hover:text-ink"
						>
							Connect on Instagram
						</a>
					</div>
				</Reveal>
				<Reveal delay={240} className="lg:order-3">
					<p class="font-display text-2xl italic text-cream">Engineer – Musician – History Enthusiast</p>
					<ul class="font-ticket mt-6 space-y-2 text-cream/80">
						<li>★ Founder, Retro Sound Works (2012)</li>
						<li>★ Former Broadcast Engineer, iHeartMedia</li>
						<li>★ VP – Susquehanna Valley Theatre Organ Society</li>
						<li>★ Glen Rock Historic Preservation Society</li>
						<li>★ Drexel University Alum</li>
					</ul>
					<div class="mt-6 flex flex-wrap gap-2">
						<a
							href={BRYAN.instagram}
							target="_blank"
							rel="noreferrer"
							aria-label="Connect on Instagram (Retro Sound Works)"
							class="font-display inline-block border-2 border-gold px-3 py-1.5 text-xs text-gold-soft transition hover:bg-gold hover:text-ink"
						>
							Connect on Instagram
						</a>
						<a
							href={BRYAN.linkedin}
							target="_blank"
							rel="noreferrer"
							class="font-display inline-block border-2 border-gold px-3 py-1.5 text-xs text-gold-soft transition hover:bg-gold hover:text-ink"
						>
							Connect on LinkedIn
						</a>
					</div>
				</Reveal>
			</div>
			<Reveal>
				<p class="mx-auto mt-16 max-w-4xl border-t border-gold/20 pt-12 text-lg font-light leading-relaxed text-cream/80">
					Thank you for checking out our project. Since buying our first home in Hanover, PA 5 years ago, we
					have enjoyed regular trips to historic theaters throughout the country as part of our involvement
					with the American Theatre Organ Society, an organization dedicated to the preservation and
					presentation of the mighty organs that accompanied silent films in the 1910’s and 1920’s. We also
					regularly go to see live concerts, theatrical productions, and other live entertainment. When we saw
					that The Glen Theatre needed to be restored, we decided to put everything we have into seeing if we
					could save it, to give people in southern York County a place for community, entertainment, and joy.
					This is a serious passion project, and we intend to keep our day jobs so that we can reinvest
					everything we can into improving the theatre, its programming, and everything we can offer to the
					community.
				</p>
			</Reveal>
		</div>
	</section>

	<!-- PROGRESS + EVENTS (hidden until there's progress to show — see SHOW_PROGRESS) -->
	{#if SHOW_PROGRESS}
	<section id="progress" class="scroll-mt-16 bg-ink px-5 py-20 md:py-28">
		<SectionHead kicker="Now Showing" title="Progress Reel">
			Follow the restoration frame by frame, and come see it in person.
		</SectionHead>
		<div class="mx-auto grid max-w-6xl gap-6 sm:grid-cols-2 lg:grid-cols-3">
			{#each PROGRESS as p, i}
				<Reveal delay={i * 100} className={i === 2 ? 'sm:col-span-2 lg:col-span-1' : ''}>
					<article class="group border border-gold/30 bg-velvet-deep transition hover:border-gold">
						<div class="overflow-hidden">
							<SlotImage
								src={p.src}
								alt={p.title}
								label={p.title}
								className="aspect-[4/3] w-full transition duration-700 group-hover:scale-105"
							/>
						</div>
						<div class="p-5">
							<p class="font-ticket text-xs uppercase tracking-[0.25em] text-gold">{p.date}</p>
							<h3 class="font-display mt-2 text-2xl text-cream">{p.title}</h3>
							<p class="mt-2 font-light text-cream/70">{p.text}</p>
						</div>
					</article>
				</Reveal>
			{/each}
		</div>

		<div class="mx-auto mt-20 grid max-w-6xl gap-10 lg:grid-cols-[1fr_420px]">
			<Reveal>
				<h3 class="font-display mb-6 text-3xl text-gold-soft">Upcoming Events</h3>
				<ul class="divide-y divide-gold/25 border-y border-gold/25">
					{#each EVENTS as e}
						<li class="flex items-center gap-6 py-5">
							<div class="w-16 border border-gold py-2 text-center">
								<p class="font-ticket text-xs tracking-widest text-gold">{e.date}</p>
								<p class="font-display text-2xl">{e.day}</p>
							</div>
							<div>
								<p class="font-display text-xl">{e.title}</p>
								<p class="font-light text-cream/70">{e.note}</p>
							</div>
						</li>
					{/each}
				</ul>
			</Reveal>
			<Reveal delay={120}>
				<form
					onsubmit={(e) => {
						e.preventDefault();
						signed = true;
					}}
					class="border-2 border-gold bg-velvet p-7"
				>
					<h3 class="font-display text-2xl text-gold-soft">Join the Mailing List</h3>
					<p class="mt-2 font-light text-cream/75">Get event invitations and restoration news.</p>
					{#if signed}
						<p class="font-ticket mt-6 text-gold">You’re on the list. See you at the movies.</p>
					{:else}
						<div class="mt-6 space-y-4">
							<input
								required
								type="email"
								placeholder="Email address"
								aria-label="Email address"
								class="w-full border-b-2 border-gold/50 bg-transparent px-1 py-2 placeholder:text-cream/50 focus:border-gold focus:outline-none"
							/>
							<label class="flex items-center gap-3 text-sm">
								<input type="checkbox" checked class="h-4 w-4 accent-[#f2b93b]" /> Notify me about events
							</label>
							<label class="flex items-center gap-3 text-sm">
								<input type="checkbox" checked class="h-4 w-4 accent-[#f2b93b]" /> Send progress updates
							</label>
							<button
								class="font-display w-full cursor-pointer bg-gold px-4 py-3 text-lg text-ink transition hover:bg-gold-soft"
							>
								Sign Me Up
							</button>
						</div>
					{/if}
				</form>
			</Reveal>
		</div>
	</section>

	{/if}

	<!-- DONATE -->
	<section id="give" class="velvet scroll-mt-16 px-5 py-20 md:py-28">
		<SectionHead kicker="Box Office" title="Take Your Seat in History">
			Every dollar, every hour, and every skill brings the marquee closer to shining again. Choose how you’d like to
			help out.
		</SectionHead>
		<Reveal>
			<Donate />
		</Reveal>
	</section>
</main>

<footer class="bg-ink px-5 py-10">
	<Lights className="mb-8" />
	<p class="font-display text-center text-2xl text-gold-soft">{THEATER.name}</p>
	<p class="font-ticket mt-2 text-center text-xs uppercase tracking-[0.3em] text-cream/60">
		{THEATER.address} · {THEATER.town}
	</p>
</footer>
