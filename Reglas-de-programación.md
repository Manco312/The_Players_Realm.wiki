Este documento define las reglas esenciales de programación que deben
cumplirse en el desarrollo del proyecto frontend en Vue.

Si alguien realiza un *push* que no siga estas reglas (o la guía de
estilo con Prettier), deberá ser remitido inmediatamente a esta
documentación.

El objetivo es mantener consistencia, tipado fuerte, arquitectura clara
y código profesional.

------------------------------------------------------------------------

# 📌 Estructura Oficial del Proyecto

Toda nueva funcionalidad debe respetar la siguiente estructura:

```
src/
├── assets/        # iconos, estilos
├── components/    # componentes reutilizables
├── constants/     # constantes globales (ej: COUNTRY_CODE_MAP)
├── dtos/          # Data Transfer Objects
├── interfaces/    # definiciones de tipos
├── router/        # configuración de rutas
├── seeders/       # datos de prueba
├── services/      # lógica de negocio
├── stores/        # estado global (Pinia)
├── types/         # tipos personalizados
├── utils/         # funciones auxiliares
└── views/         # páginas principales
```

⚠️ Cada entidad (ej: Review, etc.) debe tener obligatoriamente:

-   Interface
-   DTO (si aplica)
-   Service
-   Store
-   Seeder

------------------------------------------------------------------------

# 📌 Reglas Generales

-   Todo el proyecto debe usar TypeScript.
-   Todas las funciones deben definir tipo de parámetros y tipo de
    retorno.
-   Las funciones deben declararse con `function`.
-   Toda variable de entorno debe estar en `.env`.
-   No hardcodear URLs ni configuraciones.
-   Usar imports con alias `@/`.
-   El código debe pasar Prettier y ESLint antes de hacer commit.
-   Todo push debe hacerse mediante Pull Request.
-   Nombres en inglés (clases, funciones, variables, archivos).
-   Importaciones en orden alfabético.
-   En la capa ViewModel, seccionar las importaciones, variables, etc (External Imports, Internal Imports, Variables, Reactive Variables, Selectors).
-   Los objetos definirlos con const.

------------------------------------------------------------------------

# 📌 Reglas para Rutas

-   Toda ruta debe estar asociada a una vista.
-   No definir lógica dentro del router.
-   Cada ruta debe tener `name`.
-   Usar `meta.title` en todas las rutas.
-   Usar `createWebHistory`.

------------------------------------------------------------------------

# 📌 Reglas para Vistas

-   Todas las vistas deben ser Single File Components (SFC).
-   Toda función debe estar tipada.
-   No incluir lógica pesada (llevarla a services o stores).
-   Las vistas deben usar Tailwind.

------------------------------------------------------------------------

# 📌 Reglas para Componentes

-   Usar PascalCase en nombres (ej: `BookCard.vue`).
-   Props deben estar tipadas.
-   Emit debe tiparse.
-   No incluir lógica de negocio compleja.

------------------------------------------------------------------------

# 📌 Reglas para Interfaces

-   Cada entidad debe tener su propia interface.
-   Todas las propiedades deben estar tipadas.
-   No incluir lógica dentro de interfaces.
-   Respetar el diagrama de clases previamente realizado.

------------------------------------------------------------------------

# 📌 Reglas para DTOs

-   Definir estructura para creación (para update se puede usar Partial de la interface).
-   Deben ser estrictamente tipados.

------------------------------------------------------------------------

# 📌 Reglas para Services

-   Métodos siempre tipados.
-   No manipular el DOM.
-   Retornos explícitos.
-   Tener relación con el nombre del Service (UserService.ts debe encargarse de funciones referentes a User).
-   Deben tener formato de Clase.

------------------------------------------------------------------------

# 📌 Reglas para Stores

-   Cada entidad debe tener su Store.
-   El store maneja estado global (usando Pinia).
-   Debe consumir el service.
-   Estado tipado.

------------------------------------------------------------------------

# 📌 Reglas para Seeders

-   Cada entidad debe tener un seeder.
-   Datos correctamente tipados.
-   No mezclar datos del seeder dentro del service.

------------------------------------------------------------------------

# 📌 Manejo de Estado

El estado global de la aplicación se maneja usando Pinia.

------------------------------------------------------------------------

# 📝 Estándares de Nombramiento

| Elemento     | Convención                    | Ejemplo Correcto     |
|--------------|--------------------------------|----------------------|
| Clases       | PascalCase                    | `BookService`        |
| Interfaces   | PascalCase + Interface        | `BookInterface`      |
| DTOs         | PascalCase + DTO              | `CreateBookDTO`      |
| Variables    | camelCase                     | `selectedCategory`   |
| Funciones    | camelCase                     | `getBooks`           |
| Componentes  | PascalCase                    | `BookCard.vue`       |
| Carpetas     | lowercase                     | `services`           |
| Stores       | camelCase + store             | `bookstore.ts`       |
| Services     | PascalCase + Service          | `VideogameService.ts` |
| Views        | PascalCase + View             | `StudiosMapView.vue`  |
| Seeders      | camelCase + seeder           | `videogameseeder.ts`  |
| Types        | PascalCase                   | `ChartData`           |
| Constants    | UPPER_SNAKE_CASE             | `COUNTRY_CODE_MAP`    |
| Stores (use) | camelCase + Store            | `useVideogameStore`   |