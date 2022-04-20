## Fecha 📅📅 
  (Martes 19 de abril 2022)

## Lista de participantes 👥👥
*    Lucía García Sopeña (uo271080)
*    Sergio Salgueiro Monforte (uo276843)
*    Héctor Lavandeira Fernández (uo277303)
*    Juan Domínguez Álvarez (uo277646)
*    Maria González Otero (uo270235)

## Reparto de trabajo (issues abiertos) 🤝🤝

   *  Héctor Lavandeira: [Adaptar el código al repositorio de imágenes](https://github.com/Arquisoft/dede_es1b/issues/101)
   *  Juan Domínguez: [Que el usuario pueda ver todos los pedidos que ha hecho](https://github.com/Arquisoft/dede_es1b/issues/173) y [actualizar documentación.](https://github.com/Arquisoft/dede_es1b/issues/181)
   *  Juan y Héctor: [juntar ventana de pedidos con la api](https://github.com/Arquisoft/dede_es1b/issues/174)
   *  Sergio Salgueiro: [Tests webapp](https://github.com/Arquisoft/dede_es1b/issues/175), [tests restapi de pedidos](https://github.com/Arquisoft/dede_es1b/issues/179) [release](https://github.com/Arquisoft/dede_es1b/issues/169) y [documento de decisiones arquitectónicas.](https://github.com/Arquisoft/dede_es1b/issues/181)
   *  Lucía García: [Que el administrador pueda ver los pedidos de un usuario](https://github.com/Arquisoft/dede_es1b/issues/176) y [ayuda para implementar Solid.](https://github.com/Arquisoft/dede_es1b/issues/160)
   *  María González: [sacar información de los pods, una vez conectados con la aplicación](https://github.com/Arquisoft/dede_es1b/issues/160).

## Revisión de estado de tareas en reuniones anteriores ☑☑
   Revisamos los apartados que hizo cada miembro del grupo asignados en la Reunión anterior:
1. [Adaptar el código al repositorio de imágenes](https://github.com/Arquisoft/dede_es1b/issues/101) : Pendiente 
2. [Juntar ventana de pedidos con la api](https://github.com/Arquisoft/dede_es1b/issues/174) : Hecho 👍 
3. [Que el usuario pueda ver todos los pedidos que ha hecho](https://github.com/Arquisoft/dede_es1b/issues/173) : Back hecho. Falta implementarlo en front.
4. [sacar información de los pods, una vez conectados con la aplicación](https://github.com/Arquisoft/dede_es1b/issues/160) : Se ha sacado el WebID. Falta acceder a otros campos.
5. [Tests webapp](https://github.com/Arquisoft/dede_es1b/issues/175) y [release](https://github.com/Arquisoft/dede_es1b/issues/169) : Parte hecho
6. [Que el administrador pueda ver los pedidos de un usuario](https://github.com/Arquisoft/dede_es1b/issues/176) : Back hecho e implementado al front. Falta cambiar algún detalle de diseño y solucionar un error (no se cargan los pedidos correctamente).

## Breve descripción decisiones tomadas ⚖️⚖️
   1. Pondremos en común las tareas realizadas la semana siguiente a esta reunión
   2. Eliminaremos las ventanas de inicio y registro de sesión. En su lugar, el usuario accederá a su sesión a través de SOLID. Una vez acceda, almacenaremos los campos de su POD en nuestra base de datos (generando también un id automático y una lista de productos que se irá actualizando a medida que añada a su carrito).