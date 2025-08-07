# 💻 Control de Consumo Minero

Sistema web interactivo para registrar y controlar el consumo y entrega de materiales en operaciones mineras, con roles de usuario (`admin` y `usuario`) y un diseño adaptable a modo claro/oscuro.

## 🚀 Funcionalidades

- Registro de consumo por lugar y mina.
- Registro de entregas y stock inicial.
- Panel de administración (solo para admin):
  - Registrar y eliminar usuarios.
  - Cambiar contraseñas.
  - Ver y eliminar registros.
  - Descargar datos como Excel.
- Cálculo automático de stock.
- Control de acceso con login.
- Interfaz responsiva con soporte para modo oscuro.

## 📦 Requisitos

- Python 3.8 o superior
- Ver dependencias en `requirements.txt`

## 🔧 Instalación

1. Clona este repositorio o descarga los archivos.
2. Instala las dependencias:

```bash
pip install -r requirements.txt
```

3. Ejecuta la app:

```bash
streamlit run ai_studio_code.py
```

## 👤 Credenciales por defecto

- Usuario: `admin`
- Contraseña: `1234`

> Se recomienda cambiar la contraseña por seguridad.

## 📁 Archivos relevantes

- `ai_studio_code.py`: archivo principal del sistema.
- `usuarios.json`: base de datos local de usuarios.
- `registro_consumo.xlsx`: almacena los registros.