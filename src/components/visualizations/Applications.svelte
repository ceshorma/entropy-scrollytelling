<script>
    import { onMount } from "svelte";
    import * as d3 from "d3";

    export let step = 0;

    let svg;
    let width, height;
    let container;
    let tooltip;

    // Real Spanish Words (Top 20)
    const spanishWords = [
        "de",
        "la",
        "que",
        "el",
        "en",
        "y",
        "a",
        "los",
        "se",
        "del",
        "las",
        "un",
        "por",
        "con",
        "no",
        "una",
        "su",
        "para",
        "es",
        "al",
    ];

    // Zipf Data (Log-Log)
    const zipfData = d3.range(1, 100).map((rank) => ({
        rank,
        freq: 1000 / rank,
        word: rank <= 20 ? spanishWords[rank - 1] : "",
        info: Math.log2(rank * 10).toFixed(2), // Fake info content
    }));

    // Market Data (Time Series)
    // Generate a random walk
    let marketData = [];
    function generateMarketData() {
        let price = 100;
        marketData = d3.range(100).map((t) => {
            const change = (Math.random() - 0.5) * 5;
            price += change;
            return { t, price };
        });
    }
    generateMarketData();

    function render() {
        if (!svg || !width || !height) return;

        const s = d3.select(svg);

        // Ensure groups exist
        let g = s.select(".viz-group");
        if (g.empty()) {
            g = s
                .append("g")
                .attr("class", "viz-group")
                .attr("transform", `translate(50, 50)`);

            g.append("g")
                .attr("class", "x-axis")
                .attr("transform", `translate(0,${height - 100})`);
            g.append("g").attr("class", "y-axis");
            g.append("text")
                .attr("class", "title")
                .attr("text-anchor", "middle")
                .attr("fill", "#e0e0e0")
                .style("font-size", "1.5rem");

            // Path for line
            g.append("path")
                .attr("class", "line-path")
                .attr("fill", "none")
                .attr("stroke-width", 2);
        }

        const w = width - 100;
        const h = height - 100;
        const t = d3.transition().duration(1500).ease(d3.easeCubicInOut);

        if (step === 0) {
            // Zipf's Law (Log-Log)
            const x = d3.scaleLog().domain([1, 100]).range([0, w]);
            const y = d3.scaleLog().domain([10, 1000]).range([h, 0]);

            // Update Axes
            g.select(".x-axis")
                .transition(t)
                .call(d3.axisBottom(x).ticks(5, "~s"));
            g.select(".y-axis")
                .transition(t)
                .call(d3.axisLeft(y).ticks(5, "~s"));
            g.select(".title")
                .transition(t)
                .attr("x", w / 2)
                .attr("y", -20)
                .text("Ley de Zipf (Lenguaje)");

            // Data Join for Circles
            const circles = g.selectAll(".dot").data(zipfData);

            circles
                .enter()
                .append("circle")
                .attr("class", "dot")
                .attr("r", 0)
                .merge(circles)
                .on("mouseover", function (event, d) {
                    d3.select(this).attr("fill", "#00f2ff").attr("r", 8);
                    if (d.word) {
                        tooltip.style.opacity = 1;
                        tooltip.innerHTML = `
                            <strong>"${d.word}"</strong><br>
                            Rango: ${d.rank}<br>
                            Info: ${d.info} bits
                        `;
                        tooltip.style.left = event.pageX + 10 + "px";
                        tooltip.style.top = event.pageY - 10 + "px";
                    }
                })
                .on("mouseout", function () {
                    d3.select(this).attr("fill", "#ffe600").attr("r", 4);
                    tooltip.style.opacity = 0;
                })
                .transition(t)
                .attr("cx", (d) => x(d.rank))
                .attr("cy", (d) => y(d.freq))
                .attr("r", 4)
                .attr("fill", "#ffe600")
                .attr("opacity", 0.7);

            circles.exit().transition(t).attr("r", 0).remove();

            // Hide Line
            g.select(".line-path").transition(t).attr("opacity", 0);

            // Labels
            const labels = g
                .selectAll(".label-text")
                .data(zipfData.slice(0, 5)); // Top 5 labels
            labels
                .enter()
                .append("text")
                .attr("class", "label-text")
                .merge(labels)
                .transition(t)
                .attr("x", (d) => x(d.rank) + 10)
                .attr("y", (d) => y(d.freq))
                .attr("fill", "#e0e0e0")
                .text((d) => d.word)
                .attr("opacity", 1);
            labels.exit().transition(t).attr("opacity", 0).remove();
        } else {
            // Market (Time Series)
            const x = d3.scaleLinear().domain([0, 100]).range([0, w]);
            const y = d3
                .scaleLinear()
                .domain([
                    d3.min(marketData, (d) => d.price),
                    d3.max(marketData, (d) => d.price),
                ])
                .range([h, 0]);

            // Update Axes
            g.select(".x-axis").transition(t).call(d3.axisBottom(x));
            g.select(".y-axis").transition(t).call(d3.axisLeft(y));
            g.select(".title")
                .transition(t)
                .attr("x", w / 2)
                .attr("y", -20)
                .text("Eficiencia de Mercado (Random Walk)");

            const circles = g.selectAll(".dot").data(marketData);

            circles
                .enter()
                .append("circle")
                .attr("class", "dot")
                .attr("r", 0)
                .merge(circles)
                .on("mouseover", null) // Remove tooltip listeners
                .on("mouseout", null)
                .transition(t)
                .attr("cx", (d) => x(d.t))
                .attr("cy", (d) => y(d.price))
                .attr("r", 2) // Smaller dots
                .attr("fill", "#00f2ff")
                .attr("opacity", 0.5);

            // Show Line
            const line = d3
                .line()
                .x((d) => x(d.t))
                .y((d) => y(d.price))
                .curve(d3.curveMonotoneX);

            g.select(".line-path")
                .datum(marketData)
                .transition(t)
                .attr("opacity", 1)
                .attr("d", line)
                .attr("stroke", "#00f2ff");

            // Hide Labels
            g.selectAll(".label-text")
                .transition(t)
                .attr("opacity", 0)
                .remove();
        }
    }

    onMount(() => {
        width = container.clientWidth;
        height = container.clientHeight;
        render();

        const handleResize = () => {
            width = container.clientWidth;
            height = container.clientHeight;
            render();
        };

        window.addEventListener("resize", handleResize);

        return () => {
            window.removeEventListener("resize", handleResize);
        };
    });

    $: if (step !== undefined && width) {
        render();
    }
</script>

<div class="viz-container" bind:this={container}>
    <svg bind:this={svg} width="100%" height="100%"></svg>
    <div class="tooltip" bind:this={tooltip}></div>
</div>

<style>
    .viz-container {
        width: 100%;
        height: 100%;
        background: #0a0a0a;
        position: relative;
    }

    .tooltip {
        position: fixed;
        background: rgba(0, 0, 0, 0.9);
        border: 1px solid #333;
        padding: 0.5rem;
        border-radius: 4px;
        pointer-events: none;
        opacity: 0;
        transition: opacity 0.2s;
        font-size: 0.9rem;
        color: #e0e0e0;
        z-index: 100;
        backdrop-filter: blur(4px);
    }
</style>
