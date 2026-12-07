# MiSalud — convenciones del proyecto

Historia clínica personal y familiar: médicos, centros, cobertura médica, enfermedades,
tratamientos, estudios con valores graficables, órdenes de estudio, salud ocular, vacunas,
alergias, turnos y seguimiento de variables (peso, presión, altura). Más dos módulos propios:
importar las recetas que llegan por mail e reenviar documentación a una farmacia u obra social.

**La usan personas mayores.** No es un detalle de estilo: manda sobre el tamaño de letra por
defecto, sobre poder rotar el celular y sobre el menú hamburguesa en vez de una barra de
íconos chicos.

El plan de trabajo por etapas vive fuera del repo. Ante una discrepancia entre ese plan y
este archivo, **manda este archivo**: recoge lo que efectivamente se decidió al implementar.

> **El repo es público.** Acá no van host, usuario ni puerto de SSH, ni credenciales, ni
> ejemplos con datos reales de nadie. Los datos de conexión al hosting viven en la skill
> `deploy-hostinger`, a nivel usuario.

## Stack

Laravel 13 · PHP 8.4 · MySQL 8 · Inertia 3 · Vue 3 + TypeScript · Tailwind 4 · Vite
Auth por **Fortify** (2FA y passkeys ya cableados por el starter kit).
Rutas tipadas con **Wayfinder**, no con Ziggy.
Tests con **Pest 4** (PHPUnit 12 — no subir a Pest 5, que exige PHPUnit 13 y rompe el kit).
PHPStan nivel 7 con Larastan.
IMAP con **`webklex/laravel-imap`**, con su `config/imap.php` **sin publicar** a propósito
(ver "Buzón de documentos"). No hace falta `ext-imap`: el paquete habla el protocolo por sockets.

Sin Pinia ni Vue Router: el estado viaja en props de Inertia y las rutas las define Laravel.

> El `laravel/vue-starter-kit` de Packagist está **desactualizado** (Laravel 12, Inertia 2,
> Ziggy, sin Fortify). Este proyecto se armó clonando la rama principal del repo de GitHub.
> Si hay que rearmar el andamiaje, no uses `composer create-project`.

## Idioma

- Todo el texto visible va en **español rioplatense, con voseo**. Nada de "usted".
- Tablas, columnas, modelos, rutas y servicios **en español**.
- **Excepción:** `users` y sus columnas base (`name`, `email`, `password`) quedan como las
  genera el starter kit. Las tablas de dominio usan `usuario_id` apuntando a `users.id`.
- No hay capa de i18n en el frontend y no conviene agregarla: con un solo idioma, hardcodear
  español es consistente con el resto del código de dominio.
- `laravel-lang` traduce en "usted". Si se regeneran los `lang/es`, hay que volver a pasar
  `auth.php`, `passwords.php` y los strings de `es.json` a voseo.

## Fechas y zona horaria

- Se persiste **siempre en UTC**. `config/app.php` tiene `timezone` fijo en `'UTC'`.
- Cada usuario tiene su `users.zona_horaria`; la conversión ocurre al mostrar y al evaluar
  recordatorios. **No cambiar el timezone global**: rompe ese diseño.
- La conversión vive en `User` (`zona()`, `aUtc()`, `enSuZona()`, `ahora()`, `hoy()`,
  `hoyCalendario()`), no desperdigada por controladores. Un `datetime-local` del navegador
  llega sin zona: es la del usuario, y `aUtc()` es lo que la aplica.
- **`hoy()` es para comparar contra `datetime`; `hoyCalendario()` contra `date`.** Un instante
  con zona contra una columna `date` (que Carbon lee a medianoche UTC) se corre tres horas, y
  "mañana" se lee como "hoy". Es el error más fácil de cometer y no da ningún síntoma hasta
  que alguien mira la fecha.
- `dayjs` en el front, Carbon en el back. Carbon sigue solo a `app()->getLocale()`: no hace
  falta `Carbon::setLocale()`.

> **Esta sección describió durante cinco etapas algo que no existía.** La columna y los seis
> métodos se escribieron recién en el paso 6.1, porque `mediciones.fecha` es el **primer
> `datetime` que carga una persona**: hasta ahí, todo lo que tenía fecha era una columna
> `date` (nacimiento, vigencia de una cobertura) o un `timestamp` del servidor, y ninguna de
> las dos tiene hora local que corregir. Vale como recordatorio de que lo escrito acá dice lo
> que se decidió, no siempre lo que ya está hecho: cuando una sección describa una pieza,
> conviene abrirla antes de apoyarse en ella.

- **`aUtc()` al guardar, `enSuZona()` al mostrar**, y las dos mitades en el mismo viaje. Lo
  que manda un `datetime-local` no trae zona: guardarlo tal cual corre el registro tantas
  horas como diga el huso, sin ningún síntoma hasta que alguien mira la hora.
- La conversión de una medición vive en `MedicionGuardarRequest::fechaEnUtc()` y no en el
  controlador: así es imposible olvidarla en una acción nueva.
- **Lo que precarga el formulario también sale del servidor** (`ahoraLocal`), no de
  `new Date()`. Si el celular está en otra zona que la cuenta, precargar con el reloj del
  navegador escribe una hora que el servidor después reinterpreta en la zona de la cuenta:
  la medición queda corrida y nada lo avisa.
- Una zona inválida cae al default en vez de tirar un 500: una columna editada a mano no
  puede dejar a alguien afuera de toda pantalla con fechas.
- **No hay pantalla para cambiar la zona horaria todavía.** La columna tiene default
  (`America/Argentina/Buenos_Aires`) y se respeta en todo el código; elegirla queda para
  cuando haga falta de verdad.

## Cifrado — la restricción que manda sobre el esquema

Se cifra **todo el contenido clínico** con el cast `encrypted` de Laravel. Eso trae una
consecuencia que define el esquema entero:

> **El encrypter usa un IV aleatorio: el mismo texto produce un ciphertext distinto cada
> vez.** No es que buscar sea lento — `WHERE`, `UNIQUE`, `ORDER BY`, `LIKE` e índices **no
> pueden existir** sobre esas columnas.

### Qué se cifra y qué no

| Se cifra (cast `encrypted`)                    | Queda en claro                                   |
| ---------------------------------------------- | ------------------------------------------------ |
| Nombres, notas, descripciones, diagnósticos    | FKs (`paciente_id`, `medico_id`, …)              |
| Valores de mediciones, estudios y graduaciones | Fechas y `timestamps`                            |
| Dosis, frecuencia, indicaciones                | Enums y estados (`activa`, `usada`, `pendiente`) |
| Remitente y asunto de las recetas              | Columnas `*_hash`                                |
| Credenciales de la casilla IMAP                | `deleted_at`, contadores                         |

Las fechas quedan en claro **a propósito**: son la columna por la que ordenan la línea de
tiempo, los gráficos de evolución y el paginado. Cifrarlas convertiría cada listado en "traer
todo a memoria y ordenar en PHP".

### Columnas de hash (índice ciego)

Donde hace falta unicidad o búsqueda exacta va una columna paralela determinística:

```php
hash_hmac('sha256', mb_strtolower(trim($valor)), config('app.key'))   // char(64), indexada
```

El trait `CifraCampos` los declara y los llena en el evento `saving`. **Un solo lugar**: no
calcular hashes a mano en un controlador, o el índice se desincroniza del dato y el UNIQUE
deja de proteger.

La clave del HMAC **no es `APP_KEY` directo**: se deriva con HKDF y una etiqueta propia.
Cifrar e indexar son dos propósitos y no comparten clave.

### Cómo se arma un modelo que cifra

```php
class Medico extends Model implements CifraDatos
{
    use CifraCampos;

    // Obligatorio. No puede vivir en el trait: PHP no deja que un trait pise una
    // propiedad heredada con otro valor. Lo exige GuardiaDeCifradoTest.
    protected static string $builder = ConsultaVigilada::class;

    public function indicesCiegos(): array
    {
        return ['nombre' => 'nombre_hash'];
    }

    protected function casts(): array
    {
        return ['nombre' => 'encrypted'];
    }
}
```

Las tres piezas y para qué está cada una:

| Pieza                                    | Qué hace                                                       |
| ---------------------------------------- | -------------------------------------------------------------- |
| `App\Contracts\CifraDatos`               | El contrato. Lo consultan el comando de recifrado y la guardia |
| `App\Concerns\CifraCampos`               | Calcula los hashes en `saving` y aporta `dondeIndiceCiego()`   |
| `App\Database\Eloquent\ConsultaVigilada` | **Rechaza** un `where` o un `orderBy` sobre columna cifrada    |

`ConsultaVigilada` es la pieza que más vale. Sin ella, `Medico::where('nombre', 'Pérez')`
compila, corre y devuelve **cero filas, siempre**, sin ningún error: el ciphertext guardado
nunca es igual al texto buscado. El síntoma se lee como "no hay datos" y no como "esta
consulta es imposible". La salida válida es `dondeIndiceCiego('nombre', 'Pérez')`.

### Rotar la APP_KEY

```bash
# 1. copiar la APP_KEY actual a APP_PREVIOUS_KEYS en el .env
# 2.
php artisan key:generate
# 3.
php artisan misalud:recifrar        # --seco para ver qué haría
# 4. recién ahora, sacar la clave vieja de APP_PREVIOUS_KEYS
```

Entre 2 y 3 la app sigue funcionando —el encrypter prueba las claves previas al descifrar—
pero **los índices ciegos no**: se calculan con la clave nueva y ya no coinciden con los
guardados. Por eso el comando recalcula las dos cosas, y por eso conviene correrlo enseguida.

El comando escribe por el query builder y no con `save()`: un `save()` dispararía los
observers por un cambio que no es del dominio, y además el dirty-check de Eloquent compara
los valores **descifrados**, así que un texto que no cambió no se marcaría sucio y no se
reescribiría nunca.

Hacen falta en `recetas.message_id_hash` (unique — es lo único que evita reimportar el mismo
mail), en el `nombre_hash` de cada catálogo (unique por `usuario_id`) y en
`contactos.email_hash`.

### Reglas que se siguen de esto

- **Las columnas cifradas son `text`**, nunca `varchar`. Medido sobre este proyecto: el
  payload es JSON+base64 y cuesta **~190 bytes fijos más ~1.8× el original**. Un campo de
  10 caracteres ocupa 200 bytes; uno de 200 ocupa 544. Un `TEXT` (64 KB) aguanta unos
  **36 KB de texto en claro**, que es el techo real de una nota larga.
- **Buscar y ordenar se hace en PHP**, no en SQL. Los catálogos de una persona son decenas de
  filas: se traen todas las del usuario y se filtran en memoria. No hay búsqueda por texto
  dentro de las notas.
- **Los gráficos se arman en PHP.** `chart.js` recibe los puntos ya desencriptados como props;
  min, max y promedio se calculan en la colección, no con `AVG()`.
- **`APP_KEY` es la llave de todo.** Si se pierde, los datos no se recuperan — y además
  desencripta el `two_factor_secret` de Fortify. Va al backup, guardada aparte de la base, y
  el `.env` con permisos restringidos. `misalud:recifrar` es lo que permite rotarla.
- `GuardiaDeCifradoTest` revisa el esquema real de cada modelo que implementa `CifraDatos`:
  que no haya índices sobre columnas cifradas, que esas columnas sean `text`, que la columna
  de hash exista y esté indexada, y que el modelo declare `$builder`. Es exactamente el tipo
  de cosa que alguien "simplifica" en seis meses.
- **Los archivos también se cifran en disco** (`ArchivoService`). Se paga con la pérdida de
  _range requests_ y con desencriptar el archivo entero en memoria al servirlo: para PDFs y
  fotos de consultorio es irrelevante, pero fija un límite de subida razonable.
- **Una sola `APP_KEY`, no una clave por usuario.** Es lo que permite compartir una ficha sin
  repartir claves.

## Backend

- Un **FormRequest por acción de escritura**. Nada de validación en el controlador.
- **Policy en todo modelo del dominio**; `$this->authorize()` siempre.
- La autorización de un paciente pasa **por el pivote `paciente_usuario`**, nunca comparando
  `usuario_id` a mano. Es lo que permite compartir la ficha sin reescribir Policies.
- `paciente_id` **no es fillable** en ningún registro clínico: es la FK de la que depende toda
  la autorización. Se crea por la relación (`$paciente->estudios()->create(...)`).
- Los **servicios** contienen la lógica de negocio; los controladores solo orquestan.
- Los **recordatorios los generan observers**, nunca un controlador. Idempotentes por
  `origen_type` + `origen_id` + `tipo`.
- Enums de PHP para todos los ENUM del esquema. **Al sumar un caso hay que ensanchar también
  el ENUM de MySQL**: los casos de PHP solos pasan los tests (sqlite no valida ENUM) y
  revientan en producción con un 500 al primer guardado.
- Todo listado con **eager loading explícito**.
- Soft deletes en las entidades principales, y **la papelera se vacía a los 30 días**
  (`misalud:vaciar-papelera`). **Excepciones, cada una con su motivo:** la casilla
  (vive una contraseña), los contactos, los catálogos sin uso, y las coberturas y alergias (ver
  "Borrar borra" en Cobertura médica).
- Adjuntos en el disco **privado**, servidos por controlador tras verificar propiedad. Nunca
  por URL pública.
- **`Rule::unique` sobre una columna `date` no es portable.** MySQL trunca a la fecha, pero
  SQLite —el de los tests— guarda `00:00:00` y la comparación por igualdad nunca encuentra el
  duplicado: la validación pasa y lo corta la base con un 500. Para esos casos va una regla de
  cierre con `whereDate`.
- ⚠️ **Un checkbox tildado manda el string `"on"`, y la regla `boolean` lo rechaza.** Laravel
  solo acepta `true/false/1/0/"1"/"0"`; `"on"` —lo que manda de verdad un
  `<input type="checkbox">` nativo cuando está tildado— la hace fallar. Encontrado a mano en
  el navegador con la cobertura activa (Etapa 4): la creación volvía con un 302 y ninguna fila
  nueva, **sin ningún cartel**, porque el campo no tenía su `<InputError>` en pantalla. Ni un
  solo test lo agarró: los de Pest mandaban `true` (bool de PHP) o nada, nunca el string real.
  Se normaliza en `prepareForValidation()` del FormRequest, con `$this->boolean('activa')`
  **antes** de que la regla `boolean` lo vea —no en el controlador, que ya es tarde—. Y **todo
  campo booleano lleva su `<InputError>`**, así el día que falle por otra razón, se vea.
- **Unicidad sobre una columna cifrada: `App\Rules\IndiceCiegoUnico`.** `Rule::unique` no
  detecta nada sobre un campo `encrypted` —compara contra el ciphertext, que cambia en cada
  guardado—; sin esta regla, dos registros iguales pasan la validación y el UNIQUE de la base
  los frena con un 500 en vez de un error de campo. Toma el modelo, el campo, un **ámbito** en
  claro por el que además acotar (`['paciente_id' => ...]`: la unicidad casi siempre es "para
  esta persona", no global) y el id a ignorar al editar. Arma la comparación con
  `indicesCiegos()` y `hashCiego()` de la interfaz `CifraDatos` **a mano**, sin pasar por el
  scope `dondeIndiceCiego()`: con un `class-string<Model&CifraDatos>` genérico, PHPStan no
  logra resolver un scope definido en un trait.

## Ingreso con Google

Sin `GOOGLE_CLIENT_ID` y `GOOGLE_CLIENT_SECRET` en el `.env`, **la opción no
existe**: el botón no se dibuja y las dos rutas dan 404. Es lo que permite tener
el código desplegado antes de que existan las credenciales, y lo que hace que
los tests no dependan de Google. El chequeo está en un solo lugar,
`IngresoConGoogleService::configurado()`, y lo consultan la ruta y el prop
compartido `googleHabilitado`.

| Pieza                                         | Qué hace                                                                  |
| --------------------------------------------- | ------------------------------------------------------------------------- |
| `App\Support\CuentaDeGoogle`                  | Traduce lo que devuelve Socialite. Aísla la rareza del flag de verificado |
| `App\Services\IngresoConGoogleService`        | Crea o vincula la cuenta. Toda la decisión vive acá                       |
| `App\Http\Controllers\Auth\GoogleController`  | Las dos rutas. No decide nada                                             |
| `App\Http\Middleware\ConfirmarClaveSiLaTiene` | `RequirePassword`, salteado para quien no tiene contraseña                |

Las reglas, y por qué cada una:

- **Una cuenta por email.** Si Google devuelve un email que ya existe, se vincula
  el `google_id` en vez de crear otra cuenta. Dos cuentas con el mismo email
  dejarían a alguien con dos juegos de pacientes separados, cada uno invisible
  desde el otro y sin forma de juntarlos.
- **El email tiene que venir verificado por Google.** El flag viaja en el payload
  crudo (`verified_email` o `email_verified` según el endpoint), **no** en la
  interfaz de Socialite. Si no viene, se asume que **no** está verificado: con
  uno sin verificar, cualquiera podría reclamar la cuenta de otro declarando su
  dirección.
- **Se reconoce por el `sub`, no por el email.** El email de una cuenta de Google
  se puede cambiar; el identificador no.
- **`users.password` es nullable y las cuentas de Google quedan sin contraseña.**
  Una al azar las haría figurar como que pueden entrar con email y clave.
  `Hash::check` contra un hash vacío devuelve `false`, así que no se abre ninguna
  puerta — **lo cuida un test**, porque es el punto donde un error se paga caro.
- **Donde se pide la contraseña actual, se pide solo si existe**: la pantalla de
  seguridad (`ConfirmarClaveSiLaTiene`), el cambio de contraseña y **también el
  borrado de la cuenta**. Con la regla fija, una cuenta de Google no podría
  definirse una contraseña ni eliminarse nunca: `current_password` se evalúa
  contra un hash vacío y falla siempre.
- **Cancelar en Google no es un error**: vuelve al login sin cartel rojo.
- **Los errores de Socialite van al log, no a la pantalla**: traen partes de la
  respuesta de Google.

`google_id` queda **en claro**, al revés que el contenido clínico: es la columna
por la que se busca al volver de Google, y sobre una columna cifrada ese `where`
devolvería cero filas siempre. No es un dato clínico.

### El ingreso con Google está apagado en local, a propósito

En Google Cloud Console está registrado **solo el redirect de producción**, que es
donde interesa la autenticación. Por eso el `.env` local tiene las credenciales
comentadas: con ellas puestas el botón aparece y al tocarlo Google contesta
`redirect_uri_mismatch`, que es peor que no tenerlo. Comentadas, la opción no existe
—prop en `false`, rutas en 404—, que es justo para lo que se diseñó esa degradación.

**Google no acepta el dominio `.test`**: exige `https`, salvo contra `localhost` o
`127.0.0.1`, que además no son intercambiables entre sí. Como `APP_URL` en local es
`http://misalud.test`, encenderlo acá obliga a registrar también
`http://localhost:8001/auth/google/callback` y a levantar el servidor en ese mismo
host y puerto.

⚠️ **Editar el `.env` no cambia nada en un `artisan serve` ya corriendo.** El
comando pasa las variables al proceso hijo, y phpdotenv no pisa una variable que ya
está en el entorno; con `--no-reload` tampoco se reinicia solo. El síntoma es que
parece que el cambio no se aplicó —y se busca en la caché de configuración, que no
tiene nada que ver—.

Trámite completo y cómo verificarlo sin abrir el navegador: `docs/google-oauth.md`.

## Frontend

- Páginas Inertia en **`resources/js/pages`, siempre en minúscula**. Linux distingue
  mayúsculas y un case equivocado rompe el build y los tests aunque en Windows ande.
- Reutilizar los componentes de `resources/js/components/ui/` (shadcn-vue sobre reka-ui). **No
  escribir uno nuevo sin mirar antes si existe.**
- Estado por props de Inertia + composables. Sin Pinia.
- Los valores de un formulario viajan en **inputs reales** dentro del `<Form>` de Inertia. Los
  componentes de reka-ui son botones, no inputs: los que envuelvan un valor llevan su
  `<input type="hidden">` espejo.
- **El modo oscuro necesita `color-scheme: dark` en `.dark`** (`app.css`). Sin eso, la lista de
  un `<select>` nativo la dibuja el sistema en claro y las opciones heredan el texto blanco:
  blanco sobre blanco, no se ve ninguna. Lo reportó el usuario en producción; las opciones
  además llevan `bg-background text-foreground` como red.
- **Todo formulario con archivo va por POST con `_method=put`**, nunca por PUT directo: PHP no
  parsea el cuerpo multipart de un PUT, `$request->file()` llega vacío y la imagen se pierde
  en silencio, sin error de validación ni ningún síntoma.

## Avisos al usuario: siempre en toast

**Todo mensaje —éxito, error, aviso— va en un toast** (`vue-sonner`). Nada de carteles verdes
y rojos incrustados arriba del formulario.

- El mensaje viaja en el **flash de Inertia** y se dispara **desde un solo lugar**, en el
  layout, mirando `page.props.flash`. Dispararlo desde el componente que hizo el submit no
  funciona cuando la acción termina en un redirect: el componente se desmonta antes.
- **Un `watch` sobre el flash, no un `onMounted`.** En una SPA el layout no se remonta entre
  navegaciones, así que con `onMounted` aparece el primer mensaje de la sesión y ninguno más.
- El flash necesita un **identificador que cambie en cada mensaje**. Sin eso, dos éxitos
  seguidos con el mismo texto disparan uno solo: el `watch` no ve cambio. Es el modo de falla
  que parece "a veces no avisa".
- **Los errores de validación NO van en toast**: van al lado del campo. El toast es para lo
  que no tiene un campo donde ponerse ("Se guardó el estudio", "No se pudo conectar a la
  casilla"). Un error de validación en un toast obliga a memorizar qué campo estaba mal antes
  de que se desvanezca.
- Posición: **abajo en mobile** (donde está el pulgar), arriba a la derecha en escritorio.
  Respetar `env(safe-area-inset-bottom)`.
- Los éxitos se auto-cierran a los ~4 s; **los errores no**, que son los que hay que leer dos
  veces.
- Lo implementa `useAvisos()`, llamado **una sola vez** desde `AppSidebarLayout`.
- La posición se resuelve con `useMediaQuery` y no con clases `md:`: sonner posiciona su
  lista con estilos en línea, así que una clase de Tailwind tendría que ganarle con
  `!important` y quedaría atada a la estructura interna de la librería.
- `closeButtonAriaLabel` va dentro de `toast-options`, **no** como prop del Toaster: como
  prop suelta se acepta sin error y no hace nada (queda en inglés).
- ⚠️ **El aviso que llega con el PRIMER montaje del layout va por `onMounted` + `nextTick`, no
  por un `watch` con `immediate: true`.** El `immediate` corría durante el setup del layout,
  antes de que su `<Toaster>` hijo estuviera montado: el toast se pedía y se perdía sin ningún
  error. Pasaba cada vez que se entraba al layout con menú trayendo un aviso —por ejemplo, al
  aceptar una invitación, que viene del layout de ingreso—. Medido en Chrome (Etapa 14): flash
  en las props, Toaster presente, cero toasts.
- **La X de un toast mide 20 px de caja y 48 de área** por un `::before` en `app.css` (el botón
  lo dibuja la librería, no hay componente donde ponerle clase). Estuvo en 20 desde siempre y
  nadie lo midió: por el bug de arriba, `revisar:mobile` nunca tenía un toast en pantalla.
- Detalle completo en la skill `overlays-al-navegar`.

## Diseño visual: pastel multicolor

Elegido por el usuario. La paleta vive en `app.css`: un fondo apenas lavanda, el primario en un
violeta profundo (lleva texto blanco y pasa AA con holgura) y **siete tonos de sección** —lavanda,
menta, durazno, celeste, rosa, limón, turquesa—, cada uno con su pastel (`bg-menta`) y su color
fuerte (`text-menta-fuerte`), invertidos en modo oscuro.

- **Un tono identifica una SECCIÓN, nunca juzga un valor** (regla 1). Turnos es lavanda en el
  menú, en el panel y en la ficha; ningún número cambia de color según si "está bien".
- Las clases de cada tono están **escritas enteras** en `lib/tonos.ts`: Tailwind solo genera las
  que encuentra en el código, y un `bg-${tono}` armado en tiempo de ejecución no existe en el CSS.
- `IconoSeccion` (el ícono en su pastilla) y `TarjetaPanel` (la tarjeta teñida del panel) son
  las piezas de las pantallas.
- **El fondo (`FondoDeSalud`) son corazones con una cruz (el de "una vida más" de los
  videojuegos), estetoscopios y cofias de enfermera** en trazo fino
  y muy pálidos, pedido del usuario en lugar de las manchas abstractas del principio. Es un
  `<pattern>` de SVG en mosaico: cubre una pantalla de cualquier alto sin cálculos al hacer
  scroll, y toma los colores de las variables, así que el modo oscuro los cambia solo (un SVG en
  `background-image` no ve las variables de la página). Las posiciones se sortean **una vez al
  cargar el módulo**: el fondo vive en el layout, que no se remonta, así que no saltan al
  navegar. Va con `-z-10`, y su contenedor necesita `isolate`.
- ⚠️ **`:global(.dark) .x` en un `<style scoped>` de Vue se compila como `.dark` a secas.** Una
  opacidad puesta así le tocó a la página entera y el modo oscuro quedó casi negro. Lo que
  depende del tema va en clases de Tailwind (`dark:opacity-10`) o en `app.css`.
- **Ícono siempre con su nombre escrito al lado.** La ficha de pacientes tenía quince botones
  de ícono solo, que además aplastaban el nombre hasta no verse en escritorio: ahora son
  baldosas con ícono y rótulo, que se ajustan al ancho de la **tarjeta** (`@container`) y no al
  de la pantalla, con los cortes en `rem` para que la letra grande pase a una columna antes.
- ⚠️ **El margen de todas las pantallas está en `AppSidebarLayout`.** Lo daba el contenedor del
  panel del starter kit y se fue con él en la Etapa 4: desde ahí todo quedaba pegado al borde,
  en el celular con el texto contra el canto. Ninguna página pone su propio margen exterior.
- ⚠️ **Una grilla de tarjetas lleva `grid-cols-1` en el celular, no `grid` a secas.** Sin columnas
  declaradas, la columna implícita crece hasta el ancho mínimo de su contenido, y un título con
  `truncate` (una sola línea) tiene de mínimo **el título entero**: a 320 px la tarjeta de un centro
  medía más que la pantalla y se perdían «Editar» y «Eliminar». El contenedor de la página lo
  recortaba sin dar scroll, así que `revisar:mobile` daba verde. `grid-cols-1` es
  `minmax(0, 1fr)` y fija la columna al ancho disponible. Lo reportó el usuario en producción.
- **En las tarjetas de catálogo el nombre se lee entero y los botones bajan** cuando no hay lugar:
  el encabezado es `flex-wrap` y el texto `grow basis-48` (12rem, crece con la letra). Con
  `truncate` y los botones siempre al costado, a letra muy grande el nombre quedaba en 80 px y se
  partía en cualquier letra.

Pendiente: llevar los tonos y los encabezados con ícono a cada pantalla de la ficha.

## Accesibilidad — requisito, no pulido

### Tamaño de letra

Tres opciones, **con la mediana por defecto**: Normal `100%`, **Grande `112.5%`**, Muy grande
`125%`, aplicadas sobre el `font-size` de `:root`.

- **Porcentaje, nunca px.** `font-size: 20px` **pisa** el tamaño que la persona ya configuró
  en su navegador, que es justo lo que alguien mayor probablemente ya tocó. Con `%` las dos
  preferencias se multiplican en vez de pelearse.
- Tailwind mide en `rem`, así que mover la raíz escala tipografía **y** espaciado. Pero **los
  breakpoints `md:` no escalan** (las media queries van en px contra el viewport). Por eso el
  chequeo de desborde es una matriz de anchos × tamaños × orientación, no un chequeo suelto.
- **El servidor escribe `data-texto` en el `<html>`; no hace falta script inline.** Esto es
  mejor que el modo oscuro y por un motivo concreto: el modo oscuro tiene la opción "según
  el sistema", que solo el navegador sabe resolver, así que necesita JavaScript. Acá el
  servidor ya sabe la respuesta. Cero parpadeo y cero JavaScript en el arranque.
- Lo resuelve `HandleTamanioTexto`: **manda la cuenta, después la cookie**. La cookie cubre
  a quien no inició sesión y evita una consulta por request de un invitado; la columna
  `users.tamanio_texto` es la que hace que la preferencia siga a la persona a un dispositivo
  nuevo, que es el caso que la motiva.
- El cambio **sí** lo aplica el cliente (`useTamanioTexto`), porque Inertia no recarga el
  documento: sin eso, elegir un tamaño no se vería hasta la próxima navegación completa.
- Se puede cambiar **sin sesión**. Quien no llega a leer la pantalla de ingreso es justamente
  quien más necesita agrandar la letra, y ahí todavía no hay cuenta donde guardarlo.
- ⚠️ **Con sesión, poner la cookie no cambia nada.** Manda la cuenta, así que para mover
  el tamaño de un usuario logueado hay que escribir `users.tamanio_texto` —por la pantalla
  o por `PUT /tamanio-texto`—. Es una trampa para cualquier script de verificación:
  `revisar-mobile.mjs` seteaba solo la cookie y sus tres vueltas medían **exactamente lo
  mismo**, así que informaba 54 combinaciones cuando en realidad eran 18 repetidas tres
  veces, ciega a dos de los tres tamaños en toda pantalla con sesión. No daba ningún
  síntoma: informaba de más, y en verde.
- `TamanioTexto::PORDEFECTO` es la fuente única; `porDefecto()` deriva de ella. Un valor
  desconocido en la cookie cae al default en vez de romper la página.
- En Configuración va **con la muestra a tamaño real**: un selector que dice "Grande" en letra
  chica no le sirve a quien lo necesita.

### Rotar el celular

- **El manifest va con `"orientation": "any"`.** Con `"portrait"` la rotación queda bloqueada
  en la PWA instalada, y el síntoma solo aparece con la app ya instalada — nunca en el
  navegador.
- Alturas con **`100dvh`, no `100vh`**: en apaisado la barra del navegador se come una
  proporción mucho mayor y `100vh` deja contenido cortado.
- **`env(safe-area-inset-left)` y `-right`**, no solo `-bottom`. En apaisado el notch queda al
  costado. Es el que siempre falta.
- Los gráficos y los diagramas de ojos ganan mucho en apaisado: contenedor fluido y
  redibujado, no el ancho de antes.

### Navegación y tacto

- **Menú hamburguesa** en mobile, sidebar en `>= md`. Sin barra inferior de tabs: los íconos
  chicos son lo contrario de lo que esta app necesita. `lib/navegacion.ts` es la definición
  única de los dos layouts — cada etapa suma ahí sus destinos y aparecen en los dos.
- **El botón del menú es una hamburguesa clásica** (`Menu` de lucide, `size-6`), el mismo ícono
  abierto o cerrado, en celular y en escritorio. El del kit era un panel con una flecha que
  cambiaba según el estado y no se leía como "menú". Es el default de la skill `adaptar-a-pwa`.
- **El sheet se cierra al navegar**, con un `router.on('navigate')` en `AppSidebar.vue`. Tres
  decisiones, ninguna sobra: va en el router y no en cada `<Link>` (hay tres grupos de
  enlaces y con el séptimo alguien se olvida); **solo en mobile**, porque en escritorio la
  barra es fija y cerrarla dejaría sin menú a cada paso; y `navigate` y no `start`, porque
  con `start` una visita fallida deja sin menú y sin página, y además dispara en cualquier
  `router.reload()` de fondo.
- `NavFooter` distingue enlaces internos de externos. El starter kit lo usaba solo para
  enlaces a Laravel y mandaba todo a `target="_blank"`; un destino de la app abierto en
  pestaña nueva saca a la persona de la SPA.
- La **zona segura lateral** se aplica en `AppContent` (envuelve encabezado y páginas) y en
  el sheet del menú, que al ser fijo no hereda ese padding.
- Áreas táctiles de **44 px mínimo**, y el piso está **en las primitivas**, no en cada
  pantalla: `button`, `input`, `select`, `checkbox`, el ítem del menú lateral, el del
  desplegable y las celdas del código de 2FA. Todas con `min-h-11` (2.75rem), en `rem`
  para que crezcan con el tamaño de letra; con `px` fijos se quedarían chicas justo para
  quien agrandó la letra.
- **`sm` significa menos padding, nunca un objetivo más chico.** `sm` e `icon-sm`
  comparten el piso con los normales: un botón de 32 px en esta app es el problema, no
  una variante. Lo mismo `lg`, que llega a 48.
- El **checkbox** mantiene su caja chica y expande el área con un pseudo-elemento
  (`before:size-12`). Agrandar el cuadrito a 44 px se ve mal; lo que tiene que medir 44
  es lo que responde al toque, que no es lo mismo.
- **Un `class` en el sitio de uso le gana a la variante.** El botón del menú hamburguesa
  pedía `size="icon"` y después se lo pisaba con `h-7 w-7`: quedaba en 28 px, el control
  más chico de toda la app siendo el único camino a todas las secciones en el celular.
- Teclado correcto: `inputmode="decimal"` para valores, `type="date"`, `type="tel"`.
- **Nada que dependa solo de `hover`**: en el celular es invisible, y ahí es donde se usa.

## PWA

Service worker propio en `public/sw.js`. **No** usar `vite-plugin-pwa`: no sabe del rescate de
JSON crudo de Inertia ni del `beforeinstallprompt` capturado antes de que monte Vue.

- `beforeinstallprompt` se captura con un **script inline en el `<head>`**. Hacerlo en
  `onMounted` deja el botón sin aparecer, de forma intermitente. `usePwaInstall` solo lee lo
  que ese script guardó en `window.__pwaInstall`.
- **El botón no se esconde después de usar el prompt.** El prompt se consume una sola vez,
  incluso si la persona lo descarta; escondiéndolo, quien lo cerró sin querer no puede
  reintentar, y en una SPA una recarga completa casi no pasa. A partir del segundo toque
  muestra el instructivo del menú del navegador.
- **En iOS el botón se muestra igual**, aunque no haya prompt: Safari nunca dispara
  `beforeinstallprompt` y la instalación es manual. Condicionarlo a que exista el prompt lo
  haría desaparecer justo en el dispositivo donde más se usa la app. iPadOS se declara como
  Mac desde iOS 13: lo delata `navigator.maxTouchPoints > 1`.
- Los íconos **se generan** desde las imágenes de `public/img/` con `npm run generar:iconos`
  (ver "Marca"), nunca se editan a mano. El maskable llena el lienzo sin esquinas redondeadas —Android aplica su
  propia máscara y un ícono ya redondeado se recorta dos veces— y su cruz ocupa el 50%, bien
  adentro de la zona segura del 80%. El `apple-touch-icon` sale del maskable porque iOS
  pinta de negro cualquier transparencia.
- `cache-first` **solo** para `/build/` (tiene hash de contenido). Todo lo demás network-first.
  **Las respuestas de Inertia no se cachean**: son datos clínicos, y mostrar una dosis vieja es
  peor que mostrar un cartel de "sin conexión".
- Al cambiar un ícono hay que tocar **tres lugares**: el nombre de `CACHE` en `sw.js`, el `?v=`
  de los `<link rel="icon">` y el `?v=` del manifest.
- En producción, `sw.js` y `manifest.webmanifest` necesitan `no-cache` en `.htaccess`, o el CDN
  sirve un service worker viejo durante días y congela todo lo demás.

### La única excepción: la credencial, para verla sin señal

Pedido explícito del usuario, con la salvedad que el plan ya anticipaba: es una excepción
**acotada y explícita**, no una grieta en "los datos clínicos no se cachean".

- **La acota el servidor, no el service worker.** `GET /credenciales/{adjunto}`
  (`AdjuntoController::showCredencial`) es una ruta aparte de `/adjuntos/{adjunto}`, y
  **rechaza con 404 cualquier adjunto que no sea `TipoAdjunto::Credencial`** aunque la
  persona tenga permiso de verlo. El service worker reconoce la excepción por el
  `pathname` (`esCredencial()`), sin preguntarle nada a nadie — porque el servidor ya
  garantizó que ese camino nunca sirve otra cosa. Así, ni un bug del frontend ni una URL
  armada a mano pueden colar un documento clínico de verdad por el único camino cacheable.
- **Va en una caché aparte** (`misalud-credenciales-v1`, no `CACHE`): el `activate` que
  purga cachés viejas al subir de versión **no la toca**. Si viviera en `CACHE`, cada
  actualización de ícono borraría la foto de la credencial de alguien.
- **Network-first, no cache-first.** Un cambio de plan o una credencial nueva tiene que
  verse apenas haya señal; la copia guardada es solo el respaldo para cuando la red falla.
- **`Cache-Control: no-store` sigue en la respuesta HTTP**, igual que cualquier otro
  adjunto. Eso es la caché del NAVEGADOR (compartida por cualquier pestaña del origen, y
  la que le importa a un locutorio); lo que la guarda para verla sin señal es la Cache
  Storage API del service worker, un almacén aparte que solo esta app controla — las dos
  cosas conviven sin contradecirse.
- **Se olvida al borrarla.** Borrar una credencial no avisa sola al service worker —el
  servidor no sabe qué tiene cacheado cada navegador—, así que el cliente le manda
  `postMessage({ tipo: 'olvidar-credencial', url })` en el `@success` de cada borrado
  (`resources/js/lib/cacheCredencial.ts`), incluido el borrado en cascada de borrar la
  cobertura entera. Sin esto, una credencial vieja queda "disponible sin conexión" para
  siempre: la fila desaparece del servidor, pero una app instalada casi nunca hace la
  recarga completa que renovaría la caché sola.
- Verificado en Chrome real: se cachea al verla online, sirve desde el cache con
  `page.setOfflineMode(true)`, y desaparece del cache al borrar la cobertura.

## Aviso de cookies

**Informativo, con un solo botón** («Entendido» + «Más información»), porque todo lo que MiSalud
guarda en el navegador es necesario: la sesión, el `XSRF-TOKEN`, «Recordarme», el tamaño de letra,
el tema, el estado del menú lateral, la app para que abra rápido y las credenciales para verlas sin
señal. Las fuentes se sirven desde el propio servidor (Bunny, compiladas por Vite), no hay
analíticas y lo único de terceros es Google durante el ingreso. Un «Rechazar» sería de adorno: lo
único que podría apagar es la sesión. Armado con la skill `aviso-cookies`.

| Pieza               | Qué hace                                                              |
| ------------------- | --------------------------------------------------------------------- |
| `useAvisoCookies`   | Estado de módulo; la marca `misalud:aviso-cookies` guarda una versión |
| `AvisoCookies.vue`  | El aviso. En los tres layouts: app, ingreso y `PublicoLayout`         |
| `pages/Cookies.vue` | `/cookies`, pública: el inventario, una tarjeta por dato              |
| `AvisoCookiesTest`  | Falla si el código guarda una clave que la página no declara          |

- ⚠️ **Si entra algo que no es necesario** (analíticas, un widget de terceros), el modelo cambia:
  consentimiento previo, «Aceptar» y «Rechazar» del mismo peso, el script se carga recién al
  aceptar, y se sube `VERSION` en `useAvisoCookies` para que el aviso vuelva a todos.
- **La marca guarda una versión** y se lee en `onMounted`, no en el setup: leída en el primer
  render, quien ya lo cerró lo vería aparecer y desaparecer en cada carga.
- **Publica su alto en `--alto-aviso`**, como el reproductor: la barra de la grabación, los toasts
  del celular y el `padding-bottom` del `body` lo suman. ⚠️ Sin ese margen, en el celular el aviso
  (unos 200 px) **tapaba «Iniciar sesión»** y no había scroll para alcanzarlo.
- En escritorio va **abajo a la derecha**: a la izquierda está el menú de la cuenta, y los toasts
  en escritorio salen arriba.
- `revisar:mobile` arranca con el aviso cerrado (`evaluateOnNewDocument`): abierto, el chequeo de
  áreas táctiles medía el aviso en vez del control de abajo. El aviso se mide en su propia
  verificación.

### ⚠️ Salir de la cuenta borra las credenciales guardadas

Lo encontró el inventario: la caché `misalud-credenciales-v1` sobrevivía al cierre de sesión, y
en un teléfono compartido la foto de la credencial de alguien quedaba disponible. Ahora las tres
salidas de la cuenta (menú de usuario, verificar el mail, aceptar una invitación) llaman a
`olvidarTodasLasCredenciales()`, que la borra **desde la página** con la Cache Storage API y no
por `postMessage`: un mensaje se pierde si el service worker todavía no controla la página. El
nombre está repetido en `cacheCredencial.ts` y en `sw.js`, y `AvisoCookiesTest` falla si se
separan o si una salida deja de llamarla.

## Términos, privacidad y borrado de datos

Armado con la skill `terminos-y-privacidad`. Los textos viven en `resources/legales/*.md`, se
convierten con `Str::markdown(..., ['html_input' => 'escape'])` en `LegalesController` y se
muestran en una sola página (`Legal.vue`), pública. **Responsable: Pablo Mandile; contacto:
misalud@bambudev.com.ar** (decidido por el usuario).

> ⚠️ **Cada frase de la política tiene que poder señalarse en el código.** Una promesa falsa en
> una política de privacidad es peor que no tenerla. Cambiar un texto obliga a revisar el código
> que lo sostiene —y al revés—, y si el cambio importa, a subir `config('legales.version')`.

| Lo que promete el texto                                        | Lo que lo sostiene                                         |
| -------------------------------------------------------------- | ---------------------------------------------------------- |
| Eliminar la cuenta borra **en el momento y de verdad**         | `BorradorDeCuenta`                                         |
| Lo que borrás se borra de verdad a los **30 días**             | `misalud:vaciar-papelera` (diario), `VaciarPapelera::DIAS` |
| _Configuración → Perfil → **Descargar mis datos**_             | `ExportadorDeDatos`, el botón en `settings/Profile.vue`    |
| Al salir se borran las credenciales del dispositivo            | `olvidarTodasLasCredenciales()` en las cuatro salidas      |
| Todo el contenido clínico cifrado, **salvo las grabaciones**   | `CifraDatos`, `ArchivoService`, `seGuardaCifrado()`        |
| Los avisos dicen cuándo y no qué                               | `TipoRecordatorio::asunto()`, la vista del mail            |
| Para ver una clave guardada se pide la contraseña de tu cuenta | `ConfirmarClaveSiLaTiene` en `claves.revelar`              |
| El registro de los mails del buzón se borra a los **90 días**  | `VaciarPapelera::DIAS_MAILS_RECIBIDOS`                     |

Los tests atan las dos puntas: el plazo del texto contra la constante, la frase "Descargar mis
datos" contra el botón, el `!respuesta.redirected` del service worker.

### La aceptación

- **Una versión para los dos textos** en `config/legales.php`, y la constancia en `users`
  (`terminos_version`, `terminos_aceptados_en`), que **no son fillable**: las escribe
  `User::aceptarTerminos()`. La factory acepta la vigente por defecto (si no, el middleware frena
  a toda la suite); `sinAceptarTerminos()` para el caso contrario.
- **Registro**: el `Checkbox` del kit (44 px; el nativo medía 18) y la regla `accepted`. Sin
  `required`: el input del kit es oculto y la validación del navegador no puede llevarle el foco.
- **`AceptoTerminos`, en todo el grupo `web`**: una ruta nueva nace cubierta. Las exentas están en
  `EXENTAS` con su motivo, y un test fija la lista exacta de las que tienen sesión. Entre ellas
  `exportacion.datos`, `profile.edit` y `profile.destroy` —**llevarse los datos y eliminar la
  cuenta no pueden depender de aceptar nada**— y `tamanio-texto.update`: quien no llega a leer la
  pantalla de aceptación es quien más necesita agrandar la letra.
- **Google** no pasa por la casilla y no hace falta código: la cuenta nace sin versión y el
  middleware la manda a aceptar. Debajo del botón va la leyenda con los enlaces.
- ⚠️ En producción la config está cacheada: después de subir la versión, **`config:cache`**, o el
  middleware sigue comparando contra la vieja.
- ⚠️ El service worker guarda la credencial solo si `!respuesta.redirected`: sin aceptar, la
  credencial redirige a "aceptar y continuar" y `fetch` sigue el 302 hasta un 200.

### ⚠️ Eliminar la cuenta daba un 500

`ProfileController::destroy` hacía `$user->delete()`, y la base borraba en cascada la cuenta, sus
fichas y su catálogo a la vez: `tratamientos.medicamento_id` (`restrictOnDelete`) frenaba el
borrado del medicamento antes de que se fuera el tratamiento. **Medido contra MySQL**: cualquier
cuenta con un tratamiento cargado no se podía eliminar. Y además dejaba los archivos en el disco.

`BorradorDeCuenta` lo hace en orden: primero **traspasa al dueño de la ficha** lo del catálogo que
un cuidador usó en una ficha ajena (usa la entrada del dueño con el mismo nombre, o le hace una
copia), después borra de verdad las fichas propias, las sesiones y la cuenta, y al final —fuera de
la transacción— los archivos sin dueño.

### Los archivos sin dueño: un barrido y no una persecución

`adjuntos` es polimórfica y no tiene FK: cada cascada de la base deja filas apuntando a nada y el
archivo en el disco. En vez de seguirle la pista a cada cascada —frágil: una FK nueva alcanza para
que se escape una—, `BarredorDeArchivosHuerfanos` barre después: todo adjunto cuyo
`adjuntable_id` no está en la tabla de su dueño es huérfano (un dueño en la papelera sí existe).
Lo corren el borrado de una cuenta y el vaciado de la papelera. Esto **cierra el hueco latente** de
los adjuntos huérfanos que venía anotado desde la Etapa 11.

### La papelera se vacía a los 30 días

Hasta acá lo borrado quedaba en la papelera para siempre, sin pantalla para restaurarlo. Ahora
`misalud:vaciar-papelera` (diario, `--seco` para ensayar) borra con `forceDelete` —así corren los
observers— lo que lleva más de 30 días, y después barre los archivos.

- **Las recetas son la excepción**: se va el PDF, queda la fila con el `message_id_hash`, que es lo
  que impide reimportarla.
- **Un catálogo** de la papelera solo se borra si nada lo usa.

### La descarga de datos

Un ZIP con `datos.json` (todo descifrado, sin columnas `*_hash`), los archivos tal como se
subieron y un `LEEME.txt`. Entran **las fichas de las que la cuenta es dueña**, no las que le
compartieron; nada de la papelera; la casilla sin su contraseña (va en `$hidden`). Cada archivo se
descifra a una carpeta temporal y se agrega desde ahí: `addFromString` retendría todo en memoria
hasta cerrar el ZIP. La respuesta va `private, no-store` (Symfony marca `public` las descargas).

## Adjuntos

Una sola tabla polimórfica para todos los archivos de la historia clínica. Cuelga de
todo lo que pueda tener uno —estudios, resultados, órdenes, recetas, prospectos,
prescripciones oculares, credenciales, el paciente mismo— y el `tipo` (`TipoAdjunto`)
dice para qué es. Por eso el módulo va temprano: seis etapas dependen de él.

| Pieza                                    | Qué hace                                                        |
| ---------------------------------------- | --------------------------------------------------------------- |
| `App\Services\ArchivoService`            | Guarda cifrado, descifra, borra. Lista blanca de tipos y techo  |
| `App\Models\Adjunto`                     | La fila. Resuelve su paciente subiendo por `adjuntable`         |
| `App\Concerns\TieneAdjuntos`             | La relación `morphMany`, igual en los nueve modelos que la usan |
| `App\Policies\RegistroClinicoPolicy`     | **Una sola Policy** para todo el dominio clínico                |
| `App\Http\Controllers\AdjuntoController` | Sirve y borra. Nunca hay URL pública                            |

### Qué va cifrado y qué no

El **contenido del archivo** se cifra en disco con la misma `APP_KEY`: un backup de
`storage/` sin la clave no sirve para nada. También se cifran `nombre_original` y
`descripcion`, que son contenido clínico —un `analisis-juan-perez.pdf` cuenta bastante—.

Quedan **en claro** `ruta`, `mime`, `tamanio_bytes` y `duracion_segundos`: la ruta es un
ULID aleatorio que no dice nada y es por donde hay que encontrar el archivo, y los otros
tres permiten listar y decidir cómo servir sin desencriptar nada. `tamanio_bytes` es el
del archivo **original**, no el del cifrado, que es el número que la persona reconoce.

### Lo que se paga por cifrar en disco

- **No hay _range requests_.** El archivo se sirve entero, siempre. Para un PDF de
  consultorio es irrelevante. Para **audio o video no**: no se puede adelantar, y iOS
  Safari exige `Range` para `<audio>` —sin él puede no reproducir y no avisar—. Por eso
  **el audio de las consultas se guarda sin cifrar**: ver "Consultas y grabaciones".
- **Se desencripta entero en memoria.** Entre leer, descifrar y responder se usan varias
  veces el tamaño del archivo, así que `ArchivoService::MAXIMO_BYTES` (12 MB) no es una
  formalidad: es lo que evita que un PDF grande tumbe el proceso en hosting compartido.

### Reglas que no son obvias

- **El mime sale de `getMimeType()`, nunca de `getClientMimeType()`.** El segundo lo
  manda el navegador y lo elige quien sube; el primero lo deduce del contenido con finfo.
  Confiar en el del cliente permite subir cualquier cosa diciendo que es un PDF.
- **Lista blanca de tipos, no lista negra.** Un formato nuevo nace prohibido. No hay
  `text/html` ni `image/svg+xml`: los dos ejecutan JavaScript, y estos archivos se sirven
  desde el propio dominio de la app.
- **El archivo en disco se llama `<ulid>.cif`.** Aleatorio porque el nombre original es
  contenido clínico y no tiene por qué quedar en claro en el disco; `.cif` porque el
  archivo **no** es un PDF y ponerle `.pdf` hace perder un rato a quien lo encuentre en
  un backup y no pueda abrirlo.
- La respuesta lleva `nosniff`, `Content-Security-Policy: sandbox` y `no-store`. El
  `Content-Disposition` usa el nombre ya limpio de comillas y saltos de línea: sin sanear,
  ese header permite inyectar otros.
- **Se borra primero el disco y después la fila.** Al revés, si la fila se va y el archivo
  no, queda un archivo cifrado que nada referencia: invisible y para siempre.
- `adjuntable_type` y `adjuntable_id` **no son fillable**, por lo mismo que `paciente_id`
  no lo es: de esa referencia cuelga toda la autorización. El adjunto se crea por la
  relación (`$estudio->adjuntos()->create(...)`).

### Una sola Policy para el dominio clínico

`RegistroClinicoPolicy` decide sobre cualquier modelo que implemente
`App\Contracts\PerteneceAPaciente`. Las reglas son idénticas en todos —las da el rol en
`paciente_usuario`— y lo único que cambia es cómo se llega al paciente, que lo resuelve
cada modelo. Una Policy por modelo sería la misma lógica copiada quince veces, y la
decimosexta sería la que filtre.

- El contrato pide **un método y no una relación**: hoy todos los que lo implementan
  llegan al paciente en un paso por `paciente_id`, pero dejarlo como método no cuesta
  nada y deja lugar para un registro que llegue por un camino más largo.
- **Un paciente nulo es "no", nunca "no hay nada que proteger".** Es la línea entre un
  registro huérfano inaccesible y uno abierto a cualquiera.
- `Lector` **puede ver** cualquier registro y no puede tocar ninguno. Borrar un registro
  clínico sí lo puede hacer un cuidador —tiene que poder corregir lo que cargó mal—; lo
  que queda para el propietario es dar de baja la ficha entera y el `forceDelete`.

### Los adjuntos NO usan esta Policy: delegan en su dueño

`AdjuntoPolicy` no decide nada por su cuenta. La regla entera es una línea:

> _Podés hacerle algo a un adjunto si podés hacerle lo mismo a la cosa de la que cuelga._

| El adjunto cuelga de… | Contesta…                              |
| --------------------- | -------------------------------------- |
| `Paciente`            | `PacientePolicy` (rol en el pivote)    |
| `Cobertura`           | `RegistroClinicoPolicy` (vía paciente) |
| un catálogo           | `CatalogoPolicy` (por `usuario_id`)    |

Antes esto lo resolvía `RegistroClinicoPolicy` subiendo por `adjuntable` hasta encontrar un
paciente. Andaba mientras **todo** colgara de un paciente, y se rompía con el primero que
no: el prospecto de un medicamento cuelga de un catálogo, que es del usuario, y esa cadena
devolvía `null` —o sea, lo negaba siempre—. Delegando, cada dueño contesta con su propia
Policy y esto no se vuelve a tocar al sumar un dueño nuevo.

- **Subir un archivo a X es editar X**: los controladores piden `update` sobre el dueño, no
  un permiso propio del adjunto —que todavía no existe cuando se sube—. Una sola regla para
  paciente, cobertura y catálogo.
- **Editar o borrar un archivo también pide `update` del dueño, no su `delete`**: sacarle
  una foto a una cobertura no es dar de baja la cobertura.
- **Sin dueño es "no".** Un adjunto huérfano queda inaccesible, nunca abierto.
- ⚠️ **`Gate::forUser($usuario)->allows(...)`, jamás `Gate::allows(...)` a secas.** La
  fachada sin `forUser` evalúa contra el usuario **autenticado**, que no tiene por qué ser
  el que recibió la Policy: preguntar por un tercero con una sesión abierta devolvería
  `true` —y en silencio—. Lo cuida un test.
- Sale gratis una regla correcta: a una **semilla compartida no se le puede colgar un
  archivo**, porque `CatalogoPolicy::update()` la niega. Hay que duplicarla primero.

## Catálogos

Médicos, centros, medicamentos, vacunas y `tipos_medicion`: **los cinco ya existen**. Lo que
los separa de todo el resto del dominio es una sola cosa, y de ahí sale el diseño entero:

> **Un catálogo cuelga del USUARIO, no del paciente.** El mismo médico atiende a toda la
> familia que uno administra. Duplicarlo por paciente sería cargar tres veces el mismo
> teléfono y que al cambiar de número queden dos desactualizados.

| Pieza                                         | Qué hace                                                               |
| --------------------------------------------- | ---------------------------------------------------------------------- |
| `App\Contracts\EsCatalogo`                    | El contrato. **Extiende `CifraDatos`**: el nombre siempre va cifrado   |
| `App\Concerns\DeCatalogo`                     | La implementación: `usuario()`, `esSemilla()`, `nombreVisible()`       |
| `App\Policies\CatalogoPolicy`                 | **Una sola Policy para los cinco.** Mira `usuario_id`, nunca el pivote |
| `App\Http\Controllers\CatalogoBaseController` | El `index()` completo, más los helpers de alta/edición/baja/duplicado  |

### Semillas compartidas

`usuario_id` **NULL** significa semilla compartida: la ve todo el mundo, no la edita nadie,
y quien la quiera distinta **la duplica** a su propio catálogo (regla 5). Es la única salida
frente a una semilla, y por eso `duplicar` es una acción de primera clase y no un extra.

- Dejar editar una semilla sería dejar que alguien le cambie el catálogo a desconocidos.
- ⚠️ **El UNIQUE no protege a las semillas.** `unique(usuario_id, nombre_hash)` con
  `usuario_id` NULL admite todos los NULL que quiera MySQL, así que dos semillas iguales
  entran sin chistar. El seeder de la Etapa 5.4 tiene que ser idempotente **por su cuenta**,
  sin apoyarse en la base.
- Duplicar dos veces la misma semilla **avisa** ("ya la tenés") en vez de estrellarse contra
  el UNIQUE con un 500.

### Cómo se copia el patrón (pasos 5.2 y 5.3)

Un catálogo nuevo son cinco archivos y ninguna decisión:

1. **Migración**: `usuario_id` nullable + `nombre` text + `nombre_hash` char(64) +
   `unique(usuario_id, nombre_hash)` + `index(usuario_id)`.
2. **Modelo**: `implements CifraDatos, EsCatalogo`, `use CifraCampos; use DeCatalogo;`,
   `$builder = ConsultaVigilada::class`, `indicesCiegos()`, y `usuario_id` **fuera de
   `$fillable`** —lo pone el controlador desde la sesión, igual que `paciente_id` en el
   dominio clínico—.
3. **FormRequest** con `new IndiceCiegoUnico(Modelo::class, 'nombre', ['usuario_id' => auth()->id()], $rutaModelo?->id)`.
4. **Controlador** que extiende `CatalogoBaseController` y define `modelo()`, `pagina()`,
   `serializar()` y los cuatro métodos finos.
5. **Página Vue** en `pages/catalogos/`, copiada de `Medicos.vue`.

**Si el nombre no se llama `nombre`** —`medicamentos` usa `nombre_comercial`— se pisa
`columnaNombre()` en el modelo. De eso dependen el orden del listado, el índice ciego y el
mensaje de "ya existe uno así", así que se declara y no se asume.

### Por qué el controlador base no hace más de lo que hace

`store()`, `update()` y `destroy()` **no pueden vivir en la clase base**, y no es por
prolijidad:

- `store`/`update` reciben un FormRequest distinto por catálogo, y el contenedor de Laravel
  inyecta **el tipo que dice la firma**, no una subclase.
- `destroy` necesita un type-hint concreto para que funcione el route-model binding.

Así que cada controlador escribe esos métodos, de tres líneas, llamando a los helpers
protegidos. Menos magia y más repetición, a cambio de que las firmas digan la verdad.

⚠️ **La clase base es genérica (`@template TCatalogo`)** y cada controlador la cierra con
`@extends CatalogoBaseController<Medico>`. Sin eso, las firmas nativas solo pueden decir
`Model&EsCatalogo` y desde ahí no se ven las columnas del catálogo concreto: PHPStan tira
trece errores de `property.notFound` y la tentación es tapar cada uno con un cast.

- En el `serializar()` de cada controlador, la firma nativa queda en `Model&EsCatalogo`
  —PHP **no deja angostar un parámetro** al implementar, es fatal— y el angostado se hace
  con `@param Medico $registro`. Es lo único que hace falta.
- Desde el genérico, `usuario_id` se escribe con `setAttribute()` y no con la propiedad
  mágica, que para el analizador no existe. Es el mismo camino que usa `CatalogoPolicy`
  para leerla.
- El listado NO usa scopes de Eloquent: un scope definido en un trait no se resuelve
  contra un `class-string` genérico. La condición vive en `visiblesPara()`, un helper del
  controlador base que devuelve una clausura para meter en un `where()`.
- **Ese paréntesis del `where(clausura)` no sobra**: sin agrupar, el `orWhereNull` se mezcla
  con cualquier otro filtro que se encadene y las semillas de todos se cuelan. Es el modo de
  falla clásico de un OR sin agrupar, y no da error: devuelve de más.

### Props extra: `centros` es el primer catálogo que necesita más que su listado

`CatalogoBaseController::index()` arma la respuesta con `propsExtra()`, un hook protegido
que devuelve `[]` por defecto y que `CentroController` pisa para mandar
`medicosDisponibles` —el catálogo de médicos, para armar el checklist de "quién atiende
acá"—. Sin este hook, sumar un pivote hubiera obligado a reescribir `index()` entero en
cada catálogo que lo necesite, en vez de agregar un método de tres líneas.

### El pivote `centro_medico`: la primera vez que un catálogo apunta a otro

- **No tiene `usuario_id` propio.** Las dos puntas ya son catálogos del usuario; la
  autorización de vincular pasa por poder **ver** los dos lados (`CatalogoPolicy::view()`
  en el médico, vía la regla de `exists` del FormRequest), no por un dueño del pivote.
- ⚠️ **La validación de `medicos.*` repite el mismo paréntesis que `visiblesPara()`**, pero
  esta vez adentro de un `Rule::exists()->where(clausura)`. Sin agruparlo, el `orWhereNull`
  se mezcla con la condición de `id` que ya agrega `exists` y la regla deja pasar
  **cualquier** médico que exista, sin importar de quién sea — el mismo error, disfrazado de
  regla de validación en vez de scope.
- **Un array ausente en el formulario significa "ninguno marcado", no "no toques nada".**
  `medicos()->sync($ids)` con `$ids = []` desvincula a todos: es el comportamiento correcto
  para un checklist —destildar todo y guardar tiene que vaciar la lista—, pero hay que
  tenerlo presente al leer el código: no es un `sync` defensivo que preserve lo que había.
- **`replicate()` no copia relaciones.** Duplicar una semilla de centro no arrastra sus
  médicos vinculados, y es lo correcto: esos médicos son del catálogo de quien publicó la
  semilla, no del catálogo de quien duplica.
- ⚠️ **`cascadeOnDelete()` no dispara con un soft delete**: es una restricción de MySQL y
  solo actúa sobre un `DELETE` real. Hoy eso ya no pesa acá, porque un catálogo se borra
  **de verdad** (ver la sección siguiente): al borrar un centro o un médico, sus filas de
  `centro_medico` se van con la cascada. Que un médico atienda en un centro **no frena** el
  borrado: es configuración del catálogo, no un registro de la historia de nadie.

### Borrar un catálogo: si algo lo usa no se borra; si nada lo usa, de verdad

Es la regla de los cinco catálogos, **decidida por el usuario**, y arregla un 500 medido: borrar
"Dr. Pérez" y volver a cargarlo reventaba, porque el borrado lo dejaba en la papelera ocupando su
`nombre_hash` en el UNIQUE, `IndiceCiegoUnico` (que consulta sin la papelera) no lo veía, y la base
lo rechazaba. Las dos mitades se sostienen entre sí:

- **Si algo lo usa, no se borra**, y el aviso dice dónde: "No se puede eliminar Dr. Pérez: lo
  usan 2 estudios y 1 turno". Un médico que figura en la historia es parte de ella. Es el freno
  que ya tenían medicamentos y variables, ahora para los cinco y en un solo lugar
  (`CatalogoBaseController::eliminar()`).
- **Si nada lo usa, se borra sin papelera** (`forceDelete`, declarado en `EsCatalogo`). No hay
  nada que recuperar, y el nombre queda libre para volver a cargarlo.

Dónde se usa cada catálogo lo declara su controlador en `usos()`, una lista de
`App\Support\UsoDeCatalogo` ("los estudios, por su `medico_id`"):

| Catálogo     | Lo frenan                                                                   |
| ------------ | --------------------------------------------------------------------------- |
| Médicos      | enfermedades, tratamientos, órdenes, estudios, recetas de anteojos y turnos |
| Centros      | estudios, recetas de anteojos y turnos                                      |
| Medicamentos | tratamientos                                                                |
| Variables    | mediciones                                                                  |
| Vacunas      | nada, todavía (ver abajo)                                                   |
| Farmacias    | nada: ningún registro de la historia apunta a una farmacia todavía          |

⚠️ **La papelera cuenta.** Un estudio borrado se puede restaurar, y volvería sin su médico; y
donde la FK es `restrictOnDelete` (un tratamiento con su medicamento) la base rechazaría el borrado
por una fila que nadie ve: sin contarla, borrar daba un 500. Por eso `UsoDeCatalogo` cuenta sin el
scope de soft deletes, y el aviso lo explica ("se cuentan también registros que borraste, porque
todavía se pueden recuperar"): sin esa frase, alguien que ve cero estudios en pantalla lee "lo usa
1 estudio" y no entiende de dónde sale.

⚠️ **`ReferenciasACatalogosTest` lee las FK reales del esquema** y falla si alguna que apunte a un
catálogo no figura en sus `usos()` —o si un uso declarado apunta a una columna que no existe, que
contaría siempre cero y no frenaría nunca—. El caso anunciado es **`aplicaciones_vacuna`**: cuando
exista, su `vacuna_id` tiene que declararse en `VacunaController::usos()`, y el test lo va a exigir.

Borrar de verdad un catálogo con archivos —un medicamento con su prospecto— **se lleva los
archivos**: primero el disco, después las filas, incluidas las de prospectos que ya estaban en la
papelera. Es la primera vez que se resuelve el hueco de los adjuntos huérfanos (ver "Estado").

**Autoriza antes de mirar los usos**: al revés, la respuesta le contaría a un extraño —o a quien
intenta borrar una semilla— si ese registro tiene datos cargados.

⚠️ **Esto cambia la regla de la sección "Cuándo bloquear el borrado"** (Enfermedades): ahí las
FK que son metadato (`medico_id`, `centro_id`) se dejaban ir con `nullOnDelete`. Desde la pantalla
**ya no se dejan ir**: frenan el borrado. Las FK siguen con `nullOnDelete` en la base como última
red, pero la app no llega a usarla.

### Solapas por ficha compartida en cada catálogo (decisión del usuario)

Los catálogos son de la cuenta, así que a quien le comparten una ficha la historia le muestra
"Dra. López" en los estudios pero Médicos le aparece vacía. Cada catálogo tiene solapas: **«Míos»**
—la primera y la elegida por defecto— y una **«De Marta»** por cada ficha compartida
(`SolapasDeCatalogo`, `?ficha=`). La de una ficha muestra, con «Copiar» a la lista propia, **la lista
COMPLETA de quien comparte esa ficha**, en los seis catálogos (médicos, centros, farmacias,
medicamentos, vacunas y variables). **Un cuidador la edita; un lector solo la mira** (ver abajo).

- Se probó primero "solo lo que usa la ficha" (sacado de los `usos()`), y dejaba afuera al médico o al
  medicamento cargado y todavía sin usar: el usuario eligió compartir las listas enteras.
  `CatalogoDeLaFicha` quedó en una sola regla: el catálogo del **propietario** de esa ficha (el pivote
  `paciente_usuario`), nunca el de un extraño ni el propio de quien mira.
- ⚠️ **Compartir una ficha comparte esas listas**, incluidos los contactos de otros familiares del
  dueño. El panel de invitar lo avisa. Para una ficha que ya estaba compartida pasa desde el deploy,
  sin que el dueño vuelva a aprobar nada.
- `CatalogoPolicy::view()` suma "es del dueño de una ficha que ve": es lo que habilita «Copiar».
- **El cuidador edita la lista del dueño, pero no borra nada de ella** (decisión del usuario):
  `CatalogoPolicy::update()` suma `CatalogoDeLaFicha::dueniosQueCuida()`, y `delete()` sigue siendo
  solo lo propio. Corregir un teléfono se deshace; sacar algo de la lista de otro no. Subir o borrar
  el prospecto de un medicamento es editarlo, así que también lo puede hacer.
- ⚠️ **Al editar lo del dueño, la validación mira la lista del dueño**, no la de quien edita
  (`CatalogoDeLaRuta::duenioDelCatalogo()` en los seis FormRequest). Con `auth()->id()` fijo,
  renombrar un médico del dueño a un nombre que el dueño ya tenía pasaba la validación y lo frenaba
  el UNIQUE con un 500. Lo mismo los médicos de un centro: se le vinculan los de **su** catálogo, y
  la pantalla filtra `medicosDisponibles` por `usuarioId` con ese criterio.
- `soloLectura` y `propio` los agrega `CatalogoBaseController::index()` a cada fila, así ninguna
  pantalla los calcula por su cuenta: «Editar» si no es de solo lectura, «Eliminar» si es propio,
  «Copiar» si no es propio.
- Contactos y los destinatarios de un envío suman lo mismo (`visiblesConFichas()`) para médicos,
  centros y farmacias; en Contactos sin enlace para editar.
- ⚠️ **Los formularios de la ficha también** (`CatalogoDeLaFicha::elegibles()` y
  `elegiblesPorColumna()`): el médico de una enfermedad, el medicamento de un tratamiento, la variable
  de una medición… ofrecen lo propio, las semillas, lo que la ficha ya usa **y la lista del dueño de
  ESA ficha**. Faltaba, y el síntoma en producción fue un cuidador que abría «Médico» en Enfermedades
  y solo encontraba «Sin especificar». Son 15 listas y sus 16 validaciones, con el mismo criterio a
  las dos puntas. En una ficha propia no se cuela la lista de quien me compartió otra: es el dueño de
  esta ficha, no de todas las que veo (`CatalogoDelDuenioEnFormulariosTest`).

### Farmacias: el sexto, también sin decisiones nuevas

Dirección, teléfono, WhatsApp, correo, web, horarios y notas, todo cifrado. Comparte con Centros la
validación y la limpieza de esos datos (`ValidaDatosDeContacto`: la web sin `https://`, el correo en
minúsculas) y el enlace de WhatsApp (`App\Support\Whatsapp::enlace()`, con el 549 delante): eran
de Centro y se sacaron de ahí al aparecer el segundo que los necesitaba. En la tarjeta van como
botones con texto: Llamar, WhatsApp, Correo y Web.

### Medicamentos y vacunas: el tercero y el cuarto, sin decisiones nuevas

Copiados del patrón sin tocar nada de lo anterior — es justo lo que el patrón prometía.

- **`medicamentos` pisa `columnaNombre()`** por `nombre_comercial`: es lo que trae la caja,
  no la droga, y de esa columna dependen el orden del listado, el índice ciego y el mensaje
  de "ya existe uno así" (ver más arriba, "si el nombre no se llama `nombre`").
- **`medicamentos` es el primer catálogo que suma `TieneAdjuntos`**: el prospecto es un
  adjunto tipo `Prospecto` colgado del medicamento. La autorización **no necesitó ni una
  línea nueva** — es exactamente lo que la refactorización de `AdjuntoPolicy` (ver sección
  Adjuntos) estaba anticipando: subir el prospecto pide `update` sobre el medicamento, y
  `CatalogoPolicy::update()` ya negaba una semilla desde antes de que existiera esta pantalla.
  Sale gratis, también, que una semilla no admita prospecto propio.
- Subirlo y borrarlo **no viven en `MedicamentoController`**: son `AdjuntoController`
  (`storeParaMedicamento` y el `destroy` genérico), el mismo camino que usa una cobertura
  para su credencial. El controlador del catálogo solo serializa el prospecto para el
  listado.
- ⚠️ **Sumé un hook nuevo a `CatalogoBaseController`: `conEager()`.** Mismo patrón que
  `propsExtra()` -vacío por defecto, lo pisa quien lo necesita-, pero para relaciones: sin
  él, `$registro->adjuntosDe(...)` dispara una consulta por cada medicamento del listado.
  "Todo listado con eager loading explícito" no es una regla que valga solo para el dominio
  clínico.
- **`vacunas` NO lleva `TieneAdjuntos`.** El comprobante de una dosis aplicada no cuelga de
  acá: cuelga de `aplicaciones_vacuna` (Etapa 11), que es el registro clínico real. La
  vacuna del catálogo es solo el nombre, compartido entre dosis y pacientes — colgarle un
  archivo sería mezclar el nombre genérico con el papel de una dosis puntual.
- Las claves que viajan al frontend para columnas que **coinciden con el nombre de la
  columna en la base** van en snake_case (`nombre_comercial`, `para_que_sirve`), igual que
  `fecha_nacimiento` o `grupo_sanguineo` en `pacientes`. Solo lo derivado va en camelCase
  (`esSemilla`, `tipoEtiqueta`). Mezclar los dos estilos en la misma respuesta por prolijidad
  visual rompe esa convención sin necesidad.

### `CatalogosSeeder`: la idempotencia la garantiza el código, no la base

Carga las semillas compartidas de medicamentos y vacunas, y corre **en producción**:

```bash
php artisan db:seed --class="Database\Seeders\CatalogosSeeder"
```

- **Solo medicamentos y vacunas.** Ni médicos ni centros llevan semilla: nadie publica una
  lista de médicos o de consultorios compartida entre usuarios (ver el comentario de la
  migración de `medicos`). Cuando `tipos_medicion` (Etapa 6) necesite las suyas, es un método
  más acá, no un seeder aparte.
- ⚠️ **El `UNIQUE(usuario_id, nombre_hash)` no protege entre semillas**, como ya avisaba la
  sección de arriba: MySQL admite cualquier cantidad de filas con `usuario_id` NULL en un
  índice único. Correr el seeder dos veces sin este cuidado duplicaría las quince entradas de
  medicamentos y las diecisiete de vacunas en la segunda pasada, sin que la base se queje.
  Por eso `CatalogosSeeder` chequea **antes de crear** —por el índice ciego, igual que
  `CatalogoBaseController::duplicarRegistro()`—, y no confía en un `firstOrCreate` ni en
  capturar la excepción del UNIQUE: sobre una columna cifrada, un `firstOrCreate` compararía
  ciphertexts distintos entre sí y jamás encontraría la fila existente.
- Verificado contra MySQL real, no solo con el test: correr el comando dos veces seguidas dejó
  la misma cantidad de filas las dos veces.
- Una semilla y un registro propio pueden compartir nombre sin problema: el UNIQUE está
  acotado por `usuario_id`, y NULL contra un id real nunca choca.

## Seguimiento de variables

Peso, presión, glucemia. Dos tablas: **`tipos_medicion` es un catálogo** (el quinto, del
usuario, con semillas) y **`mediciones` es dominio clínico** (del paciente, por el pivote).
La separación no es cosmética: el "qué se mide" lo define una persona para toda la familia,
y el "cuánto dio" pertenece a un paciente concreto.

### El caso que define el esquema: dos números

La presión son 120/80, así que hay `valor_secundario` en la medición y `*_secundario` en el
tipo. Tres decisiones que se siguen de eso:

- **Un tipo tiene dos valores si y solo si declara `etiqueta_secundaria`.** Lo decide la
  etiqueta y no la unidad, porque la etiqueta es lo que el formulario necesita para rotular
  el segundo campo —sin "Diastólica" escrito no hay forma honesta de pedirlo— y porque la
  unidad secundaria suele estar vacía: en presión las dos son mmHg. `unidad_secundaria` cae
  en la principal cuando no se declara.
- **`etiqueta_principal` no estaba en el plan y se sumó.** Con solo la del segundo, el
  formulario pide "Valor" y "Diastólica": la asimetría que confunde. Con las dos, pide
  "Sistólica" y "Diastólica".
- **El segundo valor es obligatorio o prohibido, nunca opcional.** Una presión sin
  diastólica no es media presión, es un dato ilegible; y un peso con un segundo número es un
  fantasma que nadie sabe después qué significaba. Lo valida `MedicionGuardarRequest` mirando
  el tipo elegido, y la pantalla muestra u oculta el campo con el mismo criterio.

### Los rangos de referencia no son un semáforo

`min_normal`/`max_normal` (y sus pares secundarios, que tampoco estaban en el plan: si hay
dos valores tiene que haber dos rangos, o el gráfico del 6.3 dibuja la banda equivocada justo
en el tipo que motivó todo).

Se muestran **al lado del valor, como en un análisis de laboratorio**. Ninguna pantalla pinta
un número de otro color ni dice si está "mal" — es la regla 1 (_el sistema registra, no
aconseja_). Quedan **en claro**: no son el dato clínico de nadie, son una propiedad del tipo,
que encima puede ser una semilla compartida por todos.

### ⚠️ El valor está cifrado, así que es un STRING

No existe un cast `encrypted:float`: lo que sale del modelo es el texto tal cual se guardó.
Eso convierte en trampa cualquier cuenta directa, y ninguna de las tres falla —devuelven algo,
y está mal—:

```php
$mediciones->sortBy('valor')   // ordena como texto: "100" < "9"
$mediciones->max('valor')      // el máximo alfabético
$a->valor > $b->valor          // comparación de strings
```

El número se pide siempre por `valorNumerico()` / `valorSecundarioNumerico()`. El listado
manda las dos formas: `valor` (float, para el gráfico) y `valorVisible` (ya formateado con
los decimales del tipo y coma decimal).

### ⚠️ La coma decimal: lo que escribe de verdad un teclado en español

Acá se escribe "72,5", y un teclado numérico de celular en español ofrece la coma. Sin
normalizar pasa una de dos, las dos malas: `numeric` rechaza el valor —y la persona ve "debe
ser un número" mirando un número válido para ella— o un `(float)` lo convierte en **72.0** y
el peso pierde los gramos sin avisar.

Lo corrige el trait `NormalizaDecimales` en `prepareForValidation()`, **antes** de que la
regla `numeric` mire el valor. Lo usan las mediciones y los rangos del catálogo, y va a
hacer falta otra vez en resultados de estudios (Etapa 9) y en graduaciones (Etapa 10).

Del lado de la pantalla, los valores van con **`inputmode="decimal"` y `type="text"`, nunca
`type="number"`**: un `type="number"` con coma en un navegador es-AR entrega un valor
**vacío** al enviar, porque considera el campo inválido y no expone lo tipeado.

### Una ficha compartida comparte su vocabulario

Un tipo se puede elegir si esta persona lo ve —propio o semilla— **o si esta ficha ya lo
viene usando**. La segunda mitad no es un agregado: los catálogos son del usuario, y una ficha
la escriben varios. Sin ella, un cuidador no podría sumar un peso a la serie que arrancó el
dueño —el tipo es del dueño, no suyo— y terminaría creando un "Peso" propio: la misma variable
partida en dos, que es justo lo que el catálogo por usuario venía a evitar.

- ~~No expone nada nuevo: el resto del catálogo del dueño sigue siendo suyo.~~ Superado por la
  decisión de compartir la lista completa del dueño (ver "Solapas por ficha compartida"): el
  formulario ofrece también sus variables sin usar. Lo de un extraño sigue afuera, y un test lo fija.
- El formulario y la validación usan el **mismo** criterio. Si el `select` ofreciera algo que
  la validación rechaza, el error aparecería recién al guardar.
- ~~Si el dueño creó un tipo propio y todavía no lo usó, el cuidador no puede elegirlo.~~ Resuelto:
  los formularios de la ficha ofrecen también la lista completa del dueño (ver "Solapas por ficha
  compartida").

### Otras decisiones que no son obvias

- **`fecha` es `datetime`, no `date`**: en la mitad de las variables la hora _es_ el dato
  —una presión de la mañana y una de la noche no son comparables, una glucemia en ayunas
  tampoco—. Queda en claro, como todas las fechas: es por donde ordena el listado y va a
  paginar el gráfico.
- **No se puede cargar una medición futura**, con cinco minutos de gracia para el reloj del
  dispositivo: es el registro de algo que ya pasó, pero rechazar "ahora" por dos segundos de
  diferencia sería incomprensible.
- **`tipo_medicion_id` va con `restrictOnDelete`**, que es la última línea: `cascade` se
  llevaría doscientas mediciones por borrar un tipo, y `nullOnDelete` dejaría doscientos
  números sin unidad ni nombre —peor que borrarlos, porque parecen datos—. Antes que la base,
  lo frena `TipoMedicionController::destroy` con un mensaje que explica la salida real
  (editar el tipo).
- **`Medicion::tipo()` va con `withTrashed()`.** Un tipo cuyas mediciones están todas en la
  papelera sí se puede borrar; si después alguna se restaura, sin esto la relación devolvería
  `null` y la fila aparecería como un número sin nombre ni unidad.
- **Autorizar va antes de validar.** `MedicionGuardarRequest::authorize()` existe para eso: sin
  él, a alguien sin permiso le contesta primero la validación ("Elegí una variable de tu
  lista") en vez de un 403, y de paso le confirma que la ficha existe. Lo mismo en
  `TipoMedicionController::destroy`, que autoriza antes de mirar si el tipo tiene datos.
- **Las mediciones son pantalla propia y no un panel** del paciente: crecen con el tiempo y en
  el 6.3 suman su gráfico, que no entra en un sheet. Van por `/pacientes/{paciente}/mediciones`
  y no por "paciente activo": confundirse de ficha acá es cargarle el peso de un familiar a
  otro.

### `GraficoEvolucion.vue`: tres reglas que después se copian tres veces

Lo reusan los resultados de estudios (Etapa 9) y la graduación ocular (Etapa 10), así que
estas tres son del patrón y no de este componente:

1. **El eje Y NO arranca en cero.** Una presión que va de 12 a 14 se ve como una línea plana
   en una escala de 0 a 14, y esos dos puntos son justamente el dato. La escala se ajusta a
   los valores con un respiro del 12%; cuando todos son iguales —o hay uno solo— el recorrido
   es cero y hay que inventar uno, o la línea queda pegada al borde.
2. **El rango de referencia va como banda de fondo**, nunca como línea de corte ni como color
   de alarma sobre los puntos. Es información del mismo tipo que el rango impreso al costado
   de un análisis (regla 1).
3. **El gráfico nunca es la única fuente.** Debajo va siempre la lista con fechas y valores:
   un `<canvas>` no lo lee un lector de pantalla, y dos tomas del mismo día quedan una encima
   de la otra. El contenedor lleva `role="img"` con un resumen en `aria-label`.

Detalles que cuestan de encontrar después:

- **Con una sola medición no se dibuja nada**: una línea de un punto no es una evolución.
- **El eje X es `linear` con la fecha en milisegundos, no una escala de tiempo.** La de tiempo
  necesita un adaptador de fechas —otra dependencia— y acá alcanza con formatear la marca. Y
  respeta la separación real entre tomas, que una escala de categorías aplanaría: diez tomas
  de una semana y una de hace un año se verían igual de separadas.
- Las etiquetas del eje se formatean con `Intl` y la **zona de la cuenta**, la misma con la
  que el servidor armó las fechas de la lista. Con la del navegador, las dos no coincidirían.
- **Chart.js mide sus fuentes en px**, así que no hereda el `font-size` de la raíz como todo
  lo demás (Tailwind mide en rem). El componente lo lee y escala sus fuentes, o quien eligió
  "Muy grande" tendría la app entera escalada y los números del eje chiquitos.
- La banda es un **plugin de doce líneas** dibujando un rectángulo, no otra dependencia.
- Los colores salen de las variables CSS y se vuelven a leer si cambia el tema: la
  preferencia "según el sistema" puede cambiar sola mientras el gráfico está en pantalla.

### Las semillas de variables, y por qué el IMC necesita una columna

`CatalogosSeeder` siembra siete: peso, altura, presión, glucemia, temperatura, saturación y
pulso. Con eso la app sirve sin que nadie configure nada, y la pantalla de Variables queda
para el caso raro.

**El IMC se deriva, no se guarda** (regla 4): sale del último peso y la última altura en cada
request. Se muestra el número y de dónde salió, **sin ninguna categoría** —decir "sobrepeso"
sería interpretar, y eso es del médico—.

⚠️ Para eso hay que saber **cuál** de las variables es el peso, y por el nombre no se puede:
está cifrado —no hay `where nombre = 'Peso'`— y además lo puede editar la persona. Buscarlo
por su índice ciego andaría hasta que alguien renombre "Peso" a "Peso corporal", y ahí el IMC
desaparecería sin explicación. De ahí sale `tipos_medicion.clave`: una etiqueta del sistema,
en claro, que **solo escribe el seeder** (no es fillable, y por eso el seeder guarda con
`forceFill`). Una variable creada a mano queda en `null` y el código no la reconoce, que es lo
correcto; y al duplicar una semilla la copia se la lleva, así que el IMC sigue andando para
quien se armó su propia copia de "Peso".

### `CatalogoVisible`, o el mismo OR por tercera vez

La condición "lo mío más las semillas" ya hacía falta en tres lugares —el listado de un
catálogo, qué médicos puede vincular un centro, qué tipo puede elegir una medición—, y
escribirla mal **no da error, devuelve de más**. Vive en `App\Support\CatalogoVisible` y
devuelve una clausura que entra en un solo `where()`, así no hay forma de encadenarla suelta.
Sirve igual para un builder de Eloquent y para el crudo de `Rule::exists()`.

⚠️ En `Rule::exists()` hay que agregar **`whereNull('deleted_at')` a mano**: esa regla va
contra la tabla cruda y no filtra soft deletes como Eloquent.

## Enfermedades, bitácora y alergias

Tres tablas y **una sola pantalla** por paciente
(`/pacientes/{paciente}/enfermedades`): son pocas filas cada una, se consultan juntas, y a la
ficha del paciente ya se le colgaban cuatro botones. Ni la bitácora ni las alergias tienen
`index` propio —viajan como prop—, el mismo patrón que las coberturas.

**Las alergias van arriba**, aunque sean menos: es lo que alguien busca apurado.

### ⚠️ En la bitácora NO van números medibles

Tentaba darle `valor` y `unidad` a `registros_enfermedad` para poder anotar "hoy 140/90" sin
salir de la ficha, y sería un error: el mismo dato viviría en dos tablas y **la curva de
presión saldría partida según dónde se lo cargó ese día**.

Los números van a `mediciones`, que apunta a la enfermedad por `enfermedad_id`. Así la ficha
de la enfermedad muestra su propia curva sin duplicar nada, y el promedio es el mismo se lo
mire desde donde se lo mire —lo arma el mismo `SeriesDeMediciones` que la pantalla de
mediciones—.

- **`mediciones.enfermedad_id` tiene que ser del MISMO paciente**, y lo valida el FormRequest.
  Sin esa condición, un id de otra ficha vincularía una presión ajena a una enfermedad de acá:
  la curva mostraría valores de otra persona y nada lo delataría en pantalla.
- **Borrar la enfermedad no borra las mediciones** (`nullOnDelete`): el peso de ese día sigue
  siendo el peso de ese día. Lo que se pierde es el vínculo.
- **Borrar la enfermedad SÍ se lleva su bitácora** (`cascadeOnDelete`): una anotación no
  existe sin su enfermedad.
- La bitácora **no se edita**, solo se agrega y se borra. Corregir el pasado en silencio es
  justo lo que no quiere una historia clínica.

### Cuándo bloquear el borrado de un catálogo y cuándo dejarlo ir

> ⚠️ **Superado:** desde que se decidió que un catálogo usado no se borra (ver "Borrar un
> catálogo" en la sección Catálogos), **toda** referencia frena el borrado desde la pantalla,
> también las de metadato. Lo de abajo sigue valiendo para elegir el `onDelete` de una FK nueva
> en la migración —que es la red de la base—, no para decidir si la pantalla deja borrar.

Es la segunda FK del proyecto que apunta a un catálogo, y va distinto que la primera. La regla
que queda, para las que vengan:

> **Bloquear el borrado cuando la referencia es imprescindible para leer el registro; dejarla
> ir cuando es metadato.**

| FK                            | Qué pasa si falta                        | Decisión                                     |
| ----------------------------- | ---------------------------------------- | -------------------------------------------- |
| `mediciones.tipo_medicion_id` | Un número sin unidad ni nombre: ilegible | `restrictOnDelete` + el controlador lo frena |
| `enfermedades.medico_id`      | Una enfermedad sin médico: se lee igual  | `nullOnDelete`, sobrevive sin él             |

Para el caso normal —un **soft delete** del catálogo— ninguna de las dos alcanza: la fila
sigue existiendo y la FK no se entera. Eso lo cubre el `withTrashed()` de la relación, igual
que en `Medicion::tipo()`.

### El resto de las decisiones

- **`estado` tiene tres casos y no dos.** "Crónica" es algo que la gente dice y que no es ni
  activa-que-va-a-terminar ni resuelta: una diabetes no se cura ni se está esperando que se
  cure. Separarla deja que la pantalla muestre primero lo vigente sin que una hipertensión de
  hace diez años aparezca como un cuadro reciente. `estaVigente()` es lo que agrupa.
- **`alergias.sustancia` lleva índice ciego y UNIQUE por paciente**; `enfermedades.nombre`
  **no**. Dos neumonías en años distintos son dos enfermedades, no una cargada dos veces; dos
  "Penicilina" con severidades distintas no dejarían saber cuál vale.
- **Una alergia se borra de verdad**, sin papelera: por el UNIQUE de arriba, una "Penicilina" en
  la papelera trababa volver a cargarla con un 500 (ver "Borrar borra" en Cobertura médica).
- **`RegistroEnfermedad` es el primer registro clínico que llega a su paciente en DOS pasos**
  —sube por `enfermedad` y recién ahí lo encuentra—. Es exactamente para lo que
  `PerteneceAPaciente` pide un método y no una relación: con un `BelongsTo` obligatorio, esto
  no podría cumplirlo.
- **Anotar en la bitácora pide `update` sobre la enfermedad**, no un permiso propio: misma
  regla que los adjuntos con su dueño.
- La severidad de una alergia **se muestra como texto, nunca como un semáforo de colores**: es
  lo que cargó la persona, no un juicio del sistema (regla 1).

### `FechaNoFutura`: la trampa de `hoyCalendario()`, envuelta

Las dos fechas de esta etapa son de **calendario** (`date`), no instantes. Validar "no
futura" comparando contra `hoy()` —que es la medianoche local expresada en UTC— corre la
comparación tres horas y, **entre las 21:00 y la medianoche argentina, rechaza el día de hoy
por futuro**. No da ningún síntoma hasta que alguien carga algo de noche.

Por eso la comparación vive en una regla y no repetida en cada FormRequest. Para un
`datetime` la regla es otra —hace falta la zona y un margen para el reloj del dispositivo—: eso
sigue en `MedicionGuardarRequest`.

## Órdenes de estudio

El papel que da el médico **antes**; el estudio es el resultado de después (Etapa 9.2). Que
sean dos tablas y no dos estados de una es la decisión que sostiene la etapa entera:

> Una orden existe desde que el médico la firma y **puede no convertirse nunca** en un
> estudio: se vence, cambia la indicación, uno no va.

Modelarla como un `estudios` con los campos de resultado vacíos obligaría a que media tabla
fuera nullable y, peor, dejaría la pantalla de "pendientes de hacer" apoyada en _"estudios
donde falta casi todo"_ — una definición que se rompe sola en cuanto alguien cargue un
estudio incompleto por otro motivo.

La pantalla contesta **una sola pregunta: qué me falta hacerme.** Por eso lo pendiente va
arriba y separado, y por eso el orden es `estado` primero y `fecha` después: una orden hecha
la semana pasada no puede tapar una pendiente de hace un mes.

### ⚠️ `estado` y el estudio NO son la misma cosa

Cuando el paso 9.2 sume `estudio_id`, la regla es **de una sola dirección**:

> Vincular un estudio implica `Hecha`; estar `Hecha` **no** implica que haya un estudio
> cargado.

No es un detalle: uno se hace el análisis y tarda semanas en subir el PDF, o no lo sube
nunca. Si "hecha" se dedujera de `estudio_id`, todas esas órdenes seguirían apareciendo como
pendientes y la pantalla que justifica la tabla entera diría cualquier cosa.

`estudio_id` **no se creó en 9.1 a propósito**: `estudios` todavía no existe, así que la
columna quedaría sin FK, sin validación y sin nada que la escriba. Es el mismo criterio que
con `mediciones.enfermedad_id`, que llegó recién en la Etapa 7 y no costó ningún backfill.

### `TieneArchivos`: el cuarto dueño obligó a dejar de copiar

`ordenes_estudio` es el **primer registro clínico con archivos propios** —hasta acá los
adjuntos colgaban del paciente, de una cobertura o de un catálogo—, y con eso el cuerpo de la
subida pasaba a estar copiado cuatro veces en `AdjuntoController`.

- `App\Contracts\TieneArchivos` declara qué es "algo que tiene archivos"; la implementación
  sigue en el trait `TieneAdjuntos`. Mismo reparto que `EsCatalogo`/`DeCatalogo` y que
  `PerteneceAPaciente`.
- **Cada dueño conserva su método con su type-hint concreto** (`storeParaOrden`,
  `storeParaCobertura`…): hace falta para el route-model binding, igual que en los catálogos.
  Lo que quedó una sola vez es el cuerpo, en `guardarEn()`.
- **El prefijo del disco lo declara el modelo** (`carpetaDeArchivos()`, por defecto
  `<tabla>/<id>`) y no lo arma el controlador: era un string repetido cuatro veces, y dos
  dueños escribiendo en la misma carpeta por un copiar-pegar no da ningún error.
  ⚠️ Los tres prefijos que ya existían coinciden con ese default, así que el refactor **no
  movió ningún archivo guardado** — hay un test que lo fija.

## Tratamientos

Qué medicamento toma un paciente, con qué dosis y por qué. `medicamento_id` es la **tercera**
FK a un catálogo y sigue la misma regla que ya quedó escrita en la sección de Enfermedades:

> Bloquear el borrado cuando la referencia es imprescindible para leer el registro; dejarla
> ir cuando es metadato.

Un tratamiento sin su medicamento es "500mg cada 8 horas" de nada: imprescindible, así que
va con `restrictOnDelete`, y la pantalla lo frena antes con un mensaje (hoy con el freno común a
los cinco catálogos, `CatalogoBaseController::eliminar()`).
`medico_id` y `enfermedad_id` son metadato: `nullOnDelete` en la base, aunque desde la pantalla un
médico que figura en un tratamiento tampoco se puede borrar.

- **`activo` es un booleano, no un enum de estados.** Con dos estados reales -lo toma o no lo
  toma- un enum sería una capa sin necesidad. Sigue el mismo patrón del checkbox `"on"` que
  ya tiene `coberturas.activa`: se normaliza en `prepareForValidation()`.
- **`inicio` NO tiene `FechaNoFutura`.** Al revés que una fecha de diagnóstico, un tratamiento
  se puede cargar para empezar mañana -el médico lo indicó para después de terminar otro-.
  Solo se valida `fin >= inicio`.
- El medicamento, el médico y la enfermedad siguen el mismo criterio de "propio o semilla, o
  ya usado en esta ficha" que enfermedades y mediciones (ver `CatalogoVisible`).

### `misalud:cerrar-tratamientos-vencidos`: el primer comando del scheduler

Corre una vez al día (`bootstrap/app.php`, `->withSchedule()`) y marca `activo = false` en
todo tratamiento activo cuya `fin` ya pasó.

⚠️ **Compara contra el día de hoy en UTC, no contra el de cada usuario**, y es la única
excepción consciente a la regla de zona horaria del resto de la app. `User::hoyCalendario()`
existe justo para esto, pero acá no hay un usuario: es un proceso de fondo para toda la base,
y un paciente puede tener varios usuarios con distinta zona por el pivote. La imprecisión que
queda -hasta unas horas cerca de la medianoche de cada zona- no tiene el costo que tiene en
una validación en vivo: ahí un rechazo equivocado le arruina la carga a una persona; acá, en
el peor caso, un tratamiento queda "activo" un día de más y el comando lo corrige solo al
otro día. `activo` es informativo, no una condición de autorización ni un dato que se pierda.

- Nunca pone `activo` en `true`: reactivar un tratamiento sigue siendo una acción manual de
  quien lo edita.
- Escribe con un `update()` masivo, no cargando cada modelo: no hace falta recalcular ningún
  índice ciego -`activo` y `fin` no están cifrados- y son potencialmente muchas filas.
- En producción lo dispara el cron de hPanel con `schedule:run` cada minuto (ver
  `deploy-hostinger`); acá solo se declara qué correr y cuándo.
- ⚠️ **Todas las tareas van con `call()` + `Artisan::call()`, no con `command()`.** `command()`
  lanza otro PHP con `proc_open`, y el hosting compartido rechaza ese lanzamiento cada tanto
  (`posix_spawn() failed: Operation not permitted`, el límite de procesos de la cuenta). Medido en
  el log de producción: unas diez veces por día el buzón y varias los avisos, desde siempre. El
  síntoma engaña: el log dice que **el comando** falló, pero no llegó a arrancar. El buzón nunca
  había dado un error propio. Una tarea diaria que caía ahí se salteaba el día entero (cerrar
  vencidos, vaciar la papelera). En el mismo proceso no hay nada que lanzar. Lo fija
  `ProgramacionDeTareasTest`, que también exige un `name()` por tarea: sin él,
  `withoutOverlapping()` no tiene con qué armar el lock.

### Un bug de reactividad que ningún test de Pest podía ver

`tratamientos/Index.vue` separaba activos de inactivos con un `const` calculado una vez en el
`setup()`. Cargar un tratamiento redirige a la **misma URL**, así que Inertia reutiliza la
instancia del componente en vez de remontarla: `props.tratamientos` cambiaba, pero el `const`
quedaba congelado con el valor de la carga inicial. El tratamiento recién creado no aparecía
hasta un refresh manual de la página.

Apareció recién verificando en Chrome real -los 393 tests de Pest pasaban igual, porque
prueban la respuesta del servidor, no la reactividad del cliente-. Se arregla con
`computed()` en vez de `const`, el mismo patrón que ya usa `enfermedades/Index.vue` para
`vigentes`/`pasadas`. **Vale como regla general**: cualquier pantalla que derive listas de
`props` filtrando o agrupando, y que pueda recibir un `redirect` a su propia URL, tiene que
usar `computed()`. Un `const` es seguro solo si la pantalla nunca se revisita a sí misma.

## Estudios y resultados

Lo que se hizo, después de la orden (Etapa 9.2), con sus parámetros (9.3) anidados en la
misma pantalla —mismo patrón que la bitácora de una enfermedad, sin `index` propio— y la
evolución de cada parámetro a través de varios estudios (9.4), reusando `GraficoEvolucion.vue`.

### El circuito orden → estudio, cerrado

`ordenes_estudio.estudio_id` **no se creó en el paso 9.1 a propósito**: `estudios` todavía no
existía. Llega recién acá, con la regla de una sola dirección ya documentada en la Etapa 9.1
puesta en práctica:

- **Vincular una orden al crear un estudio la marca `Hecha`.** Es lo único que hace
  `EstudioController::store()` además de crear el registro: si viene `orden_estudio_id`,
  busca esa orden y la actualiza.
- **Solo al crear**, no al editar: re-vincular una orden después es un caso raro que no valía
  la complejidad de manejar (regla del proyecto: no diseñar para lo hipotético).
- ⚠️ **`estudio_id` en `OrdenEstudio` NO es fillable** —no lo escribe ningún formulario de la
  orden—, así que vincularla usa `setAttribute()` + `save()`, igual que `usuario_id` en
  `CatalogoBaseController`. La primera versión de este código usaba `update(['estudio_id' =>
...])`, que en silencio **ignora** los campos no fillable: la orden se hubiera quedado sin
  vincular sin que nada avisara. Lo encontró la lectura del propio código, no un test —pero
  hay un test que lo fija igual.
- **Borrar el estudio no revierte el estado de la orden.** Es la relación de una sola
  dirección funcionando en los dos sentidos: `nullOnDelete` en la FK deja la orden sin
  vínculo, pero sigue `Hecha` -esa persona **se hizo** el estudio, borrar el registro después
  no deshace el hecho-.

### El quinto dueño de archivos: nada que decidir de nuevo

`Estudio` implementa `TieneArchivos` igual que los otros cuatro (paciente, cobertura,
medicamento, orden). `AdjuntoController::guardarEn()` ya estaba armado para esto desde la
Etapa 9.1 — sumar `storeParaEstudio()` fue una función de tres líneas, sin tocar el cuerpo
compartido. Es la prueba de que la refactorización valió la pena: el sexto dueño, cuando
llegue, va a costar lo mismo.

### `resultados_estudio.valor` es texto, como `mediciones.valor`

Un resultado de laboratorio no siempre es un número: "Positivo", "No reactivo", "3+" son
resultados reales. `valor` es texto cifrado, y `ResultadoEstudio::valorNumerico()` devuelve
`null` en vez de forzar un `(float)` que convertiría cualquier texto en `0.0` sin avisar —es
lo que decide qué entra al gráfico de evolución, y ningún resultado no numérico entra.

**A diferencia de la bitácora de una enfermedad, un resultado SÍ se edita.** La bitácora es
una narrativa histórica -corregirla en silencio sería reescribir lo que pasó-; un resultado
es un dato estructurado que alguien puede haber tipeado mal ("900" en vez de "90"), y
corregirlo es exactamente lo que hace falta poder hacer. Por eso `ResultadoEstudioController`
tiene `update()` y `RegistroEnfermedadController` no.

### `parametro_hash` no protege un UNIQUE: agrupa sin descifrar

Es el primer índice ciego del proyecto que no existe por unicidad. Dos estudios pueden repetir
"Glucemia" sin problema -es lo esperable, un control se repite-, así que no hay ningún
`unique()` sobre él. Sirve para otra cosa: **agrupar resultados del mismo parámetro entre
distintos estudios sin descifrar cada fila solo para decidir a qué grupo pertenece**. Con
años de estudios acumulados, comparar un `char(64)` es gratis; descifrar cientos de filas no.
`SeriesDeResultados` agrupa por `parametro_hash` y descifra una sola fila representativa por
grupo, para el nombre visible.

No hay una columna de rango mín/máx estructurada como en `tipos_medicion` -acá solo existe
`rango_referencia`, texto libre ("70 a 110", "< 5", "Negativo")-, así que la banda de
referencia de `GraficoEvolucion` no se dibuja para esta pantalla: `minNormal`/`maxNormal`
viajan en `null`. Partir ese texto en dos números sería adivinar un formato que no está
garantizado.

### ⚠️ El bug que apareció ANTES de mandarlo: fecha de calendario en un gráfico

`estudio.fecha` es una fecha de calendario (`date`, medianoche UTC), no un instante como
`medicion.fecha`. El primer borrador de la evolución pasaba `zona-horaria="null"` al
`GraficoEvolucion` -mismo valor que usa la evolución de mediciones-, y eso es lo que **no**
correspondía acá: sin zona, el navegador formatea la fecha en **su propia zona horaria**, y
medianoche UTC vista desde Argentina (UTC-3) es las 21:00 del día anterior.

Medido en Chrome con la zona del navegador forzada a `America/Argentina/Buenos_Aires`:

```
Intl.DateTimeFormat('es-AR', {day:'2-digit', month:'2-digit'}).format(...)               → "14/1"
Intl.DateTimeFormat('es-AR', {day:'2-digit', month:'2-digit', timeZone:'UTC'}).format(...) → "15/1"
```

Un día completo de diferencia, para prácticamente cualquier usuario de esta app —está pensada
para Argentina—. Se corrigió pasando `zona-horaria="UTC"` **como string literal, no como
binding**: no hay ningún camino en tiempo de ejecución por el que ese valor pueda terminar
siendo otra cosa. Es la misma trampa de `hoy()` contra `hoyCalendario()` de la sección de
Fechas, esta vez del lado del cliente y con un gráfico en vez de una validación.

## Salud ocular

Una receta de anteojos son **dos tablas**: `prescripciones_oculares` es la cabecera —cuándo,
quién, qué tipo de lente— y `graduaciones_oculares` tiene **una fila por ojo**.

> **Una receta tiene SIEMPRE sus dos ojos**, aunque uno no necesite corrección.

No es prolijidad: una fila que falta no se puede interpretar —¿ese ojo está sano, o la carga
quedó a medias?—, y una fila en blanco sí, porque dice "sin datos" (regla 2). Lo sostienen
tres cosas juntas: el `unique(prescripcion_id, ojo)`, la transacción de
`PrescripcionOcularController::store()` y el `configure()` de `PrescripcionOcularFactory`
—que crea los dos ojos igual que el controlador, así ningún test prueba contra una receta que
en producción no puede existir—.

Con ocho columnas por ojo en la cabecera (`esfera_od`, `esfera_oi`, …) serían dieciséis
columnas cifradas y toda validación, pantalla y gráfico repetiría su lógica dos veces con
distinto sufijo. Con dos filas, "la graduación de un ojo" es un objeto: se valida una vez, se
dibuja una vez, y la evolución del paso 10.4 es un `groupBy('ojo')`.

### El único UNIQUE del proyecto que no necesitó índice ciego

`prescripcion_id` y `ojo` están **en claro** —una FK y un enum de dos casos—, así que el
UNIQUE es uno común y corriente. Es la excepción que muestra para qué existen los `*_hash`:
no hace falta ninguno cuando lo que hay que comparar no es contenido clínico.

`graduaciones_oculares` tampoco lleva soft deletes: una graduación no se borra sola, nace y
muere con su receta, y no hay ninguna acción de "borrar un ojo". ⚠️ Como la cascada de MySQL
**no dispara con un soft delete**, dar de baja una receta deja sus dos filas intactas —y es lo
correcto: restaurarla la devuelve completa en vez de con los dos ojos vacíos. Hay un test que
lo fija.

### La validación clínica: se rechaza lo que no puede existir

Es el criterio que ordena `PrescripcionOcularGuardarRequest` entero, y conviene tenerlo
presente antes de agregarle una regla más:

> **Se rechaza lo que no puede existir, nunca lo que es poco común.**

Un `-1,30` de esfera no es una graduación rara: **no se fabrica**, así que es un tipeo, y
atajarlo evita unos anteojos mal hechos. Una receta "para lejos" que además trae una adición
sí es rara, pero **existe** —es el papel que esa persona tiene en la mano— y rechazarla la
dejaría sin poder cargar su propia receta. Eso es opinar sobre el contenido, que es lo que la
regla 1 no hace. Hay un test que fija cada mitad.

| Campo           | Qué se valida                         | Por qué                                                |
| --------------- | ------------------------------------- | ------------------------------------------------------ |
| `esfera`        | ±25, pasos de 0,25                    | Atrapa el tipeo clásico: "125" por "1,25"              |
| `cilindro`      | ±12, pasos de 0,25                    | Ídem; el signo se guarda **tal cual el papel**         |
| `eje`           | entero 0–180, **atado al cilindro**   | Es un meridiano: 20° y 200° son la misma línea         |
| `adicion`       | 0,25 a 4, pasos de 0,25, **positiva** | Una adición es una suma; negativa es un error de signo |
| `dp_monocular`  | 20 a 45 mm                            | Atrapa un "320" por un "32"                            |
| `prisma`/`base` | van juntos o no van                   | Ninguno de los dos se fabrica solo                     |

El plan ponía ±20 para la esfera y ±6 para el cilindro. Se ampliaron a ±25 y ±12: una miopía
alta y un queratocono pasan de ahí **sin ser un error de carga**, y el rango está para atrapar
un tipeo, no para decidir hasta dónde puede ver alguien.

⚠️ **`App\Rules\PasoDeDioptria` cuenta en enteros, no con `fmod()`.** En binario, `0.75` y
`0.25` no son exactos: `fmod(0.75, 0.25)` puede dar `2.7E-17` en vez de `0`, y entonces la
regla rechazaría un valor **válido** —peor que no validar nada—. Pasar a centésimas con
`round()` primero deja la comparación donde sí es exacta. El tope de dos decimales lo pone
`decimal:0,2` al lado, no la regla: sin él, un `1,249999` redondearía a 125 centésimas y
pasaría.

⚠️ **El eje es obligatorio o prohibido, nunca opcional** —la misma forma que el segundo valor
de una medición—, y acá el motivo es más duro: un cilindro sin eje **no se puede fabricar**, y
un eje sin cilindro es un número que dentro de un año nadie sabrá qué significaba. Un cilindro
en `0` cuenta como "sin cilindro": un "0,00 x 180" es una costumbre de escritura, no una
corrección.

**No se cruza `dp_total` contra la suma de las dos monoculares**, a propósito: se miden por
separado y el redondeo a medio milímetro las hace diferir seguido. Cruzarlas rechazaría
recetas correctas.

### ⚠️ El trait `NormalizaDecimales` no sirve para campos anidados

Ese trait hace `merge(['valor' => ...])`, que para `od.esfera` crearía la clave **literal**
`'od.esfera'` —con el punto adentro del nombre— en vez de escribir dentro del array `od`. El
valor original quedaría intacto, la coma sin convertir, y `numeric` rechazaría un "-1,25"
perfectamente válido sin que nada explicara por qué. Por eso
`PrescripcionOcularGuardarRequest::prepareForValidation()` reconstruye entero el array de cada
ojo en vez de usar el trait.

### `DiagramaOjo.vue`: el diagrama orienta, los campos cargan

El SVG **no es una forma de cargar datos**: no recibe foco, no responde a ningún toque y va
con `aria-hidden`. Todo lo que se escribe va en un `<input>` rotulado. En una app para
personas mayores, un dibujo al que hay que acertarle a una zona es lo contrario de lo que
hace falta.

Lo que el dibujo sí hace, y ningún campo puede hacer, es mostrar **el eje como un ángulo**:
"x 90" no le dice nada a nadie, una línea vertical sobre un ojo se entiende sin explicación.
El número va igual al lado —el dibujo agrega, nunca reemplaza—.

- **OD va a la izquierda**, y se cumple por el **orden del DOM**: así vale igual cuando los
  dos ojos quedan uno arriba del otro en el celular. Cada uno lleva su rótulo completo
  —"OD · ojo derecho"—, que es lo que de verdad desambigua: la mayoría de la gente no sabe qué
  es OD, y confundirse acá termina en unos anteojos hechos al revés.
- **Un solo componente para cargar y para leer** (`modo`), porque el rótulo y el lado tienen
  que vivir una sola vez: con dos componentes, el formulario y el listado podrían terminar en
  desacuerdo sobre cuál ojo es cuál.
- **El ojo se dibuja simétrico**, no espejado. Un ojo espejado sugeriría que la escala del eje
  también se espeja, y **no se espeja**: el eje se mide igual para los dos ojos tal como los
  ve quien está enfrente, y de ahí sale que un astigmatismo simétrico se anote 20° en un ojo y
  160° en el otro. Verificado en Chrome: el mismo número da el mismo ángulo en los dos.

### ⚠️ Mezclar `:value` con `v-model` en un mismo componente borra lo tipeado

Es el bug más caro de esta etapa, y **ningún test de Pest podía verlo**.

El eje tiene que ser `v-model` para que el dibujo lo siga en vivo. Los otros siete campos
estaban con `:value`, como el resto de los formularios de la app. En cuanto **un solo** campo
del componente maneja estado propio, cada tecla que se escribe en él vuelve a renderizar el
componente entero y **pisa los `:value` de los hermanos con el valor del prop**.

Medido en Chrome: escribir la esfera, el cilindro y recién después el eje —el orden natural,
el del papel— dejaba los dos primeros **vacíos** al primer tecleo del eje.

```
1. despues de escribir esfera y cilindro : {"esfera":"-2,00","cilindro":"-0,75","eje":""}
2. despues de UNA tecla en el eje        : {"esfera":"","cilindro":"","eje":"9"}
```

Y como esfera y cilindro son opcionales, **la receta se guardaba con el ojo en blanco y un
"Se agregó la receta" en verde**: el peor modo de falla posible, sin ningún síntoma. La regla
que queda: **si un campo de un formulario necesita estado local, todos los de ese componente
lo necesitan.**

⚠️ El estado local se llama `escrito` y no `valores` **a propósito**: `valores` ya es el
nombre del prop, y una constante local con ese nombre lo taparía en el template —el modo
lectura pasaría a leer los campos del formulario en vez de lo guardado, y mostraría "sin
datos" en toda receta—.

### El sexto dueño de archivos, otra vez en tres líneas

`PrescripcionOcular` implementa `TieneArchivos` igual que los otros cinco, y sumarlo fue
`storeParaPrescripcionOcular()` llamando a `guardarEn()`. Es la segunda vez que la
refactorización de la Etapa 9.1 cobra lo que prometía. El papel se sube **aunque los valores
estén cargados**: es el documento que pide la óptica, y es lo que manda si alguna vez no
coinciden.

### La X de cerrar de `Sheet` y `Dialog` medía 20 px

Encontrado verificando esta etapa, pero **estaba en toda la app desde siempre** —lo tenían
todos los sheets y diálogos—. Arreglado en las dos primitivas con el mismo patrón que el
checkbox: la caja visual sigue midiendo 20 px y el área que responde al toque la expande un
pseudo-elemento (`before:size-12`), porque agrandar el ícono se vería mal. Medido después del
arreglo: **59 px efectivos**. `npm run revisar:mobile` sigue en verde en las 36 pantallas.

### ⚠️ Verificar un sheet sin esperar a que termine de entrar mide cualquier cosa

`waitForSelector({ visible: true })` **no espera a que el sheet termine de abrirse**: lo da
por bueno apenas el elemento tiene caja, y para entonces el panel todavía se está deslizando
desde la derecha (`slide-in-from-right`, 500 ms).

Costó un rato: el chequeo de áreas táctiles informaba "Cerrar: 20px" con el arreglo ya puesto
y funcionando. El botón estaba midiéndose en **x=651 con un viewport de 390** —fuera de
pantalla—, así que `elementFromPoint` no encontraba nada y toda área colapsaba a su caja.

El modo de falla es traicionero, y es el mismo de `revisar-mobile.mjs` con la cookie: **los
controles que ya miden 44 px de caja "pasan" igual**, así que el chequeo informa verde
midiendo lo que no quería medir. Hay que esperar a que la posición del panel **se estabilice**
entre dos frames, no a que el selector exista. Misma familia que el `canvas.width > 0` de
`revisar-visor.mjs`.

### La transposición del cilindro: aritmética, no una opinión

El cilindro se escribe en forma negativa o positiva según la óptica, y las dos son
equivalentes. Se guarda **siempre** la que trae el papel —para que la pantalla coincida con
lo que la persona tiene en la mano—, y un botón "Transponer" muestra la otra forma sin tocar
lo guardado:

```
esfera' = esfera + cilindro
cilindro' = -cilindro
eje' = eje + 90 (o -90 si eje ya pasa los 90, para quedar en 0-180)
```

- **Vive en `DiagramaOjo.vue`, no en el backend.** La transposición se calcula con los
  valores crudos que el componente ya recibe (`valores.esfera`, `.cilindro`, `.eje`) —los
  mismos que precargan el formulario de edición—, así que no hace falta ni una consulta más
  ni mandar una segunda copia de cada receta. Es puramente una forma distinta de MOSTRAR: el
  toggle vive en un `Set` local de `ocular/Index.vue` y se pierde al recargar la página, a
  propósito —es una lectura distinta del mismo papel, no una preferencia que alguien necesite
  que persista—.
- **El botón no aparece si no hay nada que transponer.** Sin cilindro, la esfera sola no
  tiene "otra forma", y un botón que no hace nada es peor que ningún botón. ⚠️ `cilindro`
  llega como string (`"0"`, `"-0.50"`, `null`): hay que comparar con `Number(...)`, porque
  `Boolean("0")` es `true` en JavaScript.
- **El diagrama también rota**, no solo el texto: `ejeDibujado` lee del eje transpuesto
  cuando el toggle está activo, así que ver el ángulo cambiar en pantalla es la confirmación
  visual de que las dos formas describen el mismo lente. Verificado en Chrome con un caso
  concreto: `-1,00 -2,00 x 60°` transpuesto da `-3,00 +2,00 x 150°`, con el dibujo girando de
  60° a 150°, y "Volver al papel" devuelve el original byte a byte.
- **Editar siempre muestra lo guardado**, nunca lo transpuesto: el toggle es del `<DiagramaOjo
modo="lectura">` del listado, y el sheet de alta/edición no recibe `transpuesto` —abre
  siempre con el valor tal cual está en la base, que es lo único que tiene sentido corregir.
- `GraduacionOcular::formatearDioptria()` se hizo **estática** para esto: la necesitan tanto
  la instancia (`dioptriaVisible()`) como `PrescripcionOcularController::evolucion()`, que
  arma un resumen sobre varios valores sin tener una fila de la que colgar el cálculo.

### La evolución de la esfera: dos series independientes, no una con secundario

Reusa `GraficoEvolucion.vue` (Etapa 6.3), con la misma decisión de dos series separadas que
ya tomó la evolución de un resultado de estudio —y por el mismo motivo—:

> Un ojo puede no tener corrección mientras el otro sí, y un punto de `GraficoEvolucion` no
> admite un `valor` nulo.

Si se usara el mecanismo de "principal/secundario" que sí usa una presión (sistólica y
diastólica **siempre llegan juntas**, del mismo evento), un ojo sin esfera en una receta
puntual rompería el punto entero. `PrescripcionOcularController::evolucion()` arma OD y OI
por separado, cada uno filtrando sus propios `null` y exigiendo dos o más puntos antes de
existir —misma regla de siempre: una línea de un punto no es una evolución—.

Se grafica **la esfera sola**, no un "poder equivalente" (esfera + cilindro/2). Aunque es una
convención oftalmológica real, es una cuenta que el papel no trae escrita, y el sistema
registra lo que se cargó, no una interpretación de eso (regla 1).

⚠️ **`prescripciones_oculares.fecha` es una fecha de calendario**, la misma trampa que ya
documentó la Etapa 9.4: `zona-horaria="UTC"` va como **string literal**, nunca un binding, o
el navegador corre el día en cualquier zona horaria negativa.

### Un descuido en la factory que hizo pasar un test con el caso equivocado

`PrescripcionOcularFactory::conOjos(od: [...])`, sin pasar `oi:`, deja el ojo izquierdo con
el **default de la factory** —que trae esfera y cilindro no nulos—, no en blanco. Un primer
test de "un ojo sin corrección no rompe la evolución del otro" pasaba con el caso equivocado:
el OI "sin corrección" en realidad tenía una esfera de sobra puesta por el default, y la
evolución devolvía dos series en vez de una. Hay que anular `esfera`/`cilindro`/`eje` a mano
cuando el test necesita un ojo realmente vacío.

## Turnos y recordatorios

Dos tablas con dos naturalezas muy distintas: `turnos` es dominio clínico que carga una
persona, y `recordatorios` es **dato derivado que nadie escribe a mano**.

### `turnos.fecha_hora` es el segundo `datetime` que carga una persona

El primero fue `mediciones.fecha` (paso 6.1), así que corre la misma regla: `aUtc()` al
guardar, `enSuZona()` al mostrar, la conversión vive en el FormRequest
(`TurnoGuardarRequest::fechaHoraEnUtc()`) para que no se pueda olvidar en una acción nueva, y
la precarga del formulario sale del servidor (`ahoraLocal`) y no de `new Date()`.

Lo que **cambia** respecto de una medición, y es la decisión del paso:

> Un turno en el FUTURO es el caso normal. No lleva ninguna validación de rango.

Una medición registra algo que ya pasó y por eso rechaza mañana; un turno se agenda
justamente para mañana, y también se carga hacia atrás para registrar que se fue. Poner una
`FechaNoFutura` por simetría con el resto de las fechas de la app haría imposible usar la
pantalla para lo que existe.

Las tres FK (`medico_id`, `centro_id`, `orden_estudio_id`) son metadato: `nullOnDelete`,
siguiendo la regla de la Etapa 7. `orden_estudio_id` cierra el circuito que la Etapa 9 había
dejado a medias —la orden dice qué hacerse, el turno cuándo, el estudio el resultado— y se
ofrecen **todas** las órdenes de la ficha, no solo las pendientes: un turno de control por un
estudio ya hecho es un caso real.

### La agenda ordena al revés que todo el resto de la app

Los demás listados van de lo más reciente a lo más viejo, porque muestran historia. Una
agenda muestra futuro: lo inminente es lo que importa, y un turno de mañana no puede quedar
debajo de uno de diciembre. Por eso `proximos` va de menor a mayor.

**La separación entre "lo que viene" y "ya pasaron" la hace el servidor**, no un `computed()`
en la pantalla: depende de la hora, y el reloj del navegador puede estar corrido —con él se
correría la mitad de la agenda—.

### `recordatorios`: la idempotencia es el diseño entero

> Los genera un observer. **No hay ninguna ruta que cree ni que borre un recordatorio.**

Lo único que hace una persona es marcarlo hecho (`RecordatorioController` tiene un solo
método, y esa ausencia _es_ la decisión: garantiza que la tabla no pueda entrar en un estado
que ningún origen justifique).

La clave de idempotencia es `origen_type` + `origen_id` + `tipo`, con **UNIQUE en la base**.
Un observer corre en cada guardado de su origen, así que generar el recordatorio tiene que
poder repetirse mil veces; el código lo resuelve buscando antes de crear, y el UNIQUE está
igual para convertir un bug de lógica en un error ruidoso en vez de una bandeja con el mismo
aviso repetido.

⚠️ **`paciente_id` NO entra en el UNIQUE**: el par (origen_type, origen_id) ya determina de
qué paciente es, y sumarlo permitiría dos filas que solo difieren en el paciente para el mismo
origen —justo el estado imposible que hay que prohibir—. Está igual en la tabla,
denormalizado, porque de él cuelga la autorización y porque "los pendientes de esta ficha" no
puede depender de resolver un polimórfico por fila.

**Sin soft deletes**: es dato derivado, se regenera con el próximo guardado del origen. Un
`deleted_at` acá solo lograría que el UNIQUE viera una fila fantasma y bloqueara la
regeneración.

### `GeneradorDeRecordatorios`: las cuatro filas de la tabla de verdad

| Lo que llega                | Lo que hace                          |
| --------------------------- | ------------------------------------ |
| instante `null`             | **Borra** el recordatorio si existía |
| no existe todavía           | Lo crea, `Pendiente`                 |
| existe y la fecha NO cambió | **Nada**, ni un `touch`              |
| existe y la fecha cambió    | La actualiza y lo **reabre**         |

⚠️ **Las dos del medio son el corazón del asunto, y son opuestas a propósito.**

Si la fecha **no** cambió no se toca nada, porque el observer corre también cuando alguien
edita el motivo del turno: resetear el estado ahí haría reaparecer como pendiente un aviso que
la persona ya resolvió, por haber corregido una falta de ortografía.

Si la fecha **sí** cambió se reabre —`estado` a `Pendiente`, `enviado_en` a `null`—, porque el
turno se movió de día: el "ya lo sé" que la persona dio antes era sobre otra fecha, y el mail
que ya salió decía un día que ya no es.

⚠️ La comparación de fechas va **formateada al segundo**, no con `equalTo()` sobre los
objetos: la base guarda segundos, y un microsegundo de diferencia entre el valor recién
calculado y el que volvió de una columna `datetime` haría ver como "cambió" algo que no
cambió, reabriendo el recordatorio de alguien en cada guardado.

### Los observers son finos porque no deciden casi nada

`TipoRecordatorio::horasDeAnticipacion()` declara _cuándo_ avisar (24 h para los dos tipos),
`GeneradorDeRecordatorios` sabe _cómo_ guardarlo, y el observer solo resuelve **cuál es el
instante del evento, o si ya no hay evento del que avisar**.

- **Cancelar un turno y borrarlo terminan en el mismo lugar** —pasar `null`—, que es lo que
  hace que haya una sola regla donde podría haber dos.
- `saved` cubre el alta, la edición **y restaurar** de la papelera (`restore()` llama a
  `save()`); agregar un método `restored` haría correr todo dos veces. Y con soft deletes,
  `deleted` dispara al mandar a la papelera sin pasar por `save()`, así que los dos caminos no
  se pisan.
- Un tratamiento avisa solo si está **activo y con fecha de fin**: sin `fin` no termina nunca
  (es un crónico), e inactivo ya se suspendió antes de llegar al final.

⚠️ **La anticipación es aritmética de instantes, sin zona horaria, y es deliberado.** "24
horas antes" da el mismo instante para todos; la alternativa —"el día anterior a las 9, hora
del usuario"— no tiene respuesta única cuando una ficha la comparten personas en husos
distintos, que es exactamente lo que habilita el pivote `paciente_usuario`. Mismo
razonamiento que `misalud:cerrar-tratamientos-vencidos`.

⚠️ Cuando el origen es una fecha de **calendario** (`tratamientos.fin` es `date`, que Carbon
lee a medianoche UTC), restarle 24 h da la medianoche UTC del día anterior: las 21:00 en
Argentina. Es una hora razonable para recibir "mañana termina tu tratamiento", pero **salió
así por la aritmética y no porque alguien la eligiera**.

⚠️ **Y la misma medianoche, MOSTRADA, corría el día.** El mail pasaba el instante del evento a
la zona de quien lo recibe, y para un `date` eso decía "el 14/10 a las 21:00" de un
tratamiento que terminaba el 15: un día antes y con una hora que nadie cargó. Estuvo así desde
la Etapa 11 y lo encontraron las vacunas aplicadas. Ahora `TipoRecordatorio::esDeCalendario()`
decide cómo se muestra, y `Recordatorio::cuandoEsElEvento()` es la única función que lo
formatea —"15/10/2026" sin zona para un día, "15/10/2026 a las 12:00" en la zona de cada uno
para un instante—, usada por el mail y por la pantalla, que así no se pueden contradecir. Un
tipo nuevo de recordatorio **tiene** que declarar en ese `match` qué es.

⚠️ **`misalud:cerrar-tratamientos-vencidos` no dispara el observer**, porque escribe con un
`update()` masivo. Se dejó así: para cuando el comando cierra un tratamiento su `fin` ya pasó,
así que el recordatorio venció hace rato y el comando horario lo descarta solo. Cargar
cientos de modelos para producir un cambio que no se nota sería peor.

### `Recordatorio` es el primer modelo del dominio que NO cifra nada

Todas sus columnas son metadato del sistema: tipo, fecha, de qué fila salió, en qué estado
está. **El contenido no vive acá** —el motivo del turno, el medicamento del tratamiento están
cifrados en su propia tabla—. Por eso tampoco declara `$builder = ConsultaVigilada::class`: no
hay ninguna columna cifrada sobre la que un `where` pueda mentir. Si algún día necesitara un
texto propio, esa columna iría cifrada y el modelo pasaría a implementar `CifraDatos`.

⚠️ **Y por eso no tiene factory.** Una `RecordatorioFactory` tendría que inventarse un origen,
y el camino corto —crear un `Turno`— choca contra el UNIQUE: el observer de ese turno ya
generó su recordatorio antes de que la factory llegue a insertar el suyo. No es algo para
tapar con un `firstOrCreate`: es la tabla avisando que solo tiene un camino de escritura. En
un test se crea el turno y se deja que el observer trabaje; para forzar un estado que tardaría
en producirse (uno ya enviado) se usa `forceFill()`, que además queda explícito como "esto no
es un camino normal".

### Cuatro estados, porque hay dos historias conviviendo

`EstadoRecordatorio`: lo que hizo el **sistema** (`Pendiente` → `Enviado`, o → `Vencido` si
nadie pudo avisar en tiempo) y lo que hizo la **persona** (cualquiera de esos →
`Completado`). Un `Enviado` sigue abierto _para la persona_: la pantalla muestra los dos
juntos, y lo que `Enviado` evita es mandar el mismo aviso dos veces.

⚠️ **Reabrir un recordatorio ya enviado lo deja en `Enviado`, no en `Pendiente`.** El mail
salió y eso es un hecho del pasado: volverlo a pendiente haría que el comando horario lo
mandara de nuevo, que es justo lo que `enviado_en` existe para evitar.

`EstadoTurno` tiene tres casos y no cuatro: **no hay "ausente"**. Que alguien no haya ido es
información que el sistema no necesita distinguir de un turno cancelado —las dos cosas
significan "no pasó"— y separarlas invitaría a que la pantalla opine sobre por qué (regla 1).
Mismo criterio que `EstadoOrdenEstudio`.

### `misalud:enviar-recordatorios`: el segundo comando del scheduler

Corre **cada hora**, no una vez al día. Un recordatorio vence a cualquier hora —la de su turno
menos la anticipación—, así que un job diario lo mandaría con hasta 24 horas de atraso, que
para un aviso de 24 horas de anticipación es exactamente inútil.

Lleva `withoutOverlapping()`: la transición de estado (`Pendiente` → `Enviado`) ya evita mandar
dos veces, pero dos corridas simultáneas podrían leer la misma fila antes de que ninguna la
marque. Usa el lock de caché y la tabla `cache_locks` existe.

### ⚠️ No se avisa de algo que ya pasó, y el corte NO es una constante

Si el servidor estuvo caído una semana, mandar "tenés un turno" por un turno que ya fue es peor
que no mandar nada: no se puede actuar, y encima hace desconfiar del resto de los avisos.

La tentación era una "ventana de gracia" de N horas. No hace falta, y esto es lo lindo del
modelo: `Recordatorio::instanteDelEvento()` es `fecha + anticipación`, así que **el corte se
deduce** y la condición es literalmente _"¿el evento ya pasó?"_. Sin número mágico, y sin que
cambiar la anticipación de un tipo deje el corte desalineado.

Esos quedan en `Vencido`: no se mandan, pero **tampoco se pierden**, así la pantalla puede
distinguir "no te avisamos" de "te avisamos y no lo resolviste".

`instanteDelEvento()` sirve para otra cosa además: es la inversa exacta de lo que hizo el
generador, así que el mail sabe cuándo es el turno **sin abrir el polimórfico y sin descifrar
nada del origen**.

### Un fallo no se lleva la tanda

El `try`/`catch` va **por destinatario**: un mail rebotado no puede impedir que salgan los
demás ni que se procese el resto de los recordatorios.

⚠️ Un recordatorio se marca `Enviado` si salió **al menos uno** de sus mails, y es una decisión
con filo: si eran dos destinatarios y el segundo falló, esa persona se queda sin aviso. La
alternativa —no marcarlo y reintentar— le mandaría al primero el mismo mail cada hora hasta que
el evento pase, hasta veinticuatro veces. Entre perder un aviso y volverse insoportable gana lo
primero, y el fallo queda en el log con el id del usuario para ir a buscarlo.

⚠️ **Al log no va ningún dato clínico**, ni el nombre del paciente ni la dirección de mail: los
ids alcanzan para encontrar a quién le falló, y un log es un archivo de texto que termina en
cualquier lado. Misma regla que los errores de Socialite.

### A quién se le manda: dos filtros, cada uno con su motivo

- **Solo quien puede editar** (propietario y cuidador). Un `Lector` no puede hacer nada con el
  aviso —no agenda, no cancela, no marca hecho—, así que para él sería solo correo.
- **Solo mails verificados.** Un mail sin verificar es una dirección que nadie probó que sea
  suya, y puede ser un tipeo que apunta a un tercero. La app ya exige verificarlo para entrar;
  mandar un aviso con el nombre de un paciente a una dirección no probada sería el único lugar
  donde eso no se respeta. Si nadie verificó, el aviso queda `Pendiente` y se reintenta —y si
  nunca se verifica, vence solo—.

### El mail: uno por destinatario, sin `ShouldQueue`, y en texto plano

**Sin `ShouldQueue`, a propósito.** Lo dispara un comando del scheduler, que ya corre en
segundo plano: encolarlo no lo haría más asíncrono, solo agregaría un `queue:work` del que
depender. Y en hosting compartido un worker se cae en silencio, así que el modo de falla sería
**quedarse sin avisos sin que nadie se entere** —el peor posible para lo único que esta app
hace por su cuenta—.

**Uno por destinatario, nunca uno con varios `To`.** Dos razones que apuntan al mismo lado: la
hora (cada uno la lee en su propia zona, y un solo mail solo puede traer una) y la privacidad
(varios `To` o `Cc` le muestran a cada uno la dirección de los demás).

**Texto plano y no HTML.** Un aviso de tres líneas no necesita maquetado, se ve bien en
cualquier cliente y no depende de que carguen estilos. Y de paso evita el layout de markdown de
Laravel, que viene en inglés y habría que traducir entero para cumplir la regla de idioma.

### ⚠️ Qué dice el mail y qué no

Un mail sale del sistema **sin cifrar** y queda en el servidor de correo de quien lo reciba,
fuera de todo lo que esta app controla. Así que dice **cuándo**, no **qué**:

| Va en el mail                 | Se queda detrás del login  |
| ----------------------------- | -------------------------- |
| De qué clase es el aviso      | El motivo del turno        |
| El nombre del paciente        | Qué médico, en qué centro  |
| La fecha y la hora del evento | Qué medicamento, qué dosis |

El nombre del paciente sí va, y es la única concesión: sin él, un cuidador que administra tres
fichas recibe un aviso que no puede usar.

⚠️ **El asunto no lleva ningún nombre.** Es la parte más expuesta de un mail: aparece en la
pantalla bloqueada del teléfono, en la vista previa de la bandeja, y es lo que más termina en
los registros de cualquier servidor por el que pase. Por eso vive en
`TipoRecordatorio::asunto()` y no se arma con datos de nadie. Hay un test que lo fija.

Verificado corriendo el comando de verdad contra el mailer de log —no solo con `Mail::fake()`—
y leyendo el mail renderizado: `Content-Type: text/plain`, el motivo aparece **0 veces**, el
nombre del paciente 1, y la hora en la zona de la cuenta.

⚠️ El ensayo en seco (`--seco`) muestra la hora **etiquetada como UTC**: en un ensayo no hay un
destinatario del que tomar la zona. Sin la etiqueta, quien compare esa salida con el mail que
llega creería que se contradicen.

### ⚠️ Un perfil de Chrome propio para los scripts de verificación

`puppeteer.launch()` empezó a fallar con `Failed to launch the browser process: Code: 0` y
stderr vacío —nada que diagnosticar—. Se resolvió pasando un `userDataDir` temporal y único
por proceso. Vale como default para todo script nuevo: no pelea por el lock de un perfil que
otro proceso tenga abierto, y **no toca el Chrome del usuario**.

## Vacunas aplicadas

`aplicaciones_vacuna` es el carnet: cada fila es una dosis que se aplicó un paciente. El
catálogo `vacunas` sigue siendo solo el nombre; el comprobante cuelga de la dosis (octavo dueño
de archivos, sin tocar autorización) y se puede mandar por mail como cualquier documento de la
ficha. La pantalla es `/pacientes/{paciente}/vacunas`, **agrupada por vacuna**: la pregunta que
se le hace a un carnet es "¿cuántas dosis de esta tengo y cuándo toca la próxima?".

- **`vacuna_id` con `restrictOnDelete`** y declarado en `VacunaController::usos()`: una dosis
  "de algo" no se lee. `centro_id` es metadato: `nullOnDelete`, y también figura en los usos
  del centro.
- **`fecha` lleva `FechaNoFutura`** (registra algo que ya pasó); `proxima_dosis` puede ser
  futura —es justamente para eso— pero tiene que ser **posterior** a la dosis que se carga.
- Las dos son fechas de calendario (`date`).
- **"Otra dosis" abre el formulario con la vacuna ya elegida**: la segunda dosis de algo que ya
  está en el carnet es el caso más común.
- Sin vacunas en el catálogo, la pantalla no ofrece un formulario con el desplegable vacío:
  dice que primero hay que agregarla, con el enlace.

### ⚠️ La próxima dosis de una aplicación deja de importar cuando llega la siguiente

Si la primera dosis decía "próxima: 15/3" y la segunda ya se cargó, ese aviso no tiene nada que
avisar, aunque la fila siga diciendo "15/3". Por eso `AplicacionVacunaObserver` **recalcula el
carnet entero** del paciente en cada guardado y cada borrado: avisa solo la última dosis de
cada vacuna. Eso cubre de una vez cuatro casos que si no serían cuatro reglas sueltas —cargar
la siguiente apaga el aviso, borrarla lo vuelve a prender, cambiar la vacuna de una fila lo
mueve de grupo, corregir una fecha reordena cuál es "la siguiente"—. Son decenas de filas y el
generador no escribe nada si la fecha no cambió, así que es barato e idempotente.

"Posterior" desempata por `id` cuando dos dosis comparten fecha: sin eso, se apagarían la una
a la otra y no avisaría ninguna. La pantalla toma "la próxima" con el mismo criterio.

## Buzón de documentos (IMAP)

Un solo buzón de la app, configurado en el `.env` del server (`BUZON_*`, ver `config/misalud.php`).
La persona **reenvía** la receta, la orden o el estudio desde su propio correo, con **Receta,
Orden o Estudio** en el asunto, y `misalud:procesar-buzon` (cada 5 minutos) lo guarda en la ficha
que corresponde: Recetas, Órdenes o Estudios. Reemplazó a la casilla que configuraba cada persona
(host, puerto, contraseña de aplicación), que se fue con sus contraseñas guardadas.

| Pieza                     | Qué hace                                                                    |
| ------------------------- | --------------------------------------------------------------------------- |
| `LectorDeCasilla`         | **Lo único que habla IMAP.** Trae DTOs con los encabezados crudos y mueve   |
| `CabecerasDelMail`        | Lee los encabezados crudos: el `Authentication-Results`, si es automático   |
| `AutenticidadDelMail`     | Si el servidor confirmó que el mail es de ese dominio (SPF, DKIM, DMARC)    |
| `AsuntoDeDocumento`       | Tipo por palabra entera, sin tildes ni mayúsculas, y el resto del asunto    |
| `IdentificadorDePaciente` | De remitente a ficha: el correo de la ficha o el de la cuenta que la edita  |
| `ProcesadorDeBuzon`       | **Todas las decisiones**, probadas sin red con un doble del lector          |
| `RegistradorDeDocumento`  | Crea la receta, la orden o el estudio. Lo usan el buzón y "Guardar en…"     |
| `DocumentoPorRevisar`     | Lo que no se pudo guardar solo. Décimo dueño de archivos, con Policy propia |
| `MailRecibido`            | Deduplicación (`message_id_hash`) y registro. Se borra a los 90 días        |

### Qué pasa con cada mail

1. **Ya procesado** → se saltea (y se saca del INBOX).
2. **Automático** (rebote, vacaciones, listas) → sin contestar: dos respuestas automáticas
   contestándose arman un bucle.
3. **Remitente desconocido** → se descarta **en silencio**, y de él no se guarda ni la dirección
   ni el asunto. Contestarle confirmaría que el buzón existe.
4. **Más de 20 mails del mismo remitente en un día** → se descarta sin contestar.
5. **Sin archivos que sirvan** → se le contesta. Mismos cortes que siempre: sin adjuntos `inline`
   (el logo de la firma), mime por finfo, 12 MB, hasta 10.
6. **Auténtico + tipo + ficha** → directo a la ficha, con «Llegó por mail el …» en el adjunto.
   **Si falta cualquiera de los tres → Por revisar** (`MotivoDeRevision`).
7. Se le contesta al remitente reconocido: texto plano, sin `ShouldQueue`, asunto sin nombres.

### ⚠️ El `From` de un mail lo escribe cualquiera

Por eso el remitente solo no alcanza para meter un documento en una ficha: tiene que pasar la
verificación que hizo **nuestro** servidor al recibirlo. `CabecerasDelMail::autenticacion()` lee
el `Authentication-Results` **de más arriba**: uno que aparece más abajo ya venía en el mail y lo
pudo escribir quien suplanta. Pasa con `dmarc=pass`, o con `dkim`/`spf` `pass` **alineado** al
dominio del remitente (modo relajado: el mismo dominio o un subdominio, nunca uno que apenas termina
parecido). Un `spf=pass` de otro dominio no dice nada: cualquiera tiene SPF para su propio
servidor. Si no pasa, el documento no entra solo: queda **por revisar**, y la respuesta le avisa
al dueño real de la dirección.

⚠️ **Escrito contra el formato estándar (RFC 8601), sin medir todavía qué escribe el servidor de
Hostinger.** Hay que mandar un mail real de Gmail y leer el encabezado antes de darlo por bueno
(ver "Estado").

### De quién es un mail

- **El correo de la ficha** (`pacientes.email`, por su índice ciego `email_hash`, sin UNIQUE: dos
  fichas de la misma persona en dos familias pueden repetirlo).
- **El de la cuenta**, solo con el mail **verificado** y solo las fichas donde puede editar
  (propietario o cuidador). Un lector no carga datos.
- Con varios candidatos decide **el nombre en el asunto** («Receta Marta»): alguna palabra del
  nombre (de 3 letras o más) entre las del asunto.
- **Si el asunto no nombra a nadie, va a la ficha que tiene el correo del remitente** (decisión
  del usuario): quien administra la familia y manda «Receta Enalapril» desde su correo la guarda
  en su propia ficha. Tiene que haber **una sola** con ese correo y, si vino de una cuenta, **entre
  las fichas que esa cuenta edita**: que su correo figure en la ficha de otra familia no se la da.
  Si el asunto nombra a varios, no se usa el default: lo escrito manda. Sin ninguna de las dos
  cosas, no se adivina.
- Si queda ambiguo **sin una cuenta** (el correo de un paciente cargado en dos familias), queda un
  «por revisar» **para cada ficha**: cada familia resuelve el suyo y ninguna ve el de la otra.

### Por revisar

`documentos_por_revisar` tiene `paciente_id` y `usuario_id`, ninguno fillable (de ellos cuelga quién
lo ve), y **no implementa `PerteneceAPaciente`**: puede no saberse de qué ficha es, y
`RegistroClinicoPolicy` niega un paciente nulo. Lo ven la cuenta de la que vino y quien puede editar
la ficha (`DocumentoPorRevisar::visiblesPara()` y `DocumentoPorRevisarPolicy`, el mismo criterio).

- **«Guardar en…»** crea el registro con `RegistradorDeDocumento` y **traspasa** los adjuntos
  (`AdjuntadorDeArchivos::traspasar()`, por `associate()`): no copia el archivo cifrado, cambia de
  quién cuelga. La ficha elegida tiene que ser una que la persona puede editar (`Rule::in`, y además
  `crearEn`).
- **Descartar** borra de verdad: primero el disco, después la fila.

### La página de la casilla

`/casilla` (en el menú principal, debajo de Pacientes) ya no configura nada: dice a qué dirección reenviar (con «Copiar»),
cómo escribir el asunto, desde qué correos te reconoce (el tuyo y el de cada ficha) y lista lo que
quedó por revisar. La bandeja de recetas importadas antes **salió del menú**, y se llega desde acá
si hay alguna.

### Detalles del lector que siguen valiendo

- ⚠️ **`ClientManager` NO se resuelve del contenedor**: el binding del paquete hace
  `new ClientManager(config('imap'))` y este proyecto no publica `config/imap.php`. Se construye con
  un array vacío y todo lo que importa va explícito en `make()`.
- ⚠️ **Los encabezados van crudos en el DTO**: el parser del paquete parte mal los de varias líneas,
  y `Authentication-Results` casi siempre ocupa varias.
- **Un mail sin `Message-ID` necesita un reemplazo determinístico**
  (`MensajeDeCasilla::identificadorPara()`): sin él, su hash queda nulo y se reprocesaría siempre.
- Lo procesado se **mueve a `INBOX.Procesados`** (se crea si no existe). ⚠️ En Hostinger todas las
  carpetas cuelgan del INBOX con `.` y crear `Procesados` en la raíz lo rechaza el servidor: esa
  excepción subía y el comando terminaba en "No se pudo leer el buzón" con todo ya guardado. La ruta
  la decide `LectorDeCasilla::rutaDeProcesados()` (testeada) y un fallo al mover **no tira el
  comando**. La carpeta recién creada no se ve en la misma conexión: esos mails se mueven en la
  corrida siguiente. Lo que da error se queda en el INBOX, para mirarlo.
- ⚠️ **Producción tiene `LOG_LEVEL=error`**: un `Log::warning` no queda escrito.
- Al log van ids y la clase de la excepción, **nunca** el remitente, el asunto ni el mensaje de la
  excepción (puede venir del servidor IMAP y traer el LOGIN).
- ⚠️ **Una propiedad pública de un mailable pisa la variable de la vista con el mismo nombre**:
  `RespuestaDelBuzon` tenía `$tipo` (el enum) y la vista recibía el enum en vez de la etiqueta.

### La bandeja de recetas (paso 12.3)

> Ya no entra nada nuevo: es lo que se importó con la casilla de antes. Lo de abajo describe esa
> pantalla, que sigue existiendo fuera del menú.

`/recetas` contesta **una sola pregunta: ¿qué receta puedo usar hoy?** Va arriba en el menú, al
lado de Pacientes —se abre en el mostrador de la farmacia—, y la casilla que la alimenta queda
abajo, con los ajustes.

- **Las disponibles van arriba, de la que vence primero a la que vence último.** Es una cuenta
  regresiva: una receta que vence pasado mañana no puede quedar debajo de una que vale todo el
  mes. Es el segundo listado que ordena al revés que el resto de la app, después de la agenda de
  turnos, y por el mismo motivo.
- **La separación entre disponibles e historial la hace el servidor**, no un `computed()`:
  "vencida" depende de la hora, y con el reloj del celular corrido una receta vencida aparecería
  como usable justo en el mostrador. La pantalla recibe las dos listas ya separadas.
- **El vencimiento se dice con palabras** ("vence mañana", "venció el 3/10") **y nunca con un
  color de alarma**: es un dato, no un juicio (regla 1).
- **"Vence mañana" cuenta días de calendario de la persona**, medianoche contra medianoche en su
  zona, no horas divididas por 24: faltando diecinueve horas, "mañana" tiene que querer decir
  mañana para quien lo lee.

⚠️ **El contador del mes cuenta en el mes de la persona, no en el de UTC.** `fecha_recepcion` es
un instante: una receta que llegó el 31 a las 22:00 en Argentina ya es día 1 en UTC, y contando
en UTC aparecería en el mes siguiente. Cuenta también las usadas —la pregunta es cuántas
**llegaron**, no cuántas quedan— y es una vista sobre lo importado, no el criterio con el que se
importa.

**Marcar usada es su propia ruta y su propio FormRequest** (`PUT /recetas/{receta}/uso`), no un
campo de la edición: es lo que se toca en el mostrador, muchas veces, y la vigencia casi nunca.
Mezclarlos obligaría a mandar la vigencia cada vez que se marca una receta. `fecha_uso` llegó recién
acá, con la única acción que la escribe, y **no es fillable**: solo la tocan `marcarUsada()` y
`volverADisponible()`, así que el estado y la fecha no pueden quedar desparejos.

- **Deshacer el uso no le devuelve la vigencia.** Lo que se deshace es la marca, no el paso del
  tiempo: si ya venció, sigue vencida.
- **Ampliar la vigencia sí revive una receta vencida**, y es el caso real que lo motiva: una
  receta de crónico que vale 90 días entra con el default de 30. Se valida de 1 a 365 días —se
  rechaza lo que no puede existir, el mismo criterio que la validación ocular—.
- Lo que **no** se edita es remitente, asunto y fecha de llegada: son lo que dice el mail, y
  cambiarlos sería reescribir de dónde salió el documento.

⚠️ **Borrar una receta impide que vuelva a entrar.** Va a la papelera, y como la papelera sigue
ocupando su `message_id_hash` (y la deduplicación la mira a propósito), la próxima importación la
cuenta como repetida. Es justo lo que se quiere al borrar algo que entró y no era una receta —el
PDF de una promoción—: si volviera en la próxima corrida, borrarlo no serviría de nada.
Verificado de punta a punta, no solo con un test: borrarla en la pantalla y volver a importar los
mismos tres mails dejó "3 repetidas" y la receta sin volver.

⚠️ **El recordatorio de "receta por vencer" NO se puede hacer todavía**, aunque `vence()` exista.
`recordatorios.paciente_id` es obligatorio —de él cuelga la autorización de los avisos— y una
receta no tiene paciente. Queda trabado por la misma decisión que la asignación de recetas a
pacientes.

### ⚠️ Tres trampas de los scripts de verificación, encontradas acá

Las tres hicieron que el script informara fallas que no existían, que es el modo de falla
espejo del de `revisar-mobile.mjs` con la cookie (informar verde midiendo nada):

- **Afirmar sobre "el toast" sin esperar a que el anterior DESAPAREZCA lee el mensaje viejo.**
  Tocar la X no alcanza: sonner anima la salida y el nodo sigue en el DOM. Hay que esperar a que
  no quede ninguno. Misma familia que esperar a que el sheet termine de entrar antes de medirlo.
- **Un canario de un solo caracter no sirve.** El chequeo de "¿se filtró la contraseña?" usaba
  `'x'` como clave y daba positivo… porque hay una `x` en el propio texto en español del enum.
  La clave de prueba tiene que ser larga y distintiva.
- **Un `fetch` con `X-Inertia` y una versión inventada no devuelve el JSON**: Inertia contesta
  409 con la página entera, y el chequeo pasa midiendo un cuerpo que no es el que creía. Tampoco
  sirve `#app[data-page]`, que se queda con la página inicial. Lo correcto es mirar el tráfico
  real (`page.on('response')` filtrando por el header `x-inertia`).

Y una cuarta, de método: **el script tiene que limpiar la base ANTES y no solo después.** Si una
corrida muere a mitad, la casilla que quedó hace fallar el alta de la siguiente por dirección
repetida, y de ahí en adelante todo mide cualquier cosa.

Dos más que aparecieron verificando el 12.2:

- ⚠️ **Registrar un doble en el contenedor DESPUÉS de resolver quien lo usa no hace nada.** El
  script de verificación hacía `app(SincronizadorDeRecetas::class)` y recién entonces registraba
  el lector falso: el sincronizador ya tenía inyectado el real, y la verificación salió a buscar
  un servidor IMAP de verdad. El doble se registra primero, o se vuelve a resolver el consumidor
  después.
- ⚠️ **`npm run build` después de tocar un `.vue`, antes de verificar en el navegador.** Un
  `artisan serve` sirve el bundle compilado: sin rebuild, el script mide la pantalla **anterior**.
  Acá informó que faltaba un botón que estaba escrito y andaba. Y ojo con el hijo `php -S`, que
  sobrevive a que se mate al `artisan serve` padre: hay que buscar quién escucha el puerto, no el
  comando.

## Contactos y envío de documentación

Mandarle la receta a la farmacia, la orden a la obra social para autorizar, la receta de
anteojos a la óptica. Es **el único lugar de la app que saca documentos clínicos hacia afuera**,
y eso ordena todas las decisiones de la etapa.

| Pieza                    | Qué hace                                                    |
| ------------------------ | ----------------------------------------------------------- |
| `Contacto`               | La libreta: a quién se le manda                             |
| `DocumentosEnviables`    | Qué se ofrece para sumar a un envío (el **ámbito**)         |
| `EnvioGuardarRequest`    | **Autoriza cada archivo** contra su dueño, antes de validar |
| `EnviadorDeDocumentos`   | Descifra, manda **síncrono** y registra el resultado        |
| `EnvioDeDocumentos`      | El mailable: `From` la app, `Reply-To` la persona           |
| `Envio`/`ArchivoEnviado` | El historial, con **fotos del momento** y no referencias    |

### ⚠️ El destino es SIEMPRE alguien ya cargado: la libreta o el catálogo

Nunca una dirección tipeada en el momento. Un tipeo en una dirección escrita apurada manda una
historia clínica a un desconocido, sin forma de deshacerlo. En la libreta la dirección se
escribió una vez, con calma, y en el envío se elige por nombre — con la dirección completa a la
vista, para revisarla. **El destinatario no viene elegido** ni siquiera cuando hay uno solo, y el
botón final dice a quién y cuántos ("Mandar 2 documentos a OSDE"), para que se lea antes de
tocarlo.

Además de la libreta, se puede elegir **un médico, un centro o una farmacia del catálogo que tenga
correo** (decisión del usuario): también son direcciones cargadas con calma. Lo arma
`LibretaDeDestinatarios`, que es **la única fuente para los dos lados**: `para()` es la lista que ve
la pantalla y `resolver()` busca la clave que vino del formulario ("contacto:12", "medico:3",
"farmacia:2") **dentro de esa misma lista**. Nunca viaja una dirección, y una clave ajena no resuelve,
igual que una que no existe. El envío a un catálogo guarda `contacto_id` en `null`, con la foto de la
dirección y el nombre igual que siempre.

Contactos muestra esos médicos, centros y farmacias como **contactos ya cargados**, con sus botones
para llamar, escribir o abrir la web, pero **no se editan ahí**: el enlace lleva a su pantalla, así hay
un solo lugar donde corregir un teléfono.

### Los contactos: del usuario, pero no un catálogo, y sin soft deletes

Se parecen a un catálogo —son del usuario, sirven para toda la familia— pero el patrón de
catálogos indexa el **nombre**, y la identidad de un contacto es su **dirección**: "Farmacia
Central" puede tener dos sucursales con dos mails. El UNIQUE va por `email_hash` y no hay
semillas. `ContactoPolicy` es la cuarta Policy con la forma "¿es tuyo?" (casilla, receta,
contacto, envío); se dejó repetida porque cada una tiene algo propio, y si aparece una quinta
sin nada propio, ese es el momento de juntarlas.

⚠️ **Sin soft deletes, por un bug medido en el resto del proyecto** (ver "Estado"): un registro
en la papelera sigue ocupando su hash en el UNIQUE, la validación no lo ve, y volver a cargarlo
da un 500. Nada necesita un contacto borrado —el historial guarda su propia foto de la
dirección—, así que borrar borra y la dirección queda libre.

"Pueden salir de una cobertura", como pide el plan: el panel de la cobertura tiene "Guardar como
contacto", que abre el alta con el nombre de la entidad y el tipo. **El mail lo pone la
persona**: una cobertura no lo tiene, y adivinarlo sería mandar documentos a cualquier lado. Una
cobertura que esa persona no puede ver se ignora **en silencio**, sin 403, para no confirmar que
el id existe en otra ficha.

### ⚠️ El envío arranca desde un documento, y ofrece solo los de la MISMA ficha

El botón "Enviar" está al lado de cada documento —receta, orden, estudio, receta de anteojos—, no
en una pantalla en blanco. Así se sabe de qué paciente se trata, y `DocumentosEnviables` ofrece
para sumar **solo lo de esa misma ficha** (la credencial junto con la orden, que es lo que pide
una obra social para autorizar). **Nunca los de otro familiar**: mezclar fichas en un mismo mail
—la receta de uno en la obra social de otro— es el error más caro de este módulo. Una receta
importada ofrece las otras recetas de la casilla.

Los candidatos salen de las **relaciones** del paciente y no de un `where paciente_id`, así lo que
está en la papelera queda afuera solo. Y **cada candidato pasa igual por `AdjuntoPolicy`**: la
consulta decide qué es pertinente, la Policy quién puede verlo.

### ⚠️ Cada archivo se autoriza AL MANDAR, contra su dueño

La lista que mostró el armado del envío es una comodidad, no una autorización. Un id ajeno puesto
a mano en el formulario —de la ficha de otra persona, mandado a la propia casilla— es la forma
de filtrar datos con este módulo, y por eso `EnvioGuardarRequest::authorize()` pasa **cada**
archivo por `AdjuntoPolicy`, igual que si se lo intentara abrir. Y lo hace **antes de validar**:
al revés, un id ajeno con otro campo inválido contestaría con un error de campo y confirmaría que
el archivo existe. Verificado en Chrome, no solo con un test: armar un envío con el archivo de
otra cuenta da 403, forzarlo en el formulario da 403, y no sale ningún mail.

⚠️ **Mandar pide lo mismo que ver**, también para un `Lector`. Pedir más no protegería nada:
quien puede abrir el PDF ya lo puede reenviar desde su propio correo. Es una decisión a revisar
en la **Etapa 14**, que es donde se diseñan los roles de quien comparte una ficha.

### ⚠️ Síncrono y sin `ShouldQueue`, y acá el motivo es de seguridad

En los avisos (11.2) el motivo era no depender de un worker que en hosting compartido se cae en
silencio. Acá hay otro más grave: **un mailable encolado se serializa entero en la tabla `jobs`,
y este lleva los archivos ya descifrados.** Encolarlo dejaría las recetas y los estudios de
alguien en claro en una tabla de la base, que es justo lo que todo el cifrado existe para evitar.
Así que el envío es síncrono, con la pantalla esperando ("Mandando…") — que además es lo que
necesita quien está por llamar a la obra social: saber **ahora** si salió.

### Lo que dice el mail, y desde dónde sale

- **`From` es la app, `Reply-To` es la persona.** No se puede mandar _desde_ el mail de la
  persona —el servidor de su dominio no nos autoriza (SPF, DMARC) y caería en spam—, pero si la
  farmacia contesta, le contesta a ella y no a una casilla que nadie lee.
- **Acá el contenido clínico SÍ va en el mail**, al revés que en los avisos. Un aviso sale solo y
  por eso dice "cuándo" y no "qué"; este lo arma una persona eligiendo a quién y qué mandar, y el
  contenido es el propósito. Lo único que agrega el sistema es de parte de quién viene.
- **El asunto no admite saltos de línea**: va a una cabecera, y un salto de línea en una cabecera
  es la forma clásica de inyectar otras (un `Bcc`). El mailer de Symfony ya lo frenaría, pero acá
  el error aparece al lado del campo en vez de como un envío fallido.

### ⚠️ El tope son 15 MB, no los 25 de Gmail

Un adjunto viaja en base64, que pesa un 37% más que el archivo: 15 MB de PDFs son ~20,5 MB de
mail, y con el cuerpo y las cabeceras todavía entran debajo de los 25 MB que cortan Gmail y
Outlook. Un tope de 25 "porque es lo que dice Gmail" dejaría pasar envíos que el destino rebota
horas después, a una casilla que nadie mira. Y como todo se descifra en memoria antes de mandar,
este número también cuida el `memory_limit` del hosting. La pantalla suma el peso en vivo y avisa
antes; la validación lo vuelve a revisar.

### El historial: fotos del momento, sin editar ni borrar

`envios` guarda la dirección y el nombre del destinatario **como estaban al mandar**, y
`adjunto_envio` el nombre y el tamaño de cada archivo. Si mañana se corrige el mail del contacto
o se borra el PDF (borrar un documento elimina su archivo del disco, aunque la fila quede en la
papelera), el historial tiene que seguir diciendo a dónde salió y qué. `contacto_id` y `adjunto_id` quedan como vínculos con `nullOnDelete`.

- **No hay rutas para editar ni borrar un envío.** El historial es lo que se consulta cuando la
  obra social dice "no nos llegó nada", y uno que se puede corregir no prueba nada.
- **Se registra también el que falló**: "lo intenté el martes y no salió" es una respuesta tan
  útil como "salió el martes".
- **Se registra DESPUÉS de intentar**, con el resultado ya sabido: una fila "pendiente" escrita
  antes podría quedar así para siempre si el proceso se cae en el medio.
- Al log de un fallo van ids y la clase de la excepción. El mensaje de un error de SMTP suele
  traer la dirección del destinatario —el mail de un tercero—.
- La fecha del envío es `created_at`: se escribe en el mismo instante en que se intenta, y una
  columna `fecha` aparte —como ponía el plan— solo podría diferir de ella por un error.
- El historial vive **en la pantalla de contactos**, debajo de la libreta: la pregunta que trae a
  alguien ahí ("¿qué le mandé a OSDE?") siempre arranca por el contacto.

El `POST` del envío lleva `throttle:10,1`: una cuenta tomada por otro no puede convertirse en un
cañón de mails con documentos ajenos adjuntos.

### El armado del envío en pantalla

- ⚠️ **Todos los campos con `v-model`**, no solo la lista de documentos que lo necesita para
  sumar el peso en vivo. Es la regla que dejó la Etapa 10: con un solo campo con estado local,
  cada cambio vuelve a renderizar y pisa los `:value` de los hermanos —el asunto o el mensaje ya
  tipeados volverían a lo que vino del servidor—.
- **Agregar un contacto sin salir del envío**, con `preserveState`: el alta vuelve a la misma
  URL, y sin eso la pantalla se remontaría perdiendo los documentos tildados y el mensaje. El
  contacto recién cargado queda elegido (se lo reconoce porque su id no estaba antes).
- El botón "Ver" de cada documento va **fuera** del `<label>` de su checkbox: adentro, tocarlo
  tildaría o destildaría el documento en vez de abrirlo.

Verificado en Chrome real **con el mail de verdad**: el mailer local es `log`, así que el mail
sale entero en MIME al `laravel.log`, y el script lo lee, decodifica los adjuntos del base64 y los
compara por SHA-256 con los PDF originales. Ver "Estado".

### ⚠️ Dos trampas más de los scripts de verificación

- **El triple clic + Backspace no vacía un input de forma confiable.** El paso que verificaba el
  error de "asunto vacío" mandó el envío igual, con el asunto sugerido: el campo nunca se había
  vaciado. Lo determinístico es fijar `value` y disparar el evento `input`, que es lo que escucha
  `v-model`.
- **Un `<label for="…">` no es un área táctil**: es el rótulo de texto de un campo, y el área es
  el campo. Medirlo da "18 px" en algo que está bien. Los que **envuelven** un radio o un
  checkbox sí son la fila que se toca, y esos se miden con `label:not([for])`.

### Pedido de medicamentos

En el menú principal (`/pedido-de-medicamentos`, `PedidoMedicamentosController`, pedido del
usuario): se suman **medicamentos de la ficha** de a uno con un **select arriba de todo** (no
casillas), cada uno **con su propio mensaje**, se elige **un médico, centro o farmacia con correo**
y se manda **por mail**. Abre la ficha principal y tiene `SelectorDeFicha`.

- **El select muestra el último elegido** (lo reportó el usuario: antes volvía a «Elegí un
  medicamento» y no se veía qué se había elegido). Los que ya están en el pedido siguen en la lista,
  deshabilitados y con «ya está en el pedido» (menos el que está a la vista, para que se lea
  limpio). Sacar el que se ve vuelve el select a «Elegí…»: si no, elegirlo de nuevo no cambiaría su
  valor y no se volvería a sumar.
- **Es un envío más**: `EnviadorDeDocumentos::pedir()` comparte con `enviar()` el intento, el log
  sin datos y el registro **después** de intentar, así que queda en el historial de Contactos aunque
  falle. Mailable propio (`PedidoDeMedicamentos`, texto plano), asunto fijo «Pedido de medicamentos»
  sin nombres, `Reply-To` la persona.
- **Destino**: `LibretaDeDestinatarios`, filtrada a médicos, centros y farmacias
  (`PedidoMedicamentosGuardarRequest::ORIGENES`); los contactos de la libreta no entran (decisión
  del usuario). Nunca una dirección tipeada, como en todo envío.
- **El mensaje es por medicamento y queda como SU plantilla** (`tratamientos.plantilla_pedido`,
  cifrada, no fillable). Se guarda al mandar —aunque el mail falle— y vuelve precargado al sumar
  ese medicamento la próxima vez; sin plantilla propia, arranca con el **mensaje genérico de la
  cuenta** (ver abajo). El formulario manda
  `pedidos[i][tratamiento_id]` y `pedidos[i][mensaje]` (`distinct`: un medicamento una sola vez), y
  el mail va renglón por renglón: «- Losartán · 50 mg» y abajo su mensaje. La pantalla muestra la
  vista previa. La plantilla general que tuvo la ficha un día (`pacientes.plantilla_pedido`) se
  borró sin copiarla: decía «estos medicamentos» y no servía para uno solo.
- **El mensaje genérico es de la CUENTA** (`users.plantilla_pedido`, cifrado, oculto con `#[Hidden]`
  para que no viaje en `auth.user` de cada página; decisión del usuario): el que arranca todo
  medicamento **sin plantilla propia**, en cualquier ficha. Se edita en un recuadro arriba de la
  solapa Mensajes (`pedidos.plantilla-generica`), con «Volver al original». NULL es el original
  (`PlantillaDePedido::ORIGINAL`), y guardar el original vuelve a NULL. De la cuenta y no de la
  ficha porque el mail sale a nombre de quien lo manda.
- **Variables: `{nombre}`, `{apellido}` y `{medicamento}`** (pedido del usuario), sin importar
  mayúsculas, con botones que las insertan donde está el cursor (`VariablesDelMensaje.vue`).
    - **Las plantillas se guardan con las variables adentro** (la genérica y la de cada
      medicamento) y se reemplazan **recién al mandar**: el campo muestra la plantilla, la vista
      previa y el mail, el texto final. Lo reemplaza `App\Support\PlantillaDePedido::completar()`;
      la vista previa copia ese reemplazo en `lib/plantillaDePedido.ts`, y si se suma una variable
      va en los dos.
    - ⚠️ **La ficha guarda el nombre completo en un solo campo**: `{nombre}` es la primera palabra y
      `{apellido}` el resto (`partesDelNombre()`, el servidor manda las partes ya cortadas para la
      vista previa). Con un nombre compuesto («María José Pérez») el corte no es el esperado; la
      salida de verdad sería un campo de apellido en la ficha.
    - Una variable vacía (una ficha sin apellido) no deja espacios dobles ni un espacio antes del
      signo de pregunta.
    - ⚠️ **Mandar el genérico tal cual no lo guarda como plantilla propia** del medicamento: si lo
      hiciera, cambiar el genérico después ya no le llegaría a ese medicamento.
- **«Guardar plantilla»** (pedido del usuario) guarda ese mensaje sin mandar nada, por su propia ruta
  (`PUT tratamientos/{tratamiento}/plantilla-pedido`, `pedidos.plantilla`, pide `update` del
  medicamento) y no por el formulario del pedido: un formulario no va dentro de otro. Va con
  `router.put` y `preserveState`, así la lista armada sigue igual, y su error se muestra al lado del
  campo. No pasa por `ProtegerDemo`: no sale ningún mail.
- **Pide `update` sobre la ficha**, no `view` como un envío de documentos: mandar escribe la
  plantilla. Un lector ve el aviso. Los medicamentos tienen que ser de esa ficha.

#### Las dos solapas: Mensajes y Procedimiento

La pantalla tiene dos solapas (`?solapa=`, pedido del usuario). **Procedimiento** va primera y es la
que abre sin elegir nada (`SOLAPAS[0]`, decisión del usuario): las etapas que hay que cumplir cada
vez que se pide un medicamento (la receta, la autorización de la obra social, la farmacia), con el
seguimiento de cada pedido. **Mensajes** es el mail de arriba. **No se tocan**: mandar el mail no
avanza ninguna etapa (decisión del usuario).

| Tabla                   | Qué es                                                                       |
| ----------------------- | ---------------------------------------------------------------------------- |
| `etapas_procedimiento`  | La definición: nombre (cifrado) y orden. Sin papelera                        |
| `pedidos_procedimiento` | Cada vuelta: `iniciado_el` y `completado_el` (NULL = en curso), en claro     |
| `pasos_pedido`          | El avance de cada etapa: completada, fecha de fin y observaciones (cifradas) |

- **Cuelga del medicamento de la ficha** (`tratamientos`), no del catálogo: el Losartán de dos
  familiares tiene obra social y farmacia distintas. Las tres tablas van en cascada desde
  `tratamientos`, así vaciar la papelera y eliminar la cuenta no se traban.
- **`SeguimientoDePedido` es el único que crea pedidos**, y por eso hay como mucho uno en curso por
  medicamento. El pedido en curso sigue a las etapas de hoy: una etapa sumada a mitad aparece sin
  tildar, una que se sacó deja de figurar.
- **Con todas las etapas tildadas, el pedido se cierra solo** al guardar y pasa al historial con la
  fecha de fin más tardía. El formulario vuelve en blanco para el próximo (decisión del usuario).
  «Volver a abrir» es la red para un tilde de más: solo el último y solo si no hay otro en curso.
- **Cada paso lleva una foto del nombre de su etapa**, como un envío la de su dirección: renombrar o
  sacar una etapa no reescribe el historial (`etapa_procedimiento_id` es `nullOnDelete`).
- **Al tildar aparece «Terminó el»**, con la fecha de hoy que manda el servidor (`hoy`). Es un campo
  propio y no texto adentro de las observaciones: así se valida (no futura, no antes del inicio) y
  ordena el historial. Sin tildar, el request la descarta aunque llegue.
- Las observaciones van en el **seguimiento**, no en la definición: son lo que pasó esa vez.
- ⚠️ **`AvanceDelPedido` copia las props a su estado UNA vez**, y quien lo usa le pone un `:key` con
  el medicamento, el pedido en curso y los ids de las etapas. Sin eso, al cerrarse el pedido el
  formulario seguiría mostrando todo tildado (la lección del `const` de la Etapa 8). Todo con
  `v-model` (regla de la Etapa 10).
- La solapa Mensajes va con `v-show`: el pedido a medio armar sobrevive a pasar por la otra solapa.
- El medicamento elegido viaja en `?medicamento=`, y el servidor manda solo el procedimiento de ese;
  uno de otra ficha da 404. Las etapas se editan en un sheet, con «Subir» y «Bajar» en vez de
  arrastrar.

## Compartir la ficha

Un propietario invita a otra persona a ver (`Lector`) o a cargar datos (`Cuidador`) en una
ficha. Como toda la autorización ya pasaba por el pivote `paciente_usuario`, compartir **no
tocó ninguna Policy del dominio**: es escribir una fila en ese pivote. Es la etapa donde un
error no rompe nada visible —simplemente filtra—, y de ahí el barrido de privacidad.

| Pieza                         | Qué hace                                                        |
| ----------------------------- | --------------------------------------------------------------- |
| `CompartirController`         | Invitar, cambiar el rol, revocar. Solo el propietario           |
| `InvitacionController`        | Mostrar y aceptar el link. **Fuera** del middleware `auth`      |
| `PacientePolicy::compartir()` | Propietario y nadie más                                         |
| `revocarAcceso()`             | El propietario saca a otro, **o cualquiera se saca a sí mismo** |
| `PanelCompartir.vue`          | Quién ve la ficha, con qué rol, e invitar                       |
| `BarridoDePrivacidadTest`     | Recorre TODAS las rutas: lector y desconocido → 403             |

### La invitación no tiene tabla: es una URL firmada

`URL::temporarySignedRoute` con `paciente`, `email` y `rol` **adentro de la firma**, vence en
7 días (al final del día, en la zona de quien invita). Cambiar cualquiera de los tres
—subirse de lector a cuidador editando el link— invalida la firma. No hay tabla porque no hay
nada que guardar que la firma no garantice ya.

- **`Propietario` no se concede nunca, ni con la firma correcta.** El rol se lee contra una
  lista blanca de dos casos (`RolPaciente::invitables()`), no `cases()` menos uno: un caso nuevo
  del enum nace no-invitable. Y un rol desconocido cae a `Lector`, no a un error. Hay un test que
  firma a mano un link con `rol=propietario` —como si se filtrara la `APP_KEY`— y fija que igual
  no lo concede.
- ⚠️ **Al aceptar va `attach`, nunca `syncWithoutDetaching`.** Si el propietario abre su propia
  invitación, `syncWithoutDetaching` le **pisaría el rol** con el del link y quedaría de lector
  de su propio paciente. Antes de `attach` se pregunta si ya tiene un rol: si lo tiene, no se
  toca nada ("Ya tenés acceso").
- **La firma se valida a mano** (`hasCorrectSignature` + `signatureHasNotExpired`) y no con el
  middleware `signed`: el middleware contesta un 403 pelado, y una invitación vencida tiene que
  decir **"pedile otra a X"**, que es lo único útil. Una firma inválida, en cambio, no muestra
  nada de la ficha: no se le cuenta a quien manipuló el link de quién era.
- **El link se abre sin sesión.** Guarda `url.intended` y ofrece ingresar o crear cuenta; de
  vuelta, cae en la misma pantalla. Exige **el email verificado** y **la misma dirección** a la
  que se mandó: si estás con otra cuenta, te ofrece salir y no acepta. Sin eso, un mail
  reenviado le daría la ficha a quien lo reciba.
- Las páginas `invitaciones/*` usan `AuthLayout` (`app.ts`): las ve gente sin sesión.
- `throttle:10,60` en invitar: cada invitación es un mail que sale con nuestro dominio.

### Qué ve cada uno del resto

- **Los mails de los demás los ve solo el propietario** (y cada uno el suyo). Un cuidador o un
  lector ve **nombres y roles**, no direcciones: la ficha se comparte, la agenda del dueño no.
- El propietario no aparece con controles de rol ni de baja: **la ficha no se queda nunca sin
  dueño**. Dar de baja la ficha entera sigue siendo otra acción.
- **Mandar un documento pide lo mismo que verlo**, también para un `Lector` (la pregunta que
  dejaba abierta la Etapa 13). Se dejó así: quien puede abrir el PDF lo puede reenviar desde su
  propio correo, así que pedir más no protegería nada y solo obligaría a hacerlo por fuera.

### El barrido de privacidad, y lo que encontró

`BarridoDePrivacidadTest` arma la lista de rutas **desde el router**, no a mano: una ruta nueva
entra sola al barrido. Dos pasadas —un lector contra toda ruta de escritura, un desconocido
contra toda ruta con parámetro— y un control con un cuidador para que el barrido no "pase"
porque todo da 403. Lo que queda afuera está en `rutasFueraDelBarrido()`, cada una con su motivo.

⚠️ **Encontró diez FormRequests que validaban antes de autorizar**: a alguien sin permiso le
contestaba un 302 con errores de validación en vez de un 403 —y de paso le confirmaba que el
registro existía—. Es la regla "autorizar va antes de validar" de las mediciones, que no se
había copiado en catálogos, pacientes, casilla, contactos, coberturas ni adjuntos. Lo resuelve
el trait `AutorizaSobreLaRuta::puedeGuardar()` (update sobre el modelo de la ruta, o create
sobre la clase), con `authorize()` propio donde el dueño es otro (cobertura, adjunto).

### ⚠️ Un mail de TEXTO no puede usar `{{ }}`

`{{ }}` escapa para HTML, y en un mail `text/plain` nadie des-escapa: el `&` de la URL firmada
llegaba como **`&amp;`**, la firma dejaba de coincidir, y **toda invitación real llegaba
rota**. Los tests de Pest pasaban porque armaban la URL por su lado; lo encontró la verificación
siguiendo el link **tal cual salió en el mail**. Las tres vistas de mail van con `{!! !!}` —no
hay HTML que inyectar en un texto plano— y `MailsDeTextoTest` falla si vuelve a aparecer un `{{`.
El mismo bug ya estaba en los recordatorios y los envíos, con un apóstrofo (`O'Brien` →
`O&#039;Brien`).

⚠️ Para scripts: el mailer `log` **ya decodifica** el quoted-printable al escribir el log.
Decodificarlo otra vez corrompe la URL (`=17…` se lee como un byte) y la verificación informa
una firma inválida que no existe.

### ⚠️ Un panel que queda abierto se guarda por ID, no como objeto

Encontrado verificando esta etapa, y estaba así **desde la Etapa 4**: en `pacientes/Index.vue`
el panel de coberturas guardaba en un `ref` una **copia** del paciente. Agregar una cobertura
redirige a la misma pantalla y llegan props nuevas, pero el panel seguía mostrando la copia
vieja: la cobertura recién agregada no aparecía hasta cerrarlo y reabrirlo. Medido en Chrome.

Los paneles que quedan abiertos mientras se trabaja (documentos, coberturas, compartir) guardan
un **id** y buscan el paciente en las props con un `computed`. Es la misma lección que el
`const` de la Etapa 8, en otra forma. Los sheets que se cierran en `@success` no la necesitan.

## Recetas del paciente

Las recetas de **medicamentos** que firma el médico, en la ficha
(`/pacientes/{paciente}/recetas-medicas`, baldosa «Recetas»). Tabla `recetas_medicas`, modelo
`RecetaMedica`, noveno dueño de archivos.

⚠️ **No es la tabla `recetas`**, que es la bandeja de lo que llegaba por mail con la casilla de
antes y cuelga del USUARIO. Desde el buzón único, lo que llega por mail con «Receta» en el asunto
se guarda **acá**, en la ficha. Esta la carga alguien sabiendo para quién es, así que
cuelga del PACIENTE y la autoriza el pivote, como el resto de la historia clínica. Tampoco es una
orden: la orden es para hacerse un estudio, la receta para comprar un remedio.

- **El medicamento del catálogo o el texto, al menos uno** (`required_without` cruzado). El
  catálogo trae el prospecto; el texto dice lo que el catálogo no ("2 cajas", "x 30 comprimidos").
  Médico y medicamento son metadato (`nullOnDelete`) y figuran en los `usos()` de su catálogo.
- **Misma lógica que la bandeja**: "vencida" no se guarda (`fecha + vigencia_dias`, 30 por
  defecto, de 1 a 365), las disponibles arriba de la que vence primero, la separación la hace el
  servidor, y el vencimiento se dice con palabras y sin color. Reusa `EstadoReceta`.
- **«Ya la usé» es su propia ruta** (`recetas-medicas.uso`), y `estado` no es fillable: editar la
  receta no puede reabrir una usada por accidente.
- Se ofrece para **mandar** (a la farmacia) junto con lo demás de la ficha (`DocumentosEnviables`).

## El PDF en el mismo alta

Órdenes, estudios y recetas del paciente aceptan el archivo **en el formulario de alta**, opcional;
la subida suelta queda para agregar otro después. Lo resuelve `AdjuntadorDeArchivos`, que salió del
cuerpo de `AdjuntoController::guardarEn()`:

- `reglasOpcionales()` son las mismas reglas que la subida suelta: un archivo no puede entrar por
  un camino y rechazarse por el otro.
- El registro y sus archivos van en **una transacción**, y si un archivo falla a mitad de camino el
  servicio borra del disco lo ya escrito: ni una orden "sin papel" que la persona cree que subió,
  ni un archivo cifrado que nada referencia.
- ⚠️ **Solo en el alta, nunca en la edición**: el sheet es el mismo para las dos, y la edición va
  por PUT, donde PHP no parsea el multipart (el archivo se perdería en silencio). El campo lleva
  `v-if="!…AEditar"`.
- El controlador guarda con `safe()->except('archivos')`.

## Centros: cómo contactarlos

WhatsApp, correo, web y horarios de atención, cifrados como el resto del catálogo. En la tarjeta
van como **botones con texto** (WhatsApp, Correo, Web), no como datos para copiar.

- ⚠️ **`wa.me` exige el número internacional sin `+`**, y la gente anota "11 2345 6789".
  `Centro::enlaceWhatsapp()` antepone **549** (celular de Argentina) si no empieza con 54, y
  respeta uno que viene con `+` de otro país. Por eso el formulario pide el número "con el código de
  área, sin el 0 ni el 15": con el 15 adentro, el enlace no llega a nadie.
- La web se escribe como se la lee ("www.hospital.com.ar"): el request le agrega `https://` antes
  de que la regla `url` la mire.
- ⚠️ `CentroController` guarda **una lista de campos** (`CAMPOS`), compartida por alta y edición.
  Estaba copiada dos veces, y un campo nuevo sumado a una sola se perdía en silencio en la otra.
- **Las notas largas tienen su propio scroll** en la tarjeta (`max-h-32 overflow-y-auto`, con
  `tabindex` para el teclado), en centros y farmacias: una nota de diez líneas no estira la grilla.
- La cobertura también tiene WhatsApp (`coberturas.whatsapp`) y web (`sitio_web`, que existía y
  ningún formulario pedía), con la misma limpieza y los mismos botones.
- La tarjeta de un médico dice **«Atiende en …»** con los nombres de sus centros (pivote
  `centro_medico`), solo los que la persona ve.
- **Correo de recetas** (`centros.email_recetas`, cifrado, opcional; pedido del usuario): a dónde
  quiere el centro que le manden recetas, órdenes y estudios. Si está vacío, los envíos van al
  correo general. La regla vive en un solo lugar, `Centro::emailParaEnvios()`, y la usa
  `LibretaDeDestinatarios`, así que vale para todo lo que sale hacia un centro: el envío de
  documentos y también el pedido de medicamentos. Un centro con solo el correo de recetas también
  es un destinatario. El botón «Correo» de la tarjeta sigue abriendo el general.
- **Imágenes del centro** (pedido del usuario): el frente del edificio, el QR de WhatsApp. `Centro`
  es el segundo catálogo dueño de archivos, después del prospecto, con `TipoAdjunto::ImagenCentro`
  y `centros.adjuntos.store`. No tocó la autorización: subir, girar o borrar una imagen es editar el
  centro, así que puede el dueño y el cuidador de una ficha suya, y una semilla no admite imágenes.
  En la tarjeta van como **miniaturas chicas (4rem), una por fila**, con el nombre (`titulo`,
  opcional) y el tacho en una columna al lado (pedido del usuario: antes ocupaban media tarjeta), y
  **`object-contain`**: un QR recortado no se escanea. La imagen entera se ve en el visor. Se suben desde un panel y no con un formulario en cada tarjeta.
  Borrar el centro se las lleva del disco; copiarlo no las copia (`replicate()` no copia
  relaciones). Van en «Descargar mis datos», en `catalogo/centros/<id>`.

## El paciente principal: lo que el menú abre directo

Credencial, Variables y Medicamentos del menú llevan a **la ficha de quien usa la cuenta**
(`PacientePrincipal::de()`): la que tiene el mismo correo que el login (por `email_hash`), y si
ninguna lo tiene, la primera de la que es propietario (decisión del usuario). Cada pantalla tiene
`SelectorDeFicha` para pasar a otra.

- **Credencial** (`/credencial`, `CredencialController`): las coberturas **activas** con entidad,
  plan y afiliado grandes y la imagen, que abre el visor. Las imágenes van por `credenciales.show`,
  la ruta que el service worker guarda para verlas sin señal. `?paciente=` de una ficha ajena da 403,
  no cae en silencio a otra.
- **Variables** (`/variables`), **Medicamentos** (`/medicamentos-del-paciente`) y **Vacunas**
  (`/vacunas-del-paciente`) **redirigen** a la pantalla de la ficha principal; no son pantallas nuevas.
- **Vacunas, igual que Medicamentos** (decisión del usuario): el menú abre el carnet, «Agregar» ofrece
  las comunes en el select (con «Otro»), y el catálogo (`/vacunas`, «Lista de vacunas») lista solo las
  propias (`listaSemillas()` en `false`). Sin catálogo ya no hace falta el aviso de «primero agregá la
  vacuna»: siempre hay comunes, y se puede escribir una.
- **Cada variable tiene su «+ Cargar»**, con datos o sin datos todavía: abre el formulario con la
  variable elegida y la fecha de ahora, editable. Reemplazó la fila de accesos rápidos. El catálogo
  de tipos salió del menú (se llega con «Administrar variables») y su «Copiar» pasó a ser «+ Cargar»
  (`/variables?cargar={id}` abre el formulario en esa variable): una semilla se usa tal cual.

## Medicamentos del paciente (la tabla `tratamientos`)

Lo que **toma cada paciente**. Es la tabla `tratamientos`, que en pantalla pasó a llamarse
«Medicamentos» (decisión del usuario: por paciente, no en el catálogo). No se hizo una tabla nueva:
duplicaría la dosis y los avisos de fin.

- **El medicamento se elige de un `<select>` o, con «Otro: lo escribo», se escribe**
  (`ElegirDelCatalogo.vue`; el campo de texto aparece por CSS, sin estado en Vue). ⚠️ Antes era un
  `<datalist>`, y el usuario lo reportó como bug: sus sugerencias aparecen recién al escribir y en el
  celular casi no se ven, así que nadie encontraba los medicamentos comunes. El trait
  `EligeDelCatalogoOEscribe` lo resuelve antes de validar —primero uno propio, después la lista
  compartida, después lo del dueño de la ficha o lo que la ficha ya usa— y, si no coincide con
  ninguno, el controlador lo crea en el catálogo propio. El de un extraño nunca resuelve. Nadie tiene
  que «copiar» una semilla. El campo de texto oculto no lleva `required`: el navegador no deja enviar
  un formulario con un obligatorio que no se ve.
- **El catálogo de medicamentos lista solo los propios** (`CatalogoBaseController::listaSemillas()`):
  las semillas son la lista para elegir, no tarjetas. Salió del menú; se llega con «Lista de
  medicamentos».
- **`periodicidad`** (`PeriodicidadToma`: diaria, semanal, algunos días de la semana, mensual, anual,
  única), ENUM en claro. Con «algunos días», **`dias_semana`** (JSON en claro, días ISO: 1 = lunes)
  dice cuáles; se elige con siete casillas L M X J V S D (la X es el miércoles) y se lee con palabras
  («Lunes, miércoles y viernes», `Tratamiento::tomaVisible()`). Con otra toma el request los **vacía**
  aunque vengan tildados: ocultos en pantalla siguen viajando.
- **Tomas por día y su horario**: `tomas_por_dia` (de 1 a 6, solo con «todos los días» o «algunos
  días», `PeriodicidadToma::cuentaTomasPorDia()`) y `horas` (JSON, «HH:MM», uno por toma, cada uno
  opcional), en claro. Se lee «3 veces por día · a las 08:00, 14:00 y 20:00». Son horas de **reloj**,
  no instantes: **no pasan por `aUtc()`** —las 8 son las 8 en la zona de quien la toma—. El request
  descarta los vacíos, los ordena, no guarda más horarios que tomas y, con otra toma, deja un solo
  horario y el contador en `null`: lo oculto en pantalla viaja igual. Reemplazó a `hora`, que tenía uno.
- **«Una vez por año» pide día y mes, sin año** (`aplicacion_dia`, `aplicacion_mes`, en claro; con
  otra toma el request los vacía; un 31/4 se rechaza, el 29/2 cae el 28 los años que no lo tienen).
  La próxima aplicación **no se guarda**: la calcula `Tratamiento::proximaAplicacion($hoy)`, hoy
  inclusive. De ella salen **dos avisos por mail**, a 30 y a 7 días
  (`TipoRecordatorio::AplicacionAnualMes` y `AplicacionAnualSemana`): dos tipos porque la clave de
  idempotencia es origen + tipo. Los genera `TratamientoObserver::sincronizarAplicacion()` solo si
  está activo, es anual y tiene día y mes; si no, los limpia. El mail dice cuándo y no qué
  medicamento, como todos. `recordatorios.tipo` es `string(40)`, no un ENUM.
    - ⚠️ **Como la fecha no está en la fila, nada dispara el observer cuando pasa.**
      `misalud:renovar-aplicaciones-anuales` (diario, hoy en UTC como el cierre de vencidos) le pide
      el mismo cálculo, y pasada la aplicación los avisos van al año siguiente y se reabren.
    - **Un aviso que ya tendría que haber salido no se crea** (cargar el día y mes a cuatro días no
      manda «en un mes toca…»), **pero el que ya existe para esa fecha se deja**: si no, el comando
      diario borraría el aviso enviado al día siguiente de mandarlo.
    - Reemplazó a `proxima_aplicacion` (fecha completa, un día en producción); la migración copió
      día y mes.
- `HorariosDeToma.vue` **sí** tiene estado local (el contador decide cuántos campos hay), y por eso es
  un componente aparte y todo va con `v-model`: el estado redibuja solo ese componente y no pisa lo
  tipeado en los `:value` del formulario de edición. Verificado en Chrome.
- ⚠️ **Las casillas de los días aparecen por CSS (`group-has-[option[value=personalizada]:checked]`),
  no por un `v-model` en el select.** El formulario de edición va con `:value`, y un solo campo con
  estado local pisaría lo tipeado en los demás (la regla de la Etapa 10). `frecuencia`
  pasó a opcional («cada 8 horas»): una toma única no tiene cada cuánto. `notas` se rotula
  «Observaciones» y va al final del formulario.
- **Fotos de la caja**: `Tratamiento` es el **undécimo dueño de archivos**
  (`TipoAdjunto::CajaMedicamento`; `adjuntos.tipo` es `string(40)`, no hubo ENUM que ensanchar). En
  el alta, o después con `tratamientos.adjuntos.store`.

### Tratamiento: el historial de aplicaciones

La baldosa **«Tratamiento»** (`/pacientes/{paciente}/tratamiento`, `AplicacionMedicamentoController`,
pedido del usuario) anota **cada aplicación o toma** de un medicamento que no es de todos los días:
fecha, medicamento, enfermedad y observaciones (cifradas), **agrupado por enfermedad** —la de la
aplicación más reciente arriba, «Sin enfermedad» al final—. Tabla `aplicaciones_medicamento`.

- **Medicamentos de esta ficha y no diarios**, a las dos puntas: el `select` y `Rule::exists`. La
  enfermedad, de esta ficha. La fecha lleva `FechaNoFutura`.
- **Elegir el medicamento precarga su enfermedad**, editable. Por eso el formulario va entero con
  `v-model` (regla de la Etapa 10). «Otra aplicación» abre con el mismo medicamento y enfermedad.
- **No mueve los avisos del anual**: esos salen del día y mes del medicamento (decisión del usuario).
- `tratamiento_id` va con **cascada**, no `restrict`: con `restrict`, vaciar la papelera o eliminar la
  cuenta reventaría por estas filas. Un medicamento en la papelera saca su historial de la pantalla.
- ⚠️ El parámetro de ruta es **`{aplicacionMedicamento}`**, no `{aplicacion}`: ese ya es de las
  vacunas, y `BarridoDePrivacidadTest` arma cada parámetro por su nombre (con el mismo, medía las
  rutas con el id de una dosis de vacuna y daba 404).

## Claves

Usuario y contraseña de los sitios de salud de cada ficha (el portal de la obra social, el
laboratorio, la app de turnos), en `/claves`, en el menú general: se busca apurado y desde ahí
están las de toda la familia. Cada ficha además tiene su baldosa, que lleva al ancla
`#paciente-{id}`.

| Pieza                      | Qué hace                                                               |
| -------------------------- | ---------------------------------------------------------------------- |
| `Clave`                    | Registro clínico del paciente: sitio, usuario, clave y notas cifrados  |
| `ClaveController`          | Listado **sin la clave**, alta, edición, borrado, desbloquear, revelar |
| `lib/generadorDeClaves.ts` | Generador con `crypto.getRandomValues`, traído del proyecto Secretos   |
| `lib/portapapeles.ts`      | Copia y borra el portapapeles a los 30 s, traído de Secretos           |

### ⚠️ Sin clave maestra, a propósito (decisión del usuario)

El proyecto Secretos cifra en el navegador con una clave maestra (zero-knowledge). Acá no: una
clave maestra olvidada **se lleva todas las claves sin recuperación**, y no deja compartirlas
con un cuidador sin repartir esa clave. Van con el cast `encrypted`, como todo lo demás. Lo que
agrega protección es otra cosa:

- **La clave NO viaja nunca en los props de Inertia**, ni en el listado ni en el formulario de
  edición: sale de a una por `GET /claves/{clave}/revelar` (JSON, `no-store`). Un HTML de Inertia
  queda en el historial y en la memoria del navegador. Al editar, el campo vacío es "dejá la que
  está" —el mismo patrón de solo escritura que la casilla—. Y `$hidden = ['clave']` como red.
- **Ver o copiar pide la contraseña de la cuenta reconfirmada hace menos de 5 minutos**
  (`ClaveController::SEGUNDOS_DESBLOQUEO`), con `ConfirmarClaveSiLaTiene` —salteada para una
  cuenta de Google sin contraseña—. Sin confirmar, `revelar` contesta **423**, y la pantalla
  vuelve a ofrecer «Desbloquear». El prop `desbloqueado` solo decide qué botón se dibuja: lo que
  protege es el middleware. `revelar` lleva además `throttle:30,1`.
- **El lector ve sitio, usuario y notas, nunca la clave**: revelar pide `update`, no `view`.
  Propietario y cuidador sí (decisión del usuario).
- Una clave mostrada **se vuelve a tapar a los 30 s**, y el portapapeles se limpia a los 30 s
  si sigue teniendo la misma clave.

⚠️ **Copiar le pasa a `copiarSecreto()` la PROMESA de la clave, no la clave.** La clave se pide
al servidor recién al tocar «Copiar», y Safari en iOS rechaza un `writeText()` que llega después
de un `await`: considera que el toque ya terminó. Un `ClipboardItem` con una promesa adentro se
escribe dentro del mismo toque. Sin iPhone real, esto queda verificado solo en Chrome.

- **Sin soft deletes ni UNIQUE**, como la casilla: si se guarda una contraseña, borrar borra. Sin
  UNIQUE no hace falta índice ciego (`indicesCiegos()` devuelve `[]`): dos cuentas en el mismo
  sitio son un caso real.
- **La descarga de datos trae las claves descifradas**, con la contraseña: son datos de la
  persona. Van aparte de `SECCIONES` porque `fila()` respeta el `$hidden`. El `LEEME.txt` lo avisa.
- El formulario va **todo con `v-model`**: «Generar una clave» cambia estado local (regla de la
  Etapa 10). El input lleva `autocomplete="new-password"` para que el navegador no ofrezca la
  contraseña de MiSalud.
- El generador saca los caracteres que se confunden (`O0Il1|`) y garantiza los cuatro grupos:
  muchos portales rechazan una clave sin símbolo, y el rechazo llega recién al pegarla.
- ⚠️ En `BarridoDePrivacidadTest` la pasada del extraño corre **con la contraseña confirmada en
  la sesión**: las rutas de Claves la piden antes de llegar a la Policy, y sin eso contestarían
  "confirmá tu contraseña" en vez del 403 que el barrido tiene que ver.

## Consultas y grabaciones

Una **consulta** es la visita al médico: cuándo, con quién, por qué y **qué se dijo**. Completa el
circuito que faltaba —el turno es lo que se agenda antes, el estudio el resultado de después— y
es donde queda lo que el médico explicó, que es justo lo que se olvida saliendo del consultorio.
Pantalla por paciente en `/pacientes/{paciente}/consultas`.

- **`fecha_hora` es el tercer `datetime` que carga una persona**: `aUtc()` al guardar (en
  `ConsultaGuardarRequest::fechaHoraEnUtc()`), `enSuZona()` al mostrar, precarga desde el
  servidor. **No puede ser futura**, con los cinco minutos de gracia de una medición: lo que
  todavía no pasó es un turno, y el error lo dice.
- Las cuatro FK (médico, centro, enfermedad, turno) son metadato: `nullOnDelete`. Médico y centro
  están en los `usos()` de su catálogo, así que no se pueden borrar si una consulta los usa.
  Enfermedad y turno tienen que ser **de la misma ficha**.
- `cobertura_id`, que traía el plan, no se creó: nada lo usaba.
- La ficha de cada enfermedad muestra las consultas que se hicieron por ella (cuándo y con
  quién), con el enlace a la pantalla de consultas.

### ⚠️ El audio se guarda SIN cifrar, y es una decisión del usuario

Es la **única excepción** a "todo el contenido clínico cifrado", y la declara un solo lugar:
`TipoAdjunto::seGuardaCifrado()`, falso solo para `audio_consulta`. El motivo es iOS: el cifrado
de `ArchivoService` no es _seekable_, obliga a servir el archivo entero, y **iOS Safari no
reproduce un `<audio>` sin `Range`** —el play queda muerto, sin error—. Además no se podría
adelantar, y 40 minutos se descifrarían enteros en memoria en cada pedido. Las otras dos salidas
del plan (cifrar por bloques con `206` a mano, o reproducir sin adelantar) se descartaron.

- Lo protege lo mismo que a cualquier adjunto servido por controlador: **autorización y un
  nombre aleatorio**. `nombre_original` y `descripcion` **siguen cifrados** en la base.
- Se sirve con `BinaryFileResponse` (`AdjuntoController::respuestaDeAudio()`), que contesta
  `206 Partial Content` cuando llega un `Range`, sin escribirlo a mano. Mismos cerrojos que el
  resto: `nosniff`, `CSP: sandbox`, `no-store`.
- Se guarda **por stream** (`putFileAs`), sin leerlo a memoria: es la otra mitad de no cifrarlo.
- ⚠️ **`ArchivoService::contenido()` rechaza un audio y `rutaSinCifrar()` rechaza lo cifrado.**
  Confundirlos serviría el ciphertext como si fuera el archivo, o intentaría descifrar un m4a.
- ⚠️ **La subida genérica de documentos NO acepta `audio_consulta`** (`Rule::enum()->except`): ese
  camino cifra, y un PDF subido con ese tipo quedaría cifrado y marcado como claro. Las
  grabaciones tienen ruta y FormRequest propios (`AudioStoreRequest`).
- **Borrar la consulta borra sus grabaciones del disco**, aunque la consulta vaya a la papelera:
  un audio en claro que queda después de que alguien lo "borró" es justo lo que no espera.

### Qué audio se acepta

Se exigen **la extensión y el contenido** (finfo), las dos: la extensión decide el
`Content-Type` con el que se sirve, y el contenido no lo elige quien sube. Medido con archivos
reales generados con ffmpeg:

| Extensión | finfo dice                                     | Se sirve como |
| --------- | ---------------------------------------------- | ------------- |
| `m4a`     | `audio/x-m4a`, o `video/mp4` según el grabador | `audio/mp4`   |
| `mp3`     | `audio/mpeg`                                   | `audio/mpeg`  |
| `aac`     | `audio/x-hx-aac-adts`                          | `audio/aac`   |
| `wav`     | `audio/x-wav`                                  | `audio/wav`   |

Ni ogg ni webm: en un iPhone viejo no suenan y no avisan. **Hasta 64 MB**, dicho en pantalla
**antes** de subir. ⚠️ En producción mandan también `upload_max_filesize` y `post_max_size` del
hosting: si son más chicos, cortan la subida antes de la validación. Revisarlos en el deploy.

**La duración la mide el navegador** antes de subir (`loadedmetadata` sobre el archivo elegido) y
viaja en `duracion_segundos`: en el hosting no hay `ffprobe`, y es un dato solo para mostrar. Si
no se puede leer, la grabación se guarda igual, sin duración.

**Una grabación no se ofrece para mandar por mail**: 40 minutos superan el tope de 15 MB del
envío. Las consultas no están en `DocumentosEnviables`.

### El reproductor: uno solo, en el layout

`useReproductor` (estado **en el módulo**, con un solo elemento `Audio`) y `Reproductor.vue`
montado en `AppSidebarLayout`, no en una página: la navegación reemplaza la página pero no el
layout, así que **la grabación sigue sonando al cambiar de pantalla**.

- **`sticky bottom-0` al final de la columna del contenido, no `fixed`** sobre toda la pantalla:
  en escritorio no tapa el pie de la barra lateral (el menú de la cuenta), y como ocupa su propio
  lugar, el final de cada página queda arriba de ella. `mt-auto` la baja al fondo en una página
  corta.
- **Los avisos suben cuando está abierto**: publica su alto en `--alto-reproductor` y el
  `mobile-offset` del Toaster lo suma. En el celular los avisos salen abajo, donde está la barra.
- Controles a 44 px reales; atrasar y adelantar 15 s; velocidad 0,75 / 1 / 1,25 / 1,5.
- **Media Session**: título en la pantalla bloqueada y control desde los auriculares; una
  consulta de 40 minutos no se escucha con la pantalla prendida.
- Borrar lo que está sonando **cierra el reproductor**: si no, sonaría algo que ya no existe.

⚠️ **El formulario de la consulta va entero con `v-model`.** El reproductor cambia de estado
mientras suena, y cada cambio redibuja la pantalla: con `:value`, eso pisa lo tipeado. Y el caso
de uso es justamente escuchar la grabación mientras se escriben las notas. Es la regla de la
Etapa 10, con un "campo con estado" que esta vez no es un campo. Lo cuida la verificación en
Chrome: tipear, pausar, y que el texto siga ahí.

**"Grabaciones"** (`/pacientes/{paciente}/grabaciones`) es una vista sobre los adjuntos de audio
de las consultas, no una tabla: duplicarla dejaría el mismo archivo listado en dos lados.

⚠️ **Lo que no está verificado: un iPhone real** (paso 16.0 del plan). Chrome confirma el `206`
y que suena, pero que iOS Safari reproduzca y adelante solo se ve en el aparato.

## Cobertura médica

`coberturas` es tabla propia y no columnas en `pacientes`: mucha gente tiene obra social y
prepaga **a la vez**, los planes cambian y la credencial vieja sigue sirviendo para un
reintegro, y cada cobertura tiene su propio número de afiliado. Primer modelo del dominio
que combina `CifraDatos` y `PerteneceAPaciente` a la vez —las dos piezas conviven sin
fricción porque resuelven cosas distintas—.

- **La credencial cuelga de la COBERTURA, no del paciente**: son adjuntos tipo `credencial`
  (frente y dorso), por la misma relación `TieneAdjuntos` que usa `Paciente`. `Cobertura`
  también sube por `pacienteDelRegistro()` vía `belongsTo(Paciente::class)`, así que
  `RegistroClinicoPolicy` la cubre sin ningún caso especial.
- `entidad_hash` lleva **UNIQUE por `paciente_id`**: no puede haber dos coberturas de "OSDE"
  para el mismo paciente. Es el primer UNIQUE sobre un índice ciego que hizo falta validar
  en el FormRequest — ver `IndiceCiegoUnico` más arriba.
- **`activa` puede convivir varias a la vez** (obra social + prepaga): no es una bandera
  exclusiva. Es la que se ofrece por defecto al cargar un estudio o un turno, y la única que
  el dashboard ofrece como acceso rápido — una cobertura dada de baja no se muestra ahí:
  mostrarla invitaría a presentar en un mostrador una credencial que ya no sirve.
- El panel de UI vive en `pacientes/PanelCobertura.vue`, **componente propio y no adentro de
  `pacientes/Index.vue`**: ahí conviven tres formularios (alta, edición de una cobertura
  puntual, subida de credencial) y cada paciente puede tener varias coberturas. Es este
  componente el que abre y cierra su propio `Sheet` —mismo patrón que `VisorDocumento.vue`
  con su `Dialog`—, y le avisa al padre qué documento abrir por un evento (`verDocumento`) en
  vez de montar su propio visor: sigue habiendo **uno solo** para toda la pantalla.

### Borrar borra: sin papelera

Decidido por el usuario, igual que en los catálogos. Con papelera, una cobertura borrada seguía
ocupando su `entidad_hash` en el `UNIQUE(paciente_id, entidad_hash)`; `IndiceCiegoUnico` no mira
la papelera, así que la validación daba el OK y la base rechazaba la nueva: **volver a cargar
"OSDE" daba un 500**. Medido contra MySQL. Lo mismo con una alergia y su `sustancia_hash`.

Y la papelera no le servía a nadie: **no había ninguna pantalla ni ruta para restaurar**. Los
datos quedaban guardados, cifrados e irrecuperables, y lo único que lograban era trabar la
recarga.

- **Borrar una cobertura se lleva su credencial**: primero el disco, después las filas, con
  `ArchivoService::borrarTodosDe()`, el mismo que usan los catálogos.
- **Para "ya no la uso" está destildar "Cobertura activa"**, que la deja en el historial (sirve
  para un reintegro) y la saca del panel. El diálogo de borrar lo dice: borrar queda para lo que
  se cargó mal.
- La migración que sacó `deleted_at` **borró de verdad lo que ya estaba en la papelera**,
  credenciales incluidas. No tiene vuelta atrás, a propósito.
- ⚠️ **Antes de sumar papelera a otra tabla con un UNIQUE sobre un índice ciego**, hay que resolver
  esto mismo: o la validación mira la papelera y ofrece restaurar, o borrar borra. Las recetas son
  el caso opuesto a propósito: ahí la papelera _tiene_ que ocupar el hash, para que lo borrado no
  se reimporte.

## Panel principal (dashboard)

`DashboardController` resuelve el **paciente activo**: `session('paciente_activo_id')` si
hay uno válido y accesible, si no el primero por nombre —mismo orden que
`PacienteController::index`—. Con más de una ficha, **el selector va arriba de todo**: botones
con `aria-pressed` y no un desplegable, porque se ven todas las opciones de un vistazo y se elige
con un toque. La elección vive en la sesión (`PUT /paciente-activo/{paciente}`, que autoriza
`view`), así que sobrevive a recargar.

Las tarjetas van **en el orden de la urgencia con la que se buscan**: credencial (se muestra en
un mostrador con alguien esperando), próximos turnos, recetas sin usar, tratamientos activos,
estudios por hacer, próximas vacunas y últimas mediciones. Cada una trae **pocas filas y el
total** ("y 2 más") con su enlace a la pantalla: el panel orienta, no reemplaza. Sin datos dice
"Sin datos" (regla 2), y ningún valor lleva color ni juicio (regla 1).

- **Las recetas son la única tarjeta que no es de la ficha**: cuelgan de la casilla del usuario
  (ver "Lo que queda afuera del 12.2"), así que la tarjeta lo dice y no cambia al elegir otra
  ficha. Sin casilla ni recetas, no aparece: una cuenta que nunca usó el módulo no necesita un
  "sin datos" de algo que no configuró.
- **Los criterios son los de cada pantalla, no copias parecidas**: la próxima vacuna es la de la
  **última** dosis de cada vacuna (como el observer del aviso), y la última medición sale por
  `SeriesDeMediciones::serializar()`, así "72,5" se ve igual acá que en su pantalla.
- `proxima_dosis` es fecha de calendario: se compara contra `hoyCalendario()`, no `hoy()`.
- **Las relaciones se cargan solo para la ficha elegida.** Antes se traían las coberturas y los
  tratamientos de todos los pacientes para mostrar los de uno.

## Visor de documentos

Un solo `VisorDocumento.vue` a pantalla completa para imágenes **y PDFs**, con X propia.

- **`pdfjs-dist`, no `<iframe>` ni `<embed>`.** El visor nativo dentro de un iframe **no
  funciona en iOS Safari**: muestra la primera página o nada, sin dar error. Es el caso que más
  importa, porque la app se usa desde el celular.
- Entra por **`import()` dinámico**, solo al abrir un PDF: pesa cerca de un mega y no puede
  estar en el bundle inicial de una app que se abre en una sala de espera con mala señal.
- **X propia, grande y con fondo opaco.** La del `DialogContent` va con `opacity-70` y sin área
  táctil: sobre un PDF blanco o una radiografía oscura no se ve y en el celular no se acierta.
- **Uno solo por pantalla, fuera de cualquier `v-for`**: uno por archivo multiplicaría los
  overlays y los focus traps de reka-ui por la cantidad de documentos.
- ⚠️ **No se abre desde adentro de un panel lateral.** Documentos de la ficha era un `Sheet`, y
  el visor quedaba como una capa modal encima de otra del mismo nivel: el usuario lo reportó como
  "no se abre a pantalla completa ni tiene botón de cerrar". Por eso Documentos pasó a pantalla
  propia (`/pacientes/{paciente}/documentos`, `DocumentoController`), igual que las demás secciones.
  Verificado en Chrome: el visor mide lo mismo que el viewport y la X (50 px) es lo que queda bajo
  el dedo.
- ⚠️ **El visor va en `z-[60]`, por encima de los paneles (`z-50`).** La credencial de una
  cobertura sí se sigue abriendo desde su panel, y ahí estaba el mismo bug medido: al mismo nivel,
  `elementFromPoint` sobre la X devolvía el `sheet-overlay` del panel. Con `z-[60]` la X queda
  arriba y cierra.

### Los adjuntos de un registro: una pastilla, no el nombre del archivo

En órdenes, estudios, recetas, anteojos, vacunas y la credencial, cada archivo se muestra como una
pastilla «Imagen» / «PDF» / «Archivo» que abre el visor (`BotonDeArchivo.vue`, pedido del usuario):
"IMG_20261023_174606.jpg" no le dice nada a nadie. Con varios del mismo tipo van numerados
(«Imagen 1», «Imagen 2»), y el nombre real queda en el nombre accesible. **Documentos de la ficha
sigue mostrando el nombre**: ahí lo escribe la persona y es lo que distingue uno de otro.

### Documentos de la ficha

- **Nombre y descripción, opcionales** (`adjuntos.titulo`, cifrado, y `descripcion`, que ya
  existía pero ningún formulario pedía). Sin nombre se muestra el del archivo
  (`Adjunto::nombreVisible()`). Con varios archivos y un solo nombre, cada uno lleva su número
  («Análisis (1 de 2)»): tres documentos que se llaman igual no se distinguen.
- Se editan después por `PUT adjuntos/{adjunto}` (`AdjuntoActualizarRequest`), sin archivo: pide
  `update` del adjunto, que delega en su dueño.
- `Adjunto::paraLista()` es la forma única en que viaja un documento a la pantalla.
- **Las fotos se pueden girar** de a 90° desde el visor («Girar a la izquierda / a la derecha»),
  y queda guardado: `PUT adjuntos/{adjunto}/girar` pide `update` del adjunto, `GiradorDeImagenes`
  gira con GD (JPEG, PNG y WebP; HEIC no, GD no lo lee) y `ArchivoService::reemplazarContenido()`
  escribe cifrado en una **ruta nueva** antes de borrar la vieja. La pantalla lo ofrece pasándole
  `puede-girar` al visor y el documento con `id` y `girable` (`Adjunto::paraLista()`; hoy en
  Medicamentos y Documentos).
    - ⚠️ **Antes de girar se aplica la orientación EXIF.** El celular guarda los píxeles como salen
      del sensor y anota en el EXIF cómo mostrarlos; GD lo ignora y al escribir lo descarta, así que
      sin ese paso la foto saltaría a otra orientación además de la pedida.
    - ⚠️ **La URL lleva `?v=`** (`Adjunto::version()`, sale de la ruta): con el mismo `src` el navegador
      no vuelve a pedir la foto girada. El visor suma además su propio contador, porque la página
      guarda el documento que abrió con la URL de ese momento.
- **`object-contain`, nunca `cover`**: recortar algo que la persona abrió para leer es perder
  justo lo que fue a ver.
- **Se cierra antes de borrar** lo que está mostrando, o queda con un `src` que ya da 404.
- Se usan las primitivas de **reka-ui directo** y no el `DialogContent` de `ui/dialog`: ese
  trae `max-w-lg`, bordes redondeados y padding, que es lo contrario de una pantalla
  completa. De reka-ui interesan el foco atrapado, el Esc y el bloqueo del scroll.
- **El worker de pdf.js entra por `?worker` y se pasa por `workerPort`**, no por una URL en
  `workerSrc`. Las dos formas andan —está probado en Chrome con las dos—; esta no depende de
  que la URL se resuelva bien en tiempo de ejecución, que es una cosa menos que puede quedar
  mal detrás del CDN o con otro `base`.
- ⚠️ **Lo que se destruye al cerrar es la TAREA DE CARGA, no el documento.**
  `PDFDocumentProxy` tuvo un `destroy()` hasta pdf.js 5 y en 6 ya no lo tiene: llamarlo tira
  `destroy is not a function`, que no se ve en pantalla pero deja el worker y el documento
  vivos —un PDF filtrado por cada uno que se abra—. `loadingTask.destroy()` es la API
  documentada y la única que sobrevivió a las dos versiones. Apareció al subir a pdf.js 6 por
  un aviso de seguridad, y lo delató el `console.error` que mira `npm run revisar:visor`.
- **El canvas se dibuja a la densidad real del dispositivo y se baja por CSS.** Sin eso, en
  un celular con pantalla densa el texto del PDF se ve borroso justo en el aparato con el
  que más se lo mira.
- **`nextTick` antes de dibujar.** El `<canvas>` vive dentro del portal del diálogo, que Vue
  monta recién después de que el documento deje de ser `null`: sin esperar, la referencia
  todavía es `null`, el dibujo se va sin hacer nada y —como la página ya valía 1— su `watch`
  tampoco dispara. Queda además un `watch` sobre la referencia del canvas, por el otro lado.
- **Hay un tope de tiempo (45 s) para abrir.** Un visor que gira para siempre es peor que uno
  que dice que no pudo: sin el tope, cualquier cuelgue se lee como "se colgó la app" y no
  ofrece ninguna salida.

### Para subir: `SubirArchivo.vue`

- **Sin `capture`.** Tentaba ponerle `capture="environment"` para que abriera la cámara
  directo, pero `capture` **fuerza** la cámara y de paso **anula el `multiple`**. Sin él, el
  selector del celular ya ofrece cámara, galería y archivos, que es lo que hace falta para el
  caso más común: un PDF que llegó por mail.
- ⚠️ **Cada instancia tiene su propio `id` (`useId()`), nunca el `name`.** El botón es un
  `<label for>`, y con el `name` como id, dos `SubirArchivo` en la misma pantalla (una credencial
  por cobertura) compartían el id `archivos[]`: tocar «Elegir» en la segunda cobertura abría el
  input de la **primera**, y la segunda se mandaba vacía con «Elegí al menos un archivo.». Lo
  reportó el usuario en producción. Un script que carga el archivo directo en el input no lo ve:
  hay que tocar el botón (`waitForFileChooser`).
- El botón es un `<label>`: el toque abre el selector sin JavaScript de por medio, y el
  `<input type="file">` real queda oculto pero presente dentro del `<Form>`.
- **Sacar un archivo de la lista obliga a reconstruir un `DataTransfer`** y reasignarle
  `files` al input: esa lista es de solo lectura, así que sacarlo del array de Vue no alcanza
  —el archivo se seguiría enviando igual—.
- El aviso de "pesa demasiado" va **al lado del campo y no en un toast**: es un error de
  campo, y un toast obligaría a memorizar cuál de los archivos estaba mal.

### Verificarlo

`npm run revisar:visor` sube un PDF de dos páginas y comprueba en un Chrome real que pdf.js
lo **dibuje** —mira los píxeles del canvas, no que el canvas exista—, que reconozca las dos
páginas, que la X llegue a 44 px y que cierre.

⚠️ **No alcanza con que el `<canvas>` tenga ancho: mide 300×150 por defecto.** Esperar por
`canvas.width > 0` es una espera que no espera nada y da todo por bueno al instante. Hay que
esperar a que desaparezca el cartel de "Abriendo el documento".

⚠️ **Nada de esto reemplaza probarlo en un iPhone real**, que es el caso que define al visor
y del que Chrome headless no puede decir nada.

## Marca

La marca definitiva la trajo el usuario: **la cruz blanca con un corazón naranja (`#e4572e`)
sobre un cuadrado verde azulado (`#0e6b6b`)**, en dos imágenes que viven en `public/img/`:

| Archivo                            | Dónde va                                                 |
| ---------------------------------- | -------------------------------------------------------- |
| `mi-salud-icono.webp`              | Menú del celular, barra lateral contraída, favicon y PWA |
| `mi-salud-logo-nombre.webp`        | Barra lateral de escritorio, ingreso y registro          |
| `mi-salud-logo-nombre-oscuro.webp` | Lo mismo en modo oscuro. **Generada**, no se edita       |

`AppLogoIcon` es el ícono solo, `LogoConNombre` el logo con el nombre (con las dos variantes y
`dark:hidden`/`dark:block`), y `AppLogo` elige: ícono en el celular y con la barra contraída,
logo con nombre en escritorio.

- **El texto del logo es del mismo verde azulado que el ícono**, que sobre el fondo oscuro de la
  app casi no se lee. La variante oscura aclara **solo el texto** (`#cdeae6`) y deja el ícono
  idéntico; el corte entre ícono y texto lo busca el generador (la primera franja vacía después
  del ícono), no está fijado a mano. Un `filter: invert()` también habría dado vuelta el ícono.
- `npm run generar:iconos` parte de esas dos imágenes y produce los íconos de la PWA, el
  maskable, el `apple-touch-icon`, los favicons (PNG de 32 y 48: ya no hay `favicon.svg`, la
  marca es una imagen) y la variante oscura. El maskable y el de iOS pintan el fondo de la marca
  y el ícono encima: las esquinas redondeadas se funden con el fondo, y la cruz ocupa un 53% del
  lado, adentro de la zona segura del 80%.
- `theme-color` y el `theme_color` del manifest son el verde azulado de la marca. **El primario
  de la interfaz sigue siendo el violeta** de la paleta pastel (ver "Diseño visual").

Cambiar la marca son dos pasos: reemplazar las dos imágenes y correr `npm run generar:iconos`. Y
después **subir los tres números de versión** —`CACHE` en `sw.js`, el `?v=` del blade y el del
manifest—, o se sigue viendo el ícono viejo: son tres cachés distintas y ninguna se limpia sola.
Van en `v2` desde este cambio.

## Caché de las respuestas de Inertia

Una misma URL contesta **dos cuerpos distintos** según el header `X-Inertia`: el HTML de
arranque, o el JSON de la página. Lo único que las separa para una caché es `Vary: X-Inertia`
— y el CDN de Hostinger lo **borra** al comprimir con brotli, que es lo que pide cualquier
navegador real. Sin ese header, y con el `Cache-Control: no-cache` que Symfony pone por
defecto, el navegador guarda el JSON bajo la URL de la página. Cuando Chrome descarta una
pestaña inactiva y después la restaura, esa navegación es de historial y reusa lo guardado
**sin revalidar**: aparece el JSON crudo en pantalla y la app no arranca.

- El arreglo vive en `HandleInertiaRequests::handle()`: `Cache-Control: no-store` cuando la
  petición trae `X-Inertia`, y `Vary: X-Inertia, Accept-Encoding` siempre.
- **`no-cache` no alcanza:** permite guardar y solo obliga a revalidar, y la navegación de
  historial es justamente la que saltea la revalidación.
- **Nunca poner `no-store` en el documento HTML.** Chrome desactiva el back/forward cache de
  las páginas que lo traen y cada "atrás" pasa a ser una ida completa a la red. No da ningún
  síntoma: lo cuida un test.
- El `sw.js` lleva además una red de seguridad para las entradas que ya quedaron guardadas en
  los navegadores. Detalle completo en la skill `inertia-json-crudo`.

## Modo demo

La copia de pablomandile es la demo del portfolio. **Todo actúa solo con `APP_DEMO=true`**: el
mismo código va a la productiva, apagado, y `DemoModeTest` cuida las dos puntas. Es el patrón de
mibilletera (skill `migrar-a-bambudev`).

| Pieza             | Qué hace                                                                 |
| ----------------- | ------------------------------------------------------------------------ |
| `config/demo.php` | El flag y los datos de acceso (`demo@pablomandile.com.ar` / `demo1234`)  |
| `ProtegerDemo`    | Sin registro, Google ni recuperar clave; la cuenta no se toca; sin mails |
| `DemoSeeder`      | La familia inventada, con sus archivos de ejemplo                        |
| `demo:reset`      | Base de cero, disco privado vacío, semillas. A las 04:00 de Argentina    |

- ⚠️ **2FA y passkeys se rechazan** (también por fetch, con un 403): la cuenta la comparten todos
  los visitantes, y uno que los active deja afuera a los demás hasta el reset.
- **Invitar, mandar documentos y pedir medicamentos vuelven con un aviso** y no registran nada
  (decisión del usuario). Además el `.env` de la demo va con `MAIL_MAILER=log`, por las dudas.
- **La demo no lee ningún buzón ni manda avisos**: el scheduler saltea `procesar-buzon` y
  `enviar-recordatorios` con el flag, aunque el `.env` tenga algo cargado.
- **La familia**: Ana (la cuenta, con su ficha como principal), su padre Roberto (la ficha más
  cargada: presión de un año, tres laboratorios para la evolución, dos recetas de anteojos,
  turnos con aviso) y su hijo Tomás (el carnet de vacunas). Laura, otra cuenta con una clave que
  nadie conoce, le comparte a Ana la ficha de la abuela Elena como cuidadora: así se ven las
  solapas «De Elena».
- **Fechas relativas a hoy, y lo pasado desde ayer**: el reset corre de madrugada, y una medición
  "de hoy a las 8" todavía sería futura.
- **Los archivos se generan**: un PDF de una página escrito a mano (Helvetica en WinAnsi, que
  pdf.js dibuja con tildes y eñes) y la credencial como PNG con GD. Se guardan cifrados con
  `ArchivoService::guardarContenido()`, como los del buzón.
- `demo:reset` borra **todo** el disco privado y no una lista de carpetas: cada dueño de archivos
  tiene la suya, y una lista dejaría afuera al próximo.
- ⚠️ **`demo:reset` levanta `prohibitDestructiveCommands` para sí mismo.** `AppServiceProvider`
  prohíbe `migrate:fresh` en producción, y la demo corre con `APP_ENV=production`. La primera
  corrida en el server se encontró eso: `migrate:fresh` contestó con un aviso, el comando siguió
  de largo, borró los archivos y sembró la demo **encima** de los datos que había. Ahora corta si
  la base no se vació. Los tests no lo ven: corren en `testing`.
- **Nunca correr `demo:reset` contra la productiva**: se niega sin el flag, pero no se prueba ahí.

## Reglas de negocio

1. **El sistema registra, no aconseja.** Ninguna recomendación clínica, ningún semáforo que
   diga si un valor "está mal". Se muestra el valor y su rango de referencia; interpretar es
   del médico.
2. Sin datos se dice **"sin datos"**, no se infiere nada.
3. Los cálculos de próxima fecha son sugerencias precargadas, **siempre editables**.
4. La **edad no se guarda**: se deriva de `pacientes.fecha_nacimiento`. Guardarla como
   medición la deja vieja al día siguiente. Lo mismo el IMC, que sale de peso y altura.
5. Los catálogos con `usuario_id` NULL son semilla compartida: no se editan, se duplican.

## Sondas: lo que se verificó contra el server real

Dos riesgos se midieron antes de construir encima, no después.

### IMAP saliente — despejado

`php artisan misalud:sonda-imap` abre la conexión y lee el saludo, **sin usar credenciales**.
Corrido en el hosting compartido (23/09/2026):

|                                   |                                                      |
| --------------------------------- | ---------------------------------------------------- |
| `imap.gmail.com:993`              | **abierto**, 120 ms, `* OK Gimap ready for requests` |
| `imap.gmail.com:143`              | bloqueado (timeout) — no importa, se usa TLS         |
| `smtp.gmail.com:587`              | abierto, 131 ms                                      |
| PHP del server                    | 8.4.19 en `/opt/alt/php84/usr/bin/php`               |
| Extensiones de `webklex/php-imap` | las siete, presentes                                 |

Era el riesgo que podía tumbar el módulo de recetas entero: muchos hostings compartidos
bloquean todo lo saliente menos 80/443/587. **No hace falta `ext-imap`** — PHP 8.4 la sacó del
core y el paquete habla el protocolo por sockets.

El comando queda como diagnóstico: cuando la sincronización deje de andar, separa "es la red"
de "son las credenciales o el código" sin tocar una casilla.

### Cifrado sobre MySQL — despejado

El grueso de la suite corre en sqlite en memoria, que es permisivo con cosas que MySQL
rechaza. `CifradoEnMysqlTest` va contra el motor real y verifica el round-trip con acentos y
eñes, que lo guardado sea ilegible, que el `UNIQUE` sobre `char(64)` frene el duplicado, que
una nota de 8 KB no se trunque y que el payload **no entre en un `varchar(255)`**.

Se saltea solo si no hay MySQL a mano. **Ojo con `phpunit.xml`**: fija `DB_DATABASE=:memory:`
y eso pisa también el nombre de base de la conexión MySQL, que queda apuntando a una base
llamada `:memory:`. El test lo corrige antes de conectar; sin eso se saltea siempre y parece
que no hay MySQL.

## Comandos

```bash
composer ci:check         # TODO lo que corre el CI: formato, lint, tipos, PHPStan y tests
php artisan test          # Pest
./vendor/bin/pint         # formato PHP
npm run check:fix         # formato + lint del front
npm run types:check       # vue-tsc
npm run dev               # Vite
npm run revisar:mobile    # desborde y 44 px en 21 pantallas (8 por ficha) + menú al navegar
npm run revisar:pwa       # el veredicto de instalabilidad de Chrome, no "se ve el botón"
npm run revisar:visor     # sube un PDF y verifica que pdf.js lo dibuje de verdad
npm run generar:iconos    # íconos de la PWA, favicons y logo oscuro desde public/img/

php artisan misalud:enviar-recordatorios --seco   # qué avisos saldrían, sin mandar nada
php artisan misalud:procesar-buzon --seco    # qué haría con cada mail, sin guardar ni contestar
php artisan misalud:sonda-imap   # ¿sale el 993 desde acá?
php artisan misalud:recifrar     # rotar APP_KEY (--seco para ensayar)
php artisan wayfinder:generate --with-form   # SIEMPRE con --with-form
```

**Antes de pushear, correr `composer ci:check`** — es exactamente lo que corre el CI.

⚠️ **`wayfinder:generate` sin `--with-form` rompe toda la app.** El plugin de Vite
lo corre con `formVariants: true`; a mano, el default es sin ellas, y regenera los
archivos **sin** los `.form()` que usa cada `<Form>` de Inertia. No falla al
generar: lo descubre `vue-tsc` con veinte errores de golpe en archivos que nadie
tocó. Normalmente no hace falta correrlo a mano: `npm run dev` y `npm run build`
lo hacen bien solos.

MySQL local lo levanta Laragon. Si no está corriendo, `artisan migrate` falla con
"Can't connect to MySQL server".

## Estado

Hecho: andamiaje (Laravel 13 + Inertia 3 + Fortify + Wayfinder, MySQL, Pest 4), todo el texto
visible en español rioplatense, y la capa de cifrado (`CifraDatos`, `CifraCampos`,
`ConsultaVigilada`, `misalud:recifrar` y su guardia), las dos sondas de riesgo despejadas y
el tamaño de letra completo con su pantalla, el layout con menú hamburguesa que se cierra
al navegar, y los avisos en toast.

La PWA está instalable —Chrome lo confirma— con `sw.js` propio, manifest con
`orientation: any`, set de íconos generado y botón de instalar. El parche de caché de
Inertia está aplicado y probado contra un servidor real: `no-store` en la respuesta XHR,
`no-cache` (cacheable) en el HTML, `Vary` en las dos, y la red de seguridad en el service
worker para las entradas que ya hubieran quedado mal guardadas antes del parche.

Falta de la Etapa 1: verificar a mano en un navegador real el caso "pestaña descartada y
restaurada" (chrome://discards) — la emulación offline de Puppeteer no es confiable para
este caso puntual, así que no quedó cubierto por script.

Etapa 2 completa: esquema de pacientes, autorización por rol y CRUD con pantallas
(sheets para crear/editar, dialog para borrar), e ingreso con Google, con sus reglas
de vinculación de cuentas y todo lo que se desprende de una cuenta sin contraseña.
El redirect URI de producción ya está cargado en Google Cloud Console y verificado
—Google lo acepta, sin necesidad de tener el sitio desplegado (ver `docs/google-oauth.md`
para el chequeo por consola)—. El ingreso con Google queda **apagado en local a propósito**:
solo está registrado el redirect de producción.

Las **áreas táctiles de 44 px** ya se cumplen en las nueve pantallas que hay, en los
tres tamaños de letra, y lo cuida `npm run revisar:mobile`. El chequeo mide el alto
**efectivo** con `elementFromPoint` y no la caja del elemento: un checkbox de 16 px
con el área expandida por un pseudo-elemento se toca bien y su caja igual mide 16,
así que medir cajas daría por malo lo que está bien y —peor— por bueno lo que un
`class` de más dejó tapado.

⚠️ **`elementFromPoint` no ve nada fuera de la ventana**, y el script medía sin hacer scroll: un
control debajo del borde se medía solo por su caja. Un botón pasaba igual (su caja ya mide 44); un
checkbox daba falla sin estar mal. Apareció con las casillas de las etapas del pedido, que son las
primeras en quedar debajo del borde. Ahora cada control se centra antes de medirlo.

Nota pendiente: `ProfileController::update` usa `Inertia::flash('toast', ...)`, un
mecanismo de Inertia que no está conectado a nuestro sistema de toasts (que mira
`page.props.flash.exito`/`.error`, poblado por `session()->flash()`). Guardar el
perfil hoy no muestra ningún aviso. Es código heredado del starter kit, sin tocar.

Etapa 3 hecha: `ArchivoService` con el cifrado en disco, la tabla polimórfica de
adjuntos, `RegistroClinicoPolicy` sobre `PerteneceAPaciente`, `SubirArchivo.vue`,
`VisorDocumento.vue` con pdf.js, y todo eso ya conectado a la ficha del paciente
—que es lo que lo vuelve verificable en un navegador y no código sin usar—.

Etapa 4 hecha: `coberturas` con su CRUD en `PanelCobertura.vue`, credencial (frente y
dorso) como adjuntos colgados de la cobertura, y el acceso rápido a un toque desde el
panel principal. Encontrado a mano y no por ningún test —ver la regla del checkbox más
arriba, en Backend—: la creación fallaba en silencio por un `boolean` que rechazaba el
`"on"` de un checkbox real, sin ningún cartel en pantalla porque le faltaba su
`InputError`. Los 20 tests de Pest pasaban igual, porque ninguno mandaba el string `"on"`
—mandaban `true` de PHP o directamente omitían el campo—.

⚠️ **`artisan serve` puede dejar procesos zombis si se lo interrumpe a mano.** Durante la
verificación de esta etapa hubo hasta ocho procesos distintos escuchando en el mismo
puerto a la vez, sobrevivientes de arranques anteriores: las requests se repartían entre
ellos al azar, y el síntoma se leía como "a veces guarda, a veces no" —parecía el bug del
checkbox multiplicado—. `netstat -ano | grep ":8001"` lo delata; hay que matar todos los
PID antes de levantar uno limpio.

A pedido del usuario, después de cerrada la Etapa 4: la credencial se cachea en el service
worker para verse sin señal —la única excepción a "los datos clínicos no se cachean",
acotada por el servidor y no por el cliente (`GET /credenciales/{adjunto}`, ver PWA más
arriba)—. Verificado en Chrome real con `page.setOfflineMode(true)`: se cachea al verla
online, sirve sin red, y se olvida al borrar la credencial o la cobertura entera.

Etapa 5.1 hecha: el patrón de catálogos completo -`EsCatalogo`, `DeCatalogo`,
`CatalogoPolicy`, `CatalogoBaseController`- con **médicos** como primero, la regla
de las semillas (se ven, no se editan, se duplican) y la unicidad por índice ciego
acotada al usuario. Los pasos 5.2 y 5.3 copian esto sin decidir nada: la sección
**Catálogos** de más arriba tiene la receta de cinco archivos.

La autorización de los adjuntos pasó a **delegar en su dueño** (ver la sección de
adjuntos más arriba). Era la deuda que dejaba la Etapa 3 y había que saldarla antes
del paso 5.3: el prospecto de un medicamento cuelga de un catálogo, no de un
paciente, y la cadena vieja lo negaba siempre. Con la delegación, 5.3 no necesita
tocar nada de autorización.

⚠️ **`ComboboxCatalogo` quedó pendiente a propósito**, aunque el plan lo ponía en
el paso 5.1: hoy ninguna pantalla elige un médico -enfermedades es la Etapa 7 y
estudios la 9-, y un componente que nadie usa no se puede verificar en un
navegador. Es la misma lección de la Etapa 3. Va cuando exista el primer
consumidor real, que además es quien va a decir qué necesita de verdad.

Etapa 5.2 hecha: `centros`, copiado del patrón de médicos sin decidir nada nuevo,
más `centro_medico` -el primer pivote entre dos catálogos-. Resultó que el primer
consumidor real de "elegir de un catálogo" (anticipado en el párrafo de arriba)
no necesitaba `ComboboxCatalogo`: un checklist de checkboxes alcanza y sobra,
porque un catálogo personal son decenas de médicos, no cientos que pidan buscar
o desplazarse. Ese componente sigue esperando a quien de verdad lo necesite.

Etapa 5.3 hecha: `medicamentos` -con su prospecto en PDF- y `vacunas`, los dos
últimos catálogos que copian el patrón. Ninguno pidió tocar autorización: es la
prueba de que la delegación de `AdjuntoPolicy` (deuda saldada antes de este
paso) estaba bien resuelta. Lo único nuevo fue un hook de eager loading
(`conEager()`) en `CatalogoBaseController`, mismo patrón que `propsExtra()`.
Verificado en Chrome real: alta, subida del prospecto, apertura en
`VisorDocumento`, borrado del prospecto y del medicamento, y alta/edición/baja
de una vacuna.

**Etapa 5 completa** con el paso 5.4: `CatalogosSeeder` carga quince
medicamentos y diecisiete vacunas de uso común en Argentina, como semillas
compartidas. Verificado contra MySQL real -no solo con el test- que correrlo
dos veces no duplica nada, que una semilla se ve pero no se edita, y que
duplicarla arma una copia propia y editable en el catálogo de quien la copió.

Etapa 6.1 hecha: `tipos_medicion` (quinto catálogo) y `mediciones`, con el caso
de dos valores resuelto de punta a punta -esquema, validación y pantalla-.

Lo que apareció en el camino y no estaba previsto: **la capa de zona horaria no
existía**. `CLAUDE.md` la describía desde la Etapa 0, pero `users.zona_horaria`
y los seis métodos de `User` nunca se habían escrito, porque hasta acá ninguna
fecha la cargaba una persona con hora. Se construyeron en este paso, que es el
primero que los necesita.

También se centralizó en `CatalogoVisible` el "lo mío más las semillas", que ya
iba por su tercera copia de un OR que hay que agrupar bien.

Verificado en Chrome real, que es donde se ven las tres cosas que ningún test de
Pest podía mostrar: que un "72,5" tipeado con coma llega y se guarda con sus
decimales, que la hora cargada vuelve idéntica después del viaje a UTC, y que el
segundo número aparece y desaparece al cambiar de variable.

**Etapa 6 completa** con 6.2, 6.3 y 6.4: carga rápida (un toque por variable
abre el formulario ya elegido y con el cursor en el número), `GraficoEvolucion.vue`
con sus tres reglas, y las siete variables de siempre como semilla. El IMC se
deriva del último peso y la última altura, y por eso existe `tipos_medicion.clave`.

La pantalla pasó a estar **agrupada por variable** -gráfico arriba, lista
abajo- en vez de una lista cronológica única: un peso entre dos presiones no
dice nada, y es lo que el gráfico necesita.

Verificado en Chrome: el gráfico **dibuja** de verdad (se cuentan los píxeles
del canvas, no que el canvas exista), el resumen calcula mínimo, máximo y
promedio sobre valores cifrados, el acceso rápido deja el foco en el número, y
el IMC toma el peso más reciente. Y la matriz de desborde completa sobre la
pantalla de mediciones: 18 combinaciones de ancho × tamaño de letra ×
orientación, con los dos gráficos dibujados, sin desborde.

De paso apareció que **el enlace del breadcrumb medía 23 px**: es la primera
pantalla con breadcrumb de dos niveles, así que es la primera vez que ese
componente dibuja un enlace de verdad -con un solo nivel, el último tramo es
texto-. Arreglado en la primitiva, con el mismo criterio que el checkbox:
área de 44 px sin cambiar el tamaño del texto.

Las pantallas por paciente quedaron fuera de `npm run revisar:mobile` hasta el paso 15.2 —llevan
el id en la ruta y el script recorría rutas fijas—. Desde ahí entran: el script toma el id de la
primera ficha de los enlaces de `/pacientes`, sin tocar la base (ver "Estado").

**Etapa 7 hecha**: enfermedades con su bitácora, la curva de las mediciones
que las siguen, y alergias. Todo en una pantalla por paciente, con las
alergias arriba.

Lo que se decidió acá y vale para lo que viene: los números NO van en la
bitácora —van a `mediciones` y apuntan a la enfermedad, o la curva de presión
sale partida según dónde se cargó—, y la regla de cuándo bloquear el borrado
de un catálogo (imprescindible) y cuándo dejarlo ir (metadato). También quedó
`SeriesDeMediciones` como servicio, porque el armado de series pasó a tener
dos consumidores y dos copias serían dos promedios distintos.

`mediciones.enfermedad_id` llegó recién ahora, y es a propósito: en el paso
6.1 la tabla `enfermedades` no existía, así que la columna habría quedado sin
FK, sin validación y sin un test que la protegiera. Sumarla después no costó
ningún backfill.

Verificado en Chrome: la curva **dibuja** en la ficha de la enfermedad (60717
píxeles), el promedio coincide con el de la pantalla de mediciones, la
bitácora anota con la fecha de hoy y el selector de enfermedad aparece al
cargar una medición.

**Etapa 8 hecha**: tratamientos (8.1) y el cierre de vencidos por el scheduler más los
tratamientos activos en el dashboard (8.2). `medicamento_id` es la tercera FK a un catálogo
y confirma la regla que ya había quedado escrita en la Etapa 7 (bloquear cuando es
imprescindible, dejar ir cuando es metadato) — `MedicamentoController::destroy()` ahora se
frena igual que `TipoMedicionController::destroy()`.

`misalud:cerrar-tratamientos-vencidos` es el primer comando del scheduler del proyecto
(`bootstrap/app.php`, `->withSchedule()`), y la primera vez que un proceso de fondo compara
contra "hoy" sin tener un usuario de quien tomar la zona horaria -ver esa sección para la
decisión completa-.

Verificando en Chrome apareció un bug real de reactividad en `tratamientos/Index.vue`: un
`const` calculado una vez en vez de `computed()` dejaba el tratamiento recién cargado sin
aparecer hasta un refresh manual, porque Inertia reutiliza la instancia del componente al
redirigir a la misma URL. Los 393 tests de Pest pasaban igual -prueban al servidor, no la
reactividad del cliente-. Quedó como regla general en esa sección.

**Paso 9.1 hecho**: `ordenes_estudio` con su papel en PDF y la pantalla de
"pendientes de hacer". La decisión que sostiene la etapa es que una orden y
un estudio son dos tablas y no dos estados de una; y queda anotada la regla
de una sola dirección para cuando 9.2 sume `estudio_id` (vincular un estudio
implica Hecha, estar Hecha no implica que haya estudio cargado).

Es el primer registro clínico con archivos propios, y con eso el cuerpo de
la subida quedaba copiado cuatro veces: se extrajo a `guardarEn()` detrás del
contrato `TieneArchivos`, con el prefijo del disco declarado por cada modelo.
Un test fija que los tres prefijos que ya existían no se movieron.

Verificado en Chrome: la orden recién creada aparece sin refrescar -con
`computed()`, la lección de la Etapa 8-, lo pendiente va arriba de lo hecho,
el papel se sube y el visor lo **dibuja** (90000 píxeles), y marcarla como
hecha la saca de pendientes. Más la matriz de desborde de la pantalla nueva.

**Etapa 9 completa** con 9.2, 9.3 y 9.4: `estudios` con su informe, `resultados_estudio` con
sus parámetros anidados en la misma pantalla, y la evolución de cada parámetro entre estudios
reusando `GraficoEvolucion.vue`. El circuito orden → estudio quedó cerrado: vincular una
orden al crear el estudio la marca `Hecha`, y borrar el estudio después no revierte eso -la
persona se hizo el estudio igual, aunque el registro se borre-.

`Estudio` es el quinto dueño de archivos, y sumarlo costó tres líneas -`storeParaEstudio()`
llamando a `guardarEn()`-, que es exactamente lo que la refactorización de 9.1 prometía.

Dos hallazgos antes de mandarlo, ninguno atrapado por los 454 tests de Pest:

- Un `update(['estudio_id' => ...])` sobre la orden hubiera sido un no-op silencioso:
  `estudio_id` no es fillable. Se cambió a `setAttribute()` + `save()` -lo encontró leer el
  propio código, no un test, pero quedó uno que lo fija-.
- La evolución de un parámetro mostraba la fecha **un día antes** en cualquier navegador con
  zona horaria negativa -Argentina incluida, o sea prácticamente cualquier usuario real de
  esta app-: `estudio.fecha` es una fecha de calendario a medianoche UTC, y sin
  `zona-horaria="UTC"` explícito el navegador la formatea en su propia zona. Medido en
  Chrome: "14/1" sin la corrección, "15/1" con ella. Misma trampa de `hoy()` vs
  `hoyCalendario()`, esta vez del lado del cliente.

**Pasos 10.1 y 10.2 hechos**: el modelo clínico de salud ocular y `DiagramaOjo.vue`. Van
juntos a propósito —un componente que nadie usa no se puede verificar en un navegador, la
lección de la Etapa 3—, y de paso se adelantó el PDF de la receta que el plan ponía en el
10.3: declarar `TieneArchivos` sin una pantalla que lo ejercite habría sido el mismo error.

La decisión que sostiene la etapa es que **una receta tiene siempre sus dos ojos**, aunque uno
no necesite corrección: una fila que falta no se puede interpretar y una fila en blanco sí.
Lo sostienen el UNIQUE, la transacción del controlador y la factory, los tres a la vez.

La validación clínica sigue un solo criterio —se rechaza lo que **no puede existir**, nunca lo
que es poco común—, y por eso una receta "para lejos" con adición entra sin chistar mientras
un `-1,30` de esfera no: el primero es un papel raro pero real, el segundo es una lente que no
se fabrica.

Dos hallazgos en Chrome que ningún test de Pest podía ver:

- **Mezclar `:value` con `v-model` en el mismo componente borraba lo tipeado.** El eje necesita
  `v-model` para que el dibujo lo siga en vivo, y eso alcanzaba para que cada tecla escrita ahí
  pisara la esfera y el cilindro con el valor del prop. Medido: escribir en el orden natural
  —esfera, cilindro, eje— dejaba los dos primeros vacíos al primer tecleo del eje. Y como son
  opcionales, **la receta se guardaba con el ojo en blanco y un cartel verde de éxito**. Quedó
  como regla general en la sección de arriba.
- **La X de cerrar de `Sheet` y `Dialog` medía 20 px**, en toda la app desde siempre. Arreglada
  en las dos primitivas con el pseudo-elemento del checkbox: 59 px efectivos, con la caja
  visual igual que antes.

Verificado en Chrome: el diagrama **dibuja** el eje en el ángulo correcto (45° y 90° medidos
sobre el SVG), el mismo número da el mismo ángulo en los dos ojos —la escala no se espeja—, la
coma decimal sobrevive el viaje completo, el signo vuelve con el valor (`+2,00`), los errores
clínicos aparecen al lado del campo y no en un toast, y el visor dibuja el PDF de la receta.
Más la matriz de desborde de la pantalla nueva —18 combinaciones de ancho × tamaño de letra ×
orientación, con el formulario de dieciséis campos abierto— y `npm run revisar:mobile` entero
en verde después de tocar las primitivas.

⚠️ De paso apareció que **verificar un sheet sin esperar a que termine de entrar mide
cualquier cosa**: `waitForSelector({visible:true})` da el elemento por bueno mientras el panel
todavía se desliza, y ahí `elementFromPoint` no encuentra nada. El chequeo informaba "20px"
con el arreglo ya funcionando. Detalle y salida en la sección de arriba.

**Etapa 10 completa** con 10.3 y 10.4: transposición del cilindro y evolución de la esfera,
reusando `GraficoEvolucion.vue`. El PDF de la receta y el listado por fecha ya habían quedado
resueltos en 10.1/10.2 -declarar `TieneArchivos` sin pantalla que lo usara hubiera sido el
mismo error que ya evitó la Etapa 3-.

La transposición es aritmética pura sobre los valores que el componente ya tiene en la
mano -no pega al servidor, no persiste, se pierde al recargar a propósito- y el diagrama
**rota** cuando se activa, no solo cambia el texto: es la confirmación visual de que las dos
formas describen el mismo lente. La evolución necesitó dos series independientes por ojo, no
una con OD de principal y OI de secundario como hace una presión: acá un ojo puede no tener
corrección mientras el otro sí, y un punto de `GraficoEvolucion` no admite un `valor` nulo.

Verificado en Chrome, con un caso concreto y no solo "se ve bien": `-1,00 -2,00 x 60°`
transpuesto da `-3,00 +2,00 x 150°`, con el dibujo girando de 60° a 150° y "Volver al papel"
devolviendo el original exacto; el botón está ausente cuando ningún ojo tiene cilindro real;
el gráfico de evolución dibuja de verdad (177228 píxeles); y la matriz de desborde con el
botón nuevo, en los tres tamaños de letra.

Un hallazgo, esta vez en la propia suite de tests y no en Chrome: `conOjos(od: [...])` sin
pasar `oi:` deja el ojo izquierdo con el default de la factory -que trae esfera y cilindro,
no en blanco-, y un primer test de "un ojo sin corrección" pasaba probando el caso
equivocado. Quedó documentado en la sección de arriba, para quien escriba el próximo test que
necesite un ojo realmente vacío.

**Paso 11.1 hecho**: `turnos` con su agenda, y `recordatorios` con los observers que los
generan. Van juntos porque uno sin el otro no se puede verificar: la pantalla existe para que
el observer se vea trabajar.

La decisión que sostiene el paso es que **un recordatorio es dato derivado**: no hay ninguna
ruta que lo cree ni que lo borre, lo único que hace una persona es marcarlo hecho. Toda la
idempotencia vive en `GeneradorDeRecordatorios` -cuatro casos, dos de ellos opuestos a
propósito: si la fecha del origen no cambió NO se toca nada (para no reabrir un aviso que
alguien ya resolvió al corregir una falta de ortografía), y si cambió se reabre entero (porque
el mail que salió decía un día que ya no es)-, respaldada por un UNIQUE en la base.

El futuro pasó a ser un caso normal: `turnos.fecha_hora` es el segundo `datetime` que carga
una persona y el primero que **no** lleva validación de rango, al revés que una medición.

Verificado en Chrome: crear el turno hace aparecer el aviso sin refrescar y exactamente 24
horas antes en la zona de la cuenta (15:30 del 15/3 → aviso el 14/3 15:30), moverlo al 20/3
09:00 mueve el aviso al 19/3 09:00, cancelarlo se lo saca, y "Ya está" lo saca de la lista sin
borrar la fila. Más la matriz de desborde de la pantalla nueva -18 combinaciones- y las áreas
táctiles del formulario.

De paso: `puppeteer.launch()` empezó a fallar con un `Code: 0` y stderr vacío. Se resolvió con
un `userDataDir` temporal por proceso, que además no toca el Chrome del usuario -queda como
default para todo script de verificación-.

⚠️ **Hueco latente encontrado, NO arreglado todavía** (es de otra etapa): nada limpia los
`adjuntos` cuando se borra su dueño de verdad. Hoy no se nota porque ningún controlador llama
a `forceDelete()` -solo hay soft deletes, y ahí los adjuntos deben quedarse para que restaurar
funcione-, pero `adjuntos` es polimórfica y no tiene FK, así que un `forceDelete` del dueño
deja la fila **y su archivo cifrado en disco** para siempre. Se vuelve alcanzable cuando la
Etapa 14 exponga el `forceDelete` del propietario; hay que resolverlo ahí.
**Ya resuelto para los catálogos**, que desde la decisión de "si nada lo usa, se borra de
verdad" hacen `forceDelete`: `CatalogoBaseController::borrarDeVerdad()` se lleva antes los
archivos (disco y filas). Las coberturas también, desde que se borran de verdad. **Cerrado del
todo** con `BarredorDeArchivosHuerfanos` (ver "Términos, privacidad y borrado de datos").

**Paso 11.2 hecho**: `misalud:enviar-recordatorios`, cada hora por el scheduler, con su mail.

Dos decisiones que valen más que el código. La primera: **no se avisa de algo que ya pasó**, y
el corte no es una constante inventada -`instanteDelEvento()` es `fecha + anticipación`, así que
la condición es literalmente "¿el evento ya pasó?"-. Esos quedan en `Vencido`, no borrados, para
que la pantalla pueda distinguir "no te avisamos" de "te avisamos y no lo resolviste".

La segunda: **el mail dice cuándo, no qué**. Sale sin cifrar y queda en el servidor de correo de
quien lo reciba, así que lleva el tipo de aviso, el nombre del paciente y la fecha; el motivo,
el médico y el medicamento se quedan detrás del login. El asunto no lleva ningún nombre, porque
es lo que se ve en la pantalla bloqueada de un teléfono.

Sin `ShouldQueue`, uno por destinatario -cada uno lee la hora en su zona, y varios `To` se
filtran las direcciones entre sí- y en texto plano.

Verificado corriendo el comando de verdad contra el mailer de log y leyendo el mail renderizado,
no solo con `Mail::fake()`: `text/plain`, el motivo aparece **0 veces**, el nombre 1, y la hora
en la zona de la cuenta.

`MAIL_FROM_ADDRESS` es el `hello@example.com` del starter kit **solo en local**, donde el
mailer es `log`; producción tiene su casilla propia desde el deploy (15.3).

**Etapa 11 completa.** El paso 11.3 del plan es "agenda y pendientes **en pantalla**", y eso
quedó cubierto por la pantalla de turnos del 11.1: la sección "Avisos" son los pendientes y
"Lo que viene"/"Ya pasaron" son la agenda. No hacía falta nada nuevo. Turnos y recordatorios **en
el dashboard** es otra cosa y es de la Etapa 15.1 —lo dicen el plan y el propio comentario de
`DashboardController`—.

**Paso 12.1 hecho**: `cuentas_mail` con las credenciales cifradas, su pantalla y la prueba de
conexión. Entra `webklex/laravel-imap`.

La decisión que ordena el paso es que **la contraseña es de solo escritura**: no viaja al
navegador, y de ahí se siguen el campo vacío que significa "dejá la que está" y que la prueba de
conexión se haga sobre lo guardado y no sobre el formulario. La otra es que los tres fallos
posibles son **tres cosas distintas** y no un booleano: la carpeta mal escrita es la que importa,
porque deja la sincronización en verde encontrando cero mensajes para siempre.

Dos hallazgos que salieron de probar contra servidores reales antes de escribir la pantalla, y
que ningún test de Pest podía dar:

- **La excepción de "contraseña equivocada" no es `AuthFailedException`** sino
  `ImapServerErrorException` —medido contra Gmail con credenciales inventadas—. Atrapar la que
  dice el nombre dejaba un login rechazado cayendo en "error inesperado", con un mensaje que no
  nombra la contraseña.
- **El binding de `ClientManager` del paquete está roto si no se publica su config**: hace
  `new ClientManager(config('imap'))` y eso pasa `null` a un parámetro que no lo acepta.

Verificado en Chrome real: la contraseña no aparece ni en el HTML ni en ninguna respuesta de
Inertia (mirando el tráfico de verdad), el formulario de edición abre con ese campo vacío, el
error de validación del host pegado con el puerto aparece **al lado del campo y no en un toast**,
la prueba contra un host inexistente dice "no se pudo llegar" y contra Gmail dice "rechazó la
dirección o la contraseña" nombrando la contraseña de aplicación, más las 18 combinaciones de
desborde y las áreas táctiles del formulario. Y contra **MySQL real** —no solo sqlite—: el
round-trip con eñes y acentos, que las tres columnas quedan ilegibles y el host no, que el
índice ciego encuentra la fila ignorando mayúsculas, que el `UNIQUE(usuario_id, direccion_hash)`
frena el duplicado y que el borrado no deja ninguna fila con la contraseña adentro.

De paso, tres trampas de los scripts de verificación que informaban fallas inexistentes (toast
viejo, canario de un caracter, `fetch` de Inertia con versión inventada) quedaron documentadas en
la sección de la casilla.

**Paso 12.2 hecho**: `recetas`, `misalud:sincronizar-recetas` cada hora, y el botón de importar a
mano en la pantalla de la casilla.

La decisión que ordena el paso es la **separación entre el lector de IMAP y las reglas**: el
lector es tonto a propósito —es la única pieza sin tests automáticos, porque necesitaría un
servidor— y todo lo que decide algo vive del otro lado de dos DTOs, probado sin red.

Tres correcciones al plan, cada una por un bug concreto:

- **La ventana no es "desde el día 1 del mes"**: una receta del 31 de enero desaparecía el 1 de
  febrero. Va desde la última sincronización menos 7 días de solapamiento.
- **El UNIQUE de deduplicación va por usuario, no global**: si la farmacia le manda el mismo mail
  a dos personas que usan MiSalud, con un UNIQUE global la segunda no podría importarlo nunca.
- **`recetas.paciente_id` no se creó**: un mail no dice de quién es la receta, y nada puede
  escribir esa columna todavía. ⚠️ Queda **una pregunta abierta** para cuando se pueda asignar:
  si un cuidador de esa ficha puede ver la receta. Hoy la ve quien tiene la casilla.

Verificado en Chrome real: la pantalla dice cuándo fue la última importación y cuántas recetas
entraron, el botón avisa "Importando…" mientras trabaja, y un fallo manda a probar la conexión
**sin mostrar lo que contestó el servidor IMAP ni la contraseña** —más las 18 combinaciones de
desborde y las áreas táctiles—. Y contra **MySQL y disco reales**, con el lector reemplazado por
un doble pero todo el resto siendo el código de producción: las columnas quedan ilegibles y la
fecha en claro, el archivo se escribe cifrado y **descifrado vuelve byte a byte igual al PDF
original**, el mime se dedujo del contenido, el nombre con eñe sobrevive, la segunda corrida no
reimporta ni deja una segunda copia del archivo, una receta en la papelera sigue ocupando su hash,
el `UNIQUE(usuario_id, message_id_hash)` frena el duplicado, y borrar la casilla **no** se lleva la
receta ni su archivo. Y el PDF importado se abre de verdad por `/adjuntos/{id}`: la cadena
completa, de los bytes del mail al navegador.

⚠️ **Lo que no está verificado: la lectura real de IMAP** (`LectorDeCasilla`) contra una casilla
con credenciales de verdad. Es la única pieza sin cobertura, y es justamente por eso que no decide
nada. Se prueba configurando una casilla real y tocando "Importar ahora".

**Etapa 12 completa** con el paso 12.3: la bandeja de recetas en `/recetas`, con las disponibles
arriba ordenadas por la que vence primero, el contador del mes en la zona de la cuenta, el visor,
marcar usada (y deshacerlo) y la vigencia editable.

Verificado en Chrome real con tres recetas importadas por el servicio de verdad, cada una con su
PDF: el orden es el de vencimiento, la vencida cae al historial sin que nadie la marque, el visor
**dibuja** el PDF importado (60000 píxeles), marcar usada mueve la tarjeta **sin refrescar** y
deshacerlo la devuelve a su lugar, el error de vigencia va al lado del campo y no en un toast,
ampliar la vigencia revive una vencida, y borrar una receta y volver a importar los mismos mails
**no la trae de vuelta**. Más las 18 combinaciones de desborde, las áreas táctiles y el estado
vacío sin casilla.

⚠️ **Corrección a algo que se había dado por resuelto:** el recordatorio de "receta por vencer"
no se puede hacer todavía, porque `recordatorios.paciente_id` es obligatorio y una receta no tiene
paciente. Queda atado a la decisión de asignar recetas a pacientes.

⚠️ **Hueco encontrado, sin etapa asignada: las vacunas APLICADAS no existen.** Hay catálogo de
vacunas, pero `aplicaciones_vacuna` —que está en el modelo de datos del plan, de la que según este
mismo archivo cuelga el comprobante de una dosis, y de la que sale el recordatorio de próxima
dosis— nunca se construyó: ningún paso del plan la tiene asignada. `TipoAdjunto::Vacuna` es un
caso que nada usa. Conviene hacerla antes de la Etapa 15.

**Etapa 13 completa**: la libreta de contactos, el envío de documentación por mail desde cada
documento (receta, orden, estudio, receta de anteojos) y el historial de lo que se mandó.

Las decisiones que ordenan la etapa, porque es el único lugar que saca documentos clínicos de la
app: el destino es **siempre un contacto de la libreta**, nunca una dirección tipeada; lo que se
ofrece para sumar es **solo de la misma ficha**, nunca de otro familiar; **cada archivo se
autoriza al mandar** contra su dueño, antes de validar; y el envío es **síncrono y sin
`ShouldQueue`**, porque encolado dejaría los archivos descifrados en la tabla `jobs`.

Verificado en Chrome real y **contra el mail de verdad** (el mailer `log` deja el MIME entero en
el log): la cobertura precarga el contacto; desde una orden, la credencial de la misma ficha se
ofrece y **la orden del otro familiar no**; el destinatario no viene elegido y el botón queda
deshabilitado hasta elegirlo; agregar un contacto sin salir del envío no pierde lo tildado ni lo
escrito y deja elegido al nuevo; un asunto vacío da el error al lado del campo sin borrar nada;
el mail sale con `To`, `Reply-To` a la persona y el asunto con tilde bien codificado, y **los dos
adjuntos, decodificados del base64, son byte a byte los PDF originales** (SHA-256). Y el archivo
de otra cuenta da **403** al armar el envío y al forzar el id en el formulario, sin que salga
ningún mail. Más 36 combinaciones de desborde, áreas táctiles, `revisar:mobile` y `revisar:visor`.

⚠️ **Bug encontrado en etapas anteriores: recrear algo borrado daba un 500.** Medido: crear
"Dr. Pérez", borrarlo y volver a crearlo con el mismo nombre devolvía un **500**. El registro
borrado quedaba en la papelera ocupando su hash en el UNIQUE, `IndiceCiegoUnico` consulta sin la
papelera y no lo veía, y la base lo rechazaba.

**Arreglado para los cinco catálogos**, con la regla que decidió el usuario: si algo lo usa no se
borra, y si nada lo usa se borra de verdad (ver "Borrar un catálogo"). Verificado que borrar y
volver a cargar un médico, un centro y una vacuna ya no revienta, y protegido por
`ReferenciasACatalogosTest`, que lee las FK reales del esquema.

**Las coberturas y las alergias**, con el mismo patrón, quedaron para una decisión aparte —son
registros clínicos, no catálogos— y después también pasaron a borrarse de verdad (ver "Borrar
borra" en Cobertura médica). Ojo: **las recetas tienen el comportamiento opuesto a propósito** —ahí
la papelera _tiene_ que ocupar el hash, para que lo borrado no se reimporte—.

De paso apareció **un bug de la propia Etapa 13**, ya arreglado: `exists:adjuntos,id` consultaba
la tabla cruda, que incluye la papelera de los adjuntos, así que el id de un documento borrado
pasaba la validación y salía **un mail sin ningún adjunto**. Era exactamente la trampa de
`Rule::exists` ya documentada; ahora lleva su `whereNull('deleted_at')`. Y una afirmación falsa de
esa etapa, corregida: los adjuntos **sí** tienen soft deletes (borrar un documento elimina su
archivo del disco, pero la fila queda en la papelera).

Se decidió en la Etapa 14: **mandar un documento sigue pidiendo lo mismo que verlo**, también
para un `Lector` (ver "Compartir la ficha").

**Etapa 14 hecha**: invitación por URL firmada sin tabla, roles `Lector`/`Cuidador` cambiables
desde `PanelCompartir.vue`, salir de una ficha ajena, y el barrido de privacidad sobre todas las
rutas. Detalle en la sección "Compartir la ficha".

Verificado en Chrome con **dos navegadores a la vez**: el propietario invita, el link se toma
**del mail que quedó en el log**, el invitado lo abre sin sesión, se registra, verifica el mail,
acepta y ve la ficha; el propietario le cambia el rol y el panel lo muestra sin recargar; el
lector no ve el mail del dueño ni el botón de editar; sale de la ficha; y un link manipulado no
muestra nada. Más `revisar:mobile` entero en verde.

Cinco bugs que aparecieron en el camino, tres de ellos anteriores a esta etapa: el `&amp;` de los
mails de texto (rompía toda invitación), el toast perdido en el primer montaje del layout, la X
del toast en 20 px, el panel de coberturas desactualizado desde la Etapa 4, y diez FormRequests
que validaban antes de autorizar.

**Vacunas aplicadas hechas** (estaban en el plan sin etapa asignada): el carnet por paciente,
con su comprobante y el aviso de la próxima dosis. Verificado en Chrome contra MySQL: anotar la
dosis la muestra sin recargar, "Otra dosis" trae la vacuna elegida, una próxima dosis anterior
da el error al lado del campo, el aviso aparece en la pantalla de turnos con **el día correcto**,
el comprobante sube y el visor lo dibuja, y la matriz de desborde (18) y las áreas táctiles en
pantalla y formulario. Más `revisar:mobile` entero.

De paso apareció un bug de la Etapa 11: **el mail de un tratamiento que termina decía el día
anterior a las 21:00** (ver "Turnos y recordatorios"). Arreglado para todo recordatorio de
fecha de calendario.

**Paso 15.1 hecho**: el panel completo y, por fin, el selector de ficha —la ruta existía desde la
Etapa 2.1 y ninguna pantalla la usaba—. Verificado en Chrome contra MySQL con dos fichas: el
selector cambia sin recargar y sobrevive a la recarga, cada tarjeta muestra lo suyo (el turno en
la zona de la cuenta, la medición con coma decimal), la ficha vacía dice "Sin datos" en cada
tarjeta sin arrastrar nada de la anterior, 21 combinaciones de desborde (con escritorio a dos
columnas) y 44 px en todo.

**Paso 15.2 hecho**: la pasada mobile completa. `revisar:mobile` no veía ocho pantallas: las de
una ficha (mediciones, enfermedades, tratamientos, órdenes, estudios, salud ocular, turnos y
vacunas), porque llevan el id del paciente en la ruta, y tampoco las tres fijas que llegaron
después (recetas, casilla, contactos). Cada una se había medido una vez, con un script aparte, al
hacerla, y ninguna volvía a medirse cuando se tocaba una primitiva que las cambia a todas. Ahora
entran las once: el id sale de los enlaces de `/pacientes`, como lo encontraría una persona, sin
tocar la base —el script sigue andando contra cualquier servidor— y si la cuenta no tiene ninguna
ficha **lo marca como falla**, en vez de informar verde midiendo menos. Resultado: 342
combinaciones sin desborde, 44 px en todo, menú que se cierra al navegar.

**Coberturas y alergias se borran de verdad** (decisión del usuario): volver a cargar una que se
había borrado daba un 500. Verificado contra MySQL y en Chrome —cargar OSDE, borrarla y volver a
cargarla; lo mismo con "Penicilina"—, sin ningún 500. Ver "Borrar borra" en Cobertura médica.

**Etapa 16 hecha**: consultas con su grabación, el reproductor global y "Grabaciones". El audio
se guarda **sin cifrar** (decisión del usuario) y se sirve por partes. Verificado en Chrome
contra MySQL: el alta con la hora tal cual se cargó, la duración medida antes de subir, el
reproductor que suena, adelanta pidiendo un `Range` que el servidor contesta `206`, cambia de
velocidad, **sigue sonando al pasar a otra pantalla**, informa a Media Session, no borra lo
tipeado en las notas al pausar, deja los avisos arriba de la barra y se cierra al borrar lo que
suena; más 44 px y sin desborde a 320 px con la barra abierta, y `revisar:mobile` con las dos
pantallas nuevas.

**Paso 15.3 hecho**: la app está desplegada (datos de conexión en la skill `deploy-hostinger`).
Migraciones y `CatalogosSeeder` corridos, configuración y rutas en caché, el mailer real
configurado —el login SMTP se probó sin mandar nada—, y verificado por HTTPS: bundle igual al
local, `manifest` como `application/manifest+json`, `no-store` + `Vary: X-Inertia` en la respuesta
XHR. El PHP web acepta subidas de 256 MB, así que las grabaciones de 64 MB entran.
El ingreso con Google está **encendido en producción**: el botón aparece y Google acepta el
redirect sin `redirect_uri_mismatch`. El cron de `schedule:run` está creado en hPanel, y el
usuario probó la app en un iPhone real (16.0).

**Buzón único** (reemplaza la casilla de cada persona): ver "Buzón de documentos". **Medido contra
el buzón real** (24/10/2026): un mail reenviado desde Gmail con «Orden» en el asunto pasó
`AutenticidadDelMail` y entró directo a Órdenes con su PDF. Hasta ese día no había funcionado nunca:
`BUZON_PASSWORD` estaba vacía en el `.env` del server y el comando fallaba cada 5 minutos desde el
19/10 sin que nadie lo viera.

**Migrada a `misalud.bambudev.com.ar`** (27/10/2026), con la skill `migrar-a-bambudev`: la misma
`APP_KEY` (todo lo cifrado viaja tal cual), la base copiada con las 44 tablas idénticas y
`storage/app` **entero** —los archivos cifrados viven en `private`, no en `public`—. El correo
sale de `misalud@bambudev.com.ar` y el ingreso con Google usa un cliente propio del dominio
nuevo. El buzón pasó a esa misma casilla: envía y recibe la misma dirección. La copia
vieja pasó a ser la demo del portfolio (ver "Modo demo"), con su propia `APP_KEY`, la base
resembrada, el disco privado vacío y los `BUZON_*` vacíos.
