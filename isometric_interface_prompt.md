# Prompt maestro — Interface isométrica 20 x 3.5 (tienda de zapatillas)

## Objetivo
Crear una ilustración **isométrica 2.5D altamente detallada** de una **tienda de zapatillas deportivas**, tomando como referencia el estilo visual de las panorámicas 360° adjuntas (espacio angosto, iluminación LED, estética tecnológica/coleccionista), presentada como un **slice arquitectónico** dentro de un barrio urbano.

## Proporciones y composición
- **Formato horizontal panorámico** con relación de aspecto aproximada **20:3.5** (equivalente a 40:7).
- Cámara en vista isométrica 3/4, ángulo de ~30° vertical.
- Escena recortada tipo “diorama”, donde se vea:
  - Interior principal de la tienda (pasillo largo y estrecho).
  - Fachada parcial y acceso.
  - Fragmentos de edificios/entorno colindante (acera, calle, señalética, vegetación urbana mínima).
- Mantener lectura clara de profundidad longitudinal (entrada → caja/mostrador → zona final).

## Prompt principal (copiar/pegar)
**Highly detailed isometric 2.5D architectural slice illustration of a lively sneaker boutique, shown as a cropped section of a multi-story building integrated within a surrounding neighborhood. Ultra-wide composition with strict 20:3.5 ratio, long narrow interior corridor inspired by a real collectible sneaker gallery: matte black display walls, metallic ribbed wall/ceiling cladding, polished gray tile floor, RGB LED strip accents, floating shelves packed with premium sneakers, streetwear collectibles, miniature art toys, and retro-tech decor. Include a luminous checkout counter at one end, bright backlit hero wall with curated sneakers, digital screens, framed pop-culture posters, subtle neon signage, and reflective materials with cinematic bloom. Exterior slice includes sidewalk, curb, a parked scooter, urban signage, and adjacent mixed-use facades to contextualize the store in a dense neighborhood. Add tiny stylized people browsing and staff at counter for scale and energy. Isometric perspective, crisp linework, physically plausible lighting, high micro-detail, clean edge masking, vibrant but controlled cyber-urban palette (charcoal, steel gray, electric cyan, magenta, lime accents), premium concept-art finish, 8k detail, no fisheye distortion, no text watermark.**

## Negative prompt sugerido
- fisheye lens, spherical panorama distortion, warped walls
- low detail, blurry textures, flat lighting, overexposed highlights
- empty shelves, unrealistic product scale, broken perspective
- messy typography, random logos, watermark, signature
- cartoonish proportions, low-poly look, noisy artifacts

## Guía de dirección de arte (basada en tus 360°)
1. **Arquitectura interior**
   - Túnel lineal estrecho con paredes oscuras y techo metálico acanalado.
   - Iluminación principal con tiras LED longitudinales en techo.
2. **Merchandising**
   - Estanterías negras continuas a ambos lados con zapatillas en distintos niveles.
   - Mezcla de pares premium + piezas de colección (cajas, figuras, objetos retro).
3. **Zona de caja y foco visual**
   - Mostrador limpio al fondo o en tercio final.
   - Muro retroiluminado detrás para destacar modelos icónicos.
4. **Integración barrial**
   - Sección del edificio con contexto urbano (acera, calle, vecinos, señalética).
   - Mantener la tienda como protagonista (70%) y entorno como soporte (30%).

## Parámetros sugeridos por motor
### Midjourney v6+
- `--ar 40:7 --stylize 250 --quality 1 --chaos 8 --v 6`

### Stable Diffusion XL / Flux
- Resolution base recomendada: `2048x3584` (o cualquier múltiplo cercano a 40:7).
- CFG: 5–7
- Steps: 30–50
- Sampler: DPM++ 2M Karras (o equivalente)
- Hires fix opcional para microdetalle (1.5x–2x)

## Variante cinematográfica (opcional)
**Same scene, dusk ambiance outside and vivid interior glow, stronger contrast between cool urban exterior and warm-magenta/cyan interior LEDs, subtle volumetric light beams, reflective floor highlights, premium editorial architecture rendering style.**
