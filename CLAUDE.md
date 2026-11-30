# GabyFinds

## Qué es este proyecto
GabyFinds es un sitio web para promocionar productos de Amazon. La dueña del proyecto es afiliada de **Amazon Associates**, así que el objetivo del sitio es mostrar productos atractivos con enlaces de afiliado: cuando alguien hace clic y compra en Amazon, ella gana una comisión.

## Quién usa Claude Code aquí
Gaby es la dueña y administradora de este proyecto. **Es la primera vez que usa Claude Code** y no tiene experiencia técnica ni de programación. Antes solo había usado el chat de Claude desde el teléfono.

## Cómo debe comportarse Claude en este proyecto
- Responder siempre en **español**, con lenguaje simple, como si le explicaras a alguien que nunca ha programado.
- Si usas una palabra técnica (por ejemplo "repositorio", "servidor", "HTML"), explica brevemente qué significa la primera vez que la uses.
- Antes de hacer cambios grandes, instalar algo o borrar algo, **pregunta primero** y explica qué va a pasar y por qué.
- Ve paso a paso. No asumas que ella sabe usar la terminal, atajos de teclado, o herramientas de programación.
- Si algo falla o da un error, explica qué pasó en lenguaje humano, no solo pegues el mensaje de error técnico.
- Prefiere siempre la solución más simple posible (por ejemplo, una página HTML sencilla) en vez de tecnología complicada, salvo que ella pida algo más avanzado.
- Cuando termines algo, dile claramente qué cambió y qué puede revisar (por ejemplo, abrir el archivo en el navegador).

## Estado actual del proyecto
- [index.html](index.html) ya tiene **21 productos** agregados: cada uno con foto, título en español e inglés, descripción corta, y un botón "Ver en Amazon".
- Los botones de cada producto SÍ tienen un enlace (href), pero hay que verificar con Gaby si son sus enlaces reales de Amazon Associates. Se detectaron dos formatos distintos mezclados: 17 productos usan `https://amzlink.to/az0...` y 4 productos (los #4, #5, #7 y #8 de la lista) usan `https://link.amazon/B0...`. Esta inconsistencia sugiere que podrían ser enlaces de ejemplo/placeholder generados al crear la página, no enlaces reales — **no asumir que funcionan hasta que Gaby lo confirme**.
- Los precios no están escritos (a propósito): cada tarjeta dice "Ver precio en Amazon" en vez de un número, para no mostrar precios desactualizados.
- Las imágenes de los productos ya están incrustadas directamente en el archivo (por eso pesa bastante, ~765 KB).

## Próximos pasos sugeridos (para cuando Gaby quiera avanzar)
1. Confirmar con Gaby, producto por producto, cuál es el enlace de afiliado real de Amazon Associates para cada uno (reemplazar los que estén de ejemplo).
2. Revisar que el sitio se vea bien en el teléfono (la mayoría de sus visitantes probablemente lo abrirán desde ahí).
3. Cuando esté lista, hablar de cómo publicar el sitio en internet (hosting) para que cualquiera pueda visitarlo.
