# Lanzador de dados de rol

Aplicación web para lanzar dados de rol, inicialmente orientada a _Dungeons & Dragons_ (D&D), pero con una arquitectura suficientemente genérica para poder utilizarla con otros juegos de rol.

## Objetivos

- Aprender y profundizar en tecnologías de front-end (`HTML5`, `CSS3`, `JavaScript`, `Three.js`).
- Conocer cómo se combinan un motor gráfico 3D (`Three.js`) y un motor de física (`cannon-es`, con `Rapier` como alternativa) para simular lanzamientos de dados.
- Ofrecer una aplicación bien estructurada y documentada, desplegada para un uso gratuito, como parte de mi aprendizaje (y muestra en mi portafolio).

## Tecnologías

- HTML5, CSS3 y JavaScript moderno (ES6+)
- [Vite](https://vite.dev) 8.4.0: herramienta de desarrollo y compilación
- [Three.js](https://threejs.org) 0.187.0: representación 3D
- [cannon-es](https://github.com/pmndrs/cannon-es) 0.20.0: simulación física
- Git y GitHub Pages: control de versiones y despliegue

## Instalación y ejecución

**Requiere Node.js** (desarrollado con la versión 24.19.0).

```powershell
git clone https://github.com/Natsume-17/lanzador-dados.git
cd lanzador-dados
npm install
npm run dev      # servidor de desarrollo
npm run build    # compilación para producción
```

## Decisiones técnicas

- Three.js + cannon-es: la física pesa 35 kB (gzip) frente a 1 669 kB de Rapier (@dimforge/rapier3d-compat), que queda como plan B.
- Dice Box descartado porque depende de Babylon y Ammo, obtiene el resultado de la propia física (necesito calcularlo aparte) y requiere recursos externos.
- El resultado lo calcula Web Crypto, separado de la física. Más tarde la cara superior se reetiqueta para mostrar ese valor (Fase 6).
- Código modularizado en varios archivos. La física irá detrás de un módulo con interfaz estable (p. ej. `fisica.js`) para poder cambiar de motor tocando solo ese archivo.
- Carga diferida (import() dinámico) del motor 3D y de la física en el primer lanzamiento.
- Flujo de ramas: `main` para despliegue y `develop` para desarrollo. Commits: prefijo en inglés, mensaje en español.
- Separación en tres capas (`logica`, `interfaz`, `infraestructura`) para modularizar el proyecto y hacerlo más mantenible.
- Colores de los dados en variables CSS como fuente única; un color por tipo de dado.

## Hallazgos importantes

- Suelo: usar `CANNON.Plane` (girado con setFromEuler(-π/2,0,0)), NO una caja: con caja el d10 se hundía en el 25 % de las tiradas; con plano, 20/20 se asentaron sobre cara (y_final ≈ 0,037 con radio 0,8).
- Geometría no indexada: usar `mergeVertices` (three/addons/utils/BufferGeometryUtils.js), borrando antes normal y uv, para pasar vértices únicos + caras a `CANNON.ConvexPolyhedron` (d20: 12 vértices y 20 caras).
- d10 por código: 12 vértices (anillo de 10 con y alternando ±a, a=(1−cos36°)/(1+cos36°)≈0,1056, más 2 polos) y 10 caras cuadriláteras, orden antihorario visto desde fuera.
- Bucle con `requestAnimationFrame` solo mientras haya movimiento (en la prueba con Rapier, `isSleeping`; en cannon-es, el sistema de `sleep`). Variable `animando` activada ANTES de cualquier await para evitar dobles bucles.
- Pendiente de comprobar: d4, d8, d12, rendimiento con muchos dados y móvil (Fase 6).

## Estructura prevista

```
src/
  main.js                  # arranque y conexión de módulos (Fase 2)
  style.css                # variables CSS y estilos (Fase 2)
  interfaz/                # lee y pinta el DOM
    controles.js           # cantidad, tipo y botón lanzar (Fase 2)
    paneles.js             # historial y ajustes superpuestos (Fase 2)
    resultados.js          # resultados individuales y total (Fase 4)
  logica/                  # pura, sin DOM ni Three.js
    tipos-dado.js          # d4...d100 (Fase 3)
    aleatorio.js           # Web Crypto, sustituible (Fase 3)
    tirada.js              # resultados, total, d100 (Fase 3)
    historial.js           # regla de las últimas 100 (Fase 4)
  infraestructura/
    almacenamiento.js                     # localStorage (Fase 4)
    escena3d.js, dados3d.js, fisica.js    # carga diferida (Fase 6)
```

**Nota:** los archivos se crean al implementar cada fase.

## Registro de fases

- [x] Fase 0 — Comprobación del entorno
- [x] Fase 1 — Análisis, arquitectura y preparación
  - [x] Prueba de concepto y creación del proyecto
  - [x] Arquitectura y estructura definidas
- [] Fase 2 — Interfaz y diseño responsivo
- [] Fase 3 — Lógica de lanzamiento
- [] Fase 4 — Resultados e historial
- [] Fase 5 — Testing
- [] Fase 6 — Integración 3D
- [] Fase 7 — Funcionalidades adicionales
- [] Fase 8 — Accesibilidad y optimización
- [] Fase 9 — Documentación, pruebas finales y despliegue
