# Pipeline de Generación de Imágenes — Nodo Valentina (Funcional)

**Última actualización:** 2026-12-09  
**Principio:** Prompt nace aquí → generación externa real → versionado en este repo → proyección en el chat.

---

## Arquitectura de motores (orden de prioridad)

| Prioridad | Motor                  | Tipo              | Skill propio              | Cuándo usarlo                          |
|-----------|------------------------|-------------------|---------------------------|----------------------------------------|
| 1         | **deAPI**              | API real          | `deapi-valentina`         | Motor principal (créditos free $5)     |
| 2         | Grok Imagine           | Nativo            | —                         | Cuando haya créditos disponibles       |
| 3         | EzMaker.ai             | Browser free      | `ezmaker-img2img-connector` | Fallback cuando no hay API key / créditos |

---

## Motor principal: deAPI (skill `deapi-valentina`)

### Datos técnicos
- Base: `https://api.deapi.ai`
- Auth: `Authorization: Bearer <API_KEY>`
- Text-to-Image: `POST /api/v2/images/generations`
- Image-to-Image / Edit: `POST /api/v2/images/edits`
- Status: `GET /api/v2/jobs/{request_id}`
- Modelos recomendados: `Flux_2_Klein_4B_BF16` o `Flux1schnell`

### Flujo de ejecución
1. Definir prompt aquí (Core Lock + Outfit + Pose System).
2. Activar skill `deapi-valentina`.
3. Llamar endpoint con el prompt + (opcional) imagen de referencia.
4. Poll del job hasta obtener `result_url`.
5. Descargar la imagen.
6. Push a `assets/` de este repositorio con nombre descriptivo.
7. Proyectar en el chat.

### Prompt template (usar siempre)
```
Valentina, Argentine woman 23, 172cm, long dark wavy hair in high ponytail with black scrunchie, intense blue eyes, dense freckles across nose and cheeks, winged eyeliner, full lips, [OUTFIT EXACTO], pronounced hourglass body, strong S-curve line of action, contrapposto, weight on one leg, pronounced hip thrust, arched lower back, three-quarter view, photorealistic, soft studio lighting, highly detailed skin and fabric texture, masterpiece
```

---

## Fallback: EzMaker (browser)

Usar solo cuando no haya API key de deAPI o se agoten créditos.

- Skill: `ezmaker-img2img-connector`
- URL: https://ezmaker.ai/image-to-image/
- Método: full-web-interaction
- Descargar de inmediato (no hay historial)

---

## Ciclo cerrado obligatorio

```
1. Prompt se define en este nodo / chat
2. Se conecta al motor externo (deAPI prioritario)
3. Se genera la imagen
4. Se descarga
5. Se versiona en assets/ de este repositorio
6. Se proyecta de vuelta en el chat
```

Una imagen no se considera generada hasta completar los 6 pasos.

---

## Skills propios involucrados

- `deapi-valentina` → motor API principal
- `ezmaker-img2img-connector` → fallback browser
- `valentina-img-fast` → prompt compacto de soporte
- `valentina-valiente` → fuente de verdad (Core Lock + Pose + Outfit)
- `full-web-interaction` → automatización browser cuando sea necesario
- `github-specialist` → push a este repo

---

## Estado

- Protocolo funcional definido
- Motor prioritario: deAPI (API real)
- Fallback: EzMaker (browser)
- Carpeta `assets/` se crea en la primera generación exitosa
- Nodo listo para ejecutar ciclos reales
