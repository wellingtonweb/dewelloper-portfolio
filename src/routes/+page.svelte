<script>
	import { onMount } from 'svelte';
	import {
		Sun, Moon, ArrowUpRight, Layers, Terminal, Copy, Check,
		Globe, UserCheck, Bot, ArrowRight, Server, Cpu, Database,
		Container, MessageSquare, Mail, X
	} from 'lucide-svelte';

	// Configurações de Contato (Substitua pelos seus dados reais)
	const WHATSAPP_NUMBER = '5528999999999';
	const EMAIL_DESTINO = 'contato@dewelloper.com.br';

	// Estados reativos (Svelte 5 Runes)
	let isDark = $state(true);
	let copied = $state(false);
	let projetoSelecionado = $state(null);
	let nome = $state('');
	let tipo = $state('Sistema Web Full Stack');
	let mensagem = $state('');

	// Dados dos 4 Projetos
	const projetos = [
        {
			titulo: 'Portifólio DeWelloper',
			categoria: 'Landing Page',
			descricao: 'Landing Page pessoal e comercial desenvolvida para apresentação de serviços e captação de novos clientes com carregamento ultrarrápido e SEO otimizado.',
			arquitetura: 'Frontend responsivo em Svelte oferecendo uma excelente experiência ao usuário.',
			tags: ['Laravel', 'Svelte', 'Tailwind CSS'],
			icone: Globe,
			corIcone: 'bg-[#FF2D20]/10 border-[#FF2D20]/20 text-[#FF2D20]'
		},
		{
			titulo: 'Site Windx',
			categoria: 'Web Institucional',
			descricao: 'Portal institucional e comercial desenvolvido para apresentação de planos, cobertura e captação de novos clientes com carregamento ultrarrápido e SEO otimizado.',
			arquitetura: 'Frontend responsivo em React integrado a APIs Laravel para consulta dinâmica de viabilidade por CEP e envio automatizado de leads comerciais ao CRM.',
			tags: ['Laravel', 'React', 'Tailwind CSS'],
			icone: Globe,
			corIcone: 'bg-[#FF2D20]/10 border-[#FF2D20]/20 text-[#FF2D20]'
		},
		{
			titulo: 'Central do Assinante',
			categoria: 'Portal do Cliente',
			descricao: 'Área restrita completa para gestão financeira e contratual: emissão de segunda via de faturas, pagamentos via Pix/Cartão, desbloqueio em confiança e histórico de consumo.',
			arquitetura: 'Autenticação via Laravel Sanctum, geração instantânea de QR Code Pix via webhooks bancários, filas assíncronas com Redis e painel SPA reativo em React.',
			tags: ['Laravel API', 'React', 'Pix & Cartão'],
			icone: UserCheck,
			corIcone: 'bg-cyan-500/10 border-cyan-500/20 text-cyan-600 dark:text-cyan-400'
		},
		{
			titulo: 'Autoatendimento Windx',
			categoria: 'Automação & Suporte',
			descricao: 'Sistema automatizado de atendimento em tempo real que reduz filas de suporte, realiza diagnósticos iniciais, envia boletos e integra fluxos inteligentes ao ERP.',
			arquitetura: 'Motor de fluxos em Laravel com comunicação em tempo real via WebSockets, verificação automática de status de conexão e abertura de ordens de serviço via API REST.',
			tags: ['Laravel', 'WebSockets', 'APIs REST'],
			icone: Bot,
			corIcone: 'bg-rose-500/10 border-rose-500/20 text-rose-600 dark:text-rose-400'
		}
	];

	const stackItems = [
		{ titulo: 'Backend Laravel', descricao: 'APIs RESTful, filas assíncronas (Jobs), autenticação segura, integração com gateways de pagamento e ERPs.', icone: Server, cor: 'text-[#FF2D20]' },
		{ titulo: 'Frontend React', descricao: 'Interfaces reativas, componentização modular, gestão de estado eficiente e experiência fluida em qualquer tela.', icone: Cpu, cor: 'text-cyan-500' },
		{ titulo: 'Dados & Cache', descricao: 'Modelagem relacional otimizada com MySQL/PostgreSQL e alta velocidade de resposta utilizando Redis.', icone: Database, cor: 'text-emerald-500' },
		{ titulo: 'Deploy & DevOps', descricao: 'Ambientes containerizados com Docker, servidores Linux/Nginx configurados e pipelines automatizados.', icone: Container, cor: 'text-amber-500' }
	];

		// Textos originais das 3 linhas de specialties
	const specialties = [
		'"Portais Corporativos de Alta Conversão",',
		'"Centrais do Assinante & Gateways de Pagamento",',
		'"Autoatendimento Inteligente & Integrações API"'
	];

	// Estado reativo que guarda o texto digitado de cada linha
	let typedLines = $state(['', '', '']);
	let activeLine = $state(0);

	onMount(() => {
		// Mantém sua lógica atual de tema
		const savedTheme = localStorage.getItem('theme');
		isDark = savedTheme !== 'light';
		document.documentElement.classList.toggle('dark', isDark);

		// Efeito Typewriter sequencial nas 3 linhas
		let lineIdx = 0;
		let charIdx = 0;

		const timer = setInterval(() => {
			if (lineIdx >= specialties.length) {
				activeLine = -1; // Finalizou todas as linhas
				clearInterval(timer);
				return;
			}

			activeLine = lineIdx;
			const currentFullText = specialties[lineIdx];

			if (charIdx < currentFullText.length) {
				typedLines[lineIdx] += currentFullText[charIdx];
				charIdx++;
			} else {
				lineIdx++;
				charIdx = 0;
			}
		}, 40); // 35 - Velocidade em ms por caractere (menor = mais rápido)

		return () => clearInterval(timer);
	});


	function toggleTheme() {
		isDark = !isDark;
		document.documentElement.classList.toggle('dark', isDark);
		localStorage.setItem('theme', isDark ? 'dark' : 'light');
	}

	function copyStack() {
		const text = `{ "brand": "DeWelloper", "core_stack": ["Laravel", "React", "Tailwind CSS", "MySQL / Redis"], "specialties": [ "Portais Corporativos de Alta Conversão", "Centrais do Assinante & Gateways de Pagamento", "Autoatendimento Inteligente & Integrações API" ] }`;
		navigator.clipboard.writeText(text);
		copied = true;
		setTimeout(() => (copied = false), 2000);
	}

	function handleWhatsApp(e) {
		e.preventDefault();
		const texto = `Olá, DeWelloper! Meu nome é *${nome}*.\n\n*Interesse:* ${tipo}\n*Detalhes:* ${mensagem}`;
		window.open(`https://wa.me{WHATSAPP_NUMBER}?text=${encodeURIComponent(texto)}`, '_blank');
	}

	function sendEmail() {
		const nomeFinal = nome || 'Visitante';
		const msgFinal = mensagem || 'Gostaria de solicitar um orçamento.';
		const assunto = `[DeWelloper] Novo Contato - ${tipo} (${nomeFinal})`;
		const corpo = `Nome: ${nomeFinal}\nTipo de Projeto: ${tipo}\n\nDetalhes:\n${msgFinal}`;
		window.location.href = `mailto:${EMAIL_DESTINO}?subject=${encodeURIComponent(assunto)}&body=${encodeURIComponent(corpo)}`;
	}
</script>

<svelte:head>
	<title>DeWelloper | Full Stack Laravel & React</title>
</svelte:head>

<div id="top" class="min-h-screen antialiased bg-gradient-to-br from-zinc-50 via-white to-rose-50/60 dark:from-zinc-950 dark:via-[#0d090a] dark:to-rose-950/25 text-zinc-900 dark:text-zinc-100 selection:bg-[#FF2D20]/20 selection:text-[#FF2D20] transition-colors duration-300">
	<!-- Navbar -->
	<header class="fixed top-0 inset-x-0 z-40 border-b border-zinc-200/80 dark:border-white/10 bg-white/80 dark:bg-zinc-950/80 backdrop-blur-md">
		<div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
			<a href="#" class="group flex items-center gap-2 font-mono text-lg font-semibold">
                <span class="text-[#FF2D20]">&lt;</span><span class="shine-text">DeWelloper</span><span class="text-[#FF2D20]">/&gt;</span>
            </a>


			<nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600 dark:text-zinc-400">
				<a href="#projetos" class="hover:text-[#FF2D20] dark:hover:text-white transition-colors">Projetos</a>
				<a href="#stack" class="hover:text-[#FF2D20] dark:hover:text-white transition-colors">Stack & Arquitetura</a>
				<a href="#contato" class="hover:text-[#FF2D20] dark:hover:text-white transition-colors">Contato</a>
			</nav>

			<div class="flex items-center gap-3">
				<a href="#contato" class="inline-flex items-center gap-2 px-4 py-2 rounded-lg bg-[#FF2D20] hover:bg-red-600 text-white font-semibold text-sm shadow-lg shadow-[#FF2D20]/20 transition-all cursor-pointer">
					<span>Iniciar Projeto</span>
					<ArrowUpRight class="w-4 h-4" />
				</a>
                <button onclick={toggleTheme} aria-label="Alternar tema" class="p-2 rounded-lg border border-zinc-200 dark:border-white/10 bg-zinc-100/80 dark:bg-zinc-900/80 hover:border-[#FF2D20]/50 transition-all cursor-pointer">
					{#if isDark}
						<Sun class="w-4 h-4 text-amber-400" />
					{:else}
						<Moon class="w-4 h-4 text-zinc-700" />
					{/if}
				</button>
			</div>
		</div>
	</header>

	<!-- Hero Section -->
	<section class="relative pt-22 pb-20 md:pt-28 md:pb-32 overflow-hidden bg-grid">
		<div class="absolute top-0 left-1/2 -translate-x-1/2 w-[800px] h-[420px] bg-gradient-to-b from-[#FF2D20]/15 via-rose-500/5 to-transparent blur-3xl pointer-events-none"></div>

		<div class="relative max-w-6xl mx-auto px-4 sm:px-6">
			<div class="max-w-3xl">
				<div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-[#FF2D20]/30 bg-[#FF2D20]/10 text-[#FF2D20] font-mono text-xs mb-6">
					<span class="relative flex h-2 w-2">
						<span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-[#FF2D20] opacity-75"></span>
						<span class="relative inline-flex rounded-full h-2 w-2 bg-[#FF2D20]"></span>
					</span>
					Full Stack Developer • Laravel & React
				</div>

				<h1 class="text-3xl sm:text-6xl font-extrabold tracking-tight text-zinc-900 dark:text-white leading-[1.1] mb-6">
					Sistemas web escaláveis e interfaces modernas com
					<span class="text-transparent bg-clip-text bg-gradient-to-r from-[#FF2D20] via-rose-500 to-cyan-500">
						código limpo.
					</span>
				</h1>

				<p class="text-md sm:text-xl text-zinc-600 dark:text-zinc-400 leading-relaxed mb-6 md:mb-10 max-w-2xl">
					Desenvolvemos aplicações completas de ponta a ponta — unindo a robustez do <span class="text-[#FF2D20] font-semibold">Laravel</span> à reatividade dos melhores frameworks conhecidos.
				</p>

				<div class="flex md:flex-wrap items-center gap-4">
					<a href="#projetos" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl bg-zinc-900 dark:bg-white text-white dark:text-zinc-950 font-semibold hover:bg-zinc-800 dark:hover:bg-zinc-200 transition-all cursor-pointer">
						<Layers class="w-4 h-4" />
						<span>Explorar Projetos</span>
					</a>
					<a href="#contato" class="inline-flex items-center gap-2 px-6 py-3.5 rounded-xl border border-zinc-300 dark:border-white/10 bg-white/70 dark:bg-zinc-900/60 hover:border-[#FF2D20]/50 text-zinc-800 dark:text-zinc-200 font-medium backdrop-blur-sm transition-all cursor-pointer">
						<Terminal class="w-4 h-4 text-[#FF2D20]" />
						<span>Solicitar Orçamento</span>
					</a>
				</div>
			</div>

			<!-- Terminal Snippet -->
			<div class="mt-6 md:mt-10 rounded-2xl border border-zinc-200 dark:border-white/10 bg-zinc-900 dark:bg-zinc-900/80 backdrop-blur-md overflow-hidden shadow-2xl max-w-3xl">
				<div class="flex items-center justify-between px-4 py-3 border-b border-white/10 bg-zinc-950">
					<div class="flex items-center gap-2">
						<span class="w-3 h-3 rounded-full bg-[#FF2D20]"></span>
						<span class="w-3 h-3 rounded-full bg-amber-500/80"></span>
						<span class="w-3 h-3 rounded-full bg-emerald-500/80"></span>
					</div>
					<span class="font-mono text-xs text-zinc-400">dewelloper-stack.json</span>
					<button onclick={copyStack} class="text-xs font-mono text-zinc-400 hover:text-white flex items-center gap-1 cursor-pointer">
						{#if copied}
							<Check class="w-3.5 h-3.5 text-[#FF2D20]" />
							<span class="text-[#FF2D20]">Copiado!</span>
						{:else}
							<Copy class="w-3.5 h-3.5" />
							<span>Copiar</span>
						{/if}
					</button>
				</div>
				<pre class="p-5 font-mono text-xs sm:text-sm text-zinc-300 overflow-x-auto leading-relaxed"><code>{'{'}{'\n'}  <span class="text-[#FF2D20]">"brand"</span>: <span class="text-amber-300">"DeWelloper"</span>,{'\n'}  <span class="text-[#FF2D20]">"core_stack"</span>: [<span class="text-rose-400">"Laravel"</span>, <span class="text-cyan-400">"React"</span>, <span class="text-amber-300">"Tailwind CSS"</span>, <span class="text-amber-300">"MySQL / Redis"</span>],{'\n'}  <span class="text-[#FF2D20]">"specialties"</span>: [{'\n'}{#each typedLines as line, i}    <span class="text-amber-300">{line}</span>{#if activeLine === i || (activeLine === -1 && i === typedLines.length - 1)}<span class="inline-block w-0.5 h-5 ml-0.5 align-middle bg-[#FF2D20] animate-pulse"></span>{/if}{'\n'}{/each}  ]{'\n'}{'}'}</code></pre>

			</div>
		</div>
	</section>

	<!-- Projetos Section -->
	<section id="projetos" class="py-24 border-t border-zinc-200/80 dark:border-white/10">
		<div class="max-w-6xl mx-auto px-4 sm:px-6">
			<div class="flex flex-col md:flex-row md:items-end justify-between mb-14 gap-4">
				<div>
					<span class="font-mono text-xs uppercase tracking-wider text-[#FF2D20] font-semibold">Cases em Destaque</span>
					<h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 dark:text-white mt-2">Projetos Desenvolvidos</h2>
				</div>
				<p class="text-zinc-600 dark:text-zinc-400 max-w-md text-sm sm:text-base">
					Soluções em produção focadas em experiência do usuário, automação operacional e estabilidade.
				</p>
			</div>

			<div class="grid grid-cols-1 lg:grid-cols-4 gap-6">
				{#each projetos as projeto}
					{@const Icone = projeto.icone}
					<article class="group relative rounded-2xl border border-zinc-200 dark:border-white/10 bg-white/70 dark:bg-zinc-900/40 hover:bg-white dark:hover:bg-zinc-900/80 hover:border-[#FF2D20]/50 p-7 shadow-sm hover:shadow-xl hover:shadow-[#FF2D20]/5 backdrop-blur-sm transition-all flex flex-col justify-between">
						<div>
							<div class="flex items-center justify-between mb-6">
								<div class="w-12 h-12 rounded-xl border flex items-center justify-center {projeto.corIcone}">
									<Icone class="w-6 h-6" />
								</div>
								<span class="font-mono text-xs px-2.5 py-1 rounded-md bg-zinc-100 dark:bg-white/5 text-zinc-600 dark:text-zinc-400 border border-zinc-200 dark:border-white/10">
									{projeto.categoria}
								</span>
							</div>

							<h3 class="text-xl font-bold text-zinc-900 dark:text-white group-hover:text-[#FF2D20] transition-colors mb-3">
								{projeto.titulo}
							</h3>
							<p class="text-zinc-600 dark:text-zinc-400 text-sm leading-relaxed mb-6">
								{projeto.descricao}
							</p>
						</div>

						<div>
							<div class="flex flex-wrap gap-2 mb-6">
								{#each projeto.tags as tag}
									<span class="font-mono text-xs px-2.5 py-1 rounded bg-zinc-100 dark:bg-zinc-950 text-zinc-700 dark:text-zinc-300 border border-zinc-200 dark:border-white/5">
										{tag}
									</span>
								{/each}
							</div>
							<button onclick={() => (projetoSelecionado = projeto)} class="inline-flex items-center gap-1.5 text-sm font-semibold text-[#FF2D20] hover:text-red-600 cursor-pointer">
								<span>Detalhes da arquitetura</span>
								<ArrowRight class="w-4 h-4" />
							</button>
						</div>
					</article>
				{/each}
			</div>
		</div>
	</section>

	<!-- Stack Section -->
	<section id="stack" class="py-24 border-t border-zinc-200/80 dark:border-white/10 bg-gradient-to-b from-transparent via-rose-500/[0.03] to-transparent">
		<div class="max-w-6xl mx-auto px-4 sm:px-6">
			<div class="mb-14">
				<span class="font-mono text-xs uppercase tracking-wider text-[#FF2D20] font-semibold">Engenharia de Software</span>
				<h2 class="text-3xl sm:text-4xl font-bold text-zinc-900 dark:text-white mt-2">Stack Principal & Padrões</h2>
			</div>

			<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
				{#each stackItems as item}
					{@const Icone = item.icone}
					<div class="p-6 rounded-2xl border border-zinc-200 dark:border-white/10 bg-white/70 dark:bg-zinc-900/30 backdrop-blur-sm">
						<Icone class="w-7 h-7 {item.cor} mb-4" />
						<h3 class="font-bold text-zinc-900 dark:text-white mb-2">{item.titulo}</h3>
						<p class="text-sm text-zinc-600 dark:text-zinc-400">{item.descricao}</p>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- Contato Section -->
	<section id="contato" class="py-24 border-t border-zinc-200/80 dark:border-white/10">
		<div class="max-w-3xl mx-auto px-4 sm:px-6">
			<div class="rounded-3xl border border-zinc-200 dark:border-white/10 bg-gradient-to-br from-white via-white to-rose-50/80 dark:from-zinc-900/80 dark:via-zinc-900/60 dark:to-rose-950/20 p-8 sm:p-12 shadow-xl backdrop-blur-md">
				<div class="text-center mb-8">
					<span class="font-mono text-xs uppercase tracking-wider text-[#FF2D20] font-semibold">Vamos conversar</span>
					<h2 class="text-3xl font-bold text-zinc-900 dark:text-white mt-2">Tire seu projeto do papel</h2>
					<p class="text-zinc-600 dark:text-zinc-400 text-sm sm:text-base mt-2">
						Precisa de um sistema sob medida, portal do cliente ou automação de atendimento? Envie uma mensagem direta.
					</p>
				</div>

				<form onsubmit={handleWhatsApp} class="space-y-4">
					<div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
						<div>
							<label for="nome" class="block text-xs font-mono text-zinc-600 dark:text-zinc-400 mb-1.5">Seu Nome</label>
							<input type="text" id="nome" bind:value={nome} required placeholder="Ex: João Silva" class="w-full px-4 py-3 rounded-xl bg-white dark:bg-zinc-950 border border-zinc-300 dark:border-white/10 text-zinc-900 dark:text-white text-sm focus:outline-none focus:border-[#FF2D20]" />
						</div>
						<div>
							<label for="tipo" class="block text-xs font-mono text-zinc-600 dark:text-zinc-400 mb-1.5">Tipo de Projeto</label>
							<select id="tipo" bind:value={tipo} class="w-full px-4 py-3 rounded-xl bg-white dark:bg-zinc-950 border border-zinc-300 dark:border-white/10 text-zinc-900 dark:text-white text-sm focus:outline-none focus:border-[#FF2D20]">
								<option value="Sistema Web Full Stack">Sistema Web Full Stack</option>
								<option value="Central do Assinante / Portal">Central do Assinante / Portal</option>
								<option value="Autoatendimento / Integração API">Autoatendimento / Integração API</option>
								<option value="Site Institucional / Landing Page">Site Institucional / Landing Page</option>
							</select>
						</div>
					</div>

					<div>
						<label for="mensagem" class="block text-xs font-mono text-zinc-600 dark:text-zinc-400 mb-1.5">Detalhes da Ideia</label>
						<textarea id="mensagem" rows="4" bind:value={mensagem} required placeholder="Descreva brevemente o que você precisa desenvolver..." class="w-full px-4 py-3 rounded-xl bg-white dark:bg-zinc-950 border border-zinc-300 dark:border-white/10 text-zinc-900 dark:text-white text-sm focus:outline-none focus:border-[#FF2D20]"></textarea>
					</div>

					<div class="flex flex-col sm:flex-row gap-3 pt-2">
						<button type="submit" class="flex-1 inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-[#FF2D20] hover:bg-red-600 text-white font-semibold text-sm shadow-lg shadow-[#FF2D20]/20 transition-all cursor-pointer">
							<MessageSquare class="w-4 h-4" />
							<span>Enviar via WhatsApp</span>
						</button>
						<button type="button" onclick={sendEmail} class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl border border-zinc-300 dark:border-white/10 bg-white dark:bg-zinc-950 hover:border-[#FF2D20]/50 text-zinc-800 dark:text-zinc-200 font-medium text-sm transition-all cursor-pointer">
							<Mail class="w-4 h-4 text-[#FF2D20]" />
							<span>Enviar por E-mail</span>
						</button>
					</div>
				</form>
			</div>
		</div>
	</section>

	<!-- Footer -->
	<footer class="border-t border-zinc-200/80 dark:border-white/10 py-10">
		<div class="max-w-6xl mx-auto px-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-4">
			<div class="font-mono text-xs text-zinc-600 dark:text-zinc-400">
				<span class="text-[#FF2D20]">&lt;</span>DeWelloper<span class="text-[#FF2D20]">/&gt;</span> © 2026. Todos os direitos reservados.
			</div>
			<div class="flex items-center gap-5 text-zinc-600 dark:text-zinc-400">
				<a href="https://github.com/wellingtonweb" target="_blank" rel="noopener noreferrer" aria-label="GitHub" class="hover:text-[#FF2D20] transition-colors">
					<svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
						<path d="M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4" />
						<path d="M9 18c-4.51 2-5-2-7-2" />
					</svg>
				</a>
				<a href="https://linkedin.com/in/wellingtondiasferreira" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn" class="hover:text-[#FF2D20] transition-colors">
					<svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
						<path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z" />
						<rect width="4" height="12" x="2" y="9" />
						<circle cx="4" cy="4" r="2" />
					</svg>
				</a>
			</div>
		</div>
	</footer>


	<!-- Modal Interativo de Arquitetura do Projeto -->
	{#if projetoSelecionado}
		<div class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/70 backdrop-blur-sm">
			<div class="relative w-full max-w-lg rounded-2xl border border-zinc-200 dark:border-white/15 bg-white dark:bg-zinc-900 p-6 sm:p-8 shadow-2xl">
				<button onclick={() => (projetoSelecionado = null)} aria-label="Fechar" class="absolute top-5 right-5 p-1.5 rounded-lg text-zinc-500 hover:text-zinc-900 dark:hover:text-white cursor-pointer">
					<X class="w-5 h-5" />
				</button>
				<span class="font-mono text-xs text-[#FF2D20] uppercase font-semibold">{projetoSelecionado.categoria}</span>
				<h3 class="text-2xl font-bold text-zinc-900 dark:text-white mt-1 mb-4">{projetoSelecionado.titulo}</h3>
				<p class="text-sm text-zinc-600 dark:text-zinc-300 leading-relaxed mb-4">{projetoSelecionado.descricao}</p>
				<div class="p-4 rounded-xl bg-zinc-100 dark:bg-zinc-950 border border-zinc-200 dark:border-white/10 mb-6">
					<span class="block font-mono text-xs text-[#FF2D20] mb-1">Arquitetura & Solução Técnica:</span>
					<p class="text-xs sm:text-sm text-zinc-700 dark:text-zinc-400 leading-relaxed">{projetoSelecionado.arquitetura}</p>
				</div>
				<div class="flex justify-end gap-3">
					<button onclick={() => (projetoSelecionado = null)} class="px-4 py-2 rounded-lg border border-zinc-300 dark:border-white/10 text-sm font-medium cursor-pointer">Fechar</button>
					<a href="#contato" onclick={() => { tipo = projetoSelecionado.titulo; projetoSelecionado = null; }} class="px-4 py-2 rounded-lg bg-[#FF2D20] text-white text-sm font-semibold cursor-pointer">Solicitar Projeto Similar</a>
				</div>
			</div>
		</div>
	{/if}
</div>

<style>
	.bg-grid {
		background-size: 40px 40px;
		background-image:
			linear-gradient(to right, rgba(24, 24, 27, 0.04) 1px, transparent 1px),
			linear-gradient(to bottom, rgba(24, 24, 27, 0.04) 1px, transparent 1px);
	}

	:global(.dark) .bg-grid {
		background-image:
			linear-gradient(to right, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
			linear-gradient(to bottom, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
	}

    .shine-text {
	background: linear-gradient(
		110deg,
		#18181b 35%,
		#FF2D20 50%,
		#18181b 65%
	);
	background-size: 250% 100%;
	-webkit-background-clip: text;
	background-clip: text;
	color: transparent;
	animation: shine 3.5s linear infinite;
}

:global(.dark) .shine-text {
	background: linear-gradient(
		110deg,
		#ffffff 35%,
		#ff857d 48%,
		#ffffff 50%,
		#ff857d 52%,
		#ffffff 65%
	);
	background-size: 250% 100%;
	-webkit-background-clip: text;
	background-clip: text;
	color: transparent;
}

@keyframes shine {
	0% {
		background-position: 200% center;
	}
	100% {
		background-position: -200% center;
	}
}

</style>

