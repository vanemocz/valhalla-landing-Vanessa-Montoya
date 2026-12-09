# Registro de uso de IA

## Prompt 1
**Objetivo:** [Qué necesitaba resolver]Saber que configuraciones debia usar para la creacion de ramas si el proyecto era solo manejado por mi.

**Prompt exacto:**
> seras el guia de buenas practicas en github para que se vea un trabajo profesional y yo necesito saber como se hace la configuracion en github para trabajar con ramas si solo voy a trabajar yo..

**Técnica aplicada:** [Rol, contexto, tarea, restricciones y formato].

**Resumen de la respuesta:** [Qué respondió la IA].¡Perfecto! Voy a asumir el papel de tu guía de buenas prácticas en GitHub. El objetivo será que tus repositorios tengan una estructura profesional, que el historial de cambios sea limpio y que trabajes con un flujo de desarrollo ordenado, aunque seas la única persona del proyecto.

Hay algo importante que debes tener claro: trabajar solo no significa que debas trabajar directamente sobre la rama principal (main). De hecho, te recomiendo utilizar un flujo basado en ramas, similar al que utilizan muchos equipos profesionales.

1. Estrategia de ramas recomendada
Para trabajar individualmente, te recomiendo una versión sencilla de GitHub Flow.

Flujo de trabajo
main

Código estable y funcional

Creas una rama para desarrollar

feature/nombre-funcionalidad

Desarrollo de una nueva funcionalidad

Pruebas y revisión de cambios

Pull Request

Revisión de tu propio código

Aprobación y fusión

main

Versión actualizada y estable

2. ¿Qué ramas debes crear?
No necesitas muchas ramas. Para empezar, recomiendo esta nomenclatura:

Rama

Propósito

main

Código estable del proyecto

feature/*

Nuevas funcionalidades

fix/*

Corrección de errores

docs/*

Documentación

refactor/*

Mejoras internas del código

Ejemplos:


bash
feature/login
feature/dashboard
feature/user-management

fix/login-validation
fix/database-connection

docs/update-readme
refactor/authentication
No necesitas crear todas estas ramas desde el principio. Las vas creando según las tareas que tengas.

3. Configuración profesional en GitHub
Ahora vamos a la parte importante: configurar GitHub para proteger tu rama principal.

How to set up branch protection rules in GitHub
 
Paso 1. Crear tu repositorio
En GitHub:

Ingresa a GitHub.

Selecciona New repository.

Coloca el nombre de tu proyecto.

Selecciona Private o Public, según corresponda.

Activa Add a README file.

Crea el repositorio.

Paso 2. Configurar la rama principal
Entra en tu repositorio:

Ve a Settings.

En el menú lateral selecciona Branches.

Busca la sección Branch protection rules o Rulesets, según la interfaz disponible.

Crea una regla para la rama main.

Mi recomendación para un proyecto individual:

Configuración de protección de main
Recomendada
Opciones que debes configurar en la protección de la rama.

Require a pull request before merging

Activar
Evita integrar cambios directamente sin pasar por un Pull Request.

Require approvals

Desactivar
Como trabajas solo, no necesitas exigir aprobaciones de otra persona.

Require status checks to pass

Activar cuando tengas CI
Permite exigir que las pruebas automáticas pasen antes de fusionar.

Require conversation resolution

Activar
Exige resolver los comentarios de revisión.

Block force pushes

Activar
Evita sobrescribir el historial de la rama principal.

Restrict deletions

Activar
Evita eliminar accidentalmente main.

Una consideración: si utilizas reglas que exigen Pull Requests, configura también la posibilidad de fusionar tus propios Pull Requests. No exijas aprobación obligatoria de otra persona porque podrías bloquearte a ti mismo.

4. Cómo trabajar desde tu computador
Una vez configurado GitHub, tu flujo diario será el siguiente.

A. Clonar el repositorio

bash
git clone URL_DE_TU_REPOSITORIO

cd nombre-del-proyecto
B. Crear una rama para trabajar
Por ejemplo, vas a desarrollar el módulo de autenticación:


bash
git checkout main

git pull origin main

git checkout -b feature/authentication
C. Trabajar y guardar cambios
Cuando termines una parte de tu trabajo:


bash
git add .

git commit -m "feat: implement authentication module"
D. Subir tu rama a GitHub

bash
git push -u origin feature/authentication
E. Crear un Pull Request
En GitHub:

Entra al repositorio.

Selecciona Compare & pull request.

Verifica que la rama base sea main.

Verifica que la rama de comparación sea feature/authentication.

Escribe una descripción de los cambios.

Crea el Pull Request.

Revisa tu propio código.

Fusiona con Merge pull request.

F. Actualizar tu repositorio local
Una vez fusionado:


bash
git checkout main

git pull origin main

git branch -d feature/authentication
Y ya puedes comenzar la siguiente funcionalidad.

5. Convenciones profesionales que debes adoptar
Además de las ramas, te recomiendo establecer estas reglas:

Commits convencionales (Conventional Commits)

Utiliza este formato:


text
tipo: descripción del cambio
Tipo

Uso

feat

Nueva funcionalidad

fix

Corrección de errores

docs

Documentación

refactor

Reestructuración del código

test

Pruebas

chore

Mantenimiento

Ejemplos:


bash
git commit -m "feat: add user registration"
git commit -m "fix: correct login validation"
git commit -m "docs: update installation guide"
git commit -m "test: add authentication tests"
Estructura del repositorio

Te recomiendo comenzar con:


text
nombre-del-proyecto/
│
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE/
│
├── src/
├── tests/
├── docs/
│
├── .gitignore
├── README.md
├── LICENSE
└── CHANGELOG.md
La estructura src y tests puede variar dependiendo de la tecnología que utilices.

6. Mi recomendación final
Para tu caso, establecería estas reglas de trabajo:

Nunca desarrollar directamente sobre main.

Crear una rama por funcionalidad o corrección.

Utilizar nombres de ramas descriptivos.

Escribir commits con Conventional Commits.

Crear Pull Requests incluso cuando trabajes solo.

Revisar los cambios antes de fusionarlos.

Mantener main siempre funcional.

Incorporar GitHub Actions para ejecutar pruebas automáticamente cuando el proyecto lo requiera.

**Qué conservé o cambié y por qué:** Me quedo con la guia de la configuracion pero creo mis propias ramas, con las ideas que ya tenia.

