# Flask Auth App

![Flask](https://img.shields.io/badge/Flask-2.3+-000000?logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0+-red)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

Aplicación web con sistema de autenticación (login/register) usando **Flask**, **SQLAlchemy** y **Bootstrap 5**.

## Características

- Registro de usuarios con email y contraseña
- Inicio de sesión seguro
- Dashboard protegido por autenticación
- Contraseñas hasheadas con Werkzeug
- Protección CSRF con Flask-WTF
- Sesiones gestionadas con Flask-Login
- Base de datos SQLite
- Diseño responsive con Bootstrap 5

## Requisitos

- Python 3.8+
- pip

## Cómo ejecutar

```bash
# Clonar el repositorio
git clone https://github.com/Litios0912/flask-auth-app.git
cd flask-auth-app

# Crear entorno virtual
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar la aplicación
python app.py
```

Abrir http://localhost:5000 en el navegador.

## Estructura del proyecto

```
flask-auth-app/
├── app.py
├── config.py
├── models.py
├── forms.py
├── routes.py
├── requirements.txt
├── .gitignore
├── static/
│   └── style.css
└── templates/
    ├── base.html
    ├── index.html
    ├── login.html
    ├── register.html
    └── dashboard.html
```
