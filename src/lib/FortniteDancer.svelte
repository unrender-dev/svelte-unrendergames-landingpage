<script>
  // Personagem 3D do Fortnite com as interações da página /fortnite:
  // arrastar para girar, parallax, clique/tecla B abre a roda de emotes,
  // ciclo automático de danças. Usado na página e no carrossel da Home.
  import { onMount, onDestroy, createEventDispatcher } from "svelte";
  import * as THREE from "three";
  import { GLTFLoader } from "three/examples/jsm/loaders/GLTFLoader.js";
  import { globalLoading } from "./modalStore.js";
  import { registerRenderer, unregisterRenderer } from "./debugStore.js";
  import { createRenderer } from "./threeRenderer.js";

  /** Só renderiza/escuta teclado quando ativo (slide visível). */
  export let isActive = true;
  /** Página: controla o loader global e registra o renderer no overlay de debug. */
  export let pageMode = false;

  let canvas;
  let box;
  let renderer, scene, camera, mixer, clock, reqId;
  let modelGroup, character, activeAction;
  let actions = {};
  let animationsList = [];
  let currentAnimIndex = 0;
  let cycleTimeout;
  let ready = false;
  let destroyed = false;
  let ro;
  let running = false;

  let showEmoteWheel = false;
  // Avisa o pai (Home) que o usuário está interagindo: pausa o autoplay
  const dispatch = createEventDispatcher();
  let audioPlayer = null;

  const emotes = [
    { id: "boogiedown", name: "Boogie Down", img: "/fortnite/boogiedown.png" },
    { id: "superhero", name: "Acrobatic Superhero", img: "/fortnite/superhero.png" },
    { id: "afrohouse", name: "AfroHouse", img: "/fortnite/afrohouse.png" },
  ];
  const audioFor = {
    boogiedown: { path: "/fortnite/fboogiedown", rate: 1.0 },
    superhero: { path: "/fortnite/fheroland.mp3", rate: 1.2 },
    afrohouse: { path: "/fortnite/fafrohouse.mp3", rate: 1.0 },
  };
  $: slots = [
    { rotation: -90, ...(emotes[0] ?? {}) },
    { rotation: -30, ...(emotes[1] ?? {}) },
    { rotation: 30, ...(emotes[2] ?? {}) },
    { rotation: 90, id: "static" },
    { rotation: 150, id: "static" },
    { rotation: 210, id: "static" },
  ];

  const stopEmoteAudio = () => {
    if (audioPlayer) {
      audioPlayer.pause();
      audioPlayer.currentTime = 0;
      audioPlayer = null;
    }
  };
  const playEmoteAudio = (key) => {
    stopEmoteAudio();
    const a = audioFor[key];
    if (!a) return;
    audioPlayer = new Audio(a.path);
    audioPlayer.playbackRate = a.rate;
    audioPlayer.volume = 0.2;
    audioPlayer.play().catch(() => {});
  };

  // ---- ponteiro: arrastar + parallax ----
  let orbit = { x: 0.2, y: 0 };
  let parallax = { x: 0, y: 0 };
  let current = { x: 0, y: 0 };
  let dragging = false;
  let prev = { x: 0, y: 0 };

  function onPointerDown(e) {
    if (showEmoteWheel) return;
    if (isActive) dispatch("interact");
    dragging = true;
    prev = { x: e.clientX, y: e.clientY };
  }
  function onPointerMove(e) {
    if (!isActive) return;
    if (dragging) {
      orbit.y += (e.clientX - prev.x) * 0.005;
      orbit.x += (e.clientY - prev.y) * 0.005;
      orbit.x = Math.max(0, Math.min(Math.PI / 4, orbit.x));
      prev = { x: e.clientX, y: e.clientY };
    }
    if (e.pointerType === "mouse") {
      parallax.y = ((e.clientX / window.innerWidth) * 2 - 1) * 0.25;
      parallax.x = -((e.clientY / window.innerHeight) * 2 - 1) * 0.25;
    }
  }
  function onPointerUp() {
    dragging = false;
  }
  function onOrientation(e) {
    if (e.beta === null || e.gamma === null) return;
    parallax.x = Math.max(-0.4, Math.min(0.4, (e.beta - 45) * (Math.PI / 180)));
    parallax.y = Math.max(-0.4, Math.min(0.4, e.gamma * (Math.PI / 180)));
  }

  const toggleWheel = async () => {
    showEmoteWheel = !showEmoteWheel;
    dispatch("interact");
    if (
      typeof DeviceOrientationEvent !== "undefined" &&
      typeof DeviceOrientationEvent.requestPermission === "function"
    ) {
      try {
        if ((await DeviceOrientationEvent.requestPermission()) === "granted") {
          window.addEventListener("deviceorientation", onOrientation, false);
        }
      } catch (err) {
        console.warn("Device orientation permission error", err);
      }
    }
  };
  function onKeydown(e) {
    if (!isActive) return;
    const t = e.target;
    if (t && (t.tagName === "INPUT" || t.tagName === "TEXTAREA" || t.isContentEditable)) return;
    if (e.key.toLowerCase() === "b") {
      showEmoteWheel = !showEmoteWheel;
      dispatch("interact");
    }
  }

  // ---- animações ----
  const playAnimation = (key, once = false) => {
    if (activeAction) activeAction.fadeOut(0.3);
    const next = actions[key];
    if (!next) return null;
    next.setLoop(once ? THREE.LoopOnce : THREE.LoopRepeat, once ? 1 : Infinity);
    next.clampWhenFinished = once;
    next.reset().fadeIn(0.3).play();
    activeAction = next;
    return next;
  };

  const startStaticPhase = () => {
    if (mixer) mixer.stopAllAction();
    activeAction = null;
    stopEmoteAudio();
    clearTimeout(cycleTimeout);
    cycleTimeout = setTimeout(startCyclingPhase, 10000);
  };
  const startCyclingPhase = () => {
    if (!animationsList.length) return;
    currentAnimIndex = 0;
    playNextInSequence();
  };
  const playNextInSequence = () => {
    if (currentAnimIndex >= animationsList.length) return startStaticPhase();
    const clip = animationsList[currentAnimIndex];
    const key =
      Object.keys(actions).find((k) => actions[k].getClip() === clip) ||
      clip.name.toLowerCase();
    const action = playAnimation(key, true);
    if (!action) {
      currentAnimIndex++;
      return playNextInSequence();
    }
    playEmoteAudio(key);
    clearTimeout(cycleTimeout);
    cycleTimeout = setTimeout(() => {
      if (mixer) mixer.stopAllAction();
      activeAction = null;
      stopEmoteAudio();
      cycleTimeout = setTimeout(() => {
        currentAnimIndex++;
        playNextInSequence();
      }, 10000);
    }, (clip.duration / 1.2) * 1000);
  };

  const selectEmote = (id) => {
    showEmoteWheel = false;
    clearTimeout(cycleTimeout);
    if (id === "static" || !actions[id]) return startStaticPhase();
    const action = playAnimation(id, true);
    if (action) {
      playEmoteAudio(id);
      cycleTimeout = setTimeout(startStaticPhase, (action.getClip().duration / 1.2) * 1000);
    }
  };

  // ---- loop de render (pausa quando inativo) ----
  const frame = () => {
    if (!running) return;
    reqId = requestAnimationFrame(frame);
    const delta = clock.getDelta();
    if (mixer) mixer.update(delta);
    if (modelGroup) {
      const tx = Math.max(0.1, Math.min(Math.PI / 4, orbit.x + parallax.x));
      const ty = orbit.y + parallax.y;
      current.x += (tx - current.x) * 0.1;
      current.y += (ty - current.y) * 0.1;
      modelGroup.rotation.x = current.x;
      modelGroup.rotation.y = current.y;
    }
    if (renderer.info) renderer.info.reset();
    renderer.render(scene, camera);
  };
  const start = () => {
    if (running || !ready) return;
    running = true;
    resize();
    clock.getDelta();
    frame();
  };
  const stop = () => {
    running = false;
    cancelAnimationFrame(reqId);
  };
  $: if (ready) (isActive ? start() : (stop(), (showEmoteWheel = false)));

  const resize = () => {
    if (!box || !camera || !renderer) return;
    const r = box.getBoundingClientRect();
    if (!r.width || !r.height) return;
    camera.aspect = r.width / r.height;
    camera.updateProjectionMatrix();
    // O contêiner tem tamanho definido (página e Home): o canvas só acompanha.
    renderer.setSize(r.width, r.height, false);
  };

  onMount(() => {
    if (pageMode) globalLoading.set(true);
    window.addEventListener("pointermove", onPointerMove);
    window.addEventListener("pointerup", onPointerUp);
    window.addEventListener("pointercancel", onPointerUp);
    if (pageMode) window.addEventListener("pointerdown", onPointerDown);
    if (
      typeof DeviceOrientationEvent !== "undefined" &&
      typeof DeviceOrientationEvent.requestPermission !== "function"
    ) {
      window.addEventListener("deviceorientation", onOrientation, false);
    }
    window.addEventListener("resize", resize);
    // Re-mede quando aparece (display:none -> visível) ou o contêiner muda de tamanho
    ro = new ResizeObserver(() => resize());
    ro.observe(canvas);

    (async () => {
      scene = new THREE.Scene();
      const result = await createRenderer({ canvas, alpha: true, antialias: true });
      if (destroyed) return result.renderer.dispose();
      renderer = result.renderer;
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      if (pageMode) registerRenderer(renderer, result.currentRenderer);

      scene.add(new THREE.AmbientLight(0xffffff, 0.8));
      const dir = new THREE.DirectionalLight(0xffffff, 1.5);
      dir.position.set(2, 5, 5);
      scene.add(dir);

      clock = new THREE.Clock();
      modelGroup = new THREE.Group();
      scene.add(modelGroup);
      camera = new THREE.PerspectiveCamera(45, 1, 0.1, 100);
      camera.position.set(0, 1.2, 5);
      resize();

      new GLTFLoader().load("/fortnite/banana_dancing_fortnite.glb", (gltf) => {
        if (destroyed) return;
        character = gltf.scene;
        character.scale.set(1.15, 1.15, 1.15);
        character.position.y = -0.7;
        modelGroup.add(character);
        mixer = new THREE.AnimationMixer(character);
        mixer.timeScale = 1.2;
        animationsList = gltf.animations;
        animationsList.forEach((clip) => {
          const n = clip.name.toLowerCase();
          const key = n.includes("boogie")
            ? "boogiedown"
            : n.includes("superhero")
              ? "superhero"
              : n.includes("afro")
                ? "afrohouse"
                : n;
          actions[key] = mixer.clipAction(clip);
        });
        startStaticPhase();
        ready = true;
        if (pageMode) {
          requestAnimationFrame(() =>
            requestAnimationFrame(() => !destroyed && globalLoading.set(false)),
          );
        }
      });
      setTimeout(resize, 100);
    })();
  });

  onDestroy(() => {
    if (typeof window === "undefined") return; // SSR
    destroyed = true;
    stop();
    clearTimeout(cycleTimeout);
    stopEmoteAudio();
    window.removeEventListener("pointermove", onPointerMove);
    window.removeEventListener("pointerup", onPointerUp);
    window.removeEventListener("pointercancel", onPointerUp);
    window.removeEventListener("pointerdown", onPointerDown);
    window.removeEventListener("deviceorientation", onOrientation, false);
    window.removeEventListener("resize", resize);
    ro?.disconnect();
    if (renderer) renderer.dispose();
    if (pageMode) unregisterRenderer();
  });
</script>

<svelte:window on:keydown={onKeydown} />

<div
  bind:this={box}
  class="relative w-full h-full"
>
  <div
    class="relative w-full h-full flex items-center justify-center cursor-pointer touch-none"
    on:click={toggleWheel}
    on:pointerdown={pageMode ? undefined : onPointerDown}
    on:keydown={(e) => {
      if (e.key === "Enter" || e.key === " ") toggleWheel();
    }}
    role="button"
    tabindex="0"
    aria-label="Abrir roda de emotes"
  >
    <canvas
      bind:this={canvas}
      class="w-full h-full object-contain drop-shadow-2xl"
    ></canvas>
    <div
      class="absolute bottom-0 left-1/2 -translate-x-1/2 text-[10px] md:text-xs text-white/90 whitespace-nowrap bg-white/10 px-3 py-1.5 rounded-full border border-white/30 backdrop-blur-md shadow-lg font-medium tracking-wide z-10"
    >
      <span
        class="bg-white/20 px-1.5 py-0.5 rounded font-bold text-white text-[9px] md:text-xs mx-0.5 border border-white/30"
        >B</span
      > ou Clique
    </div>
  </div>

  {#if showEmoteWheel}
    <div class="absolute inset-0 z-30 flex items-center justify-center pointer-events-none">
      <div
        class="relative w-[260px] h-[260px] md:w-[400px] md:h-[400px] rounded-full pointer-events-auto [--wheel-r:80px] md:[--wheel-r:110px]"
      >
        <div
          class="absolute -top-10 left-1/2 -translate-x-1/2 text-white font-black italic tracking-wider text-xl md:text-2xl drop-shadow-lg uppercase text-center w-full z-10"
        >
          Emotes
        </div>
        <svg viewBox="0 0 100 100" class="absolute inset-0 w-full h-full drop-shadow-2xl">
          <circle cx="50" cy="50" r="48" fill="rgba(0,0,0,0.6)" />
          <circle cx="50" cy="50" r="28" fill="transparent" stroke="rgba(255,255,255,0.1)" stroke-width="1" />
          <circle cx="50" cy="50" r="48" fill="transparent" stroke="rgba(255,255,255,0.2)" stroke-width="0.5" />
        </svg>
        <div class="absolute inset-0 w-full h-full">
          {#each slots as slot}
            <div
              class="absolute top-1/2 left-1/2 w-[80px] h-[80px] md:w-[120px] md:h-[120px] -ml-[40px] md:-ml-[60px] -mt-[40px] md:-mt-[60px] flex items-center justify-center p-2 md:p-3 outline-none"
              style="transform: rotate({slot.rotation + 30}deg) translate(0, calc(var(--wheel-r, 110px) * -1)) rotate({-(slot.rotation + 30)}deg)"
            >
              <button
                class="w-full h-full flex flex-col items-center justify-center gap-1 transition-all duration-200 group relative z-20 outline-none"
                on:click|stopPropagation={() => selectEmote(slot.id)}
              >
                {#if slot.img}
                  <img
                    src={slot.img}
                    alt={slot.name}
                    class="w-3/4 h-3/4 object-contain filter drop-shadow-md group-hover:scale-110 group-hover:drop-shadow-[0_0_12px_rgba(255,255,255,0.8)] transition-all duration-200"
                  />
                  <span
                    class="text-[8px] md:text-[10px] font-bold text-white uppercase tracking-wider opacity-0 group-hover:opacity-100 transition-opacity absolute -bottom-4 bg-black/80 px-2 py-0.5 rounded shadow whitespace-nowrap"
                    >{slot.name}</span
                  >
                {:else}
                  <div
                    class="text-white/30 text-[10px] md:text-xs font-black uppercase text-center leading-tight tracking-widest group-hover:text-white/60 transition-colors"
                  >
                    Vazio
                  </div>
                {/if}
              </button>
            </div>
          {/each}
        </div>
      </div>
    </div>
  {/if}
</div>
