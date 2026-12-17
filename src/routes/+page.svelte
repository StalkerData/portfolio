<script lang="ts">
	// Svelte 5 Rune para feedback interactivo al copiar el email
	let copied = $state(false);

	function copyEmail() {
		navigator.clipboard.writeText('marlonduquetorrado@gmail.com');
		copied = true;
		setTimeout(() => {
			copied = false;
		}, 2500);
	}

	// Datos del Stack Tecnológico
	const techStack = [
		{
			category: 'Backend & Bases de Datos',
			icon: '⚙️',
			skills: ['Spring Boot', 'REST APIs', 'PostgreSQL', 'DuckDB', 'Gradle']
		},
		{
			category: 'Ciencia de Datos & Analytics',
			icon: '📊',
			skills: ['Pandas', 'NumPy', 'DuckDB', 'Streamlit', 'Plotly', 'Matplotlib', 'Jupyter']
		},
		{
			category: 'DevOps, CI/CD & Entornos',
			icon: '🐧',
			skills: ['Docker', 'Docker Compose', 'GitLab', 'Git', 'GitHub', 'Linux (Debian, Arch, Rocky)']
		},
		{
			category: 'Lenguajes de Programación',
			icon: '💻',
			skills: ['Java', 'Python', 'SQL', 'TypeScript', 'JavaScript', 'C/C++']
		},
		{
			category: 'Frontend & UI',
			icon: '🎨',
			skills: ['Svelte 5', 'Tailwind CSS', 'HTML5', 'CSS3']
		}
	];
</script>

<svelte:head>
	<title>Marlon Duque | Backend & Data Science</title>
	<meta name="description" content="Portafolio profesional de Marlon Duque Torrado - Desarrollador Backend y Ciencia de Datos" />
</svelte:head>

<!-- Fondo general carbón-oliva -->
<main class="min-h-screen bg-[#0d1210] text-[#d1dbd5] font-sans selection:bg-[#4ade80]/20 selection:text-[#4ade80] pb-24">

	<!-- Luces de ambiente -->
	<div class="fixed inset-0 pointer-events-none overflow-hidden z-0">
		<div class="absolute -top-32 -left-32 w-[650px] h-[450px] bg-[#f59e0b]/10 blur-[160px] rounded-full"></div>
		<div class="absolute top-1/3 -right-32 w-[700px] h-[550px] bg-[#4ade80]/10 blur-[170px] rounded-full"></div>
	</div>

	<!-- CONTENEDOR AMPLIO -->
	<div class="relative z-10 max-w-6xl xl:max-w-7xl mx-auto px-6 sm:px-10 lg:px-12 pt-12 sm:pt-16">

		<!-- ================= HERO SECTION ================= -->
		<header class="border border-[#26332c] bg-[#161e1a] rounded-2xl p-6 sm:p-10 shadow-2xl relative">
			<!-- Barra táctica superior -->
			<div class="flex flex-wrap items-center justify-between pb-6 border-b border-[#26332c] gap-3">
				<div class="flex items-center gap-2.5">
					<span class="relative flex h-2.5 w-2.5">
						<span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-[#4ade80] opacity-75"></span>
						<span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-[#4ade80]"></span>
					</span>
					<span class="text-xs font-mono tracking-wider text-[#4ade80] uppercase font-bold">
						&gt; DISPONIBLE PARA OPORTUNIDADES // PRÁCTICAS
					</span>
				</div>
				<span class="text-xs font-mono text-[#a8b8af] font-semibold tracking-widest">
					UNIVERSIDAD DE PAMPLONA // 9° SEM
				</span>
			</div>

			<div class="flex flex-col md:flex-row items-center md:items-start gap-8 lg:gap-10 pt-8">
				<!-- Avatar con presencia -->
				<div class="relative shrink-0 group">
					<img
						src="/avatar.jpg"
						alt="Marlon Duque"
						class="w-44 h-44 sm:w-52 sm:h-52 md:w-56 md:h-56 rounded-2xl object-cover border-2 border-[#384a40] shadow-2xl group-hover:border-[#4ade80]/80 transition-all duration-300"
					/>
					<div class="absolute -bottom-2 -right-2 bg-[#0d1210] border border-[#26332c] text-[11px] font-mono px-2.5 py-0.5 rounded text-[#4ade80] font-bold shadow-md">
						READY.
					</div>
				</div>

				<!-- Datos de cabecera -->
				<div class="flex-1 text-center md:text-left">
					<h1 class="text-3xl sm:text-5xl font-bold tracking-tight text-[#f0f4f1] font-mono">
						Marlon Duque Torrado
					</h1>
					<p class="text-[#4ade80] font-semibold text-base sm:text-lg mt-2 font-mono">
						Desarrollo Backend <span class="text-[#56695e]">|</span> Ciencia de Datos
					</p>
					<p class="text-[#d1dbd5] text-sm sm:text-base mt-4 leading-relaxed max-w-3xl">
						Ingeniero de Sistemas en formación enfocado en la construcción de arquitecturas de software robustas, modulares y escalables con <strong class="text-[#f0f4f1]">Java (Spring Boot)</strong> y soluciones de análisis y optimización de datos con <strong class="text-[#f0f4f1]">Python</strong>.
					</p>

					<!-- Botones de Acción (CV, GitHub, LinkedIn, Copiar Email) -->
					<div class="flex flex-wrap items-center justify-center md:justify-start gap-3 mt-8">
						<!-- Botón CV -->
						<a
							href="/CV.pdf"
							target="_blank"
							rel="noopener noreferrer"
							class="px-4 py-2.5 bg-[#4ade80] hover:bg-[#3ec972] text-[#0d1210] font-bold text-xs font-mono tracking-wider rounded-lg shadow-lg shadow-[#4ade80]/20 transition-all flex items-center gap-2 cursor-pointer"
						>
							<svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" fill="none" viewBox="0 0 24 24" stroke="currentColor">
								<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
							</svg>
							DESCARGAR CV (PDF)
						</a>

						<!-- Botón GitHub -->
						<a
							href="https://github.com/StalkerData"
							target="_blank"
							rel="noopener noreferrer"
							class="px-4 py-2.5 bg-[#212b26] hover:bg-[#2b3831] text-[#f0f4f1] font-semibold text-xs font-mono tracking-wider rounded-lg border border-[#35453c] transition-all flex items-center gap-2 cursor-pointer"
						>
							<svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
								<path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/>
							</svg>
							GITHUB
						</a>

						<!-- Botón LinkedIn -->
						<a
							href="https://www.linkedin.com/in/marlon-duque-torrado"
							target="_blank"
							rel="noopener noreferrer"
							class="px-4 py-2.5 bg-[#212b26] hover:bg-[#2b3831] text-[#f0f4f1] font-semibold text-xs font-mono tracking-wider rounded-lg border border-[#35453c] transition-all flex items-center gap-2 cursor-pointer"
						>
							<svg class="w-4 h-4 fill-current text-[#38bdf8]" viewBox="0 0 24 24">
								<path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/>
							</svg>
							LINKEDIN
						</a>

						<!-- Botón Copiar Correo -->
						<button
							onclick={copyEmail}
							class="px-4 py-2.5 bg-[#1a221e] hover:bg-[#232e29] text-[#d1dbd5] hover:text-[#f0f4f1] font-semibold text-xs font-mono tracking-wider rounded-lg border border-[#2e3d35] transition-all flex items-center gap-2 cursor-pointer"
						>
							{#if copied}
								<span class="text-[#4ade80] font-bold flex items-center gap-1.5">
									✓ ¡COPIADO!
								</span>
							{:else}
								<span class="flex items-center gap-1.5">
									<svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-[#f59e0b]" fill="none" viewBox="0 0 24 24" stroke="currentColor">
										<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
									</svg>
									COPIAR CORREO
								</span>
							{/if}
						</button>
					</div>
				</div>
			</div>
		</header>

		<!-- ================= SECCIÓN: SOBRE MÍ ================= -->
		<section class="mt-16">
			<div class="flex items-center gap-3 mb-8">
				<h2 class="text-xl sm:text-2xl font-bold text-[#f0f4f1] font-mono tracking-tight">// 01. SOBRE MÍ</h2>
				<div class="h-px bg-[#26332c] flex-1"></div>
			</div>

			<div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
				<div class="lg:col-span-2 border border-[#26332c] bg-[#161e1a] rounded-2xl p-6 sm:p-8 space-y-4 text-sm sm:text-base leading-relaxed text-[#d1dbd5]">
					<p>
						Soy estudiante de <strong class="text-[#f0f4f1]">Ingeniería de Sistemas en la Universidad de Pamplona</strong> (Sede Villa del Rosario), cursando actualmente el 9.° semestre. Mi enfoque técnico se centra en el desarrollo de software estructurado y mantenible: entender a fondo la lógica de arquitectura y las dependencias antes de ensamblar componentes.
					</p>
					<p>
						En el área de <strong class="text-[#4ade80]">Backend</strong>, desarrollo soluciones transaccionales mediante principios SOLID, POO y arquitecturas modulares con Java y Spring Boot. En <strong class="text-[#4ade80]">Ciencia de Datos</strong>, utilizo Python, DuckDB y librerías estadísticas para estructurar pipelines de datos, optimizar consultas matriciales y resolver modelos algorítmicos.
					</p>
					<p>
						Trabajo nativamente en entornos <strong class="text-[#f0f4f1]">Linux (Debian, Rocky, Arch)</strong> y aplico contenedorización con <strong class="text-[#f0f4f1]">Docker</strong> y versionamiento con Git/GitLab para garantizar entornos de ejecución reproducibles y listos para producción.
					</p>
				</div>

				<div class="border border-[#26332c] bg-[#161e1a] rounded-2xl p-6 sm:p-8 flex flex-col justify-between">
					<div>
						<h3 class="text-xs font-mono text-[#f59e0b] tracking-wider uppercase font-bold mb-5 flex items-center gap-2">
							<span>//</span> INFORMACIÓN CLAVE
						</h3>
						<div class="space-y-4 text-xs font-mono">
							<div>
								<span class="text-[#a8b8af] font-bold block mb-1">UBICACIÓN</span>
								<span class="text-[#f0f4f1] font-semibold text-sm">Cúcuta, Norte de Santander, Col.</span>
							</div>
							<div>
								<span class="text-[#a8b8af] font-bold block mb-1">UNIVERSIDAD</span>
								<span class="text-[#f0f4f1] font-semibold text-sm">Universidad de Pamplona (2022 - Pres.)</span>
							</div>
							<div>
								<span class="text-[#a8b8af] font-bold block mb-1">ESTADO ACADÉMICO</span>
								<span class="text-[#f0f4f1] font-semibold text-sm">9.° Semestre // Prácticas</span>
							</div>
							<div>
								<span class="text-[#a8b8af] font-bold block mb-1">SISTEMAS OPERATIVOS</span>
								<span class="text-[#f0f4f1] font-semibold text-sm">Debian, Arch Linux, Rocky Linux</span>
							</div>
						</div>
					</div>

					<div class="pt-6 mt-6 border-t border-[#26332c]">
						<span class="text-[#f59e0b] text-xs font-mono block mb-2 font-bold uppercase tracking-wider">Habilidades Blandas</span>
						<p class="text-xs sm:text-sm text-[#e2e8e4] font-medium leading-relaxed">
							Autogestión, Pensamiento analítico, Trabajo en equipo, Adaptabilidad, Capacidad investigativa.
						</p>
					</div>
				</div>
			</div>
		</section>

		<!-- ================= SECCIÓN: STACK TECNOLÓGICO ================= -->
		<section class="mt-16">
			<div class="flex items-center gap-3 mb-8">
				<h2 class="text-xl sm:text-2xl font-bold text-[#f0f4f1] font-mono tracking-tight">// 02. STACK TECNOLÓGICO</h2>
				<div class="h-px bg-[#26332c] flex-1"></div>
			</div>

			<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
				{#each techStack as item}
					<div class="border border-[#26332c] bg-[#161e1a] hover:border-[#384a40] rounded-xl p-6 transition-all duration-300">
						<div class="flex items-center gap-3 mb-4">
							<span class="text-xl">{item.icon}</span>
							<h3 class="text-sm font-mono text-[#f0f4f1] font-bold uppercase tracking-wider">{item.category}</h3>
						</div>
						<div class="flex flex-wrap gap-2">
							{#each item.skills as skill}
								<span class="text-xs font-mono px-2.5 py-1 rounded bg-[#111714] text-[#e2e8e4] border border-[#384a40] font-medium hover:border-[#4ade80]/50 transition-colors">
									{skill}
								</span>
							{/each}
						</div>
					</div>
				{/each}
			</div>
		</section>

		<!-- ================= SECCIÓN: PROYECTOS DESTACADOS ================= -->
		<section class="mt-16">
			<div class="flex items-center gap-3 mb-8">
				<h2 class="text-xl sm:text-2xl font-bold text-[#f0f4f1] font-mono tracking-tight">// 03. PROYECTOS DESTACADOS</h2>
				<div class="h-px bg-[#26332c] flex-1"></div>
			</div>

			<div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
				<!-- Proyecto 1: SandiStay -->
				<div class="border border-[#26332c] bg-[#161e1a] hover:border-[#4ade80]/60 rounded-2xl p-6 sm:p-8 transition-all duration-300 flex flex-col justify-between">
					<div>
						<div class="flex items-start justify-between">
							<h3 class="text-xl font-bold text-[#f0f4f1] font-mono">SandiStay</h3>
							<span class="text-xs font-mono px-2.5 py-1 rounded bg-[#4ade80]/10 text-[#4ade80] border border-[#4ade80]/30 font-bold">
								FULLSTACK / BACKEND
							</span>
						</div>
						<p class="text-xs sm:text-sm font-mono text-[#cbd5ce] font-semibold mt-2">
							Sistema PMS Hotelero & Plataforma de Reservas
						</p>
						<p class="text-[#d1dbd5] text-sm mt-4 leading-relaxed">
							Diseñado bajo una arquitectura de <strong class="text-[#f0f4f1]">Monolito Modular</strong> con Spring Boot y PostgreSQL. Implementa separación de dominios comerciales, motor de reglas financieras, control de acceso basado en roles (RBAC) y empaquetado multi-contenedor con Docker Compose.
						</p>
					</div>

					<div class="mt-8 pt-6 border-t border-[#26332c]">
						<div class="flex flex-wrap gap-2 mb-6">
							{#each ['Java', 'Spring Boot', 'PostgreSQL', 'Svelte 5', 'Docker Compose', 'Gradle'] as tech}
								<span class="text-xs font-mono px-2.5 py-1 rounded bg-[#111714] text-[#d6ded9] border border-[#384a40] font-medium">
									{tech}
								</span>
							{/each}
						</div>
						<a
							href="https://github.com/StalkerData/SandiStay"
							target="_blank"
							rel="noopener noreferrer"
							class="text-xs font-mono text-[#4ade80] hover:text-[#86efac] inline-flex items-center gap-2 font-bold tracking-wide"
						>
							VER REPOSITORIO EN GITHUB &rarr;
						</a>
					</div>
				</div>

				<!-- Proyecto 2: Investigación de Operaciones -->
				<div class="border border-[#26332c] bg-[#161e1a] hover:border-[#f59e0b]/60 rounded-2xl p-6 sm:p-8 transition-all duration-300 flex flex-col justify-between">
					<div>
						<div class="flex items-start justify-between">
							<h3 class="text-xl font-bold text-[#f0f4f1] font-mono">Inv. de Operaciones</h3>
							<span class="text-xs font-mono px-2.5 py-1 rounded bg-[#f59e0b]/10 text-[#f59e0b] border border-[#f59e0b]/30 font-bold">
								LIVE DEMO CLOUD
							</span>
						</div>
						<p class="text-xs sm:text-sm font-mono text-[#cbd5ce] font-semibold mt-2">
							Solucionador Algorítmico Interactivo de Optimización
						</p>
						<p class="text-[#d1dbd5] text-sm mt-4 leading-relaxed">
							Plataforma interactiva para resolver algoritmos matemáticos: <strong class="text-[#f0f4f1]">Método Simplex</strong> y Modelos de Transporte (Vogel, Costo Mínimo y Esquina Noroeste). Desarrollada con renderizado dinámico de matrices y visualización con Plotly.
						</p>
					</div>

					<div class="mt-8 pt-6 border-t border-[#26332c]">
						<div class="flex flex-wrap gap-2 mb-6">
							{#each ['Python', 'Streamlit', 'NumPy', 'Pandas', 'Plotly'] as tech}
								<span class="text-xs font-mono px-2.5 py-1 rounded bg-[#111714] text-[#d6ded9] border border-[#384a40] font-medium">
									{tech}
								</span>
							{/each}
						</div>
						<div class="flex items-center gap-4">
							<a
								href="https://investigacionoperaciones.streamlit.app/"
								target="_blank"
								rel="noopener noreferrer"
								class="text-xs font-mono text-[#f59e0b] hover:text-[#fbbf24] inline-flex items-center gap-2 font-bold tracking-wide"
							>
								PROBAR APLICACIÓN EN VIVO &rarr;
							</a>
							<span class="text-[#384a40]">|</span>
							<a
								href="https://github.com/StalkerData/Investigacion_Operaciones"
								target="_blank"
								rel="noopener noreferrer"
								class="text-xs font-mono text-[#a8b8af] hover:text-[#f0f4f1] font-medium"
							>
								Código Fuente
							</a>
						</div>
					</div>
				</div>

				<!-- Proyecto 3: Ciencia de Datos -->
				<div class="border border-[#26332c] bg-[#161e1a] hover:border-[#4ade80]/60 rounded-2xl p-6 sm:p-8 transition-all duration-300 flex flex-col justify-between">
					<div>
						<div class="flex items-start justify-between">
							<h3 class="text-xl font-bold text-[#f0f4f1] font-mono">Ciencia de Datos</h3>
							<span class="text-xs font-mono px-2.5 py-1 rounded bg-[#4ade80]/10 text-[#4ade80] border border-[#4ade80]/30 font-bold">
								DATA & ANALYTICS
							</span>
						</div>
						<p class="text-xs sm:text-sm font-mono text-[#cbd5ce] font-semibold mt-2">
							Pipelines de Análisis Exploratorio (EDA) y Procesamiento
						</p>
						<p class="text-[#d1dbd5] text-sm mt-4 leading-relaxed">
							Estructuración de flujos analíticos y pruebas estadísticas sobre conjuntos de datos. Empleo de <strong class="text-[#f0f4f1]">DuckDB</strong> para ejecución de consultas SQL analíticas de alto rendimiento en conjunto con Pandas y generación de dashboards en Jupyter.
						</p>
					</div>

					<div class="mt-8 pt-6 border-t border-[#26332c]">
						<div class="flex flex-wrap gap-2 mb-6">
							{#each ['Python', 'DuckDB', 'Pandas', 'NumPy', 'Jupyter', 'Plotly'] as tech}
								<span class="text-xs font-mono px-2.5 py-1 rounded bg-[#111714] text-[#d6ded9] border border-[#384a40] font-medium">
									{tech}
								</span>
							{/each}
						</div>
						<a
							href="https://github.com/StalkerData/Ciencia_de_Datos"
							target="_blank"
							rel="noopener noreferrer"
							class="text-xs font-mono text-[#4ade80] hover:text-[#86efac] inline-flex items-center gap-2 font-bold tracking-wide"
						>
							VER REPOSITORIO EN GITHUB &rarr;
						</a>
					</div>
				</div>

				<!-- Proyecto 4: ProyectoJava -->
				<div class="border border-[#26332c] bg-[#161e1a] hover:border-[#4ade80]/60 rounded-2xl p-6 sm:p-8 transition-all duration-300 flex flex-col justify-between">
					<div>
						<div class="flex items-start justify-between">
							<h3 class="text-xl font-bold text-[#f0f4f1] font-mono">ProyectoJava</h3>
							<span class="text-xs font-mono px-2.5 py-1 rounded bg-[#4ade80]/10 text-[#4ade80] border border-[#4ade80]/30 font-bold">
								BACKEND CORE & POO
							</span>
						</div>
						<p class="text-xs sm:text-sm font-mono text-[#cbd5ce] font-semibold mt-2">
							Colección de Soluciones y Arquitectura Java
						</p>
						<p class="text-[#d1dbd5] text-sm mt-4 leading-relaxed">
							Proyectos estructurados por niveles de complejidad técnica, enfocados en la aplicación rigurosa de <strong class="text-[#f0f4f1]">Programación Orientada a Objetos (POO)</strong>, principios SOLID, manejo de estructuras de datos y lógica base para desarrollo backend robusto.
						</p>
					</div>

					<div class="mt-8 pt-6 border-t border-[#26332c]">
						<div class="flex flex-wrap gap-2 mb-6">
							{#each ['Java', 'POO', 'SOLID', 'Estructuras de Datos', 'Gradle', 'Clean Code'] as tech}
								<span class="text-xs font-mono px-2.5 py-1 rounded bg-[#111714] text-[#d6ded9] border border-[#384a40] font-medium">
									{tech}
								</span>
							{/each}
						</div>
						<a
							href="https://github.com/StalkerData/ProyectoJava"
							target="_blank"
							rel="noopener noreferrer"
							class="text-xs font-mono text-[#4ade80] hover:text-[#86efac] inline-flex items-center gap-2 font-bold tracking-wide"
						>
							VER REPOSITORIO EN GITHUB &rarr;
						</a>
					</div>
				</div>
			</div>
		</section>

		<!-- ================= SECCIÓN: FORMACIÓN & CERTIFICACIONES ================= -->
		<section class="mt-16">
			<div class="flex items-center gap-3 mb-8">
				<h2 class="text-xl sm:text-2xl font-bold text-[#f0f4f1] font-mono tracking-tight">// 04. CERTIFICACIONES & FORMACIÓN</h2>
				<div class="h-px bg-[#26332c] flex-1"></div>
			</div>

			<div class="grid grid-cols-1 md:grid-cols-2 gap-8">
				<div class="border border-[#26332c] bg-[#161e1a] rounded-2xl p-6 sm:p-8">
					<div class="flex items-center justify-between mb-4">
						<h3 class="text-sm font-mono text-[#f59e0b] font-bold uppercase tracking-wider">Google Cloud Skills Boost</h3>
						<span class="text-xs font-mono text-[#a8b8af] font-bold">INSIGNIAS</span>
					</div>
					<ul class="text-xs sm:text-sm text-[#d6ded9] space-y-2.5 list-disc list-inside">
						<li>Google Cloud Fundamentals: Core Infrastructure</li>
						<li>Cloud Computing Foundations: Infrastructure in Google Cloud</li>
						<li>Cloud Computing Foundations: Cloud Computing Fundamentals</li>
						<li>Developing a Google SRE Culture</li>
					</ul>
				</div>

				<div class="border border-[#26332c] bg-[#161e1a] rounded-2xl p-6 sm:p-8">
					<div class="flex items-center justify-between mb-4">
						<h3 class="text-sm font-mono text-[#4ade80] font-bold uppercase tracking-wider">Kaggle Certifications</h3>
						<span class="text-xs font-mono text-[#a8b8af] font-bold">DATA SCIENCE</span>
					</div>
					<ul class="text-xs sm:text-sm text-[#d6ded9] space-y-2.5 list-disc list-inside">
						<li>Python (Programación y Algoritmia)</li>
						<li>Pandas (Manipulación y Preparación de Datos)</li>
						<li>Intro to SQL (Consultas estructuradas para análisis)</li>
						<li>Intro to Machine Learning (Modelos predictivos básicos)</li>
					</ul>
				</div>
			</div>
		</section>

		<!-- ================= FOOTER ================= -->
		<footer class="mt-24 pt-8 border-t border-[#26332c] flex flex-col sm:flex-row items-center justify-between gap-4 text-xs font-mono text-[#a8b8af]">
			<p>© Marlon Duque Torrado — Estudiante de Ingeniería de Sistemas</p>

			<div class="flex items-center gap-4">
				<button
					onclick={copyEmail}
					class="text-[#d1dbd5] hover:text-[#4ade80] transition-colors cursor-pointer font-semibold"
				>
					{#if copied}
						<span class="text-[#4ade80] font-bold">✓ ¡Copiado al portapapeles!</span>
					{:else}
						<span>Copiar correo</span>
					{/if}
				</button>
				<span>•</span>
				<a href="https://github.com/StalkerData" target="_blank" rel="noopener noreferrer" class="hover:text-[#f0f4f1] transition-colors">
					GitHub
				</a>
				<span>•</span>
				<a href="https://www.linkedin.com/in/marlon-duque-torrado" target="_blank" rel="noopener noreferrer" class="hover:text-[#f0f4f1] transition-colors">
					LinkedIn
				</a>
			</div>
		</footer>

	</div>
</main>
