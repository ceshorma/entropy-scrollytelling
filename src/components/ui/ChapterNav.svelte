<script>
    import { createEventDispatcher } from "svelte";
    import { fade, fly } from "svelte/transition";

    export let steps = [];
    export let currentStep = 0;

    const dispatch = createEventDispatcher();

    // Extract unique chapters to avoid too many dots if steps are granular
    // Or just show all steps? Usually chapters are better for nav.
    // Let's group by chapter.
    $: chapters = steps.reduce((acc, step, index) => {
        const last = acc[acc.length - 1];
        if (!last || last.id !== step.chapter) {
            acc.push({
                id: step.chapter,
                startIndex: index,
                label: getChapterLabel(step.chapter),
            });
        }
        return acc;
    }, []);

    function getChapterLabel(chapterId) {
        const labels = {
            chaos: "El Origen",
            coin: "El Bit",
            entropy: "Entropía",
            mutual: "Info Mutua",
            apps: "Aplicaciones",
            conclusion: "Conclusión",
        };
        return labels[chapterId] || chapterId;
    }

    $: currentChapterId = steps[currentStep]?.chapter;

    function scrollToStep(index) {
        // We can't easily scroll the Scrolly component from here without binding
        // But we can dispatch an event and let App handle it,
        // OR since we bind currentStep in App, changing it might not scroll the page
        // usually scrollytelling libraries drive the step based on scroll position.
        // So "jumping" is tricky. We usually scroll the DOM element into view.

        // For now, let's just dispatch and see if we can implement smooth scroll in App
        dispatch("navigate", { index });

        // Fallback: try to find the element and scroll
        const stepEls = document.querySelectorAll(".step");
        if (stepEls[index]) {
            stepEls[index].scrollIntoView({ behavior: "smooth" });
        }
    }
</script>

<nav class="chapter-nav" transition:fade>
    <ul>
        {#each chapters as chapter, i}
            <li
                class:active={currentChapterId === chapter.id}
                on:click={() => scrollToStep(chapter.startIndex)}
                on:keydown={(e) =>
                    e.key === "Enter" && scrollToStep(chapter.startIndex)}
                role="button"
                tabindex="0"
                aria-label="Ir al capítulo {chapter.label}"
            >
                <div class="dot"></div>
                <span class="label">{chapter.label}</span>
            </li>
        {/each}
    </ul>
</nav>

<style>
    .chapter-nav {
        position: fixed;
        right: 2rem;
        top: 50%;
        transform: translateY(-50%);
        z-index: 100;
        pointer-events: auto;
    }

    ul {
        list-style: none;
        padding: 0;
        margin: 0;
        display: flex;
        flex-direction: column;
        gap: 1.5rem;
    }

    li {
        display: flex;
        align-items: center;
        justify-content: flex-end;
        cursor: pointer;
        position: relative;
        height: 20px;
    }

    .dot {
        width: 8px;
        height: 8px;
        background: rgba(255, 255, 255, 0.2);
        border-radius: 50%;
        transition: all 0.3s ease;
        border: 1px solid transparent;
    }

    .label {
        position: absolute;
        right: 20px;
        opacity: 0;
        transform: translateX(10px);
        transition: all 0.3s ease;
        white-space: nowrap;
        font-size: 0.8rem;
        color: var(--text-color);
        text-transform: uppercase;
        letter-spacing: 0.1em;
        padding-right: 10px;
        pointer-events: none;
        text-shadow: 0 0 5px rgba(0, 0, 0, 0.8);
    }

    li:hover .dot {
        background: var(--text-color);
        transform: scale(1.2);
    }

    li:hover .label {
        opacity: 1;
        transform: translateX(0);
    }

    li.active .dot {
        background: var(--accent-info);
        box-shadow: 0 0 10px var(--accent-info);
        transform: scale(1.5);
        border-color: #fff;
    }

    li.active .label {
        opacity: 1;
        color: var(--accent-info);
        transform: translateX(0);
        font-weight: bold;
    }

    /* Mobile hide */
    @media (max-width: 768px) {
        .chapter-nav {
            right: 1rem;
        }
        .label {
            display: none;
        }
    }
</style>
