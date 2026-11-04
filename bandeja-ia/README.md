# Bandeja IA — Coach de pádel en tu celular

App web instalable (PWA) que analiza tus golpes de pádel a partir de un video.

## Funciones
- **9 golpes**: derecha, revés, volea, bandeja, víbora, globo, dejada, remate y remate x3.
- **Análisis en el teléfono**: detecta tu postura (MediaPipe) y mide la velocidad del brazo, la extensión del codo, la flexión de piernas, el punto de impacto, el giro de tronco, la terminación y el equilibrio → **score de 0 a 100**.
- **Coach IA (opcional, con clave de Claude)**: revisa los fotogramas de preparación, impacto y terminación y te devuelve un score, tu nivel, fortalezas, mejoras y ejercicios.
- **ScoreCard**: historial, promedio, mejor marca y gráfico de evolución por golpe.
- **Entrenar**: ejercicios para cada golpe y sesiones de 60 min generadas con IA.
- **Coach Vito**: chat de técnica y táctica que conoce tus análisis.

Todo se guarda solo en el teléfono (localStorage).

## Cómo instalarla en el celular
1. Publicala con GitHub Pages: *Settings → Pages → Deploy from branch* (la rama y la carpeta `/root`).
   Va a quedar en `https://<usuario>.github.io/forestal-meipo-/bandeja-ia/`.
2. Abrí ese link en el celular:
   - **Android (Chrome)**: menú ⋮ → *Instalar app* / *Agregar a pantalla principal*.
   - **iPhone (Safari)**: botón Compartir → *Agregar a inicio*.
3. (Opcional) En **Ajustes**, pegá tu clave de API de Claude para activar el coach IA.

> Necesita HTTPS (GitHub Pages ya lo da) para usar la cámara y para instalarse.
