<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bahia Diesel Auto Peças • Juiz de Fora - MG</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        navy: {
                            950: '#070a13',
                            900: '#0b1021',
                            850: '#101835',
                            800: '#162044',
                            700: '#1f2c59',
                        }
                    }
                }
            }
        }
    </script>
</head>
<body class="bg-navy-850 text-white font-sans antialiased selection:bg-red-500 selection:text-white">

    <!-- CONFIGURAÇÃO: Altere o número de WhatsApp abaixo (apenas números, com DDI e DDD) -->
    <script>
        const WHATSAPP_NUMBER = "5532999999999";

        function getWhatsAppUrl(message) {
            return `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;
        }
    </script>

    <!-- HEADER FIXO -->
    <header class="sticky top-0 z-50 bg-navy-950/95 backdrop-blur-md border-b border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-4">
            <!-- Logo -->
            <a href="#" class="flex items-center gap-3 group">
                <div class="w-11 h-11 rounded-xl bg-red-600 flex items-center justify-center shadow-lg shadow-red-600/30 group-hover:scale-105 transition-transform">
                    <i class="fa-solid fa-truck-pickup text-white text-xl"></i>
                </div>
                <div class="leading-tight">
                    <div class="text-xl font-extrabold tracking-tight">
                        <span class="text-white">Bahia</span> <span class="text-red-500">Diesel</span>
                    </div>
                    <div class="text-xs text-slate-400 font-medium">Auto Peças • Juiz de Fora - MG</div>
                </div>
            </a>

            <!-- Botão Header WhatsApp -->
            <a id="header-wa-btn" href="#" target="_blank" rel="noopener noreferrer"
               class="inline-flex items-center gap-2 bg-emerald-500 hover:bg-emerald-600 text-white font-semibold text-sm sm:text-base px-4 sm:px-5 py-2.5 rounded-xl shadow-lg shadow-emerald-600/20 transition-all hover:-translate-y-0.5">
                <i class="fa-brands fa-whatsapp text-lg"></i>
                <span>Falar com Especialista</span>
            </a>
        </div>
    </header>

    <!-- HERO SECTION -->
    <section class="relative overflow-hidden bg-gradient-to-b from-navy-900 via-navy-950 to-navy-900 pt-10 pb-12 border-b border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-12 items-center">
                <!-- Coluna Esquerda: Texto e CTAs -->
                <div class="lg:col-span-6 space-y-6">
                    <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight">
                        Motores, Câmbios e Peças para <span class="text-red-500">Caminhonetes e SUVs Diesel</span>
                    </h1>
                    <p class="text-slate-300 text-base sm:text-lg leading-relaxed max-w-xl">
                        Sucatas com baixa no Detran, peças originais com nota fiscal e atendimento direto com quem entende de diesel.
                    </p>

                    <div class="flex flex-wrap items-center gap-3 pt-2">
                        <a href="#sucatas"
                           class="inline-flex items-center justify-center gap-2 bg-red-600 hover:bg-red-700 text-white font-semibold px-6 py-3.5 rounded-xl shadow-lg shadow-red-600/25 transition-all hover:-translate-y-0.5">
                            <i class="fa-solid fa-car-burst"></i>
                            <span>Ver Sucatas Disponíveis</span>
                        </a>
                        <a href="#catalogo"
                           class="inline-flex items-center justify-center gap-2 bg-navy-800 hover:bg-navy-700 text-white border border-white/10 font-semibold px-6 py-3.5 rounded-xl transition-all hover:-translate-y-0.5">
                            <i class="fa-solid fa-list"></i>
                            <span>Catálogo de Peças</span>
                        </a>
                        <a id="hero-wa-btn" href="#" target="_blank" rel="noopener noreferrer"
                           class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-emerald-500 hover:bg-emerald-600 text-white font-semibold px-6 py-3.5 rounded-xl shadow-lg shadow-emerald-600/25 transition-all hover:-translate-y-0.5">
                            <i class="fa-brands fa-whatsapp text-lg"></i>
                            <span>Orçamento Rápido no WhatsApp</span>
                        </a>
                    </div>
                </div>

                <!-- Coluna Direita: Foto da Loja -->
                <div class="lg:col-span-6">
                    <div class="rounded-2xl overflow-hidden border border-white/10 shadow-2xl bg-navy-900">
                        <img src="assets/photos/fachada.jfif"
                             alt="Fachada Bahia Diesel Auto Peças"
                             class="w-full h-56 sm:h-72 object-cover">
                    </div>
                    <div class="mt-3 flex items-center gap-2 text-xs sm:text-sm text-slate-300">
                        <i class="fa-solid fa-store text-red-500"></i>
                        <a href="https://www.google.com/maps/search/?api=1&query=Av.+Maria+de+Almeida+Silva,+340+-+Teixeiras,+Juiz+de+Fora+-+MG"
                           target="_blank" rel="noopener noreferrer"
                           class="hover:text-white underline decoration-white/30 hover:decoration-red-500 underline-offset-4 transition-colors">
                            Nossa loja: Av. Maria de Almeida Silva, 340 - Teixeiras, Juiz de Fora - MG
                            <i class="fa-solid fa-arrow-up-right-from-square text-[10px] ml-1 text-slate-400"></i>
                        </a>
                    </div>
                </div>
            </div>

            <!-- BARRA DE BENEFÍCIOS -->
            <div class="mt-12 pt-8 border-t border-white/10 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="flex items-center gap-3.5">
                    <div class="w-11 h-11 rounded-xl bg-navy-800 border border-white/10 flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-shield-halved text-red-500 text-lg"></i>
                    </div>
                    <div>
                        <h3 class="font-bold text-sm text-white">Garantia Real</h3>
                        <p class="text-xs text-slate-400">Nota fiscal e procedência</p>
                    </div>
                </div>

                <div class="flex items-center gap-3.5">
                    <div class="w-11 h-11 rounded-xl bg-navy-800 border border-white/10 flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-truck-fast text-red-500 text-lg"></i>
                    </div>
                    <div>
                        <h3 class="font-bold text-sm text-white">Despacho Rápido</h3>
                        <p class="text-xs text-slate-400">Transportadora e Correios</p>
                    </div>
                </div>

                <div class="flex items-center gap-3.5">
                    <div class="w-11 h-11 rounded-xl bg-navy-800 border border-white/10 flex items-center justify-center shrink-0">
                        <i class="fa-solid fa-gears text-red-500 text-lg"></i>
                    </div>
                    <div>
                        <h3 class="font-bold text-sm text-white">Motores & Câmbios</h3>
                        <p class="text-xs text-slate-400">Com baixa no Detran</p>
                    </div>
                </div>

                <div class="flex items-center gap-3.5">
                    <div class="w-11 h-11 rounded-xl bg-navy-800 border border-white/10 flex items-center justify-center shrink-0">
                        <i class="fa-brands fa-whatsapp text-emerald-500 text-xl"></i>
                    </div>
                    <div>
                        <h3 class="font-bold text-sm text-white">Atendimento Direto</h3>
                        <p class="text-xs text-slate-400">Sem robôs, direto com técnico</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- SEÇÃO: SUCATAS DISPONÍVEIS NO PÁTIO -->
    <section id="sucatas" class="py-14 bg-navy-850">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="mb-8">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-red-500/15 border border-red-500/30 text-red-400 text-xs font-bold uppercase tracking-wider mb-3">
                    <i class="fa-solid fa-fire"></i>
                    <span>Baixa no Detran • Retirada de Peças</span>
                </div>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-white tracking-tight">
                    Sucatas Disponíveis no Pátio
                </h2>
                <p class="mt-2 text-slate-300 text-sm sm:text-base max-w-2xl">
                    Escolha o veículo e chame direto no WhatsApp para consultar as peças disponíveis (motor, câmbio, lataria, acabamento e mais).
                </p>
            </div>

            <!-- Grid de Sucatas (preenchido via JS) -->
            <div id="sucatas-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                <!-- Cards gerados dinamicamente -->
            </div>
        </div>
    </section>

    <!-- SEÇÃO: CONHEÇA NOSSO ESTOQUE -->
    <section class="py-14 bg-navy-850 border-t border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4 mb-8">
                <div>
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-500/15 border border-blue-500/30 text-blue-300 text-xs font-bold uppercase tracking-wider mb-3">
                        <i class="fa-solid fa-warehouse"></i>
                        <span>Estoque Físico</span>
                    </div>
                    <h2 class="text-2xl sm:text-3xl font-extrabold text-white tracking-tight">
                        Conheça Nosso Estoque
                    </h2>
                    <p class="mt-2 text-slate-300 text-sm sm:text-base">
                        Milhares de peças usadas revisadas, separadas e prontas para envio. Clique na foto e consulte a sua peça no WhatsApp.
                    </p>
                </div>
                <a id="estoque-wa-btn" href="#" target="_blank" rel="noopener noreferrer"
                   class="shrink-0 inline-flex items-center justify-center gap-2 bg-emerald-500 hover:bg-emerald-600 text-white font-semibold px-5 py-2.5 rounded-xl shadow-lg shadow-emerald-600/20 transition-all hover:-translate-y-0.5">
                    <i class="fa-brands fa-whatsapp text-lg"></i>
                    <span>Consultar Estoque</span>
                </a>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
                <!-- Card Estoque 1 -->
                <a href="#" data-wa-msg="Olá! Vim pelo site da Bahia Diesel e gostaria de consultar peças do Galpão de Peças."
                   target="_blank" rel="noopener noreferrer"
                   class="wa-link group relative rounded-2xl overflow-hidden border border-white/10 bg-navy-900 aspect-[4/3] block">
                    <img src="assets/photos/estoque bahia.jfif"
                         alt="Estoque Bahia Diesel"
                         class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                    <div class="absolute inset-0 bg-gradient-to-t from-navy-950/95 via-navy-950/20 to-transparent flex flex-col justify-end p-5">
                        <h3 class="text-lg font-bold text-white">Estoque Bahia Diesel</h3>
                        <span class="mt-1 inline-flex items-center gap-1.5 text-emerald-400 text-sm font-medium">
                            <i class="fa-brands fa-whatsapp"></i> Consultar no WhatsApp
                        </span>
                    </div>
                </a>

                <!-- Card Estoque 2 -->
                <a href="#" data-wa-msg="Olá! Vim pelo site da Bahia Diesel e quero saber o prazo de envio de peças embaladas."
                   target="_blank" rel="noopener noreferrer"
                   class="wa-link group relative rounded-2xl overflow-hidden border border-white/10 bg-navy-900 aspect-[4/3] block">
                    <img src="assets/photos/ESTOQUE 2.jfif"
                         alt="Estoque de peças 2"
                         class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                    <div class="absolute inset-0 bg-gradient-to-t from-navy-950/95 via-navy-950/20 to-transparent flex flex-col justify-end p-5">
                        <h3 class="text-lg font-bold text-white">Peças Separadas no Estoque</h3>
                        <span class="mt-1 inline-flex items-center gap-1.5 text-emerald-400 text-sm font-medium">
                            <i class="fa-brands fa-whatsapp"></i> Consultar no WhatsApp
                        </span>
                    </div>
                </a>

                <!-- Card Estoque 3 -->
                <a href="#" data-wa-msg="Olá! Vim pelo site da Bahia Diesel e gostaria de consultar Virabrequins e Peças de Motor."
                   target="_blank" rel="noopener noreferrer"
                   class="wa-link group relative rounded-2xl overflow-hidden border border-white/10 bg-navy-900 aspect-[4/3] block">
                    <img src="assets/photos/ESTOQUE 3.jfif"
                         alt="Estoque de peças 3"
                         class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                    <div class="absolute inset-0 bg-gradient-to-t from-navy-950/95 via-navy-950/20 to-transparent flex flex-col justify-end p-5">
                        <h3 class="text-lg font-bold text-white">Produtos Disponíveis</h3>
                        <span class="mt-1 inline-flex items-center gap-1.5 text-emerald-400 text-sm font-medium">
                            <i class="fa-brands fa-whatsapp"></i> Consultar no WhatsApp
                        </span>
                    </div>
                </a>
            </div>
        </div>
    </section>

    <!-- SEÇÃO: CATÁLOGO EM DESTAQUE -->
    <section id="catalogo" class="py-14 bg-navy-850 border-t border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-6">
                <div>
                    <h2 class="text-2xl sm:text-3xl font-extrabold text-white tracking-tight">
                        Catálogo em Destaque
                    </h2>
                    <p class="mt-1 text-slate-300 text-sm sm:text-base">
                        Selecione o produto e clique em <span class="text-emerald-400 font-semibold">Pedir no WhatsApp</span> para receber preço e prazo de frete.
                    </p>
                </div>

                <!-- Campo de Busca -->
                <div class="relative w-full md:w-80">
                    <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                    <input id="search-input" type="text"
                           placeholder="Buscar Hilux, S10, motor, turbina..."
                           class="w-full bg-navy-900 border border-white/15 rounded-xl pl-10 pr-4 py-2.5 text-sm text-white placeholder-slate-400 focus:outline-none focus:border-red-500 transition-colors">
                </div>
            </div>

            <!-- Filtros de Categoria -->
            <div id="category-filters" class="flex flex-wrap items-center gap-2 mb-5">
                <button data-cat="Todos" class="cat-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all bg-red-600 text-white border border-red-500">Todos</button>
                <button data-cat="Motores" class="cat-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all bg-navy-900 text-slate-300 hover:text-white border border-white/10 hover:border-white/25">Motores</button>
                <button data-cat="Câmbios" class="cat-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all bg-navy-900 text-slate-300 hover:text-white border border-white/10 hover:border-white/25">Câmbios</button>
                <button data-cat="Turbinas e Injeção" class="cat-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all bg-navy-900 text-slate-300 hover:text-white border border-white/10 hover:border-white/25">Turbinas e Injeção</button>
                <button data-cat="Suspensão e Freios" class="cat-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all bg-navy-900 text-slate-300 hover:text-white border border-white/10 hover:border-white/25">Suspensão e Freios</button>
                <button data-cat="Elétrica e Arrefecimento" class="cat-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all bg-navy-900 text-slate-300 hover:text-white border border-white/10 hover:border-white/25">Elétrica e Arrefecimento</button>
                <button data-cat="Radiadores" class="cat-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all bg-navy-900 text-slate-300 hover:text-white border border-white/10 hover:border-white/25">Radiadores</button>
            </div>

            <div class="text-xs sm:text-sm text-slate-400 mb-5">
                Exibindo <span id="products-count" class="font-bold text-white">0</span> produtos
            </div>

            <!-- Grid de Produtos (preenchido via JS) -->
            <div id="catalog-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                <!-- Cards gerados dinamicamente -->
            </div>
        </div>
    </section>

    <!-- SEÇÃO: AVALIAÇÕES DE CLIENTES -->
    <section class="py-14 bg-navy-850 border-t border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-8">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-500/30 text-emerald-400 text-xs font-bold uppercase tracking-wider mb-3">
                    <i class="fa-solid fa-star"></i>
                    <span>Depoimentos</span>
                </div>
                <h2 class="text-2xl sm:text-3xl font-extrabold text-white tracking-tight">
                    O que nossos clientes dizem
                </h2>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
                <article class="bg-navy-900 border border-white/10 rounded-2xl p-6">
                    <div class="text-amber-400 text-sm mb-3" aria-label="5 estrelas">
                        <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
                    </div>
                    <p class="text-slate-300 text-sm leading-relaxed">“Peça conforme o anúncio, bem embalada e entregue dentro do prazo. Atendimento rápido pelo WhatsApp.”</p>
                    <p class="mt-4 font-bold text-white text-sm">Cliente da Bahia Diesel</p>
                </article>
                <article class="bg-navy-900 border border-white/10 rounded-2xl p-6">
                    <div class="text-amber-400 text-sm mb-3" aria-label="5 estrelas">
                        <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
                    </div>
                    <p class="text-slate-300 text-sm leading-relaxed">“Equipe atenciosa e competente. Consultaram a compatibilidade antes do envio e a peça chegou em perfeito estado.”</p>
                    <p class="mt-4 font-bold text-white text-sm">Cliente da Bahia Diesel</p>
                </article>
                <article class="bg-navy-900 border border-white/10 rounded-2xl p-6">
                    <div class="text-amber-400 text-sm mb-3" aria-label="5 estrelas">
                        <i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i><i class="fa-solid fa-star"></i>
                    </div>
                    <p class="text-slate-300 text-sm leading-relaxed">“Ótima variedade de peças diesel e condições claras de consulta. Recomendo pela procedência e comunicação.”</p>
                    <p class="mt-4 font-bold text-white text-sm">Cliente da Bahia Diesel</p>
                </article>
            </div>
        </div>
    </section>

    <!-- SEÇÃO: ENDEREÇO E MAPA DO GOOGLE MAPS -->
    <section id="localizacao" class="py-14 bg-navy-900 border-t border-white/5">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <!-- Informações de Endereço -->
                <div class="lg:col-span-5 space-y-5">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-red-500/15 border border-red-500/30 text-red-400 text-xs font-bold uppercase tracking-wider">
                        <i class="fa-solid fa-location-dot"></i>
                        <span>Nossa Localização</span>
                    </div>
                    <h2 class="text-2xl sm:text-3xl font-extrabold text-white tracking-tight">
                        Venha Visitar Nossa Loja
                    </h2>
                    <p class="text-slate-300 text-sm sm:text-base leading-relaxed">
                        Retire suas peças diretamente no nosso balcão ou solicite o envio rápido para todo o Brasil via transportadora e Correios.
                    </p>

                    <div class="bg-navy-850 border border-white/10 rounded-2xl p-5 space-y-3">
                        <div class="flex items-start gap-3">
                            <i class="fa-solid fa-map-pin text-red-500 mt-1 text-lg"></i>
                            <div>
                                <div class="font-bold text-white text-sm">Endereço</div>
                                <div class="text-slate-300 text-sm mt-0.5">
                                    Av. Maria de Almeida Silva, 340 - Teixeiras<br>
                                    Juiz de Fora - MG
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="flex flex-wrap gap-3 pt-1">
                        <a href="https://www.google.com/maps/search/?api=1&query=Av.+Maria+de+Almeida+Silva,+340+-+Teixeiras,+Juiz+de+Fora+-+MG"
                           target="_blank" rel="noopener noreferrer"
                           class="inline-flex items-center justify-center gap-2 bg-red-600 hover:bg-red-700 text-white font-semibold px-5 py-3 rounded-xl shadow-lg shadow-red-600/25 transition-all hover:-translate-y-0.5">
                            <i class="fa-solid fa-diamond-turn-right"></i>
                            <span>Abrir no Google Maps</span>
                        </a>
                        <a href="#" data-wa-msg="Olá! Vim pelo site da Bahia Diesel e gostaria de informações para ir até a loja."
                           target="_blank" rel="noopener noreferrer"
                           class="wa-link inline-flex items-center justify-center gap-2 bg-emerald-500 hover:bg-emerald-600 text-white font-semibold px-5 py-3 rounded-xl shadow-lg shadow-emerald-600/25 transition-all hover:-translate-y-0.5">
                            <i class="fa-brands fa-whatsapp text-lg"></i>
                            <span>Falar no WhatsApp</span>
                        </a>
                    </div>
                </div>

                <!-- Mapa Incorporado -->
                <div class="lg:col-span-7">
                    <div class="rounded-2xl overflow-hidden border border-white/10 shadow-2xl bg-navy-950 h-80 sm:h-96">
                        <iframe
                            title="Mapa Bahia Diesel Auto Peças"
                            src="https://maps.google.com/maps?q=Av.%20Maria%20de%20Almeida%20Silva,%20340%20-%20Teixeiras,%20Juiz%20de%20Fora%20-%20MG&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                            allowfullscreen>
                        </iframe>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="bg-navy-950 border-t border-white/10 py-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-6 text-center md:text-left">
            <div>
                <div class="text-lg font-extrabold">
                    <span class="text-white">Bahia</span> <span class="text-red-500">Diesel</span>
                    <span class="text-slate-400 font-normal text-sm ml-2">Auto Peças</span>
                </div>
                <p class="text-xs text-slate-400 mt-1">
                    <a href="https://www.google.com/maps/search/?api=1&query=Av.+Maria+de+Almeida+Silva,+340+-+Teixeiras,+Juiz+de+Fora+-+MG"
                       target="_blank" rel="noopener noreferrer"
                       class="hover:text-white transition-colors inline-flex items-center gap-1.5">
                        <i class="fa-solid fa-location-dot text-red-500"></i>
                        <span>Av. Maria de Almeida Silva, 340 - Teixeiras, Juiz de Fora - MG</span>
                        <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                    </a>
                </p>
            </div>
            <div class="text-xs text-slate-500">
                © 2026 Bahia Diesel Auto Peças. Todos os direitos reservados.
            </div>
        </div>
    </footer>

    <!-- BOTÃO FLUTUANTE WHATSAPP -->
    <a id="floating-wa-btn" href="#" target="_blank" rel="noopener noreferrer"
       aria-label="Falar no WhatsApp"
       class="fixed bottom-6 right-6 z-50 w-14 h-14 bg-emerald-500 hover:bg-emerald-600 text-white rounded-full flex items-center justify-center shadow-2xl shadow-emerald-600/40 transition-transform hover:scale-110">
        <i class="fa-brands fa-whatsapp text-3xl"></i>
    </a>

    <!-- DADOS E LÓGICA -->
    <script>
        const sucatas = [
            { code: 'SUC-AMK01', name: 'VW Amarok Diesel', parts: 'Motor, Câmbio e Lataria', img: 'assets/photos/amarok sucata.jfif' },
            { code: 'SUC-CMP01', name: 'Jeep Compass 2.0 Diesel', parts: 'Motor, Câmbio e Mecânica', img: 'assets/photos/compass sucata.jfif' },
            { code: 'SUC-RNG01', name: 'Ford Ranger Diesel', parts: 'Frente, Mecânica e Lataria', img: 'assets/photos/ranger sucata.jfif' },
            { code: 'SUC-PJD01', name: 'Mitsubishi Pajero Diesel', parts: 'Motor, Suspensão e Interior', img: 'assets/photos/sucata pajero.jfif' },
            { code: 'SUC-S1001', name: 'Chevrolet S10 2.8 Diesel', parts: 'Motor, Câmbio e Mecânica', img: 'assets/photos/sucata s10.jfif' },
            { code: 'SUC-SW401', name: 'Toyota SW4', parts: 'Lataria, Mecânica e Interior', img: 'assets/photos/sw4 sucata.jfif' },
            { code: 'SUC-SW402', name: 'Toyota SW4 Diesel', parts: 'Motor e Conjunto Mecânico', img: 'assets/photos/sw4 diesel.jfif' },
            { code: 'SUC-TRB01', name: 'Chevrolet Trailblazer 2.8 Diesel', parts: 'Frente, Interior e Mecânica', img: 'assets/photos/trailbazer sucata.jfif' },
            { code: 'SUC-L2001', name: 'Mitsubishi L200', parts: 'Caçamba, Mecânica e Lataria', img: 'assets/photos/l200.jfif' },
            { code: 'SUC-FRT01', name: 'Nissan Frontier Diesel', parts: 'Frente, Motor e Mecânica', img: 'assets/photos/frontier.jfif' },
            { code: 'SUC-RAM01', name: 'RAM 2500 6.7 Cummins', parts: 'Motor, Eixos e Mecânica Pesada', img: 'assets/photos/ram 2500.jfif' },
            { code: 'SUC-HLX01', name: 'Toyota Hilux Diesel', parts: 'Motor, Câmbio, Caçamba e Mecânica', img: 'assets/photos/sucata hilux.jfif' },
            { code: 'SUC-L2002', name: 'Mitsubishi L200 Triton Sport', parts: 'Cabine, Caçamba, Motor e Suspensão', img: 'assets/photos/sucata l200.jfif' },
            { code: 'SUC-S1002', name: 'Chevrolet S10 Diesel 4×4', parts: 'Motor Duramax, Câmbio e Diferencial', img: 'assets/photos/sucata s10-1.jfif' },
            { code: 'SUC-RNG02', name: 'Ford Ranger Diesel 3.2', parts: 'Motor, Caixa de Transferência e Lataria', img: 'assets/photos/sucata ranger.jfif' },
            { code: 'SUC-FTL01', name: 'Fiat Toro Diesel', parts: 'Motor, Câmbio, Caçamba e Mecânica', img: 'assets/photos/sucata toro.jfif' },
            { code: 'SUC-DML01', name: 'Dodge Dakota Diesel', parts: 'Motor, Câmbio e Mecânica', img: 'assets/photos/sucata dakota.jfif' },
            { code: 'SUC-TGR01', name: 'Toyota Hilux SRV Diesel', parts: 'Caçamba, Interior, Motor e Câmbio', img: 'assets/photos/toyota srv.jfif' },
            { code: 'SUC-NVP01', name: 'Nissan Pathfinder Diesel', parts: 'Motor, Caixa de Transferência e Interior', img: 'assets/photos/sucata pathfinder.jfif' },
            { code: 'SUC-FDN01', name: 'Ford F-250 Diesel', parts: 'Motor, Diferencial e Peças Pesadas', img: 'assets/photos/sucata f-250.jfif' },
        ];

        const products = [
            { sku: '1GD-FTV', category: 'Motores', title: 'Motor Completo Toyota Hilux / SW4 2.8 16V Turbo Diesel', compat: 'Hilux / SW4 (2016 a 2024)', badge: 'Novo / Parcial ou Completo', icon: 'fa-gear', headerBg: 'from-zinc-800 to-zinc-900', img: 'assets/photos/motor hilux.jfif' },
            { sku: 'XLD28-DUR', category: 'Motores', title: 'Motor Completo Chevrolet S10 / Trailblazer 2.8 Duramax', compat: 'S10 / Trailblazer (2012 a 2023)', badge: 'Com Nota e Baixa Detran', icon: 'fa-gear', headerBg: 'from-zinc-800 to-zinc-900', img: 'assets/photos/MOTOR S10.jfif' },
            { sku: 'SA2R-32', category: 'Motores', title: 'Motor Completo Ford Ranger 3.2 20V 5 Cilindros Diesel', compat: 'Ford Ranger 3.2 (2013 a 2022)', badge: 'Revisado c/ Garantia', icon: 'fa-gear', headerBg: 'from-zinc-800 to-zinc-900', img: 'assets/photos/MOTOR RANGER.jfif' },
            { sku: 'CSHA-20', category: 'Motores', title: 'Motor VW Amarok 2.0 Biturbo Diesel 180cv', compat: 'VW Amarok (2013 a 2024)', badge: 'Completo / Parcial', icon: 'fa-gear', headerBg: 'from-zinc-800 to-zinc-900', img: 'assets/photos/MOTOR AMAROK.jfif' },
            { sku: 'CAB-RENE', category: 'Motores', title: 'Cabeçote Jeep Renegade Diesel', compat: 'Jeep Renegade Diesel', badge: 'Original em Estoque', icon: 'fa-gear', headerBg: 'from-zinc-800 to-zinc-900', img: 'assets/photos/CABECOTE RENEGADE.jfif' },
            { sku: 'RAM67-CUM', category: 'Motores', title: 'Motor Completo RAM 2500 6.7 Cummins Diesel', compat: 'RAM 2500 6.7 (2011 em diante)', badge: 'Conjunto Mecânico', icon: 'fa-gear', headerBg: 'from-zinc-800 to-zinc-900', img: 'assets/photos/motor dodge ram.jfif' },
            { sku: 'PAJ-32D', category: 'Motores', title: 'Motor Completo Mitsubishi Pajero 3.2 Diesel', compat: 'Pajero Full / Dakar', badge: 'Motor em Estoque', icon: 'fa-gear', headerBg: 'from-zinc-800 to-zinc-900', img: 'assets/photos/motor pajero.jfif' },

            { sku: 'AC60F-4X4', category: 'Câmbios', title: 'Câmbio Automático 6 Marchas Toyota Hilux / SW4 2.8', compat: 'Hilux / SW4 (2016 a 2023)', badge: 'Com Nota e Garantia', icon: 'fa-gears', headerBg: 'from-slate-800 to-navy-900', img: 'assets/photos/CX DE CAMBIO HILUX SW4.jfif' },
            { sku: 'ZF-8HP45', category: 'Câmbios', title: 'Câmbio Automático 8 Marchas ZF VW Amarok V6 / 2.0', compat: 'Amarok 2.0 e 3.0 V6', badge: 'Testado em Bancada', icon: 'fa-gears', headerBg: 'from-slate-800 to-navy-900', img: 'assets/photos/CX AMAROK.jfif' },
            { sku: 'G6-28S10', category: 'Câmbios', title: 'Câmbio Manual 6 Marchas Chevrolet S10 2.8 Diesel', compat: 'S10 2.8 4×4 (2012 a 2022)', badge: 'Original Revisado', icon: 'fa-gears', headerBg: 'from-slate-800 to-navy-900', img: 'assets/photos/CX S10 DIESEL.jfif' },
            { sku: 'MR-4X4TRITON', category: 'Câmbios', title: 'Caixa de Transferência 4×4 Mitsubishi L200 Triton / Pajero', compat: 'L200 Triton / Pajero Full', badge: 'Original c/ Garantia', icon: 'fa-gears', headerBg: 'from-slate-800 to-navy-900', img: 'assets/photos/CX TRANFERENCIA L200.jfif' },
            { sku: 'RAM-CX2500', category: 'Câmbios', title: 'Caixa de Câmbio / Marcha RAM 2500 6.7 Cummins', compat: 'RAM 2500 linha pesada', badge: 'Peça Original', icon: 'fa-gears', headerBg: 'from-slate-800 to-navy-900', img: 'assets/photos/cx de marcha ram 2500.jfif' },

            { sku: 'CT16V-17201', category: 'Turbinas e Injeção', title: 'Turbina Completa Geometria Variável Hilux / SW4 3.0', compat: 'Hilux / SW4 3.0 (2005 a 2015)', badge: 'Nova na Caixa', icon: 'fa-fan', headerBg: 'from-rose-950/60 to-navy-900', img: 'assets/photos/TURBINA TOYOTA.jfif' },
            { sku: 'THX-28D', category: 'Turbinas e Injeção', title: 'Turbina Hilux 2.8 Diesel', compat: 'Toyota Hilux 2.8 Diesel', badge: 'Original em Estoque', icon: 'fa-fan', headerBg: 'from-rose-950/60 to-navy-900', img: 'assets/photos/TURBINA TOYOTA.jfif' },
            { sku: 'INJ-28DUR', category: 'Turbinas e Injeção', title: 'Jogo 4 Bicos Injetores Diesel S10 / Trailblazer 2.8', compat: 'S10 / Trailblazer 200cv', badge: 'Novos / Base de Troca', icon: 'fa-droplet', headerBg: 'from-rose-950/60 to-navy-900', img: 'assets/photos/JG DE BICO DIESEL S10.jfif' },
            { sku: 'CP4-0445010', category: 'Turbinas e Injeção', title: 'Bomba de Alta Pressão CP4 VW Amarok 2.0 / V6', compat: 'VW Amarok Diesel', badge: 'Original Bosch', icon: 'fa-gauge-high', headerBg: 'from-rose-950/60 to-navy-900', img: 'assets/photos/BOMBA DE ALTA PRESSAO CP4 AMAROK.jfif' },
            { sku: 'GTB2256VK', category: 'Turbinas e Injeção', title: 'Turbina Master Ford Ranger 3.2 20V TGV', compat: 'Ford Ranger 3.2 / Troller', badge: 'Nova c/ Garantia', icon: 'fa-fan', headerBg: 'from-rose-950/60 to-navy-900', img: 'assets/photos/TURBINA RANGER.jfif' },

            { sku: 'INT-L200T', category: 'Turbinas e Injeção', title: 'Intercooler Alumínio Mitsubishi L200 Triton 2.4 / 3.2', compat: 'L200 Triton / Pajero Dakar', badge: 'Novo Original', icon: 'fa-wind', headerBg: 'from-rose-950/60 to-navy-900', img: 'assets/photos/KIT INTERCOOLER.jfif' },
            { sku: 'AMT-HILUX4', category: 'Suspensão e Freios', title: 'Kit 4 Amortecedores Heavy Duty Hilux / SW4 4×4', compat: 'Hilux / SW4 (2005 a 2024)', badge: 'Novo na Caixa', icon: 'fa-car-burst', headerBg: 'from-sky-950/60 to-navy-900', img: 'assets/photos/KIT ARMOTECEDOR HILUX.jfif' },
            { sku: 'FR-RAM2500', category: 'Suspensão e Freios', title: 'Par de Discos de Freio Ventilados + Pastilhas RAM 2500', compat: 'Dodge RAM 2500 6.7 Cummins', badge: 'Linha Pesada Novo', icon: 'fa-compact-disc', headerBg: 'from-sky-950/60 to-navy-900', img: 'assets/photos/PAR DE DISCO RAM 2500.jfif' },
            { sku: 'BND-S10SUP', category: 'Suspensão e Freios', title: 'Bandeja Superior com Pivô Chevrolet S10 / Trailblazer', compat: 'S10 / Trailblazer (2012 a 2023)', badge: 'Par (LD + LE) Novo', icon: 'fa-wrench', headerBg: 'from-sky-950/60 to-navy-900', img: 'assets/photos/PIVO S10 TRAILBAZER.jfif' },
            { sku: 'DIF-FRT23', category: 'Suspensão e Freios', title: 'Diferencial Nissan Frontier 2.3', compat: 'Nissan Frontier 2.3 Diesel', badge: 'Peça Original', icon: 'fa-gears', headerBg: 'from-sky-950/60 to-navy-900', img: 'assets/photos/DIFERENCIAL FRONTIER 2.3.jfif' },

            { sku: 'ALT-RNG32', category: 'Elétrica e Arrefecimento', title: 'Alternador Ford Ranger 3.2 Diesel', compat: 'Ford Ranger 3.2 Diesel', badge: 'Original Revisado', icon: 'fa-bolt', headerBg: 'from-indigo-950/60 to-navy-900', img: 'assets/photos/ALTENADOR RANGER.jfif' },
            { sku: 'RAD-RNG32', category: 'Radiadores', title: 'Radiador de Água Alumínio Ford Ranger 3.2 Diesel', compat: 'Ford Ranger 3.2 (2013 a 2022)', badge: 'Novo c/ Garantia', icon: 'fa-temperature-half', headerBg: 'from-indigo-950/60 to-navy-900', img: 'assets/photos/radiado foto.jfif' },
        ];

        // Inicializa links fixos do WhatsApp
        document.getElementById('header-wa-btn').href = getWhatsAppUrl('Olá! Vim pelo site da Bahia Diesel e gostaria de falar com um especialista.');
        document.getElementById('hero-wa-btn').href = getWhatsAppUrl('Olá! Vim pelo site da Bahia Diesel e gostaria de um orçamento rápido de peças.');
        document.getElementById('estoque-wa-btn').href = getWhatsAppUrl('Olá! Vim pelo site da Bahia Diesel e gostaria de consultar o estoque físico de peças.');
        document.getElementById('floating-wa-btn').href = getWhatsAppUrl('Olá! Vim pelo site da Bahia Diesel e preciso de uma peça.');

        document.querySelectorAll('.wa-link').forEach(el => {
            el.href = getWhatsAppUrl(el.getAttribute('data-wa-msg'));
        });

        // Renderiza grid de Sucatas
        const sucatasGrid = document.getElementById('sucatas-grid');
        sucatasGrid.innerHTML = sucatas.map(item => {
            const waUrl = getWhatsAppUrl(`Olá! Vi a sucata ${item.name} (${item.code}) no site da Bahia Diesel e gostaria de consultar peças disponíveis.`);
            return `
                <div class="bg-navy-900 border border-white/10 rounded-2xl overflow-hidden flex flex-col hover:border-white/25 transition-all group">
                    <div class="relative aspect-[16/10] bg-navy-950 overflow-hidden">
                        ${item.img
                            ? `<img src="${item.img}" alt="${item.name}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">`
                            : `<div class="w-full h-full flex items-center justify-center bg-navy-950"><i class="fa-solid fa-car-side text-5xl text-slate-600"></i></div>`
                        }
                        <span class="absolute top-3 left-3 bg-red-600 text-white text-[10px] font-extrabold uppercase tracking-wider px-2.5 py-1 rounded-md shadow">
                            SUCATA
                        </span>
                        <span class="absolute top-3 right-3 bg-navy-950/85 backdrop-blur-sm text-slate-200 text-[10px] font-mono font-bold px-2.5 py-1 rounded-md border border-white/10">
                            ${item.code}
                        </span>
                    </div>
                    <div class="p-4 flex flex-col flex-1">
                        <h3 class="font-bold text-white text-sm sm:text-base leading-snug">${item.name}</h3>
                        <p class="mt-1.5 text-xs text-slate-400 flex items-center gap-1.5 mb-4">
                            <i class="fa-solid fa-wrench text-red-500"></i>
                            <span>${item.parts}</span>
                        </p>
                        <a href="${waUrl}" target="_blank" rel="noopener noreferrer"
                           class="mt-auto w-full inline-flex items-center justify-center gap-2 bg-emerald-500 hover:bg-emerald-600 text-white text-sm font-semibold py-2.5 px-4 rounded-xl transition-colors">
                            <i class="fa-brands fa-whatsapp text-base"></i>
                            <span>Consultar no WhatsApp</span>
                        </a>
                    </div>
                </div>
            `;
        }).join('');

        // Lógica do Catálogo (Filtro + Busca)
        let activeCategory = 'Todos';
        let searchQuery = '';

        const catalogGrid = document.getElementById('catalog-grid');
        const productsCount = document.getElementById('products-count');
        const searchInput = document.getElementById('search-input');

        function renderCatalog() {
            const filtered = products.filter(p => {
                const matchCat = activeCategory === 'Todos' || p.category === activeCategory;
                const q = searchQuery.toLowerCase().trim();
                const matchSearch = !q ||
                    p.title.toLowerCase().includes(q) ||
                    p.compat.toLowerCase().includes(q) ||
                    p.sku.toLowerCase().includes(q) ||
                    p.category.toLowerCase().includes(q);
                return matchCat && matchSearch;
            });

            productsCount.textContent = filtered.length;

            if (filtered.length === 0) {
                catalogGrid.innerHTML = `
                    <div class="col-span-full text-center py-12 bg-navy-900/50 rounded-2xl border border-white/10">
                        <i class="fa-solid fa-box-open text-3xl text-slate-500 mb-3"></i>
                        <p class="text-slate-300 font-medium">Nenhum produto encontrado para sua busca.</p>
                        <a href="${getWhatsAppUrl('Olá! Não encontrei a peça "' + searchQuery + '" no catálogo do site. Vocês têm em estoque?')}"
                           target="_blank" rel="noopener noreferrer"
                           class="mt-4 inline-flex items-center gap-2 bg-emerald-500 hover:bg-emerald-600 text-white text-sm font-semibold px-5 py-2.5 rounded-xl transition-colors">
                            <i class="fa-brands fa-whatsapp"></i> Consultar essa peça no WhatsApp
                        </a>
                    </div>
                `;
                return;
            }

            catalogGrid.innerHTML = filtered.map(p => {
                const waUrl = getWhatsAppUrl(`Olá! Gostaria de pedir/cotar a peça:\n*${p.title}*\nCódigo: ${p.sku}`);
                return `
                    <div class="bg-navy-900 border border-white/10 rounded-2xl overflow-hidden flex flex-col hover:border-red-500/60 transition-all group">
                        <div class="relative h-40 bg-gradient-to-br ${p.headerBg} flex items-center justify-center border-b border-white/5">
                            <span class="absolute top-3 left-3 bg-navy-800/90 text-slate-200 text-[10px] font-bold uppercase tracking-wider px-2.5 py-1 rounded-md border border-white/10">
                                ${p.category}
                            </span>
                            ${p.img
                                ? `<img src="${p.img}" alt="${p.title}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">`
                                : `<i class="fa-solid ${p.icon} text-5xl text-slate-200/90 group-hover:scale-110 transition-transform duration-300"></i>`
                            }
                        </div>
                        <div class="p-4 flex flex-col flex-1">
                            <span class="text-[11px] font-mono text-slate-500">${p.sku}</span>
                            <h3 class="mt-1 font-bold text-white text-sm sm:text-base leading-snug group-hover:text-red-400 transition-colors">
                                ${p.title}
                            </h3>
                            <div class="mt-2.5 space-y-1 text-xs">
                                <div class="flex items-center gap-1.5 text-slate-300">
                                    <i class="fa-solid fa-car-side text-red-500 w-3.5"></i>
                                    <span>${p.compat}</span>
                                </div>
                                <div class="flex items-center gap-1.5 text-emerald-400 font-medium">
                                    <i class="fa-solid fa-circle-check w-3.5"></i>
                                    <span>${p.badge}</span>
                                </div>
                            </div>
                            <div class="mt-4 pt-3 border-t border-white/5">
                                <div class="text-lg font-extrabold text-white mb-3">Sob Consulta</div>
                                <a href="${waUrl}" target="_blank" rel="noopener noreferrer"
                                   class="w-full inline-flex items-center justify-center gap-2 bg-emerald-500 hover:bg-emerald-600 text-white text-sm font-semibold py-2.5 px-4 rounded-xl transition-colors">
                                    <i class="fa-brands fa-whatsapp text-base"></i>
                                    <span>Pedir no WhatsApp</span>
                                </a>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        // Eventos dos botões de categoria
        document.querySelectorAll('.cat-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                activeCategory = btn.getAttribute('data-cat');
                document.querySelectorAll('.cat-btn').forEach(b => {
                    b.className = 'cat-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all bg-navy-900 text-slate-300 hover:text-white border border-white/10 hover:border-white/25';
                });
                btn.className = 'cat-btn px-4 py-2 rounded-full text-xs sm:text-sm font-semibold transition-all bg-red-600 text-white border border-red-500';
                renderCatalog();
            });
        });

        // Evento de busca
        searchInput.addEventListener('input', (e) => {
            searchQuery = e.target.value;
            renderCatalog();
        });

        // Renderização inicial
        renderCatalog();
    </script>
</body>
</html>
