<script>
  import { onMount, onDestroy } from "svelte";
  import { gsap } from "gsap";

  import Carousel from "./Carousel.svelte";
  import { contactModalState } from "./modalStore.js";
  import FeatureGrid from "./FeatureGrid.svelte";
  import RobloxPlayground from "./RobloxPlayground.svelte";

  const features = [
    {
      icon: "fas fa-globe",
      title: "Locais, Ambientes e Eventos",
      shortDesc: "Traga o mundo real para o metaverso.",
      longDesc:
        "Criamos as melhores réplicas de locais reais e organizamos eventos virtuais imersivos.",
      images: ["/images/roblox_banner1.jpg", "/images/roblox_banner2.jpg"],
    },
    {
      icon: "fas fa-gamepad",
      title: "Jogos",
      shortDesc: "Obbys, Tycoons e RPGs viciantes.",
      longDesc:
        "Desenvolvemos jogos engajadores desenhados para máxima retenção e monetização no Roblox.",
      images: ["/images/roblox_banner2.jpg"],
    },
    {
      icon: "fas fa-chart-bar",
      title: "Métricas",
      shortDesc: "Dados precisos de visitas e retenção.",
      longDesc:
        "Painéis analytics e insights sobre comportamento dos jogadores para maximizar o ROI na plataforma.",
      images: ["/images/roblox_banner1.jpg"],
    },
    {
      icon: "fas fa-users",
      title: "Comunidade",
      shortDesc: "Construa uma comunidade leal com UGC.",
      longDesc:
        "Crie e distribua itens UGC exclusivos da sua marca, aumentando o reconhecimento visual.",
      images: ["/images/bis_roblox.jpg", "/images/roblox_banner1.jpg"],
    },
  ];

  let carouselEl;
  let gridEl;
  let budgetBtnEl;

  const carouselSlides = [
    {
      type: "video",
      videoId: "6oxS0OHzmig",
      alt: "BIS & Roblox",
      label: "Assista a experiência BIS no Roblox!",
    },
    {
      type: "image",
      src: "/images/roblox_banner1.jpg",
      alt: "Roblox Banner",
      label: "Eventos Especiais",
      link: "#",
    },
    {
      type: "image",
      src: "/images/roblox_banner2.jpg",
      alt: "Games",
      label: "Jogos e Experiências!",
      link: "#",
    },
    {
      type: "image",
      src: "/images/bis_roblox.jpg",
      alt: "Games",
      label: "MorumBIS: Evento no Roblox da BIS",
      link: "https://forbes.com.br/forbes-mkt/2025/08/bis-lanca-experiencia-imersiva-no-roblox-com-ambientacao-no-estadio-morumbis/",
    },
  ];

  onMount(() => {
    // Prevent body scrolling
    document.documentElement.style.overflow = "hidden";
    document.body.style.overflow = "hidden";
    document.body.style.overflowX = "hidden";
    document.body.style.overscrollBehavior = "none";

      // --- DOM Animations ---
    // Animate title
    gsap.from(".game-title", {
      duration: 1,
      y: -50,
      opacity: 0,
      ease: "power3.out",
    });

    // Animate video container
    gsap.from(".video-container", {
      duration: 1.2,
      x: -100,
      opacity: 0,
      ease: "power3.out",
      delay: 0.3,
    });

    // Animate character image
    gsap.from(".character-image", {
      duration: 1,
      x: -100,
      opacity: 0,
      ease: "power3.out",
      delay: 0.5,
    });

    // Animate dance GIF
    gsap.from(".dance-gif", {
      duration: 1,
      x: 100,
      opacity: 0,
      ease: "power3.out",
      delay: 0.7,
    });

    // Animate description
    gsap.from(".game-description", {
      duration: 1,
      y: 30,
      opacity: 0,
      ease: "power3.out",
      delay: 0.6,
    });

    // Animate features with fromTo to prevent flickering
    gsap.fromTo(
      ".feature-item",
      {
        x: 50,
        opacity: 0,
      },
      {
        duration: 0.8,
        x: 0,
        opacity: 1,
        ease: "power3.out",
        stagger: 0.2,
        delay: 0.9,
      },
    );

    // Floating animation for images
    gsap.to(".floating-image", {
      duration: 3,
      y: "+=10",
      ease: "power2.inOut",
      yoyo: true,
      repeat: -1,
    });

    // Floating animation for character
    gsap.to(".character-image", {
      duration: 3,
      y: "+=10",
      ease: "power2.inOut",
      yoyo: true,
      repeat: -1,
    });

    // Floating animation for dance GIF
    gsap.to(".dance-gif", {
      duration: 4,
      y: "+=15",
      ease: "power2.inOut",
      yoyo: true,
      repeat: -1,
      delay: 0.5,
    });

    // Subtle rotation animation for dance GIF
    gsap.to(".dance-gif img", {
      duration: 6,
      rotation: 5,
      ease: "power2.inOut",
      yoyo: true,
      repeat: -1,
    });

    return () => {
      document.documentElement.style.overflow = "";
      document.body.style.overflow = "";
      document.body.style.overflowX = "";
      document.body.style.overscrollBehavior = "";
    };
  });
</script>


<main
  class="fixed inset-0 bg-gradient-to-br from-slate-900 via-orange-900 to-slate-900 text-white overflow-hidden pt-20 lg:pt-24 flex flex-col"
>
  <div
    class="flex-1 min-h-0 overflow-y-auto overflow-x-hidden w-full p-3 md:p-4 lg:p-6 relative z-0 flex flex-col fab-safe-bottom fab-safe-right"
  >
    <div
      class="m-auto relative grid grid-cols-1 lg:grid-cols-2 gap-4 md:gap-6 lg:gap-8 xl:gap-12 items-center w-full max-w-7xl"
    >
      <!-- YouTube Video - First on mobile, left on desktop -->
      <div
        bind:this={carouselEl}
        class="video-container order-1 lg:order-1 lg:-translate-y-16"
        style="position:relative; z-index:10;"
      >
        <div class="relative">
          <div
            class="absolute -inset-2 md:-inset-4 bg-gradient-to-r from-orange-500 to-red-600 rounded-2xl blur-lg opacity-30"
          ></div>
          <div
            class="relative bg-black rounded-2xl overflow-hidden shadow-2xl w-full aspect-video max-h-[20vh] lg:max-h-[30vh]"
          >
            <Carousel slides={carouselSlides} />
          </div>
        </div>
      </div>

      <!-- Roblox Character -->
      <div
        class="character-image absolute left-0 -translate-x-24 top-0 bottom-0 w-48 lg:w-auto lg:-translate-x-48 lg:top-0"
      >
        <img
          src="/images/roblox_skin1.webp"
          alt="Roblox Character"
          class="h-full w-full object-contain"
        />
      </div>

      <!-- Roblox Dance GIF -->
      <div
        class="dance-gif absolute right-0 translate-x-0 top-20 bottom-0 w-48 lg:w-auto lg:translate-x-16 lg:top-0 lg:right-0 pointer-events-none"
      >
        <div
          class="relative h-full flex items-center justify-center scale-[0.2] lg:scale-[0.2] lg:origin-right origin-center"
        >
          <img
            src="/images/roblox-dance.webp"
            alt="Roblox Dance Animation"
            class="h-full w-full object-contain drop-shadow-2xl"
          />
        </div>
      </div>

      <!-- Game Content - Second on mobile, right on desktop -->
      <div
        bind:this={gridEl}
        class="order-2 lg:order-2 flex flex-col justify-between lg:justify-center h-full min-h-0 py-2 lg:py-0 text-center lg:text-left overflow-visible lg:translate-y-16"
        style="position:relative; z-index:30;"
      >
        <!-- Game Title -->
        <div class="game-title shrink-0 mb-1 lg:mb-4">
          <img
            src="/images/roblox_logo.png"
            alt="Roblox Logo"
            class="h-6 sm:h-10 md:h-14 lg:h-20 xl:h-24 mb-1 mx-auto lg:mx-0 object-contain"
          />
          <div
            class="w-12 md:w-16 lg:w-24 h-0.5 md:h-0.5 lg:h-1 bg-gradient-to-r from-orange-500 to-red-500 rounded-full mx-auto lg:mx-0"
          ></div>
        </div>

        <div class="game-description shrink-0 mb-2 lg:mb-4">
          <h3
            class="text-[10px] xxs:text-xs sm:text-sm md:text-lg lg:text-xl font-semibold text-white mb-1 lg:mb-4 leading-tight"
          >
            Ajudamos você a conhecer e se conectar com seu público-alvo no
            Roblox com experiências únicas!
          </h3>
          <button
            bind:this={budgetBtnEl}
            class="px-3 py-1 md:px-6 md:py-2 bg-gradient-to-r from-orange-600 to-red-600 rounded-full font-bold text-[10px] md:text-base hover:scale-105 transition-transform shadow-lg hover:shadow-orange-500/50 mb-1"
            on:click={() =>
              contactModalState.update((s) => ({
                ...s,
                isOpen: true,
                title: "Roblox",
              }))}
          >
            FAZER ORÇAMENTO
          </button>
        </div>

        <!-- Game Features -->
        <div class="shrink min-h-0 w-full bg-transparent z-10 relative">
          <FeatureGrid
            {features}
            hoverBgClass="hover:bg-[#0f172a] focus:bg-[#0f172a]"
            gapClass="gap-2 md:gap-3"
          />
        </div>

        <!-- Floating Images -->
        <div class="relative hidden sm:block">
          <div
            class="floating-image absolute -top-8 -right-8 w-16 h-16 bg-gradient-to-br from-orange-400 to-red-600 opacity-60"
          ></div>
          <div
            class="floating-image absolute -bottom-4 -left-4 w-12 h-12 bg-gradient-to-br from-red-400 to-orange-600 opacity-40"
          ></div>
        </div>
      </div>
    </div>
  </div>
  <RobloxPlayground fullscreen pageMode bottomLimitEl={budgetBtnEl} />
</main>

<style>
  /* Custom scrollbar for webkit browsers */
  ::-webkit-scrollbar {
    width: 8px;
  }

  ::-webkit-scrollbar-track {
    background: rgba(255, 255, 255, 0.1);
  }

  ::-webkit-scrollbar-thumb {
    background: rgba(255, 255, 255, 0.3);
    border-radius: 4px;
  }

  ::-webkit-scrollbar-thumb:hover {
    background: rgba(255, 255, 255, 0.5);
  }
</style>
