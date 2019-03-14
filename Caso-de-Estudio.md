# Caso de Estudio: Sistema de Transeferencia de Dinero (Case Study: Money Transfer System)

Ahora nos enfocaremos en conocer el caso de estudio para determinar la arquitectura ideal basado en una linea de tiempo real que nos permita involucrar diseño e implementación desde una arquitectura cliente-servidor hasta una arquitectura de microservicios.

Este caso de estudio analiza el desarrollo de una empresa de transferencia de dinero, con aquellos elementos básicos y relevantes de la operación que nos permita establecer un alcance concreto y de facil ejecución. Primero, presentaremos el contexto de negocio el cual mantendremos en todos los diseños de arquitectura, adicionaremos algunas restricciones tecnologicas para justificar su implementación y luego especificaremos los requerimientos para el sistema. 

Por ultimo, aplicaremos la metodologia de Diseño Dirigido por Atributos ADD 3.0 (Attribute Driven-Design) para crear la arquitectura del sistema y definiremos un documento de arquitectura que permita generar valor para todos los interesados.

# Caso de Negocio: (Business Case)

En 2004, después de una larga controversia legal con las entidades de regulación y supervisión del sistema financiero Colombiano, se ha fundado la compañia ACME con el fin de ofrecer el servicio de transferencia de dinero en diferentes ciudades del país.

A diferencia de un banco, el principal objetivo de la compañia es establecer presencia en los lugares mas remotos de la geografia Colombiana donde las entidades financieras no han podido consolidarse en estas zonas por el alto temor de la gente al usar el sistema financiero. Tomando este factor como oportunidad de negocio la nueva compañia promete ofrecer una alternativa a los ciudadanos de hacer transferencias de dinero de una manera simple, segura y a un bajo costo.

Para lograr los objetivos de la compañia se requiere implementar un sistema conforme al modelo de negocio estipulado permitiendo garantizar la operación durante un horario establecido con un incremento potencial en el número de transacciones en días especiales o conmemorativos celebrados por la comunidad Colombiana. Por ultimo, es de suma importancia proveer la tranquilidad a los clientes respecto a su información personal y sus transacciones, ya que es un factor importante para mantener la imágen de la compañia.