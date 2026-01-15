# 💳 Alke Wallet - Billetera Digital

## 📋 Descripción del Proyecto

Alke Wallet es una aplicación web de billetera digital que permite a los usuarios gestionar sus activos financieros de manera segura y conveniente. El proyecto fue desarrollado como parte del Módulo 2: Fundamentos del desarrollo Front-end.

## 🎯 Objetivo

Desarrollar una aplicación de billetera digital funcional, segura y fácil de usar que proporcione a los usuarios una solución confiable para administrar sus activos financieros de manera digital.

## ✨ Características Principales

### Funcionalidades Implementadas:

- **🔐 Inicio de Sesión**: Sistema de autenticación con credenciales seguras
- **💰 Gestión de Fondos**: 
  - Visualización de saldo disponible en tiempo real
  - Realización de depósitos con montos personalizados o rápidos
  - Actualización automática del saldo
- **📤 Envío de Fondos**: 
  - Transferencias a contactos registrados
  - Agenda de contactos con información bancaria
  - Búsqueda de contactos por nombre o alias
  - Validación de saldo antes de realizar transferencias
- **📊 Historial de Transacciones**: 
  - Registro completo de todas las operaciones
  - Filtrado por tipo de movimiento (depósitos/envíos)
  - Visualización clara con códigos de color
- **👥 Gestión de Contactos**:
  - Agregar nuevos contactos con validación de CBU
  - Almacenamiento persistente de contactos

## 🛠️ Tecnologías Utilizadas

- **HTML5**: Estructura semántica de la aplicación
- **CSS3**: Estilos personalizados y diseño responsive
- **JavaScript**: Lógica de negocio y manipulación del DOM
- **jQuery 3.6.0**: Simplificación de eventos y manipulación del DOM
- **Bootstrap 5.3.0**: Framework CSS para diseño responsive
- **Font Awesome 6.4.0**: Iconografía
- **LocalStorage**: Persistencia de datos del lado del cliente

## 📁 Estructura del Proyecto

```
alke-wallet/
├── index.html              # Página de bienvenida principal
├── html/
│   ├── login.html           # Pantalla de inicio de sesión
│   ├── menu.html            # Menú principal con saldo
│   ├── deposit.html         # Pantalla de depósitos
│   ├── sendmoney.html       # Pantalla de envío de dinero
│   └── transactions.html    # Historial de movimientos
├── readme.md                # Documentación del proyecto
└── .gitignore              # Archivos ignorados por Git
```

## 🚀 Instalación y Uso

### Requisitos Previos
- Navegador web moderno (Chrome, Firefox, Safari, Edge)
- No requiere instalación de dependencias adicionales

### Pasos para ejecutar:

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/tu-usuario/alke-wallet.git
   cd alke-wallet
   ```

2. **Abrir el proyecto**
   - Abre el archivo `index.html` en tu navegador
   - O navega directamente a `html/login.html`

3. **Credenciales de acceso**
   ```
   Email: usuario@wallet.com
   Contraseña: 12345
   ```

## 📱 Pantallas de la Aplicación

### 0. Página de Bienvenida (index.html)
- Presentación de Alke Wallet
- Características principales del proyecto
- Botón de acceso a la aplicación
- Tecnologías utilizadas

### 1. Login (login.html)
- Validación de credenciales con jQuery
- Alertas de Bootstrap para mensajes de error/éxito
- Redirección automática al menú principal

### 2. Menú Principal (menu.html)
- Visualización del saldo actual
- Botones de navegación con animaciones
- Mensajes de redirección informativos

### 3. Depósitos (deposit.html)
- Muestra saldo actual antes de depositar
- Botones de montos rápidos
- Validación de monto mínimo ($1,000)
- Confirmación visual del depósito realizado

### 4. Enviar Dinero (sendmoney.html)
- Lista de contactos frecuentes
- Búsqueda de contactos por nombre/alias
- Formulario para agregar nuevos contactos
- Validación de CBU (22 dígitos)
- Selección visual de contacto
- Validación de saldo antes de enviar

### 5. Últimos Movimientos (transactions.html)
- Historial completo de transacciones
- Filtro por tipo de movimiento
- Códigos de color para depósitos/envíos
- Formato de montos con separadores de miles

## 💾 Almacenamiento de Datos

La aplicación utiliza **LocalStorage** para persistir:
- Saldo del usuario
- Lista de contactos
- Historial de transacciones

## 🎨 Aspectos Destacados del Diseño

- **Diseño Responsive**: Adaptable a diferentes tamaños de pantalla
- **Paleta de Colores**: Gradientes modernos (púrpura/violeta)
- **Animaciones**: Transiciones suaves en hover y clicks
- **UX/UI**: Interfaz intuitiva y fácil de navegar
- **Feedback Visual**: Alertas, mensajes de confirmación y estados

## ✅ Requisitos Cumplidos

### Requerimientos Generales:
- ✅ Registro e inicio de sesión con credenciales
- ✅ Administración de fondos (ver saldo, depósitos)
- ✅ Envío de fondos simulado
- ✅ Historial completo de transacciones

### Requerimientos Técnicos:
- ✅ HTML con estructura semántica
- ✅ CSS con diseño responsive
- ✅ JavaScript para funcionalidades dinámicas
- ✅ Bootstrap para componentes visuales
- ✅ jQuery para manipulación del DOM

## 🔍 Validaciones Implementadas

- Validación de credenciales en login
- Validación de montos mínimos en depósitos
- Validación de saldo suficiente en transferencias
- Validación de formato CBU (22 dígitos numéricos)
- Validación de campos obligatorios en formularios

## 🌟 Características Adicionales

- Página de bienvenida profesional con información del proyecto
- Montos rápidos para depósitos
- Avatares con iniciales en lista de contactos
- Animaciones de redirección
- Mensajes de confirmación después de cada operación
- Formato de números con separadores de miles (CLP)
- Diseño responsive y moderno

## 📝 Notas de Desarrollo

- El proyecto utiliza vanilla JavaScript y jQuery según lo solicitado
- Los estilos están integrados en cada archivo HTML para facilitar la portabilidad
- No se requiere servidor backend, funciona completamente en el cliente
- Los datos se reinician al limpiar el LocalStorage del navegador

## 👨‍💻 Autor

Desarrollado como proyecto del Módulo 2 - Fundamentos del desarrollo Front-end

## 📄 Licencia

Este proyecto fue desarrollado con fines educativos.

---

⭐ **Nota**: Este proyecto es una simulación educativa y no debe utilizarse para transacciones reales.
