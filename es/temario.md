# Temario — Ecuaciones diferenciales aplicadas con SciPy

Serie audiovisual bilingüe de **Nonlinear Academy** organizada en seis bloques temáticos y veinticuatro episodios enfocados en el modelado físico y la resolución numérica rigurosa de ecuaciones diferenciales con `Python`, `NumPy`, `SciPy`, `Matplotlib` y `SymPy` en cuadernos de `Jupyter` ejecutados en `Visual Studio Code`. La serie tiende un puente directo entre las bases de programación científica del canal (`Introducción a NumPy`, `Programación estructurada con Python` y `SageMath` y `Maxima`) y problemas clásicos de ingeniería.

## Arquitectura en YouTube
- **Lista completa del curso:** `Ecuaciones diferenciales aplicadas con SciPy (Curso completo)` (veinticuatro episodios numerados del `01` al `24`, con orden predeterminado por fecha de publicación más antigua).
- **Listas por bloque temático:** seis listas de reproducción públicas (cuatro episodios por bloque), pensadas para estudiarse en secuencia o de manera independiente.
- **Duración objetivo por episodio:** entre ocho y catorce minutos.

## Hilo conductor y entregables integrados
- **Tres sistemas físicos de referencia en paralelo:**
  - **Sistema térmico:** desde la ley de enfriamiento de Newton y la transferencia de calor con radiación no lineal hasta la ecuación de conducción del calor en una dimensión.
  - **Sistema mecánico:** desde el oscilador lineal masa-resorte-amortiguador y la resonancia hasta el péndulo no lineal, el oscilador de Duffing, la detección de impactos y la deflexión de vigas.
  - **Sistema eléctrico:** desde el circuito con resistencia, inductancia y capacitancia en respuesta natural y forzada hasta circuitos acoplados, sistemas rígidos y conmutación por eventos.
- **Tres entregables finales:**
  1. Una colección reproducible de veinticuatro cuadernos de `Jupyter` con contraste explícito entre soluciones analíticas en `SymPy` y soluciones numéricas en `SciPy`.
  2. Una biblioteca modular en `Python` con patrones probados para sistemas rígidos, detección de eventos, problemas de valor en la frontera y discretización por el método de las líneas.
  3. Un simulador calibrado y optimizado del proyecto integrador: un motor de corriente directa acoplado en sus dominios eléctrico, rotacional y térmico.

---

## Bloque 1. Fundamentos, flujo de trabajo y contraste analítico (cuatro episodios)
Lista de reproducción pública: `Fundamentos y flujo de trabajo | Ecuaciones diferenciales con SciPy` · Carpeta: `01_fundamentos_y_flujo_de_trabajo/`

1. **`01-por-que-resolver-ecuaciones-diferenciales-con-scipy`** — Puente desde `NumPy` y cálculo simbólico hacia la integración numérica; planteamiento de la ley de enfriamiento de Newton, comparación entre solución exacta en `SymPy` y aproximación en `SciPy` con `solve_ivp`.
2. **`02-de-ecuaciones-de-orden-superior-a-primer-orden`** — Reducción formal de ecuaciones diferenciales ordinarias de segundo orden y orden superior a sistemas de primer orden en espacio de estados usando arreglos de `NumPy`, con entrada, salida y verificación de dimensiones.
3. **`03-anatomia-de-solve-ivp-y-control-de-precision`** — Estructura completa de `scipy.integrate.solve_ivp`: intervalo temporal `t_span`, función de estado, condición inicial, puntos de evaluación `t_eval`, tolerancias relativa `rtol` y absoluta `atol`, e interpolación continua con `dense_output`.
4. **`04-visualizacion-temporal-y-analisis-de-error`** — Gráficas temporales reproducibles en `Matplotlib`, comparación punto a punto entre solución analítica y numérica, cálculo de error absoluto y relativo, y estudio de convergencia al variar tolerancias.

---

## Bloque 2. Sistemas lineales de ingeniería y regímenes dinámicos (cuatro episodios)
Lista de reproducción pública: `Sistemas lineales de ingeniería | Ecuaciones diferenciales con SciPy` · Carpeta: `02_sistemas_lineales_de_ingenieria/`

5. **`05-sistema-masa-resorte-amortiguador-y-regimenes`** — Modelado del oscilador masa-resorte-amortiguador en espacio de estados; simulación y clasificación de los regímenes subamortiguado, críticamente amortiguado y sobreamortiguado frente a su solución analítica.
6. **`06-circuito-rlc-respuesta-natural-y-forzada`** — Planteamiento de las leyes de Kirchhoff para un circuito con resistencia, inductancia y capacitancia en serie; respuesta natural ante descarga inicial y respuesta forzada ante entrada escalón y sinusoidal.
7. **`07-resonancia-barridos-de-frecuencia-y-parametros`** — Automatización de barridos de frecuencia y amortiguamiento con `NumPy` y `solve_ivp`, identificación numérica de picos de resonancia y curvas de amplitud en estado estacionario.
8. **`08-sistemas-acoplados-y-balance-de-energia`** — Sistemas de dos grados de libertad (masas acopladas y mallas eléctricas acopladas), análisis de modos normales y verificación numérica del balance de energía mecánica o electromagnética.

---

## Bloque 3. Dinámica no lineal, retratos de fase y detección de eventos (cuatro episodios)
Lista de reproducción pública: `Dinámica no lineal y eventos | Ecuaciones diferenciales con SciPy` · Carpeta: `03_dinamica_no_lineal_y_eventos/`

9. **`09-cuando-falla-la-solucion-analitica-pendulo-y-radiacion`** — Límites del cálculo simbólico frente a no linealidades reales: péndulo simple con ángulo grande y enfriamiento con radiación térmica según la ley de Stefan-Boltzmann.
10. **`10-retratos-de-fase-equilibrios-y-estabilidad`** — Construcción de campos vectoriales y retratos de fase en `Matplotlib` con `solve_ivp`, puntos de equilibrio, ciclos límite en el oscilador de Van der Pol y estabilidad local.
11. **`11-oscilador-de-duffing-bifurcaciones-y-caos`** — Simulación del oscilador forzado de Duffing, sensibilidad extrema a las condiciones iniciales, diagramas de bifurcación y secciones de Poincaré en tiempo discreto.
12. **`12-deteccion-de-eventos-impactos-y-conmutacion`** — Uso de funciones de evento en `solve_ivp` con atributos `terminal` y `direction` para detectar rebotes mecánicos, cruces por cero, umbrales térmicos y conmutación en circuitos eléctricos.

---

## Bloque 4. Métodos numéricos, rigidez y rendimiento en SciPy (cuatro episodios)
Lista de reproducción pública: `Métodos numéricos, rigidez y rendimiento | Ecuaciones diferenciales con SciPy` · Carpeta: `04_metodos_numericos_rigidez_y_rendimiento/`

13. **`13-runge-kutta-explicito-rk45-rk23-y-dop853`** — Funcionamiento conceptual de métodos adaptativos explícitos (`RK45`, `RK23`, `DOP853`), conteo de evaluaciones de función, orden de precisión y criterio práctico para elegir cada uno.
14. **`14-que-es-un-sistema-rigido-y-como-detectarlo`** — Qué es la rigidez numérica mediante escalas temporales dispares (reacciones químicas rápidas y circuitos con constantes de tiempo extremas), por qué explotan los métodos explícitos y cómo diagnosticarlo.
15. **`15-metodos-implicitos-radau-bdf-y-lsoda`** — Resolución eficiente de sistemas rígidos con `Radau`, `BDF` y `LSODA` en `solve_ivp`, comparación de tiempos de ejecución, estabilidad y número de pasos frente a `RK45`.
16. **`16-jacobiano-analitico-disperso-y-vectorizacion`** — Aceleración de integradores implícitos entregando el jacobiano analítico y su patrón de dispersión con `scipy.sparse`, además de evaluación vectorizada y buenas prácticas de rendimiento en `NumPy`.

---

## Bloque 5. Problemas de valor en la frontera y ecuaciones en derivadas parciales (cuatro episodios)
Lista de reproducción pública: `Problemas de frontera y derivadas parciales | Ecuaciones diferenciales con SciPy` · Carpeta: `05_problemas_de_frontera_y_derivadas_parciales/`

17. **`17-problemas-de-valor-en-la-frontera-con-solve-bvp`** — Diferencia entre valor inicial y valor en la frontera; formulación y solución con `scipy.integrate.solve_bvp` en transferencia de calor en una aleta y perfil de temperatura estacionario.
18. **`18-deflexion-de-vigas-y-parametros-desconocidos`** — Ecuación de Euler-Bernoulli para deflexión de vigas bajo distintos apoyos y determinación de parámetros desconocidos (como frecuencias propias o cargas críticas) mediante `solve_bvp`.
19. **`19-ecuacion-del-calor-con-el-metodo-de-las-lineas`** — Discretización espacial en diferencias finitas sobre mallas de `NumPy` para transformar la ecuación de difusión térmica en un sistema de ecuaciones diferenciales ordinarias resuelto con `solve_ivp`.
20. **`20-ecuacion-de-onda-y-sistemas-reaccion-difusion`** — Extensión del método de las líneas a la ecuación de onda en una cuerda vibrante y a un sistema no lineal de reacción-difusión con visualización espacio-temporal.

---

## Bloque 6. Calibración con datos, diseño paramétrico y proyecto integrador (cuatro episodios)
Lista de reproducción pública: `Calibración, diseño y proyecto integrador | Ecuaciones diferenciales con SciPy` · Carpeta: `06_calibracion_diseno_y_proyecto_integrador/`

21. **`21-estimacion-de-parametros-con-least-squares`** — Ajuste de coeficientes físicos (amortiguamiento, constante térmica o inductancia) a partir de mediciones ruidosas combinando `solve_ivp` con `scipy.optimize.least_squares`.
22. **`22-analisis-de-sensibilidad-e-incertidumbre`** — Propagación de incertidumbre en parámetros mediante muestreo de Monte Carlo con `NumPy`, bandas de confianza en trayectorias y análisis de sensibilidad local.
23. **`23-diseno-parametrico-y-optimizacion-con-restricciones`** — Búsqueda del diseño óptimo de un sistema dinámico (minimizar sobrepaso o tiempo de asentamiento sujeto a límites físicos) acoplando `solve_ivp` con `scipy.optimize.minimize`.
24. **`24-proyecto-integrador-sistema-electromecanico-y-termico`** — Proyecto integrador completo: modelado, calibración y validación de un motor de corriente directa acoplado en sus dominios eléctrico, mecánico rotacional y térmico, con eventos de protección térmica y optimización de desempeño.
