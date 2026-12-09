# Laboratorio React con Vite
Nombre: Shirley Tenelanda

## Consulta 1: Formas de dar estilos a un componente en React 
1. **CSS global:** un archivo `.css` importado en `main.jsx` o `App.jsx` (`import './index.css'`) y usado con `className`. Los estilos afectan a toda la aplicación.
2. **Un archivo CSS por componente:** cada componente importa su propio CSS (`import './Navbar.css'`). Es la forma usada en este proyecto. Ojo: igual son estilos globales, solo que organizados por archivo.
3. **CSS Modules:** archivos `.module.css` cuyas clases solo aplican al componente que los importa (`import styles from './Navbar.module.css'`).
4. **Estilos en línea (inline):** con el atributo `style` y un objeto de JavaScript: `<h2 style={{ color: 'red', fontSize: '20px' }}>`. Las propiedades van en camelCase.
5. **CSS-in-JS:** librerías como styled-components o Emotion, donde el CSS se escribe dentro del JavaScript.
6. **Tailwind CSS:** clases utilitarias directamente en el `className`, por ejemplo `className="bg-blue-500 p-4 text-white"`.
7. **Sass/SCSS:** preprocesador de CSS que permite variables, anidación y mixins.
8. **Librerías de componentes:** Bootstrap, Material UI o Chakra UI, que traen componentes ya estilizados.

## Consulta 4: Despliegue en Netlify

**a) ¿Cómo se realiza el despliegue a producción?**

1. Generar la versión de producción del proyecto con `npm run build` sin olvidar ejecutar `npm install`, que crea la carpeta `dist/`.
2. Publicar esa carpeta en Netlify de una de estas formas:
   - **Manual:** entrar a [app.netlify.com/drop](https://app.netlify.com/drop) y arrastrar la carpeta `dist`.
   - **Con GitHub:** subir el proyecto a un repositorio, en Netlify elegir *Add new site → Import an existing project* y configurar:
     - Build command: `npm run build`
     - Publish directory: `dist`
   - **Con la terminal (CLI):** `netlify deploy --prod --dir=dist`

**b) ¿Qué comando se debe ejecutar?**
Para construir el proyecto: `npm run build`
Para publicarlo a producción desde consola: `netlify deploy --prod --dir=dist` (se requiere instalar antes `npm install -g netlify-cli` e iniciar sesión con `netlify login`).
