<script>
    import { onMount } from "svelte";
    import * as d3 from "d3";

    export let step = 0;

    let container;
    let width, height;
    let svg;
    let simulation;
    let particles = [];

    const chars =
        "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*()";

    function initParticles() {
        if (!width || !height) return;

        // Create random particles
        particles = d3.range(150).map((i) => ({
            id: i,
            x: Math.random() * width,
            y: Math.random() * height,
            char: chars[Math.floor(Math.random() * chars.length)],
            type: "chaos", // chaos, transforming, bit
            vx: (Math.random() - 0.5) * 2,
            vy: (Math.random() - 0.5) * 2,
            history: [], // For trails
        }));
    }

    function drawFilter() {
        const s = d3.select(svg);

        // Remove existing filter if any
        s.select(".filter-group").remove();

        if (step >= 1) {
            const g = s
                .insert("g", ":first-child") // Put behind particles
                .attr("class", "filter-group")
                .attr("opacity", 0);

            const cx = width / 2;
            const cy = height / 2;
            const size = 60;

            // Funnel shape
            const funnelPath = d3.path();
            funnelPath.moveTo(cx - size * 2, cy - size * 2); // Top Left
            funnelPath.lineTo(cx + size * 2, cy - size * 2); // Top Right
            funnelPath.lineTo(cx + size * 0.5, cy + size); // Bottom Right (neck)
            funnelPath.lineTo(cx + size * 0.5, cy + size * 3); // Tube Right
            funnelPath.lineTo(cx - size * 0.5, cy + size * 3); // Tube Left
            funnelPath.lineTo(cx - size * 0.5, cy + size); // Bottom Left (neck)
            funnelPath.closePath();

            g.append("path")
                .attr("d", funnelPath.toString())
                .attr("fill", "none")
                .attr("stroke", "#00f2ff")
                .attr("stroke-width", 2)
                .attr("filter", "url(#glow)");

            // Add glow filter def
            const defs = s.append("defs");
            const filter = defs.append("filter").attr("id", "glow");
            filter
                .append("feGaussianBlur")
                .attr("stdDeviation", "2.5")
                .attr("result", "coloredBlur");
            const feMerge = filter.append("feMerge");
            feMerge.append("feMergeNode").attr("in", "coloredBlur");
            feMerge.append("feMergeNode").attr("in", "SourceGraphic");

            g.transition().duration(1000).attr("opacity", 1);
        }
    }

    function updateViz() {
        if (!svg) return;

        drawFilter();

        // Update particles visual state
        const p = d3
            .select(svg)
            .selectAll(".particle")
            .data(particles, (d) => d.id);

        const enter = p
            .enter()
            .append("text")
            .attr("class", "particle")
            .attr("text-anchor", "middle")
            .attr("font-family", "monospace")
            .attr("font-size", "14px")
            .attr("fill", "#ff0055") // Chaos color
            .text((d) => d.char);

        // Simulation Logic
        if (simulation) simulation.stop();

        if (step === 0) {
            // CHAOS MODE
            simulation = d3
                .forceSimulation(particles)
                .force("charge", d3.forceManyBody().strength(-10))
                .force("center", null)
                .velocityDecay(0.4)
                .on("tick", ticked);

            d3.selectAll(".particle")
                .transition()
                .duration(500)
                .attr("fill", "#ff0055")
                .text((d) => d.char); // Reset chars
        } else if (step === 1) {
            // FILTERING MODE
            // Pull to center/funnel
            simulation = d3
                .forceSimulation(particles)
                .force("charge", d3.forceManyBody().strength(-2))
                .force("x", d3.forceX(width / 2).strength(0.1))
                .force("y", d3.forceY(height / 2 - 50).strength(0.1))
                .velocityDecay(0.3)
                .on("tick", () => {
                    // Custom logic: if near center, transform
                    particles.forEach((d) => {
                        const dx = d.x - width / 2;
                        const dy = d.y - height / 2;
                        const dist = Math.sqrt(dx * dx + dy * dy);

                        if (dist < 50 && d.type !== "bit") {
                            d.type = "bit";
                            d.char = Math.random() > 0.5 ? "1" : "0";
                        }
                    });

                    // Update text for transformed particles
                    d3.selectAll(".particle")
                        .text((d) => d.char)
                        .attr("fill", (d) =>
                            d.type === "bit" ? "#00f2ff" : "#ff0055",
                        );

                    ticked();
                });
        } else if (step >= 2) {
            // STREAM MODE (Binary)
            // Force them into a stream/grid

            // First ensure all are bits
            particles.forEach((d) => {
                d.type = "bit";
                d.char =
                    d.char === "0" || d.char === "1"
                        ? d.char
                        : Math.random() > 0.5
                          ? "1"
                          : "0";
            });

            d3.selectAll(".particle")
                .text((d) => d.char)
                .transition()
                .duration(500)
                .attr("fill", "#00f2ff");

            simulation = d3
                .forceSimulation(particles)
                .force("x", d3.forceX(width / 2).strength(0.2))
                .force(
                    "y",
                    d3
                        .forceY((d) => (d.id % 20) * 30 - height / 2 + 200)
                        .strength(0.05),
                )
                .force("collide", d3.forceCollide(12))
                .velocityDecay(0.2)
                .on("tick", ticked);
        }

        simulation.alpha(1).restart();
    }

    function ticked() {
        d3.selectAll(".particle")
            .attr("x", (d) => d.x)
            .attr("y", (d) => d.y);
    }

    onMount(() => {
        width = container.clientWidth;
        height = container.clientHeight;
        initParticles();
        updateViz();

        const handleResize = () => {
            width = container.clientWidth;
            height = container.clientHeight;
            initParticles();
            updateViz();
        };

        window.addEventListener("resize", handleResize);

        return () => {
            window.removeEventListener("resize", handleResize);
            if (simulation) simulation.stop();
        };
    });

    $: if (step !== undefined && width) {
        updateViz();
    }
</script>

<div class="viz-container" bind:this={container}>
    <svg bind:this={svg} width="100%" height="100%"></svg>
</div>

<style>
    .viz-container {
        width: 100%;
        height: 100%;
        background: radial-gradient(circle at center, #1a1a1a 0%, #0a0a0a 100%);
    }
</style>
