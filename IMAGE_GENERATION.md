# Pipeline de Generación de Imágenes — Nodo Valentina

**Última actualización:** 2026-12-09  
**Sitio principal a dominar:** https://ezmaker.ai

---

## Principio

Prompt nace aquí → se usa EzMaker.ai (Text-to-Image o Image-to-Image) → se descarga el resultado → se versiona en este repo (`assets/`) → se proyecta en el chat.

---

## Cómo usar EzMaker (flujo real aprendido)

### 1. Entradas principales
- **AI Image Generator** → Text-to-Image (recomendado cuando no hay referencia)
- **Image to Image AI** → cuando se tiene una imagen base fuerte de Valentina
- **AI Photo Editor** → para ediciones posteriores

### 2. Flujo práctico recomendado (Text-to-Image)
1. Ir a https://ezmaker.ai → **AI Image Generator**
2. Pegar el Prompt Base del nodo (ya optimizado)
3. Elegir ratio (preferir 2:3 o 9:16)
4. Click **Generate**
5. Si aparece Cloudflare “Verify you are human” → resolver manualmente
6. Esperar resultado
7. Descargar la imagen
8. Subirla a este repositorio en `assets/`
9. Proyectar en el chat

### 3. Manejo de Captcha (protocolo oficial del nodo)
Cuando aparezca el captcha de Cloudflare:
- La automatización se detiene
- Se avisa al usuario
- El usuario resuelve el captcha
- Se confirma y se continúa con la descarga y versionado

Este es el método más fiable y pragmático.

### 4. Prompt prioritario actual
```
Valentina, Argentine woman 23, 172cm, long dark wavy hair in high ponytail with black scrunchie, intense blue eyes, dense freckles across nose and cheeks, winged eyeliner, full lips, black ribbed lace-up crop top, black ruched shorts, chunky black combat boots, pronounced hourglass body, strong S-curve line of action, contrapposto, weight on one leg, pronounced hip thrust, arched lower back, three-quarter view looking back over her shoulder, photorealistic, soft natural lighting, highly detailed skin and fabric texture, masterpiece
```

---

## Prioridad de motores (actualizada)

1. **EzMaker.ai** (sitio a dominar e integrar) — free, browser
2. deAPI (si hay API key disponible)
3. Grok Imagine (cuando haya créditos)

---

## Skills relacionados

- `ezmaker-img2img-connector` → skill de soporte para este flujo
- `valentina-valiente` → Core Lock + Pose + Outfit
- `full-web-interaction` → automatización hasta el punto del captcha
- `github-specialist` → versionado en este repo

---

## Estado actual de integración

- Prompt listo y probado en la interfaz de EzMaker
- Navegación hasta Generate funcionando
- Captcha identificado y protocolo de manejo definido
- Ciclo cerrado (descarga → assets/ → chat) listo para ejecutarse una vez pasado el captcha

**EzMaker es el motor principal a aprender y dominar en este nodo.**
