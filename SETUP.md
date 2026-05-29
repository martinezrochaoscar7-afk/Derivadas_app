# 🔧 Guía de Configuración - Derivadas App

## Paso a Paso para Generar el APK

### 1️⃣ Instalar Herramientas Necesarias

#### Windows/Mac/Linux
```bash
# Node.js (si no lo tienes)
# Descarga desde: https://nodejs.org

# Verificar instalación
node --version
npm --version
```

#### Android (Requerido)
1. Descargar [Android Studio](https://developer.android.com/studio)
2. Durante instalación, seleccionar SDK, SDK Platform, y emulador
3. Configurar variables de entorno:
   - `ANDROID_HOME` = ruta a Android SDK
   - `JAVA_HOME` = ruta a JDK

### 2️⃣ Preparar Proyecto

```bash
# Clonar
git clone https://github.com/martinezrochaoscar7-afk/Derivadas_app.git
cd Derivadas_app

# Instalar dependencias
npm install

# Compilar web (genera carpeta dist/)
npm run build
```

### 3️⃣ Integrar con Android

```bash
# Agregar plataforma Android
npm run cap:add:android

# Sincronizar archivos
npm run cap:sync
```

### 4️⃣ Generar APK

#### Opción A: Desde Terminal (Debug)
```bash
cd android
./gradlew assembleDebug
# El APK estará en: android/app/build/outputs/apk/debug/app-debug.apk
```

#### Opción B: Desde Android Studio (Recomendado)

1. Abrir en Android Studio:
```bash
npm run cap:open:android
```

2. En Android Studio:
   - **Para Debug**: `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
   - **Para Release**: `Build` → `Generate Signed Bundle / APK`
     - Crear keystore (solo primera vez)
     - Seleccionar v2 signing scheme
     - Finalize

### 5️⃣ Instalar en Dispositivo

#### Opción A: Cable USB
```bash
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

#### Opción B: Transferencia directa
1. Copiar archivo `.apk` a tu dispositivo
2. Abrir con gestor de archivos
3. Tocar para instalar
4. Permitir instalación de fuentes desconocidas si es necesario

#### Opción C: Emulador
```bash
# Abre el emulador primero en Android Studio
adb install -r ruta/a/app-debug.apk
```

## 🔐 Generar Release APK (con Firma)

### Windows/Mac/Linux

1. **Crear keystore (primera vez)**
```bash
keytool -genkey -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias derivadas
```

2. **En Android Studio**:
   - `Build` → `Generate Signed Bundle / APK`
   - Seleccionar `APK`
   - Keystore path: seleccionar `my-release-key.jks`
   - Keystore password, Key password, etc.
   - Seleccionar `release` build variant
   - Finalizar

3. **El APK estará en**:
```
android/app/release/app-release.apk
```

## 🐛 Troubleshooting

### Error: "Gradle not found"
```bash
cd android
./gradlew --version
```

### Error: "SDK not found"
```bash
# Establecer ANDROID_HOME
# Windows:
set ANDROID_HOME=C:\Users\YourName\AppData\Local\Android\Sdk

# Mac/Linux:
export ANDROID_HOME=$HOME/Library/Android/Sdk
export PATH=$PATH:$ANDROID_HOME/tools
```

### Error: "Java not found"
```bash
# Verificar JDK está instalado
java -version

# Si no, descarga JDK 11+
```

### La app es muy grande
- El archivo APK incluye todo lo necesario
- Tamaño típico: 15-25MB
- Se optimiza automáticamente al hacer release

## 📊 Optimización

```bash
# Minificar código
npm run build

# Verificar tamaño
ls -lh dist/
ls -lh android/app/build/outputs/apk/release/
```

## ✅ Verificación Final

Antes de distribuir:
- [ ] APK instalable en dispositivo real
- [ ] Todas las funciones funcionan
- [ ] Sin errores en consola
- [ ] Interfaz responsive en diferentes tamaños
- [ ] Gráficas se dibujan correctamente
- [ ] Copy button funciona
- [ ] Ejemplos de chips funcionan

## 📦 Distribuir

### Google Play Store
1. Crear cuenta de developer
2. Crear app entry
3. Subir APK de release con firma
4. Llenar metadatos (descripción, screenshots, etc.)
5. Revisar y publicar

### Distribución Manual
- Subir APK a servidor o cloud
- Compartir enlace de descarga
- Los usuarios descargan e instalan manualmente

---

**¿Preguntas?** Consulta los logs:
```bash
npm run build 2>&1 | tee build.log
```
