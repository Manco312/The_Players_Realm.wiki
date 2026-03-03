# Reglas de Programación -- The Players Realm (Vue + TypeScript)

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

    src/
    ├── assets/
    ├── components/
    ├── dtos/
    ├── interfaces/
    ├── router/
    ├── services/
    ├── stores/
    └── views/

⚠️ Cada entidad (ej: Book, Review, etc.) debe tener obligatoriamente:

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
-   Las funciones deben declararse con `function`, no usar `public`,
    `private`, etc.
-   No usar `any` salvo justificación técnica documentada.
-   Toda variable de entorno debe estar en `.env`.
-   No hardcodear URLs ni configuraciones.
-   Usar imports con alias `@/`.
-   El código debe pasar Prettier antes de hacer commit.
-   Todo push debe hacerse mediante Pull Request.
-   Nombres en inglés (clases, funciones, variables, archivos).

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
-   Usar `<script setup lang="ts">`.
-   No usar Options API.
-   Toda función debe estar tipada.
-   No incluir lógica pesada (llevarla a services o stores).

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

------------------------------------------------------------------------

# 📌 Reglas para DTOs

-   Definir estructura para creación o actualización.
-   Deben ser estrictamente tipados.

------------------------------------------------------------------------

# 📌 Reglas para Services

-   Cada entidad debe tener su Service.
-   Métodos siempre tipados.
-   No manipular el DOM.
-   Retornos explícitos.

------------------------------------------------------------------------

# 📌 Reglas para Stores

-   Cada entidad debe tener su Store.
-   El store maneja estado global.
-   Debe consumir el service.
-   Estado tipado.

------------------------------------------------------------------------

# 📌 Reglas para Seeders

-   Cada entidad debe tener un seeder.
-   Datos correctamente tipados.
-   No mezclar datos del seeder dentro del service.

------------------------------------------------------------------------

# 📝 Estándares de Nombramiento

  Elemento      Convención                  Ejemplo Correcto
  ------------- --------------------------- ------------------
  Clases        PascalCase                  BookService
  Interfaces    PascalCase + Interface      BookInterface
  DTOs          PascalCase + DTO            CreateBookDTO
  Variables     camelCase                   selectedCategory
  Funciones     camelCase                   getBooks
  Componentes   PascalCase                  BookCard.vue
  Rutas         snake_case o dot notation   books.create
  Carpetas      lowercase                   services
  Stores        camelCase + store           bookstore.ts

------------------------------------------------------------------------

# 🚨 Política de Cumplimiento

Si un compañero realiza un push que:

-   No tipa funciones
-   No respeta la estructura
-   No crea interface/store/seeder
-   No sigue la guía de Prettier
-   Rompe la arquitectura definida

Debe ser remitido inmediatamente a esta documentación.
# Reglas de Programación -- The Players Realm (Vue + TypeScript)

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

    src/
    ├── assets/
    ├── components/
    ├── dtos/
    ├── interfaces/
    ├── router/
    ├── services/
    ├── stores/
    └── views/

⚠️ Cada entidad (ej: Book, Review, etc.) debe tener obligatoriamente:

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
-   Las funciones deben declararse con `function`, no usar `public`,
    `private`, etc.
-   No usar `any` salvo justificación técnica documentada.
-   Toda variable de entorno debe estar en `.env`.
-   No hardcodear URLs ni configuraciones.
-   Usar imports con alias `@/`.
-   El código debe pasar Prettier antes de hacer commit.
-   Todo push debe hacerse mediante Pull Request.
-   Nombres en inglés (clases, funciones, variables, archivos).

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
-   Usar `<script setup lang="ts">`.
-   No usar Options API.
-   Toda función debe estar tipada.
-   No incluir lógica pesada (llevarla a services o stores).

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

------------------------------------------------------------------------

# 📌 Reglas para DTOs

-   Definir estructura para creación o actualización.
-   Deben ser estrictamente tipados.

------------------------------------------------------------------------

# 📌 Reglas para Services

-   Cada entidad debe tener su Service.
-   Métodos siempre tipados.
-   No manipular el DOM.
-   Retornos explícitos.

------------------------------------------------------------------------

# 📌 Reglas para Stores

-   Cada entidad debe tener su Store.
-   El store maneja estado global.
-   Debe consumir el service.
-   Estado tipado.

------------------------------------------------------------------------

# 📌 Reglas para Seeders

-   Cada entidad debe tener un seeder.
-   Datos correctamente tipados.
-   No mezclar datos del seeder dentro del service.

------------------------------------------------------------------------

# 📝 Estándares de Nombramiento

  Elemento      Convención                  Ejemplo Correcto
  ------------- --------------------------- ------------------
  Clases        PascalCase                  BookService
  Interfaces    PascalCase + Interface      BookInterface
  DTOs          PascalCase + DTO            CreateBookDTO
  Variables     camelCase                   selectedCategory
  Funciones     camelCase                   getBooks
  Componentes   PascalCase                  BookCard.vue
  Rutas         snake_case o dot notation   books.create
  Carpetas      lowercase                   services
  Stores        camelCase + store           bookstore.ts
