# Case Study: Money Transfer System.

Ahora nos enfocaremos en conocer el caso de estudio para determinar la arquitectura ideal basado en una linea de tiempo real que nos permita involucrar diseño e implementación desde una arquitectura cliente-servidor hasta una arquitectura de microservicios.

Este caso de estudio analiza el desarrollo de una empresa de transferencia de dinero, con aquellos elementos básicos y relevantes de la operación que nos permita establecer un alcance concreto y de facil ejecución. Primero, presentaremos el contexto de negocio el cual mantendremos en todos los diseños de arquitectura, adicionaremos algunas restricciones tecnologicas para justificar su implementación y luego especificaremos los requerimientos para el sistema. 

Por ultimo, aplicaremos la metodologia de Diseño Dirigido por Atributos ADD 3.0 (Attribute Driven-Design) para crear la arquitectura del sistema y definiremos un documento de arquitectura que permita generar valor para todos los interesados.

# Business Case

En 2004, después de una larga controversia legal con las entidades de regulación y supervisión del sistema financiero, se ha creado una compañia con el fin de ofrecer el servicio de transferencia de dinero en diferentes ciudades de Colombia.

A diferencia de un banco, el principal objetivo de la compañia es establecer presencia en los lugares mas remotos de la geografia colombiana donde las entidades bancarias no han podido ESTABLCERSE por razones de seguridad e INFLUENCIA(no l ehan llegado a la gente) ofreciendo una alternativa a los ciudadanos de hacer transferencias de dinero de una manera simple y segura.

Este estudio de caso analiza el desarrollo de una empresa de transferencia de dinero en un mercado dinámico y en rápida evolución. 



Se enfatiza la naturaleza transnacional de la empresa, así como los perfiles de los clientes. 

Ria Money Transfer es parte de Euronet, empresa matriz con sede en EE. UU. Aspirando a convertirse en la empresa más progresista del sector, Ria trata con clientes de todo el mundo. Esto también se refleja en la fuerza de trabajo de la empresa. Al operar en distintos entornos, las empresas no solo se preocupan por un cuerpo multicultural de clientes, agentes y clientes, sino también por múltiples entornos económicos, políticos y tecnológicos con un gran número de competidores grandes y pequeños. Este estudio de caso alude a las preguntas sobre los impulsores clave del éxito para una empresa transnacional con una red de mercados, consumidores, clientes y competidores tan compleja. La información de la compañía, las citas directas de los representantes y los medios de comunicación se utilizan para ilustrar aspectos del negocio y los mercados.

Para lograr los objetivos de la compañia se requiere implementar un sistema conforme al modelo de negocio establecido