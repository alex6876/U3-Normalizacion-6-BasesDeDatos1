# Normalización de Bases de Datos 6

## Descripción

Este documento detalla el proceso de normalización de bases de datos para un sistema de gestión de proyectos, fases, tareas, empleados, asignaciones de tareas, recursos materiales y asignaciones de recursos, recorriendo desde la forma no normalizada (0FN) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN).

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con valores múltiples o campos compuestos:

* `codigo_proyecto`, `nombre_comercial`, `Descripcion_objetivo`, `Fecha_de_inicio`, `Fecha_de_finalizacion`, `Presupuesto_asignado`, `id_Fase`, `Fase_nombre`, `Estado_fase`, `id_Tarea`, `Tarea_desc / Prioridad`, `Horas_est / Estado_T`, `id_Asignacion`, `Rol_en_Tarea / Estado_asig`, `legajo`, `Empleado_nombre`, `Categoria / Perfil_tecnico`, `asignacion_recurso`, `Fecha_devolucion / estado`, `id_material`, `Recurso_material`

### Primera Forma Normal (1FN)

Se atomizan los campos y se separan los registros en columnas individuales:

* `codigo_proyecto`, `nombre_comercial`, `Presupuesto_asignado`, `id_Fase`, `Fase_nombre`, `Fase_estado`, `id_Tarea`, `Descripcion_T`, `Prioridad`, `Horas_estimadas`, `Estado_T`, `id_asignacion`, `Rol_en_tarea`, `Estado_asignacion`, `legajo`, `Empleado_nombre`, `Categoria_laboral`, `asignacion_recurso`, `id_material`, `Recurso_tipo`

---

## Estructura de Tablas y Atributos (2FN)

### 1. Proyectos 2FN

* **PK (Clave Primaria):** `codigo_proyecto`
* **Atributos:**
* `Nombre_comercial`
* `Descripción_objetivo`
* `Fecha_de_inicio`
* `Fecha_de_finalización`
* `Presupuesto_asignado`



### 2. Fases 2FN

* **PK (Clave Primaria):** `id_Fase`
* **FK (Claves Foráneas):** `codigo_proyecto` (asociado a Proyectos)
* **Atributos:**
* `Nombre`
* `Descripción`
* `Estimación_de_horas`
* `Estado`



### 3. Tareas 2FN

* **PK (Clave Primaria):** `id_Tarea`
* **FK (Claves Foráneas):** `id_Fase` (asociado a Fases)
* **Atributos:**
* `Descripcion_T`
* `Prioridad`
* `Horas_estimadas`
* `Estado_T`



### 4. Empleados 2FN

* **PK (Clave Primaria):** `legajo`
* **Atributos:**
* `DNI`
* `Nombre`
* `Categoria_laboral`
* `Perfil_tecnico`



### 5. Asignacion_Tarea 2FN

* **PK (Clave Primaria):** `id_asignacion`
* **FK (Claves Foráneas):**
* `id_Tarea` (asociado a Tareas)
* `legajo` (asociado a Empleados)


* **Atributos:**
* `Rol_en_tarea`
* `Estado_asignacion`



### 6. Recurso_Materiales 2FN

* **PK (Clave Primaria):** `id_material`
* **Atributos:**
* `Nombre`
* `Tipo_recurso`
* `Estado_R`
* `Descripcion_R`
* `Formato_de_serie`



### 7. Asignacion_Recursos 2FN

* **PK (Clave Primaria):** `asignacion_recurso`
* **FK (Claves Foráneas):**
* `codigo_proyecto` (asociado a Proyectos)
* `id_material` (asociado a Recurso_Materiales)


* **Atributos:**
* `Fecha_devolución`
* `Estado_recurso`



---

## Estructura de Tablas y Atributos (3FN)

### 1. Proyectos 3FN

* **PK (Clave Primaria):** `codigo_proyecto`
* **Atributos:**
* `nombre_comercial`
* `Descripcion_objetivo`
* `Fecha_de_inicio`
* `Fecha_de_finalización`
* `Presupuesto_asignado`



### 2. Fases 3FN

* **PK (Clave Primaria):** `id_Fase`
* **FK (Claves Foráneas):** `codigo_proyecto` (asociado a Proyectos)
* **Atributos:**
* `Nombre`
* `Descripción`
* `Estimación_de_horas`
* `Estado`



### 3. Tareas 3FN

* **PK (Clave Primaria):** `id_Tarea`
* **FK (Claves Foráneas):** `id_Fase` (asociado a Fases)
* **Atributos:**
* `Descripcion_T`
* `Prioridad`
* `Horas_estimadas`
* `Estado_T`



### 4. Empleados 3FN

* **PK (Clave Primaria):** `legajo`
* **Atributos:**
* `DNI`
* `Nombre`
* `Categoria_laboral`
* `Perfil_tecnico`



### 5. Asignacion_Tarea 3FN

* **PK (Clave Primaria):** `id_asignacion`
* **FK (Claves Foráneas):**
* `id_Tarea` (asociado a Tareas)
* `legajo` (asociado a Empleados)


* **Atributos:**
* `Rol_en_tarea`
* `Estado_asignacion`



### 6. Recurso_Materiales 3FN

* **PK (Clave Primaria):** `id_material`
* **Atributos:**
* `Nombre`
* `Tipo_recurso`
* `Estado_R`
* `Descripcion_R`
* `Formato_de_serie`



### 7. Asignacion_Recursos 3FN

* **PK (Clave Primaria):** `asignacion_recurso`
* **FK (Claves Foráneas):**
* `codigo_proyecto` (asociado a Proyectos)
* `id_material` (asociado a Recurso_Materiales)


* **Atributos:**
* `Fecha_devolución`
* `Estado_recurso`



---

## Relaciones Principales

* **Proyectos y Fases:** Cada proyecto se divide en fases asociadas mediante `codigo_proyecto`.
* **Fases y Tareas:** Las tareas de cada fase se vinculan a través de `id_Fase`.
* **Tareas y Empleados (`Asignacion_Tarea`):** La asignación de empleados a tareas, junto con su rol y estado, se gestiona mediante `id_Tarea` y `legajo`.
* **Proyectos y Recurso_Materiales (`Asignacion_Recursos`):** La asignación de recursos materiales a los proyectos y su control de devolución o estado se registran vinculando `codigo_proyecto` e `id_material`.



<img width="3842" height="722" alt="Normalización 6 drawio" src="https://github.com/user-attachments/assets/426e8c6a-ddec-4c00-a535-aa653a0f3d09" />
