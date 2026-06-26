# ContadorIA: El Escudo Fiscal Inteligente para MYPES

## Problem Statement
¿Cómo podríamos empoderar a los microempresarios y trabajadores independientes peruanos para que gestionen su salud tributaria frente a la SUNAT sin miedo, sin errores y sin el costo de un contador tradicional, usando IA conversacional y RAG?

## Recommended Direction
Desarrollar un Asistente Contable Virtual con IA (nativo en WhatsApp/Web) enfocado exclusivamente en el Nuevo RUS y el Régimen MYPE Tributario peruano. El software opera en el mercado "TaxTech", replicando el éxito de startups regionales recién financiadas (como Cenit en Chile/México). Su valor comercial radica en conectar a micro-comerciantes (bodegas, e-commerce, freelancers) con las APIs del Estado para automatizar la declaración mensual, alertar sobre fiscalizaciones de SUNAT y calcular impuestos con lenguaje natural mediante mecanismos RAG.

## Key Assumptions to Validate
- [ ] **Asunción 1:** Los usuarios del Nuevo RUS están dispuestos a confiar en un chat con IA para manejar su estado tributario si se les demuestra que reduce a cero el riesgo de multas. (Se valida con testimonios y pruebas de usabilidad).
- [ ] **Asunción 2:** La infraestructura de Latinfo responde con la velocidad necesaria para inyectar el estado del RUC en tiempo real como contexto al modelo de lenguaje (RAG). (Se valida en el MVP técnico).
- [ ] **Asunción 3:** Las Cajas Municipales y Fintechs locales están dispuestas a pagar por el API/Lead de usuarios formalizados a través de nuestra app. (Se valida con entrevistas B2B).

## MVP Scope
### IN (Lo que sí hace el prototipo para la Hackathon):
- Un Chat interactivo (frontend amigable) donde el usuario introduce su RUC.
- Simulación/Consumo de la API de Latinfo para extraer el JSON real del contribuyente (Estado: Habido, Activo, deudas pendientes).
- Mecanismo RAG: El LLM procesa los datos del RUC y responde en lenguaje natural peruano: *"Estás en el Nuevo RUS, este mes te toca pagar S/ 20 por la categoría 1. Tu fecha límite es el día X según tu dígito de RUC"*.
- Cálculo guiado: La IA simula la recolección de los ingresos del mes para decirle al usuario en qué categoría cae.

## Not Doing (and Why)
- **Declaración y Pago Real en SUNAT:** No se integrará la pasarela de pago real a la SUNAT en las 48 horas de la hackathon por temas de seguridad de credenciales (Clave SOL) y pasarelas bancarias. Se deja como diseño de flujo.
- **Regímenes Complejos (Régimen General):** No se procesarán grandes empresas ni contabilidades complejas que requieran libros contables avanzados. El foco marketable inicial está en la base de la pirámide (RUS/MYPE).

## Open Questions
- ¿Cómo manejaremos la encriptación y privacidad de los datos financieros del usuario para cumplir estrictamente con la Ley N° 29733 (Protección de Datos Personales en Perú) mencionada en los términos de Latinfo?