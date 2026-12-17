# Koko Technology Solutions

Primera versión de la página web de presentación del negocio.

## Incluye
- Catálogo de servicios: celulares, tablets, computadoras, laptops, impresoras y otros equipos.
- Sección informativa del negocio.
- Sección de contacto con acceso a WhatsApp.
- Diseño adaptable a móviles, tablets y computadoras.

## Personalizar los datos de contacto
Abre `index.html` y busca el objeto `BUSINESS` al final del archivo:

```js
const BUSINESS = {
  whatsapp: "", // Código de país + número, sin + ni espacios. Perú: 51...
  address: "",
  hours: "",
  email: ""
};
```

Completa los campos con los datos reales del negocio. Mientras estén vacíos, la web mostrará textos provisionales.

## Publicar con GitHub Pages
En el repositorio, entra a **Settings → Pages**. En **Build and deployment**, selecciona **Deploy from a branch**, elige `main` y la carpeta `/(root)`, y guarda. GitHub mostrará la dirección pública cuando termine la publicación.

Esta es una maqueta estática inicial; todavía no incluye panel administrativo, registro de clientes, seguimiento de reparaciones ni base de datos.
