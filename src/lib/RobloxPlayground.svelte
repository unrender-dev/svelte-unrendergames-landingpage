<script>
  // Boneco Roblox jogável com as interações da página /roblox:
  // WASD + espaço, joystick/botão de pulo no mobile, clicar no boneco o "mata"
  // e ele renasce caindo do céu. Usado na página (fullscreen) e no carrossel da Home.
  import { onMount, onDestroy, createEventDispatcher } from "svelte";
  import { fade } from "svelte/transition";
  import { gsap } from "gsap";
  import * as THREE from "three";
  import { GLTFLoader } from "three/examples/jsm/loaders/GLTFLoader.js";
  import { globalLoading } from "./modalStore.js";
  import { registerRenderer, unregisterRenderer } from "./debugStore.js";
  import { createRenderer } from "./threeRenderer.js";

  /** Só renderiza e escuta teclado quando ativo (slide visível). */
  export let isActive = true;
  /** Canvas cobre a viewport inteira (como na página /roblox). */
  export let fullscreen = false;
  /** Página: controla o loader global e registra o renderer no overlay de debug. */
  export let pageMode = false;
  /** Fullscreen: o personagem não passa por baixo deste elemento (botão de orçamento). */
  export let bottomLimitEl = null;
  /** Distância (px) dos controles até a base da tela (Home: acima das setas do carrossel). */
  export let controlsBottom = 24;

  // Quais controles mostrar: teclado quando há mouse; joystick/pulo quando
  // a tela é de toque OU estreita (com mouse também funciona: pointer events).
  const browser = typeof window !== "undefined";
  const mouseNow = () => browser && matchMedia("(hover: hover) and (pointer: fine)").matches;
  const touchNow = () => browser && (matchMedia("(pointer: coarse)").matches || window.innerWidth < 768);
  // Calculado já na criação (sem "piscar" dicas que somem em seguida)
  let hasMouse = mouseNow();
  let touchUI = touchNow();
  const updateInputMode = () => {
    hasMouse = mouseNow();
    touchUI = touchNow();
  };

  let canvas;
  let joystickZoneEl;
  let joystickKnobEl;
  let renderer, scene, camera, mixer, clock, character;
  let reqId;
  let ready = false;
  let running = false;
  let destroyed = false;
  let ro;
  let frustum = 40; // meia-altura da câmera ortográfica

  let showTooltips = true;
  let tooltipsTimeout = null;
  let isDead = false;
  let showRespawnSpinner = false;
  let joystickActive = false;
  let joystickVector = { x: 0, y: 0 };
  let timers = [];
  let hovered = false;

  const actions = {};
  // Avisa o pai (Home) que o usuário está jogando: pausa o autoplay do carrossel
  const dispatch = createEventDispatcher();
  const interact = () => dispatch("interact");
  let currentAction;
  const keys = { w: false, a: false, s: false, d: false, " ": false };
  const velocity = new THREE.Vector3();
  let isJumping = false;

  const _moveDir = new THREE.Vector3();
  const _futurePos = new THREE.Vector3();
  const _groundPos = new THREE.Vector3();
  const _rayOrigin = new THREE.Vector3();
  const _rayDir = new THREE.Vector3();
  const _targetPos = new THREE.Vector3();
  const _plane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 0);
  const _ray = new THREE.Ray();
  const raycaster = new THREE.Raycaster();
  const mouse = new THREE.Vector2();

  const later = (fn, ms) => {
    const t = setTimeout(fn, ms);
    timers.push(t);
  };

  const hideTooltips = () => {
    if (!showTooltips || tooltipsTimeout !== null) return;
    tooltipsTimeout = setTimeout(() => (showTooltips = false), 2000);
  };

  const fade_to = (next, t) => {
    if (!next || currentAction === next) return;
    if (currentAction) currentAction.fadeOut(t);
    next.reset().fadeIn(t).play();
    currentAction = next;
  };

  const jump = () => {
    if (isDead || !character || character.position.y !== 0) return;
    velocity.y = 25;
    isJumping = true;
    if (actions.jump) fade_to(actions.jump, 0.1);
  };

  const typing = (e) => {
    const t = e.target;
    return t && (t.tagName === "INPUT" || t.tagName === "TEXTAREA" || t.isContentEditable);
  };
  function onKeyDown(e) {
    if (!isActive || typing(e)) return;
    const k = e.key.toLowerCase();
    if (k in keys) {
      keys[k] = true;
      hideTooltips();
      interact();
    }
    if (e.key === " ") e.preventDefault();
  }
  function onKeyUp(e) {
    const k = e.key.toLowerCase();
    if (k in keys) keys[k] = false;
  }

  // ---- joystick mobile ----
  const updateJoystick = (tx, ty, cx, cy, radius) => {
    let dx = tx - cx;
    let dy = ty - cy;
    const dist = Math.hypot(dx, dy);
    if (dist > radius) {
      dx = (dx / dist) * radius;
      dy = (dy / dist) * radius;
    }
    joystickVector = { x: dx / radius, y: dy / radius };
    if (joystickKnobEl) {
      joystickKnobEl.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`;
    }
  };
  // Pointer events: o mesmo joystick funciona com dedo, caneta e mouse
  const joyPoint = (e) => {
    const r = joystickZoneEl.getBoundingClientRect();
    updateJoystick(e.clientX, e.clientY, r.left + r.width / 2, r.top + r.height / 2, r.width / 2);
  };
  const handleJoyDown = (e) => {
    e.preventDefault();
    e.stopPropagation();
    joystickZoneEl.setPointerCapture(e.pointerId);
    hideTooltips();
    interact();
    joyPoint(e);
    joystickActive = true;
  };
  const handleJoyMove = (e) => {
    if (joystickActive) joyPoint(e);
  };
  const handleJoyUp = () => {
    joystickActive = false;
    joystickVector = { x: 0, y: 0 };
    if (joystickKnobEl) joystickKnobEl.style.transform = "translate(-50%, -50%)";
  };
  const mobileJump = (e) => {
    e?.preventDefault();
    e?.stopPropagation();
    hideTooltips();
    interact();
    jump();
  };

  // ---- clicar no boneco ----
  const hit = (clientX, clientY) => {
    if (!character || isDead || !canvas) return false;
    const r = canvas.getBoundingClientRect();
    if (clientX < r.left || clientX > r.right || clientY < r.top || clientY > r.bottom) return false;
    mouse.x = ((clientX - r.left) / r.width) * 2 - 1;
    mouse.y = -((clientY - r.top) / r.height) * 2 + 1;
    raycaster.setFromCamera(mouse, camera);
    return raycaster.intersectObject(character, true).length > 0;
  };
  function onMouseMove(e) {
    if (!isActive) return;
    const over = hit(e.clientX, e.clientY);
    if (over !== hovered) {
      hovered = over;
      document.body.style.cursor = over ? "pointer" : "auto";
    }
  }
  function onClick(e) {
    if (!isActive) return;
    const p = e.changedTouches?.[0] ?? e;
    if (hit(p.clientX, p.clientY)) {
      interact();
      die();
    }
  }

  function die() {
    if (isDead) return;
    isDead = true;
    document.body.style.cursor = "auto";
    hovered = false;
    const audio = new Audio("/roblox/robloxoof.mp3");
    audio.volume = 0.2;
    audio.play().catch(() => {});
    velocity.y = 25;
    isJumping = true;
    gsap.to(character.rotation, { x: -Math.PI / 2, duration: 0.3, ease: "power2.in" });
    later(() => {
      showRespawnSpinner = true;
      later(() => {
        showRespawnSpinner = false;
        isDead = false;
        character.position.set(0, 40, 0);
        character.rotation.set(0, 0, 0);
        velocity.y = -10;
      }, 3000);
    }, 1500);
  }

  // ---- loop ----
  const frame = () => {
    if (!running) return;
    reqId = requestAnimationFrame(frame);
    const delta = Math.min(clock.getDelta(), 0.1);
    if (mixer) mixer.update(delta);

    if (character) {
      _moveDir.set(0, 0, 0);
      if (!isDead) {
        if (keys.w) { _moveDir.x -= 1; _moveDir.z -= 1; }
        if (keys.s) { _moveDir.x += 1; _moveDir.z += 1; }
        if (keys.a) { _moveDir.x -= 1; _moveDir.z += 1; }
        if (keys.d) { _moveDir.x += 1; _moveDir.z -= 1; }
        if (joystickActive) {
          _moveDir.x += joystickVector.y + joystickVector.x;
          _moveDir.z += joystickVector.y - joystickVector.x;
        }

        if (_moveDir.length() > 0) {
          _moveDir.normalize();
          _futurePos.copy(character.position).addScaledVector(_moveDir, 30 * delta);

          let bottomLimit = -0.95;
          if (fullscreen && bottomLimitEl) {
            bottomLimit = -(bottomLimitEl.getBoundingClientRect().bottom / window.innerHeight) * 2 + 1;
          }
          _groundPos.copy(_futurePos);
          _groundPos.y = 0;
          const p = _groundPos.project(camera);
          let clamped = false;
          if (p.x < -0.95) { p.x = -0.95; clamped = true; }
          if (p.x > 0.95) { p.x = 0.95; clamped = true; }
          if (p.y > 0.85) { p.y = 0.85; clamped = true; }
          if (p.y < bottomLimit) { p.y = bottomLimit; clamped = true; }

          if (clamped) {
            p.z = -1;
            _rayOrigin.copy(p).unproject(camera);
            p.z = 1;
            _rayDir.copy(p).unproject(camera).sub(_rayOrigin).normalize();
            if (_ray.set(_rayOrigin, _rayDir).intersectPlane(_plane, _targetPos)) {
              character.position.x = _targetPos.x;
              character.position.z = _targetPos.z;
            }
          } else {
            character.position.x = _futurePos.x;
            character.position.z = _futurePos.z;
          }

          const target = Math.atan2(_moveDir.x, _moveDir.z);
          let diff = target - character.rotation.y;
          while (diff < -Math.PI) diff += Math.PI * 2;
          while (diff > Math.PI) diff -= Math.PI * 2;
          character.rotation.y += diff * 15 * delta;

          if (!isJumping) fade_to(actions.walk, 0.2);
        } else if (!isJumping) {
          fade_to(actions.idle, 0.2);
        }

        if (keys[" "]) jump();
      }

      velocity.y -= 70 * delta;
      character.position.y += velocity.y * delta;

      if (character.position.y <= 0) {
        character.position.y = 0;
        velocity.y = 0;
        if (isJumping) {
          isJumping = false;
          if (!isDead) fade_to(_moveDir.length() > 0 ? actions.walk : actions.idle, 0.2);
        }
      } else if (velocity.y < 0 && isJumping && !isDead) {
        fade_to(actions.fall, 0.2);
      }
    }

    if (renderer.info) renderer.info.reset();
    renderer.render(scene, camera);
  };

  const start = () => {
    if (running || !ready) return;
    running = true;
    resize(); // estava oculto (display:none) até agora: mede de novo
    clock.getDelta();
    frame();
  };
  const stop = () => {
    running = false;
    cancelAnimationFrame(reqId);
    for (const k in keys) keys[k] = false;
    if (hovered) {
      hovered = false;
      document.body.style.cursor = "auto";
    }
  };
  $: if (ready) (isActive ? start() : stop());

  const resize = () => {
    if (!canvas || !camera || !renderer) return;
    const r = canvas.getBoundingClientRect();
    if (!r.width || !r.height) return;
    const aspect = r.width / r.height;
    camera.left = -frustum * aspect;
    camera.right = frustum * aspect;
    camera.top = frustum;
    camera.bottom = -frustum;
    camera.updateProjectionMatrix();
    renderer.setSize(r.width, r.height, false);
  };

  onMount(() => {
    if (pageMode) globalLoading.set(true);
    frustum = fullscreen ? 40 : 14;
    updateInputMode();
    window.addEventListener("resize", updateInputMode);
    window.addEventListener("mousemove", onMouseMove);
    window.addEventListener("click", onClick);
    window.addEventListener("touchstart", onClick, { passive: true });
    window.addEventListener("resize", resize);
    // Re-mede quando aparece (display:none -> visível) ou o contêiner muda de tamanho
    ro = new ResizeObserver(() => resize());
    ro.observe(canvas);

    (async () => {
      scene = new THREE.Scene();
      camera = new THREE.OrthographicCamera(-frustum, frustum, frustum, -frustum, 1, 1000);
      camera.position.set(20, 20, 20);
      camera.lookAt(scene.position);

      const result = await createRenderer({ canvas, alpha: true, antialias: true });
      if (destroyed) return result.renderer.dispose();
      renderer = result.renderer;
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      if (pageMode) registerRenderer(renderer, result.currentRenderer);

      scene.add(new THREE.AmbientLight(0xffffff, 0.7));
      const dir = new THREE.DirectionalLight(0xffffff, 0.8);
      dir.position.set(10, 20, 10);
      scene.add(dir);

      clock = new THREE.Clock();
      resize();

      new GLTFLoader().load("/roblox/r6_roblox_noob_animated.glb", (gltf) => {
        if (destroyed) return;
        character = gltf.scene;
        character.scale.set(3, 3, 3);
        scene.add(character);
        mixer = new THREE.AnimationMixer(character);
        gltf.animations.forEach((clip) => {
          const n = clip.name.toLowerCase();
          const key =
            n.includes("run") || n.includes("walk")
              ? "walk"
              : n.includes("jump")
                ? "jump"
                : n.includes("fall")
                  ? "fall"
                  : n.includes("idle")
                    ? "idle"
                    : null;
          if (key) actions[key] = mixer.clipAction(clip);
        });
        if (actions.idle) {
          actions.idle.play();
          currentAction = actions.idle;
        }
        ready = true;
        if (pageMode) {
          requestAnimationFrame(() =>
            requestAnimationFrame(() => !destroyed && globalLoading.set(false)),
          );
        }
      });
    })();
  });

  onDestroy(() => {
    if (typeof window === "undefined") return; // SSR
    destroyed = true;
    stop();
    timers.forEach(clearTimeout);
    clearTimeout(tooltipsTimeout);
    window.removeEventListener("mousemove", onMouseMove);
    window.removeEventListener("click", onClick);
    window.removeEventListener("touchstart", onClick);
    window.removeEventListener("resize", resize);
    window.removeEventListener("resize", updateInputMode);
    ro?.disconnect();
    if (renderer) renderer.dispose();
    if (pageMode) unregisterRenderer();
  });

  $: pos = fullscreen ? "fixed" : "absolute";
</script>

<svelte:window on:keydown={onKeyDown} on:keyup={onKeyUp} />

<div
  class="inset-0 pointer-events-none {fullscreen ? 'fixed z-[9999]' : 'absolute z-10'}"
  style:display={isActive ? null : "none"}
>
  <canvas bind:this={canvas} class="absolute inset-0 w-full h-full pointer-events-none"></canvas>

  {#if showTooltips && isActive && hasMouse}
    <!-- Com joystick visível, as dicas sobem para não encostar nele -->
    <div
      transition:fade={{ duration: 500 }}
      class="{pos} left-4 z-[10000] flex flex-col gap-2 pointer-events-none"
      style="bottom: {controlsBottom + (touchUI ? 112 : 0)}px"
    >
      <div class="bg-black/30 text-white px-3 py-1.5 rounded-xl backdrop-blur-md border border-white/30 shadow-lg flex items-center gap-2 sm:gap-3">
        <div class="flex gap-1">
          {#each ["W", "A", "S", "D"] as k}
            <span class="bg-white/20 px-1.5 sm:px-2 py-0.5 sm:py-1 rounded text-[10px] sm:text-xs font-bold border border-white/30">{k}</span>
          {/each}
        </div>
        <span class="text-xs sm:text-sm font-medium">Mover</span>
      </div>
      <div class="bg-black/30 text-white px-3 py-1.5 rounded-xl backdrop-blur-md border border-white/30 shadow-lg flex items-center gap-2 sm:gap-3">
        <span class="bg-white/20 px-3 sm:px-4 py-0.5 sm:py-1 rounded text-[10px] sm:text-xs font-bold border border-white/30">Espaço</span>
        <span class="text-xs sm:text-sm font-medium">Pular</span>
      </div>
    </div>
  {/if}

  {#if showRespawnSpinner}
    <div
      transition:fade={{ duration: 300 }}
      class="{pos} {fullscreen ? 'top-24 right-6' : 'top-3 right-3'} bg-black/60 border border-white/20 rounded-xl px-3 py-2 flex items-center gap-3 z-[11000] backdrop-blur-md shadow-lg"
    >
      <div class="w-5 h-5 border-2 border-orange-500 border-t-transparent rounded-full animate-spin"></div>
    </div>
  {/if}

  {#if touchUI}
    <div
      bind:this={joystickZoneEl}
      on:pointerdown={handleJoyDown}
      on:pointermove={handleJoyMove}
      on:pointerup={handleJoyUp}
      on:pointercancel={handleJoyUp}
      on:lostpointercapture={handleJoyUp}
      role="slider"
      aria-label="Joystick: arraste para mover o personagem"
      aria-valuenow={0}
      tabindex="-1"
      class="{pos} left-4 w-24 h-24 bg-black/25 rounded-full border border-white/40 backdrop-blur-md flex items-center justify-center z-[10000] pointer-events-auto touch-none select-none cursor-grab active:cursor-grabbing"
      style="bottom: {controlsBottom}px"
    >
      <div
        bind:this={joystickKnobEl}
        class="absolute top-1/2 left-1/2 w-10 h-10 bg-white/85 rounded-full shadow-lg -translate-x-1/2 -translate-y-1/2"
        style="transition: transform 0.05s linear;"
      ></div>
    </div>

    <!-- À esquerda da coluna de botões flutuantes (WhatsApp/Portfólio) -->
    <button
      on:pointerdown={mobileJump}
      aria-label="Pular"
      class="{pos} w-16 h-16 bg-black/25 rounded-full border border-white/40 backdrop-blur-md text-white font-bold flex items-center justify-center active:bg-white/30 z-[10000] shadow-lg pointer-events-auto touch-none select-none"
      style="bottom: {controlsBottom + 16}px; right: calc(var(--fab-gutter, 5rem) + 0.5rem)"
    >
      <svg class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor" aria-hidden="true">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 10l7-7m0 0l7 7m-7-7v18" />
      </svg>
    </button>
  {/if}
</div>
