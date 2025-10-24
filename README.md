
# Seguimiento de Pacientes de Veterinaria

Este es un proyecto de una aplicación para el seguimiento de pacientes de una veterinaria. La aplicación permite a los usuarios agregar, editar y eliminar pacientes, así como ver un listado de los pacientes existentes.

## Características

- **Agregar Pacientes**: Permite agregar nuevos pacientes a la lista.
- **Editar Pacientes**: Permite editar la información de un paciente existente.
- **Eliminar Pacientes**: Permite eliminar pacientes de la lista.
- **Listado de Pacientes**: Muestra un listado de todos los pacientes.
- **Notificaciones**: Muestra notificaciones al agregar, editar o eliminar un paciente.
- **Persistencia de Datos**: Los datos de los pacientes se guardan en el Local Storage para que no se pierdan al recargar la página.

## Tecnologías Utilizadas

- **React**: Biblioteca de JavaScript para construir interfaces de usuario.
- **Vite**: Herramienta de compilación y desarrollo rápido para proyectos web modernos.
- **TypeScript**: Superset de JavaScript que añade tipado estático.
- **Zustand**: Pequeña y rápida librería de manejo de estado para React.
- **Tailwind CSS**: Framework de CSS para un diseño rápido y personalizado.
- **React Hook Form**: Librería para manejar formularios en React.
- **React Toastify**: Librería para mostrar notificaciones.
- **UUID**: Para generar identificadores únicos para los pacientes.

## Cómo Empezar

Sigue estos pasos para instalar y correr el proyecto en tu máquina local.

### Prerrequisitos

Asegúrate de tener Node.js y npm (o yarn) instalados en tu sistema.

- [Node.js](https://nodejs.org/)
- [npm](https://www.npmjs.com/get-npm) (o [yarn](https://yarnpkg.com/))

### Instalación

1.  Clona el repositorio:

    ```bash
    git clone https://github.com/tu-usuario/patients-zustand.git
    ```

2.  Navega al directorio del proyecto:

    ```bash
    cd patients-zustand
    ```

3.  Instala las dependencias:

    ```bash
    npm install
    ```

    o si usas yarn:

    ```bash
    yarn install
    ```

### Uso

Para iniciar la aplicación en modo de desarrollo, corre el siguiente comando:

```bash
npm run dev
```

o si usas yarn:

```bash
yarn dev
```

Esto iniciará la aplicación en `http://localhost:5173` (o en el puerto que tengas configurado).

## Scripts Disponibles

En el archivo `package.json`, encontrarás los siguientes scripts:

-   `npm run dev`: Inicia la aplicación en modo de desarrollo.
-   `npm run build`: Compila la aplicación para producción.
-   `npm run lint`: Revisa el código con ESLint.
-   `npm run preview`: Inicia un servidor de previsualización de la compilación de producción.

## Capturas de Pantalla

*Aquí puedes agregar capturas de pantalla de tu aplicación.*

### Formulario de Pacientes

![Formulario de Pacientes](https://i.imgur.com/tu-imagen.png)

### Listado de Pacientes

![Listado de Pacientes](https://i.imgur.com/tu-otra-imagen.png)
