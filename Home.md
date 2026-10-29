### Requerimientos Funcionales (RF)

| Código | Requerimiento | Descripción |
| :--- | :--- | :--- |
| **RF01** | Selección de Modo | El sistema permite iniciar partidas en modo Solitario o Multijugador Local 1v1 en simultáneo. |
| **RF02** | Control y Teclado | Permite rotar, mover y acelerar la caída de piezas. Usa controles independientes (Flechas para P1 y WASD para P2). |
| **RF03** | Piezas Elementales | Generación aleatoria de piezas especiales (Fuego: destruye área 3x3; Hielo: congela o ralentiza el tablero). |
| **RF04** | Gravedad en Cascada | Al completar una fila, los bloques superiores descienden automáticamente rellenando los huecos vacíos. |
| **RF05** | Líneas de Castigo | Al completar 4 líneas simultáneas (Tetris), se inyectan líneas de basura en la parte inferior del tablero del oponente. |
| **RF06** | Patrón DAO / DTO | Almacenamiento seguro de los puntajes finales en una base de datos local usando objetos de transferencia (DTO) y DAO. |
| **RF07** | Ranking Histórico | Muestra en pantalla el listado de las mejores puntuaciones registradas en la base de datos. |

### Requerimientos No Funcionales (RNF)

| Código | Requerimiento | Descripción |
| :--- | :--- | :--- |
| **RNF01** | Entorno de Desarrollo | Aplicación desarrollada en lenguaje Java utilizando el IDE IntelliJ IDEA. |
| **RNF02** | Nomenclatura en Español | Todos los paquetes, clases, métodos, atributos y variables deben nombrarse estrictamente en idioma español. |
| **RNF03** | Desempeño Gráfico | El bucle principal del juego (Game Loop) debe garantizar una ejecución fluida a 60 FPS. |