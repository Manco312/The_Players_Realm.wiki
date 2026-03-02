# Guía de Estilo de Programación con Prettier

**Prettier** es una herramienta de formateo automático de código que nos permite mantener un estilo consistente en todo el proyecto **The Players Realm** (Frontend con Vue).

Con Prettier aseguramos que todo el equipo escriba código con el mismo formato, evitando discusiones innecesarias sobre estilo y mejorando la legibilidad y mantenibilidad del proyecto.

---

## Instalación (en caso de ser necesaria)

Dentro del proyecto Vue, ejecutar:

```bash
npm install --save-dev prettier
```

Si usamos ESLint (recomendado):

```bash
npm install --save-dev eslint-config-prettier eslint-plugin-prettier
```

---

## Configuración

Crear un archivo `.prettierrc` en la raíz del proyecto:

```json
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "avoid",
  "vueIndentScriptAndStyle": true
}
```

### Explicación de reglas clave

* `"semi": false` → No usamos punto y coma al final de las líneas.
* `"singleQuote": true` → Usamos comillas simples.
* `"tabWidth": 2` → Indentación de 2 espacios.
* `"trailingComma": "es5"` → Coma final en objetos y arrays multilínea.
* `"printWidth": 100` → Máximo 100 caracteres por línea.
* `"vueIndentScriptAndStyle": true` → Indentación correcta en `<script>` y `<style>` dentro de `.vue`.

---

## Uso Básico

Para formatear todo el proyecto:

```bash
npx prettier --write .
```

Para verificar qué archivos no cumplen con el formato:

```bash
npx prettier --check .
```

---

## Integración recomendada

### 1️⃣ Script en `package.json`

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

Uso:

```bash
npm run format
npm run format:check
```

---

### 2️⃣ Configuración en VS Code (recomendado)

Instalar la extensión **Prettier - Code formatter** y activar:

* `Format On Save`
* `Default Formatter: Prettier`

Esto permitirá que el código se formatee automáticamente al guardar.

---

## Buenas Prácticas que usaremos

1. Ejecutar `npm run format` antes de cada commit.
2. No modificar el estilo manualmente si contradice Prettier.
3. Mantener el archivo `.prettierrc` versionado en el repositorio.
4. Usar Prettier junto con ESLint para asegurar tanto estilo como calidad de código.
5. No subir código que falle en `format:check`.

---

## Ejemplo de correcciones automáticas

### Antes:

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

### Después:

```vue
<script>
export default {
  name: 'PlayerCard',
  props: {
    player: String
  },
  methods: {
    getName() {
      return this.player.toUpperCase()
    }
  }
}
</script>
```