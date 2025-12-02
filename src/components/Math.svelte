<script>
    import katex from "katex";
    import "katex/dist/katex.min.css";

    export let expression = "";
    export let displayMode = false;

    $: html = katex.renderToString(expression, {
        displayMode,
        throwOnError: false,
    });
</script>

{@html html}
