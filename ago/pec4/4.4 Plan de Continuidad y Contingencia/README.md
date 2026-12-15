
# 4.4. Plan de Contingencia y Continuidad de Negocio

## Pirámide de la supervivencia

- **Tercer nivel — Plan de Recuperación ante Desastres (PRD):**
  Herramienta reactiva para recuperar los sistemas tecnológicos.
  ¿Cómo recuperamos el sistema tras un fallo?

- **Segundo nivel — Plan de Continuidad de las TIC (PCTIC):**
  Se centra en el ámbito tecnológico.
  ¿Cómo mantenemos o recuperamos el cobro con tarjeta?

- **Primer nivel — Plan de Continuidad de Negocio (PCN):**
  Abarca el conjunto de la organización.
  ¿Cómo seguimos vendiendo?

Ejemplo: incendio en un almacén.

- PCN: reubicar empleados, alertar a los proveedores y gestionar la logística de la empresa.
- PCTIC: garantizar la disponibilidad de los servicios tecnológicos necesarios.
- PRD: recuperar servidores, aplicaciones, bases de datos, etc.

Los tres planes son inclusivos:

PRD ⊂ PCTIC ⊂ PCN

La escalabilidad es vital. Una empresa puede empezar desarrollando un PCTIC para un departamento o proceso crítico e ir ampliando su alcance progresivamente.

## Fases de implementación

### Fase 0: Determinación del alcance

Es la fase de menor duración y consumo de recursos, pero determina la magnitud, el coste y la viabilidad del proyecto.

Se priorizan los procesos y activos más críticos para la supervivencia de la empresa.

Dos enfoques:

- **Por activo:** mejorar la continuidad de un activo concreto. Más propio del PRD.
- **Por proceso:** garantizar la continuidad de un proceso de negocio, independientemente de los activos tecnológicos que lo soportan. Más propio del PCTIC y del PCN.

Es fundamental el compromiso de la dirección.

### Fase 1: Análisis de la organización

Analizar los procesos reales de los departamentos, entrevistarse con el personal e identificar los recursos y las dependencias de la organización.

#### BIA (Business Impact Analysis)

Análisis de impacto sobre el negocio.

Permite identificar los procesos críticos y determinar sus necesidades temporales y de recursos.

- **RTO (Recovery Time Objective):**
  Tiempo objetivo de recuperación.
  ¿En cuánto tiempo debemos recuperar el servicio?

- **MTD (Maximum Tolerable Downtime):**
  Tiempo máximo tolerable de caída.
  ¿Cuánto tiempo puede permanecer interrumpido un proceso antes de sufrir consecuencias desastrosas?

- **RPO (Recovery Point Objective):**
  Grado de dependencia de la actualidad de los datos.
  ¿Cuánta información reciente podemos permitirnos perder?

- **ROL (Revised Operating Level):**
  Nivel mínimo de servicio necesario para considerar recuperado un proceso, aunque todavía no funcione de manera óptima.

RTO < MTD

RPO != RTO

Ejemplo: caída de una base de datos.

- RTO: recuperar el servicio en 1 hora.
- MTD: máximo tolerable de caída de 3 horas.
- RPO: podemos asumir la pérdida de 15 minutos de datos.
- ROL: recuperar inicialmente el 60 % de la capacidad del servicio.

También se identifican:

- Recursos humanos y tecnológicos.
- Personal crítico y difícil de sustituir.
- Dependencias entre aplicaciones e infraestructuras.
- Dependencias de otros procesos y proveedores.

Cadena de supervivencia con los proveedores:
Si cae mi proveedor, ¿cómo me afecta?

#### Análisis de riesgos

Identificar los riesgos a los que están expuestos los procesos y activos de la organización.

BIA + Análisis de riesgos -> Estrategia de continuidad.

### Fase 2: Determinación de la estrategia de continuidad

Comparar las necesidades de recuperación del negocio con las capacidades reales de la organización.

Si RTO >= MTD, necesitamos mejorar nuestra capacidad de recuperación.

Elementos potencialmente afectados por una contingencia:

- **Personal:** ¿qué pasa si los empleados no pueden llegar o falta personal crítico?
- **Locales:** ¿qué pasa si no podemos acceder a las instalaciones?
- **Tecnología:** infraestructura de red, servidores, aplicaciones, etc.
- **Información:** disponibilidad y protección de los datos.
- **Proveedores:** alternativas y tiempos de respuesta.

Ejemplos técnicos:
- Backups.
- Redundancia de servidores.
- Replicación de bases de datos.
- Infraestructura alternativa.
- Teletrabajo.

Evaluar el coste, la viabilidad, el mantenimiento y los recursos necesarios para cada estrategia.

### Fase 3: Respuesta a la contingencia

Implantar las estrategias seleccionadas en la fase anterior y documentar los procedimientos de recuperación.

#### Plan de crisis o de incidentes

Define:

- Condiciones de disparo.
- Flujos de toma de decisiones.
- Responsables de declarar y gestionar la crisis.
- Medios de comunicación y datos de contacto.
- Prioridades de recuperación.
- Requisitos temporales.
- Planes operativos que deben activarse.

Las condiciones de disparo establecen qué situaciones límite deben producirse para declarar una crisis, teniendo especialmente en cuenta los MTD de los procesos críticos.

No cualquier fallo justifica activar un plan de crisis.

El objetivo es evitar decisiones improvisadas que puedan empeorar la situación.

#### Jerarquía documental

**Plan de crisis:**
Gestionar los momentos iniciales de la crisis y tomar decisiones.

**Planes operativos de recuperación de entornos:**
Evaluar el alcance de la crisis, identificar los entornos afectados y coordinar su recuperación.

**Procedimientos técnicos de trabajo:**
Documentación detallada para recuperar los sistemas.

- Comandos.
- Direcciones IP.
- Versiones de software.
- Configuraciones.
- Tablas de enrutamiento.
- Restauración de backups.
- Puesta en marcha de aplicaciones.

El qué hacer se separa del cómo hacerlo.

Ejemplo de distribución de responsabilidades:

- Dirección: gestionar la crisis, la comunicación externa y la presión organizativa.
- Coordinadores: avisar a los equipos y coordinar la recuperación.
- Personal técnico: ejecutar los procedimientos de recuperación, minimizando la improvisación.

### Fase 4: Pruebas, mantenimiento y revisión

¿De qué sirve un plan perfecto si no está actualizado o nunca se ha probado?

#### Plan de pruebas

Comprobar que la organización puede recuperarse en los tiempos establecidos.

- Restaurar backups.
- Recuperar aplicaciones críticas.
- Comprobar sistemas eléctricos alternativos.
- Probar el acceso remoto.
- Comprobar la redundancia y los clústeres.

INCIBE recomienda probar todos los entornos al menos una vez al año.

Planificar las pruebas para minimizar el impacto sobre el negocio.

Analizar los resultados, identificar errores y aplicar medidas correctoras.

Ejemplo técnico: utilizar un sandbox para realizar pruebas de recuperación sin comprometer el entorno de producción.

#### Plan de mantenimiento

Actualizar la documentación ante cambios significativos:

- Infraestructura.
- Personal.
- Proveedores.
- Aplicaciones.
- Procesos críticos.
- Datos de contacto.

### Fase 5: Concienciación

El factor humano es fundamental.

Tanto el personal técnico como el personal de negocio deben conocer:

- El Plan de Continuidad de Negocio.
- El análisis de impacto sobre el negocio.
- El plan de crisis.
- Las estrategias de recuperación.
- Sus responsabilidades.
- Las pruebas que deben realizarse.

Ejemplo: realizar simulacros para entrenar al personal, comprobar la coordinación entre equipos y aprender a actuar bajo presión sin entorpecer las tareas de recuperación.

## Recapitulación

- Fase 0: ¿Qué queremos proteger?
- Fase 1: ¿De qué dependemos y cuánto podemos soportar?
- Fase 2: ¿Cómo garantizamos la continuidad?
- Fase 3: ¿Cómo actuamos ante una contingencia?
- Fase 4: ¿Funciona realmente nuestro plan?
- Fase 5: ¿Sabe el personal cómo actuar?

Prevenir -> Prepararse -> Responder -> Recuperarse.

El objetivo de la continuidad de negocio es mantener los procesos críticos dentro de unos niveles aceptables de funcionamiento y minimizar el impacto de las interrupciones.
