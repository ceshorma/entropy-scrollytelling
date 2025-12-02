<script>
    import { onMount } from "svelte";

    export let step = 0;

    $: if (step !== undefined) {
        // React to step changes if we had multiple steps in conclusion
    }

    let container;

    onMount(() => {
        // Maybe some subtle particle effect or just a fade out
    });
</script>

<div class="viz-container" bind:this={container}>
    <div class="content">
        <div class="quote">"La sorpresa contiene valor."</div>
        <div class="dot"></div>
    </div>
</div>

<style>
    .viz-container {
        width: 100%;
        height: 100%;
        background: #000;
        display: flex;
        align-items: center;
        justify-content: center;
        color: #fff;
    }

    .content {
        text-align: center;
        animation: fade-in 2s ease-out;
    }

    .quote {
        font-size: 2rem;
        font-weight: 300;
        margin-bottom: 2rem;
        opacity: 0;
        animation: fade-in 2s ease-out 1s forwards;
    }

    .dot {
        width: 4px;
        height: 4px;
        background: #fff;
        border-radius: 50%;
        margin: 0 auto;
        box-shadow:
            0 0 10px #fff,
            0 0 20px #fff;
        animation: pulse 2s infinite;
    }

    @keyframes fade-in {
        from {
            opacity: 0;
        }
        to {
            opacity: 1;
        }
    }

    @keyframes pulse {
        0% {
            transform: scale(1);
            opacity: 1;
        }
        50% {
            transform: scale(1.5);
            opacity: 0.5;
        }
        100% {
            transform: scale(1);
            opacity: 1;
        }
    }
</style>
