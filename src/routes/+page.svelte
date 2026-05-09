<script lang="ts">
	import LogoIcon from '$lib/LogoIcon.svelte';

	const heroBrands = [
		{ name: 'Stripe', style: 'font-family: Georgia, serif; font-weight: 700; letter-spacing: -0.02em; font-size: 15px;' },
		{ name: 'Coinbase', style: 'font-family: Arial, sans-serif; font-weight: 900; letter-spacing: 0.08em; font-size: 13px; text-transform: uppercase;' },
		{ name: 'Uniswap', style: 'font-family: "Trebuchet MS", sans-serif; font-weight: 600; letter-spacing: 0.01em; font-size: 15px; font-style: italic;' },
		{ name: 'Aave', style: 'font-family: "Courier New", monospace; font-weight: 700; letter-spacing: 0.12em; font-size: 13px; text-transform: uppercase;' },
		{ name: 'Compound', style: 'font-family: Palatino, "Book Antiqua", serif; font-weight: 400; letter-spacing: -0.01em; font-size: 16px;' },
		{ name: 'MakerDAO', style: 'font-family: Impact, "Arial Narrow", sans-serif; font-weight: 400; letter-spacing: 0.04em; font-size: 14px;' },
		{ name: 'Chainlink', style: 'font-family: Verdana, sans-serif; font-weight: 700; letter-spacing: -0.03em; font-size: 13px;' }
	];

	const backers = [
		{ name: 'Fundamental Labs', style: 'font-family: "Times New Roman", serif; font-weight: 400; letter-spacing: 0.02em; font-size: 14px;' },
		{ name: 'KUCOIN', style: 'font-family: Arial Black, sans-serif; font-weight: 900; letter-spacing: 0.08em; font-size: 16px;' },
		{ name: 'NGC', style: 'font-family: Impact, sans-serif; font-weight: 700; letter-spacing: 0.05em; font-size: 18px;' },
		{ name: 'NxGen', style: 'font-family: Georgia, serif; font-weight: 600; letter-spacing: -0.02em; font-size: 17px;' },
		{ name: 'Matter Labs', style: 'font-family: Helvetica, Arial, sans-serif; font-weight: 700; letter-spacing: -0.01em; font-size: 15px;' },
		{ name: 'DEXTools', style: 'font-family: Verdana, sans-serif; font-weight: 700; letter-spacing: 0.06em; font-size: 14px; text-transform: uppercase;' },
		{ name: 'NGRAVE', style: 'font-family: "Courier New", monospace; font-weight: 700; letter-spacing: 0.18em; font-size: 14px;' },
		{ name: 'Polychain', style: 'font-family: Palatino, serif; font-weight: 500; letter-spacing: 0.03em; font-size: 15px;' }
	];

	const ctaArrow = 'M5 12h14m0 0-6-6m6 6-6 6';
</script>

<svelte:head>
	<title>cashclover</title>
	<meta name="description" content="cashclover is a premium stablecoin landing page for reward-powered digital dollars." />
</svelte:head>

<main class="flex flex-col bg-[#F5F5F5]">
	<section id="news" class="relative flex h-screen flex-col overflow-hidden">
		<nav class="absolute left-0 right-0 top-0 z-20 px-6 py-5">
			<div class="mx-auto flex max-w-[88rem] items-center justify-between">
				<div class="flex items-center gap-2">
					<LogoIcon class="h-8 w-7 text-black" />
					<span class="text-2xl font-medium tracking-tight text-black">Cashclover</span>
				</div>

				<div class="hidden items-center gap-8 md:flex">
					<a href="#network" class="text-base font-medium text-gray-700 transition-colors duration-200 hover:text-black">Network</a>
					<a href="#ecosystem" class="text-base font-medium text-gray-700 transition-colors duration-200 hover:text-black">Ecosystem</a>
					<a href="#rewards" class="text-base font-medium text-gray-700 transition-colors duration-200 hover:text-black">Rewards</a>
					<a href="#help" class="text-base font-medium text-gray-700 transition-colors duration-200 hover:text-black">Help</a>
					<a href="#news" class="text-base font-medium text-gray-700 transition-colors duration-200 hover:text-black">News</a>
				</div>

				<button class="rounded-full bg-black px-7 py-2.5 text-base font-medium text-white transition-colors duration-200 hover:bg-gray-800" type="button">
					Open Wallet
				</button>
			</div>
		</nav>

		<div class="flex flex-1 items-end px-6 pb-6 pt-20">
			<div class="mx-auto w-full max-w-[88rem]">
				<div class="relative overflow-hidden rounded-2xl" style="height: calc(100vh - 96px)">
					<video autoplay loop muted playsinline class="absolute inset-0 h-full w-full object-cover">
						<source src="https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260423_161253_c72b1869-400f-45ed-ac0c-52f68c2ed5bd.mp4" type="video/mp4" />
					</video>

					<div class="relative z-10 flex h-full flex-col items-start justify-start p-12 pt-36">
						<h1 class="mb-4 max-w-xl text-5xl font-medium leading-tight tracking-[-0.04em] text-black md:text-6xl">
							Your Wealth<br />Works
						</h1>
						<p class="mb-8 max-w-md text-base leading-relaxed text-black/70 md:text-lg">
							An automated, reward-powered digital dollar built for native passive earnings and effortless connection into DeFi.
						</p>

						<button class="inline-flex items-center gap-3 rounded-full bg-black py-2 pl-8 pr-2 text-base font-medium text-white transition-colors duration-200 hover:bg-gray-800 md:text-lg" type="button">
							<span>Join us</span>
							<span class="flex items-center justify-center rounded-full bg-white p-2 text-black">
								<svg viewBox="0 0 24 24" aria-hidden="true" class="h-5 w-5">
									<path d={ctaArrow} fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" />
								</svg>
							</span>
						</button>

						<div class="mt-24 w-full max-w-md overflow-hidden">
							<div class="marquee-track">
								{#each Array(2) as _}
									{#each heroBrands as brand}
										<span class="mx-7 shrink-0 whitespace-nowrap text-black/60" style={brand.style}>{brand.name}</span>
									{/each}
								{/each}
							</div>
						</div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section id="network" class="bg-[#F5F5F5] px-6 py-24">
		<div class="mx-auto max-w-[88rem]">
			<div class="mb-16 grid grid-cols-1 items-start gap-12 md:grid-cols-2">
				<div>
					<h2 class="mb-8 text-4xl font-medium leading-tight tracking-[-0.03em] text-black md:text-5xl">Meet Cashclover.</h2>
					<button class="inline-flex items-center gap-3 rounded-full bg-black py-2 pl-8 pr-2 text-base font-medium text-white transition-colors duration-200 hover:bg-gray-800" type="button">
						<span>Discover it</span>
						<span class="flex items-center justify-center rounded-full bg-white p-2 text-black">
							<svg viewBox="0 0 24 24" aria-hidden="true" class="h-5 w-5">
								<path d={ctaArrow} fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" />
							</svg>
						</span>
					</button>
				</div>
				<p class="max-w-2xl text-2xl leading-relaxed text-black/70 md:text-3xl">
					Cashclover is a reward-earning dollar coin that lets your savings grow while remaining tied to the U.S. dollar.
				</p>
			</div>

			<div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
				<div class="rounded-2xl bg-cover bg-right lg:bg-center p-7 text-black lg:col-span-2" style="background-image: url('https://images.higgs.ai/?default=1&output=webp&url=https%3A%2F%2Fd8j0ntlcm91z4.cloudfront.net%2Fuser_38xzZboKViGWJOttwIXH07lWA1P%2Fhf_20260423_164207_f243351d-ed59-48ec-83a0-a5e996bdbe3c.png&w=1280&q=85'); min-height: 20rem;">
					<div class="flex min-h-80 flex-col justify-between">
						<h3 class="max-w-xs text-2xl font-medium leading-snug tracking-[-0.02em]">Savings that bloom</h3>
						<p class="max-w-xs text-base text-black/70">Gain steady returns as your dollar tokens are routed into top-performing DeFi strategies.</p>
					</div>
				</div>

				<div class="rounded-2xl bg-[#2B2644] p-7 text-white" style="min-height: 20rem;">
					<div class="flex min-h-80 flex-col justify-between">
						<h3 class="text-2xl font-medium leading-snug tracking-[-0.02em]">Always fluid,<br />always pegged.</h3>
						<p class="text-base text-white/60">Keep fully dollar-anchored with on-demand access to funds — no lockups or waits.</p>
					</div>
				</div>

				<div class="rounded-2xl bg-[#2B2644] p-7 text-white" style="min-height: 20rem;">
					<div class="flex min-h-80 flex-col justify-between">
						<h3 class="text-2xl font-medium leading-snug tracking-[-0.02em]">Fully<br />automated</h3>
						<p class="text-base text-white/60">Skip the task of tuning positions yourself. Cashclover runs in the background for you.</p>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section id="ecosystem" class="bg-[#F5F5F5] px-6 py-16">
		<div class="mx-auto grid max-w-[88rem] grid-cols-1 items-center gap-8 md:grid-cols-4">
			<div class="text-base leading-relaxed text-black/70 md:col-span-1">
				Funded by premier partners
				<br />and forward-thinking leaders.
			</div>
			<div class="overflow-hidden md:col-span-3">
				<div class="backers-track">
					{#each Array(2) as _}
						{#each backers as backer}
							<span class="mx-10 shrink-0 whitespace-nowrap text-black/50" style={backer.style}>{backer.name}</span>
						{/each}
					{/each}
				</div>
			</div>
		</div>
	</section>

	<section id="help" class="bg-[#F5F5F5] px-6 py-24">
		<div class="mx-auto grid max-w-[88rem] grid-cols-1 gap-8 md:grid-cols-2">
			<div class="md:pr-12 md:pt-2">
				<p class="mb-2 text-sm text-black/60">Cashclover in Practice</p>
				<h2 class="mb-6 text-5xl font-medium leading-none tracking-[-0.04em] text-black md:text-6xl">Use modes</h2>
				<p class="max-w-sm text-base leading-relaxed text-black/60">
					Cashclover powers a wide range of modes for builders, companies and treasuries wanting safe and rewarding stablecoin integrations plus more
				</p>
			</div>

			<div class="group relative min-h-[720px] overflow-hidden rounded-3xl">
				<video autoplay loop muted playsinline class="absolute inset-0 h-full w-full object-cover">
					<source src="https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260423_183428_ab5e672a-f608-4dcb-b319-f3e040f02e2d.mp4" type="video/mp4" />
				</video>

				<div class="absolute top-0 z-10 flex h-max w-full flex-col justify-end p-10 md:p-12">
					<h3 class="mb-5 text-4xl font-medium leading-tight tracking-[-0.03em] text-black md:text-5xl">Commerce</h3>
					<p class="mb-8 max-w-md text-base leading-relaxed text-black/70">
						Lift customer retention by offering Cashclover, a trusted dollar-backed stablecoin with strong yields, letting your patrons earn with zero effort on your platform.
					</p>
					<a href="#network" class="inline-flex items-center gap-3 text-base font-medium text-black transition-colors duration-200 hover:text-gray-800">
						<span class="flex h-9 w-9 items-center justify-center rounded-full bg-white/80 backdrop-blur transition-colors duration-200 group-hover:bg-white">
							<svg viewBox="0 0 24 24" aria-hidden="true" class="h-4 w-4 text-black">
								<path d={ctaArrow} fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" />
							</svg>
						</span>
						<span>Know more</span>
					</a>
				</div>
			</div>
		</div>
	</section>

	<footer class="bg-[#F5F5F5] px-6 pb-10 pt-20">
		<div class="mx-auto max-w-[88rem] rounded-3xl border border-black/10 bg-white/60 p-8 backdrop-blur-sm md:p-10">
			<div class="grid grid-cols-1 gap-12 md:grid-cols-12">
				<div class="md:col-span-4">
					<div class="mb-5 flex items-center gap-2">
						<LogoIcon class="h-8 w-7 text-black" />
						<span class="text-2xl font-medium tracking-tight text-black">Cashclover</span>
					</div>
					<p class="max-w-sm text-base leading-relaxed text-black/60">
						A reward-forward digital dollar stack designed for secure yield, smooth settlement, and modern treasury flows.
					</p>
				</div>

				<div class="md:col-span-8">
					<div class="grid grid-cols-2 gap-8 sm:grid-cols-4">
						<div>
							<h4 class="mb-4 text-sm font-medium tracking-[-0.01em] text-black">Product</h4>
							<ul class="space-y-3 text-sm text-black/60">
								<li><a href="#network" class="transition-colors duration-200 hover:text-black">USD Stablecoin</a></li>
								<li><a href="#rewards" class="transition-colors duration-200 hover:text-black">Yield Engine</a></li>
								<li><a href="#help" class="transition-colors duration-200 hover:text-black">Payments API</a></li>
								<li><a href="#network" class="transition-colors duration-200 hover:text-black">Treasury Vault</a></li>
							</ul>
						</div>

						<div>
							<h4 class="mb-4 text-sm font-medium tracking-[-0.01em] text-black">Company</h4>
							<ul class="space-y-3 text-sm text-black/60">
								<li><a href="#news" class="transition-colors duration-200 hover:text-black">About</a></li>
								<li><a href="#news" class="transition-colors duration-200 hover:text-black">Careers</a></li>
								<li><a href="#ecosystem" class="transition-colors duration-200 hover:text-black">Partners</a></li>
								<li><a href="#news" class="transition-colors duration-200 hover:text-black">Press</a></li>
							</ul>
						</div>

						<div>
							<h4 class="mb-4 text-sm font-medium tracking-[-0.01em] text-black">Resources</h4>
							<ul class="space-y-3 text-sm text-black/60">
								<li><a href="#help" class="transition-colors duration-200 hover:text-black">Docs</a></li>
								<li><a href="#help" class="transition-colors duration-200 hover:text-black">Support</a></li>
								<li><a href="#news" class="transition-colors duration-200 hover:text-black">Blog</a></li>
								<li><a href="#news" class="transition-colors duration-200 hover:text-black">Status</a></li>
							</ul>
						</div>

						<div>
							<h4 class="mb-4 text-sm font-medium tracking-[-0.01em] text-black">Legal</h4>
							<ul class="space-y-3 text-sm text-black/60">
								<li><a href="#news" class="transition-colors duration-200 hover:text-black">Terms</a></li>
								<li><a href="#news" class="transition-colors duration-200 hover:text-black">Privacy</a></li>
								<li><a href="#news" class="transition-colors duration-200 hover:text-black">Risk Disclosure</a></li>
								<li><a href="#news" class="transition-colors duration-200 hover:text-black">Compliance</a></li>
							</ul>
						</div>
					</div>
				</div>
			</div>

			<div class="mt-10 border-t border-black/10 pt-6">
				<p class="text-sm text-black/50">© {new Date().getFullYear()} Cashclover. All rights reserved.</p>
			</div>
		</div>
	</footer>
</main>

<style>
	.marquee-track {
		display: flex;
		width: max-content;
		animation: marquee 22s linear infinite;
	}

	.backers-track {
		display: flex;
		width: max-content;
		animation: backers-marquee 30s linear infinite;
	}

	@keyframes marquee {
		from {
			transform: translateX(0);
		}

		to {
			transform: translateX(-50%);
		}
	}

	@keyframes backers-marquee {
		from {
			transform: translateX(0);
		}

		to {
			transform: translateX(-50%);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.marquee-track,
		.backers-track {
			animation: none;
		}
	}
</style>
