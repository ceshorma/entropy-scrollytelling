<script>
  import { onMount } from 'svelte';
  
  export let value = undefined;

  let container;
  let steps = [];

  onMount(() => {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          const index = steps.indexOf(entry.target);
          if (index !== -1) {
            value = index;
          }
        }
      });
    }, {
      root: null,
      rootMargin: '-40% 0px -40% 0px',
      threshold: 0
    });

    // Find all immediate children with class 'step'
    steps = Array.from(container.querySelectorAll('.step'));
    steps.forEach(step => observer.observe(step));

    return () => observer.disconnect();
  });
</script>

<div bind:this={container} class="scrolly-container">
  <slot />
</div>

<style>
  .scrolly-container {
    position: relative;
    padding-bottom: 50vh; /* Add padding to allow scrolling past the last item */
  }
</style>
