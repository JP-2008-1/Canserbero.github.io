<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Canserbero |- Web Oficial Homenaje</title>
    <!-- Tailwind CSS para diseño moderno y ultra-rápido -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome para iconos espectaculares -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts para tipografía lírica y limpia -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;800&family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                        display: ['"Cinzel"', 'serif'],
                    },
                    colors: {
                        brand: {
                            red: '#ff1f44',
                            blue: '#00d2ff',
                            dark: '#080b11',
                            card: '#0f1420',
                            glow: 'rgba(255, 31, 68, 0.15)',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #080b11;
            background-image: 
                radial-gradient(circle at 10% 20%, rgba(255, 31, 68, 0.08) 0%, transparent 40%),
                radial-gradient(circle at 90% 80%, rgba(0, 210, 255, 0.08) 0%, transparent 40%);
        }

        .neon-border-red {
            box-shadow: 0 0 15px rgba(255, 31, 68, 0.35);
        }

        .neon-border-blue {
            box-shadow: 0 0 15px rgba(0, 210, 255, 0.35);
        }

        .gradient-text {
            background: linear-gradient(135deg, #ff1f44 0%, #00d2ff 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .gradient-bg {
            background: linear-gradient(135deg, #ff1f44 0%, #00d2ff 100%);
        }

        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #080b11;
        }
        ::-webkit-scrollbar-thumb {
            background: #1f2a3f;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #ff1f44;
        }
    </style>
</head>
<body class="text-gray-100 font-sans antialiased min-h-screen pb-12">

    <!-- BARRA DE NAVEGACIÓN -->
    <nav class="sticky top-0 z-40 bg-brand-dark/95 backdrop-blur-md border-b border-gray-800/80 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <div class="flex items-center gap-3">
                    <span class="text-3xl font-extrabold tracking-widest text-brand-red font-display">CAN<span class="text-brand-blue">SER</span>BERO</span>
                </div>
                <div class="hidden md:flex items-center space-x-6">
                    <a href="#biografia" class="hover:text-brand-red font-semibold transition-colors duration-200">Biografía</a>
                    <a href="#discografia" class="hover:text-brand-blue font-semibold transition-colors duration-200">Discografía</a>
                    <a href="#mejores" class="hover:text-brand-red font-semibold transition-colors duration-200">Mejores Canciones</a>
                    <a href="#legado" class="px-4 py-2 rounded-full gradient-bg text-brand-dark font-extrabold hover:opacity-90 transition-all duration-200 shadow-lg">El Legado</a>
                </div>
                <div class="md:hidden">
                    <button id="mobile-menu-btn" class="text-gray-400 hover:text-white focus:outline-none">
                        <i class="fa-solid fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>
        <div id="mobile-menu" class="hidden md:hidden bg-brand-dark border-t border-gray-800 px-4 pt-2 pb-4 space-y-3">
            <a href="#biografia" class="block text-gray-300 hover:text-brand-red font-semibold py-2">Biografía</a>
            <a href="#discografia" class="block text-gray-300 hover:text-brand-blue font-semibold py-2">Discografía</a>
            <a href="#mejores" class="block text-gray-300 hover:text-brand-red font-semibold py-2">Mejores Canciones</a>
            <a href="#legado" class="block text-center py-2.5 rounded-full gradient-bg text-brand-dark font-extrabold">El Legado</a>
        </div>
    </nav>

    <!-- HERO SECTION (BIENVENIDA CON MÁS ESPACIO) -->
    <header class="relative min-h-[95vh] flex items-center justify-center overflow-hidden py-28 md:py-36">
        <div class="absolute inset-0 bg-cover bg-center opacity-40 z-0 scale-105 filter blur-[2px]" style="background-image: url('https://images.unsplash.com/photo-1514525253161-7a46d19cd819?q=80&w=1974&auto=format&fit=crop');"></div>
        <div class="absolute inset-0 bg-gradient-to-t from-brand-dark via-brand-dark/70 to-transparent z-10"></div>
        
        <div class="absolute top-1/4 left-1/4 w-96 h-96 bg-brand-red/10 rounded-full blur-[120px] pointer-events-none"></div>
        <div class="absolute bottom-1/4 right-1/4 w-96 h-96 bg-brand-blue/10 rounded-full blur-[120px] pointer-events-none"></div>

        <div class="relative z-20 text-center px-4 max-w-4xl mx-auto">
            <span class="inline-block px-4 py-1.5 rounded-full bg-brand-red/20 text-brand-red border border-brand-red/40 text-xs uppercase tracking-widest font-extrabold mb-8 animate-pulse">Lírica Consciente • Eterno</span>
            <h1 class="text-5xl md:text-8xl font-black tracking-tight font-display mb-8 leading-tight">
                ALL<span class="text-brand-red">WEE</span> NEED<br class="hidden sm:inline">
                IS <span class="text-brand-blue"> LOVE</span>
            </h1>
            <p class="text-lg md:text-2xl text-gray-300 max-w-3xl mx-auto font-light leading-relaxed mb-12">
                "Recuerda que no solo del amor se puede vivir. Tyrone José González Orama, El mejor rapero  latinoamericano.
            </p>
            <div class="flex flex-col sm:flex-row gap-5 justify-center">
                <a href="#discografia" class="px-8 py-4 rounded-xl font-bold bg-brand-red hover:bg-red-600 shadow-lg shadow-brand-red/25 transform hover:-translate-y-0.5 transition-all text-center">
                    <i class="fa-solid fa-play mr-2"></i> Escuchar Discografía
                </a>
                <a href="#mejores" class="px-8 py-4 rounded-xl font-bold bg-gray-800 hover:bg-gray-700 border border-gray-700 transition-all text-center">
                    <i class="fa-solid fa-star mr-2"></i> Obras Maestras
                </a>
            </div>
        </div>
    </header>

    <!-- BIOGRAFÍA -->
    <section id="biografia" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 relative">
        <div class="grid md:grid-cols-12 gap-12 items-center">
            <div class="md:col-span-5 relative group">
                <div class="absolute -inset-1 rounded-2xl bg-gradient-to-r from-brand-red to-brand-blue opacity-50 blur-xl group-hover:opacity-75 transition duration-1000"></div>
                <div class="relative bg-brand-card rounded-2xl overflow-hidden border border-gray-800">
                    <img src="data:image/webp;base64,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" alt="Canserbero Retrato Artístico" class="w-full h-[450px] object-cover filter contrast-125 saturate-75">
                    <div class="absolute inset-0 bg-gradient-to-t from-brand-dark/90 via-transparent to-transparent"></div>
                    <div class="absolute bottom-6 left-6 right-6">
                        <p class="text-xs text-brand-blue font-extrabold tracking-widest uppercase mb-1">Tyrone José González Oramas</p>
                        <h4 class="text-2xl font-black font-display text-white">1988 — 2015</h4>
                    </div>
                </div>
            </div>
            
            <div class="md:col-span-7 space-y-6">
                <div class="flex items-center gap-3">
                    <span class="w-12 h-[2px] bg-brand-red"></span>
                    <span class="text-brand-red uppercase tracking-widest font-extrabold text-sm">El Poeta de Caracas</span>
                </div>
                <h2 class="text-4xl md:text-5xl font-extrabold font-display">Biografía de un <span class="text-brand-blue">Ícono</span></h2>
                <p class="text-gray-300 leading-relaxed text-lg">
                    Nacido el 11 de marzo de 1988 en Caracas,<span class="text-brand-red">Tyrone</span> Jose<br class="hidden sm:inline">
                Gonzales <span class="text-brand-blue"> Orama</span> , mundialmente conocido como *Canserbero*, se convirtió en la voz más introspectiva, cruda y poética del rap en español. Su apodo hace referencia al mítico perro guardián del infierno <span class="text-brand-blue"> (Cerbero)</span> , reinterpretado por él como "Can" <span class="text-brand-red">(perro/guardián)</span> y "Serbero" <span class="text-brand-blue">  (de ser, mente y conciencia).</span>
                </p>
                <p class="text-gray-300 leading-relaxed">
                    Marcado por tragedias tempranas en su vida personal, como la pérdida de su madre a los nueve años y el posterior asesinato de su hermano mayor, Canserbero canalizó el dolor crudo en letras que desafiaban el estándar de la música de su tiempo. Se opuso firmemente al rap comercialista o fútil, inclinándose hacia el existencialismo, la crítica política severa y reflexiones morales sobre la codicia y la traición.
                </p>
                <p class="text-gray-300 leading-relaxed">
                    Su álbum doble conceptual <span class="text-brand-blue">*Vida* (2010)</span>  y <span class="text-brand-red">*Muerte* (2012)</span> marcó un antes y un después insuperable en la cultura hip-hop de habla hispana. A pesar de su lamentable fallecimiento en extrañas circunstancias el 20 de enero de 2015 en Maracay, su legacy e influencia lírica siguen creciendo de manera exponencial año tras año.
                </p>
            </div>
        </div>
    </section>

    <!-- DISCOGRAFÍA INTERACTIVA COMPLETA -->
    <section id="discografia" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 border-t border-gray-900">
        <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-brand-blue uppercase tracking-widest font-extrabold text-sm block mb-2">Su Discografía Completa</span>
            <h2 class="text-4xl md:text-5xl font-extrabold font-display mb-4">Álbumes que <span class="text-brand-red">Cambiaron</span> la Historia</h2>
            <p class="text-gray-400">Explora todos los proyectos musicales oficiales de Canserbero. Haz clic en cualquier canción para ver su letra y escucharla.</p>
        </div>

        <div class="grid md:grid-cols-1 lg:grid-cols-2 gap-8">
            
            <!-- ÁLBUM: CAN ZOO - ÍNDIGOS -->
            <div class="bg-brand-card rounded-2xl border border-gray-800 overflow-hidden flex flex-col group hover:border-brand-blue/30 transition-all duration-300">
                <div class="grid sm:grid-cols-12 h-auto sm:h-44 bg-gradient-to-br from-indigo-950 to-brand-dark">
                    <div class="sm:col-span-4 relative h-44 sm:h-full overflow-hidden bg-gray-900">
                        <img src="https://tse2.mm.bing.net/th/id/OIP.fonE_phjfIj9V6xSDvT3cgHaHa?cb=thfc1falcon2&rs=1&pid=ImgDetMain&o=7&rm=3" alt="Can Zoo Indigos" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="sm:col-span-8 p-6 flex flex-col justify-between">
                        <div class="flex justify-between items-start">
                            <span class="px-3 py-1 bg-brand-blue/20 text-brand-blue rounded-full text-xs font-bold uppercase">Álbum Colaborativo</span>
                            <span class="text-2xl font-bold opacity-20">2008</span>
                        </div>
                        <div>
                            <h3 class="text-2xl font-black font-display text-white mb-1">Índigos</h3>
                            <p class="text-xs text-brand-blue/80">Can Zoo (Canserbero & Lil Supa)</p>
                        </div>
                    </div>
                </div>
                <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <ul class="space-y-2">
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Darealhipapitis" data-letra="Letra de Darealhipapitis..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Darealhipapitis+Letra"><strong class="text-brand-blue mr-1">01.</strong> Darealhipapitis</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Is Canzoo  " data-letra="Letra de Is Canzoo  ..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Is+Canzoo+Letra "><strong class="text-brand-blue mr-1">02.</strong> Is Canzoo  </li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Les Guste o No" data-letra="Letra de Les Guste o No..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Les+Guste+O+No"><strong class="text-brand-blue mr-1">03.</strong>  Les Guste o No</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Índigo" data-letra="Letra de Índigo..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Índigo"><strong class="text-brand-blue mr-1">04.</strong> Índigo</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Zoo" data-letra="Letra de Zoo..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Zoo"><strong class="text-brand-blue mr-1">05.</strong> Zoo</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Cuando Vayas Conmigo" data-letra="Letra de Cuando Vayas Conmigo..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Cuando+vayas+conmigo"><strong class="text-brand-blue mr-1">06.</strong>Cuando Vayas Conmigo</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="No Pueden Llamarse Muertos" data-letra="Letra de No Pueden Llamarse Muertos..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+No+puden+llamarse+muertos"><strong class="text-brand-blue mr-1">07.</strong>No Pueden Llamarse Muertos</li>
                       <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Mañana Será Otro Día" data-letra="Letra de Mañana Será Otro Día..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Mañana+sera+otro+dia"><strong class="text-brand-blue mr-1">08.</strong> Mañana Será Otro Día</li>
                       <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Despierta" data-letra="Letra de Despierta..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Despierta"><strong class="text-brand-blue mr-1">09.</strong> Despierta</li>
                       <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="On Datop" data-letra="Letra de On Datop..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+On+Datop"><strong class="text-brand-blue mr-1">10.</strong> On Datop</li>
                       <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Monte y Culebra" data-letra="Letra de Monte y Culebra..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Monte+y+culebra"><strong class="text-brand-blue mr-1">11.</strong> Monte y Culebra</li>                         
                       <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="A Dónde Se Fue la Conciencia" data-letra="Letra de A Dónde Se Fue la Conciencia..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+A+donde+se+fue+la+conciencia"><strong class="text-brand-blue mr-1">06.</strong>A Dónde Se Fue la Conciencia</li>
                       <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Epílogo" data-letra="Letra de Epílogo..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Epílogo"><strong class="text-brand-blue mr-1">06.</strong>Epílogo</li>                
                    </ul>
                </div>
            </div>

            <!-- ÁLBUM: GUÍA PARA LA ACCIÓN -->
            <div class="bg-brand-card rounded-2xl border border-gray-800 overflow-hidden flex flex-col group hover:border-brand-blue/30 transition-all duration-300">
                <div class="grid sm:grid-cols-12 h-auto sm:h-44 bg-gradient-to-br from-slate-900 to-brand-dark">
                    <div class="sm:col-span-4 relative h-44 sm:h-full overflow-hidden bg-gray-900">
                        <img src="https://tse3.mm.bing.net/th/id/OIP.0oXkcBQIm0RPHR8u-OeS8QHaHa?cb=thfc1falcon2&rs=1&pid=ImgDetMain&o=7&rm=3" alt="Guía Para la Acción" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="sm:col-span-8 p-6 flex flex-col justify-between">
                        <div class="flex justify-between items-start">
                            <span class="px-3 py-1 bg-black/40 text-gray-300 rounded-full text-xs font-bold uppercase">Mixtape</span>
                            <span class="text-2xl font-bold opacity-20">2009</span>
                        </div>
                        <div>
                            <h3 class="text-2xl font-black font-display text-white mb-1">Guía Para la Acción</h3>
                        </div>
                    </div>
                </div>
                <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <ul class="space-y-2">
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Prólogo" data-letra="[Instrumental / Introducción del Mixtape]" data-youtube="https://www.youtube.com/results?search_query=Canserbero+Prologo+Guia+para+la+accion"><strong class="text-brand-blue mr-1">01.</strong> Prólogo</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Ni de Oro ni de Gold" data-letra="Letra de Ni de Oro ni de Gold..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Ni+de+Oro+ni+de+Gold"><strong class="text-brand-blue mr-1">02.</strong> Ni de Oro ni de Gold</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Guía para la acción" data-letra="Letra de Guía para la acción..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Guia+para+la+accion"><strong class="text-brand-blue mr-1">03.</strong> Guía para la acción</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Rialaif" data-letra="Letra de Rialaif..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Rialaif"><strong class="text-brand-blue mr-1">04.</strong> Rialaif</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Visiones" data-letra="Letra de Visiones..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Visiones"><strong class="text-brand-blue mr-1">05.</strong> Visiones</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Perdon" data-letra="Letra de Perdon..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Perdon"><strong class="text-brand-blue mr-1">06.</strong> Perdon</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="El Mundo ABC" data-letra="Letra de El Mundo ABC..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+El+Mundo+ABC"><strong class="text-brand-blue mr-1">07.</strong> El Mundo ABC</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Epílogo" data-letra="Letra del Epílogo..." data-youtube="https://www.youtube.com/results?search_query=Canserbero++Guia+para+la+accion+Epílogo"><strong class="text-brand-blue mr-1">08.</strong> Epílogo</li>
                  <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="La voz" data-letra="Letra de La voz..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Guia+para+la+accion+La voz"><strong class="text-brand-blue mr-1">09.</strong> La voz</li>
                  <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="El mundo ya se acabo" data-letra="Letra de El mundo ya se acabo..." data-youtube="https://www.youtube.com/results?search_query=Canserbero++Guia+para+la+accion+El mundo ya se acabo"><strong class="text-brand-blue mr-1">10.</strong> El mundo ya se acabo</li>
                  <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Cancion de la pricion" data-letra="Letra de Cancion de la pricion..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Guia+para+la+accion+Cancion de la pricion"><strong class="text-brand-blue mr-1">11.</strong> Cancion de la pricion</li>
                  <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Corazones de piedra " data-letra="Letra de Corazones de piedra..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Guia+para+la+accion+Corazones de piedra"><strong class="text-brand-blue mr-1">12.</strong> Corazones de piedra</li>
                  <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="CANpesino" data-letra="Letra de CANpesino..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Guia+para+la+accion+CANpesino"><strong class="text-brand-blue mr-1">13.</strong> CANpesino</li>
                  <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="CANbiate" data-letra="Letra de CANbiate.." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Guia+para+la+accion+CANbiate"><strong class="text-brand-blue mr-1">14.</strong> CANbiate</li>
                  <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="CAN you hear it" data-letra="Letra de CAN you hear it..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Guia+para+la+accion+CAN you hear it"><strong class="text-brand-blue mr-1">15.</strong> CAN you hear it</li>
                  <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Asi mismo" data-letra="Letra Asi mismo..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Guia+para+la+accion+Asi mismo"><strong class="text-brand-blue mr-1">16.</strong> Asi mismo</li>
                  <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Advertencia" data-letra="Letra Advertencia..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Guia+para+la+accion+Advertencia"><strong class="text-brand-blue mr-1">17.</strong> Advertencia</li>
                  </ul>
                </div>
            </div>

            <!-- ÁLBUM: VIDA -->
            <div class="bg-brand-card rounded-2xl border border-brand-red/20 overflow-hidden flex flex-col group hover:border-brand-red/50 transition-all duration-300 hover:shadow-[0_0_30px_rgba(255,31,68,0.1)]">
                <div class="grid sm:grid-cols-12 h-auto sm:h-44 bg-gradient-to-br from-brand-red to-red-950">
                    <div class="sm:col-span-4 relative h-44 sm:h-full overflow-hidden bg-gray-900">
                        <img src="https://tse2.mm.bing.net/th/id/OIP.wMZ_q4wmSWPnJ0gIMNpLqgHaHa?cb=thfc1falcon2&rs=1&pid=ImgDetMain&o=7&rm=3" alt="Portada Álbum Vida" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="sm:col-span-8 p-6 flex flex-col justify-between">
                        <div class="flex justify-between items-start">
                            <span class="px-3 py-1 bg-black/40 text-brand-red rounded-full text-xs font-bold uppercase">Álbum de Estudio</span>
                            <span class="text-2xl font-bold opacity-20">2010</span>
                        </div>
                        <div>
                            <h3 class="text-2xl font-black font-display text-white mb-1">VIDA</h3>
                        </div>
                    </div>
                </div>
                <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <ul class="space-y-2">
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Prólogo (Vida)" data-letra="Letra de Prólogo..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Prologo+Vida"><strong class="text-brand-red mr-1">01.</strong> Prólogo</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Mucho Gusto" data-letra="Letra de Mucho Gusto..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Mucho+Gusto+Vida"><strong class="text-brand-red mr-1">02.</strong> Mucho Gusto</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Clima Tropical" data-letra="Letra de Clima Tropical..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Clima+Tropical"><strong class="text-brand-red mr-1">03.</strong> Clima Tropical</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Ley de Hielo" data-letra="Letra de Ley de Hielo..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Ley+de+Hielo"><strong class="text-brand-red mr-1">04.</strong> Ley de Hielo</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Vida" data-letra="Letra de Vida..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Vida><strong class="text-brand-red mr-1">05.</strong> Vida</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Pensando en Ti" data-letra="No hay una tarta que pueda encender,\ni una canción que te pueda escribir...\n\nPensando en ti, la obra maestra del rap romántico." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Pensando+en+Ti"><strong class="text-brand-red mr-1">06.</strong> Pensando en Ti</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="¿Aceptas?" data-letra="Letra de ¿Aceptas?..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Aceptas"><strong class="text-brand-red mr-1">07.</strong> ¿Aceptas?</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Martillos y ruedas" data-letra="Letra de Martillos y ruedas..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Martillos y ruedas"><strong class="text-brand-red mr-1">08.</strong> Martillos y ruedas</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Perdiendo la fe" data-letra="Letra de Perdiendo la fe..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Perdiendo la fe"><strong class="text-brand-red mr-1">09.</strong> Perdiendo la fe</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Hace falta soñar" data-letra="Hace falta soñar..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Hace falta soñar"><strong class="text-brand-red mr-1">10.</strong> Hace falta soñar</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Interludio" data-letra="Letra de Interludio..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Interludio+Vida"><strong class="text-brand-red mr-1">11.</strong> Interludio</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Americanos" data-letra="Letra de Americanos..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Americanos"><strong class="text-brand-red mr-1">12.</strong> Americanos</li>
                       <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="¿Y la felicidad qué?" data-letra="Letra ¿Y la felicidad qué?..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+¿Y la felicidad qué?"><strong class="text-brand-red mr-1">13.</strong> ¿Y la felicidad qué?</li> 
                       <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="No Justice" data-letra="Letra de No Justice..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+No Justice"><strong class="text-brand-red mr-1">14.</strong> No Justice</li> 
                       <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Únetenos" data-letra="Letra de Únetenos..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Únetenos"><strong class="text-brand-red mr-1">15.</strong> Únetenos</li> 
                     <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="¿Quién eres?" data-letra="Letra de ¿Quién eres?..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+¿Quién eres?"><strong class="text-brand-red mr-1">16.</strong> ¿Quién eres?</li>   
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Epílogo" data-letra="Letra de Epílogo..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Epilogo+Vida"><strong class="text-brand-red mr-1">17.</strong> Epílogo</li>
                    </ul>
                </div>
            </div>

            <!-- ÁLBUM: MUERTE -->
            <div class="bg-brand-card rounded-2xl border border-brand-blue/20 overflow-hidden flex flex-col group hover:border-brand-blue/50 transition-all duration-300 hover:shadow-[0_0_30px_rgba(0,210,255,0.1)]">
                <div class="grid sm:grid-cols-12 h-auto sm:h-44 bg-gradient-to-br from-brand-blue to-cyan-950">
                    <div class="sm:col-span-4 relative h-44 sm:h-full overflow-hidden bg-gray-900">
                        <img src="https://thf.bing.com/th/id/OIP.SeVE4546_N5Be_eMlGsSWwAAAA?w=173&h=180&c=7&r=0&o=7&cb=thfc1falcon2&pid=1.7&rm=3" alt="Portada Álbum Muerte" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="sm:col-span-8 p-6 flex flex-col justify-between">
                        <div class="flex justify-between items-start">
                            <span class="px-3 py-1 bg-black/40 text-brand-blue rounded-full text-xs font-bold uppercase">Álbum de Estudio</span>
                            <span class="text-2xl font-bold opacity-20">2012</span>
                        </div>
                        <div>
                            <h3 class="text-2xl font-black font-display text-white mb-1">MUERTE</h3>
                        </div>
                    </div>
                </div>
                <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <ul class="space-y-2">
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="C'est la Mort" data-letra="Letra de C'est la Mort..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+C%27est+la+Mort"><strong class="text-brand-blue mr-1">01.</strong> C'est la Mort</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Es Épico" data-letra="Oh, Dios de la liras dame un flow supremo...\n\nAquí va la gran narrativa del viaje al infierno." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Es+Epico"><strong class="text-brand-blue mr-1">02.</strong> Es Épico</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Ser Vero" data-letra="Letra de Ser Vero..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Ser+Vero"><strong class="text-brand-blue mr-1">03.</strong> Ser Vero</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="En el Valle de las Sombras" data-letra="Letra de En el Valle de las Sombras..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+En+el+Valle+de+las+Sombras"><strong class="text-brand-blue mr-1">04.</strong> En el Valle de las Sombras</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Maquiavélico" data-letra="De no ser por esas veces en que aclaro la mente...\n\nElegía del desamor y luto emocional." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Maquiavelico"><strong class="text-brand-blue mr-1">05.</strong> Maquiavélico</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Mundo de Piedra" data-letra="Letra de Mundo de Piedra..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Mundo+de+Piedra"><strong class="text-brand-blue mr-1">06.</strong> Mundo de Piedra</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Sin Mercy" data-letra="Letra de Sin Mercy..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Sin+Mercy"><strong class="text-brand-blue mr-1">07.</strong> Sin Mercy</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Un Día en el Barrio" data-letra="Letra de Un Día en el Barrio..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Un+Dia+en+el+Barrio"><strong class="text-brand-blue mr-1">08.</strong> Un Día en el Barrio</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Llovía" data-letra="Letra de Llovía..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Llovia"><strong class="text-brand-blue mr-1">09.</strong> Llovía</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Jeremías 17:5" data-letra="Maldito sea el hombre que confía en otro hombre...\n\nHimno definitivo contra la traición." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Jeremias+17+5"><strong class="text-brand-blue mr-1">10.</strong> Jeremías 17:5</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="El Primer Trago" data-letra="Letra de El Primer Trago..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+El+Primer+Trago"><strong class="text-brand-blue mr-1">11.</strong> El Primer Trago</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="De mi Muerte" data-letra="Letra de De mi Muerte..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+De+mi+Muerte"><strong class="text-brand-blue mr-1">12.</strong> De mi Muerte</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Y en un Espejo Vi" data-letra="Letra de Y en un Espejo Vi..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Y en un Espejo Vi"><strong class="text-brand-blue mr-1">13.</strong> Y en un Espejo Vi</li>
                     <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="La Hora del Juicio" data-letra="Letra de La Hora del Juicio..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+La Hora del Juicio"><strong class="text-brand-blue mr-1">14.</strong> La Hora del Juicio</li>
                      <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="La Hora del Juicio" data-letra="Letra de La Hora del Juicio..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+La Hora del Juicio"><strong class="text-brand-blue mr-1">15.</strong> La Hora del Juicio</li>
                    </ul>
                </div>
            </div>

            <!-- ÁLBUM: APA&CAN -->
            <div class="bg-brand-card rounded-2xl border border-gray-800 overflow-hidden flex flex-col group hover:border-brand-red/30 transition-all duration-300">
                <div class="grid sm:grid-cols-12 h-auto sm:h-44 bg-gradient-to-br from-amber-600 to-amber-950">
                    <div class="sm:col-span-4 relative h-44 sm:h-full overflow-hidden bg-gray-900">
                        <img src="https://tse2.mm.bing.net/th/id/OIP.nw3sN_L39WGPqz77tfZS4wHaHa?cb=thfc1falcon2&rs=1&pid=ImgDetMain&o=7&rm=3" alt="Portada Apa y Can" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                    </div>
                    <div class="sm:col-span-8 p-6 flex flex-col justify-between">
                        <div class="flex justify-between items-start">
                            <span class="px-3 py-1 bg-black/40 text-amber-400 rounded-full text-xs font-bold uppercase">Álbum Colaborativo</span>
                            <span class="text-2xl font-bold opacity-20">2013</span>
                        </div>
                        <div>
                            <h3 class="text-2xl font-black font-display text-white mb-1">Apa & Can</h3>
                            <p class="text-xs text-amber-200/80">Junto a Apache</p>
                        </div>
                    </div>
                </div>
                <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <ul class="space-y-2">
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Stupid Love Story" data-letra="Letra de Stupid Love Story..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Stupid Love Story><strong class="text-amber-500 mr-1">01.</strong> Stupid Love Story</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Ready" data-letra="Letra de Ready..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Ready"><strong class="text-amber-500 mr-1">02.</strong> Ready</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Stop" data-letra="Letra de Stop..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Stop"><strong class="text-amber-500 mr-1">03.</strong> Stop</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="El mundo abc" data-letra="Letra de El mundo abc..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+El mundo abc"><strong class="text-amber-500 mr-1">04.</strong> El mundo abc</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Ouroboros" data-letra="Letra de Ouroboros..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Level"><strong class="text-amber-500 mr-1">05.</strong> Ouroboros</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="PAgradezco" data-letra="Letra de Agradezco..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Agradezco"><strong class="text-amber-500 mr-1">06.</strong> Agradezco</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Una por ellas" data-letra="Letra de Una por ellas..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Una por ellas"><strong class="text-amber-500 mr-1">07.</strong> Una por ellas</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Ponmela En El Aire" data-letra="Letra de Ponmela En El Aire..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Ponmela+En+El+Aire"><strong class="text-amber-500 mr-1">08.</strong> Ponmela En El Aire</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Interludio" data-letra="Interludio..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Interludio"><strong class="text-amber-500 mr-1">09.</strong> Interludio</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Apa & Can" data-letra="Letra de Apa & Can..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Apa+and+Can"><strong class="text-amber-500 mr-1">10.</strong> Apa & Can</li>
                        <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="La Del Estribo" data-letra="Letra de La Del Estribo..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+La+Del+Estribo"><strong class="text-amber-500 mr-1">11.</strong> La Del Estribo</li>
                   <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Level" data-letra="Letra de Level..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Level"><strong class="text-amber-500 mr-1">12.</strong> Level</li>
                   <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-red cursor-pointer transition-colors" data-cancion="Hasta cuando?" data-letra="Letra de Hasta cuando?..." data-youtube="https://www.youtube.com/results?search_query=Apa+y+Can+Hasta cuando?"><strong class="text-amber-500 mr-1">13.</strong> Hasta cuando?</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- MEJORES CANCIONES -->
    <section id="mejores" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 border-t border-gray-900">
        <div class="text-center max-w-3xl mx-auto mb-16">
            <span class="text-brand-red uppercase tracking-widest font-extrabold text-sm block mb-2">Selección Maestra</span>
            <h2 class="text-4xl md:text-5xl font-extrabold font-display mb-4">Las Mejores Canciones de <span class="text-brand-blue">Canserbero</span></h2>
            <p class="text-gray-400">Las poesías y relatos rítmicos que se tallaron para siempre en la cultura hispana por su genialidad técnica y crudeza existencial.</p>
        </div>

        <div class="grid md:grid-cols-2 gap-6">
            <!-- CANCIÓN 1 -->
            <div class="bg-brand-card p-6 rounded-2xl border border-gray-800 flex items-start gap-4 hover:border-brand-red/40 transition-all duration-300 group">
                <div class="w-16 h-16 rounded-xl bg-brand-dark overflow-hidden flex-shrink-0 relative border border-gray-700">
                    <img src="data:image/webp;base64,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" alt="Es Épico" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-300">
                    <div class="absolute inset-0 bg-black/40 flex items-center justify-center text-brand-red font-bold text-lg">01</div>
                </div>
                <div>
                    <h3 class="text-xl font-bold text-white mb-2 font-display">Es Épico</h3>
                    <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Es Épico5" data-letra="Letra de Es Épico..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Es Épico"><strong class="text-brand-blue mr-1"></strong> Escuchar cancion</li>               
                 </div> 
                  <p class="text-gray-400 text-sm leading-relaxed">
                        Una obra maestra de la narrativa dramática en el rap. Narra la venganza por el asesinato de su hermano, su propia muerte en el acto y el épico descenso al infierno para batirse en un duelo de rimas contra el mismísimo Satanás.
                    </p>
                </div>
            </div>

            <!-- CANCIÓN 2 -->
            <div class="bg-brand-card p-6 rounded-2xl border border-gray-800 flex items-start gap-4 hover:border-brand-blue/40 transition-all duration-300 group">
                <div class="w-16 h-16 rounded-xl bg-brand-dark overflow-hidden flex-shrink-0 relative border border-gray-700">
                    <img src="data:image/webp;base64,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" alt="Jeremías 17:5" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-300">
                    <div class="absolute inset-0 bg-black/40 flex items-center justify-center text-brand-blue font-bold text-lg">02</div>
                </div>
                <div>
                    <h3 class="text-xl font-bold text-white mb-2 font-display">Jeremías 17:5</h3>
                 <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Jeremías 17:5" data-letra="Letra de Jeremías 17:5..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Jeremías 17:5"><strong class="text-brand-blue mr-1"></strong> Escuchar cancion</li>               
                 </div>  
                    <p class="text-gray-400 text-sm leading-relaxed">
                        Inspirado en el versículo bíblico "Maldito el hombre que confía en el hombre". Es el himno definitivo contra la traición de los falsos amigos, estructurado con barras llenas de sabiduría, desengaño y un flow implacable.
                    </p>
                </div>
            </div>

            <!-- CANCIÓN 3 -->
            <div class="bg-brand-card p-6 rounded-2xl border border-gray-800 flex items-start gap-4 hover:border-brand-red/40 transition-all duration-300 group">
                <div class="w-16 h-16 rounded-xl bg-brand-dark overflow-hidden flex-shrink-0 relative border border-gray-700">
                    <img src="data:image/webp;base64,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" alt="Maquiavélico" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-300">
                    <div class="absolute inset-0 bg-black/40 flex items-center justify-center text-brand-red font-bold text-lg">03</div>
                </div>
                <div>
                    <h3 class="text-xl font-bold text-white mb-2 font-display">Maquiavélico</h3>
                    <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Maquiavélico" data-letra="Letra de Maquiavélico..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Maquiavélico"><strong class="text-brand-blue mr-1"></strong> Escuchar cancion</li>               
                   </div>  
                    <p class="text-gray-400 text-sm leading-relaxed">
                        El análisis más crudo, melancólico y psicológico sobre el fin de una relación amorosa. Describe los laberintos del pensamiento tras una ruptura, las etapas del luto emocional y la aceptación de los recuerdos imborrables.
                    </p>
                </div>
            </div>

            <!-- CANCIÓN 4 -->
            <div class="bg-brand-card p-6 rounded-2xl border border-gray-800 flex items-start gap-4 hover:border-brand-blue/40 transition-all duration-300 group">
                <div class="w-16 h-16 rounded-xl bg-brand-dark overflow-hidden flex-shrink-0 relative border border-gray-700">
                    <img src="https://thf.bing.com/th/id/OIP.wMZ_q4wmSWPnJ0gIMNpLqgHaHa?w=166&h=180&c=7&r=0&o=7&cb=thfc1falcon2&pid=1.7&rm=3" alt="Pensando en Ti" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-300">
                    <div class="absolute inset-0 bg-black/40 flex items-center justify-center text-brand-blue font-bold text-lg">04</div>
                </div>
                <div>
                    <h3 class="text-xl font-bold text-white mb-2 font-display">Pensando en Ti</h3>
                   <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Pensando en Ti" data-letra="Letra de Pensando en Ti..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Pensando en Ti"><strong class="text-brand-blue mr-1"></strong> Escuchar cancion</li>               
                   </div> 
                    <p class="text-gray-400 text-sm leading-relaxed">
                        Perteneciente al álbum *Vida*. Es uno de los temas de rap romántico más influyentes de la historia, destacando por su vulnerabilidad poética y por demostrar que la métrica cruda también puede albergar amor puro.
                    </p>
                </div>
            </div>

            <!-- CANCIÓN 5 -->
            <div class="bg-brand-card p-6 rounded-2xl border border-gray-800 flex items-start gap-4 hover:border-brand-red/40 transition-all duration-300 group">
                <div class="w-16 h-16 rounded-xl bg-brand-dark overflow-hidden flex-shrink-0 relative border border-gray-700">
                    <img src="data:image/webp;base64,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" alt="Querer Querernos" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-300">
                    <div class="absolute inset-0 bg-black/40 flex items-center justify-center text-brand-red font-bold text-lg">05</div>
                </div>
                <div>
                    <h3 class="text-xl font-bold text-white mb-2 font-display">Querer Querernos</h3>
                   <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Querer Querernos" data-letra="Letra de Querer Querernos..." data-youtube="https://www.youtube.com/results?search_query=Canserbero+Querer Querernos"><strong class="text-brand-blue mr-1"></strong> Escuchar cancion</li>               
                   </div> 
                    <p class="text-gray-400 text-sm leading-relaxed">
                        Grabada de forma acústica en directo en un jardín. Se convirtió en una de sus creaciones más poéticas y universales, usando la metáfora y la armonía sonora para inmortalizar el clímax físico e intelectual del romance.
                    </p>
                </div>
            </div>

            <!-- CANCIÓN 6 -->
            <div class="bg-brand-card p-6 rounded-2xl border border-gray-800 flex items-start gap-4 hover:border-brand-blue/40 transition-all duration-300 group">
                <div class="w-16 h-16 rounded-xl bg-brand-dark overflow-hidden flex-shrink-0 relative border border-gray-700">
                    <img src="data:image/webp;base64,UklGRvAfAABXRUJQVlA4IOQfAAAQZACdASqqALQAPp1Cmkmlo6IhLHX8WLATiWMzjV3FIRdQmTMCZA02DlMJlGGG9HoPLW5x8MgB3d3Onnb9L+348xX7Ier/p1W9U36B6HPEz8X4J/pflPfH7br+X8Cv7R3C+xf968Qv2lup4AfrZ/zvTemNfTuoB5Vf+TwWvwnqCf0b/L/9X2jf9//6eVz91/5fsFfsb6d3//9yH7uf//3Vf2j//49QnXEVD/Hv1YuZUBvCX5hVKHgui0jijfp0vartE/SkAWViqaQOqFZWsnR4XslmN+gxS7Z4dIMAHxA/jxAz0jRfUuC+tzZcdV7rLz0eUtKJBah9/VBWqe+3nZe9+eiNUcGpUHT8F8LM+Tdjh27vp3uFN/Y6eIEN/MslcXNFrBAOS7NATTdNK4/1k8Bko+cdKJypzsbc7YHpf2L4hVc1v+Q2VN2/gNxvng2AVfMXs55kd73/AVxmgPrvucvcNd7njNOL/EKOSLeMQ4Q/4cBG7LQTXTf+o9CMh9utEUhP2tsdDvY++6/LeMUnjHHPOTOOOiBSx3mxRYT2tUyDkh8YjT8ozDGiY3jeXNzQ859RXYwgb9kAQ1oIC1l+dNQ+HvJVbLfbsj9M3pl7Tp9CbbzKkS5jQ8uB297X7dmnEx2PS0X10lMolB1Rn5Nzf8aOYbumwhE7lTm3CpPP9ZdR9HO1G8D0lZoFyMpRWifyXMF15DtGRywYcmsE1VOhKnl+eqDkbY6dWtzltKsjU057FouD136Y8n5AvvwbYDaxAyx37j3E5y4rCvFVxPpwiRXd0dL+TJJbD4olKxp59cvgCW5FbxvWRF63cZI9jY6B4F281Sda1bYuaagbOy8j1FFaokR47/7TiRDlVpE/bkwC/05uMdtpPqK22nnxTB/tlAKSgJwPm/kr+JX1J5SEPSUc+Q3hoEHjt+ji8T0JXmAAgOM2WVlA1YoU8KEV1tTlWJZ18VBg9M9Bf94i3oqhlnTSJJlZ8yNE0AezcMPzPqtlzbAtLjqDKlnPGTgbWQbkoZ5UJpSiYI4OtvnIrNbgNg/dOX29lK7QdZ669mQ0NYlUg+waRzpAzZ/zgAD+IwFBYPmBUkvj2mI5psS6SA8GauoUyIo220AfA5pUbqRTTMOQ8q1e1cGvpA6pcz92+R7XiWboNBWyO1w9QadflMVPfFNeyFLrYhSLP9v+O7UwMLzHaQS3ApIf59d26i1SYIMvXHg9mfigRBTV9AV5nYz/jUETk9PZxRdUyjsmb88KdoC20By6TBDkP+LBMB45ce+2FlMNvLlAzv+mUyrKIyPWg2kYxFWzEMcfwj6XRrHZ01HNf3lyta5CxVxPLrKzgjBE5yNks/M+WxLUYnCBP5g+Ii8ujItQrv4IQNh6KcyYNAvgmhngidK5zWRAfuRClabLvRIpU++EmmTFhA+0LFQ6Mh06oM2SNLjoCFt6UVLYUnl2DPH+OTzDnix7T8NGWVMQECtW86PWvEQlApc/8Sez7hhes4h0SxOKrMOtM6IZaov/3y2NnZMa3B3KaTrZG/L/SPJ037HEfLUMYq/IohVZhm5wyohf9ilwvb+XN560XPTWjFMFojBUz/0Czoo8xoFdIrndrvTctaAHwH1s1BblBV+vSHSTEY3JYOGKfZG27kvncOX8nZQXaF/eIvYdkg55WgZoK68NGNjoSV7wYwAmOv1WeQocH28ml7PLtFBkrXhlEHJrQ587sXKURNloZFUScfporEYz/rcwDHiZ0aJEoXfp+Y3WG+cHackpJ2Lkkjj4jqdYC05FCXZ5GyJgGsn4kQKdPBh4LhrlLtlfFPE445PcjwiVE8ZEGrNkRFUFWW5jmAmGCFIKAUKYTQWcmJTZNWiGbdneDe3I1KY0YAFmey4EwiIysGn8mpx0cJ1Rzdakpgyz6b4mvw8OLQtku1jIYU/aU6/inKmwaV8IYA0xP72J0qtu6iCVmmKvP76ZcqbziQMUhf6bA4qXQTR0xHvf60nPj0EVSpWAlOcWcdwJQJGgsQLqwB01ds3Sgrw1prjYBBWLck7DrshRsBj4tSHpz2k9j+JwqiG2juRmNrlwhsYTTpneCh3bfaOHRyUULnNkIAgcP7LCAxpl6c6GSqchUT3WcVt/IXR6JfzO6w7xFKGPuPwceuPVRJN8lJzDmIUlUV2v4+BGns63Jg1Fxu/2Q9AhLFxAJ8pTvYvSvf5fNNDU/N7bBvMeAWkUkqYOEl7Z0d3/cOlBGp9zbgNmKi9Kj15Dh1fjU6CZsCblCSRWXvIkosjp+oXC77sIiA3xrObk3j9T/do+1aTnqlRNUNxGCu1PToqLPXIIL8DvnW7RQQD77lQU4pyr6tJUYq31fOq1uBi8wmRur9P43DNBr0LPuy89+gZ3hxm3zVYQ5tQPuim+Bn/16nE/ParWnKhp/TKw/6c3JiociTEe4Ggo2k/VJWFhNwZ0g2/VZe9xNVdJwSvRn3Ib+DUHMQNDEYPDijyKRmKMreNCGfplrSxAP0SdUCsddD0JfVvqcEVwvDLRfM6mY1Ti0VJrAofWIwkA+x6j9UycctbkxhlAh/QBDAJythY9E8iNM7bkS6qjtdqGjx/9vLP2/M8gfx1jBNdNlT5J6aXtmRlNVcK1G1VVBI8EBmVTPKeY/IYI29L1eS3jCTn2Yi9my0VorDYvltci+ObuExmswKJ4oSE44yHGfCw9iTYNGULeOZ/nx/USNRo+eeb2RAPUME2e+UL7N6/OsefS7k4VZbrZYclErxj2fNYSab/R6FshoPVzqcWSWuOIEuBl4rHdZNeV2rsUwhXfC3Yum9l0kA9x7u7oHC2MyjtNDXRgmsPk9FFWEgI1rGbEp3vE7w1nFsN36UYRGhybivvTbg+ehFL4XQyZ0ljs8cSw+PPlzpgTIFWYmC/qFK9bOXjho6pThjnYyFV/1C9ALSPsEXRWE6G7OpXfyHfq9tqP0yI7mJK2bOpZ1xVZMlzVUrouFK2JR7dwLnVb7Zpmpo0AaWySOg3GVLAYJeoVKJ7zdOdZIxJWWiRNMC4U7AZFddGAFD9pQ5x1UaD2ob0Iry/WeyU2s6plnafLUJRdoCKktbHv7e3khaztDygJHASdbg7Th9Zr+8IA5VS35IRUEyb+3xla6RIVpKQ3kgbByRFZU7rQCmg+O3SBiZYQNyxc8KW+0ziPvD3FeaJouwNTFIiBz/o/rPrvnaLw8iqYXc5pr58Z9lWXEAR2yDA4vMSympIkqG6HiCQpctc2EcSw3EXRP/1UPx07BNqZClQrHFOA/Tzoiw101RpyJ1L8v6Lu/F/nqsWq/HUwVajzb1jJlGOXEj5iTrj7ZdugZJ3dLptycN9QP5RmZB07/OwtbxEgCeh8JGC4s6ZN02fU0cxpKC4PW5vOaVvT3GzgFRX598n47Nk0WiFBi6uY0uUQn/06DZYgNxQyLZyP4r8EDeX9vPtc/yinkHQSQBndNx5+sXjgUv+xrqhIykyE9vclBfDexKZex67wdO3ddsrAJcMcRQ6MooRCu8Q6leH4Mh1GD6+utGasQL0hFInGioyYHISI7V8MtHymPonOeROxUFgdWlBj/t3ex/kqlTd4ymI9p6+4/ki6CahI3akYk+Xx7QXgiT8SlmtZ707nJ6dJA1XHFDx2AQYHviRPf7yJCNtHDQQIxQKv/LixUAqHDkkFCPC2t4AKZQ1WXQqIKwtpeDn6hknerZRiqXJIv9p4iOkN0Dq4z6NALhgtAlJiqTxjbS+WyglNnPK7OEa+GcLQfd8irmqSIWf7+w7ZrqCwy2Fq0pOImxqBBiUm812Tat/PHHmcv2Awfkyx/p71Cn+xn+G0hi18/NWMhpEgcuJqjZScL6OO/xFI7iKSGJ1rSHZ10bpOSLWhC6y26/aCh9xMF+yQvoa86nb5jIbQibGH76fL4jHr3HJDPhjwz1tUFZzwJdFS/VNXZxrzGZwI6W7UwRCmgFwwv3NW5PbdRZxt7DhAdA3B7aBL8CbRSfqaQJg0pRpF9/5IY0zJK5cr3EJVsDd1vli8uJXVj2xhs3uqrWin8fQQntboqtnytkA/SbMtyxcHBXg/wWm705kBVxFwbGbf2jfN1Yk/ouTyY2wUOEORJDYeOfXZgKRkC3TS7vj8EiZdeTZQ8FDGeoOoP3mHsOL+lQv4GS0kYIPu8abilx6gRVBzd0flWhErD1EnZrxJFf/BM5CDmRAioFJdmGuzhotskT2HaLRUnEb1BZExOqTbkKnatCxbywItK4nNVmIbRuhR7FPo4KNL9tMVH6niJmny634csgprJntrv0VM+yKl4WGJt+1OatptveUkqq6a/E1Ikbw1QrX808ntk/xHkpVGRqZa6JhZWGAon3UOe1hn/xAHmutriQvOc8k9UvE4LBEPz6pHaeglc2iDjdMZ/sNSzvLb7eoKsqbIWIdrFKIjHHs3G5d2WbUzGnimw2DaA5jVNsv5Qzhq+b/AJfq1Fq59qoeiakcRaLjjqdljxGtMCe4BYj/YQrax0UwF2zBQhVu4JObF5aVUbKeVu1LJoN7cwTTg7vqAFrCqWiCheSPtfQo/4nj974n1ydV/2sGP2or817RWYVV9kY68q22OWRcBEHc28LkLooQh1Sw12MC0BSS6ZsYolBwomyRvkmXjZwk9FIuf3o+gVjaJYCQ0v1EZMe3skcIWM3tXEd3BxZzNC9igdD7c/8jkheHm2bZjv0FALzLjF1VEXmgsSVi3n3+stqw1/3T0JZ+l7CwIAWpRi6kAKQ/fVIvKfz2OCS09kx0GpMu4EEDJy0wZeAAiS4ELz72vRYNMInzBUa8lC6Vqgp7BwhZRTQvq5WKdFW10rK425LWM/LZH3MmLRKeq+XGNJa8LuFKb6ofKE4IA5lnFpNNcKLR1i/98n0K3B3HEpI/patyEhrRkpnYU5dY7M5+9HtW/okS6wluXGZeeT6uKLc33aiSfNSHgkv20UKIgTIkcHbKYG9jktkoSOWLJKfUiKh8O1aCrkuEHRKb7M0e6/MTSX09Nms7MIMMD/mOWzSb7prIIU4cN9whwOWcuueyJizYRuKXlaL5KfpVRZhlOxiJ1paQQLYUtt2T0hMeREI6jjcSn0NKh4LTRoHFjwfpzDlP0+3/NANkOI0WW/luwhQ2hTeDnDPMY8J27mNBLD3xg7BmnGJtGvo4Z9RwSNGV7qKjRGie31CGp2NMQEY7SsUettDP4WXwcE8lvra1FW2o2Yp++ipz1zS4YF412N5A/BXXTNU8lW6IQgEOYMIki5pPL+1qQmPpddCZ9YvLWGW8OCbIW1OUKLpdvmQpp6dWF3zxMCC5gOPFrxXSmUWPxjdN10gMw+43P/roPEQHD0Ot05H6slN1LWkiLWsHVI05pKOi04eIVisEdPQ0Ys7ldINA0MX4NRghEkaCJKJ72q1d8FXH6941KKJkkSUUwIpyDTcuZyUV5NdMidETBiwWm2bNkb82yq8d0Zu8SFDnq5uBEnX3gdVmALVeXdl0zVsiuXTGJwGttGMq+mwDnnoYHK3mm4TAZ0GLivQ4KiluZcmY1IDcVFrOHO+RIcoiAoh7/cyf8Cs36a2ZjP95YuzGvCCwIQpehccR7V00Iv0Pa8PP4uPv6qWAVarZe9KuZmBZHedc4wSc4QxVPZj0H+xWaw8KGl9xp24X+7SG0svQkiF+b0arQ8COcpKXlh1zEa9UOyzb+173Pq0O6I5JFGb5GNc78k+DRRdFQus9SXAuecYlOztvmWo5meDSa3nwTD/n9EP9Cu+df889/KDdC9BQjmJS3wYnGi1U6Ze3WCxJSAAPoI/btLOMpttjy65FOB7CyiDKtJVEV9Rjc05uKKQbH/cSJdNIxHmI/MngnN41RaXZpr9UM3Zfnzsav+dBmCr7YG4+DhLF8nqu9aral8uXaxwnqCvmsp0TUtPb3Lgn9ZA5SWp2EvybXgAa+u7n061spaG49Xd1ba2srHcslOn2y8dkOlce4evFtCfT4K7/fJpR5mKg1KzgW0l290IyKuCkUx6mbcjQnxnTeLD3h0k4rG6DE/HEtXO2Q42KzKbWJHisLJV6EK/zF6voGdhr1gybBFrm6yiQZ3uBBkqvOCCAZioR9NI3XZ/1x9SbX9e1Cq+QACGxvmn6gA6sAvjphe0UGFDQ7QOoZkxELOL4iM6pYgBE7oiBxSCnLGQua305BUzN1nl02m8oTXbEgyzMRqiUFHJw1wqzKK3qEYnI6fauM7pQu7cIDQvoS+JSc5g4bCr2CXmSYnPs/3QBIywq5bAEGE0hu7JXko4tvv8FMKC3HiTtuV8eXvodDuIIsLbNOfQo3G3TxX9tpyIDEUA7PigSNWkgS0sj+cn6aKcGT1Rx0e1Ii1+TVTh4zI++yoVn0zDgQL9EkQE6Z3Ag/ei9qMSatAb+F1lJLLw+UMt5QSgv5ExwkL9ee37hIObYO8XFVJfIIV8p6UcPhX2bB6rKtnZClGhndVHwMfMqlf4hJ0gLabkDIvqguYnpBVymNWW3X20SzWKXyvkeH3g75wLWm+mXwwhA1jWCr4LC9vb1A1IPlTDT+zgaQ4vbtzeCXGXgfCn+GCbHE8/G4MyWtlaf0ItEsSdP+MRR46XrgI7mUA8yihEXeXqrvVisJ2U5SX8cCy6d01LU+wT+KqxITAp9g7tSJsvG9maM4Xc3qbi4rLBgVNPyxBWUHnOs0AyndK3N6VPjOWT52RL0B+RVwTx/82Qy99fb2bo5zbC6+P9xe1y4WnsSrcK6tcG7G0++1q5rR/rvqU7RFzPgIV935kI46+8UWLSePrt+GgLlRry8tjH7Mct6QkUQjB+4DDXcwnBazxhoBZEAsNPt85q1mAAl1mzvgY+qjYTz9TH2NpVMoP2rII3BnuGWHqxj9Gn7QQbi5M62oe1YIPrAqGMdlWNP1JUKbygYqrQTqS/cTKsOPjXL4xNrTWATHf5ItJqPrdVcHW8lWunSMKEcdFxzoZAvNXvAdQoJf6RIv9No3m6ILFx5qZ24v5w1ha3eLbKu6f6QipIqFUVgf78krlbNBDNwAqzEYKDGff6YM4ilOkm36CckDuc4UH3/KEWQtQ9QP1akDv5JluelNdjHcYxphXitOjrQtqF/LbJx9MJvnXfyS9sUPUhjw1CpXWTLyt70sLT3OXrXWDvtZs+AXdajeaHhyAcQkCDNvHEUavLtPfBQGxz/xYXI/HvrOaH4yApzRrOfPF9S2m5KbqeTq70NsOmbIlJ43A/ub0sUpWZvHoxpUPB/ydpUS4T+m+iPN1FY2ze0tbV5D8N8dtQ9dkNooedGBOH+DaI0eGdSV3txu47BLDB/jscwAOppDlioUBAP3VRXzTY9F0BF7s4H4ZrSNzTxvZwf53yEAQo1g6Vjh0gfeCD2XMwy8DlCJbVqr0J2m+MX0RmNZ7a0UrV4a/0QkBA4xCW3jdUrRE288CHXCNyb/9qfUlSHjxuCu/IyMSMd/4UVlSNS0lCRZhSNFOdtDV8ImM0QNcob/o63KvqUtwG7VXk5JJY4tmX/tiRrJtVGcAlzush8BTWMNlJDSHpEjkUD85BLkPgQg++AiXXwTcsYfuc/dNJbzBT4HL5SYdhvxOIqR6B0JeThB0R//YttqhdSqWKHoT1bby80totW5dITmNGmiHd2mx//hH10Lo6lXeVm++rKHwzAELwrtHtB4hW0LiU/21fSHJAlbW1ySlZUQJ3LJbW1TW68d0t5CmornU+SxGPsQ/CWLZIAJQE5M+k+XNYxyox3B6XzUKhSf7AeeS1lOCEDNTqdMvGdcLg1kzkTUnpK5xZsX59dEDyLeaWF+h847o7i8MfO4J/4sTJlsFiLY4haK4bPeA9PbyElBxZvJ9wncUMA1FoYENBx7+I4uWfN4torGR5CjeZM3Iz6W478vLnmSGy0ryBHl53/ckcKelH2q5LJ8SmsvFOnvFCeflpQmCr69nkhNoRetAjhgOBrPMQPWDsw2JXVvfH29uHJ+bpqJbY7MQIaFA6qzxeZnXiAjzjgGBJ9ZMVAJHzWblfj3gys7X+Fl1RVSFW9YbGgFrBmSA2y1bXAzRECFzwxSMQOQ+RfPpWPxXGYlmRToVYGOKbNTiPi9Ay5TorKWP/SKU1c9qKzkpmzc4KxCSLkuUZHcQ8rRCffUoogYDegzs0PV+8V37yEoALard7MaTrv+2TGO8UB8++zY8eiq0HtWvz5P5L7y3dgP/KcP8c7/JK4ySiV7QA/5orRDc4X9w3ZCht2NCp0VXaoHK9PkyxhT6ry6//vJZzFEaL8tFKQY544ilP0Zzd0jiyUt8ANGwTZueBwkzCQYxTyspAb23+gp+QiaMOSG0PeyjlmbHKV40t2zqcTGnF3y88Kkpp8xCsuYI7p1BHkfAv14p4AEGXxb368LMf2i/ZFpID2G/DFq65yE2jCmseqgvPZA7IMExOIku2K9wpQaXOygWvz+M7TH9LhczawPpkiHM7bYKaxQ5MHlKtgbyLFziQUf9miTQlrQzD5ZawvHveNHskig79XursYTdae1Q18xoBes5e9aS+Z1X4KTT0+A2INIlIgkwKZ9XNs8w3klMTqj00m0as6JGk9S9W8IoAq6CrNp2HSP4ZQpmHhAw6Zt6AyAIIXA2r/gNUTVJoIiwXsCY//FScFFH9k0iHij4h8qIPjjFkIioGdJ55XWMXj9YMkeO56nQ/k0kSE/hjSrH7aVTao/gmQ3pGxDCH1IL/DNRlJ5TUtelbcwh7xmSswSY3wGDPTJvWGlA5ydwzk+zNx/HPvFixfZBIfVMk+r6DlsqhS4YS/7X2AcEevl/PwkVIeNiDUt/cnZQ2J2mvrtAlxrGAdE+U50VvEZK+BnRkgE99Jcq9ZIpDzpgxx1ubgeMwvJfu65sl2a2aPXHHALE+dg6Z8LtLGANXZoQAqjFRX5b1vilywqy9hb1q0IWD0Oq7q+AGTq8SnJp7tvmb/nZflclEkMc68SF4Ur2ZZbwWajMol4PdDCT36WM1eE0pl/WjYsutnBJu515+2vWQwWudQxGzRJD0z92uhYG0PDEVHLVttVT5jGxa+DVBW8wfiSMgaOtewNmU/wu6CdW40zsckAVEscccVoSYQ1PwZHTkkTlAwGHTOqXa/6/Xp9lHBvEHa9OEHPU6m1Ci8XgyNELZxOsXkNr0zgQe9Azfigxh/EucXFcTo1VqDNi292SBl2ijfy/blspNlG27CJ7FYSrtHiPWD+z1aor9aTkWB89CPkkva7avj2z7KPfUvaIzijO0yVRIVy5avt7bf4begA99JaEn2jpLAzu0iEYH59IS+H7ZHxDLlBY8SkeS1//bJ28CL6Xp5n8qV3keKcWrTIDw4BQ75RarAFHDJFj1VGsIXyxgTMKs0xQ6mirzv6c6fVDJgMdQZmIm9ZIGHvQKwVfRAQkIDpkxg4WBTScOJeTsICIJbbwD/IOV9ehcaySIUUOLEfhn8Gj8J5bLBgNhcG5oD3ZURCOKw9dCLMj6APCObC1eCUllfi8z//DSk+B+W1weTC57pkLTtAv3jlle80aJY/knIo8xdwR4FnBoc7LfovamMnmW8dtNuEss/4yRJdNFsr8hEjxxYTCrSVN9rFEu2bPO38aVx0ldSGipM4eFUeLB8zH2G2LmE92vfEKZh0pkHY9VLgzrufGah4K0qMjAhkVDu0QRkv6xGl2wZSvzSWLNx89u1phVDkl6COuex+AAV7ZHltrGKvv0BqibY/VVxCJ2pvOEjhRvMaznqzvj68vv9nYaQIWjsZmzGvHWzQkx4wn5axiclmwhOkG7T+wDMT8W6wr3NdS02zb+HJXkPoc3hkMb9d12Ym75eZRoVpIqM4vHdW4J+3lb75R6ociQKyjAMhsvP+5p14K3Y79YcbysUqw7+OBNjlTB7oplFM4LCIiiY2tVLkkot34OZxq9T6dpY+DH9Aa8s9G4tbS3Vie0fLLPH+I7hRaGpKG1LUBsAFmQsdLMAGjAcH+8zSEwzoFZAUKzDzsdtXMxHFBbXsWiQySqkEDH3YfWm4StARxmFxkUL7WOvdHFhdrBGcbpT6mjGlB60WpBveohtJMc+IeosPVDsxHhPnY6hYGjgBqCecZkK4ABg1Chq/IMUG/Zp8EeZefq9dcsHlGbg9XnpgC/viW+OPr8IqxB+zCBxY6h7sJKCTVZ7hrXzohA9wS0K/rM8nPRKvZyZjor+00KTTEDrNMOpNGEsXHN+6f0hQHULpN2V47bXkgDcsh8V1lao/jL33blWhrElfQrkySqAXNViKL3Q5MP3/P0ijsXVu2N+esYg/A3LhjYFx64aWfoFDHlUE+Zpg9EtpwhWTouHs4ZBbmTR7AyKLCwwIcl8SEZOrpt0K59frvJhWb72Y/4dfUxWPidFpvvNCqf5GT6lRBy21ynL05I3tXEN73EPMMG4wRiTBuBuq3nFIOEcSoomEdh08O37RD6gG4DCiFCZIK4fpXj3J1W0zCFK1R16b83m5l9EMrWSam4JGayLowAzs2oL3iSKL1WFUUa7K1yU2T4r/lap4N6S2rRh8e2A5mr1gNriXa6oUY0J7wXi1SIJqdtD0moOfXDJFWFAH/n9OgsY0nh37yQxts4C3f51dvIT4YmMl6FXZvzy3N76w+LcGgyVgYuFimwIDmNWiu0HmxZZZaggtx0oedKs8KOACUu4yYGbzeSDzjC7f6dg36kWFt3sjJ/oYy18wbpyT0BBRQYZA6hVyBsBjq3MZZKfG7oIKxbDVgkg6Fb/mQHw7+f4ebgiA3bsesg/F6YTbBcgFe/ttekPPxo4uQjk6ZWoXGpcdTJNc2+90IhacPap9orJ3qyd7c7i1QSwy9t3Cx7EqrVQEa51n4NlPmJKeE3YL2A2fSLIsmfE7AnxwZog9/KW3PxXbBTtlqT5cHg9vewQ0yhsQq68jXtQpZP1SBlfCSAAA" alt="Mañana Sera Otro Dia" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-300">
                    <div class="absolute inset-0 bg-black/40 flex items-center justify-center text-brand-blue font-bold text-lg">06</div>
                </div>
                <div>
                    <h3 class="text-xl font-bold text-white mb-2 font-display">Mañana Sera Otro Dia...</h3> 
                   <div class="p-6 flex-grow max-h-[250px] overflow-y-auto legacy-playlist">
                    <li class="text-sm py-1 border-b border-gray-800/60 text-gray-300 hover:text-brand-blue cursor-pointer transition-colors" data-cancion="Mañana Será Otro Día" data-letra="Letra de Mañana Será Otro Día..." data-youtube="https://www.youtube.com/results?search_query=Can+Zoo+Mañana+sera+otro+dia"><strong class="text-brand-blue mr-1"></strong> Escuchar cancion</li>               
                   </div> 
                    <p class="text-gray-400 text-sm leading-relaxed">
                       "Mañana será otro día" es uno de los temas más emblemáticos e introspectivos de Canserbero (incluido en su álbum Muerte de 2012). A grandes rasgos, es un desgarrador monólogo interior sobre la depresión, la frustración existencial y la búsqueda de esperanza en medio de la tormenta.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- EL LEGADO -->
    <section id="legado" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-24 border-t border-gray-900 relative">
        <div class="absolute inset-0 bg-gradient-to-r from-brand-red/5 to-brand-blue/5 rounded-3xl blur-3xl pointer-events-none"></div>
        
        <div class="relative bg-brand-card/60 rounded-3xl border border-gray-800/80 p-8 md:p-16 overflow-hidden">
            <div class="max-w-4xl mx-auto text-center space-y-8">
                <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-gradient-to-r from-brand-red/20 to-brand-blue/20 border border-brand-red/30">
                    <i class="fa-solid fa-infinity text-brand-red text-xs"></i>
                    <span class="text-xs uppercase font-extrabold tracking-widest text-gray-200">El Guardián Eterno del Hip-Hop</span>
                </div>
                <h2 class="text-4xl md:text-6xl font-black font-display tracking-tight text-white">
                    El Impacto de Su <span class="gradient-text font-black">Legado</span>
                </h2>
                <div class="h-[2px] w-24 bg-gradient-to-r from-brand-red to-brand-blue mx-auto"></div>
                
                <p class="text-lg md:text-xl text-gray-300 font-light leading-relaxed">
                    A diferencia del rap comercial que persigue tendencias efímeras, la música de **Canserbero** fue concebida como un documento filosófico. Su legado no radica en premios comerciales ni en registros de ventas, sino en el despertar intelectual de millones de jóvenes en toda América Latina y España.
                </p>

                <div class="grid sm:grid-cols-3 gap-6 pt-6">
                    <div class="p-4 bg-brand-dark/50 rounded-xl border border-gray-800">
                        <h4 class="text-2xl font-bold font-display text-brand-red mb-1">#1</h4>
                        <p class="text-xs text-gray-400 uppercase tracking-wider font-semibold mb-2">Lírica Consciente</p>
                        <p class="text-sm text-gray-300">Catalogado unánimemente como el mejor exponente del Rap en Español por críticos y revistas culturales.</p>
                    </div>
                    <div class="p-4 bg-brand-dark/50 rounded-xl border border-gray-800">
                        <h4 class="text-2xl font-bold font-display text-brand-blue mb-1">Eterno</h4>
                        <p class="text-xs text-gray-400 uppercase tracking-wider font-semibold mb-2">Mensaje Atemporal</p>
                        <p class="text-sm text-gray-300">Sus letras sobre el existencialismo, la moral y los fallos del tejido social siguen vigentes en las aulas y las calles.</p>
                    </div>
                    <div class="p-4 bg-brand-dark/50 rounded-xl border border-gray-800">
                        <h4 class="text-2xl font-bold font-display text-white mb-1">+1B</h4>
                        <p class="text-xs text-gray-400 uppercase tracking-wider font-semibold mb-2">Reproducciones masivas</p>
                        <p class="text-sm text-gray-300">Millones de oyentes mensuales orgánicos que descubren su música de generación en generación.</p>
                    </div>
                </div>

                <p class="text-gray-400 italic text-sm pt-4">
                    "No se muere quien se va, se muere quien se olvida; y a Tyrone González nunca lo olvidaremos porque su pensamiento ya es eterno."
                </p>
            </div>
        </div>
    </section>

    <!-- VENTANA MODAL INTERACTIVA PARA LETRAS Y YOUTUBE -->
    <div id="lyric-modal" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-brand-dark/80 backdrop-blur-sm hidden opacity-0 transition-all duration-300">
        <div class="bg-brand-card w-full max-w-lg rounded-2xl border border-gray-800 overflow-hidden transform scale-95 transition-transform duration-300 max-h-[85vh] flex flex-col shadow-2xl">
            <!-- Cabecera del Modal -->
            <div class="p-6 border-b border-gray-800/80 flex justify-between items-center bg-gradient-to-r from-brand-card to-brand-dark">
                <div>
                    <span class="text-xs font-bold uppercase text-brand-red tracking-widest block mb-1">Lírica & Audio</span>
                    <h3 id="modal-titulo" class="text-2xl font-black font-display text-white">Título de Canción</h3>
                </div>
                <button id="close-modal" class="text-gray-400 hover:text-white transition-colors bg-gray-800/50 hover:bg-gray-800 w-9 h-9 rounded-full flex items-center justify-center">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            <!-- Cuerpo con Scrollbar para las Letras -->
            <div class="p-6 overflow-y-auto flex-grow text-gray-300 leading-relaxed text-center whitespace-pre-line font-light italic" id="modal-letra">
                Aquí va el texto lírico...
            </div>
            <!-- Footer con Botón Externo a YouTube -->
            <div class="p-5 border-t border-gray-800/60 bg-brand-dark/40 flex flex-col gap-3">
                <a id="modal-youtube" href="#" target="_blank" class="w-full py-3.5 px-4 bg-[#ff0000] hover:bg-[#cc0000] text-white font-bold rounded-xl flex items-center justify-center gap-2 shadow-lg shadow-red-600/10 transform active:scale-[0.98] transition-all">
                    <i class="fa-brands fa-youtube text-lg"></i> Escuchar en YouTube
                </a>
            </div>
        </div>
    </div>

    <!-- FOOTER -->
    <footer class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-12 border-t border-gray-900 text-center text-gray-500 text-sm">
        <p>© 2026 Web Oficial Homenaje a Canserbero. Hecho por y para la cultura del Hip-Hop.</p>
    </footer>

    <!-- LOGICA JAVASCRIPT GLOBAL -->
    <script>
        // Lógica del menú móvil
        const btn = document.getElementById('mobile-menu-btn');
        const menu = document.getElementById('mobile-menu');

        btn.addEventListener('click', () => {
            menu.classList.toggle('hidden');
        });

        document.querySelectorAll('#mobile-menu a').forEach(link => {
            link.addEventListener('click', () => {
                menu.classList.add('hidden');
            });
        });

        // LÓGICA INTERACTIVA DEL MODAL (LETRAS + YOUTUBE)
        const modal = document.getElementById('lyric-modal');
        const modalContent = modal.querySelector('.transform');
        const modalTitulo = document.getElementById('modal-titulo');
        const modalLetra = document.getElementById('modal-letra');
        const modalYoutube = document.getElementById('modal-youtube');
        const closeBtn = document.getElementById('close-modal');

        // Función para abrir la ventana modal
        function openModal(title, text, ytUrl) {
            modalTitulo.textContent = title;
            modalLetra.textContent = text || "La letra de esta canción estará disponible próximamente.";
            modalYoutube.href = ytUrl || "https://www.youtube.com";
            
            modal.classList.remove('hidden');
            setTimeout(() => {
                modal.classList.remove('opacity-0');
                modalContent.classList.remove('scale-95');
            }, 10);
        }

        // Función para cerrar la ventana modal
        function closeModal() {
            modal.classList.add('opacity-0');
            modalContent.classList.add('scale-95');
            setTimeout(() => {
                modal.classList.add('hidden');
            }, 300);
        }

        // EVENTO CORREGIDO: Escuchar clics en todas las canciones de cualquier álbum
        document.querySelectorAll('.legacy-playlist li').forEach(item => {
            item.addEventListener('click', () => {
                const cancion = item.getAttribute('data-cancion');
                const letra = item.getAttribute('data-letra');
                const youtube = item.getAttribute('data-youtube');
                if(cancion) {
                    openModal(cancion, letra, youtube);
                }
            });
        });

        // Escuchas para cerrar
        closeBtn.addEventListener('click', closeModal);
        modal.addEventListener('click', (e) => {
            if(e.target === modal) closeModal();
        });
    </script>
</body>
</html>
