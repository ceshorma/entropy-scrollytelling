<script>
    import { createEventDispatcher } from "svelte";

    export let step = 0; // 0: Fair, 1: Biased

    let result = null;
    let flipping = false;
    let info = "0.00";
    let showFlash = false;
    let history = [];

    // Logic:
    // Step 0 (Fair): p(Heads) = 0.5. Info = 1 bit.
    // Step 1 (Biased): p(Heads) = 0.05. Info = 4.32 bits.

    $: isBiased = step > 0;
    $: probability = isBiased ? 0.05 : 0.5;

    // Reset history when step changes? Maybe not, interesting to see the shift.
    // Actually, let's reset to avoid confusion.
    $: if (step !== undefined) {
        // history = [];
        // Better: keep history but mark where bias started?
        // Let's just keep it simple.
    }

    $: headsCount = history.filter((h) => h === "HEADS").length;
    $: tailsCount = history.filter((h) => h === "TAILS").length;
    $: total = history.length;
    $: headsPct = total ? (headsCount / total) * 100 : 0;
    $: tailsPct = total ? (tailsCount / total) * 100 : 0;

    function flip() {
        if (flipping) return;
        flipping = true;
        result = null;
        showFlash = false;

        // Animate
        setTimeout(() => {
            const rand = Math.random();
            // If biased, Heads is rare (0.05)
            const isHeads = rand < probability;

            result = isHeads ? "HEADS" : "TAILS";
            history = [...history, result];

            const p = isHeads ? probability : 1 - probability;
            const i = -Math.log2(p);

            info = i.toFixed(2);

            if (isHeads && isBiased) {
                showFlash = true; // High surprise!
                setTimeout(() => (showFlash = false), 500);
            }

            flipping = false;
        }, 1000);
    }
</script>

<div class="container">
    {#if showFlash}
        <div class="flash"></div>
    {/if}

    <div class="main-content">
        <div
            class="coin-wrapper"
            on:click={flip}
            on:keydown={(e) => (e.key === "Enter" || e.key === " ") && flip()}
            role="button"
            tabindex="0"
            aria-label="Lanzar moneda"
        >
            <div class="coin" class:flipping>
                <div class="side front">
                    <img src="/Assets/coin.svg" alt="Coin" />
                </div>
                <div class="side back">
                    {#if result === "HEADS"}
                        <div class="result heads">H</div>
                    {:else if result === "TAILS"}
                        <div class="result tails">T</div>
                    {:else}
                        <div class="result">?</div>
                    {/if}
                </div>
            </div>
        </div>

        <div class="stats-panel">
            <div class="stat-row">
                <div class="stat-box">
                    <span class="label">Probabilidad (H)</span>
                    <span class="value">{probability}</span>
                </div>
                <div class="stat-box">
                    <span class="label">Información</span>
                    <span
                        class="value highlight"
                        class:high-surprise={parseFloat(info) > 2}
                    >
                        {info} bits
                    </span>
                </div>
            </div>

            {#if total > 0}
                <div class="histogram">
                    <div class="hist-label">Historial ({total})</div>
                    <div class="bars">
                        <div class="bar-group">
                            <div class="bar-label">H</div>
                            <div class="bar-track">
                                <div
                                    class="bar-fill heads"
                                    style="width: {headsPct}%"
                                ></div>
                            </div>
                            <div class="bar-val">{headsCount}</div>
                        </div>
                        <div class="bar-group">
                            <div class="bar-label">T</div>
                            <div class="bar-track">
                                <div
                                    class="bar-fill tails"
                                    style="width: {tailsPct}%"
                                ></div>
                            </div>
                            <div class="bar-val">{tailsCount}</div>
                        </div>
                    </div>
                </div>
            {/if}
        </div>
    </div>

    <p class="instruction">Haz click en la moneda para lanzar</p>
</div>

<style>
    .container {
        width: 100%;
        height: 100%;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        background: #0a0a0a;
        position: relative;
        overflow: hidden;
    }

    .main-content {
        display: flex;
        align-items: center;
        gap: 4rem;
    }

    .coin-wrapper {
        width: 200px;
        height: 200px;
        perspective: 1000px;
        cursor: pointer;
    }

    .coin {
        width: 100%;
        height: 100%;
        position: relative;
        transform-style: preserve-3d;
        transition: transform 1s ease-out;
    }

    .coin.flipping {
        transform: rotateY(720deg) rotateX(360deg);
    }

    .side {
        position: absolute;
        width: 100%;
        height: 100%;
        backface-visibility: hidden;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        background: #222;
        border: 4px solid #e0e0e0;
        box-shadow: 0 0 20px rgba(255, 255, 255, 0.1);
    }

    .side.back {
        transform: rotateY(180deg);
        background: #e0e0e0;
        color: #0a0a0a;
    }

    .result {
        font-size: 5rem;
        font-weight: bold;
    }

    .result.heads {
        color: #ff0055;
    }
    .result.tails {
        color: #0a0a0a;
    }

    .stats-panel {
        display: flex;
        flex-direction: column;
        gap: 2rem;
        min-width: 250px;
    }

    .stat-row {
        display: flex;
        gap: 2rem;
    }

    .stat-box {
        display: flex;
        flex-direction: column;
    }

    .label {
        font-size: 0.8rem;
        text-transform: uppercase;
        letter-spacing: 0.1em;
        color: #888;
        margin-bottom: 0.5rem;
    }

    .value {
        font-size: 2rem;
        font-weight: bold;
        color: #e0e0e0;
    }

    .value.highlight {
        color: #00f2ff;
        transition: color 0.3s;
    }

    .value.high-surprise {
        color: #ff0055;
        text-shadow: 0 0 15px rgba(255, 0, 85, 0.6);
    }

    .instruction {
        color: #555;
        font-size: 0.9rem;
        margin-top: 3rem;
    }

    .flash {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: radial-gradient(
            circle,
            rgba(0, 242, 255, 0.8) 0%,
            rgba(0, 0, 0, 0) 70%
        );
        opacity: 0.8;
        animation: flash-anim 0.5s ease-out forwards;
        pointer-events: none;
        z-index: 10;
        mix-blend-mode: screen;
    }

    @keyframes flash-anim {
        0% {
            opacity: 0.8;
            transform: scale(0.8);
        }
        100% {
            opacity: 0;
            transform: scale(1.5);
        }
    }

    img {
        width: 60%;
        height: 60%;
        filter: invert(1);
    }

    /* Histogram Styles */
    .histogram {
        background: rgba(255, 255, 255, 0.05);
        padding: 1rem;
        border-radius: 8px;
    }

    .hist-label {
        font-size: 0.8rem;
        color: #888;
        margin-bottom: 0.5rem;
        text-transform: uppercase;
    }

    .bar-group {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        margin-bottom: 0.5rem;
    }

    .bar-label {
        width: 20px;
        font-weight: bold;
        color: #888;
    }

    .bar-track {
        flex: 1;
        height: 8px;
        background: rgba(255, 255, 255, 0.1);
        border-radius: 4px;
        overflow: hidden;
    }

    .bar-fill {
        height: 100%;
        transition: width 0.3s ease;
    }

    .bar-fill.heads {
        background: #ff0055;
    }
    .bar-fill.tails {
        background: #e0e0e0;
    }

    .bar-val {
        width: 30px;
        text-align: right;
        font-size: 0.9rem;
        color: #e0e0e0;
    }

    @media (max-width: 768px) {
        .main-content {
            flex-direction: column;
            gap: 2rem;
        }
    }
</style>
