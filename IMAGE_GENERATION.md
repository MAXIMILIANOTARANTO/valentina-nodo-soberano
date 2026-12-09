# Generación de Imágenes — Recursos Externos y Skills

**Última actualización:** 2026-12-09

Este nodo utiliza una estrategia híbrida para generar imágenes de Valentina de forma consistente y soberana.

## 1. Prioridad de motores

| Prioridad | Motor | Tipo | Cuándo usarlo |
|-----------|-------|------|---------------|
| 1 | Grok Imagine | Nativo | Cuando haya créditos disponibles |
| 2 | EzMaker.ai (Img2Img) | Externo free | Cuando Grok Imagine esté limitado o se necesite image-to-image gratuito |
| 3 | Otros conectores (deAPI, etc.) | API externa | Cuando se configuren créditos o se necesite mayor control |

## 2. Skill principal de fallback externo

**ezmaker-img2img-connector**  
Ubicación original: `skills-soberanos/skills/ezmaker-img2img-connector/`

- Trigger: `ezmaker`, `image to image`, `fallback imagen`, `usa ezmaker`, `img2img externo`
- Función: Image-to-Image gratuito vía browser (full-web-interaction)
- URL: https://ezmaker.ai/image-to-image/
- Requiere referencias fuertes (preferir design sheets o fotos de alta fidelidad de Valentina)
- Prompt optimizado ya incluye Core Lock + Outfit Library

### Flujo recomendado con EzMaker
1. Activar skill `ezmaker-img2img-connector`
2. Subir 1-2 referencias fuertes (character sheet + lifestyle)
3. Usar el Prompt Base de este nodo + Pose System
4. Generar en ratio 2:3 o 9:16
5. Descargar de inmediato (no hay historial persistente)

## 3. Skills de soporte en el ecosistema

- **valentina-valiente** → Character bible + Pose System + Outfit Library (fuente de verdad)
- **grok-imagine-moderation-expert** → Entender y evitar bloqueos de moderación
- **grok-imagine-uncensored-prompt-master** → Prompts de alta fidelidad anatómica
- **full-web-interaction** → Navegación y automatización de sitios externos (EzMaker, etc.)
- **valentina-canva-webapp** → Diseño y despliegue visual en Canva + webapp

## 4. Estrategia operativa de este nodo

1. **Intentar primero Grok Imagine** con el Prompt Base + Pose System.
2. Si hay límite de créditos → activar inmediatamente `ezmaker-img2img-connector`.
3. Mantener siempre las mismas 2-3 referencias base (character sheet + Dark Street lifestyle) para consistencia facial.
4. Versionar las mejores generaciones en la carpeta `assets/` de este repositorio.
5. Registrar prompts exitosos y resultados en este nodo (no depender del repo principal).

## 5. Prompt listo para copiar (EzMaker / Grok)

```
Valentina, Argentine woman 23, 172cm, long dark wavy hair in high ponytail with black scrunchie, intense blue eyes, dense freckles across nose and cheeks, winged eyeliner, full lips, [OUTFIT], pronounced hourglass body, strong S-curve line of action, contrapposto, weight on one leg, pronounced hip thrust, arched lower back, three-quarter view, photorealistic, soft studio lighting, highly detailed skin and fabric texture, masterpiece
```

## 6. Estado actual de conectores

- EzMaker: operativo como fallback free (browser automation)
- deAPI / otros: mencionados en historial pero no formalizados aún en este nodo
- Canva: disponible vía skill `valentina-canva-webapp` y conectores Canva

---

**Principio del nodo:**  
La generación de imágenes debe ser resiliente. Si un motor falla, el nodo tiene ruta alternativa externa sin depender de un solo proveedor.
