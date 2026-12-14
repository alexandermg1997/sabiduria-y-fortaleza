# Plan de monetización sprint — entrada al YPP antes del 1-feb-2027

> Creado el 2026-12-13. Rama: `feat/monetization-sprint-fase0`.
> Fuentes oficiales: blog de YouTube "New opportunities to earn and changes to the
> YouTube Partner Program" (10-ago-2026) y páginas de soporte del YPP.

## Lo que cambia el 1 de febrero de 2027

| | Hasta el 31-ene-2027 | Desde el 1-feb-2027 |
|---|---|---|
| Entrada YPP (anuncios/Premium) — canales nuevos | 1.000 subs + 4.000 h cualificadas (365 d) **o** 10M vistas Shorts cualificadas (90 d) | 1.000 subs + **8.000 h** (365 d) **o 20M** vistas Shorts (90 d) |
| Cobrar del fondo de Shorts | Estar en YPP + aceptar el módulo | Además: **10M de vistas Shorts cualificadas rodantes (90 d) cada mes**; si no, se pausa (el largo sigue pagando y se reanuda solo al volver a cruzar) |
| Fan Funding / Shopping (500 subs + 3.000 h o 3M Shorts/90d) | Sin cambios | Sin cambios |
| Canales ya dentro del YPP | — | No les afectan los nuevos umbrales de entrada |

Consecuencias estratégicas:

1. **Entrar antes del 1-feb bloquea para siempre la monetización de vídeos largos** sin tener que cumplir jamás las 8.000 h. Ese es el premio de la Carrera A.
2. La vía Shorts hacia el YPP (10M/90d) es hoy inalcanzable como plan: ~150K vistas/90d actuales = ~1,5%. Se trata como lotería alcista, no como ruta.
3. **La ruta viable es la de horas cualificadas en vídeo largo** (búsqueda eterna + maratón de serie). Las horas de Shorts en el feed no cuentan.
4. Monetizar ≠ cobrar un sueldo al principio: a esta escala los anuncios son decenas de USD/mes. El producto digital y los afiliados son el ingreso real mientras tanto.

## Foto real del canal (12-dic-2026, verificada por API/DB)

- Suscriptores: **719** (faltan 281 para 1.000).
- Vistas Shorts acumuladas: ~167K; estimadas en 90 días: ~150K.
- Horas de vídeo largo: ~21–43 h estimadas (máximo teórico 142 h); 7 vídeos largos públicos con 47–183 vistas cada uno.
- Facebook: 78.802 vistas / 311 reels (media 253), 239 seguidores. Instagram: 10.202 / 305, 188 seguidores.
- Retención (Meta): watch medio FB ~8 s (mediana, datos disponibles), mejor caso 25% de finalización. IG ~3 s.
- El 98% de las vistas de cada Short ocurre en 72 h; sin cola eterna.

## Matemáticas de la Carrera A (4.000 h antes del 31-ene)

| Visionado medio por vídeo largo | Vistas necesarias para 4.000 h |
|---|---|
| 3 min (vídeo de 12 min) | 80.000 |
| 5 min | 48.000 |
| 7,5 min (vídeo de 15 min) | 32.000 |

Con 8 episodios: ~4.000–6.000 vistas/episodio, o 1–2 episodios que despegan en búsqueda/mes. Suscriptores: a la conversión histórica (~4,3 subs/1.000 vistas) los 281 que faltan equivalen a ~65K vistas; la serie con promesa de continuación mejora esa conversión.

## Fases

### Fase 0 — Cimientos (13–19 dic) ✅ EN CURSO en esta rama
- [x] Este documento guardado en el repo.
- [x] Analíticas reales: scope `yt-analytics.readonly`, `averageViewDuration` /
  `averageViewPercentage` / minutos vistos vía YouTube Analytics API v2 en
  `analytics_service.py`; dejar de fabricar retención/duración media/CTR;
  quitar "insights" inventados; bloque `monetization_progress` con umbrales 2026/2027.
- [x] Comentario fijado reconectado: los runners registran `plan_editorial` con
  `pregunta_comentario` (rotada por video) para que `multi_publisher` la publique.
- [x] Short → largo: la Data API **no** soporta `relatedVideoId` (tracker oficial
  cerrado como Won't Fix, nov-2026). Alternativa implementada: línea de enlace en
  la descripción (`📺 Historia completa: …watch?v=…`) + mismo enlace en el comentario
  fijado + helper `set_short_related_link()` para Shorts ya publicados. El paso manual
  en Studio (enlace nativo) queda como tarea opcional por vídeo.
- [x] Gancho de 3 segundos en `master_short_planner.py`: escena 1 ≤14 palabras con
  nombre propio + stake concreto.
- [x] `competitor_spy`: refresco semanal programado en `internal_cron` con caché en
  `storage/competitor_benchmark_cache.json`.
- [ ] **Manual (requiere tus cuentas, no hecho en código):**
  - [ ] Activar la **YouTube Analytics API** en Google Cloud Console para el proyecto
        `1052777684579` (verificado el 13-dic: la API aún no está habilitada en el proyecto;
        sin esto Analytics devuelve 403 `accessNotConfigured` aunque el token sea válido).
  - [ ] Reautorizar el canal (`conectar_youtube.bat`) para conceder el scope de Analytics.
  - [ ] Leer contadores exactos en YouTube Studio → Monetización (línea base oficial).
  - [ ] Vincular AdSense y activar verificación en 2 pasos.
  - [ ] Publicar el Devocional 30 días en Gumroad/LemonSqueezy ($7) y enlazarlo.
  - [ ] Solicitud a Amazon Afiliados (Biblias de estudio) con divulgación.
  - [ ] Auditoría anti-rechazo: variar estructura/plantilla por episodio, documentar
        licencias de música, no copiar texto literal de traducciones con derechos.

### Fase 1 — Sprint de serie (20 dic – 10 ene)
- 2 vídeos largos/semana (10–16 min) de temas validados por demanda/búsqueda:
  Oseas, Viuda de Naín, La Sunamita, Pedro… (en diciembre despegaron en Shorts con
  1.000–2.600 vistas pese a la caída general). Capítulos, listas, pantalla final.
- 1–2 Shorts/día embudo con formato nuevo (gancho <3 s, 55–80 s como variante de
  test frente al 90–120 s de la guía, enlace a episodio, promesa de serie).
- 3 posts de comunidad/semana; responder comentarios en <2 h.
- Puerta 10-ene: si tras 4 episodios media <3 min y <500 vistas/episodio → cambiar
  tema/formato según retención; si subs <850 → reforzar CTA de serie.

### Fase 2 — Cierre y solicitud (11–31 ene)
- Solo ganadores (CTR >4%, visionado >40%); "Parte 2"; compilación larga legítima.
- Solicitar el YPP **el día en que se cruce el umbral** (la revisión puede tardar ~1 mes).
- Si el 31-ene llega sin 4.000 h: la serie sigue acumulando para las 8.000 h de 2027.

### Fase 3 — Régimen 2027
- Meta: 8.000 h cualificadas (ventana 365 d) + 1.000 subs.
- Fan Funding (3M Shorts/90d) como primer ingreso de YouTube si un Short rompe.
- Fondo de Shorts = bono condicionado a 10M rodantes; no entra en el presupuesto.
- Ingreso real interino: producto digital + afiliados + donaciones.

## Stack de ingresos por velocidad
1. Producto digital (esta semana, sin umbrales).
2. Afiliados Amazon / Ko-fi / Telegram VIP (esta semana).
3. Fan Funding de YouTube (tras viral ~3M/90d).
4. Anuncios de vídeo largo (YPP).
5. Fondo de Shorts (solo con 10M rodantes).
6. Meta/TikTok (invitación / 10K seguidores: largo plazo).
