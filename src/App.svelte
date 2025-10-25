<script>
  import { onMount } from "svelte";

  let time = 0;
  let isRunning = false;
  let intervalId = null;
  let deferredPrompt = null;
  let showInstallPrompt = false;
  let showInfoModal = false;
  let isIOS = false;
  let isInstalled = false;
  let gradientOffset = 0;
  let gradientDirection = 1; // 1 for forward, -1 for backward
  let backgroundStyle = "";

  onMount(() => {
    // Detect iOS
    isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent) && !window.MSStream;

    // Check if already installed
    isInstalled =
      window.matchMedia("(display-mode: standalone)").matches ||
      window.navigator.standalone === true;

    // Listen for the beforeinstallprompt event (Android)
    window.addEventListener("beforeinstallprompt", (e) => {
      e.preventDefault();
      deferredPrompt = e;
      showInstallPrompt = true;
    });

    // Hide prompt if already installed
    window.addEventListener("appinstalled", () => {
      showInstallPrompt = false;
      deferredPrompt = null;
      isInstalled = true;
    });
  });

  async function installApp() {
    if (!deferredPrompt) {
      return;
    }
    deferredPrompt.prompt();
    const { outcome } = await deferredPrompt.userChoice;
    console.log(`User response: ${outcome}`);
    deferredPrompt = null;
    showInstallPrompt = false;
  }

  function dismissInstallPrompt() {
    showInstallPrompt = false;
  }

  function toggleInfoModal() {
    showInfoModal = !showInfoModal;
  }

  function startStop() {
    if (isRunning) {
      clearInterval(intervalId);
      isRunning = false;
    } else {
      isRunning = true;
      intervalId = setInterval(() => {
        time += 10;

        // Update gradient with direction
        gradientOffset += 0.2 * gradientDirection;

        // Reverse direction at boundaries (0 to 100 range)
        if (gradientOffset >= 100) {
          gradientOffset = 100;
          gradientDirection = -1;
        } else if (gradientOffset <= 0) {
          gradientOffset = 0;
          gradientDirection = 1;
        }
      }, 10);
    }
  }

  function reset() {
    clearInterval(intervalId);
    isRunning = false;
    time = 0;
    // Don't reset gradient - it stays where it was
  }

  function formatTime(ms) {
    const totalSeconds = Math.floor(ms / 1000);
    const minutes = Math.floor(totalSeconds / 60);
    const seconds = totalSeconds % 60;
    const milliseconds = Math.floor((ms % 1000) / 10);

    return `${String(minutes).padStart(2, "0")}:${String(seconds).padStart(2, "0")}.${String(milliseconds).padStart(2, "0")}`;
  }

  // Reactive statement to generate dynamic gradient
  $: {
    const baseHue = 180 + gradientOffset; // gradientOffset goes 0-100, so hue goes 180-280

    backgroundStyle = `
      background: linear-gradient(
        ${135 + gradientOffset * 0.3}deg,
        hsl(${baseHue}, 40%, 15%) 0%,
        hsl(${baseHue + 15}, 45%, 18%) 33%,
        hsl(${baseHue + 30}, 50%, 20%) 66%,
        hsl(${baseHue + 45}, 45%, 18%) 100%
      );
      transition: background 0.05s linear;
    `;
  }
</script>

<!-- Install Prompt Banner (Android) -->
{#if showInstallPrompt}
  <div class="install-prompt">
    <div class="install-content">
      <span>Install Stopwatch app for quick access</span>
      <div class="install-buttons">
        <button on:click={installApp} class="install-yes">Install</button>
        <button on:click={dismissInstallPrompt} class="install-no"
          >Not now</button
        >
      </div>
    </div>
  </div>
{/if}

<!-- Info Modal -->
{#if showInfoModal}
  <div class="modal-overlay" on:click={toggleInfoModal}>
    <div class="modal-content" on:click|stopPropagation>
      <button class="modal-close" on:click={toggleInfoModal}>×</button>

      <h2>Install Stopwatch</h2>

      {#if isInstalled}
        <div class="success-message">
          <span class="check-icon">✓</span>
          <p>App is already installed!</p>
        </div>
      {:else if isIOS}
        <div class="instructions">
          <h3>📱 iPhone Installation</h3>
          <ol>
            <li>
              Tap the <strong>Share</strong> button
              <span class="share-icon">⎙</span> at the bottom of Safari
            </li>
            <li>Scroll down and tap <strong>"Add to Home Screen"</strong></li>
            <li>Tap <strong>"Add"</strong> in the top right</li>
            <li>The Stopwatch icon will appear on your home screen</li>
          </ol>
          <p class="note">Note: You must use Safari browser for installation</p>
        </div>
      {:else}
        <div class="instructions">
          <h3>💻 Installation</h3>
          <p>Click the install button when prompted, or:</p>
          <ol>
            <li>
              Look for the <strong>install icon</strong> in your browser's address
              bar
            </li>
            <li>Click it and select <strong>"Install"</strong></li>
            <li>The app will be added to your device</li>
          </ol>
        </div>
      {/if}

      <button class="modal-button" on:click={toggleInfoModal}>Got it</button>
    </div>
  </div>
{/if}

<main style={backgroundStyle}>
  <!-- Info Button -->
  {#if !isInstalled}
    <button
      class="info-button"
      on:click={toggleInfoModal}
      title="Installation instructions"
    >
      ℹ️
    </button>
  {/if}

  <h1>Stopwatch</h1>
  <div class="timer">
    {formatTime(time)}
  </div>
  <div class="buttons">
    <button on:click={startStop} class:running={isRunning}>
      {isRunning ? "Stop" : "Start"}
    </button>
    <button on:click={reset} class="reset"> Reset </button>
  </div>
  <div class="version">v0.1.1</div>
</main>

<style>
  :global(*) {
    -webkit-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    user-select: none;
    -webkit-touch-callout: none;
    -webkit-tap-highlight-color: transparent;
  }

  :global(body) {
    margin: 0;
    padding: 0;
    overflow: hidden;
    touch-action: none;
  }

  :global(html) {
    overflow: hidden;
    touch-action: manipulation;
  }

  main {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    height: 100vh;
    width: 100vw;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen,
      Ubuntu, Cantarell, sans-serif;
    color: #e0e0e0;
    padding: 0;
    margin: 0;
    overflow: hidden;
    position: fixed;
    top: 0;
    left: 0;
  }

  h1 {
    font-size: 2.5rem;
    margin-bottom: 2rem;
    font-weight: 300;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #ffffff;
    text-shadow: 0 0 20px rgba(255, 255, 255, 0.3);
  }

  .version {
    position: fixed;
    bottom: 0.5rem;
    right: 2rem;
    font-size: 0.7rem;
    color: rgba(255, 255, 255, 0.3);
    font-family: monospace;
  }

  .timer {
    font-size: 4rem;
    font-weight: 300;
    margin-bottom: 3rem;
    font-family: "Courier New", monospace;
    min-width: 280px;
    text-align: center;
    background: rgba(255, 255, 255, 0.05);
    backdrop-filter: blur(10px);
    padding: 2rem 3rem;
    border-radius: 20px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    box-shadow:
      0 8px 32px rgba(0, 0, 0, 0.3),
      inset 0 1px 0 rgba(255, 255, 255, 0.1);
    color: #ffffff;
  }

  .buttons {
    display: flex;
    gap: 1.5rem;
  }

  button {
    font-size: 1.3rem;
    padding: 1rem 2.5rem;
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 12px;
    cursor: pointer;
    font-weight: 400;
    transition: all 0.3s ease;
    box-shadow:
      0 4px 15px rgba(0, 0, 0, 0.3),
      inset 0 1px 0 rgba(255, 255, 255, 0.1);
    min-width: 140px;
    background: rgba(255, 255, 255, 0.08);
    backdrop-filter: blur(10px);
    color: #ffffff;
    letter-spacing: 1px;
    font-variant: small-caps;
  }

  button:active {
    box-shadow:
      0 2px 8px rgba(0, 0, 0, 0.3),
      inset 0 2px 4px rgba(0, 0, 0, 0.2);
  }

  button:not(.reset):not(.install-yes):not(.install-no):not(.info-button):not(
      .modal-close
    ):not(.modal-button) {
    background: rgba(76, 175, 80, 0.2);
    border-color: rgba(76, 175, 80, 0.4);
  }

  button.running {
    background: rgba(244, 67, 54, 0.2);
    border-color: rgba(244, 67, 54, 0.4);
  }

  button.reset {
    background: rgba(255, 255, 255, 0.15);
    border-color: rgba(255, 255, 255, 0.3);
  }

  button:hover {
    box-shadow:
      0 6px 20px rgba(0, 0, 0, 0.4),
      inset 0 1px 0 rgba(255, 255, 255, 0.2);
  }

  /* Info Button */
  .info-button {
    position: fixed;
    top: 1rem;
    right: 1rem;
    width: 48px;
    height: 48px;
    min-width: unset;
    padding: 0;
    border-radius: 50%;
    font-size: 1.5rem;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(255, 255, 255, 0.1);
    border-color: rgba(255, 255, 255, 0.2);
    z-index: 100;
  }

  .info-button:hover {
    background: rgba(255, 255, 255, 0.15);
  }

  /* Install Prompt Styles */
  .install-prompt {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    background: rgba(26, 26, 46, 0.95);
    backdrop-filter: blur(10px);
    padding: 1rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
    z-index: 1000;
    animation: slideDown 0.3s ease;
  }

  @keyframes slideDown {
    from {
      transform: translateY(-100%);
    }
    to {
      transform: translateY(0);
    }
  }

  .install-content {
    max-width: 600px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .install-content span {
    color: #ffffff;
    font-size: 0.95rem;
  }

  .install-buttons {
    display: flex;
    gap: 0.5rem;
  }

  .install-yes,
  .install-no {
    font-size: 0.9rem;
    padding: 0.5rem 1rem;
    min-width: 80px;
  }

  .install-yes {
    background: rgba(76, 175, 80, 0.3);
    border-color: rgba(76, 175, 80, 0.5);
  }

  .install-no {
    background: rgba(255, 255, 255, 0.1);
    border-color: rgba(255, 255, 255, 0.2);
  }

  /* Modal Styles */
  .modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.8);
    backdrop-filter: blur(5px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 2000;
    padding: 1rem;
    animation: fadeIn 0.2s ease;
  }

  @keyframes fadeIn {
    from {
      opacity: 0;
    }
    to {
      opacity: 1;
    }
  }

  .modal-content {
    background: rgba(26, 26, 46, 0.98);
    backdrop-filter: blur(20px);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 20px;
    padding: 2rem;
    max-width: 500px;
    width: 100%;
    box-shadow:
      0 20px 60px rgba(0, 0, 0, 0.5),
      inset 0 1px 0 rgba(255, 255, 255, 0.1);
    position: relative;
    animation: slideUp 0.3s ease;
    max-height: 90vh;
    overflow-y: auto;
  }

  @keyframes slideUp {
    from {
      transform: translateY(50px);
      opacity: 0;
    }
    to {
      transform: translateY(0);
      opacity: 1;
    }
  }

  .modal-close {
    position: absolute;
    top: 1rem;
    right: 1rem;
    width: 36px;
    height: 36px;
    min-width: unset;
    padding: 0;
    border-radius: 50%;
    font-size: 1.8rem;
    line-height: 1;
    background: rgba(255, 255, 255, 0.1);
    border-color: rgba(255, 255, 255, 0.2);
  }

  .modal-content h2 {
    margin: 0 0 1.5rem 0;
    font-size: 1.8rem;
    font-weight: 300;
    color: #ffffff;
    text-align: center;
  }

  .modal-content h3 {
    margin: 0 0 1rem 0;
    font-size: 1.2rem;
    font-weight: 400;
    color: #ffffff;
  }

  .instructions {
    color: #e0e0e0;
  }

  .instructions ol {
    padding-left: 1.5rem;
    margin: 1rem 0;
  }

  .instructions li {
    margin: 0.75rem 0;
    line-height: 1.6;
  }

  .instructions p {
    line-height: 1.6;
    margin: 0.75rem 0;
  }

  .note {
    font-size: 0.9rem;
    color: #b0b0b0;
    font-style: italic;
    margin-top: 1.5rem;
  }

  .share-icon {
    display: inline-block;
    font-size: 1.2rem;
    vertical-align: middle;
  }

  .success-message {
    text-align: center;
    padding: 2rem 0;
  }

  .check-icon {
    display: block;
    font-size: 4rem;
    color: #4caf50;
    margin-bottom: 1rem;
  }

  .success-message p {
    font-size: 1.2rem;
    color: #ffffff;
  }

  .modal-button {
    width: 100%;
    margin-top: 1.5rem;
    background: rgba(76, 175, 80, 0.3);
    border-color: rgba(76, 175, 80, 0.5);
  }

  @media (max-width: 600px) {
    .timer {
      font-size: 3rem;
      padding: 1.5rem 2rem;
    }

    button:not(.info-button):not(.modal-close) {
      font-size: 1.1rem;
      padding: 0.8rem 1.8rem;
      min-width: 120px;
    }

    h1 {
      font-size: 2rem;
    }

    .install-content {
      flex-direction: column;
      text-align: center;
    }

    .modal-content {
      padding: 1.5rem;
      margin: 1rem;
    }

    .modal-content h2 {
      font-size: 1.5rem;
      margin-right: 2rem;
    }
  }
</style>
