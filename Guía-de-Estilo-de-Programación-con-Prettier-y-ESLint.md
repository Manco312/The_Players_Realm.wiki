**Prettier** y **ESLint** son herramientas clave para mantener un estilo consistente y una buena calidad de código en **The Players Realm** (Frontend con Vue).

* **Prettier** se encarga del **formateo automático** del código.
* **ESLint** analiza el código para detectar **errores, malas prácticas y problemas de estilo**.

Con ambas herramientas aseguramos que todo el equipo trabaje bajo las mismas reglas, mejorando la legibilidad, mantenibilidad y calidad del proyecto. ANTES DE CADA COMMIT, SE DEBE CORRER PRETTIER Y ESLINT.

---

## Instalación

Dentro del proyecto Vue, ejecutar:

```bash
npm install --save-dev prettier eslint eslint-plugin-vue @vue/eslint-config-typescript eslint-config-prettier eslint-plugin-prettier
```

---

## Configuración de Prettier

Crear un archivo `.prettierrc` en la raíz del proyecto:

```json
{
  "$schema": "https://json.schemastore.org/prettierrc",
  "semi": true,
  "singleQuote": true,
  "printWidth": 100
}
```

### Reglas clave de Prettier

* `"semi": true` → Usa punto y coma al final de las líneas.
* `"singleQuote": true` → Usa comillas simples.
* `"printWidth": 100` → Máximo 100 caracteres por línea.

---

## Configuración de ESLint

En `eslint.config.ts` o configuración equivalente, puedes usar una base como esta:

```ts
import { globalIgnores } from 'eslint/config'
import { defineConfigWithVueTs, vueTsConfigs } from '@vue/eslint-config-typescript'
import pluginVue from 'eslint-plugin-vue'
import pluginOxlint from 'eslint-plugin-oxlint'
import skipFormatting from 'eslint-config-prettier/flat'

// To allow more languages other than `ts` in `.vue` files, uncomment the following lines:
// import { configureVueProject } from '@vue/eslint-config-typescript'
// configureVueProject({ scriptLangs: ['ts', 'tsx'] })
// More info at https://github.com/vuejs/eslint-config-typescript/#advanced-setup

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

## Uso básico

### Formatear todo el proyecto con Prettier

```bash
npm run format
```

### Verificar formato con Prettier

```bash
npm run format --check
```

### Ejecutar ESLint

```bash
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