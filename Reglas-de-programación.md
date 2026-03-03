<html>
<body>
<!--StartFragment--><html><head></head><body><p>Claro bro 😎🔥 aquí te la dejo <strong>100% en Markdown puro</strong>, lista para copiar y pegar en tu wiki.</p><hr><pre><code class="language-markdown"># Reglas de Programación – The Players Realm (Vue + TypeScript)

Este documento define las reglas esenciales de programación que deben cumplirse en el desarrollo del proyecto frontend en Vue.

Si alguien realiza un *push* que no siga estas reglas (o la guía de estilo con Prettier), deberá ser remitido inmediatamente a esta documentación.

El objetivo es mantener consistencia, tipado fuerte, arquitectura clara y código profesional.

---

# 📌 Estructura Oficial del Proyecto

Toda nueva funcionalidad debe respetar la siguiente estructura:

</code></pre><p>src/<br>├── assets/<br>├── components/<br>├── dtos/<br>├── interfaces/<br>├── router/<br>├── services/<br>├── stores/<br>└── views/</p><pre><code>
⚠️ Cada entidad (ej: Book, Review, etc.) debe tener obligatoriamente:

- Interface
- DTO (si aplica)
- Service
- Store
- Seeder

---

# 📌 Reglas Generales

- ✅ Todo el proyecto debe usar **TypeScript**.
- ✅ Todas las funciones deben definir tipo de parámetros y tipo de retorno.
- ✅ Las funciones deben declararse con `function`, no usar `public`, `private`, etc.
- ✅ No usar `any` salvo justificación técnica documentada.
- ✅ Toda variable de entorno debe estar en `.env`.
- ✅ No hardcodear URLs ni configuraciones.
- ✅ Usar imports con alias `@/`.
- ✅ El código debe pasar Prettier antes de hacer commit.
- ✅ Todo push debe hacerse mediante Pull Request.
- ✅ Nombres en inglés (clases, funciones, variables, archivos).

---

# 📌 Reglas para Rutas (`router/index.ts`)

- ✅ Toda ruta debe estar asociada a una vista.
- ✅ No definir lógica dentro del router.
- ✅ Cada ruta debe tener `name`.
- ✅ Usar `meta.title` en todas las rutas.
- ✅ Las rutas deben seguir convención REST cuando aplique.
- ✅ Usar `createWebHistory`.

Ejemplo correcto:

```ts
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '@/views/HomeView.vue'
import BooksIndexView from '@/views/BooksIndexView.vue'
import BooksShowView from '@/views/BooksShowView.vue'
import BooksCreateView from '@/views/BooksCreateView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    { path: '/', name: 'home', component: HomeView, meta: { title: 'Home' } },
    { path: '/books', name: 'books', component: BooksIndexView, meta: { title: 'Books' } },
    { path: '/books/create', name: 'books.create', component: BooksCreateView, meta: { title: 'Create Book' } },
    { path: '/books/:id', name: 'book', component: BooksShowView, meta: { title: 'Book' } },
  ],
})

export default router
</code></pre><hr><h1>📌 Reglas para Vistas (<code inline="">views/</code>)</h1><ul><li><p>✅ Todas las vistas deben ser <strong>Single File Components (SFC)</strong>.</p></li><li><p>✅ Usar <code inline="">&lt;script setup lang="ts"&gt;</code>.</p></li><li><p>✅ No usar Options API.</p></li><li><p>✅ Separar el script por secciones:</p><ul><li><p>imports</p></li><li><p>variables</p></li><li><p>selectors</p></li><li><p>functions</p></li><li><p>watchers</p></li></ul></li><li><p>✅ Toda función debe estar tipada.</p></li><li><p>✅ No incluir lógica pesada (llevarla a services o stores).</p></li><li><p>✅ Usar <code inline="">ref()</code> correctamente tipado cuando sea necesario.</p></li><li><p>✅ No consumir datos directamente desde interfaces (usar services).</p></li></ul><p>Ejemplo correcto:</p><pre><code class="language-ts">&lt;script setup lang="ts"&gt;
import { BookService } from '@/services/BookService'
import { ref, watch } from 'vue'

const books = BookService.getBooks()
const filteredBooks = ref(books)

function formatToCOP(price: number): string {
  const formatter = new Intl.NumberFormat('es-CO', {
    style: 'currency',
    currency: 'COP',
    minimumFractionDigits: 0,
    maximumFractionDigits: 0,
  })

  return formatter.format(price)
}

watch(filteredBooks, (newValue) =&gt; {
  console.log(newValue)
})
&lt;/script&gt;
</code></pre><hr><h1>📌 Reglas para Componentes (<code inline="">components/</code>)</h1><ul><li><p>✅ Usar PascalCase en nombres (<code inline="">BookCard.vue</code>).</p></li><li><p>✅ Usar <code inline="">&lt;script setup lang="ts"&gt;</code>.</p></li><li><p>✅ Props deben estar tipadas con <code inline="">defineProps&lt;Type&gt;()</code>.</p></li><li><p>✅ Emit debe tiparse con <code inline="">defineEmits</code>.</p></li><li><p>✅ No incluir llamadas directas a services.</p></li><li><p>✅ Componentes deben ser reutilizables y lo más puros posible.</p></li><li><p>❌ No incluir lógica de negocio compleja.</p></li></ul><hr><h1>📌 Reglas para Interfaces (<code inline="">interfaces/</code>)</h1><ul><li><p>✅ Cada entidad debe tener su propia interface.</p></li><li><p>✅ Las interfaces deben usar PascalCase + <code inline="">Interface</code>.</p></li><li><p>✅ Todas las propiedades deben estar tipadas.</p></li><li><p>✅ No incluir lógica dentro de interfaces.</p></li></ul><p>Ejemplo correcto:</p><pre><code class="language-ts">export interface BookInterface {
  id: number
  title: string
  category: string
  price: number
  stock: number
}
</code></pre><hr><h1>📌 Reglas para DTOs (<code inline="">dtos/</code>)</h1><ul><li><p>✅ Los DTO deben definir la estructura para creación o actualización.</p></li><li><p>✅ Deben ser estrictamente tipados.</p></li><li><p>✅ No deben incluir campos que no se envían al crear.</p></li></ul><p>Ejemplo:</p><pre><code class="language-ts">export interface CreateBookDTO {
  title: string
  category: string
  price: number
  stock: number
}
</code></pre><hr><h1>📌 Reglas para Services (<code inline="">services/</code>)</h1><ul><li><p>✅ Cada entidad debe tener su Service.</p></li><li><p>✅ Los services deben exportar métodos tipados.</p></li><li><p>✅ No usar estado global dentro del service.</p></li><li><p>✅ Los services no deben manipular el DOM.</p></li><li><p>✅ Deben retornar tipos explícitos.</p></li></ul><p>Ejemplo:</p><pre><code class="language-ts">import type { BookInterface } from '@/interfaces/BookInterface'

function getBooks(): BookInterface[] {
  return []
}

export const BookService = {
  getBooks,
}
</code></pre><hr><h1>📌 Reglas para Stores (<code inline="">stores/</code>)</h1><ul><li><p>✅ Cada entidad debe tener su Store.</p></li><li><p>✅ El store maneja estado global, no el service.</p></li><li><p>✅ El store debe consumir el service.</p></li><li><p>✅ El estado debe estar tipado.</p></li><li><p>✅ No incluir lógica de presentación.</p></li></ul><hr><h1>📌 Reglas para Seeders (<code inline="">stores/*seeder.ts</code>)</h1><ul><li><p>✅ Cada entidad debe tener un seeder.</p></li><li><p>✅ Debe generar datos tipados correctamente.</p></li><li><p>✅ No mezclar datos del seeder dentro del service.</p></li><li><p>✅ Usar datos realistas.</p></li></ul><hr><h1>📌 Reglas de Importaciones</h1><ul><li><p>✅ Usar alias <code inline="">@/</code>.</p></li><li><p>✅ Orden:</p><ol><li><p>Librerías externas</p></li><li><p>Interfaces / Types</p></li><li><p>Services</p></li><li><p>Stores</p></li><li><p>Componentes</p></li></ol></li><li><p>❌ No usar rutas relativas largas como <code inline="">../../../</code>.</p></li></ul><hr><h1>📌 Reglas de Tipado</h1><ul><li><p>✅ Tipar parámetros.</p></li><li><p>✅ Tipar retornos.</p></li><li><p>✅ Tipar refs cuando sea necesario.</p></li><li><p>❌ No usar <code inline="">any</code>.</p></li><li><p>❌ No omitir tipos en funciones.</p></li></ul><p>Ejemplo correcto:</p><pre><code class="language-ts">function calculateTotal(price: number, quantity: number): number {
  return price * quantity
}
</code></pre><hr><h1>📝 Estándares de Nombramiento</h1>
Elemento | Convención | Ejemplo Correcto | Incorrecto
-- | -- | -- | --
Clases | PascalCase | BookService | bookservice
Interfaces | PascalCase + Interface | BookInterface | bookInterface
DTOs | PascalCase + DTO | CreateBookDTO | createbookdto
Variables | camelCase | selectedCategory | Selected_category
Funciones | camelCase | getBooks() | Get_books()
Componentes | PascalCase | BookCard.vue | bookcard.vue
Rutas (name) | snake_case o dot notation | books.create | BooksCreate
Carpetas | lowercase | services | Services
Stores | camelCase + store | bookstore.ts | BookStore.ts

<hr><h1>🚨 Política de Cumplimiento</h1><p>Si un compañero realiza un <em>push</em> que:</p><ul><li><p>No tipa funciones</p></li><li><p>No respeta la estructura</p></li><li><p>No crea interface/store/seeder</p></li><li><p>No sigue la guía de Prettier</p></li><li><p>Rompe la arquitectura definida</p></li></ul><p>Debe ser remitido inmediatamente a:</p><ul><li><p>📄 Guía de Estilo con Prettier</p></li><li><p>📄 Documento de Reglas de Programación</p></li></ul><p>Sin excepciones.</p><pre><code>
---

Si quieres, te hago también una versión más estricta tipo “arquitectura enterprise” para que el profe quede traumado del nivel 🔥
</code></pre></body></html><!--EndFragment-->
</body>
</html>