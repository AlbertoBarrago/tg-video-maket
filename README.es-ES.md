

# 🛍️ Aplicación Market Bot

Un bot de Telegram moderno con una miniapp integrada para vender productos y servicios digitales. Este proyecto sirve como plantilla para revendedores y vendedores de productos digitales que desean vender cursos, servicios o contenido digital directamente a través de Telegram.

## ✨ Características

- **Integración con Bot de Telegram** - Bot nativo de Telegram con navegación por teclado inline
- **Miniapp Web** - Interfaz web atractiva que funciona tanto dentro de Telegram como en navegadores estándar
- **Catálogo de Productos** - Visualización de productos adaptable en cuadrícula con imágenes
- **Detalles del Producto** - Páginas detalladas de productos con descripciones y precios
- **Compras Simuladas** - Flujo de compra simulado para demostración
- **Diseño Responsivo** - Optimizado para visualización en móviles y escritorio
- **Soporte para Temas de Telegram** - Se adapta automáticamente al tema de Telegram del usuario
- **Multiplataforma** - Funciona en miniapps de Telegram y en navegadores web independientes

## 📦 Productos Actuales

La demostración incluye productos de ejemplo para servicios educativos:
- **Docker** - Curso de contenedores y orquestación
- **React** - Formación en desarrollo moderno con React
- **Git** - Dominio del control de versiones
- **Angular** - Curso del framework Angular para empresas
- **Problem Solving** - Algoritmos y estructuras de datos

## 🛠️ Stack Tecnológico

**Backend:**
- Node.js con Express
- MongoDB con Mongoose
- Telegraf (Framework para Bots de Telegram)
- dotenv para configuración de entorno

**Frontend:**
- JavaScript vanilla (ES6+)
- Vite para compilación y desarrollo
- CSS3 con variables CSS para temas
- API de WebApp de Telegram

**DevOps:**
- Soporte para Docker
- Listo para despliegue en Fly.io
- ngrok para desarrollo local

## 🚀 Inicio Rápido

### Requisitos Previos

- Node.js (v18 o superior)
- Instancia de MongoDB (local o en la nube)
- Token del Bot de Telegram (de [@BotFather](https://t.me/botfather))

### Instalación

1. **Clonar el repositorio**
   ```bash
   git clone <your-repo-url>
   cd market-bot-app
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Configurar variables de entorno**
   Crea un archivo `.env` en el directorio raíz:
   ```env
   BOT_TOKEN=your_telegram_bot_token_here
   MONGO_URL=your_mongodb_connection_string
   MINI_APP_URL=https://your-deployed-url.com
   ```

4. **Iniciar desarrollo**
   ```bash
   npm run dev
   ```
   Esto iniciará:
   - Servidor de desarrollo del frontend (Vite)
   - Servidor backend (Express + Bot)
   - Túnel ngrok para pruebas de webhook

### Scripts Disponibles

- `npm start` - Iniciar servidor de producción
- `npm run dev` - Iniciar todos los servicios en modo desarrollo
- `npm run start:frontend` - Iniciar solo el servidor de desarrollo del frontend
- `npm run build` - Compilar el frontend para producción
- `npm run preview` - Vista previa de la compilación de producción

## 📁 Estructura del Proyecto

```
market-bot-app/
├── src/
│   ├── frontend/           # Frontend application
│   │   ├── components/     # UI components (Catalog, ProductDetails, Purchases)
│   │   ├── utils/          # Utilities (telegram integration, navigation)
│   │   └── main.js         # App entry point
│   ├── server/             # Backend server
│   │   ├── index.js        # Server setup
│   │   ├── botCommands.js  # Telegram bot handlers
│   │   ├── database.js     # MongoDB connection and models
│   │   └── endpoints.js    # Express API routes
│   └── style.css           # Global styles
├── dist/                   # Production build output
├── Dockerfile              # Docker configuration
├── fly.toml               # Fly.io deployment config
└── package.json           # Dependencies and scripts
```

## 🎨 Descripción de Características Clave

### Comandos del Bot de Telegram

- `/start` - Mensaje de bienvenida con botón de catálogo y visor de productos
- Botón **View Products** - Muestra todos los productos con imágenes directamente en el chat

### Navegación de la Aplicación Web

La aplicación proporciona una navegación fluida a través de tres vistas principales:

1. **Vista de Catálogo** - Explora todos los productos disponibles
2. **Detalles del Producto** - Consulta información detallada y realiza compras
3. **Vista de Compras** - Consulta tu historial de compras

La navegación funciona a través de:
- El botón de retroceso nativo de Telegram (en miniapp)
- Botón de retroceso personalizado (en navegadores web)
- Botones de acción en la parte inferior

### Esquema de la Base de Datos

Los productos se almacenan con la siguiente estructura:
```javascript
{
  id: Number,
  title: String,
  description: String,
  price: Number,
  thumbnail: String,      // Image URL
  downloadUrl: String     // Download link for purchased items
}
```

## 🎯 Guía de Personalización

### Agregar Nuevos Productos

Puedes agregar productos directamente a MongoDB o crear un script:

```javascript
await Product.create({
  id: 7,
  title: "Your Product",
  description: "Detailed description here...",
  price: 99.99,
  thumbnail: "https://your-image-url.com/image.png",
  downloadUrl: "#"
});
```

### Estilos

Todos los estilos están en `src/style.css`. La aplicación utiliza variables CSS que se adaptan al tema de Telegram:

```css
--bg-color
--text-color
--button-color
--button-text-color
--secondary-bg-color
```

### Mensajes del Bot

Edita los mensajes de bienvenida y las respuestas del bot en `src/server/botCommands.js`.

## 🚀 Despliegue

### Desplegar en Fly.io

1. Instala el CLI de Fly: `curl -L https://fly.io/install.sh | sh`
2. Inicia sesión: `fly auth login`
3. Despliega: `fly deploy`

### Usando Docker

```bash
docker build -t market-bot .
docker run -p 3000:3000 --env-file .env market-bot
```

## 🔧 Configuración

### Configuración de MongoDB

La aplicación requiere una base de datos MongoDB. Puedes usar:
- MongoDB Atlas (en la nube)
- Instancia local de MongoDB
- Contenedor Docker

### Configuración del Bot de Telegram

1. Habla con [@BotFather](https://t.me/botfather)
2. Crea un nuevo bot con `/newbot`
3. Copia el token en tu archivo `.env`
4. Configura la URL del webhook (se hace automáticamente por la aplicación)

### URL de la Miniapp

Configúrala con la URL de tu aplicación desplegada en `.env`. Para desarrollo local, usa la URL de ngrok.

## 📝 Notas

- Esta es una **prueba de concepto** y aplicación de demostración
- La funcionalidad de compra está simulada (no hay pagos reales)
- Diseñada como punto de partida para implementaciones personalizadas
- Ideal para vender cursos, productos digitales o servicios

## 🤝 Contribuciones

Siéntete libre de bifurcar este proyecto y personalizarlo según tus necesidades. ¡Las solicitudes de extracción (pull requests) son bienvenidas!

## 📄 Licencia

Licencia MIT - siéntete libre de usar este proyecto para fines personales o comerciales.

## 🐛 Problemas Conocidos

- El estado de las compras no se persiste (se almacena solo en memoria)
- No hay integración de pagos reales (solo simulado)
- La funcionalidad de descarga es un marcador de posición

## 🔮 Mejoras Futuras

- Integración de pagos reales (Stripe, PayPal, Pagos de Telegram)
- Autenticación de usuario e historial de compras persistente
- Panel de administración para gestión de productos
- Notificaciones por correo electrónico
- Sistema de entrega de archivos
- Analítica e informes

---

Construido con ❤️ para el ecosistema de Telegram
