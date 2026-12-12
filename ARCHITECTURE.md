# Arquitectura Valentina Nodo Soberano

**Definida:** 2026-12-12

## Roles

| Capa | Herramienta | Función |
|------|-------------|--------|
| **Generador** | EzMaker.ai | Crear las imágenes (Text-to-Image / Image-to-Image) |
| **Motor + Server** | GitHub | Fuente de verdad, versionado, hosting de assets y HTML |
| **Display** | Canva | Presentación visual, lookbook, diseño final, exportación |

## Flujo oficial

```
1. Prompt (Core Lock + Outfit + Pose)
       ↓
2. EzMaker → genera la imagen
       ↓
3. Descarga → se versiona en GitHub (valentina-assets)
       ↓
4. URL pública de GitHub → se sube a Canva (display)
       ↓
5. Canva organiza, diseña y presenta (lookbook / páginas)
```

## Repositorios

- `valentina-nodo-soberano` → protocolo, skills, STATUS, arquitectura
- `valentina-assets` → imágenes generadas + HTML canónico (server de assets)
- `skills-soberanos` → ezmaker-web-navigator + valentina-valiente

## Principios

1. **GitHub es la única fuente de verdad** de las imágenes canónicas.
2. **EzMaker solo genera**. No almacena el archivo final.
3. **Canva solo muestra y diseña**. Nunca es la fuente primaria del asset.
4. Toda imagen que llegue a Canva debe tener primero su URL en `valentina-assets`.

## Estado actual del ciclo

- Generador (EzMaker): funcional hasta Generate → bloqueado por captcha
- Motor (GitHub): listo
- Display (Canva): conector disponible, pendiente de recibir primeras imágenes
