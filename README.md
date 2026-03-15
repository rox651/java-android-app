# Documentación de Mi Primera App

## 📱 ¿Qué hace esta aplicación?

Esta es una aplicación Android simple que permite enviar mensajes entre dos pantallas. Es como enviar un mensaje de una página a otra dentro de la misma app.

## 🎯 Flujo de la Aplicación

```
Pantalla Principal (MainActivity)
         ↓
    Usuario escribe mensaje
         ↓
    Presiona "Enviar"
         ↓
Segunda Pantalla (Activity2)
         ↓
    Muestra el mensaje
         ↓
Usuario elige: "Recibir" o "Cancelar"
         ↓
Regresa a Pantalla Principal
         ↓
    Muestra resultado
```

---

## 📄 MainActivity.kt - Pantalla Principal

### ¿Qué hace?

Esta es la primera pantalla que ves al abrir la app. Aquí puedes escribir un mensaje y enviarlo a la segunda pantalla.

### Componentes principales:

#### 1. **Campo de texto (OutlinedTextField)**
```kotlin
OutlinedTextField(
    value = textInput,
    onValueChange = { textInput = it },
    label = { Text("Escribe tu mensaje") }
)
```
- Es donde escribes tu mensaje
- Puede tener entre 3 y 5 líneas
- El texto se guarda en la variable `textInput`

#### 2. **Botón Enviar**
```kotlin
Button(
    onClick = { 
        if (textInput.isNotBlank()) {
            onSendClick(textInput)
        }
    },
    enabled = textInput.isNotBlank()
)
```
- Solo se activa si has escrito algo
- Al presionarlo, envía el mensaje a la segunda pantalla
- `isNotBlank()` verifica que no esté vacío

#### 3. **Mensaje de estado**
```kotlin
if (statusMessage.isNotEmpty()) {
    Card(...)
}
```
- Aparece después de regresar de la segunda pantalla
- Muestra si el mensaje fue "recibido" (verde) o "cancelado" (rojo)

### ¿Cómo funciona el envío?

```kotlin
private val activityResultLauncher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == RESULT_OK) {
        val action = result.data?.getStringExtra("action") ?: ""
        statusMessage.value = when (action) {
            "recibido" -> "✓ Mensaje recibido correctamente"
            "cancelado" -> "✗ Operación cancelada"
            else -> ""
        }
    }
}
```

**Explicación simple:**
1. `activityResultLauncher` es como un mensajero que espera respuesta
2. Cuando envías el mensaje, abre la segunda pantalla
3. Cuando regresas, recibe la respuesta ("recibido" o "cancelado")
4. Actualiza el mensaje de estado según la respuesta

---

## 📄 Activity2.kt - Segunda Pantalla

### ¿Qué hace?

Esta pantalla recibe el mensaje que enviaste desde la primera pantalla y te da dos opciones:
- **Recibir**: Confirma que recibiste el mensaje
- **Cancelar**: Rechaza el mensaje

### Componentes principales:

#### 1. **Recibir el mensaje**
```kotlin
val receivedMessage = intent.getStringExtra("message") ?: "Sin mensaje"
```
- `intent` es como un sobre que trae información
- `getStringExtra("message")` saca el mensaje del sobre
- Si no hay mensaje, muestra "Sin mensaje"

#### 2. **Tarjeta con el mensaje (Card)**
```kotlin
Card(...) {
    Text(
        text = message,
        modifier = Modifier.padding(24.dp)
    )
}
```
- Muestra el mensaje dentro de una tarjeta bonita
- Tiene sombra y bordes redondeados

#### 3. **Botón "Recibir"**
```kotlin
Button(
    onClick = onReceiveClick,
    ...
) {
    Icon(imageVector = Icons.Default.CheckCircle, ...)
    Text("Recibir")
}
```
- Tiene un ícono de palomita (✓)
- Color azul (primary)
- Al presionarlo:
  ```kotlin
  val resultIntent = Intent()
  resultIntent.putExtra("action", "recibido")
  setResult(RESULT_OK, resultIntent)
  finish()
  ```
  - Crea un sobre de respuesta
  - Pone "recibido" en el sobre
  - Cierra esta pantalla y regresa a la principal

#### 4. **Botón "Cancelar"**
```kotlin
OutlinedButton(
    onClick = onCancelClick,
    ...
) {
    Icon(imageVector = Icons.Default.Close, ...)
    Text("Cancelar")
}
```
- Tiene un ícono de X
- Color rojo (error)
- Al presionarlo hace lo mismo que "Recibir" pero envía "cancelado"

---

## 🎨 Conceptos de Jetpack Compose

### ¿Qué es Compose?

Es la forma moderna de crear interfaces en Android. En lugar de usar XML, escribes la interfaz con código Kotlin.

### Elementos básicos:

#### **@Composable**
```kotlin
@Composable
fun MessageDisplayScreen(...) {
    // Código de la interfaz
}
```
- Es una etiqueta que dice "esta función dibuja algo en pantalla"
- Todas las funciones que crean interfaz llevan `@Composable`

#### **Column**
```kotlin
Column(
    modifier = modifier.fillMaxSize(),
    horizontalAlignment = Alignment.CenterHorizontally,
    verticalArrangement = Arrangement.Center
) {
    // Elementos apilados verticalmente
}
```
- Apila elementos uno debajo del otro (vertical)
- `fillMaxSize()` = ocupa toda la pantalla
- `CenterHorizontally` = centra horizontalmente
- `Arrangement.Center` = centra verticalmente

#### **Modifier**
```kotlin
Modifier
    .fillMaxWidth()
    .height(56.dp)
    .padding(bottom = 12.dp)
```
- Modifica cómo se ve un elemento
- `fillMaxWidth()` = ocupa todo el ancho
- `height(56.dp)` = altura de 56 píxeles
- `padding()` = espacio alrededor

#### **remember y mutableStateOf**
```kotlin
var textInput by remember { mutableStateOf("") }
```
- `mutableStateOf("")` = crea una variable que puede cambiar
- `remember` = recuerda el valor aunque la pantalla se redibuje
- Cuando cambia, la pantalla se actualiza automáticamente

---

## 🔄 Flujo de Datos

### Paso 1: Usuario escribe mensaje
```
MainActivity → textInput cambia → Pantalla se actualiza
```

### Paso 2: Usuario presiona "Enviar"
```
MainActivity → Crea Intent → Agrega mensaje → Abre Activity2
```

### Paso 3: Activity2 recibe mensaje
```
Activity2 → Lee Intent → Extrae mensaje → Muestra en pantalla
```

### Paso 4: Usuario presiona "Recibir" o "Cancelar"
```
Activity2 → Crea Intent de respuesta → Agrega acción → Cierra Activity2
```

### Paso 5: MainActivity recibe respuesta
```
MainActivity → Lee respuesta → Actualiza statusMessage → Muestra resultado
```

---

## 📚 Glosario de Términos

| Término | Significado |
|---------|-------------|
| **Activity** | Una pantalla de la aplicación |
| **Intent** | Un mensaje que se envía entre pantallas |
| **Composable** | Una función que dibuja interfaz |
| **State** | Un valor que puede cambiar y actualiza la pantalla |
| **Modifier** | Configuración de cómo se ve un elemento |
| **Column** | Apila elementos verticalmente |
| **Button** | Botón que se puede presionar |
| **TextField** | Campo donde escribes texto |
| **Card** | Tarjeta con sombra y bordes |

---

## 🎓 Conceptos Clave para Principiantes

### 1. **Variables en Kotlin**
```kotlin
val receivedMessage = "Hola"  // No cambia (constante)
var textInput = "Hola"        // Puede cambiar
```

### 2. **Funciones**
```kotlin
fun nombreFuncion(parametro: String): String {
    return "Resultado"
}
```

### 3. **Lambda (función corta)**
```kotlin
onClick = { 
    // Código que se ejecuta al hacer clic
}
```

### 4. **Elvis operator (?:)**
```kotlin
val mensaje = intent.getStringExtra("message") ?: "Sin mensaje"
// Si no hay mensaje, usa "Sin mensaje"
```

### 5. **String templates**
```kotlin
val nombre = "Juan"
val saludo = "Hola $nombre"  // "Hola Juan"
```

---

## 🚀 ¿Cómo probar la app?

1. Abre la app
2. Escribe un mensaje en el campo de texto
3. Presiona "Enviar"
4. Verás tu mensaje en la segunda pantalla
5. Presiona "Recibir" o "Cancelar"
6. Regresarás a la primera pantalla con un mensaje de confirmación
