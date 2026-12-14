[README.md](https://github.com/user-attachments/files/36304855/README.md)
# Solver-2T
# Solver de Euler 2T lagrangiano 1D — Proyecto FIM4013

Este código resuelve la estructura de un
choque fuerte en un plasma de dos temperaturas ($T_e \neq T_i$) y la capa de relajación electrón–ion detrás
del frente, con cuatro modelos de tasa de equilibración (Landau–Spitzer, GMS, BPS, y la regla de oro de Fermi (FGR)) y un acoplamiento constante $g$.
Trabaja con ionización fija (plasma totalmente ionizado, caso por defecto) o con ionización variable para H, Be, Al y Si
(Saha + descenso del potencial, o Thomas–Fermi), y con pérdida opcional por bremsstrahlung.

Las secciones 15–19 producen los resultados del proyecto: el mapa del plano densidad–temperatura con la separación
entre modelos, la aplicabilidad y la señal de cada diagnóstico, los requisitos para que la diferencia sea medible,
corridas completas con conducción en puntos representativos y el estudio de convergencia.

El único bloque que se edita es la celda de entrada (sección 0), que contiene `ENTRADA`, `ENTRADA_ZMAYOR`,
`ENTRADA_MAPA` y `DIAGNOSTICOS`.

---

## 1. Archivos

| Archivo | Contenido |
|---|---|
| `solver_2T.ipynb` | Notebook completo: entrada, módulos, pruebas, verificación, simulación principal, resultados del mapa y guardado |
| `requirements.txt` | Dependencias (numpy, scipy, matplotlib, jupyter, nbconvert) |
| `datos/overview_data.csv` | Compendio de experimentos XRTS de Dornheim et al. (2026): haz, ángulos, $T$, $\rho$, $n_e$, $Z$, errores y cita (sección 16.1) |
| `figuras/` | Se crea al correr: figuras de cada prueba, de la simulación principal y de resultados (`resultados_*.png` y `.pdf`) |
| `resultados/` | Se crea al correr: instantáneas `.npz`, perfiles finales `.csv`, `frontera_ionizacion.csv` (solo si `ionizacion = 'fija'`), `zmayor_resumen.csv` (solo si se ejecuta la sección 13), `mapa.npz` (barrido de la sección 15) y `mapa_resumen.csv` (sección 19) |

## 2. Cómo correrlo

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace solver_2T.ipynb
```

Ese comando regenera todas las figuras de verificación y de resultados. En un entorno limpio toma unos 30 min con
2 núcleos (~12 min las secciones 1–14, ~7 min el barrido de la sección 15 y ~8 min las secciones 17–18). Las figuras de
resultados (`figuras/resultados_*`) salen en calidad final para REVTeX (7.2 in de ancho, 300 dpi, también en PDF).
La sección 13, con ionización variable, se puede saltar con `ENTRADA_ZMAYOR['ejecutar'] = False`, y las 15–19 con
`ENTRADA_MAPA['ejecutar'] = False`.
Desde Jupyter: *Kernel → Restart & Run All*.
Las carpetas se crean junto al notebook.

## 3. Estructura del notebook

| Sección | Qué hace |
|---|---|
| 0. Entrada | Único bloque editable: `ENTRADA` (material, estado inicial, pistón, malla, física, numérica, salida), `ENTRADA_ZMAYOR` (caso $Z>1$, sección 13), `ENTRADA_MAPA` y `DIAGNOSTICOS` (secciones 15–19) |
| 1. Librerías y constantes | CGS gaussiano, temperaturas en eV; estilo de figuras (paleta y fuente del notebook original, comunes a todas las figuras) |
| 2. Material y EOS | Ecuación de estado con ionización fija o variable; cálculo de propiedades termodinámicas |
| 2b. Ionización | Saha multietapa + IPD de esfera iónica + ionización por presión, y Thomas–Fermi (More); tablas por material |
| 3. Acoplamiento e–i | Cálculo de las tasas de equilibración LS, GMS y BPS, y modelos de acoplamiento constante |
| 3c. Tasa FGR | Cálculo numérico de la tasa FGR mediante RPA, con tabulación e interpolación |
| 3d. Degeneración | Diagnóstico de degeneración electrónica mediante Brysk; calcula $T/T_F$, $\mu/kT$ y el factor de corrección $R_B$; sólo genera advertencias |
| 3b. Chequeo de ionización | Verifica la hipótesis de ionización completa mediante Saha e ionización por presión; sólo genera advertencias |
| 4. Malla y estado | Malla lagrangiana de masa igual por zona |
| 5. Hidrodinámica | Momentum VNR, viscosidad artificial, trabajo $P\,dV$ |
| 6. Conducción | Conducción electrónica implícita con limitador de flujo |
| 7. Intercambio e–i | Cuatro esquemas de integración |
| 7b. Radiación | Bremsstrahlung ópticamente delgado, semiimplícito |
| 8. Paso de tiempo y driver | $\Delta t$ = mínimo de las restricciones; *operator splitting* |
| 9. Análisis | Cálculo de condiciones de choque, frente, longitud de relajación y relación conducción–relajación |
| 10. Pre-diagnóstico | Estima estado post-choque, $\tau^*$, $L_{eq}$ y el número $\Pi_c$ conducción/relajación; avisa si la malla no resuelve la capa, si el plasma no estaría ionizado o si los electrones están degenerados |
| 10b. Frontera de ionización | Sólo con ionización fija: curva de validez en el plano $(n_i, T)$; `resultados/frontera_ionizacion.csv` |
| 11. Verificación | 11.1–11.5: casos de Colvin y MD de Glosli; 11.6: ionización y radiación; 11.7: benchmarks $Z>1$ |
| 12. Simulación principal | Corre `ENTRADA`, compara los modelos de acoplamiento seleccionados (12.2), evalúa el efecto de la conducción (12.3) y revisa la ionización zona por zona |
| 13. Caso $Z>1$ | Corre `ENTRADA_ZMAYOR` con cada modelo de ionización y de tasa (13.1) y dibuja el mapa $\rho$–$T$ de validez de los modelos con los puntos de diagnóstico (13.2) |
| 14. Guardado | `.npz` y `.csv` en `resultados/` |
| 15. Mapa $n_i$–$T$ | Choque que deja H en $(n_{i1},T_{eq})$ (15.1), física de los diagnósticos (15.2), barrido con la capa local de cada modelo (15.3) y figura de la separación entre modelos $S$ (15.4) |
| 16. Señal y requisitos | Experimentos XRTS publicados: régimen en que obtuvieron $T$ y precisión típica (16.1); señal $\delta$ de cada diagnóstico promediada como la mide, región medible, intersección (16.2–16.3), y requisitos $\delta_{\max}$, $W_{1/2}$, $\Delta t_{1/2}$ (16.4) |
| 17. Puntos representativos | Código completo con conducción en los puntos de `ENTRADA_MAPA['puntos']`, con los 4 modelos; compara con la capa local |
| 18. Convergencia | Refinamiento de malla ($N$ = 400–6400) y de paso temporal sobre $L_{eq}$ y $\langle T\rangle_W$ |
| 19. Guardado del mapa | `resultados/mapa_resumen.csv` |
| 20. Figuras compactas | Versión corta de las figuras de resultados para el manuscrito compacto: `figuras/compacto_mapa`, `compacto_senal`, `compacto_conduccion` |

Las pruebas de verificación (sección 11) usan parámetros fijos tomados de la literatura y **no dependen de ENTRADA**.

## 4. Parámetros de ENTRADA

Unidades CGS; temperaturas en eV.

| Parámetro | Significado | Por defecto |
|---|---|---|
| `nombre_material` | Nombre; con ionización variable debe ser `'H'`, `'Be'`, `'Al'` o `'Si'` | `'H'` |
| `ionizacion` | `'fija'`, `'saha'` (Saha + IPD) o `'thomas_fermi'` (More) | `'fija'` |
| `A`, `Z` | Masa atómica [u] y carga iónica (sólo con ionización fija; si no, vienen de la tabla de materiales). `Z = 0` apaga los electrones | 1.008, 1 |
| `gamma_e`, `gamma_i` | Índices adiabáticos (la solución semianalítica exige que sean iguales) | 5/3, 5/3 |
| `n_i0` o `rho0` | Densidad inicial (si `rho0` no es `None`, manda `rho0`) | $10^{21}$ cm⁻³, `None` |
| `Te0`, `Ti0` | Temperaturas iniciales [eV] | 10, 10 |
| `u_piston` | Velocidad del pistón [cm/s] (acepta una función `u(t)`) | $10^7$ (100 km/s) |
| `contorno_izq` / `contorno_der` | `'piston'`, `'pared'`, `'libre'` / `'pared'`, `'libre'` | pistón / pared |
| `L_dominio`, `N_zonas` | Largo [cm] y número de zonas | $4\times10^{-4}$ cm, 2000 |
| `modelo_acoplamiento` | `'LS'`, `'GMS'`, `'BPS'`, `'FGR'`, `'lnL_constante'`, `'C_constante'`, `'g_ei_constante'` | `'GMS'` |
| `lnL_constante` | Valor fijo del logaritmo de Coulomb | 5.0 |
| `C_constante` | Coeficiente de acoplamiento fijo [erg cm⁻³ s⁻¹ eV⁻¹] para 'C_constante' | `None` |
| `g_ei_SI` | $g$ [W m⁻³ K⁻¹] para `'g_ei_constante'` | `None` |
| `radiacion`, `gaunt_ff`, `frac_dt_radiacion` | Bremsstrahlung; factor de Gaunt; $\Delta t \le f\,t_{rad}$ | no, 1, 0.1 |
| `conduccion`, `lnL_conduccion` | Conducción electrónica; logaritmo de Coulomb de la conducción: `'GMS'` (forma de GMS, la misma para todos los modelos de tasa) o un número fijo | sí, `'GMS'` |
| `hidrodinamica` | Activa o desactiva la evolución hidrodinámica | `True` |
| `acoplamiento` | Activa o desactiva el intercambio de energía electrón–ion | `True` |
| `flux_limiter`, `tipo_limitador` | $f_e$ (`None` = sin limitador); `'min'` o `'armonico'` | 0.05, `'min'` |
| `fraccion_Q_electrones` | Fracción del calentamiento viscoso que va a electrones | 0 |
| `C_q`, `C_l` | Coeficientes de viscosidad artificial | 2.0, 0.2 |
| `x_ion_minimo` | Fracción de Saha mínima para aceptar "totalmente ionizado" | 0.9 |
| `factor_presion` | Ionización por presión si $R_{ion} < f\,a_0/Z$ | 1.5 |
| `t_final`, `n_salidas` | Tiempo final [s] e instantáneas guardadas (se guarda el estado inicial + n_salidas) | 20 ps, 5 |
| `C_cfl` | Factor de Courant (con 0.6 la corrida se vuelve inestable; ver sección 18) | 0.3 |
| `dt_inicial`, `dt_maximo`, `T_piso` | Paso de tiempo inicial [s] (None = determinado automáticamente); Paso de tiempo máximo [s] (None = sin límite adicional); Temperatura mínima permitida [eV] | `None`; `None`; $10^{-4}$ |
| `esquema_acoplamiento` | `'implicito'`, `'centrado'`, `'exponencial'`, `'colvin'` | `'implicito'` |
| `frac_dt_relajacion` | $\Delta t \le f\,\tau^*$ | 0.2 |
| `max_cambio_T` | Cambio relativo máximo de $T$ por paso | 0.1 |
| `umbral_equilibrio` | Zona "en equilibrio" si $\lvert T_e-T_i\rvert \le$ umbral $\cdot\max(T_e,T_i)$ | 0.01 |
| `validez_en_todas_las_zonas` | `True`: un modelo indefinido detiene la corrida aun en zonas en equilibrio | `False` |
| `modelos_a_comparar` | Corridas extra de la sección 12.2 | LS, GMS, BPS, FGR |
| `comparar_conduccion` | Sección 12.3: misma ENTRADA con y sin conducción | `True` |
| `carpeta_resultados` | Directorio donde se guardan los resultados | `'resultados'` |

**`ENTRADA_ZMAYOR`** (sección 13; la numérica, el limitador, etc. se toman de `ENTRADA`):

| Parámetro | Significado | Por defecto |
|---|---|---|
| `ejecutar` | Corre o salta la sección 13 | `True` |
| `nombre_material` | `'Be'`, `'Al'` o `'Si'` | `'Be'` |
| `rho0`, `T0` | Densidad [g/cc] y temperatura inicial $T_{e0}=T_{i0}$ [eV] | 1.85, 1 |
| `u_piston` | [cm/s] | 33 km/s (~28 Mbar) |
| `L_dominio`, `N_zonas`, `t_final` | Malla y tiempo | 150 nm, 600, 2.5 ps |
| `ionizaciones` | Modelos de ionización a comparar | `['saha', 'thomas_fermi']` |
| `modelos` | Modelos de tasa a comparar | LS, GMS, BPS, FGR, `g_ei_constante` |
| `g_ei_SI` | $g$ para `g_ei_constante` | $10^{16}$ |
| `conduccion` | Conducción electrónica | `True` |
| `comparar_radiacion` | Repite (primera ionización, GMS) con bremsstrahlung | `True` |
| `gaunt_ff` | Factor de Gaunt | 1 |

**`ENTRADA_MAPA`** (secciones 15–19; la numérica de las corridas completas se toma de `ENTRADA`):

| Parámetro | Significado | Por defecto |
|---|---|---|
| `ejecutar` | Corre o salta las secciones 15–19 | `True` |
| `n_i_min`, `n_i_max`, `n_puntos_n` | Densidad iónica post-choque [cm⁻³] (malla logarítmica) | $10^{19}$, $10^{25}$, 31 |
| `T_min`, `T_max`, `n_puntos_T` | Temperatura de equilibrio post-choque [eV] | 1, 3000, 31 |
| `fraccion_T0` | $T_0/T_{eq}$ del material antes del choque; fija el número de Mach (compresión 3.81) y $T_{e1}\approx0.13\,T_{eq}$ | 0.05 |
| `modelos` | Modelos de tasa comparados | LS, GMS, BPS, FGR |
| `n_sigma` | La diferencia es medible si $\delta\ge n_\sigma\,\sigma_T/T$ | 2 |
| `sigma_mejor` | Mejor precisión publicada en $T$ (TS óptico, Froula 2006; Compton, Glenzer & Redmer 2009): fija el umbral $S\ge1+n_\sigma\sigma$ y la línea $2\sigma$ de la sección 17 | 0.10 |
| `x_ion_minimo`, `factor_presion` | Criterios de ionización del mapa (sección 3b) | 0.9, 1.5 |
| `usar_cache` | Reutiliza `resultados/mapa.npz` si se calculó con los mismos parámetros | `True` |
| `datos_xrts` | Archivo del compendio de experimentos XRTS (si no existe, las figuras se dibujan sin ellos) | `'datos/overview_data.csv'` |
| `puntos` | Puntos $(n_{i1}, T_{eq}, \text{etiqueta})$ de la sección 17 | A $(10^{20},300)$, B $(10^{22},30)$, C $(10^{24},3)$ |
| `N_zonas_puntos` | Zonas de las corridas de la sección 17 | 2000 |
| `convergencia` | Punto, modelo, mallas `N`, malla `N_dt` y factores del paso temporal de la sección 18 | B, GMS, 400–6400, 1600, 1–0.125 |

**`DIAGNOSTICOS`**: un diccionario por diagnóstico con su tipo (`'TS_optico'`, `'XRTS'`, `'IXS_meV'`), qué temperatura
mide (`mide`), los parámetros físicos del criterio de aplicabilidad (longitud de onda, energías y ángulos, densidad
mínima) y los instrumentales de campañas publicadas: extensión `dx` [cm] a lo largo del choque, resolución temporal
`dt` [s] y precisión `sigma` ($\sigma_T/T$). **Cada número viene de la referencia indicada en el campo `ref` o se calcula
de ella; no hay valores supuestos.** Los dos marcados `'compendio'` se calculan de los datos de Dornheim et al. 2026
(sección 16.1): `n_e_min`, la menor densidad sondeada con un haz de keV ($2.4\times10^{22}$ cm⁻³), y `sigma_ajuste`, la
mediana de los errores reportados (0.20). En XRTS la precisión es 10% en el régimen Compton no colectivo y no degenerado
(Glenzer & Redmer 2009) y 20% en los demás (balance detallado, Döppner 2009; ajuste de modelo, compendio). IXS no tiene
precisión publicada (`sigma=None`): no se marca región medible y se informa la precisión que haría falta. Por defecto:
TS óptico 527 y 263 nm (Rinderknecht 2018, Froula 2006), XRTS con fuente láser (Glenzer & Redmer 2009), XRTS en XFEL
(Fletcher 2022) e IXS meV (Griffin 2026). La pirometría óptica y el continuo de rayos X no se incluyen porque sus rangos
de aplicabilidad y su resolución no están publicados para estas condiciones.

Recomendación de uso: Correr primero hasta la sección 10b (pre-diagnóstico y frontera de ionización). Si avisa que
$L_{eq}$ ocupa menos de 20 zonas, subir `N_zonas` o bajar `L_dominio`; si avisa que el choque llega a la pared, bajar
`t_final`; si avisa que el plasma no estaría ionizado, subir `Te0` o la densidad (o asumir que ese punto queda fuera
del modelo).

## 5. Limitaciones

- Calentamiento de pared: Junto al pistón aparecen 2–3 zonas con $T_i$ alta y $\rho$ baja debido a un artefacto numérico de la viscosidad artificial. No afecta la capa si el choque recorre una distancia mucho mayor a $L_{eq}$.
- La ionización variable es de equilibrio local (sin cinética), sin curva fría ni estructura de sólido, sin scattering electrón–átomo y sin líneas.
- No hay conducción iónica ni geometrías cilíndrica o esférica.
- Con ionización fija el estado inicial es un plasma preionizado. En el mapa (sección 15), $T_0 = 0.05\,T_{eq}$ queda bajo la ionización de Saha en buena parte del plano: el material antes del choque se trata como plasma, y la región rayada de los mapas marca dónde ni siquiera el estado final estaría totalmente ionizado.
- El mapa usa la capa local sin conducción. Como $\Pi_c\approx0.16$ en todo el plano, la conducción alarga la capa y reduce la diferencia entre modelos; la sección 17 lo cuantifica con el código completo en tres puntos.
- Los criterios de aplicabilidad son condiciones físicas calculadas con parámetros publicados (sección 16), y los parámetros instrumentales son los mejores publicados; la señal supone la sonda ubicada justo detrás del frente (mejor caso). Sólo se incluyen diagnósticos con parámetros publicados.
- Degeneración electrónica: El diagnóstico de Brysk advierte cuando los efectos de degeneración pueden afectar las tasas clásicas de equilibración, la conducción electrónica y la ecuación de estado. Este diagnóstico no modifica la física de la simulación. En el punto C de la sección 17 ($T/T_F\approx0.08$) la conductividad de Spitzer y la EOS clásica no valen.
- Modelos fuera de validez: Si el modelo de acoplamiento queda indefinido en una zona fuera de equilibrio, la simulación se detiene y conserva las instantáneas calculadas hasta ese momento. Con validez_en_todas_las_zonas = True, también se revisan las zonas en equilibrio. La ausencia de advertencias de fuera de validez no garantiza que las aproximaciones físicas del modelo sean aplicables.
