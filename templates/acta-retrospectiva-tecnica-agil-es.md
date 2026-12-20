# Acta de Retrospectiva Técnica Ágil (Sprint Tech Retro MoM)

> **Licencia:** MIT · **Idioma:** Español · **Uso recomendado:** Equipos de ingeniería Android/Web, arquitectura y QA tras cada sprint.  
> **Captura privada sin bots:** Graba hasta 3 h con pantalla apagada en Android (**METRA On-Device Engine** — 300 min/mes gratis de inglés offline) y exporta el acta estructurada con **METRA Super Intelligence**.

## Datos de la Sesión
| Campo | Información |
| :--- | :--- |
| **Sprint / Release** | `[Sprint #XX · Versión vX.Y.Z]` |
| **Fecha / Duración** | `DD/MM/AAAA · 60–90 min` |
| **Facilitador** | `[Tech Lead / Scrum Master]` |
| **Participantes** | `[Mobile, Backend, QA, Producto, DevOps]` |
| **Modo de grabación** | Local en dispositivo (`M4A 64 kbps mono`, sin bot en la sala) |

---

## 1. Métricas Clave del Sprint
| Indicador | Objetivo | Resultado Real | Estado |
| :--- | :--- | :--- | :--- |
| Velocity / Story Points | `[XX]` | `[YY]` | `[OK / Desvío]` |
| Defectos `P0 / P1` en producción | `0` | `[X]` | `[OK / Alerta]` |
| Tiempo medio de revisión PR | `< 24 h` | `[XX h]` | `[OK / Mejora]` |
| Cobertura de pruebas automáticas | `>= XX%` | `[YY%]` | `[OK / Mejora]` |

## 2. Qué Funcionó / Qué Frena / Experimentos
- **Mantener (Qué funcionó bien):**
  - `[Ej.: Integración continua sin bloqueos, entregas pequeñas y revisables]`
- **Cuellos de botella de arquitectura o proceso:**
  - `[Ej.: Archivos de audio/assets pesados retrasando pruebas en redes móviles]`
  - `[Ej.: Dependencia manual entre QA y despliegue]`
- **Experimentos para el próximo sprint:**
  - `[Ej.: Estandarizar validación automática antes del release]`

## 3. Acuerdos Técnicos (Decisiones)
1. **Acuerdo 1:** `[Reforzar pruebas de regresión antes del cierre del sprint]`
2. **Acuerdo 2:** `[Reducir deuda técnica reservando 15% de capacidad]`
3. **Acuerdo 3:** `[Documentar riesgos de privacidad/offline en cada feature crítica]`

## 4. Acciones de Mejora y Responsables
| Prioridad | Acción concreta | Responsable | Fecha límite | Criterio de cierre |
| :--- | :--- | :--- | :--- | :--- |
| `P0` | `[Resolver flakiness en suite de integración]` | `[Nombre]` | `DD/MM/AAAA` | `[5 ejecuciones verdes]` |
| `P1` | `[Optimizar compresión de audio local con FFmpeg]` | `[Nombre]` | `DD/MM/AAAA` | `[Reducción > 80% peso]` |
| `P2` | `[Actualizar checklist de arquitectura offline]` | `[Nombre]` | `DD/MM/AAAA` | `[PR fusionado]` |

---
*Herramientas gratuitas sin registro:* [Planificador Bitrate & FFmpeg](https://metra-transcripts-ai.web.app/meeting-bitrate-storage-planner) · [Guía Offline Android ES](https://metra-transcripts-ai.web.app/es/app-grabar-reuniones-offline-android) · [METRA en Google Play](https://play.google.com/store/apps/details?id=com.meetingtranscripts.app&referrer=utm_source%3Dgithub%26utm_medium%3Dtpl_retro_es)
