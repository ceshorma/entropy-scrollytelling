<script>
    import { onMount } from "svelte";
    import * as d3 from "d3";

    export let step = 0;

    let svg;
    let width, height;
    let container;
    let animationFrame;

    // State
    let time = 0;
    let signalX = 0;
    let signalY = 0;
    let mutualInfo = 0;

    // Trails history
    let historyX = [];
    let historyY = [];
    const maxHistory = 20;

    function animate() {
        time += 0.05;

        // Signal X is a sine wave + noise
        const noiseX = (Math.random() - 0.5) * 0.3;
        signalX = Math.sin(time) + noiseX;

        // Signal Y logic
        const noiseY = (Math.random() - 0.5) * 0.3;

        if (step === 0) {
            // Independent
            // Y is a different sine wave
            signalY = Math.sin(time * 1.3 + 2) + noiseY;

            // Mutual Info is low/fluctuating around 0
            mutualInfo = Math.max(0, Math.random() * 0.1);
        } else {
            // Correlated (Mutual Information High)
            // Y follows X with some noise
            signalY = signalX + (Math.random() - 0.5) * 0.2;

            // Mutual Info is high
            // H(Y) - H(Y|X). If Y approx X, H(Y|X) is low (noise).
            // Let's simulate a value around 1.5 - 2.0 bits
            mutualInfo = 1.5 + Math.random() * 0.2;
        }

        // Update history
        historyX.unshift(signalX);
        historyY.unshift(signalY);
        if (historyX.length > maxHistory) historyX.pop();
        if (historyY.length > maxHistory) historyY.pop();

        draw();
        animationFrame = requestAnimationFrame(animate);
    }

    function draw() {
        if (!svg) return;
        const s = d3.select(svg);

        // Setup dimensions
        const cy = height / 2;
        const cx1 = width / 3;
        const cx2 = (2 * width) / 3;
        const scale = 100;

        // Clear
        s.selectAll("*").remove();

        // Axis lines
        s.append("line")
            .attr("x1", 0)
            .attr("y1", cy)
            .attr("x2", width)
            .attr("y2", cy)
            .attr("stroke", "#333")
            .attr("stroke-dasharray", "4");

        // Draw Trails X
        historyX.forEach((val, i) => {
            s.append("circle")
                .attr("cx", cx1)
                .attr("cy", cy - val * scale)
                .attr("r", 20 * (1 - i / maxHistory))
                .attr("fill", "#00f2ff")
                .attr("opacity", 0.3 * (1 - i / maxHistory));
        });

        // Draw Trails Y
        historyY.forEach((val, i) => {
            s.append("circle")
                .attr("cx", cx2)
                .attr("cy", cy - val * scale)
                .attr("r", 20 * (1 - i / maxHistory))
                .attr("fill", "#ff0055")
                .attr("opacity", 0.3 * (1 - i / maxHistory));
        });

        // Main Circle X
        s.append("circle")
            .attr("cx", cx1)
            .attr("cy", cy - signalX * scale)
            .attr("r", 20)
            .attr("fill", "#00f2ff")
            .attr("stroke", "#fff")
            .attr("stroke-width", 2)
            .attr("filter", "url(#glow-cyan)");

        s.append("text")
            .attr("x", cx1)
            .attr("y", cy + 180)
            .attr("text-anchor", "middle")
            .attr("fill", "#00f2ff")
            .attr("font-weight", "bold")
            .text("VARIABLE X");

        // Main Circle Y
        s.append("circle")
            .attr("cx", cx2)
            .attr("cy", cy - signalY * scale)
            .attr("r", 20)
            .attr("fill", "#ff0055")
            .attr("stroke", "#fff")
            .attr("stroke-width", 2)
            .attr("filter", "url(#glow-magenta)");

        s.append("text")
            .attr("x", cx2)
            .attr("y", cy + 180)
            .attr("text-anchor", "middle")
            .attr("fill", "#ff0055")
            .attr("font-weight", "bold")
            .text("VARIABLE Y");

        // Connection line (Visualizing Mutual Info)
        if (step === 1) {
            s.append("line")
                .attr("x1", cx1)
                .attr("y1", cy - signalX * scale)
                .attr("x2", cx2)
                .attr("y2", cy - signalY * scale)
                .attr("stroke", "#ffe600")
                .attr("stroke-width", 4)
                .attr("opacity", 0.8)
                .attr("stroke-linecap", "round");
        }

        // Metrics Display
        const metricsG = s
            .append("g")
            .attr("transform", `translate(${width / 2}, ${cy - 100})`);

        metricsG
            .append("text")
            .attr("text-anchor", "middle")
            .attr("fill", "#888")
            .attr("font-size", "12px")
            .attr("y", -20)
            .text("INFORMACIÓN MUTUA I(X;Y)");

        metricsG
            .append("text")
            .attr("text-anchor", "middle")
            .attr("fill", step === 1 ? "#ffe600" : "#555")
            .attr("font-size", "32px")
            .attr("font-weight", "bold")
            .attr("font-family", "monospace")
            .text(mutualInfo.toFixed(2) + " bits");

        // Filters
        const defs = s.append("defs");

        const f1 = defs.append("filter").attr("id", "glow-cyan");
        f1.append("feGaussianBlur")
            .attr("stdDeviation", "4")
            .attr("result", "coloredBlur");
        const m1 = f1.append("feMerge");
        m1.append("feMergeNode").attr("in", "coloredBlur");
        m1.append("feMergeNode").attr("in", "SourceGraphic");

        const f2 = defs.append("filter").attr("id", "glow-magenta");
        f2.append("feGaussianBlur")
            .attr("stdDeviation", "4")
            .attr("result", "coloredBlur");
        const m2 = f2.append("feMerge");
        m2.append("feMergeNode").attr("in", "coloredBlur");
        m2.append("feMergeNode").attr("in", "SourceGraphic");
    }

    onMount(() => {
        width = container.clientWidth;
        height = container.clientHeight;

        animate();

        const handleResize = () => {
            width = container.clientWidth;
            height = container.clientHeight;
        };
        window.addEventListener("resize", handleResize);

        return () => {
            cancelAnimationFrame(animationFrame);
            window.removeEventListener("resize", handleResize);
        };
    });
</script>

<div class="viz-container" bind:this={container}>
    <svg bind:this={svg} width="100%" height="100%"></svg>
</div>

<style>
    .viz-container {
        width: 100%;
        height: 100%;
        background: #0a0a0a;
    }
</style>
