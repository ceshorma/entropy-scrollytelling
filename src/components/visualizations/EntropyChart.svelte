<script>
    import { onMount } from "svelte";
    import * as d3 from "d3";

    export let step = 0;

    let svg;
    let width, height;
    let container;

    // 5 categories
    let data = [0.2, 0.2, 0.2, 0.2, 0.2];
    const categories = ["A", "B", "C", "D", "E"];

    $: entropy = -data.reduce(
        (acc, p) => acc + (p > 0 ? p * Math.log2(p) : 0),
        0,
    );
    $: maxEntropy = Math.log2(data.length);
    $: entropyPercent = (entropy / maxEntropy) * 100;

    // Update data based on step (if user hasn't interacted recently? or force it)
    // We'll force it on step change
    $: if (step === 0) {
        // High Entropy
        animateData([0.2, 0.2, 0.2, 0.2, 0.2]);
    } else if (step === 1) {
        // Low Entropy
        animateData([0.02, 0.02, 0.92, 0.02, 0.02]);
    }

    function animateData(targetData) {
        // Use D3 to interpolate the data array
        const i = d3.interpolate(data, targetData);

        d3.select({ t: 0 })
            .transition()
            .duration(1000)
            .ease(d3.easeCubicInOut)
            .tween("data", function () {
                return function (t) {
                    data = i(t);
                    // render() is called reactively when data changes,
                    // but we might want to call it explicitly or rely on Svelte.
                    // Since data is reactive, Svelte will update.
                    // But we are inside a D3 tween, which is outside Svelte's loop usually.
                    // We need to trigger reactivity.
                };
            });
    }

    function handleDrag(event, i) {
        const newY = Math.max(0, Math.min(height, event.y));
        // Invert Y because SVG y=0 is top
        // Bar height = height - y
        // Value = bar_height / scale
        // Actually simpler: map y to 0-1

        // Let's use D3 drag behavior
    }

    onMount(() => {
        width = container.clientWidth;
        height = container.clientHeight;

        render();

        window.addEventListener("resize", () => {
            width = container.clientWidth;
            height = container.clientHeight;
            render();
        });
    });

    function render() {
        if (!svg || !width || !height) return;

        const margin = { top: 50, right: 30, bottom: 50, left: 50 };
        const w = width - margin.left - margin.right;
        const h = height - margin.top - margin.bottom;

        const x = d3
            .scaleBand()
            .domain(d3.range(data.length))
            .range([0, w])
            .padding(0.2);

        const y = d3.scaleLinear().domain([0, 1]).range([h, 0]);

        const s = d3.select(svg);

        // Ensure groups exist
        let g = s.select(".chart-group");
        if (g.empty()) {
            g = s
                .append("g")
                .attr("class", "chart-group")
                .attr("transform", `translate(${margin.left},${margin.top})`);

            g.append("g")
                .attr("class", "x-axis")
                .attr("transform", `translate(0,${h})`);
            g.append("g").attr("class", "y-axis");
        }

        // Axis
        g.select(".x-axis")
            .call(d3.axisBottom(x).tickFormat((i) => categories[i]))
            .attr("color", "#888")
            .style("font-size", "14px");

        g.select(".y-axis").call(d3.axisLeft(y).ticks(5)).attr("color", "#888");

        // Bars
        const bars = g.selectAll(".bar").data(data);

        const barsEnter = bars
            .enter()
            .append("rect")
            .attr("class", "bar")
            .attr("fill", "#ffe600")
            .attr("cursor", "ns-resize");

        // Drag behavior
        const drag = d3
            .drag()
            .on("start", function () {
                d3.select(this).attr("fill", "#ff0055");
            })
            .on("drag", function (event, d) {
                // Get index from the element's data binding in the loop below isn't enough because D3 rebinds data
                // We need to know which bar this is.
                // The data 'd' is the value. We need the index.
                // We can get it from the selection iteration or store it.
                // Simpler: Use the index passed to the each/attr function if we attach there,
                // but d3.drag listener receives (event, d).

                // Let's rely on the fact that we can compute index or attach it.
                // Actually, let's attach the index to the DOM element or use a closure if we were creating per element.
                // But we are using one drag handler.

                // Alternative: Select all bars, and find the index of 'this'.
                const index = g.selectAll(".bar").nodes().indexOf(this);

                const currentY = event.y; // Relative to the drag container (rect? or g?)
                // event.y is relative to the subject, but subject is the rect.
                // We want relative to the 'g'.
                // Use d3.pointer
                const [pointerX, pointerY] = d3.pointer(event, g.node());

                let newVal = y.invert(pointerY);
                newVal = Math.max(0, Math.min(1, newVal));

                updateDataAtIndex(index, newVal);
            })
            .on("end", function () {
                d3.select(this).attr("fill", "#ffe600");
            });

        barsEnter.call(drag);

        bars.merge(barsEnter)
            .attr("x", (d, i) => x(i))
            .attr("y", (d) => y(d))
            .attr("width", x.bandwidth())
            .attr("height", (d) => h - y(d));

        bars.exit().remove();

        // Labels
        const labels = g.selectAll(".label").data(data);

        labels
            .enter()
            .append("text")
            .attr("class", "label")
            .attr("text-anchor", "middle")
            .attr("fill", "#fff")
            .merge(labels)
            .attr("x", (d, i) => x(i) + x.bandwidth() / 2)
            .attr("y", (d) => y(d) - 10)
            .text((d) => d.toFixed(2));

        labels.exit().remove();
    }

    function updateDataAtIndex(index, newValue) {
        const oldValue = data[index];
        const remainder = 1 - newValue;
        const oldRemainder = 1 - oldValue;

        const newData = [...data];
        newData[index] = newValue;

        // If oldRemainder is 0 (it was 1.0), we can't divide by it.
        // We need to distribute the remainder equally or proportionally to something else.
        // If it was 1.0, all others were 0.
        // Now it is < 1.0, so others should increase.
        // Distribute equally among others.

        if (oldRemainder <= 0.0001) {
            const othersCount = data.length - 1;
            const share = remainder / othersCount;
            for (let i = 0; i < data.length; i++) {
                if (i !== index) newData[i] = share;
            }
        } else {
            for (let i = 0; i < data.length; i++) {
                if (i !== index) {
                    newData[i] = data[i] * (remainder / oldRemainder);
                }
            }
        }

        data = newData;
        render();
    }

    $: if (data) {
        // We need to be careful not to cause infinite loops if render updates data (it doesn't)
        // But drag updates data -> render.
        // Reactive statement calls render when data changes.
        // Drag calls updateData -> render.
        // So we might be rendering twice?
        // updateData calls render().
        // data = newData triggers reactivity -> render().
        // It's redundant but safe.
        render();
    }
</script>

<div class="viz-container" bind:this={container}>
    <div class="entropy-meter">
        <div class="label">ENTROP?A (H)</div>
        <div class="bar-bg">
            <div class="bar-fill" style="width: {entropyPercent}%"></div>
        </div>
        <div class="value">{entropy.toFixed(2)} bits</div>
    </div>

    <svg bind:this={svg} width="100%" height="100%"></svg>

    <p class="instruction">Arrastra las barras para cambiar la distribuci?n</p>
</div>

<style>
    .viz-container {
        width: 100%;
        height: 100%;
        background: #0a0a0a;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
    }

    .entropy-meter {
        width: 80%;
        max-width: 600px;
        margin-bottom: 2rem;
        display: flex;
        align-items: center;
        gap: 1rem;
    }

    .label {
        color: #ff0055;
        font-weight: bold;
        width: 100px;
    }

    .bar-bg {
        flex-grow: 1;
        height: 20px;
        background: #333;
        border-radius: 10px;
        overflow: hidden;
    }

    .bar-fill {
        height: 100%;
        background: linear-gradient(90deg, #ffe600, #ff0055);
        transition: width 0.2s;
    }

    .value {
        color: #e0e0e0;
        font-family: monospace;
        font-size: 1.2rem;
        width: 100px;
        text-align: right;
    }

    .instruction {
        color: #555;
        margin-top: 1rem;
    }
</style>
