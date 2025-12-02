# Teoría de la información: una narrativa conceptual

## 1. El origen del concepto

La teoría de la información nace en un contexto muy preciso: la necesidad de entender, cuantificar y optimizar la transmisión de mensajes en sistemas de comunicación. A mediados del siglo XX, la proliferación del telégrafo, el teléfono y los primeros computadores sugería que la comunicación podía formalizarse matemáticamente. Sin embargo, faltaba una pregunta fundamental: ¿cuánta “información” contiene un mensaje? 

Claude E. Shannon, en su artículo de 1948 *A Mathematical Theory of Communication*, reformuló esta cuestión de manera radical. Hasta entonces, la palabra “información” era ambigua y dependiente del significado. Shannon decidió separar significado de estructura. No le interesaba qué decía el mensaje, sino qué impredecible era. Su motivación técnica era clara: diseñar sistemas que transmitieran datos con la menor pérdida posible, incluso bajo ruido, y hacerlo de forma óptima.

La teoría de Shannon transformó un problema ingenieril —ruido, eficiencia, error— en un marco matemático general aplicable a áreas tan diversas como biología, economía, estadística, física y, más recientemente, inteligencia artificial.

## 2. Definiciones formales y construcción matemática

### 2.1. Variable aleatoria y distribución de probabilidad

La teoría parte de un objeto simple: una variable aleatoria discreta $X$ que toma valores $x_1, x_2, …, x_n$ con probabilidades $p(x_i)$.

El supuesto estructural es que un mensaje es una realización de tal variable. La información no reside en el símbolo en sí, sino en cuán probable era recibirlo.

### 2.2. Información de un símbolo

Shannon define la información asociada a un símbolo como:

$$I(x) = -log p(x)$$

**Justificación estructural:**

- Debe disminuir al aumentar la probabilidad: un símbolo obvio comunica menos.
- Debe ser aditiva para eventos independientes: si dos eventos independientes ocurren juntos, su información se suma.
- Debe ser no negativa.

La única función que satisface estos requisitos, salvo constante, es el logaritmo.

**Ejemplo:**
- Si un carácter aparece con probabilidad $p = 1/2$, su información es $I = 1$ bit.
- Si aparece con $p = 1/1024$, su información es $I = 10$ bits.

El número de bits refleja la sorpresa.

### 2.3. Entropía

La entropía es el valor esperado de la información:

$$H(X) = -∑_{i=1}^{n} p(x_i) log p(x_i)$$

**Justificación estructural:**

- Representa la cantidad promedio de sorpresa del sistema.
- Es la única medida que satisface continuidad, simetría y la relación de aditividad en sistemas compuestos (axiomas de Shannon).
- Se interpreta como el mínimo número de bits promedio necesarios para codificar la fuente.

**Ejemplo (lanzamiento de moneda):**

- Moneda justa: $H = 1$ bit.
- Moneda sesgada 99%-1%: $H ≈ 0.08$ bits (casi todo es predecible).

### 2.4. Entropía conjunta, condicional y mutua

**Entropía conjunta**
$$H(X,Y) = -∑_{x,y} p(x,y) log p(x,y)$$
Mide la incertidumbre total de un sistema compuesto.

**Entropía condicional**
$$H(Y|X) = H(X,Y) - H(X)$$
Mide la incertidumbre restante sobre $Y$ cuando ya se conoce $X$.

**Información mutua**
$$I(X;Y) = H(Y) - H(Y|X)$$
Esta fórmula indica cuánta incertidumbre reduce conocer $X$ respecto de $Y$. Es la medida central para determinar dependencia estadística entre dos variables.

**Ejemplo práctico:**

- En compresión de imágenes, $I(\text{pixel vecino}; \text{pixel actual})$ es alto: los píxeles son altamente correlacionados.
- En dos sensores independientes, la información mutua es cero.

### 2.5. Capacidad de canal

Un canal es un objeto probabilístico que transforma una entrada $X$ en una salida $Y$ con ruidos y distorsiones. Se caracteriza por una matriz de probabilidades $p(y|x)$.

La capacidad del canal es:

$$C = \max_{p(x)} I(X;Y)$$

Es decir, la máxima información posible por unidad de uso del canal, optimizada respecto de la distribución de entrada. Esta expresión es la base del diseño de códigos de corrección de errores.

## 3. Por qué estas fórmulas son naturales o inevitables

Varias disciplinas llegaron de forma independiente a expresiones casi idénticas:

- En **termodinámica**, la entropía de Gibbs–Boltzmann tiene forma logarítmica.
- En **estadística bayesiana**, la sorpresa es el negativo del logaritmo de la probabilidad a priori.
- En **teoría de codificación**, el número de bits mínimo de un código óptimo de longitud variable coincide con la entropía.

Las funciones logarítmicas emergen de forma unívoca al exigir:

- aditividad en sistemas independientes;
- invarianza respecto al reetiquetamiento;
- dependencia suave respecto de las probabilidades.

## 4. Ejemplos concretos

**Compresión de texto:**
Un archivo en inglés tiene $H \approx 1.5$ bits por letra, aunque se almacena habitualmente en 8 bits por carácter. Por ello se puede comprimir a cerca de una quinta parte sin perder información.

**Transmisión por ruido:**
Si un canal introduce errores con probabilidad $q$, la capacidad del canal binario es:

$$C = 1 - H(q)$$

A medida que el ruido crece, la capacidad cae de manera predecible.

**Aprendizaje automático:**
El *overfitting* puede verse como un aumento de la información mutua entre datos de entrenamiento y parámetros del modelo.

## 5. Conexiones con otras áreas

- **Física estadística:** La entropía de Shannon y la de Boltzmann comparten los mismos axiomas. En física, la entropía mide configuraciones posibles; en comunicación, mensajes posibles.
- **Biología evolutiva:** Los genomas son sistemas de codificación. La mutación es ruido; la selección es un filtro que maximiza transmisión de información útil.
- **Economía y teoría de decisiones:** La información mutua se relaciona con el valor esperado de la reducción de incertidumbre en escenarios de riesgo.
- **IA moderna (deep learning):**
  - Regularización mediante *Information Bottleneck*.
  - Medición de complejidad de modelos.
  - Interpretabilidad mediante flujos de información.

## 6. Aplicaciones reales

### 6.1. Clásicas

- **Compresión:** ZIP, PNG, MP3, JPG dependen directamente de principios de entropía y redundancia.
- **Corrección de errores:** códigos BCH, Reed-Solomon, LDPC.
- **Criptografía:** medidas de entropía para evaluar seguridad de claves.

### 6.2. Actuales

- **Sistemas de recomendación:** maximización de información mutua entre usuario y contenido.
- **Modelos de lenguaje:** entrenamiento basado en reducir divergencias de información entre predicciones y datos reales.
- **Bioinformática:** análisis de coevolución mediante información mutua entre posiciones de proteínas.

## 7. Conclusión amplia

La teoría de la información proporciona un lenguaje matemático para describir una idea muy humana: **la sorpresa contiene valor**.
Todo sistema que aprenda, comunique, almacene o decida debe enfrentar la tensión entre incertidumbre y estructura. La entropía, la información mutua y la capacidad de canal no son solo herramientas técnicas; representan una manera de comprender cómo fluye la previsibilidad en sistemas complejos. Al estudiar información, estudiamos los límites fundamentales de lo que puede conocerse y transmitirse.

# Parte II: Conexiones inesperadas y aplicaciones no evidentes

- **Neurociencia:** El cerebro parece implementar algo cercano a un “código de entropía mínima”: reduce redundancia sensorial para optimizar energía. Esto conecta con el principio de predicción del córtex visual.
- **Arte generativo:** La variabilidad controlada de un sistema generativo puede medirse mediante entropía. Diseñadores calibran la “riqueza” estética usando medidas informacionales.
- **Análisis de mercados:** La entropía se utiliza para detectar periodos de alta impredecibilidad en series financieras, complementando métricas de volatilidad.
- **Derecho y políticas públicas:** Evaluación de transparencia de instituciones mediante la entropía de distribuciones de acceso a información y opacidad informativa.
- **Lingüística cuantitativa:** El principio de Zipf y la estructura de los idiomas se explican parcialmente por esfuerzos de optimización para transmitir más con menos.

# Extensión: Aplicaciones avanzadas de la teoría de la información

## 1. Teoría de decisiones: la información como activo que modifica preferencias

### 1.1. El problema decisional y la incertidumbre

En la teoría clásica de decisiones (von Neumann–Morgenstern, años 1940–1950), un individuo elige entre alternativas bajo incertidumbre buscando maximizar utilidad esperada. Ese marco presupone que la información relevante está dada. Sin embargo, en muchos contextos el agente puede decidir adquirir o procesar información antes de actuar. Esto llevó a desarrollar el concepto de **valor de la información**.

### 1.2. Valor de la información (VOI) desde Shannon

La teoría de la información proporciona una métrica formal para cuantificar cuánta incertidumbre reduce una señal. La reducción se mide mediante información mutua:

$$I(X;Y) = H(X) - H(X|Y)$$

Cuando un agente recibe un mensaje $Y$, reduce su incertidumbre sobre un estado del mundo $X$. Lo crucial es que esta reducción de incertidumbre puede traducirse en mejores decisiones.

### 1.3. Conexión con utilidad esperada

En modelos de *rational inattention* (Christopher Sims, Premio Nobel 2011), el agente enfrenta una restricción informacional: procesar información tiene costo, medible en bits. Las decisiones ya no están limitadas solo por presupuesto monetario, sino por capacidad cognitiva.

El agente maximiza:

$$E[U(\text{decision}, X)] - λ I(\text{decision}; X)$$

donde $λ$ es el costo marginal de procesar bits adicionales.

**Interpretación estructural:**

- Procesar poca información → decisiones más burdas.
- Procesar más información → mayor precisión, pero mayor costo.

Este modelo explica fenómenos empíricos como:

- sensibilidad limitada a pequeñas variaciones de precios;
- inatención racional en consumidores;
- decisión escalonada en políticas macroeconómicas.

### 1.4. Ejemplo concreto

Un inversionista debe decidir si comprar un activo cuya rentabilidad depende de un estado latente “bueno/malo”:

- Sin información: utilidad esperada ≈ baja.
- Con un indicador moderadamente preciso que reduce entropía en 0.5 bits: aumenta utilidad esperada.
- Pero si obtener más precisión requiere un costo informacional elevado, el agente podría preferir no buscar datos adicionales.

La teoría de la información permite cuantificar esta frontera entre búsqueda óptima de información y acción.

## 2. Análisis de mercados: la información como señal y como ruido

La teoría de la información ha influido de forma directa en cómo se modelan mercados financieros.

### 2.1. Mercados como sistemas de transmisión con ruido

Los precios agregan señales dispersas sobre expectativas futuras. Sin embargo, esas señales están contaminadas por:

- ruido (trading no informacional),
- opacidad (asimetrías),
- correlaciones complejas.

Medir qué proporción del movimiento de precios es “informativa” puede hacerse mediante entropía y entropía condicional.

**Ejemplo:**

- Series con alta entropía: precios casi aleatorios (mercados altamente eficientes).
- Series con entropía relativamente baja: presencia de patrones previsibles o señales estructurales.

### 2.2. Información mutua y dependencias no lineales

La correlación es limitada para medir dependencias entre variables de mercado. En contraste, la información mutua:

$$I(X;Y)$$
captura dependencias de cualquier tipo, incluida no linealidad. Esto es útil para:

- detectar contagios financieros entre activos;
- medir influencia de variables macroeconómicas sobre el mercado;
- evaluar sincronización entre índices.

Por ejemplo, antes de crisis financieras, suele observarse un aumento de información mutua entre activos tradicionalmente no correlacionados: el sistema se vuelve más comprimido informacionalmente, porque todos los agentes reaccionan a los mismos shocks.

### 2.3. Entropía para detectar regímenes

Un mercado puede considerarse como un proceso que alterna entre regímenes:

- alta volatilidad / baja previsibilidad (alta entropía),
- baja volatilidad / mayor estructura (baja entropía).

Técnicas basadas en entropía se utilizan para:

- detectar cambios tempranos de régimen;
- anticipar rupturas de tendencia;
- diagnosticar burbujas especulativas.

**Ejemplo:**
Si el flujo de retornos diarios pasa de $H \approx 0.95$ bits/retorno a $H \approx 0.6$, significa que el sistema está revelando estructura adicional (pérdida de aleatoriedad), lo que puede asociarse a coordinación de inversionistas o señales anticipadas de estrés.

### 2.4. Información y eficiencia de mercado

El concepto de eficiencia informacional (Fama, 1970) también puede reinterpretarse: un mercado es eficiente si su secuencia de precios maximiza entropía condicional dado el conjunto público de información, es decir, si no se puede extraer información adicional para generar retornos esperados superiores.

## 3. Lingüística cuantitativa: el lenguaje como código optimizado

### 3.1. El problema lingüístico

Los idiomas naturales deben equilibrar dos presiones:

- eficiencia comunicativa: transmitir mucho contenido con pocos recursos,
- reducción de carga cognitiva: evitar códigos demasiado impredecibles.

Es un problema de diseño, aunque emergente culturalmente.

### 3.2. Encaje con la teoría de información

Shannon analizó texto en inglés y observó:

- alta redundancia: ≈ 50% de los caracteres son predecibles;
- entropía por carácter ≈ 1.5 bits (vs 8 bits del ASCII).

La explicación: es costoso para los humanos decodificar mensajes totalmente impredecibles; necesitamos redundancia para corregir errores perceptuales (ruido humano, distracción, ambigüedad).

### 3.3. Zipf y la ley de potencias

La famosa ley de Zipf indica que la frecuencia de las palabras en un idioma sigue aproximadamente:

$$p(\text{palabra}) ∝ \frac{1}{\text{rango}}$$

Este patrón tiene conexión directa con la teoría de la información:

- Palabras frecuentes → baja información por aparición.
- Palabras raras → alta información pero baja carga cognitiva por su escasez.

Zipf argumentó (y análisis modernos lo sustentan) que los idiomas se posicionan cerca del punto donde el esfuerzo del hablante (preferir palabras cortas y frecuentes) y el del oyente (necesitar precisión y diferenciación) se equilibran mediante una distribución que minimiza la entropía total del sistema.

### 3.4. Longitud de palabras y códigos óptimos

La teoría de codificación sugiere que:

$$\text{longitud óptima} ∝ -\u0017log p(\text{palabra})$$

En lenguas naturales, las palabras más frecuentes tienden a ser más cortas:
“el”, “la”, “and”, “to”, “de”.

Las palabras raras tienden a ser más largas:
“photosynthesis”, “electromagnetism”.

Se ha comprobado empíricamente que muchos idiomas se aproximan a un código de Huffman espontáneo.

### 3.5. Información en sintaxis y entropía de frases

Más allá de las palabras, también se han estudiado:

- entropía de secuencias gramaticales,
- información mutua entre categorías sintácticas,
- predictibilidad del contexto.

Lingüistas computacionales observan que la estructura del lenguaje se organiza para mantener una tasa de información aproximadamente constante por unidad de tiempo, compatible con los límites cognitivos del cerebro humano.

Esto explica fenómenos como:

- la tendencia a distribuir información de manera uniforme en oraciones;
- la simplificación lingüística en entornos ruidosos (interacciones por radio, trabajo industrial, comunicación entre especies humanas distantes);
- la estabilidad de ciertas estructuras gramaticales independientemente del idioma.

## Cierre integrado

Las tres áreas presentan un hilo común:

- En **teoría de decisiones**, la información es un recurso escaso que mejora acciones a costa de energía cognitiva.
- En **mercados financieros**, la información es una señal que atraviesa un sistema ruidoso y que puede medirse para diagnosticar eficiencia, riesgo y sincronización.
- En **lingüística cuantitativa**, la información es el principio estructurador que explica por qué los lenguajes tienen la forma que tienen.

En todos los casos, el núcleo conceptual es el mismo: **la información cuantifica reducción de incertidumbre**. Y en sistemas complejos —personas, mercados, culturas— esa reducción se equilibra con límites de atención, energía y coordinación. La teoría de la información ofrece un puente matemático que permite comparar estos dominios con un mismo lenguaje formal.

*Si desea, puedo extender la explicación hacia biología evolutiva, física, neurociencia, o desarrollar ejemplos concretos numéricos para alguna de estas tres áreas.*

# Anexo: Vinculación detallada entre afirmaciones y referencias

## 1. Teoría de decisiones y racionalidad bajo restricciones informacionales

### Afirmación 1.1

> “Procesar información tiene costo; los agentes no pueden absorber información infinita.”

**Respaldo principal**

- Sims (2003, 2006, 2010) desarrolla el modelo de *rational inattention*, donde los agentes maximizan utilidad bajo una restricción de capacidad informacional formalizada en bits (vinculada a la entropía mutua).
- Matejka & Sims (2015) formalizan el caso discreto con políticas óptimas que dependen del costo informacional.

**Artículos clave:**
Sims (2003), Sims (2006), Sims (2010), Matejka & Sims (2015).

### Afirmación 1.2

> “La reducción de entropía mediante una señal se traduce en mejor decisión esperada.”

**Respaldo**

- En *Applied Statistical Decision Theory* (Raiffa & Schlaifer, 1961), el “valor de la información” es equivalente al incremento esperado de utilidad dado que se reduce la incertidumbre sobre el estado del mundo.
- La formalización moderna usa información mutua (Cover & Thomas, 2006, cap. 2–3) como la métrica natural para describir reducción de incertidumbre.

**Artículos clave:**
Raiffa & Schlaifer (1961), Cover & Thomas (2006).

### Afirmación 1.3

> “La capacidad cognitiva limitada explica inatención racional, decisiones discretas y sensibilidad acotada a shocks.”

**Respaldo**

- Sims (2006) muestra cómo un agente con capacidad informacional limitada presenta respuestas atenuadas a variaciones pequeñas.
- Matejka & Sims (2015) derivan decisiones discretas (saltos) como soluciones óptimas bajo restricciones informacionales.

## 2. Mercados financieros, eficiencia y complejidad informacional

### Afirmación 2.1

> “La entropía cuantifica la impredecibilidad de los retornos y sirve para medir eficiencia de mercado.”

**Respaldo**

- Calcagnile, Corsi & Marmi (2016) usan entropía para medir eficiencia en ETFs.
- Oprean-Stan (2016) interpreta la entropía de Shannon como una métrica de complejidad de series de precios.
- Noguer i Alonso (2025) sistematiza el uso de entropía para evaluar eficiencia informacional.
- Dinga et al. (2021) utilizan entropía para evaluar eficiencia comportamental.

**Artículos clave:**
Calcagnile et al. (2016), Oprean-Stan (2016), Dinga et al. (2021), Noguer i Alonso (2025).

### Afirmación 2.2

> “La información mutua detecta dependencias no lineales entre activos mejor que la correlación tradicional.”

**Respaldo**

- Kantz & Schreiber (2004) presentan un marco general para información mutua en series no lineales.
- Song & Lin (2010) muestran cómo la información mutua detecta dependencias ocultas en mercados financieros que no emergen con correlación lineal.

**Artículos clave:**
Kantz & Schreiber (2004), Song & Lin (2010).

### Afirmación 2.3

> “En crisis financieras aumenta la sincronización entre activos, observable como incremento en información mutua.”

**Respaldo**

- Dimpfl & Peter (2013) utilizan *transfer entropy* para medir flujos de información entre mercados, mostrando aumentos antes de crisis y durante contagios.
- Más literalmente, el crecimiento de dependencias no lineales en momentos de estrés está documentado en literatura de redes financieras y en estudios de co-movimiento (aunque el artículo principal es Dimpfl & Peter para la componente informacional).

**Artículos clave:**
Dimpfl & Peter (2013), soportado metodológicamente por Kantz & Schreiber (2004).

### Afirmación 2.4

> “Un mercado ‘eficiente’ corresponde a series de precios con entropía alta (impredecibilidad máxima).”

**Respaldo**

- Oprean-Stan (2016) y Calcagnile et al. (2016) aplican este criterio explícitamente.
- La interpretación es consistente con la hipótesis de eficiencia de Fama (1970): si toda la información está reflejada, los precios siguen un proceso cuasi-aleatorio → máxima entropía condicional.

**Artículos clave:**
Oprean-Stan (2016), Calcagnile et al. (2016).

## 3. Lingüística cuantitativa y optimización informacional del lenguaje

### Afirmación 3.1

> “Los idiomas naturales contienen redundancia para permitir corrección de errores en canales humanos ruidosos.”

**Respaldo**

- Shannon (1951) mide explícitamente la redundancia en inglés (~50%).
- Cover & King (1978) confirman empíricamente tasas similares.

**Artículos clave:**
Shannon (1951), Cover & King (1978).

### Afirmación 3.2

> “La frecuencia de palabras sigue la ley de Zipf, asociada a eficiencia en comunicación.”

**Respaldo**

- Zipf (1949) introduce la ley de potencias.
- Piantadosi (2014) revisa 70 años de literatura, discutiendo evidencia empírica y limitaciones.
- Ferrer-i-Cancho & Solé (2003) muestran que la ley emerge de modelos de minimización de esfuerzo comunicativo.

**Artículos clave:**
Zipf (1949), Piantadosi (2014), Ferrer-i-Cancho & Solé (2003).

### Afirmación 3.3

> “La longitud de las palabras en lenguas naturales es casi óptima bajo principios informacionales.”

**Respaldo**

- Piantadosi, Tily & Gibson (2011) muestran empíricamente que longitudes de palabras se ajustan a modelos de codificación óptima, consistentes con reglas tipo Huffman.

### Afirmación 3.4

> “Los idiomas tienden a mantener una tasa informacional constante en el tiempo, equilibrando complejidad y comprensión.”

**Respaldo**

- Genzel & Charniak (2002) observan constancia de tasa de entropía en textos escritos.
- Levy (2008) demuestra que los humanos procesan sintaxis de manera óptima bajo expectativas probabilísticas (formalizable con entropía condicional).

**Artículos clave:**
Genzel & Charniak (2002), Levy (2008).

## 4. Afirmaciones generales sobre teoría de la información

### Afirmación 4.1

> “La entropía de Shannon es la única función que satisface continuidad, simetría y aditividad.”

**Respaldo**

- Es un resultado clásico expuesto en Cover & Thomas (2006) y en diversos axiomas de información (Khinchin, 1953).

### Afirmación 4.2

> “Las funciones logarítmicas emergen inevitablemente cuando se exige aditividad y proporcionalidad en información.”

**Respaldo**

- Presentado formalmente en Shannon (1948) y sistematizado en Jaynes (2003).

### Afirmación 4.3

> “La teoría de la información conecta de forma natural con física estadística, inferencia y aprendizaje automático.”

**Respaldo general**

- Jaynes (2003) establece la equivalencia conceptual entre entropía en física y entropía informacional.
- MacKay (2003) muestra la unificación entre teoría de información, inferencia y aprendizaje.