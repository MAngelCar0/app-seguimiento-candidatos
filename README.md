#  Sistema de Seguimiento de Candidatos

##  Introducción

El **Sistema de Seguimiento de Candidatos** es una aplicación web diseñada para gestionar y visualizar la información de los postulantes de una empresa de forma eficiente y organizada.  
Su objetivo principal es facilitar al equipo de reclutamiento el control del estado de los candidatos durante las diferentes etapas del proceso de selección.

### ¿Qué es?

Es una aplicación **frontend** desarrollada con **React.js** (utilizando **Vite** como entorno de desarrollo rápido) que simula la gestión de candidatos mediante una **API falsa** basada en **JSON Server**.

### ¿Para qué se usa?

Se utiliza para:

- Registrar y visualizar candidatos.  
- Filtrar y buscar información relevante.  
- Simular operaciones CRUD (crear, leer, actualizar y eliminar) sobre una API falsa.  
- Ofrecer una interfaz moderna e intuitiva para los reclutadores.  

---

##  Stack de Desarrollo

| Tecnología | Descripción | Versión |
|-------------|-------------|----------|
| ⚛️ **React** | Biblioteca principal para la interfaz de usuario | 18.x |
| ⚡ **Vite** | Entorno de desarrollo rápido para React | 5.x |
| 💻 **JavaScript (ES6+)** | Lenguaje de programación utilizado | — |
| 🧱 **HTML5 / CSS3** | Estructura y estilos base del proyecto | — |
| 📦 **JSON Server** | Simulación de API REST para pruebas | — |
| 🔧 **Node.js / npm** | Gestión de dependencias y ejecución local | 20.x / 10.x |

---

## 📂 Estructura del Proyecto

La estructura de carpetas propuesta es la siguiente:

├── src/
│ ├── api/
│ │ └── candidateService.js
│ ├── components/
│ │ ├── CandidateCard.jsx
│ │ └── Header.jsx
│ ├── helps/
│ │ └── formatDate.js
│ ├── pages/
│ │ ├── Home.jsx
│ │ └── CandidateDetail.jsx
│ ├── routes/
│ │ └── AppRoutes.jsx
│ ├── App.jsx
│ └── main.jsx
├── db.json
├── package.json
└── vite.config.js


### Descripción de carpetas

- **`api/`** → Contiene los servicios que interactúan con la API falsa (JSON Server).  
- **`components/`** → Contiene componentes reutilizables (botones, tarjetas, headers, etc.).  
- **`helps/`** → Incluye funciones auxiliares y utilitarias de uso común.  
- **`pages/`** → Contiene las páginas principales del sistema (pantallas completas).  
- **`routes/`** → Define y organiza las rutas de navegación del proyecto.  
- **`db.json`** → Archivo que simula la base de datos de candidatos.  

---

## ⚙️ Instalación

Sigue los pasos a continuación para ejecutar el proyecto localmente:

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/tu-usuario/seguimiento-candidatos.git

cd seguimiento-candidatos
npm install
npm install -g json-server

Crear un archivo db.json en la raíz con datos simulados.

Ejecutar JSON Server:

npx json-server --watch db.json --port 3001

Iniciar el servidor de desarrollo:

npm run dev

## Colaboración (Pull Request)

Si deseas colaborar en el proyecto, sigue estos pasos:

Contacta al autor por correo electrónico para coordinar la colaboración.

Haz un fork del repositorio y crea una nueva rama para tus cambios:

git checkout -b feature/nueva-funcionalidad

Realiza tus modificaciones y haz commit:

git commit -m "Agrega nueva funcionalidad"

Sube tus cambios y crea un Pull Request desde GitHub.

En el Pull Request, describe claramente los cambios realizados y su propósito.

Participa en la discusión y ajustes necesarios hasta que se apruebe tu contribución.

## Contacto

Email: trucutrucu@gmail.com

LinkedIn: linkedin.com/in/tintantun

Twitter: @tintantun

