<script>
    import { page } from "$app/stores";
    import { portfolioModalState, contactModalState } from "$lib/modalStore.js";
    import { onMount } from "svelte";
    import { whatsappComVisitante } from "$lib/rastroSga.js";

    // Reactive pathname
    $: pathname = $page.url.pathname;
    // WhatsApp = Link Rastreável do SGA Ctrl+B (conversa cai no Atendimento com a origem).
    let montado = false;
    onMount(() => (montado = true));
    $: zapAntigo = $page.data.tenant?.whatsapp ? `https://wa.me/${$page.data.tenant.whatsapp.replace(/\D/g, '')}` : ($page.data.tenant?.phone ? `https://wa.me/${$page.data.tenant.phone.replace(/\D/g, '')}` : "https://wa.me/5565981003557");
    $: zap = montado ? whatsappComVisitante($page.data.sga, zapAntigo) : ($page.data.sga?.whatsapp || zapAntigo);
    $: isJogosPage = pathname === "/jogos" || pathname === "/jogos/";
</script>

<!-- If we are on Jogos Page, the FABs should be top-right, right below the config button (which is top-40) -->
{#if isJogosPage}
    <a
        href={zap}
        target="_blank"
        rel="noopener noreferrer"
        class="fixed top-56 right-4 z-[99] p-3 rounded-full glass-panel text-white hover:bg-white/20 transition-all active:scale-95 shadow-lg hover:shadow-green-500/50"
        aria-label="Falar no WhatsApp"
        title="Falar no WhatsApp"
    >
        <i
            class="fab fa-whatsapp no-pixel text-green-400 text-xl w-6 h-6 flex items-center justify-center"
        ></i>
    </a>

    <button
        class="fixed top-72 right-4 z-[99] p-3 rounded-full glass-panel text-white hover:bg-white/20 transition-all active:scale-95 shadow-lg hover:shadow-orange-500/50"
        on:click={() => portfolioModalState.set({ isOpen: true, activeTab: "jogos" })}
        aria-label="Ver Portfólio"
        title="Ver Portfólio"
    >
        <i
            class="fas fa-briefcase no-pixel text-orange-400 text-xl w-6 h-6 flex items-center justify-center"
        ></i>
    </button>
{:else}
    <!-- Demais páginas: coluna fixa no canto inferior direito, com espaçamento
         constante entre os dois (tamanhos em global.css: --fab-size/--fab-gap) -->
    <div class="fab-stack">
        <a
            href={zap}
            target="_blank"
            rel="noopener noreferrer"
            class="fab-btn bg-green-500 hover:bg-green-600 shadow-green-500/30 focus-visible:ring-green-300"
            aria-label="Falar no WhatsApp"
            title="Falar no WhatsApp"
        >
            <i class="fab fa-whatsapp no-pixel text-xl sm:text-2xl" aria-hidden="true"></i>
        </a>

        <button
            class="fab-btn bg-gradient-to-r from-orange-500 to-red-600 hover:opacity-90 shadow-orange-500/30 focus-visible:ring-orange-300"
            on:click={() => portfolioModalState.set({ isOpen: true, activeTab: "jogos" })}
            aria-label="Ver Portfólio"
            title="Ver Portfólio"
        >
            <i class="fas fa-briefcase no-pixel text-lg sm:text-2xl" aria-hidden="true"></i>
        </button>
    </div>
{/if}

<style>
    .fab-stack {
        position: fixed;
        right: var(--fab-edge);
        bottom: var(--fab-edge);
        z-index: 99;
        display: flex;
        flex-direction: column;
        gap: var(--fab-gap);
    }
    .fab-btn {
        width: var(--fab-size);
        height: var(--fab-size);
        border-radius: 9999px;
        display: flex;
        align-items: center;
        justify-content: center;
        color: white;
        box-shadow: 0 10px 15px -3px var(--tw-shadow-color, rgba(0, 0, 0, 0.3));
        transition: transform 0.15s ease, opacity 0.15s ease, background-color 0.15s ease;
        outline: none;
    }
    .fab-btn:active {
        transform: scale(0.95);
    }
    .fab-btn:focus-visible {
        box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.85);
    }
</style>
