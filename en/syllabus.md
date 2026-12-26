# Syllabus — Applied Differential Equations with SciPy

Bilingual audiovisual series by **Nonlinear Academy** organized into six thematic blocks and twenty-four episodes focused on physical modeling and rigorous numerical solution of differential equations using `Python`, `NumPy`, `SciPy`, `Matplotlib`, and `SymPy` in `Jupyter` notebooks inside `Visual Studio Code`. The series builds a direct bridge between the channel's scientific computing foundations (`Introduction to NumPy`, `Structured Programming with Python`, and `SageMath` and `Maxima`) and classical engineering applications.

## YouTube Architecture
- **Complete course playlist:** `Applied Differential Equations with SciPy (Complete Course)` (twenty-four episodes numbered `01` through `24`, ordered by oldest publication date first).
- **Thematic block playlists:** six public playlists (four episodes per block), designed to be studied sequentially or independently.
- **Target episode length:** between eight and fourteen minutes.

## Narrative Thread and Integrated Deliverables
- **Three parallel reference physical systems:**
  - **Thermal system:** from Newton's law of cooling and nonlinear radiative heat transfer to the one-dimensional heat conduction equation.
  - **Mechanical system:** from the linear mass-spring-damper oscillator and resonance to the nonlinear pendulum, the Duffing oscillator, impact event detection, and beam deflection.
  - **Electrical system:** from the series circuit with resistance, inductance, and capacitance under natural and forced response to coupled circuits, stiff networks, and event-driven switching.
- **Three final deliverables:**
  1. A reproducible collection of twenty-four `Jupyter` notebooks contrasting analytical solutions in `SymPy` against numerical solutions in `SciPy`.
  2. A modular `Python` library with tested patterns for stiff systems, event detection, boundary value problems, and method-of-lines discretization.
  3. A calibrated, optimized simulator for the capstone project: a direct-current motor coupled across its electrical, rotational mechanical, and thermal domains.

---

## Block 1. Foundations, Workflow, and Analytical Comparison (four episodes)
Public playlist: `Foundations and Workflow | Differential Equations with SciPy` · Folder: `01_foundations_and_workflow/`

1. **`01-why-solve-differential-equations-with-scipy`** — Bridging `NumPy` and symbolic computation into numerical integration; formulating Newton's law of cooling and comparing the exact `SymPy` solution against `SciPy` `solve_ivp`.
2. **`02-from-higher-order-equations-to-first-order-systems`** — Formal reduction of second-order and higher-order ordinary differential equations into first-order state-space systems using `NumPy` arrays, with clear input, output, and dimension checks.
3. **`03-anatomy-of-solve-ivp-and-accuracy-control`** — Complete anatomy of `scipy.integrate.solve_ivp`: time interval `t_span`, state derivative function, initial state, evaluation grid `t_eval`, relative tolerance `rtol`, absolute tolerance `atol`, and continuous interpolation with `dense_output`.
4. **`04-time-domain-visualization-and-error-analysis`** — Reproducible time-domain plotting in `Matplotlib`, pointwise comparison between analytical and numerical trajectories, absolute and relative error computation, and tolerance convergence studies.

---

## Block 2. Linear Engineering Systems and Dynamic Regimes (four episodes)
Public playlist: `Linear Engineering Systems | Differential Equations with SciPy` · Folder: `02_linear_engineering_systems/`

5. **`05-mass-spring-damper-and-damping-regimes`** — State-space modeling of the mass-spring-damper oscillator; simulating and classifying underdamped, critically damped, and overdamped regimes against the analytical solution.
6. **`06-rlc-circuit-natural-and-forced-response`** — Applying Kirchhoff's laws to a series circuit with resistance, inductance, and capacitance; natural response from initial energy storage and forced response under step and sinusoidal inputs.
7. **`07-resonance-frequency-sweeps-and-parameters`** — Automating frequency and damping sweeps with `NumPy` and `solve_ivp`, numerically identifying resonance peaks, and building steady-state amplitude curves.
8. **`08-coupled-systems-and-energy-balance`** — Two-degree-of-freedom systems (coupled masses and coupled electrical loops), normal-mode behavior, and numerical verification of mechanical or electromagnetic energy conservation.

---

## Block 3. Nonlinear Dynamics, Phase Portraits, and Event Detection (four episodes)
Public playlist: `Nonlinear Dynamics and Events | Differential Equations with SciPy` · Folder: `03_nonlinear_dynamics_and_events/`

9. **`09-when-analytical-solutions-fail-pendulum-and-radiation`** — Limits of symbolic integration under real nonlinearities: large-angle simple pendulum dynamics and radiative cooling via the Stefan-Boltzmann law.
10. **`10-phase-portraits-equilibria-and-stability`** — Building vector fields and phase portraits in `Matplotlib` with `solve_ivp`, equilibrium points, limit cycles in the Van der Pol oscillator, and local stability.
11. **`11-duffing-oscillator-bifurcations-and-chaos`** — Simulating the forced Duffing oscillator, extreme sensitivity to initial conditions, bifurcation diagrams, and discrete-time Poincaré sections.
12. **`12-event-detection-impacts-and-switching`** — Using event functions in `solve_ivp` with `terminal` and `direction` attributes to capture mechanical bounces, zero crossings, thermal thresholds, and electrical switching.

---

## Block 4. Numerical Methods, Stiffness, and Performance in SciPy (four episodes)
Public playlist: `Numerical Methods, Stiffness, and Performance | Differential Equations with SciPy` · Folder: `04_numerical_methods_stiffness_and_performance/`

13. **`13-explicit-runge-kutta-rk45-rk23-and-dop853`** — Conceptual mechanics of adaptive explicit solvers (`RK45`, `RK23`, `DOP853`), function evaluation counts, order of accuracy, and practical selection criteria.
14. **`14-what-is-a-stiff-system-and-how-to-detect-it`** — Understanding numerical stiffness through disparate time scales (fast chemical kinetics and extreme time-constant circuits), why explicit solvers stall, and how to diagnose stiffness.
15. **`15-implicit-solvers-radau-bdf-and-lsoda`** — Solving stiff systems efficiently with `Radau`, `BDF`, and `LSODA` in `solve_ivp`, comparing runtime, stability, and step counts against `RK45`.
16. **`16-analytical-sparse-jacobian-and-vectorization`** — Accelerating implicit solvers by supplying the analytical Jacobian and sparsity pattern with `scipy.sparse`, plus vectorized evaluation and `NumPy` performance practices.

---

## Block 5. Boundary Value Problems and Partial Differential Equations (four episodes)
Public playlist: `Boundary Value Problems and Partial Differential Equations | Differential Equations with SciPy` · Folder: `05_boundary_value_problems_and_pdes/`

17. **`17-boundary-value-problems-with-solve-bvp`** — Initial value problems versus boundary value problems; formulating and solving steady-state fin heat transfer and temperature profiles with `scipy.integrate.solve_bvp`.
18. **`18-beam-deflection-and-unknown-parameters`** — Euler-Bernoulli beam deflection under different boundary supports and determining unknown parameters (such as natural frequencies or critical loads) with `solve_bvp`.
19. **`19-heat-equation-with-the-method-of-lines`** — Spatial finite-difference discretization on `NumPy` grids to convert the thermal diffusion equation into an ordinary differential equation system solved with `solve_ivp`.
20. **`20-wave-equation-and-reaction-diffusion-systems`** — Extending the method of lines to the vibrating-string wave equation and a nonlinear reaction-diffusion system with space-time visualization.

---

## Block 6. Data Calibration, Parametric Design, and Capstone Project (four episodes)
Public playlist: `Calibration, Design, and Capstone | Differential Equations with SciPy` · Folder: `06_calibration_design_and_capstone/`

21. **`21-parameter-estimation-with-least-squares`** — Fitting physical parameters (damping coefficient, thermal constant, or inductance) from noisy measurements by combining `solve_ivp` with `scipy.optimize.least_squares`.
22. **`22-sensitivity-and-uncertainty-analysis`** — Uncertainty propagation via Monte Carlo sampling with `NumPy`, trajectory confidence bands, and local parameter sensitivity analysis.
23. **`23-parametric-design-and-constrained-optimization`** — Finding optimal dynamic system designs (minimizing overshoot or settling time subject to physical bounds) by coupling `solve_ivp` with `scipy.optimize.minimize`.
24. **`24-capstone-electromechanical-and-thermal-system`** — End-to-end capstone project: modeling, calibrating, and validating a direct-current motor coupled across its electrical, rotational mechanical, and thermal domains, with thermal protection events and performance optimization.
