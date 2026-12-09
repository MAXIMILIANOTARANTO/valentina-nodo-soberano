# Pipeline de Generación de Imágenes — Nodo Valentina

**Última actualización:** 2026-12-09  
**Principio:** El prompt nace aquí. La generación ocurre en la web externa. El resultado se versiona en este repositorio y se proyecta de vuelta en el chat.

---

## Flujo operativo exacto (cerrar el ciclo)

```
1. Prompt se define aquí (en este nodo / chat)
2. Se conecta a la web externa mediante full-web-interaction / browser
3. Se genera la imagen en el servicio externo
4. Se descarga la imagen
5. Se sube (push) a este repositorio en /assets/
6. Se proyecta de nuevo en el chat
```

Este ciclo es el único flujo válido de este nodo.

---

## Motores externos disponibles

### 1. EzMaker.ai (Img2Img) — Fallback principal free
- URL: https://ezmaker.ai/image-to-image/
- Skill: `ezmaker-img2img-connector`
- Método: browser automation (full-web-interaction)
- Ventaja: gratuito, no requiere login permanente, image-to-image
- Limitación: sin historial, hay que descargar de inmediato

### 2. Otros posibles (a formalizar)
- deAPI u otras APIs con créditos
- Canva Magic Studio (vía skill valentina-canva-webapp)
- Cualquier otro servicio web accesible por browser

---

## Protocolo detallado de ejecución

### Paso 1 — Definir el prompt (aquí)
Usar siempre el Prompt Base del nodo + Pose System + Outfit exacto.

Ejemplo actual prioritario:
```
Valentina, Argentine woman 23, 172cm, long dark wavy hair in high ponytail with black scrunchie, intense blue eyes, dense freckles across nose and cheeks, winged eyeliner, full lips, black ribbed lace-up crop top, black ruched shorts, chunky black combat boots, pronounced hourglass body, strong S-curve line of action, contrapposto, weight on one leg, pronounced hip thrust, arched lower back, three-quarter view looking back over shoulder, photorealistic, soft natural lighting, highly detailed skin and fabric texture, masterpiece
```

### Paso 2 — Conectar a la web externa
Activar `full-web-interaction` + skill del conector correspondiente (actualmente `ezmaker-img2img-connector`).

Abrir el sitio, subir referencias fuertes (character sheet + lifestyle Dark Street si es posible), pegar el prompt y generar.

### Paso 3 — Generar
Ejecutar la generación en el servicio externo. Esperar resultado.

### Paso 4 — Descargar y versionar en GitHub
- Descargar la imagen generada.
- Guardarla localmente con nombre descriptivo (ej: `valentina_darkstreet_lookback_001.jpg`).
- Hacer push a este repositorio en la carpeta `assets/`.
- Actualizar un índice simple en `assets/README.md` si es necesario.

### Paso 5 — Proyectar en el chat
Una vez versionada en el repo, mostrar la imagen de vuelta en la conversación (usando el archivo descargado o el enlace raw de GitHub).

---

## Skills y conectores involucrados

| Skill / Conector              | Rol en el pipeline                          |
|-------------------------------|---------------------------------------------|
| valentina-valiente            | Fuente de verdad (Core Lock + Pose + Outfit)|
| ezmaker-img2img-connector     | Fallback free Img2Img vía web               |
| full-web-interaction          | Navegación y automatización del sitio       |
| github-specialist             | Push de la imagen al repositorio            |
| grok-imagine-*                | Soporte de prompts y moderación             |

---

## Estado de implementación

- Protocolo definido y versionado (este archivo)
- EzMaker identificado como motor free principal
- Carpeta `assets/` aún no creada (se crea en la primera generación exitosa)
- Ciclo completo listo para ejecutarse

---

**Regla del nodo:**  
No se considera generada una imagen hasta que esté versionada en este repositorio y proyectada de vuelta en el chat.
