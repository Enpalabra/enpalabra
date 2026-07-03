<!DOCTYPE html>
<html lang="am" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ENpalabra - The Ultimate Gaming Hub & Live DStv Football Stadium</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@400;700;900&family=Noto+Sans+Ethiopic:wght@400;700;900&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Fira Sans', 'Noto Sans Ethiopic', 'sans-serif'],
                    },
                    colors: {
                        darkBg: '#040508',
                        neonGreen: '#00e676',
                        electricGold: '#ffb000',
                        stadiumGreen: '#00c853',
                        deepBlue: '#0d1117',
                    },
                    boxShadow: {
                        'neon-green': '0 0 20px #00e676, 0 0 40px rgba(0, 230, 118, 0.4)',
                        'neon-gold': '0 0 20px #ffb000, 0 0 40px rgba(255, 176, 0, 0.4)',
                    }
                }
            }
        }
    </script>
    
    <style>
        .bg-grid {
            background-size: 50px 50px;
            background-image: 
                linear-gradient(to right, rgba(0, 230, 118, 0.02) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(0, 230, 118, 0.02) 1px, transparent 1px);
        }
        .tilt-card {
            transition: transform 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275), box-shadow 0.4s ease;
        }
        .tilt-card:hover {
            transform: translateY(-10px) scale(1.01);
        }
        .lang-dropdown { display: none; }
        .lang-dropdown.show { display: block; }
        .glow-logo {
            text-shadow: 0 0 10px #00e676, 0 0 20px rgba(0, 230, 118, 0.6);
        }
    </style>
</head>
<body class="bg-darkBg text-white font-sans overflow-x-hidden bg-grid">

    <header class="fixed top-0 left-0 w-full z-50 bg-black/90 backdrop-blur-lg border-b border-gray-900/60 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-24 flex items-center justify-between">
            
            <a href="#" class="flex items-center space-x-3 group">
                <div class="w-12 h-12 rounded-xl bg-gradient-to-br from-neonGreen to-electricGold p-0.5 flex items-center justify-center shadow-neon-green group-hover:rotate-6 transition-all duration-300">
                    <div class="w-full h-full bg-darkBg rounded-[10px] flex items-center justify-center">
                        <i class="fa-solid fa-stadium text-neonGreen text-xl group-hover:text-electricGold transition-colors"></i>
                    </div>
                </div>
                <div class="flex flex-col">
                    <span class="text-2xl font-black tracking-widest text-transparent bg-clip-text bg-gradient-to-r from-neonGreen via-white to-electricGold uppercase glow-logo">
                        ENpalabra
                    </span>
                    <span class="text-[9px] font-black tracking-widest text-gray-400 uppercase -mt-1 flex items-center gap-1">
                        <i class="fa-solid fa-circle text-neonGreen text-[6px] animate-pulse"></i> STADIUM & GAME HUB
                    </span>
                </div>
            </a>

            <nav class="hidden md:flex space-x-8 text-xs font-black uppercase tracking-widest">
                <a href="#hero" class="hover:text-neonGreen transition-all flex items-center gap-1.5 text-neonGreen">
                    <span class="lang-text" data-am="መነሻ" data-en="Home" data-fr="Accueil" data-no="Hjem">መነሻ</span>
                </a>
                <a href="#about-section" class="hover:text-neonGreen transition-all flex items-center gap-1.5">
                    <span class="lang-text" data-am="ስለ እኛ" data-en="About Us" data-fr="À Propos" data-no="Om Oss">ስለ እኛ</span>
                </a>
                <a href="#matchday" class="hover:text-electricGold transition-all flex items-center gap-1.5">
                    <span class="lang-text" data-am="የDStv ስታዲየም" data-en="DStv Stadium" data-fr="DStv Stade" data-no="DStv Stadion">የDStv ስታዲየም</span>
                </a>
                <a href="#lineup" class="hover:text-neonGreen transition-all flex items-center gap-1.5">
                    <span class="lang-text" data-am="የጌሚንግ ዞን" data-en="Gaming Zone" data-fr="Zone de Jeu" data-no="Spillsone">የጌሚንግ ዞን</span>
                </a>
                <a href="#pricing" class="hover:text-electricGold transition-all flex items-center gap-1.5">
                    <span class="lang-text" data-am="የዋጋ ዝርዝር" data-en="Pricing Menu" data-fr="Tarifs" data-no="Priser">የዋጋ ዝርዝር</span>
                </a>
                <a href="#calculator" class="hover:text-neonGreen transition-all flex items-center gap-1.5">
                    <span class="lang-text" data-am="ካልኩሌተር" data-en="Calculator" data-fr="Calculateur" data-no="Kalkulator">ካልኩሌተር</span>
                </a>
            </nav>

            <div class="flex items-center space-x-4">
                <div class="relative">
                    <button onclick="toggleLangDropdown()" class="bg-gray-900 border border-gray-800 hover:border-neonGreen px-3 py-2 rounded-xl text-xs font-black tracking-wider flex items-center gap-1.5 transition-all shadow-lg">
                        <i class="fa-solid fa-globe text-neonGreen text-sm"></i>
                        <span id="current-lang-label">አማርኛ</span>
                        <i class="fa-solid fa-chevron-down text-[10px] text-gray-500"></i>
                    </button>
                    <div id="lang-menu" class="lang-dropdown absolute right-0 mt-2 w-44 bg-gray-950 border border-gray-800 rounded-2xl p-1.5 shadow-2xl space-y-1 z-50">
                        <button onclick="changeLanguage('am', 'አማርኛ')" class="w-full text-left px-3 py-2.5 text-xs font-bold hover:bg-neonGreen/10 hover:text-neonGreen rounded-xl transition-all">አማርኛ (AM)</button>
                        <button onclick="changeLanguage('en', 'English')" class="w-full text-left px-3 py-2.5 text-xs font-bold hover:bg-neonGreen/10 hover:text-neonGreen rounded-xl transition-all">English (EN)</button>
                        <button onclick="changeLanguage('fr', 'Français')" class="w-full text-left px-3 py-2.5 text-xs font-bold hover:bg-neonGreen/10 hover:text-neonGreen rounded-xl transition-all">Français (FR)</button>
                        <button onclick="changeLanguage('no', 'Norsk')" class="w-full text-left px-3 py-2.5 text-xs font-bold hover:bg-neonGreen/10 hover:text-neonGreen rounded-xl transition-all">Norsk (NO)</button>
                    </div>
                </div>

                <a href="https://t.me/enpalabra" target="_blank" class="hidden sm:inline-flex items-center gap-2 bg-gradient-to-r from-neonGreen to-electricGold hover:scale-105 px-5 py-2.5 rounded-xl font-black text-xs uppercase tracking-widest text-black shadow-neon-green transition-all duration-300">
                    <i class="fa-brands fa-telegram text-base"></i>
                    <span class="lang-text" data-am="ቴሌግራም" data-en="TELEGRAM" data-fr="TELEGRAM" data-no="TELEGRAM">ቴሌግራም</span>
                </a>
            </div>
        </div>
    </header>

    <section id="hero" class="relative min-h-screen flex items-center justify-center pt-24 overflow-hidden bg-cover bg-center" style="background-image: linear-gradient(to bottom, rgba(4,5,8,0.75), rgba(4,5,8,0.95)), url('https://images.unsplash.com/photo-1542751371-adc38448a05e?auto=format&fit=crop&w=1920&q=80');">
        <div class="absolute top-1/4 left-0 w-96 h-96 bg-neonGreen/10 rounded-full filter blur-[150px] pointer-events-none"></div>
        <div class="absolute bottom-1/4 right-0 w-96 h-96 bg-electricGold/5 rounded-full filter blur-[150px] pointer-events-none"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full grid grid-cols-1 lg:grid-cols-12 gap-12 items-center relative z-10 py-12">
            <div class="lg:col-span-7 space-y-6 text-left">
                <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full border border-neonGreen/30 bg-neonGreen/5 text-neonGreen text-xs uppercase font-black tracking-widest animate-pulse">
                    <i class="fa-solid fa-bolt"></i>
                    <span class="lang-text" data-am="በበቃሉ አስራት የተመሰረተ ምርጥ የመዝናኛ ማዕከል" data-en="Founded by Bekalu Asrat - Ultimate Base" data-fr="Fondé par Bekalu Asrat" data-no="Grunnlagt av Bekalu Asrat">በበቃሉ አስራት የተመሰረተ ምርጥ የመዝናኛ ማዕከል</span>
                </div>
                
                <h1 class="text-4xl sm:text-7xl font-black tracking-tight leading-none uppercase">
                    PLAYSTATION & <br>
                    <span class="text-transparent bg-clip-text bg-gradient-to-r from-neonGreen via-white to-electricGold drop-shadow-md">LIVE DSTV</span> <br>
                    FOOTBALL STADIUM.
                </h1>
                
                <p class="text-gray-400 text-lg sm:text-xl leading-relaxed max-w-2xl font-normal">
                    <span class="lang-text"
                          data-am="በከተማችን ምርጥ በሆኑ ስክሪኖች ፕሌይስቴሽን ይጫወቱ ወይም የ DStv የቀጥታ እግር ኳስ ግጥሚያዎችን ከሌሎች አፍቃሪ ደጋፊዎች ጋር በጋራ በደመቀ ሁኔታ ይከታተሉ!"
                          data-en="Play cutting-edge PlayStation 5 consoles or experience breathtaking Live DStv football matches in a massive stadium fan lounge!"
                          data-fr="Jouez sur PlayStation 5 ou vivez des matchs de football en direct sur DStv dans un salon de supporters géant !"
                          data-no="Spill på PlayStation 5 eller opplev spennende Live DStv fotballkamper i en enorm supportersalong!">
                          በከተማችን ምርጥ በሆኑ ስክሪኖች ፕሌይስቴሽን ይጫወቱ ወይም የ DStv የቀጥታ እግር ኳስ ግጥሚያዎችን ከሌሎች አፍቃሪ ደጋፊዎች ጋር በጋራ በደመቀ ሁኔታ ይከታተሉ!
                    </span>
                </p>

                <div class="p-5 rounded-2xl bg-gray-900/80 border border-gray-800 flex flex-col sm:flex-row sm:items-center justify-between gap-4 max-w-xl">
                    <div class="flex items-center gap-3.5">
                        <span class="relative flex h-4 w-4">
                            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-neonGreen opacity-75"></span>
                            <span class="relative inline-flex rounded-full h-4 w-4 bg-neonGreen"></span>
                        </span>
                        <div>
                            <p class="text-[10px] text-gray-500 font-black uppercase tracking-widest">CURRENT LOUNGE STATUS</p>
                            <h4 class="text-sm font-black text-white uppercase tracking-wide">
                                <span class="lang-text" data-am="ክፍት ነው፡ መቀመጫዎችና ኮንሶሎች ዝግጁ ናቸው" data-en="OPEN: Stations & Seats Available" data-fr="OUVERT: Places & Stations Disponibles" data-no="ÅPEN: Seter og Stasjoner Ledig">ክፍት ነው፡ መቀመጫዎችና ኮንሶሎች ዝግጁ ናቸው</span>
                            </h4>
                        </div>
                    </div>
                    <a href="tel:0990965020" class="px-4 py-2 bg-gray-950 border border-gray-800 hover:border-neonGreen text-neonGreen font-black text-xs rounded-xl uppercase tracking-widest flex items-center justify-center gap-2 transition-all">
                        <span class="lang-text" data-am="አሁኑኑ ቦታ ያስይዙ" data-en="BOOK SEAT" data-fr="RÉSERVER" data-no="BESTILL SETE">አሁኑኑ ቦታ ያስይዙ</span>
                        <i class="fa-solid fa-phone-flip text-[10px]"></i>
                    </a>
                </div>

                <div class="flex flex-wrap gap-4 pt-2">
                    <a href="#matchday" class="px-8 py-4 rounded-xl bg-gradient-to-r from-neonGreen to-stadiumGreen text-black font-black uppercase text-xs tracking-widest hover:scale-105 shadow-neon-green transition-all">
                        <span class="lang-text" data-am="የዛሬ ጨዋታዎችን እይ" data-en="VIEW MATCH SCHEDULES" data-fr="VOIR LES MATCHS" data-no="SE KAMPPROGRAM">የዛሬ ጨዋታዎችን እይ</span>
                    </a>
                    <a href="#pricing" class="px-8 py-4 rounded-xl bg-gray-900 border border-gray-800 text-white font-black uppercase text-xs tracking-widest hover:border-electricGold transition-all">
                        <span class="lang-text" data-am="የዋጋ ዝርዝር" data-en="PRICING MENU" data-fr="MENU DES TARIFS" data-no="PRISOVERSIKT">የዋጋ ዝርዝር</span>
                    </a>
                </div>
            </div>

            <div class="lg:col-span-5 flex justify-center py-6">
                <div class="w-full max-w-[400px] bg-gradient-to-b from-gray-900 to-black border-2 border-electricGold rounded-3xl p-5 shadow-neon-gold relative overflow-hidden group tilt-card">
                    <div class="absolute inset-0 bg-cover bg-center opacity-30 group-hover:scale-105 transition-transform duration-700" style="background-image: url('https://images.unsplash.com/photo-1508098682722-e99c43a406b2?auto=format&fit=crop&w=500&q=80');"></div>
                    
                    <div class="relative z-10 h-full flex flex-col justify-between space-y-12">
                        <div class="flex justify-between items-start">
                            <span class="bg-electricGold text-black font-black text-[9px] tracking-widest uppercase px-2.5 py-1 rounded-md shadow-md">DSTV STADIUM VIEW</span>
                            <div class="w-9 h-9 rounded-full bg-black/60 flex items-center justify-center border border-gray-800"><i class="fa-solid fa-tv text-electricGold text-sm"></i></div>
                        </div>

                        <div class="space-y-3">
                            <h3 class="text-3xl font-black tracking-tight leading-none text-white uppercase">FEEL THE <br><span class="text-electricGold">STADIUM VIBE!</span></h3>
                            <p class="text-xs text-gray-400 font-bold leading-relaxed">
                                <span class="lang-text" 
                                      data-am="ታላላቅ የሊግ ጨዋታዎችን በቀጥታ በDStv በትልልቅ ስክሪኖች፣ በደመቀ ድምፅና በምቹ ወንበሮች ይከታተሉ!" 
                                      data-en="Watch Live HD Matchdays on the Biggest Screens with professional atmospheric acoustics and premium lounge comfort!"
                                      data-fr="Regardez les grands matchs en direct HD sur des écrans géants avec un son immersif !"
                                      data-no="Se direktesendte HD-kamper på storskjermer med fantastisk stadionlyd !">
                                      ታላላቅ የሊግ ጨዋታዎችን በቀጥታ በDStv በትልልቅ ስክሪኖች፣ በደመቀ ድምፅና በምቹ ወንበሮች ይከታተሉ!
                                </span>
                            </p>
                        </div>

                        <div class="border-t border-gray-800/80 pt-4 flex items-center justify-between">
                            <div>
                                <p class="text-[9px] text-gray-500 font-black uppercase tracking-widest">UNBEATABLE HOOK PRICE</p>
                                <span class="text-2xl font-black text-white font-mono">15 <span class="text-xs font-sans text-electricGold">BIRR / MATCH</span></span>
                            </div>
                            <span class="text-[10px] bg-neonGreen/10 text-neonGreen border border-neonGreen/20 font-black px-2.5 py-1 rounded-lg uppercase tracking-wider">JUST 15 BIRR</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="about-section" class="py-24 relative border-t border-gray-950 bg-gray-950/20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            
            <div class="relative group rounded-3xl overflow-hidden border border-gray-900 shadow-2xl">
                <div class="absolute inset-0 bg-gradient-to-t from-black via-black/20 to-transparent z-10"></div>
                <img src="https://images.unsplash.com/photo-1511512578047-dfb367046420?auto=format&fit=crop&w=800&q=80" alt="Premium Lounge Setup Inside View" class="w-full h-80 lg:h-[420px] object-cover group-hover:scale-105 transition-transform duration-700">
                <div class="absolute bottom-6 left-6 z-20 space-y-1">
                    <span class="text-xs font-black text-neonGreen uppercase tracking-widest">WOLAITA SODO PREMISES</span>
                    <h3 class="text-xl font-black uppercase text-white">THE ULTIMATE DESTINATION</h3>
                </div>
            </div>

            <div class="space-y-6">
                <div class="h-1.5 w-16 bg-gradient-to-r from-neonGreen to-electricGold rounded-full"></div>
                <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight">
                    <span class="lang-text" data-am="ስለ ማዕከላችን ታሪክ" data-en="ABOUT OUR HUB ORIGIN" data-fr="À PROPOS DE NOTRE HUB" data-no="OM VÅR HUB">ስለ ማዕከላችን ታሪክ</span>
                </h2>
                <p class="text-gray-400 text-base sm:text-lg leading-relaxed font-normal">
                    <span class="lang-text"
                          data-am="ENpalabra የተመሰረተው በወላይታ ሶዶ ከተማ ለሚገኙ ወጣቶች እና ለስፖርት አፍቃሪዎች ዘመናዊ፣ እጅግ ማራኪ እና ምቹ የመዝናኛ መድረክን ለመፍጠር ነው። ተጫዋቾች የምንጊዜም ተወዳጅ የፒኤስ5 ጌሞቻቸውን በቪአይፒ ደረጃ እንዲጫወቱ እንዲሁም የእግር ኳስ አፍቃሪዎች በደመቀ ድባብ ጨዋታዎችን እንዲከታተሉ አስተማማኝ መብራትና ፈጣን አገልግሎት አዘጋጅተናል።"
                          data-en="ENpalabra was architected to serve as the ultimate premium recreation base in Wolaita Sodo. We provide gamers with immersive PlayStation 5 setups while delivering football die-hards an unmatched live stadium viewing atmosphere powered by professional acoustics and uninterruptible solar/backup energy grids."
                          data-fr="ENpalabra a été conçu pour servir de base de loisirs haut de gamme à Wolaita Sodo. Nous offrons aux joueurs des configurations PlayStation 5 immersives tout en offrant aux fans de football une ambiance de visionnage en direct inégalée."
                          data-no="ENpalabra ble utviklet for å fungere som den ultimate premium rekreasjonsbasen i Wolaita Sodo. Vi gir spillere oppslukende PlayStation 5-oppsett, samtidig som vi leverer en uovertruffen atmosfære for fotballfans.">
                          ENpalabra የተመሰረተው በወላይታ ሶዶ ከተማ ለሚገኙ ወጣቶች እና ለስፖርት አፍቃሪዎች ዘመናዊ፣ እጅግ ማራኪ እና ምቹ የመዝናኛ መድረክን ለመፍጠር ነው። ተጫዋቾች የምንጊዜም ተወዳጅ የፒኤስ5 ጌሞቻቸውን በቪአይፒ ደረጃ እንዲጫወቱ እንዲሁም የእግር ኳስ አፍቃሪዎች በደመቀ ድባብ ጨዋታዎችን እንዲከታተሉ አስተማማኝ መብራትና ፈጣን አገልግሎት አዘጋጅተናል።
                    </span>
                </p>

                <div class="grid grid-cols-2 gap-4 pt-2">
                    <div class="p-4 rounded-xl bg-gray-900/40 border border-gray-800">
                        <i class="fa-solid fa-car-battery text-neonGreen text-xl mb-2"></i>
                        <h4 class="text-xs font-black uppercase tracking-wider text-white">100% BACKUP POWER</h4>
                        <p class="text-[11px] text-gray-500 mt-1">መብራት መቋረጥ የለም! አስተማማኝ ጀነሬተር አለን።</p>
                    </div>
                    <div class="p-4 rounded-xl bg-gray-900/40 border border-gray-800">
                        <i class="fa-solid fa-couch text-electricGold text-xl mb-2"></i>
                        <h4 class="text-xs font-black uppercase tracking-wider text-white">COZY SEATING</h4>
                        <p class="text-[11px] text-gray-500 mt-1">ምቹ ሶፋዎች ለሙሉ 90 ደቂቃ ጨዋታ።</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="matchday" class="py-24 relative bg-black/40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
                <span class="text-xs font-black text-electricGold uppercase tracking-widest bg-electricGold/10 border border-electricGold/20 px-3 py-1 rounded-md">LIVE REVENUE LOUNGE</span>
                <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight text-white">
                    <span class="lang-text" data-am="የDSTV እግር ኳስ የቀጥታ ስርጭት" data-en="LIVE DSTV FOOTBALL SCREENING" data-fr="DSTV FOOTBALL EN DIRECT" data-no="LIVE DSTV FOTBALL">የDSTV እግር ኳስ የቀጥታ ስርጭት</span>
                </h2>
                <div class="h-1.5 w-24 bg-electricGold mx-auto rounded-full"></div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
                <div class="lg:col-span-6 space-y-6">
                    <div class="space-y-2">
                        <h3 class="text-2xl font-black uppercase tracking-wider text-transparent bg-clip-text bg-gradient-to-r from-white to-electricGold">ለኳስ ወዳጆች የተዘጋጀ ልዩ ምቾት!</h3>
                        <p class="text-sm text-gray-400 leading-relaxed">
                            <span class="lang-text"
                                  data-am="የእንግሊዝ ፕሪሚየር ሊግ፣ ሻምፒዮንስ ሊግ፣ ላሊጋ እና ታላላቅ የዋንጫ ጨዋታዎችን ልክ በስታዲየም እንዳሉ ሆነው በትልቅ 4K ስክሪኖች እና ማራኪ ድምፅ ከሌሎች ደጋፊዎች ጋር በጋራ ይከታተሉ!"
                                  data-en="Don't watch massive derby games alone at home. Experience elite multi-screen high fidelity sports entertainment setups packed with pure stadium fan crowd adrenaline!"
                                  data-fr="Ne regardez pas les grands derbys seul chez vous. Vivez une expérience de divertissement sportif d'élite !"
                                  data-no="Ikke se store derbykamper alene hjemme. Opplev en fantastisk sportsopplevelse på storskjerm !">
                                  የእንግሊዝ ፕሪሚየር ሊግ፣ ሻምፒዮንስ ሊግ፣ ላሊጋ እና ታላላቅ የዋንጫ ጨዋታዎችን ልክ በስታዲየም እንዳሉ ሆነው በትልቅ 4K ስክሪኖች እና ማራኪ ድምፅ ከሌሎች ደጋፊዎች ጋር በጋራ ይከታተሉ!
                            </span>
                        </p>
                    </div>

                    <div class="space-y-3.5">
                        <div class="flex items-start gap-3.5">
                            <div class="w-6 h-6 rounded-md bg-electricGold/10 flex items-center justify-center border border-electricGold/20 text-electricGold mt-0.5"><i class="fa-solid fa-volume-high text-xs"></i></div>
                            <div>
                                <h4 class="text-sm font-black text-white uppercase tracking-wide">Stadium Atmospheric Acoustics</h4>
                                <p class="text-xs text-gray-500">የስታዲየሙን የእልልታ እና የደጋፊዎች ጩኸት እቤትዎ እንዳሉ የሚያደርግ አስደናቂ ድምፅ።</p>
                            </div>
                        </div>
                        <div class="flex items-start gap-3.5">
                            <div class="w-6 h-6 rounded-md bg-neonGreen/10 flex items-center justify-center border border-neonGreen/20 text-neonGreen mt-0.5"><i class="fa-solid fa-glass-water text-xs"></i></div>
                            <div>
                                <h4 class="text-sm font-black text-white uppercase tracking-wide">Refreshments & Snacks</h4>
                                <p class="text-xs text-gray-500">ጨዋታ እየተመለከቱ የሚቆረጥሙና የሚጠጡ ቀዝቃዛ መጠጦች በቅናሽ ዋጋ ይቀርባሉ።</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="lg:col-span-6 grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="p-4 bg-gray-900 border border-gray-800 rounded-2xl space-y-4">
                        <img src="https://images.unsplash.com/photo-1574629810360-7efbbe195018?auto=format&fit=crop&w=500&q=80" alt="Football Live Pitch Display" class="w-full h-36 object-cover rounded-xl">
                        <div class="flex justify-between items-center text-xs font-black">
                            <span class="text-electricGold">PREMIER LEAGUE</span>
                            <span class="font-mono text-white">15 BIRR</span>
                        </div>
                    </div>
                    <div class="p-4 bg-gray-900 border border-gray-800 rounded-2xl space-y-4">
                        <img src="https://images.unsplash.com/photo-1543351611-58f69d7c1781?auto=format&fit=crop&w=500&q=80" alt="Fans Cheering Inside Lounge" class="w-full h-36 object-cover rounded-xl">
                        <div class="flex justify-between items-center text-xs font-black">
                            <span class="text-neonGreen">CHAMPIONS LEAGUE</span>
                            <span class="font-mono text-white">15 BIRR</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="lineup" class="py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <span class="text-xs font-black text-neonGreen uppercase tracking-widest bg-neonGreen/10 border border-neonGreen/20 px-3 py-1 rounded-md">CORE MULTI-CATEGORY HUBS</span>
            <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight text-white">
                <span class="lang-text" data-am="የእኛ የጌሚንግና የመዝናኛ ዞኖች" data-en="EXPLORE OUR ENTERTAINMENT ZONES" data-fr="NOS COMPARTIMENTS" data-no="VÅRE SPILLESUNER">የእኛ የጌሚንግና የመዝናኛ ዞኖች</span>
            </h2>
            <div class="h-1.5 w-24 bg-neonGreen mx-auto rounded-full"></div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-gray-900/50 border border-electricGold/30 hover:border-electricGold rounded-2xl overflow-hidden flex flex-col justify-between tilt-card shadow-lg">
                <img src="https://images.unsplash.com/photo-1508098682722-e99c43a406b2?auto=format&fit=crop&w=600&q=80" alt="Live Match Crowds" class="w-full h-48 object-cover">
                <div class="p-6 space-y-3">
                    <div class="flex justify-between items-center">
                        <span class="text-[10px] bg-electricGold/10 text-electricGold border border-electricGold/20 font-black px-2 py-0.5 rounded uppercase">LIVE SPORT</span>
                        <i class="fa-solid fa-satellite-dish text-electricGold"></i>
                    </div>
                    <h3 class="text-2xl font-black uppercase text-white">DStv Live Football</h3>
                    <p class="text-gray-400 text-sm leading-relaxed">
                        የእንግሊዝ ፕሪሚየር ሊግ እና ሻምፒዮንስ ሊግ ጨዋታዎችን ከሌሎች ደጋፊዎች ጋር በጋራ በደመቀ ሁኔታ ይከታተሉ! በጨዋታ 15 ብር ብቻ።
                    </p>
                </div>
                <div class="p-6 border-t border-gray-800 bg-black/40 text-right font-mono font-black text-electricGold text-sm">15 BIRR / FULL MATCH</div>
            </div>

            <div class="bg-gray-900/50 border border-neonGreen/20 hover:border-neonGreen rounded-2xl overflow-hidden flex flex-col justify-between tilt-card shadow-lg">
                <img src="https://images.unsplash.com/photo-1606144042614-b2417e99c4e3?auto=format&fit=crop&w=600&q=80" alt="PlayStation Controls" class="w-full h-48 object-cover">
                <div class="p-6 space-y-3">
                    <div class="flex justify-between items-center">
                        <span class="text-[10px] bg-neonGreen/10 text-neonGreen border border-neonGreen/20 font-black px-2 py-0.5 rounded uppercase">NEXT-GEN SOCCER</span>
                        <i class="fa-solid fa-gamepad text-neonGreen"></i>
                    </div>
                    <h3 class="text-2xl font-black uppercase text-white">EA Sports FC (FIFA)</h3>
                    <p class="text-gray-400 text-sm leading-relaxed">
                        የእግር ኳስን ጥበብ የመጨረሻው ትውልድ በሆነው አስደናቂ ግራፊክስ እና ምቹ በሆኑ የቪአይፒ ኮንሶሎች በጋራ ይወዳደሩ።
                    </p>
                </div>
                <div class="p-6 border-t border-gray-800 bg-black/40 text-right font-mono font-black text-neonGreen text-sm">10 BIRR / FULL GAME</div>
            </div>

            <div class="bg-gray-900/50 border border-cyan-500/20 hover:border-cyan-500 rounded-2xl overflow-hidden flex flex-col justify-between tilt-card shadow-lg">
                <img src="https://images.unsplash.com/photo-1551103782-8ab07afd45c1?auto=format&fit=crop&w=600&q=80" alt="Action Virtual World" class="w-full h-48 object-cover">
                <div class="p-6 space-y-3">
                    <div class="flex justify-between items-center">
                        <span class="text-[10px] bg-cyan-500/10 text-cyan-400 border border-cyan-500/20 font-black px-2 py-0.5 rounded uppercase">SANDBOX</span>
                        <i class="fa-solid fa-car text-cyan-400"></i>
                    </div>
                    <h3 class="text-2xl font-black uppercase text-white">GTA V Arcade</h3>
                    <p class="text-gray-400 text-sm leading-relaxed">
                        የሎስ ሳንቶስን አሸናፊነት ለመጎናጸፍ የሚደረጉ አስደናቂ ጀብዱዎችን እጅግ ፈጣን በሆነው የPS5 4K ስክሪን ይለማመዱ።
                    </p>
                </div>
                <div class="p-6 border-t border-gray-800 bg-black/40 text-right font-mono font-black text-cyan-400 text-sm">10 BIRR / 10 MINUTES</div>
            </div>
        </div>
    </section>

    <section id="pricing" class="py-24 relative bg-gray-950/40">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
            <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
                <span class="text-xs font-black text-electricGold uppercase tracking-widest">TRANSPARENT VALUE MENU</span>
                <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight text-white">
                    <span class="lang-text" data-am="ግልጽ የሰዓትና የዋጋ ዝርዝር" data-en="TRANSPARENT PRICING MATRIX" data-fr="MENU DES TARIFS" data-no="PRISOVERSIKT">ግልጽ የሰዓትና የዋጋ ዝርዝር</span>
                </h2>
                <div class="h-1.5 w-24 bg-gradient-to-r from-neonGreen to-electricGold mx-auto rounded-full"></div>
            </div>

            <div class="bg-gray-900 border border-gray-800 rounded-3xl overflow-hidden divide-y divide-gray-800/60 shadow-2xl">
                <div class="p-6 sm:p-8 flex flex-col sm:flex-row justify-between sm:items-center gap-4 bg-gradient-to-r from-electricGold/5 to-transparent">
                    <div class="space-y-1">
                        <div class="flex items-center gap-2">
                            <h4 class="text-lg font-black uppercase tracking-wide text-white">DStv Live Football Screening</h4>
                            <span class="text-[9px] bg-electricGold text-black font-black px-2 py-0.5 rounded">POPULAR</span>
                        </div>
                        <p class="text-xs text-gray-500">90 Minutes Full Live Derby Match + Extra Time with Cinematic Acoustics.</p>
                    </div>
                    <div class="text-left sm:text-right">
                        <span class="text-2xl font-black text-electricGold font-mono">15 BIRR</span>
                        <p class="text-[10px] text-gray-500 uppercase tracking-widest font-black">PER PERSON / PER MATCH</p>
                    </div>
                </div>

                <div class="p-6 sm:p-8 flex flex-col sm:flex-row justify-between sm:items-center gap-4">
                    <div class="space-y-1">
                        <h4 class="text-lg font-black uppercase tracking-wide text-white">EA Sports FC / FIFA 26</h4>
                        <p class="text-xs text-gray-500">Full Multiplayer Competitive Session with 2 Wireless DualSense Controllers.</p>
                    </div>
                    <div class="text-left sm:text-right">
                        <span class="text-2xl font-black text-neonGreen font-mono">10 BIRR</span>
                        <p class="text-[10px] text-gray-500 uppercase tracking-widest font-black">PER FULL GAME MATCH</p>
                    </div>
                </div>

                <div class="p-6 sm:p-8 flex flex-col sm:flex-row justify-between sm:items-center gap-4">
                    <div class="space-y-1">
                        <h4 class="text-lg font-black uppercase tracking-wide text-white">GTA V Open-World Sandbox</h4>
                        <p class="text-xs text-gray-500">Ultra fidelity 4K high refresh rate campaign and open world exploration tracking.</p>
                    </div>
                    <div class="text-left sm:text-right">
                        <span class="text-2xl font-black text-cyan-400 font-mono">10 BIRR</span>
                        <p class="text-[10px] text-gray-500 uppercase tracking-widest font-black">EVERY 10 MINUTES RATE</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="calculator" class="py-24 max-w-4xl mx-auto px-4 sm:px-6">
        <div class="bg-gradient-to-b from-gray-900 to-deepBlue border border-neonGreen/30 rounded-3xl p-6 sm:p-10 space-y-8 shadow-neon-green relative overflow-hidden">
            <div class="text-center space-y-2">
                <h3 class="text-2xl sm:text-4xl font-black uppercase tracking-widest text-transparent bg-clip-text bg-gradient-to-r from-neonGreen to-electricGold">
                    <span class="lang-text" data-am="የዋጋ ማስያዣ ካልኩሌተር" data-en="INTERACTIVE CALCULATOR" data-fr="CALCULATEUR INTERACTIF" data-no="INTERAKTIV KALKULATOR">የዋጋ ማስያዣ ካልኩሌተር</span>
                </h3>
                <p class="text-xs text-gray-500 uppercase tracking-widest font-black">ደቂቃውን ወይም የሰውን ብዛት በማስገባት ሂሳብዎን አስቀድመው ያውቁ</p>
            </div>

            <div class="grid grid-cols-3 gap-2.5">
                <button onclick="toggleCalcService('dstv')" id="btn-calc-dstv" class="calc-tab-trigger p-4 rounded-xl border border-electricGold bg-electricGold/10 font-black text-xs uppercase tracking-wider text-white transition-all">DStv FOOTBALL</button>
                <button onclick="toggleCalcService('fifa')" id="btn-calc-fifa" class="calc-tab-trigger p-4 rounded-xl border border-gray-800 bg-gray-950 font-black text-xs uppercase tracking-wider text-gray-400 transition-all">EA SPORTS FC</button>
                <button onclick="toggleCalcService('gta')" id="btn-calc-gta" class="calc-tab-trigger p-4 rounded-xl border border-gray-800 bg-gray-950 font-black text-xs uppercase tracking-wider text-gray-400 transition-all">GTA 5 ARCADE</button>
            </div>

            <div id="wrapper-calc-dstv" class="space-y-4">
                <div class="flex justify-between items-center text-xs font-black uppercase text-gray-400 tracking-wider">
                    <span>Number of Persons attending (የሰዎች ብዛት)</span>
                    <span id="label-calc-dstv" class="text-electricGold font-mono text-lg font-black">1 Man</span>
                </div>
                <input type="range" id="slider-calc-dstv" min="1" max="30" value="1" oninput="executeCostCalculation()" class="w-full accent-electricGold bg-gray-950 h-2.5 rounded-lg cursor-pointer">
            </div>

            <div id="wrapper-calc-fifa" class="space-y-4 hidden">
                <div class="flex justify-between items-center text-xs font-black uppercase text-gray-400 tracking-wider">
                    <span>Number of Matches played (የጨዋታ ብዛት)</span>
                    <span id="label-calc-fifa" class="text-neonGreen font-mono text-lg font-black">1 Game</span>
                </div>
                <input type="range" id="slider-calc-fifa" min="1" max="15" value="1" oninput="executeCostCalculation()" class="w-full accent-neonGreen bg-gray-950 h-2.5 rounded-lg cursor-pointer">
            </div>

            <div id="wrapper-calc-gta" class="space-y-4 hidden">
                <div class="flex justify-between items-center text-xs font-black uppercase text-gray-400 tracking-wider">
                    <span>Duration Tracked in Minutes (የጨዋታ ደቂቃዎች)</span>
                    <span id="label-calc-gta" class="text-cyan-400 font-mono text-lg font-black">10 Mins</span>
                </div>
                <input type="range" id="slider-calc-gta" min="10" max="240" step="10" value="10" oninput="executeCostCalculation()" class="w-full accent-cyan-400 bg-gray-950 h-2.5 rounded-lg cursor-pointer">
            </div>

            <div class="p-6 rounded-2xl bg-gray-950 border border-gray-800 flex flex-col sm:flex-row justify-between sm:items-center gap-4">
                <div class="space-y-0.5">
                    <h5 id="calc-summary-label" class="text-xs font-black uppercase text-gray-400 tracking-widest">1 MAN DStv LOUNGE ENTRY</h5>
                    <p class="text-[11px] text-gray-600">Calculated value according to standard ENpalabra rate grids.</p>
                </div>
                <span id="calc-total-view" class="text-4xl font-mono font-black text-neonGreen">15 <span class="text-xl font-sans text-white">BIRR</span></span>
            </div>
        </div>
    </section>

    <section id="location" class="py-24 border-t border-gray-900 bg-black/40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6">
                <h2 class="text-3xl sm:text-5xl font-black uppercase tracking-tight text-transparent bg-clip-text bg-gradient-to-r from-neonGreen to-electricGold">
                    ADDRESS & LOUNGE HOURS
                </h2>
                
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="p-5 rounded-2xl bg-gray-900/40 border border-gray-800 flex items-start gap-4">
                        <i class="fa-solid fa-map-location-dot text-2xl text-neonGreen mt-0.5"></i>
                        <div>
                            <h4 class="text-sm font-black text-white uppercase tracking-wide">Location Base</h4>
                            <p class="text-xs text-gray-400 leading-relaxed mt-1">Near Abba Pascal School Area,<br>Wolaita Sodo, Ethiopia</p>
                        </div>
                    </div>
                    <div class="p-5 rounded-2xl bg-gray-900/40 border border-gray-800 flex items-start gap-4">
                        <i class="fa-solid fa-phone-volume text-2xl text-electricGold mt-0.5"></i>
                        <div>
                            <h4 class="text-sm font-black text-white uppercase tracking-wide">Lounge Hotline</h4>
                            <p class="text-xs font-black text-electricGold mt-1">0990965020</p>
                            <p class="text-[10px] text-gray-500">Call to confirm seats or check current derby match status.</p>
                        </div>
                    </div>
                </div>

                <div class="p-5 rounded-2xl bg-gray-900/40 border border-gray-800 flex items-center gap-4">
                    <i class="fa-solid fa-clock text-xl text-cyan-400"></i>
                    <div class="flex-1 flex justify-between items-center text-xs">
                        <span class="font-black text-gray-300 uppercase">Lounge Operational Hours</span>
                        <span class="font-mono text-white bg-black/60 px-3 py-1 rounded-md border border-gray-800">EVERYDAY: 8:00 AM - 11:00 PM</span>
                    </div>
                </div>
            </div>

            <div class="lg:col-span-5 rounded-3xl overflow-hidden border border-gray-800 shadow-2xl relative group">
                <img src="https://images.unsplash.com/photo-1511512578047-dfb367046420?auto=format&fit=crop&w=600&q=80" alt="Wolaita Sodo Base View" class="w-full h-56 object-cover group-hover:scale-105 transition-transform duration-500">
                <div class="absolute inset-0 bg-gradient-to-t from-black via-transparent to-transparent flex items-end p-5">
                    <span class="text-xs font-black bg-black/80 px-3 py-1.5 rounded-xl border border-neonGreen/30 text-neonGreen uppercase tracking-widest">WOLAITA SODO MAIN STATION BASE</span>
                </div>
            </div>

        </div>
    </section>

    <footer class="py-12 bg-black text-center text-[10px] text-gray-600 font-bold tracking-widest border-t border-gray-950">
        &copy; 2026 ENPALABRA INTERACTIVE STADIUM & PLAYSTATION ZONE. ARCHITECTED BY BEKALU ASRAT. ALL RIGHTS RESERVED.
    </footer>

    <script>
        let calcCurrentService = 'dstv';
        let activeLanguageCode = 'am';

        function toggleLangDropdown() {
            document.getElementById('lang-menu').classList.toggle('show');
        }

        function changeLanguage(langCode, labelText) {
            activeLanguageCode = langCode;
            document.getElementById('current-lang-label').innerText = labelText;
            document.getElementById('lang-menu').classList.remove('show');

            document.querySelectorAll('.lang-text').forEach(element => {
                if(element.getAttribute(`data-${langCode}`)) {
                    element.innerText = element.getAttribute(`data-${langCode}`);
                }
            });
            executeCostCalculation();
        }

        function toggleCalcService(type) {
            calcCurrentService = type;
            
            document.querySelectorAll('.calc-tab-trigger').forEach(btn => {
                btn.classList.remove('border-electricGold', 'bg-electricGold/10', 'border-neonGreen', 'bg-neonGreen/10', 'border-cyan-400', 'bg-cyan-400/10', 'text-white');
                btn.classList.add('border-gray-800', 'bg-gray-950', 'text-gray-400');
            });

            document.getElementById('wrapper-calc-dstv').classList.add('hidden');
            document.getElementById('wrapper-calc-fifa').classList.add('hidden');
            document.getElementById('wrapper-calc-gta').classList.add('hidden');

            const selectedBtn = document.getElementById(`btn-calc-${type}`);
            selectedBtn.classList.remove('border-gray-800', 'bg-gray-950', 'text-gray-400');
            selectedBtn.classList.add('text-white');

            if(type === 'dstv') {
                selectedBtn.classList.add('border-electricGold', 'bg-electricGold/10');
                document.getElementById('wrapper-calc-dstv').classList.remove('hidden');
            } else if(type === 'fifa') {
                selectedBtn.classList.add('border-neonGreen', 'bg-neonGreen/10');
                document.getElementById('wrapper-calc-fifa').classList.remove('hidden');
            } else if(type === 'gta') {
                selectedBtn.classList.add('border-cyan-400', 'bg-cyan-400/10');
                document.getElementById('wrapper-calc-gta').classList.remove('hidden');
            }
            executeCostCalculation();
        }

        function executeCostCalculation() {
            let runningTotal = 0;
            let summaryTextString = '';

            if(calcCurrentService === 'dstv') {
                const countValue = parseInt(document.getElementById('slider-calc-dstv').value);
                runningTotal = countValue * 15; // 15 Birr per person configuration
                document.getElementById('label-calc-dstv').innerText = `${countValue} ${countValue === 1 ? 'Man' : 'Men'}`;
                
                if(activeLanguageCode === 'am') summaryTextString = `${countValue} ሰው በDStv እግር ኳስ ዞን`;
                else if(activeLanguageCode === 'fr') summaryTextString = `${countValue} Personne(s) - Foot Live DStv`;
                else if(activeLanguageCode === 'no') summaryTextString = `${countValue} Person(er) - DStv Live Fotball`;
                else summaryTextString = `${countValue} Persons DStv Live Lounge`;

            } else if(calcCurrentService === 'fifa') {
                const gameCount = parseInt(document.getElementById('slider-calc-fifa').value);
                runningTotal = gameCount * 10; // 10 Birr per match 
                document.getElementById('label-calc-fifa').innerText = `${gameCount} ${gameCount === 1 ? 'Game' : 'Games'}`;
                
                if(activeLanguageCode === 'am') summaryTextString = `${gameCount} ግጥሚያ በ EA Sports FC`;
                else if(activeLanguageCode === 'fr') summaryTextString = `${gameCount} Match(s) de EA Sports FC`;
                else if(activeLanguageCode === 'no') summaryTextString = `${gameCount} Kamp(er) med EA Sports FC`;
                else summaryTextString = `${gameCount} Match Sessions EA FC`;

            } else if(calcCurrentService === 'gta') {
                const trackedMinutes = parseInt(document.getElementById('slider-calc-gta').value);
                runningTotal = (trackedMinutes / 10) * 10; // 10 Birr per 10 minutes tracking
                document.getElementById('label-calc-gta').innerText = `${trackedMinutes} Mins`;
                
                if(activeLanguageCode === 'am') summaryTextString = `GTA V - ${trackedMinutes} ደቂቃዎች የጨዋታ ጊዜ`;
                else if(activeLanguageCode === 'fr') summaryTextString = `GTA V - ${trackedMinutes} Minutes de Session`;
                else if(activeLanguageCode === 'no') summaryTextString = `GTA V - ${trackedMinutes} Minutter Spilletid`;
                else summaryTextString = `GTA V Sandbox - ${trackedMinutes} Mins Session`;
            }

            document.getElementById('calc-summary-label').innerText = summaryTextString;
            document.getElementById('calc-total-view').innerHTML = `${runningTotal} <span class="text-xl font-sans text-white">BIRR</span>`;
        }

        window.onclick = function(event) {
            if (!event.target.matches('button') && !event.target.closest('button')) {
                document.getElementById('lang-menu').classList.remove('show');
            }
        }
    </script>
</body>
</html>
