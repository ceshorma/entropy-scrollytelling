<script>
  import Scrolly from "./components/Scrolly.svelte";
  import ChaosToBit from "./components/visualizations/ChaosToBit.svelte";
  import CoinFlip from "./components/visualizations/CoinFlip.svelte";
  import EntropyChart from "./components/visualizations/EntropyChart.svelte";
  import MutualInfo from "./components/visualizations/MutualInfo.svelte";
  import Applications from "./components/visualizations/Applications.svelte";
  import Conclusion from "./components/visualizations/Conclusion.svelte";
  import MathLatex from "./components/Math.svelte";
  import ChapterNav from "./components/ui/ChapterNav.svelte";

  let currentStep = 0;

  // Data for each step
  const steps = [
    // Chapter 1: Introduction (Chaos to Bit)
    {
      id: "intro",
      chapter: "chaos",
      vizStep: 0,
      content: `
        <h1>Teoría de la Información</h1>
        <h2>Una narrativa conceptual</h2>
        <p>A mediados del siglo XX, la comunicación humana enfrentaba un límite físico. El telégrafo y el teléfono conectaban al mundo, pero nadie sabía cómo medir lo que viajaba por los cables.</p>
        <p>Faltaba una pregunta fundamental: <strong>¿Cuánta "información" contiene un mensaje?</strong></p>
      `,
    },
    {
      id: "shannon",
      chapter: "chaos",
      vizStep: 0,
      content: `
        <h3>El Origen del Concepto</h3>
        <p>Claude E. Shannon, en su artículo de 1948 <em>A Mathematical Theory of Communication</em> <span class="citation" data-tooltip="Shannon, C. E. (1948). A Mathematical Theory of Communication. Bell System Technical Journal.">[1]</span>, reformuló esta cuestión de manera radical.</p>
        <p>Decidió separar el <strong>significado</strong> de la <strong>estructura</strong>. No le interesaba qué decía el mensaje, sino qué tan <em>impredecible</em> era.</p>
      `,
    },
    {
      id: "filtering",
      chapter: "chaos",
      vizStep: 1,
      content: `
        <h3>Del Caos al Orden</h3>
        <p>Para Shannon, la información nace de la incertidumbre. Un mensaje que ya esperas no te dice nada nuevo.</p>
        <p>Su objetivo era diseñar sistemas que transmitieran datos con la menor pérdida posible, filtrando el ruido y convirtiendo lo caótico en símbolos discretos.</p>
      `,
    },
    {
      id: "digital",
      chapter: "chaos",
      vizStep: 2,
      content: `
        <h3>El Bit</h3>
        <p>Así nació el <strong>bit</strong>: la unidad fundamental de sorpresa. Una elección binaria entre 0 y 1.</p>
        <p>Esta abstracción permitió unificar todas las formas de comunicación bajo un mismo lenguaje matemático.</p>
      `,
    },
    // Chapter 2: The Bit (Coin)
    {
      id: "coin-intro",
      chapter: "coin",
      vizStep: 0,
      content: `
        <h3>Midiendo la Sorpresa</h3>
        <p>Shannon define la <span class="tooltip" data-tooltip="Magnitud que cuantifica la reducción de incertidumbre al conocer un evento.">información</span> asociada a un símbolo como:</p>
        <div class="math-block"><math-latex expression="I(x) = - \\log p(x)" displayMode={true} /></div>
        <p><strong>Justificación estructural</strong> <span class="citation" data-tooltip="Shannon (1948) demuestra que la función logarítmica es la única que satisface los axiomas de aditividad y continuidad.">[2]</span>:</p>
        <ul>
          <li>Debe disminuir al aumentar la probabilidad: un símbolo obvio comunica menos.</li>
          <li>Debe ser aditiva para eventos independientes.</li>
        </ul>
        <p>Lanza esta moneda. Es justa (50/50). <math-latex expression="I = 1" /> bit.</p>
      `,
    },
    {
      id: "coin-biased",
      chapter: "coin",
      vizStep: 1,
      content: `
        <h3>Eventos Raros</h3>
        <p>Ahora imagina una moneda trucada (95% Cruz, 5% Cara).</p>
        <p>Si sale Cruz, no te sorprendes. Pero si sale Cara...</p>
        <p><strong>El número de bits refleja la sorpresa.</strong> Un evento raro contiene mucha más información (<math-latex expression="I \\approx 4.32" /> bits).</p>
        <p><em>Intenta sacar Cara...</em></p>
      `,
    },
    // Chapter 3: Entropy
    {
      id: "entropy-high",
      chapter: "entropy",
      vizStep: 0,
      content: `
        <h3>Entropía: La Incertidumbre Promedio</h3>
        <p>La <span class="tooltip" data-tooltip="Promedio de información (sorpresa) ponderado por la probabilidad de cada evento.">entropía</span> (<math-latex expression="H" />) es el valor esperado de la información. Representa la cantidad promedio de sorpresa del sistema.</p>
        <div class="math-block"><math-latex expression="H(X) = -\\sum p(x) \\log p(x)" displayMode={true} /></div>
        <p>Cuando todo es igual de probable (caos total), la entropía es máxima.</p>
        <p>Esta definición conecta directamente con la termodinámica estadística de Boltzmann <span class="citation" data-tooltip="Jaynes, E. T. (1957). Information Theory and Statistical Mechanics.">[3]</span>.</p>
      `,
    },
    {
      id: "entropy-low",
      chapter: "entropy",
      vizStep: 1,
      content: `
        <h3>Orden y Estructura</h3>
        <p>Si el sistema es predecible (una opción es muy probable), la entropía baja.</p>
        <p>Se interpreta como el <strong>mínimo número de bits promedio</strong> necesarios para codificar la fuente.</p>
        <p><strong>Prueba arrastrar las barras</strong> para ver cómo cambia la entropía al concentrar la probabilidad.</p>
      `,
    },
    // Chapter 4: Mutual Information
    {
      id: "mutual-indep",
      chapter: "mutual",
      vizStep: 0,
      content: `
        <h3>Información Mutua</h3>
        <div class="math-block"><math-latex expression="I(X;Y) = H(Y) - H(Y|X)" displayMode={true} /></div>
        <p>Esta fórmula indica cuánta incertidumbre reduce conocer <math-latex expression="X" /> respecto de <math-latex expression="Y" />.</p>
        <p>Es la medida central para determinar dependencia estadística <span class="citation" data-tooltip="Cover, T. M., & Thomas, J. A. (2006). Elements of Information Theory.">[4]</span>.</p>
        <p>Aquí, X e Y son <span class="tooltip" data-tooltip="El conocimiento de una variable no aporta información sobre la otra.">independientes</span>. Conocer X no te dice nada sobre Y. Información Mutua = 0.</p>
      `,
    },
    {
      id: "mutual-dep",
      chapter: "mutual",
      vizStep: 1,
      content: `
        <h3>Conexiones Invisibles</h3>
        <p>Pero si están correlacionadas, X reduce la incertidumbre de Y.</p>
        <p>En <strong>neurociencia</strong>, el cerebro parece implementar un "código de entropía mínima", reduciendo la redundancia sensorial para optimizar energía <span class="citation" data-tooltip="Barlow, H. B. (1961). Possible principles underlying the transformation of sensory messages.">[5]</span>.</p>
      `,
    },
    // Chapter 5: Applications
    {
      id: "app-zipf",
      chapter: "apps",
      vizStep: 0,
      content: `
        <h3>El Lenguaje Humano</h3>
        <p>Los idiomas naturales equilibran eficiencia y redundancia.</p>
        <p><strong><span class="tooltip" data-tooltip="La frecuencia de una palabra es inversamente proporcional a su rango en la tabla de frecuencias.">Ley de Zipf</span></strong> <span class="citation" data-tooltip="Zipf, G. K. (1949). Human Behavior and the Principle of Least Effort.">[6]</span>: Las palabras más frecuentes ("de", "el") son cortas. Siguen una ley de potencias.</p>
        <p>Las palabras raras ("fotosíntesis") son largas y cargadas de información. Esto minimiza el esfuerzo comunicativo total.</p>
      `,
    },
    {
      id: "app-market",
      chapter: "apps",
      vizStep: 1,
      content: `
        <h3>El Mercado y el Ruido</h3>
        <p>En finanzas, la entropía nos ayuda a entender la eficiencia.</p>
        <p>Un <strong>mercado eficiente</strong> incorpora toda la información al instante. Los precios se mueven como un "camino aleatorio" (Random Walk), maximizando la entropía <span class="citation" data-tooltip="Fama, E. F. (1970). Efficient Capital Markets.">[7]</span>.</p>
        <p>Si el mercado fuera predecible (baja entropía), significaría que hay ineficiencias explotables.</p>
      `,
    },
    // Conclusion
    {
      id: "conclusion",
      chapter: "conclusion",
      vizStep: 0,
      content: `
        <h3>Conclusión</h3>
        <p>La teoría de la información proporciona un lenguaje matemático para describir una idea muy humana: <strong>la sorpresa contiene valor</strong>.</p>
        <p>Todo sistema que aprenda, comunique o decida debe enfrentar la tensión entre incertidumbre y estructura.</p>
        <p>Al estudiar información, estudiamos los límites fundamentales de lo que puede conocerse.</p>
      `,
    },
  ];

  // Reactive logic to determine active chapter/viz
  $: activeStepData = steps[currentStep] || steps[0];
</script>

<main>
  <div class="viz-column">
    {#key activeStepData.chapter}
      <div class="viz-wrapper">
        {#if activeStepData.chapter === "chaos"}
          <ChaosToBit step={activeStepData.vizStep} />
        {:else if activeStepData.chapter === "coin"}
          <CoinFlip step={activeStepData.vizStep} />
        {:else if activeStepData.chapter === "entropy"}
          <EntropyChart step={activeStepData.vizStep} />
        {:else if activeStepData.chapter === "mutual"}
          <MutualInfo step={activeStepData.vizStep} />
        {:else if activeStepData.chapter === "apps"}
          <Applications step={activeStepData.vizStep} />
        {:else if activeStepData.chapter === "conclusion"}
          <Conclusion />
        {/if}
      </div>
    {/key}
  </div>

  <div class="scrolly-column">
    <Scrolly bind:value={currentStep}>
      {#each steps as step, i}
        <div class="step" class:active={currentStep === i}>
          <div class="step-content">
            {@html step.content}
          </div>
        </div>
      {/each}
      <div class="step spacer"></div>
    </Scrolly>
  </div>

  <ChapterNav {steps} {currentStep} />
</main>

<style>
  main {
    display: grid;
    grid-template-columns: 1fr 1fr;
    width: 100%;
    min-height: 100vh;
  }

  .viz-column {
    position: sticky;
    top: 0;
    height: 100vh;
    width: 100%;
    overflow: hidden;
  }

  .viz-wrapper {
    width: 100%;
    height: 100%;
  }

  .scrolly-column {
    position: relative;
    z-index: 10;
  }

  .spacer {
    height: 50vh;
  }

  @media (max-width: 768px) {
    main {
      grid-template-columns: 1fr;
    }

    .viz-column {
      position: fixed;
      z-index: 0;
      opacity: 0.4;
    }

    .scrolly-column {
      margin-top: 50vh;
    }
  }
</style>
