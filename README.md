[README.md](https://github.com/user-attachments/files/36989382/README.md)
# RoboToolkit

Lanzador portátil de comandos de PowerShell para Windows, con interfaz gráfica de estilo terminal.

<img width="2306" height="935" alt="image" src="https://github.com/user-attachments/assets/e7d6988a-4d7d-4b7c-bc7d-337eae3d330e" />


## Para qué sirve

RoboToolkit guarda los comandos de PowerShell que usás seguido y los ejecuta con un clic, sin tener que recordarlos ni volver a escribirlos. Está pensado para soporte técnico, administración de equipos y uso personal.

No necesita instalación: se puede llevar en un pendrive junto con tus comandos.

## Cómo funciona

1. Presioná **Nuevo comando** y poné un título y la línea de PowerShell. Puede tener varias líneas.
2. Elegí cómo se ejecuta:

   | Modo | Qué hace |
   |---|---|
   | Mostrar el resultado acá | Corre dentro del programa y muestra la salida en pantalla. |
   | Ventana de PowerShell | Abre una ventana aparte. Es el modo indicado si el comando hace preguntas. |
   | Ventana como administrador | Igual que el anterior, con permisos elevados y el aviso de Windows. |

3. Presioná **Ejecutar**.

## Características

- Agregar, editar y eliminar comandos, con confirmación antes de eliminar.
- Salida en vivo, con los errores diferenciados y el código de salida si algo falla.
- Botón para detener un comando junto con los procesos que haya abierto.
- Botón para copiar el resultado.
- Muestra correctamente los acentos, también en programas clásicos como `ipconfig`.
- Conserva en pantalla las últimas 5000 líneas de cada ejecución.
- Si el archivo de comandos está dañado, lo aparta con otro nombre en lugar de perderlo.
- Se adapta a ventanas angostas.

## Dónde se guardan los datos

Los comandos se guardan en `data/comandos.json`, junto al ejecutable. Para llevar el programa a otro equipo alcanza con copiar `RoboToolkit.exe` y la carpeta `data`.

> [!WARNING]
> Los comandos se guardan como texto común: no escribas contraseñas en ellos. Se ejecutan tal como están escritos, así que usá solo comandos que conozcas y en equipos donde tengas autorización.

## Tecnologías

- **[Rust](https://www.rust-lang.org/)** (edición 2024): lenguaje de toda la aplicación.
- **[egui / eframe](https://github.com/emilk/egui)**: interfaz gráfica.
- **[serde](https://serde.rs/) y serde_json**: lectura y guardado de los comandos.
- **[windows-rs](https://github.com/microsoft/windows-rs)**: acceso a la API de Windows para agrupar procesos y pedir permisos de administrador.
- **Windows PowerShell**: ejecución de los comandos.

## Compilar

Requiere Windows de 64 bits, [Rust](https://rustup.rs/) estable y las herramientas de compilación de C++ de Visual Studio.

```powershell
cd codigo
cargo test
cargo build --release
```

El ejecutable queda en `codigo\target\release\RoboToolkit.exe`.

## Estructura

```text
codigo/src/main.rs       Ventana e inicio
codigo/src/app.rs        Pantallas y estado
codigo/src/tema.rs       Colores, tipografía y controles
codigo/src/comandos.rs   Lectura y guardado de comandos
codigo/src/ejecutar.rs   Ejecución en PowerShell
diseno/                  Guía visual, logo y maqueta
```

## Autor

Desarrollado por **Javier Berazain** (MrRobotech): [Portfolio](https://mrrobotech.github.io/) · [GitHub](https://github.com/MrRobotech)
