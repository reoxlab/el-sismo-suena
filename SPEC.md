# SPEC — El sismo suena (el-sismo-suena) v1.0.0

Agendado: vie 21 may 2027, 19:00 (Semana de sonidos) CST, 5 redes (FB Página «Reox Lab», IG, Threads, YouTube @reoxlab, X) + TikTok en tanda posterior. Estado: agendado-con-SPEC, sin construir. Cierre del viernes de la Semana de sonidos, tras las series «Una función, un instrumento» y «La física suena»: mismo molde de sonificación, sistema nuevo.

## Referencia interna (no citar en vídeo ni textos)
Reel compartido por Francisco 2026-12-15: https://www.instagram.com/reel/DehWpbUIMnj/ — terremoto como matemáticas en 8 lecturas a la vez: onda P exponencial, onda S seno, Richter logaritmo, réplicas 1/t, stick-slip diente de sierra. Solo referencia interna; sin leyenda de crédito pública. Simulación, sonificación y cifras propias: no copiar funciones, audio ni composición del autor.

## Concepto
Sismograma sintético propio en Python, sonificado en vivo: la traza se dibuja como osciloscopio y su altura manda en el tono/amplitud que se escucha. Gancho 0-3 s: el primer golpe P casi inaudible con la pregunta «¿cuánto falta para el golpe fuerte?» y promesa de la cuenta atrás S−P medida. Bucle abierto al entrar al contraste (P débil contra S fuerte) que la cifra de energía por magnitud cumple al final. Todo en movimiento, nunca campos estáticos; cada fase se ilumina en la traza al sonar.

## Modelo y cifra medida (verificar por código, no de memoria)
Estación a distancia epicentral fija declarada en pantalla (p. ej. 100 km); velocidades propias declaradas: vP = 6,0 km/s, vS = 3,5 km/s.
- Onda P: llegada tP = d/vP, amplitud chica, envolvente exponencial de subida.
- Onda S: llegada tS = d/vS, amplitud grande, oscilación senoidal amortiguada.
- Réplicas: ley de Omori, tasa ∝ 1/(t + c), golpes decrecientes tras el principal.
- Stick-slip: diente de sierra de esfuerzo acumulado y liberación, como panel secundario breve.
- Magnitud logarítmica: comparar M5, M6 y M7 en la misma escala de traza.
Cifras a medir en la simulación y mostrar en pantalla:
- Diferencia de llegada S−P en segundos para la distancia elegida (la cuenta atrás del gancho), verificada contra d·(1/vS − 1/vP).
- Energía ×32 por cada magnitud (10^1,5 ≈ 31,6): M7 libera ~1 000× la energía de M5, medido como razón de energías del modelo, no solo citado.
- Amplitud ×10 por magnitud en la traza (logaritmo de Richter), verificada en los picos del sismograma sintético.
- Réplicas: conteo en ventanas iguales decreciendo como 1/t (Omori), verificado por ajuste del conteo simulado.
La promesa del gancho se cumple con la cuenta atrás S−P medida; el contraste se cierra con el ×32 por magnitud.

## Producción
- Python en Magi, síntesis propia del sismograma y del audio (WAV generado por código); citar la herramienta en pantalla y en docs. Audio obligatorio: la sonificación ES el audio principal; tema musical CC0 propio de fondo solo si no tapa la sonificación (variante por hash del slug).
- 1080x1920, 30 fps, 45-48 s, español, sistema métrico (km, km/s, s), logo v2 circuito dorado en cabecera, traza llenando el cuadro, tarjeta de suscripción solo al final con palabra clave opcional.
- Fragmento de código breve a mitad (1-6 líneas clave: tS − tP y la razón de energía), archivo completo en repo y enlazado en descripción.
- Repos: Gitea privado fpena/el-sismo-suena + GitHub público reoxlab/el-sismo-suena, rama dev, nunca push a main.
- Textos de publicación por red al construir, aprobación de Francisco antes de programar; X <= 280 caracteres.
