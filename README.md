# MEFS — Ministerio Evangelístico Fuego Santo

Aplicación web responsiva y accesible (diseñada especialmente para adultos mayores) para la membresía de la iglesia **Ministerio Evangelístico Fuego Santo (MEFS)**.

## Pastores
- **Pastor Marco Martínez**
- **Pastora Marianela Sandoval**

## Funcionalidades incluidas
- **Inicio:** Portada con logotipo moderno, pastores, días y horarios de culto (Jueves 20:00 hrs y Domingo 19:00 hrs), cálculo automático en tiempo real de la **Actividad Más Próxima** y **Palabra del Día**.
- **Calendario de la Iglesia:** Vista mensual clara con días marcados, filtro por día y lista cronológica de actividades.
- **Devocionales Diarios:** Reflexiones bíblicas con botón de **lectura en voz alta** para mayor comodidad de los hermanos.
- **Asignaciones de Culto:** Predicación, Coordinación y Ofrenda de cada culto (solo editable por el administrador).
- **Accesibilidad:** Botones `A-` y `A+` para agrandar o reducir la letra, alto contraste y menú grande.
- **Modo Administrador:** Acceso mediante el botón **Admin** (clave inicial: `1234`) para modificar horarios de culto, agregar/editar/eliminar actividades, devocionales y asignaciones.

---

## Cómo subir y publicar gratis en GitHub Pages

1. Crea una cuenta o inicia sesión en [GitHub](https://github.com).
2. Crea un nuevo repositorio público llamado por ejemplo `mefs-app`.
3. Haz clic en **Add file → Upload files** y sube todos los archivos de esta carpeta (`index.html`, `manifest.json`, `README.md` y `.nojekyll`).
4. Haz clic en **Commit changes**.
5. Ve a **Settings → Pages** en tu repositorio.
6. En **Build and deployment → Branch**, selecciona `main` y la carpeta `/ (root)`, luego presiona **Save**.
7. En 1 a 2 minutos tendrás tu enlace público listo (ejemplo: `https://tu-usuario.github.io/mefs-app/`) para compartir por WhatsApp con todos los hermanos de la iglesia.

## Cómo cambiar la clave de administrador
Abre el archivo `index.html`, busca la línea:
```javascript
const ADMIN_PIN = "1234";
```
Cambia `"1234"` por la clave que prefieras y guarda el cambio en GitHub.
