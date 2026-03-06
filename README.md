# AntCoins

Proyecto desarrollado para la gestión de gastos hormigas

## GitFlow del Proyecto

El repositorio utiliza una estrategia de ramas basada en GitFlow:

- **main**
  - Contiene la versión estable del proyecto.

- **develop**
  - Rama de integración donde se unen los cambios antes de pasar a producción.

- **feature branches**
  - Ramas para desarrollo individual de funcionalidades.

### Ramas del equipo

- `feature/alejandra`
- `feature/franyelis`

Cada integrante trabaja en su rama y luego crea un **Pull Request hacia `develop`**.

## Flujo de trabajo

1. Crear o actualizar una rama feature desde `develop`.
2. Realizar commits con cambios.
3. Crear Pull Request hacia `develop`.
4. Revisar y aprobar cambios.
5. Cuando el proyecto esté listo, `develop` se fusiona con `main`.

## Reglas de colaboración

- No trabajar directamente en `main`.
- Todos los cambios deben pasar por **Pull Request**.
- Mantener commits claros y descriptivos.
- Actualizar la rama con `develop` regularmente.
