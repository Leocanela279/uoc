
# 4.5. Gestión de riesgos

## Introducción

Tradicionalmente, las empresas gestionaban los riesgos asociados
a sus procesos productivos. Con la digitalización, también deben
gestionar los riesgos asociados a la información y a las
infraestructuras que la soportan.

Gestionar riesgos en ciberseguridad no consiste en generar miedo
ante posibles ataques, sino en asumir que existe incertidumbre
y aplicar una metodología sistemática para gestionarla.

## Conceptos centrales

### 1. Activo

Aquello que tiene valor para la organización y necesita protección.

Ejemplos:
- Bases de datos.
- Código fuente.
- Servidores y routers.
- Portátiles de los empleados.
- Sistemas operativos.
- Personal que administra los sistemas.

Clasificación de activos:

**Primarios:**
- Información.
- Actividades y procesos de negocio.

**De soporte:**
- Hardware.
- Software.
- Redes.
- Personal.
- Instalaciones.
- Estructura organizativa.

### 2. Amenaza

Circunstancia desfavorable que puede causar daños a los activos.

Ejemplos:
- Desastres naturales.
- Inundaciones.
- Apagones.
- Errores humanos.
- Malware.
- Ataques informáticos.

El propio empleado puede provocar un incidente, incluso
involuntariamente, por desconocimiento o falta de formación.

### 3. Vulnerabilidad

Amenaza != Vulnerabilidad.

Debilidad de un activo que facilita la materialización
de una amenaza.

La amenaza puede provocar el daño, mientras que la
vulnerabilidad facilita que este se produzca.

Ejemplos:
- Apagón: amenaza.
- No disponer de un SAI: vulnerabilidad.
- Atacante informático: amenaza.
- Software desactualizado: vulnerabilidad.
- Falta de formación del personal: vulnerabilidad.

La ingeniería social aprovecha las vulnerabilidades humanas
y puede permitir eludir determinadas barreras tecnológicas.

### 4. Impacto

¿Qué consecuencias negativas sufre la organización si una
amenaza se materializa aprovechando una vulnerabilidad?

- Pérdidas económicas.
- Interrupción del servicio.
- Daños reputacionales.
- Pérdida de ventaja competitiva.
- Consecuencias legales.
- Daños personales.
- Disminución del rendimiento.

### 5. Probabilidad

¿Qué posibilidad existe de que ocurra el suceso?

Para estimarla podemos utilizar:
- Datos empíricos.
- Historial de incidentes.
- Estadísticas del sector.
- Opiniones de expertos.
- Vulnerabilidades existentes.
- Eficacia de las medidas de seguridad.

### Analogía: castillo o fortaleza

- Activo: reserva de oro.
- Amenaza: ejército mercenario.
- Vulnerabilidad: puerta podrida y sin vigilancia.
- Impacto: el reino entra en bancarrota.
- Probabilidad: alta si estamos en guerra, posiblemente
  menor si existe un tratado de paz.

Amenaza -> explota vulnerabilidad -> afecta al activo -> impacto.

## Medición del riesgo

Riesgo = Impacto × Probabilidad

La estimación puede ser:

- Cuantitativa: valores numéricos y magnitudes económicas.
- Cualitativa: niveles como bajo, medio y alto.
- Combinación de ambas.

### Umbral de riesgo

También denominado apetito al riesgo.

Nivel máximo de riesgo que la organización está dispuesta
a soportar.

Si riesgo > umbral, debemos valorar medidas de tratamiento.

Pretender eliminar absolutamente todos los riesgos es
poco realista y puede resultar económicamente inviable.

### Coste de protección

Recursos y esfuerzos destinados a mantener el riesgo por
debajo del umbral establecido.

### Coste de equilibrio

Encontrar un balance entre la inversión en protección
y el nivel de riesgo que la organización puede soportar.

No emplear más recursos de los necesarios para alcanzar
el nivel de seguridad deseado.

La seguridad debe estar alineada con los objetivos
económicos y estratégicos de la organización.

## Gestión de riesgos

Gestión de riesgos = Análisis + Tratamiento

### Tratamiento de riesgos

Existen cuatro opciones principales:

#### 1. Evitar o eliminar el riesgo

Eliminar la actividad que genera el riesgo o sustituir
el activo por otro que no esté expuesto a la amenaza.

#### 2. Reducir o mitigar el riesgo

Reducir la probabilidad, el impacto o ambos.

Ejemplos:
- Actualizaciones de seguridad.
- Firewalls.
- Backups aislados.
- Formación del personal.
- Sistemas de detección temprana.
- Planes de contingencia y continuidad.

#### 3. Transferir o compartir el riesgo

Asignar parte del riesgo a un tercero que tenga capacidad
para gestionarlo.

Ejemplos:
- Subcontratar servicios.
- Migrar infraestructura a AWS.
- Contratar un seguro de ciberriesgos.

Transferir el riesgo no implica eliminarlo ni transferir
automáticamente todas las responsabilidades legales.

El riesgo reputacional puede seguir afectando a la empresa.

#### 4. Aceptar el riesgo

Asumir conscientemente el riesgo porque:

- Está por debajo del umbral tolerable.
- El coste de tratamiento es demasiado elevado.
- La probabilidad de ocurrencia es reducida.
- La oportunidad de negocio justifica asumirlo.

Aceptar != Ignorar.

El riesgo debe seguir siendo monitorizado.

### Riesgo residual

Riesgo que continúa existiendo después de aplicar
las medidas de protección.

La dirección debe conocer los riesgos residuales
que está asumiendo.

## Tres dimensiones de la seguridad de la información

Triada CIA:

### Confidencialidad (Confidentiality)

Garantizar que la información solo sea accesible o
divulgada a personas autorizadas.

Ejemplos:
- Cifrado.
- Control de acceso.
- Autenticación.

### Integridad (Integrity)

Garantizar que la información permanezca correcta,
completa y sin modificaciones no autorizadas.

- Integridad de los datos.
- Integridad de la fuente.

Ejemplos:
- Firmas digitales.
- Verificación de hashes.
- Controles de escritura.

### Disponibilidad (Availability)

Garantizar que la información esté accesible cuando
la necesiten los usuarios autorizados.

Por muy confidencial e íntegra que sea la información,
no sirve de nada si no podemos acceder a ella.

Amenazas:
- Ataques DDoS.
- Ransomware.
- Fallos de hardware.
- Apagones.

Medidas:
- Redundancia.
- Backups.
- Alta disponibilidad.
- Planes de continuidad.

Si uno de estos pilares se ve comprometido,
la seguridad de la información también se ve afectada.

## Principios de la gestión de riesgos

- Proteger el valor de la organización.
- Formar parte de los procesos y decisiones empresariales.
- Gestionar explícitamente la incertidumbre.
- Aplicar una metodología sistemática.
- Utilizar la mejor información disponible.
- Considerar factores humanos y culturales.
- Adaptarse a los cambios.
- Facilitar la mejora continua.

Es fundamental el compromiso de la dirección.

## Proceso de gestión de riesgos

Proceso dinámico, iterativo y continuo.

### 1. Comunicación y consulta

Coordinar a todas las partes implicadas, tanto internas
como externas.

Es una actividad transversal que está presente durante
todo el proceso.

### 2. Determinación del contexto

Identificar las condiciones internas y externas.

- Objetivos empresariales.
- Recursos disponibles.
- Cultura organizativa.
- Entorno económico y legislativo.
- Alcance.
- Responsabilidades.
- Criterios de evaluación y aceptación.

### 3. Valoración de riesgos

Se divide en tres actividades:

**Identificación:**
Identificar activos, amenazas, vulnerabilidades
y posibles consecuencias.

¿Qué puede pasar? ¿Cómo? ¿Por qué?

**Análisis:**
Estimar la probabilidad y el impacto.
Calcular el nivel de riesgo y estudiar los controles
existentes.

**Evaluación:**
Comparar los resultados con el umbral tolerable
y establecer prioridades.

Se pueden utilizar matrices de riesgo o mapas de calor.

### 4. Tratamiento del riesgo

Decidir qué hacer con cada riesgo:

- Evitar.
- Mitigar.
- Transferir.
- Aceptar.

El resultado es un plan de tratamiento de riesgos
que recoge las medidas seleccionadas, su justificación
y los riesgos residuales.

### 5. Seguimiento y revisión

Monitorizar continuamente:

- Nuevos activos.
- Cambios en el valor de los activos.
- Nuevas amenazas.
- Nuevas vulnerabilidades.
- Cambios en los impactos y probabilidades.
- Incidentes de seguridad.

Revisar también la propia metodología de gestión.

Los perfiles de riesgo pueden cambiar radicalmente
sin previo aviso.

Ejemplo: vulnerabilidad zero-day para la que todavía
no existe un parche disponible.

Capacidad constante de adaptación y mejora continua.

## Metodologías y estándares

Referencias que aparecen en la guía:

- COSO: gestión de riesgos empresariales.
- ISO 31000: gestión general de riesgos.
- ISO 27005: riesgos de seguridad de la información.
- ISO 27001: gestión de la seguridad de la información.
- MAGERIT: análisis y gestión de riesgos de los SI.
- NIST SP 800-30: metodología de análisis de riesgos.

## Plan director de seguridad

La gestión de riesgos permite identificar y priorizar
los proyectos de seguridad que debe implementar
la organización.

## Recapitulación

Activo -> Amenaza -> Vulnerabilidad -> Impacto.

Riesgo = Impacto × Probabilidad.

Gestión de riesgos = Análisis + Tratamiento.

Valoración = Identificación + Análisis + Evaluación.

Tratamiento = Evitar / Mitigar / Transferir / Aceptar.

CIA = Confidencialidad + Integridad + Disponibilidad.

La finalidad no es eliminar toda incertidumbre, sino
mantener los riesgos dentro de niveles aceptables
para la organización.
