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

```powershell
git clone <URL-del-repositorio>
cd lanzador-dados
npm install
npm run dev      # servidor de desarrollo
npm run build    # compilación para producción
```

## Decisiones técnicas

- Three.js + cannon-es. Rapier (@dimforge/rapier3d-compat) queda como plan B.
- El porqué de la elección: física más ligera, 35 kB frente a 1 669 kB de Rapier.
- Dice Box descartado (Babylon+Ammo, resultado sale de la física, recursos externos).
- El resultado lo calcula Web Crypto, separado de la física. Más tarde la cara superior se reetiqueta para mostrar ese valor (Fase 6).
- Código modularizado en varios archivos. La física irá detrás de un módulo con interfaz estable (p. ej. `fisica.js`) para poder cambiar de motor tocando solo ese archivo.
- Carga diferida (import() dinámico) del motor 3D y de la física en el primer lanzamiento.
- Flujo de ramas: `main` para despliegue y `develop` para desarrollo. Commits: prefijo en inglés, mensaje en español.

## Hallazgos importantes

- Suelo: usar `CANNON.Plane` (girado con setFromEuler(-π/2,0,0)), NO una caja: con caja el d10 se hundía en el 25 % de las tiradas; con plano, 20/20 se asentaron sobre cara (y_final ≈ 0,037 con radio 0,8).
- Geometría no indexada: usar `mergeVertices` (three/addons/utils/BufferGeometryUtils.js), borrando antes normal y uv, para pasar vértices únicos + caras a `CANNON.ConvexPolyhedron` (d20: 12 vértices y 20 caras).
- d10 por código: 12 vértices (anillo de 10 con y alternando ±a, a=(1−cos36°)/(1+cos36°)≈0,1056, más 2 polos) y 10 caras cuadriláteras, orden antihorario visto desde fuera.
- Bucle con requestAnimationFrame solo mientras haya movimiento (isSleeping en Rapier). Variable `animando` activada ANTES de cualquier await para evitar dobles bucles.
- Pendiente de comprobar: d4, d8, d12, rendimiento con muchos dados y móvil (Fase 6).

## Registro de fases

- [x] Fase 0 — Comprobación del entorno
- [ ] Fase 1 — Análisis, arquitectura y preparación (en curso)
  - [x] Prueba de concepto y creación del proyecto
