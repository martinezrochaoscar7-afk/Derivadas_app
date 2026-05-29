# 📊 Derivadas App

Aplicación móvil para calcular y aprender derivadas algebraicas paso a paso.

## 🚀 Características

- ✅ Cálculo simbólico de derivadas
- 📐 Explicación de reglas de derivación aplicadas
- 📈 Visualización gráfica de funciones y derivadas
- 🎨 Interfaz oscura moderna y responsive
- 📱 Optimizada para dispositivos móviles
- ⚡ Soporte offline

## 🛠️ Stack Tecnológico

- **Framework**: Capacitor 5
- **Build Tool**: Vite
- **Math Engine**: Math.js
- **Lenguaje**: Vanilla JavaScript + HTML5
- **Styling**: CSS3 con variables personalizadas

## 📦 Instalación

### Requisitos
- Node.js 16+
- npm o yarn
- Android Studio (para compilar APK)
- JDK 11+

### Pasos

1. **Clonar el repositorio**
```bash
git clone https://github.com/martinezrochaoscar7-afk/Derivadas_app.git
cd Derivadas_app
```

2. **Instalar dependencias**
```bash
npm install
```

3. **Compilar aplicación web**
```bash
npm run build
```

4. **Agregar plataforma Android**
```bash
npm run cap:add:android
```

5. **Sincronizar con Capacitor**
```bash
npm run cap:sync
```

6. **Abrir en Android Studio**
```bash
npm run cap:open:android
```

## 🔨 Compilar APK

### Debug APK
```bash
npm run cap:build
# Luego en Android Studio:
# Build → Build Bundle(s) / APK(s) → Build APK(s)
```

### Release APK
```bash
# En Android Studio:
# Build → Generate Signed Bundle / APK
# Seleccionar opciones de firma y generar
```

## 🎮 Uso en Desarrollo

```bash
npm run dev
# Abre en http://localhost:5173
```

## 📝 Funciones Soportadas

- Polinomios: `x^3 + 2*x^2`
- Trigonométricas: `sin(x)`, `cos(x)`, `tan(x)`
- Exponenciales: `e^x`
- Logarítmicas: `ln(x)`
- Raíces: `sqrt(x)`, `x^(1/2)`
- Operaciones: `+`, `-`, `*`, `/`
- Composición: `(x^2 + 1)^3`

## 📱 Requisitos Mínimos

- **Android**: 5.0+ (API 21+)
- **RAM**: 50MB
- **Almacenamiento**: 20MB

## 📄 Licencia

MIT

## 👨‍💻 Autor

marti nezrochaoscar7-afk

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue o pull request.

---

### 📚 Recursos

- [Documentación Capacitor](https://capacitorjs.com/docs)
- [Math.js Docs](https://mathjs.org/)
- [Vite Guide](https://vitejs.dev/)
