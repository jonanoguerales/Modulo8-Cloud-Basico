# Modulo8-Cloud-Basico — Despliegue en GitHub Pages

Práctica del módulo Cloud: desplegar manualmente la app Rick and Morty en GitHub Pages.

**Repositorio:** https://github.com/jonanoguerales/Modulo8-Cloud-Basico  
**URL desplegada:** https://jonanoguerales.github.io/Modulo8-Cloud-Basico/

---

## Qué he configurado

Antes de desplegar, he preparado el proyecto para que funcione en GitHub Pages:

- En `vite.config.ts` he puesto `base: './'` para que el build genere rutas relativas a los assets.
- En `router.component.tsx` he cambiado `BrowserRouter` por `HashRouter` para que la navegación funcione bien en Pages.

Los datos los obtiene la app de la API pública de Rick and Morty (`https://rickandmortyapi.com/api`).

---

## Cómo he hecho el despliegue

### 1. Instalar y subir el código

```bash
npm install
```

```bash
git init
git add .
git commit -m "initial commit"
git branch -M master
git remote add origin https://github.com/jonanoguerales/Modulo8-Cloud-Basico.git
git push -u origin master
```

### 2. Generar el build

```bash
npm run build
```

Se crea la carpeta `dist/` con los archivos de producción.

### 3. Desplegar en la rama gh-pages

He creado una rama `gh-pages`, he borrado todo excepto `dist/` y he movido el contenido de `dist/` a la raíz:

```
assets/
index.html
```

```bash
git add .
git commit -m "upload files"
git push -u origin gh-pages
```

### 4. Activar GitHub Pages

En el repositorio: **Settings → Pages** y comprobar que la rama de publicación es `gh-pages`.

---

## Actualizar el despliegue

Si cambio algo en el código:

```bash
git checkout master
npm run build
git add .
git commit -m "update"
git push
```

Después repito en `gh-pages`: copio el contenido de `dist/` a la raíz, commit y push.
