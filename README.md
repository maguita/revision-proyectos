# Detección de riesgos en proyectos

Autora: Magali Ickowicz \| Comision: 97435 \| Version 1.0

Automatización en n8n que revisa todos los días él Projects Tracker (Google Sheets), detecta riesgos, registra cada decisión y envía los hallazgos por mail. Además, los usuarios autorizados pueden consultar por chat el estado de los proyectos y las reglas.

## 1\. Problema y Alcance

El área de gestión de proyectos registra sus proyectos en una planilla con dos hojas de seguimiento: "Projects" donde se encuentra el estado de cada proyecto y "Updates Log" con las novedades que cargan los Project Managers (PMs). Actualmente cada PM revisa sus proyectos diariamente y el director revisa todos.

### ¿Qué hace el sistema?

- Detecta milestones vencidos y milestones que caen en un día feriado (consultados en la API pública de ArgentinaDatos).  
- Un agente de IA clasifica cada hallazgo como En Curso, Faltan Datos, Urgente o No Urgente, aplicando las reglas del documento REG-GESTION y consultando el Updates Log del proyecto.  
- Registra cada decisión en la hoja Actions Log, incluyendo el motivo, la evidencia, la fuente y la regla aplicada.  
- Avisa por mail: al PM cuando faltan datos y al director, al final de la corrida, con todos los casos urgentes.  
- Responde consultas por chat sobre el estado de los proyectos, los riesgos detectados y las reglas.

### ¿Qué no hace el sistema?

- No modifica el tracker. Los cambios los hace el PM.  
- El chat no envía avisos.  
- El chat no recalcula el riesgo: lee la última información registrada en el Actions Log.

### Cuando deriva a una persona:

- Si a un proyecto le faltan datos, el PM recibe un mail y los completa en el tracker.  
- Si un hallazgo es urgente, el director recibe el mail al final de la corrida y decide qué hacer.  
- Si en el chat preguntan algo que no está en el tracker, ni en las reglas o excede el dominio, el asistente responde que no tiene esa información y deriva al director del área.

## 2\. Caso de negocio y ROI

Valores en USD, supuestos a diciembre de 2026\. El valor hora es ficticio.

Escenario base: 30 proyectos activos, 5 PMs con 6 proyectos cada uno, revisión diaria en 20 días hábiles por mes.

| Concepto | Cálculo | Valor |
| :---- | :---- | :---- |
| Tiempo manual actual | PMs 60 min/día cada uno \+ director 150 min/día \= 7,5 h/día × 20 días | 150 h/mes |
| Revisión humana que sigue haciendo falta | PMs 50 min/día \+ director 40 min/día \= 1,5 h/día × 20 días | 30 h/mes |
| Horas liberadas | 150 − 30 | 120 h/mes |
| Valor del tiempo liberado | 120 h × USD 20 | USD 2.400/mes |
| Costo operativo | 4 h de mantenimiento (USD 80\) \+ n8n Cloud Starter (USD 28). Gemini y Pinecone dentro de sus planes gratuitos | USD 108/mes |
| Beneficio neto | 2.400 − 108  | USD 2.292/mes |
| Inversión inicial | 8 h de construcción × USD 20 | USD 160 (se recupera en la primera semana) |
| ROI a 6 meses | \[(6 × 2.400) − (160 \+ 6 × 108)\] ÷ (160 \+ 6 × 108\) × 100 | 1.682 % |
| Escenario desfavorable | La revisión humana lleva el doble (3 h/día): se liberan 90 h/mes | 1.237 % |

#### Límite de conveniencia 

Cada proyecto ahorra unos 15 minutos por día (unas 5 horas por mes) y el mantenimiento lleva unas 4 horas por mes. Con un solo proyecto activo el ahorro apenas supera el mantenimiento; desde 2 proyectos conviene. El sistema depende de que los PMs mantengan al día el tracker y el Updates Log, y si las reglas cambian seguido el mantenimiento crece.

## 3\. Arquitectura

```mermaid
flowchart LR
  T["Schedule diario o Webhook GET"] --> P["Leer Projects Sheet"]
  P --> AL["Leer Action Logs de hoy"]
  AL --> F["Filtrar Pendientes"]
  F --> H["Reglas fijas: vencidos y feriados"]
  F --> FE["Obtener Feriados (ArgentinaDatos)"]
  F --> L["Limit 1"]
  L --> R["Buscar Reglas (Pinecone)"]
  R --> JR["Juntar Reglas"]
  JR --> HR{"Hay Reglas?"}
  FE --> H
  H --> M["Sumar Reglas a Hallazgos"]
  HR -->|true| M
  HR -->|false| E1["Stop and Error"]
  M --> HH{"Hay Hallazgo?"}
  HH -->|true| A["AI Agent de riesgos + tool Updates Log"]
  A --> C["Code: parsear JSON"]
  C --> V{"Decision y Fuente validas?"}
  V -->|false| RM["Marcar Revision Manual"]
  V -->|true| LOG["Actions Log: append or update por ID"]
  RM --> LOG
  LOG --> S{"Switch por Decision"}
  S -->|Faltan Datos| MP["Mail al PM"]
  S -->|Urgente| MD["Mail resumen al director"]
```

Fuentes de entrada:
- **Projects Tracker** en Google Sheets: hojas Projects, Updates Log, Actions Log y Users.
- API pública de feriados **ArgentinaDatos** (no requiere autenticación).
- Documento **REG-GESTION** indexado en Pinecone.

### Que se resuelve sin IA
Antes de llegar al agente, el flujo hace los chequeos que son simples comparaciones de datos. Se queda con los proyectos que tienen cargada la fecha del proximo mileston (Next Milestone Date), marca los que tienen la fecha vencida o caen en un día feriado, y arma cada hallazgo con la misma estructura sin importar su tipo. También descarta los proyectos que ya se procesaron ese día, para no duplicar trabajo.

### Porque hace falta un agente?
Decidir si un hallazgo es urgente no se puede resolver comparando campos. Depende de analizar lo que dicen las Notes y el Updates Log, que son texto libre escritos por los PMs. Por ejemplo, un milestone vencido no es urgente si el PM ya explicó el atraso en un update reciente, y sí lo es si las notas mencionan un escalamiento o blocker. El agente lee eso textos, consulta el Updates Log del proyecto y cuando lo necesita aplicas las reglas en el orden que indica el documento.

### Workflows:

1. **Revisión Diaria**: flujo principal. Lo dispara el Schedule Trigger todos los días, o un GET al Webhook para correrlo a demanda.
2. **Ingesta de Reglas**: con un trigger manual, lee el documento REG-GESTION, lo divide en fragmentos y los carga en Pinecone. Se corre a demanda cada vez que cambian las reglas.
3. **Chat**: lo dispara un mensaje (Chat Trigger de n8n o Webhook POST). Identifica a quien escribe en la hoja Users, rechaza a quien no esta registrado y pasa la consulta a un segundo agente con dos tools: `consultar_proyectos` y `consultar_reglas` (Pinecone).
**4. Leer Tracker**: subworkflow que usa la tool `consultar_proyectos`. Lee el tracker, aplica los permisos por rol y agrega a cada proyecto la ultima decision del Action Log.

## 4\. Modelo y RAG

## 5\. Requisitos y puesta en marcha

## 6 System prompr completo

```
Pegá acá el prompt exacto que usa el agente.
```

## 7\. Errores y controles

Fallo A: Fallo B:

## Pruebas y evidencias

## 9\. Límites y próxima iteración

