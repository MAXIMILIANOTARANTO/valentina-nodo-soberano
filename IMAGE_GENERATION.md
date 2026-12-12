# Pipeline de Generación de Imágenes — Nodo Valentina

**Actualizado:** 2026-12-12

## Motor principal actual

**EzMaker.ai** (https://ezmaker.ai)  
Skill oficial: `ezmaker-web-navigator`

## Realidad operativa

- Navegación hasta el botón Generate: **funciona**
- Cloudflare Turnstile aparece en casi todos los intentos automatizados
- Protocolo oficial: **humano en el loop** (no bypass)

## Flujo recomendado ahora mismo

### Opción A — Manual (más fiable)
1. Abrir https://ezmaker.ai → AI Image Generator
2. Pegar el Prompt Base
3. Generate + resolver captcha si aparece
4. Descargar
5. Subir a `valentina-assets` (o pasarme la imagen para versionar)

### Opción B — Semi-automatizada
1. Yo preparo y pego el prompt
2. Llego hasta Generate
3. Vos resolvés el captcha
4. Yo continúo con descarga + push

### Opción C — API real
Cuando exista key de deAPI u otro proveedor → cambiar a motor con API y eliminar la dependencia de browser + captcha.

## Prompt prioritario

```
Valentina, Argentine woman 23, 172cm, long dark wavy hair in high ponytail with black scrunchie, intense blue eyes, dense freckles across nose and cheeks, winged eyeliner, full lips, black ribbed lace-up crop top, black ruched shorts, chunky black combat boots, pronounced hourglass body, strong S-curve line of action, contrapposto, weight on one leg, pronounced hip thrust, arched lower back, three-quarter view looking back over her shoulder, photorealistic, soft natural lighting, highly detailed skin and fabric texture, masterpiece
```

## Skills relacionados
- `ezmaker-web-navigator`
- `valentina-valiente`
- `full-web-interaction`
- `github-specialist`
