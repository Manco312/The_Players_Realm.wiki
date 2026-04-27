**Prettier** y **ESLint** son herramientas clave para mantener un estilo consistente y una buena calidad de código en **The Players Realm**.

* **Prettier** se encarga del **formateo automático** del código.
* **ESLint** analiza el código para detectar **errores, malas prácticas y problemas de estilo**.

Con ambas herramientas aseguramos que todo el equipo trabaje bajo las mismas reglas, mejorando la legibilidad, mantenibilidad y calidad del proyecto. **ANTES DE CADA COMMIT, SE DEBE CORRER PRETTIER Y ESLINT.**

---

# 🖥️ ¿Dónde ejecuto los comandos?

Abrir una terminal integrada en el IDE (VSCode: `` Ctrl+` ``) o cualquier terminal del sistema.

Cada proyecto tiene su propia carpeta y sus propios scripts, por lo que **siempre debes ubicarte primero en la carpeta correcta**:

```bash
# Para el frontend
cd theplayersrealm/frontend

# Para el backend
cd theplayersrealm/backend
```

Una vez dentro de la carpeta del proyecto, ejecutar los comandos correspondientes.

---

# 🎨 Frontend — Vue + TypeScript

## Instalación

Dentro de la carpeta `frontend/`, ejecutar:

```bash
npm install --save-dev prettier eslint eslint-plugin-vue @vue/eslint-config-typescript eslint-config-prettier eslint-plugin-prettier
```

---

## Configuración de Prettier

Archivo `.prettierrc` en la raíz del frontend:

```json
{
  "$schema": "https://json.schemastore.org/prettierrc",
  "semi": true,
  "singleQuote": true,
  "printWidth": 100
}
```

### Reglas clave

* `"semi": true` → Usa punto y coma al final de las líneas.
* `"singleQuote": true` → Usa comillas simples.
* `"printWidth": 100` → Máximo 100 caracteres por línea.

---

## Configuración de ESLint

Archivo `eslint.config.ts`:

```ts
import { globalIgnores } from 'eslint/config'
import { defineConfigWithVueTs, vueTsConfigs } from '@vue/eslint-config-typescript'
import pluginVue from 'eslint-plugin-vue'
import pluginOxlint from 'eslint-plugin-oxlint'
import skipFormatting from 'eslint-config-prettier/flat'

export default defineConfigWithVueTs(
  {
    name: 'app/files-to-lint',
    files: ['**/*.{vue,ts,mts,tsx}'],
  },

  globalIgnores(['**/dist/**', '**/dist-ssr/**', '**/coverage/**']),

  ...pluginVue.configs['flat/essential'],
  vueTsConfigs.recommended,

  ...pluginOxlint.buildFromOxlintConfigFile('.oxlintrc.json'),

  skipFormatting,
)
```

---

## Comandos (ejecutar desde `frontend/`)

```bash
# Formatear todo el proyecto con Prettier
npm run format

# Verificar formato sin modificar archivos
npm run format --check

# Ejecutar ESLint
npm run lint:eslint
```

---

## Ejemplo de correcciones automáticas

### Antes

```vue
<script>
export default{
name:"PlayerCard",
props:{
player:String
},
methods:{
getName(){
return this.player.toUpperCase();
}
}
}
</script>
```

### Después con Prettier y ESLint

```vue
<script>
export default {
  name: 'PlayerCard',
  props: {
    player: String,
  },
  methods: {
    getName() {
      return this.player.toUpperCase();
    },
  },
};
</script>
```

---

# ⚙️ Backend — NestJS + TypeScript

## Instalación

Las herramientas ya vienen incluidas al crear un proyecto con NestJS CLI. Si es necesario instalarlas manualmente, ejecutar desde `backend/`:

```bash
npm install --save-dev prettier eslint eslint-config-prettier eslint-plugin-prettier typescript-eslint
```

---

## Configuración de Prettier

Archivo `.prettierrc` en la raíz del backend:

```json
{
  "singleQuote": true,
  "trailingComma": "all"
}
```

### Reglas clave

* `"singleQuote": true` → Usa comillas simples.
* `"trailingComma": "all"` → Coma al final en objetos, arrays y parámetros multilínea.

---

## Configuración de ESLint

Archivo `eslint.config.mjs`:

```js
// @ts-check
import eslint from '@eslint/js';
import eslintPluginPrettierRecommended from 'eslint-plugin-prettier/recommended';
import globals from 'globals';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  {
    ignores: ['eslint.config.mjs'],
  },
  eslint.configs.recommended,
  ...tseslint.configs.recommendedTypeChecked,
  eslintPluginPrettierRecommended,
  {
    languageOptions: {
      globals: {
        ...globals.node,
        ...globals.jest,
      },
      sourceType: 'commonjs',
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
  },
  {
    rules: {
      '@typescript-eslint/no-explicit-any': 'off',
      '@typescript-eslint/no-floating-promises': 'warn',
      '@typescript-eslint/no-unsafe-argument': 'warn',
      'prettier/prettier': ['error', { endOfLine: 'auto' }],
    },
  },
);
```

### Reglas personalizadas activas

* `no-explicit-any: off` → Se permite `any` pero se desaconseja su uso.
* `no-floating-promises: warn` → Advierte cuando una promesa no es esperada con `await`.
* `no-unsafe-argument: warn` → Advierte al pasar argumentos de tipo `any` a funciones tipadas.
* `endOfLine: auto` → Evita conflictos de salto de línea entre Windows y Unix.

---

## Comandos (ejecutar desde `backend/`)

```bash
# Formatear todos los archivos TypeScript del src/ con Prettier
npm run format

# Ejecutar ESLint con corrección automática
npm run lint
```

> `npm run lint` en el backend ya incluye `--fix`, por lo que corrige automáticamente los problemas que puede resolver solo.

---

## Ejemplo de correcciones automáticas

### Antes

```typescript
@Injectable()
export class UsersService {
  constructor(@InjectRepository(User) private readonly repo:Repository<User>){}

  async findAll():Promise<User[]>{
    return this.repo.find()
  }
}
```

### Después con Prettier y ESLint

```typescript
@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User) private readonly repo: Repository<User>,
  ) {}

  async findAll(): Promise<User[]> {
    return this.repo.find();
  }
}
```

---

# 📋 Resumen de comandos

| Acción                        | Frontend (`cd frontend`)    | Backend (`cd backend`) |
|-------------------------------|-----------------------------|------------------------|
| Formatear con Prettier        | `npm run format`            | `npm run format`       |
| Verificar formato             | `npm run format --check`    | —                      |
| Ejecutar ESLint               | `npm run lint:eslint`       | `npm run lint`         |
| ESLint con autocorrección     | —                           | `npm run lint` (incluido) |

---

# ⚠️ Antes de cada commit

1. Ubicarse en la carpeta del proyecto modificado (`frontend/` o `backend/`).
2. Ejecutar Prettier: `npm run format`
3. Ejecutar ESLint: `npm run lint` (backend) o `npm run lint:eslint` (frontend)
4. Corregir cualquier error reportado.
5. Solo entonces hacer el commit y abrir el Pull Request.
