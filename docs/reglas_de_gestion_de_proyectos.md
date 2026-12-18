# **Reglas de gestión de proyectos de implementación**

Identificador: REG-GESTION · Versión 1.2 · Fecha: 2026-12-14

Este documento define las reglas que usa el equipo de gestión de proyectos de implementación para evaluar el estado de los proyectos registrados en el Projects Tracker. Lo mantiene el director del área.

## **Stages de un proyecto**

Un proyecto avanza por los siguientes stages, en este orden: Provisioning, Kick-Off, Development, Testing, UAT Started, UAT Completed, First Success Scheduled, First Success Done, Go Live Scheduled, Closed.  
Un proyecto en stage Closed está cerrado y no se evalúa en busca de riesgos.

## **Customer Health**

El Customer Health indica el estado de la relación con el cliente en el proyecto. Green significa que el proyecto avanza sin problemas. Yellow significa que hay problemas que pueden afectar las fechas. Red significa que hay problemas graves o un escalamiento en curso.  
El Customer Health tiene que coincidir con lo que describen las Notes y el Updates Log. Un proyecto en Green con un escalamiento mencionado en las Notes o en el Updates Log tiene un Customer Health desactualizado.

## **Flags**

El Primary Flag es obligatorio y describe la característica principal del proyecto, por ejemplo High Demanding Customer, Multiple Brands, Complex Integration, Custom Templates o Training Requested. El valor None en el Primary Flag es válido e indica que el proyecto no tiene ninguna característica especial.  
El Secondary Flag es opcional.

## **Campos obligatorios**

Un proyecto activo, es decir, que no está en stage Closed, tiene que tener completos el Go Live Date y el Next Milestone Date.  
Un proyecto activo sin Go Live Date tiene datos faltantes, y el PM tiene que completarlos.  
Un proyecto activo sin Notes y sin registros en el Updates Log tiene datos faltantes, y el PM tiene que completarlos.

## **Tipos de hallazgo**

Un milestone vencido es un proyecto cuyo Next Milestone Date es anterior a la fecha de hoy.  
Un milestone en feriado es un proyecto cuyo Next Milestone Date cae en un día feriado nacional de Argentina.

## **Criterios de decisión**

Cada hallazgo se clasifica en una de cuatro categorías: En Curso, Faltan Datos, Urgente o No Urgente.  
Los criterios se evalúan en este orden: En Curso, Faltan Datos y por último Urgente o No Urgente. El primero que se cumple define la categoría.  
Un hallazgo es En Curso cuando hay un registro en el Updates Log de los últimos 7 días que menciona explícitamente el tema del hallazgo: el milestone, la fecha, el atraso o el feriado. Un registro reciente sobre otro tema no alcanza para clasificar un hallazgo como En Curso.  
Un hallazgo es Faltan Datos cuando el proyecto no tiene Go Live Date, o cuando no tiene Notes ni registros en el Updates Log.  
Un hallazgo es Urgente cuando faltan 14 días o menos para el Go Live Date del proyecto.  
Un hallazgo es Urgente cuando el Go Live Date del proyecto es anterior a la fecha actual y el proyecto no está en stage Closed.  
Un hallazgo es Urgente cuando el milestone vencido tiene más de 3 días de atraso y el atraso no está explicado en el Updates Log.  
Un hallazgo es Urgente cuando el Customer Health del proyecto es Yellow o Red.  
Un hallazgo es Urgente cuando las Notes o el Updates Log mencionan un escalamiento.  
Un hallazgo es Urgente cuando las Notes o el Updates Log mencionan un blocker o una tarea abierta y el proyecto ya tiene un Go Live Date programado.  
Un hallazgo es Urgente cuando las Notes o el Updates Log mencionan una fecha igual o posterior al Next Milestone Date o al Go Live Date, por ejemplo una fecha de corrección de bugs posterior al milestone. La fecha del propio hallazgo no cuenta para este criterio.  
Un hallazgo es Urgente cuando el Customer Health no coincide con lo que describen las Notes o el Updates Log.  
Un hallazgo de milestone en feriado es Urgente cuando el milestone cae en los próximos 7 días.  
Un hallazgo es No Urgente cuando no es En Curso, no le faltan datos y no cumple ninguno de los criterios de Urgente.

## **Milestones en días feriados**

Cuando el Next Milestone Date de un proyecto cae en un día feriado, el PM tiene que confirmar con el cliente si su equipo va a trabajar ese día. Si el cliente confirma, el PM lo registra en el Updates Log. Si el cliente no confirma, el PM tiene que reprogramar el milestone para el siguiente día hábil y actualizar el Next Milestone Date en el tracker.

## **Qué se hace con cada decisión**

Un hallazgo Urgente se incluye en el mail que recibe el director al final de cada corrida.  
Un hallazgo Faltan Datos se informa por mail al PM del proyecto para que complete la información en el tracker.  
Un hallazgo En Curso o No Urgente queda registrado en el Actions Log, sin aviso.

## **Roles y acceso a la información**

Un PM puede consultar el estado, los riesgos y los próximos milestones de los proyectos que tiene asignados. Un PM no puede consultar los proyectos asignados a otros PMs.  
El director puede consultar el estado, los riesgos y los próximos milestones de todos los proyectos, y los proyectos de un PM en particular.  
Nadie puede modificar el tracker a través del asistente. Los cambios en los proyectos los hace el PM directamente en el Projects Tracker.

## **Actualización del tracker**

El PM tiene que registrar en el Updates Log cada novedad de sus proyectos: cambios de fechas, retrasos, escalamientos y confirmaciones del cliente. Las Notes del proyecto tienen que reflejar la situación más reciente.
