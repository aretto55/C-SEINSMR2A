# C-SEINSMR2A

# 🧪 Simulador de Ransomware y Recuperador en C#

> ⚠️ **Proyecto exclusivamente educativo.** Esto es una simulación hecha para aprender cómo funciona el malware y cómo se defiende uno de él. **No debe usarse contra sistemas, archivos o personas sin permiso.**

## 📖 Descripción

Este repositorio contiene dos programas de consola escritos **únicamente en C#** (.NET):

| Proyecto | Función |
|---|---|
| **SimuladorRansomware** | Simula el comportamiento de un ransomware sobre una carpeta de pruebas controlada. |
| **RecuperadorArchivos** | Actúa como "antivirus": revierte los cambios y recupera los archivos afectados. |

Se desarrolló como práctica de **Seguridad Informática (SMR, UT4: Malware y Antimalware)**.

## 🎯 Objetivos de aprendizaje

- Entender cómo actúa un ransomware: recorrer archivos, modificarlos y dejar una nota.
- Practicar el manejo de archivos y carpetas en C# (`System.IO`).
- Programar la lógica inversa para detectar y recuperar los archivos.
- Reflexionar sobre la prevención: copias de seguridad, permisos y buenas prácticas.

## 🔒 Medidas de seguridad

- Solo actúa sobre una carpeta de laboratorio: `Documentos/LaboratorioRansomware/simulacion`.
- Está pensado para ejecutarse en una **máquina virtual** (Windows 11), nunca en un equipo con datos reales.
- Los archivos de prueba son ficticios y se pueden regenerar.
  

## 🛠️ Requisitos

- Windows 10/11 (recomendado en máquina virtual)
- [.NET SDK](https://dotnet.microsoft.com/download) <versión>
- Visual Studio 2022 o Visual Studio Code

## 🚀 Instalación y uso

```bash
# 1. Clonar el repositorio
git clone https://github.com/<tu-usuario>/<tu-repo>.git
cd <tu-repo>

# 2. Preparar la carpeta de laboratorio con archivos de prueba
#    (Documentos/LaboratorioRansomware/simulacion)

# 3. Ejecutar el simulador
cd SimuladorRansomware
dotnet run

# 4. Ejecutar el recuperador
cd ../RecuperadorArchivos
dotnet run
```

## 📂 Estructura del proyecto

```
.
├── SimuladorRansomware/     # Simulación del ataque
│   └── Program.cs
├── RecuperadorArchivos/     # "Antivirus" que recupera los archivos
│   └── Program.cs
├── capturas/                # Capturas de pantalla de la ejecución
└── README.md
```

## ⚙️ Cómo funciona

1. **Simulador**: recorre los archivos de la carpeta de pruebas, los modifica <describe qué hace: renombrar, cambiar extensión, cifrado César...> y crea una nota de rescate simulada.
2. **Recuperador**: detecta los archivos afectados y los restaura a su estado original <describe cómo: revertir extensión, descifrar...>.

## 📸 Capturas

<Añade aquí capturas del antes, durante y después de la ejecución>

## 🧠 Conclusiones y prevención

- Hacer **copias de seguridad** periódicas (regla 3-2-1).
- Mantener el sistema y el antivirus **actualizados**.
- No abrir **archivos adjuntos ni enlaces** sospechosos.
- Aplicar el **principio de mínimo privilegio** en los permisos.

## 📄 Licencia

Distribuido bajo licencia MIT, **solo con fines educativos**. Consulta el archivo `LICENSE`.

## 👤 Autor

Arkaitz - Hugo · Seguridad Informática, SMR
