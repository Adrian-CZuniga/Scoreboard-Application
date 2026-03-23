# ⚽ **SoccerApp — Digital Football Scoreboard**  
_Versión pública de demostración / Showcase_

> Una aplicación Android para gestionar y controlar partidos de forma **simple, flexible y personalizable**.

---

## 📱 Descripción general

**SoccerApp** es una aplicación móvil desarrollada en **Kotlin (Android)** que permite crear, configurar y gestionar partidos de fútbol con un marcador digital en tiempo real.  
Está pensada para **entrenadores, jugadores recreativos y equipos amateur** que buscan una herramienta confiable para administrar encuentros, resultados y torneos sin conexión a Internet.

> ⚙️ _Versión interna actual: v1.0 (lanzamiento privado)_  
> 🧪 _Este repositorio público muestra el concepto, arquitectura y diseño general del proyecto._

---

## 🏗️ Decisiones arquitectónicas

| Capa | Tecnología | Descripción |
|------|-------------|--------------|
| **Lenguaje** | Kotlin | Código nativo moderno y seguro para Android. |
| **UI Framework** | Jetpack Compose | Interfaces declarativas, reactivas y escalables. |
| **Arquitectura** | MVVM | Separación entre datos, lógica y presentación. |
| **Base de datos** | Room | Persistencia local eficiente sin conexión a Internet. |
| **Gestión de estado** | StateFlow / LiveData | Comunicación reactiva entre ViewModels y UI. |
| **Almacenamiento adicional** | Archivos locales (JSON / Preferences) | Para guardar las configuraciones del usuario globales. |

---

## 🧠 Estructura de navegación

La aplicación se organiza en **tres secciones principales** con diferentes pantallas en cada seccion, funcionando como hubs de navegación:

### 🏠 Main Section
- Lista los últimos partidos creados o en curso.  
- Permite acceder a crear nuevos equipos.
- Permite acceder a crear reglas personalizadas.
- Acceso rápido a configuraciones generales.  
- Navegación dinámica a los partidos dependiendo de si este esta en curso:
  - En curso → `MatchScreen`
  - Finalizado → `MatchDetailsScreen`

### ⭐ Create Section
- Es la seccion donde puedes crear, establecer o gestionar como crear un partido, es decir, que reglas, equipos y hasta fecha y hora tendra el encuentro.   
- Esta seccion te guia paso a paso para crear tu propio partido.
- Para usuarios mas casuales, se pueden establecer reglas rapidas que permitan saltarse todo el proceso de creacion y usar reglas prestablecidas ya sean tuyas, o las basadas en torneos reales.

### 📊 Match Section
- Permite iniciar el partido con las reglas configuradas anteriormente.
- Controla el cronometro ya sea con los controles tipicos de pausa, hasta avanzando el tiempo o incluso avanzando al siguiente periodo de tiempo en caso de tener más de uno.
- Permite añadir goles a cada equipo y detallar la informacion de cada gol en caso de requerirlo.
- Tambien, permite añadirle faltas y establecer a que jugador se le otorga.
- Por ultimo, ver el resumen general del partido, como si vieras el minuto a minuto del encuentro.

---

## ⚡ Características principales (v1.0)

✅ **Gestión completa de partidos:**  
Crea, configura y finaliza partidos con reglas personalizables.

⏱️ **Cronómetro flexible:**  
Cuenta regresiva o progresiva, con división automática por periodos.

🏟️ **Reglas configurables:**  
- Duración (hasta 300 min)  
- Número de tiempos  
- Goles para finalizar  
- Diferencia de goles máxima  
- Penalizaciones por tarjetas  

🎨 **Gestión de equipos:**  
Asigna nombre, color y logotipo personalizado.

📊 **Marcador digital en tiempo real:**  
Control de goles, tarjetas y tiempo durante el partido.

📂 **Historial de partidos:**  
Consulta resultados previos y estadísticas generales.

---

## 🧩 Flujo de uso general

1. **Inicio →** Abrir la app.  
2. **Crear partido →** Definir reglas o usar una plantilla rápida.  
3. **Configurar equipos →** Personalizar colores, nombres y logotipos.  
4. **Jugar →** Controlar marcador, tarjetas y tiempo en tiempo real.  
5. **Finalizar →** Guardar datos y consultar el historial.

---

## 📸 Capturas de interfaz *(prototipo)*
<table>
  <tr>
    <td align="center">
      <img src="img/preview_image_1.png" width="1080" alt="Main Screen Filled Preview"/><br>
      Main Screen
    </td>
    <td align="center">
      <img src="img/preview_image_2.png" width="1080" alt="My Teams Filled Screen"/><br>
      My Teams Screens
    </td>
    <td align="center">
      <img src="img/preview_image_3.png" width="1080" alt="Detail team screen"/><br>
      Detail Screen
    </td>
  </tr>
</table>


## 🎯 Público objetivo

👥 **Entrenadores amateur:** necesitan un marcador confiable.  
🎽 **Jugadores recreativos:** buscan una forma rápida de organizar partidos.  
📊 **Aficionados:** quieren registrar estadísticas personales o de torneos locales.

---

## 🧾 Roadmap (Próximas versiones)

- [ ] 🏆 Modo Torneo (fase de grupos, eliminación directa)  
- [ ] 📈 Estadísticas avanzadas (asistencias, rendimiento)  
- [ ] ⬆️ Importación / Exportación de datos  
- [ ] 📊 Visualización gráfica de estadísticas  
- [ ] ☁️ Integracion con la nube

---

## 🧰 Tecnologías principales

![Kotlin](https://img.shields.io/badge/Kotlin-1.9.0-blue?logo=kotlin)
![Compose](https://img.shields.io/badge/Jetpack_Compose-UI-green?logo=android)
![Room](https://img.shields.io/badge/Room-Database-orange)
![MVVM](https://img.shields.io/badge/Architecture-MVVM-lightgrey)

- **Lenguaje:** Kotlin  
- **UI:** Jetpack Compose  
- **Base de datos:** Room  
- **Arquitectura:** MVVM  
- **Gestión de estado:** StateFlow / LiveData  
- **Diseño:** Material 3  

---

## 🚀 Coming soon...

> 🏁 **Disponible próximamente en Google Play Store.**  

---

## ⚖️ Licencia

© 2025 **Angel Adrián Cortés Zuñiga** — Todos los derechos reservados.  

Este repositorio es una **versión pública de demostración** del proyecto **SoccerApp**.  
El código fuente completo y las versiones internas son **propietarios y no distribuibles sin autorización**.

---
