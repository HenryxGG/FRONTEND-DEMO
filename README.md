# Cromos del Mundial Cloud Edition

## 1. Descripción del proyecto

Este proyecto es una aplicación frontend educativa construida con Vite, React y JavaScript para explorar un álbum digital de cromos del mundial. Toda la información vive en archivos locales dentro de `src/data`, por lo que funciona 100% como sitio estático.

## 2. Relación con el proyecto original MVC

La idea está inspirada en un proyecto anterior llamado `Sitio Web de Cromos del Mundial (MVC + Entity Framework Core)`, pero esta versión elimina por completo el stack de backend tradicional. En lugar de ASP.NET Core, MVC, Entity Framework y SQL Server, aquí se utiliza únicamente React con data dummy local para enseñar el paso inicial hacia una arquitectura cloud moderna.

## 3. Aclaración de que esta fase es solo frontend

Esta entrega corresponde a la Fase 1 del curso de Cloud Architecture: Frontend en la Nube. No usa backend, APIs, base de datos, `fetch`, `Axios` ni llamadas HTTP. Todo el comportamiento se resuelve del lado del cliente.

## 4. Tecnologías usadas

- Vite
- React
- JavaScript
- CSS puro
- Data dummy local

## 5. Cómo instalar

```bash
npm install
```

## 6. Cómo ejecutar

```bash
npm run dev
```

## 7. Cómo compilar

```bash
npm run build
```

## 8. Qué es la carpeta `dist`

La carpeta `dist` es el resultado del proceso de compilación. Contiene los archivos HTML, CSS y JavaScript optimizados que pueden subirse a un servicio de hosting estático.

## 9. Qué es hosting estático

El hosting estático es una forma de publicar sitios web sin servidores de aplicación tradicionales. El proveedor simplemente sirve archivos generados previamente, como `index.html`, hojas de estilo y bundles JavaScript, normalmente apoyados por una CDN.

## 10. Cómo desplegar en S3 + CloudFront

1. Crear un bucket S3 para hosting estático.
2. Ejecutar `npm run build`.
3. Subir el contenido de `dist/` al bucket.
4. Crear una distribución CloudFront apuntando al bucket.
5. Configurar caché, políticas HTTPS y documento raíz.
6. Invalidar caché de CloudFront cuando publiques una nueva versión.

## 11. Cómo desplegar en Amplify

1. Conectar el repositorio en AWS Amplify.
2. Configurar el comando de instalación: `npm ci`.
3. Configurar el comando de build: `npm run build`.
4. Definir `dist` como directorio de salida.
5. Hacer push a `main` para activar despliegues automáticos.

## 12. Cómo desplegar en Vercel

1. Importar el repositorio en Vercel.
2. Detectar el proyecto como Vite automáticamente.
3. Verificar que el build command sea `npm run build`.
4. Verificar que el output directory sea `dist`.
5. Publicar y reutilizar la integración con Git para futuros despliegues.

## 13. Qué son variables de entorno en frontend

Las variables de entorno en frontend permiten parametrizar comportamientos de compilación, por ejemplo mostrar el ambiente o el destino de despliegue. En Vite deben comenzar con el prefijo `VITE_` para que estén disponibles en `import.meta.env`.

## 14. Advertencia: nunca guardar secretos en frontend

Nunca debes guardar llaves privadas, tokens, contraseñas o secretos reales en una aplicación frontend, porque el código final se envía al navegador y puede ser inspeccionado por cualquier usuario.

## 15. Explicación del pipeline CI/CD

El pipeline definido en `.github/workflows/deploy.yml` ejecuta este flujo:

`GitHub Push -> Install -> Build -> AWS Auth OIDC -> S3 Sync -> CloudFront Invalidation`

La idea es que cada push a `main` pueda construir la aplicación y publicar una nueva versión automáticamente sin intervención manual.

## 16. Próxima fase: backend cloud con APIs y base de datos

La siguiente etapa del curso puede ampliar esta solución hacia servicios backend en la nube, autenticación, APIs, base de datos administrada y almacenamiento persistente de la colección.
