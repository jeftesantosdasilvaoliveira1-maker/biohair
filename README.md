<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <base target="_self">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BioHair - Dicas, Cronograma Capilar e IA para Cabelos Cacheados</title>
    <meta name="description" content="Plataforma moderna com dicas para todos os tipos de cabelo cacheado, cronograma capilar personalizado, quiz interativo e IA especializada em cuidados capilares.">
    <meta name="keywords" content="BioHair, cabelo cacheado, cronograma capilar, cuidados cabelo, dicas cabelo, quiz capilar, IA cabelo">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css">
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Montserrat:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        primary: {
                            "50": "#fef2f2",
                            "100": "#fee2e2",
                            "200": "#fecaca",
                            "300": "#fca5a5",
                            "400": "#f87171",
                            "500": "#ef4444",
                            "600": "#dc2626",
                            "700": "#b91c1c",
                            "800": "#991b1b",
                            "900": "#7f1d1d",
                            "950": "#450a0a",
                        },
                        secondary: {
                            "50": "#f8fafc",
                            "100": "#f1f5f9",
                            "200": "#e2e8f0",
                            "300": "#cbd5e1",
                            "400": "#94a3b8",
                            "500": "#64748b",
                            "600": "#475569",
                            "700": "#334155",
                            "800": "#1e293b",
                            "900": "#0f172a",
                        },
                        accent: {
                            "50": "#faf5ff",
                            "100": "#f3e8ff",
                            "200": "#e9d5ff",
                            "300": "#d8b4fe",
                            "400": "#c084fc",
                            "500": "#a855f7",
                            "600": "#9333ea",
                            "700": "#7e22ce",
                            "800": "#6b21a8",
                            "900": "#581c87",
                        },
                        dark: {
                            "50": "#f9fafb",
                            "100": "#f3f4f6",
                            "200": "#e5e7eb",
                            "300": "#d1d5db",
                            "400": "#9ca3af",
                            "500": "#6b7280",
                            "600": "#4b5563",
                            "700": "#374151",
                            "800": "#1f2937",
                            "900": "#111827",
                        }
                    },
                    fontFamily: {
                        "sans": ["Poppins", "sans-serif"],
                        "heading": ["Montserrat", "sans-serif"],
                    },
                    animation: {
                        "float": "float 3s ease-in-out infinite",
                        "pulse-slow": "pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite",
                        "slide-in": "slideIn 0.5s ease-out",
                    },
                    keyframes: {
                        float: {
                            "0%, 100%": { transform: "translateY(0)" },
                            "50%": { transform: "translateY(-10px)" },
                        },
                        slideIn: {
                            "0%": { transform: "translateY(20px)", opacity: "0" },
                            "100%": { transform: "translateY(0)", opacity: "1" },
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .gradient-bg {
            background: linear-gradient(135deg, #fef2f2 0%, #faf5ff 100%);
        }
        .gradient-text {
            background: linear-gradient(90deg, #ef4444 0%, #a855f7 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .card-hover {
            transition: all 0.3s ease;
        }
        .card-hover:hover {
            transform: translateY(-8px);
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25);
        }
        .type-badge {
            display: inline-block;
            padding: 0.25rem 0.75rem;
            border-radius: 9999px;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.05em;
        }
        .nav-link {
            position: relative;
        }
        .nav-link::after {
            content: "";
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: linear-gradient(90deg, #ef4444 0%, #a855f7 100%);
            transition: width 0.3s ease;
        }
        .nav-link:hover::after {
            width: 100%;
        }
        .btn-primary {
            background: linear-gradient(90deg, #ef4444 0%, #dc2626 100%);
            transition: all 0.3s ease;
        }
        .btn-primary:hover {
            background: linear-gradient(90deg, #dc2626 0%, #b91c1c 100%);
            transform: translateY(-2px);
            box-shadow: 0 10px 25px -5px rgba(239, 68, 68, 0.4);
        }
        .btn-secondary {
            background: linear-gradient(90deg, #a855f7 0%, #9333ea 100%);
            transition: all 0.3s ease;
        }
        .btn-secondary:hover {
            background: linear-gradient(90deg, #9333ea 0%, #7e22ce 100%);
            transform: translateY(-2px);
            box-shadow: 0 10px 25px -5px rgba(168, 85, 247, 0.4);
        }
    </style>
</head>
<body class="min-h-screen bg-white font-sans text-gray-800">
    <!-- Header & Navigation -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm shadow-sm">
        <nav class="container mx-auto px-4 py-4">
            <div class="flex items-center justify-between">
                <div class="flex items-center space-x-3">
                    <div class="w-12 h-12 rounded-full bg-gradient-to-r from-primary-500 to-accent-500 flex items-center justify-center shadow-lg">
                        <i class="fas fa-hair-point text-white text-2xl"></i>
                    </div>
                    <div>
                        <span class="text-3xl font-bold text-primary-600 font-heading">BioHair</span>
                        <p class="text-xs text-gray-500 -mt-1">Cuidados Inteligentes</p>
                    </div>
                </div>
                
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#inicio" class="nav-link text-gray-700 hover:text-primary-600 font-medium transition-colors">Início</a>
                    <a href="#dicas" class="nav-link text-gray-700 hover:text-primary-600 font-medium transition-colors">Dicas</a>
                    <a href="#cronograma" class="nav-link text-gray-700 hover:text-primary-600 font-medium transition-colors">Cronograma</a>
                    <a href="#quiz" class="nav-link text-gray-700 hover:text-primary-600 font-medium transition-colors">Quiz</a>
                    <a href="#ia" class="nav-link text-gray-700 hover:text-primary-600 font-medium transition-colors">IA Especialista</a>
                    <a href="#comunidade" class="nav-link text-gray-700 hover:text-primary-600 font-medium transition-colors">Comunidade</a>
                </div>
                
                <div class="flex items-center space-x-4">
                    <button class="md:hidden text-gray-700">
                        <i class="fas fa-bars text-xl"></i>
                    </button>
                    <button class="btn-primary text-white px-6 py-3 rounded-full font-medium shadow-lg">
                        Começar Agora
                    </button>
                </div>
            </div>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="inicio" class="gradient-bg pt-16 pb-24 relative overflow-hidden">
        <div class="absolute top-0 right-0 w-64 h-64 bg-gradient-to-br from-primary-200 to-accent-200 rounded-full -translate-y-32 translate-x-32 opacity-50"></div>
        <div class="absolute bottom-0 left-0 w-96 h-96 bg-gradient-to-tr from-primary-100 to-accent-100 rounded-full translate-y-48 -translate-x-48 opacity-30"></div>
        
        <div class="container mx-auto px-4 relative z-10">
            <div class="flex flex-col lg:flex-row items-center justify-between">
                <div class="lg:w-1/2 mb-12 lg:mb-0">
                    <h1 class="text-4xl md:text-5xl lg:text-6xl font-bold text-gray-900 mb-6 font-heading leading-tight">
                        Revolucione Seus
                        <span class="gradient-text">Cuidados Capilares</span>
                    </h1>
                    <p class="text-lg text-gray-600 mb-8 leading-relaxed">
                        A plataforma mais moderna para cuidar de todos os tipos de cabelo cacheado. 
                        Com tecnologia de IA, cronograma capilar inteligente e uma comunidade ativa 
                        para transformar sua jornada capilar.
                    </p>
                    <div class="flex flex-col sm:flex-row gap-4">
                        <button class="btn-primary text-white px-8 py-4 rounded-full font-medium text-lg shadow-xl">
                            Começar Quiz Gratuito
                        </button>
                        <button class="border-2 border-primary-500 text-primary-600 px-8 py-4 rounded-full hover:bg-primary-50 transition-colors font-medium text-lg">
                            <i class="fas fa-play-circle mr-2"></i> Ver Demonstração
                        </button>
                    </div>
                    
                    <div class="mt-12 flex items-center space-x-8">
                        <div class="text-center">
                            <div class="text-3xl font-bold text-primary-600">10K+</div>
                            <div class="text-gray-600">Usuários Ativos</div>
                        </div>
                        <div class="text-center">
                            <div class="text-3xl font-bold text-accent-600">95%</div>
                            <div class="text-gray-600">Satisfação</div>
                        </div>
                        <div class="text-center">
                            <div class="text-3xl font-bold text-purple-600">50K+</div>
                            <div class="text-gray-600">Dicas Geradas</div>
                        </div>
                    </div>
                </div>
                
                <div class="lg:w-1/2 relative">
                    <div class="relative">
                        <img 
                            src="https://picsum.photos/600/400?random=1" 
                            alt="Mulher com cabelo cacheado moderno" 
                            class="rounded-3xl shadow-2xl w-full border-8 border-white"
                            loading="lazy"
                        />
                        <div class="absolute -bottom-6 -right-6 bg-white p-6 rounded-2xl shadow-2xl border border-gray-100">
                            <div class="flex items-center space-x-4">
                                <div class="w-14 h-14 rounded-full bg-gradient-to-r from-primary-400 to-accent-400 flex items-center justify-center shadow-lg">
                                    <i class="fas fa-brain text-white text-2xl"></i>
                                </div>
                                <div>
                                    <p class="font-bold text-gray-900 text-lg">IA BioHair</p>
                                    <p class="text-sm text-gray-600">Assistente 24/7</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Hair Types Section -->
    <section id="dicas" class="py-20 bg-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-4xl md:text-5xl font-bold text-gray-900 mb-4 font-heading">Tipos de Cabelo Cacheado</h2>
                <p class="text-lg text-gray-600 max-w-2xl mx-auto">
                    Descubra cuidados específicos para cada tipo de cacho com nossa tecnologia avançada
                </p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <!-- Type 2 -->
                <div class="bg-gradient-to-br from-white to-gray-50 rounded-2xl p-8 card-hover border border-gray-100 shadow-lg">
                    <div class="mb-6">
                        <span class="type-badge bg-gradient-to-r from-blue-100 to-blue-200 text-blue-800">Tipo 2</span>
                    </div>
                    <div class="w-16 h-16 rounded-full bg-blue-50 flex items-center justify-center mb-6">
                        <i class="fas fa-water text-blue-500 text-2xl"></i>
                    </div>
                    <h3 class="text-2xl font-bold text-gray-900 mb-4 font-heading">Ondulado</h3>
                    <p class="text-gray-600 mb-6">
                        Cabelos com ondas suaves que vão do 2A ao 2C. Requer hidratação leve e definição sem peso.
                    </p>
                    <button class="w-full bg-gradient-to-r from-blue-500 to-blue-600 text-white py-3 rounded-lg hover:opacity-90 transition-opacity font-medium">
                        Ver Detalhes
                    </button>
                </div>
                
                <!-- Type 3 -->
                <div class="bg-gradient-to-br from-white to-gray-50 rounded-2xl p-8 card-hover border border-gray-100 shadow-lg">
                    <div class="mb-6">
                        <span class="type-badge bg-gradient-to-r from-primary-100 to-primary-200 text-primary-800">Tipo 3</span>
                    </div>
                    <div class="w-16 h-16 rounded-full bg-primary-50 flex items-center justify-center mb-6">
                        <i class="fas fa-spa text-primary-500 text-2xl"></i>
                    </div>
                    <h3 class="text-2xl font-bold text-gray-900 mb-4 font-heading">Cacheado</h3>
                    <p class="text-gray-600 mb-6">
                        Cachos definidos em espiral, do 3A ao 3C. Necessita de muita hidratação e definição.
                    </p>
                    <button class="w-full btn-primary text-white py-3 rounded-lg font-medium">
                        Ver Detalhes
                    </button>
                </div>
                
                <!-- Type 4 -->
                <div class="bg-gradient-to-br from-white to-gray-50 rounded-2xl p-8 card-hover border border-gray-100 shadow-lg">
                    <div class="mb-6">
                        <span class="type-badge bg-gradient-to-r from-purple-100 to-purple-200 text-purple-800">Tipo 4</span>
                    </div>
                    <div class="w-16 h-16 rounded-full bg-purple-50 flex items-center justify-center mb-6">
                        <i class="fas fa-crown text-purple-500 text-2xl"></i>
                    </div>
                    <h3 class="text-2xl font-bold text-gray-900 mb-4 font-heading">Crespo</h3>
                    <p class="text-gray-600 mb-6">
                        Cachos muito apertados ou em zigue-zague, do 4A ao 4C. Exige muita hidratação e cuidados especiais.
                    </p>
                    <button class="w-full bg-gradient-to-r from-purple-500 to-purple-600 text-white py-3 rounded-lg hover:opacity-90 transition-opacity font-medium">
                        Ver Detalhes
                    </button>
                </div>
                
                <!-- Mixed Type -->
                <div class="bg-gradient-to-br from-white to-gray-50 rounded-2xl p-8 card-hover border border-gray-100 shadow-lg">
                    <div class="mb-6">
                        <span class="type-badge bg-gradient-to-r from-accent-100 to-accent-200 text-accent-800">Misto</span>
                    </div>
                    <div class="w-16 h-16 rounded-full bg-accent-50 flex items-center justify-center mb-6">
                        <i class="fas fa-layer-group text-accent-500 text-2xl"></i>
                    </div>
                    <h3 class="text-2xl font-bold text-gray-900 mb-4 font-heading">Padrões Mistos</h3>
                    <p class="text-gray-600 mb-6">
                        Combinação de diferentes tipos no mesmo cabelo. Cuidados personalizados por área.
                    </p>
                    <button class="w-full btn-secondary text-white py-3 rounded-lg font-medium">
                        Ver Detalhes
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Hair Care Schedule -->
    <section id="cronograma" class="py-20 bg-gradient-to-b from-gray-50 to-white">
        <div class="container mx-auto px-4">
            <div class="text-center mb-16">
                <h2 class="text-4xl md:text-5xl font-bold text-gray-900 mb-4 font-heading">Cronograma Capilar Inteligente</h2>
                <p class="text-lg text-gray-600 max-w-2xl mx-auto">
                    Um plano personalizado de cuidados semanais para manter seus cachos saudáveis e definidos
                </p>
            </div>
            
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8 mb-12">
                <!-- Hydration -->
                <div class="bg-white rounded-2xl p-8 shadow-xl card-hover border border-gray-100">
                    <div class="w-20 h-20 rounded-2xl bg-gradient-to-br from-blue-100 to-blue-200 flex items-center justify-center mb-6">
                        <i class="fas fa-tint text-blue-600 text-3xl"></i>
                    </div>
                    <h3 class="text-2xl font-bold text-gray-900 mb-4 font-heading">Hidratação</h3>
                    <p class="text-gray-600 mb-6">
                        Recupere a água perdida dos fios com máscaras e leave-ins específicos para seu tipo de cacho.
                    </p>
                    <div class="space-y-4">
                        <div class="flex items-center justify-between p-3 bg-blue-50 rounded-lg">
                            <span class="font-medium text-blue-700">Frequência</span>
                            <span class="font-bold text-blue-900">Semanal</span>
                        </div>
                        <div class="flex items-center justify-between p-3 bg-blue-50 rounded-lg">
                            <span class="font-medium text-blue-700">Duração</span>
                            <span class="font-bold text-blue-900">20-30 min</span>
                        </div>
                    </div>
                </div>
                
                <!-- Nutrition -->
                <div class="bg-white rounded-2xl p-8 shadow-xl card-hover border border-gray-100">
                    <div class="w-20 h-20 rounded-2xl bg-gradient-to-br from-yellow-100 to-yellow-200 flex items-center justify-center mb-6">
                        <i class="fas fa-seedling text-yellow-600 text-3xl"></i>
                    </div>
                    <h3 class="text-2xl font-bold text-gray-900 mb-4 font-heading"
