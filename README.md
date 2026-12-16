# Angular 16 Starter

Aplicación Angular **16.2** con la estructura clásica de módulos.

- `AppModule` y `AppRoutingModule`
- Componentes declarados en el módulo, con `templateUrl` y `styleUrls`
- Change detection con `zone.js`
- Ruta inicial en `HomeComponent`

## Requisitos

- Node.js 18
- npm 9 o superior

## Arranque

```bash
npm install
npm start
```

Abre `http://localhost:4200/`.

## Rutas

Definidas en `src/app/app-routing.module.ts`.

| Ruta | Componente      |
| ---- | --------------- |
| `/`  | `HomeComponent` |

## Generar piezas nuevas

```bash
npx ng generate component nombre --standalone=false --module=app
npx ng generate service nombre
```

El proyecto deja `standalone: false` en los schematics de `angular.json`, para que los componentes, directivas y pipes nuevos sigan declarándose en un módulo.
