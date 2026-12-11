# HANDOFF — profesionales.cosmart.com.ar (30/11/2026)
- Repo `AquiVane/profesionales`, un solo dominio y una carpeta por nicho (decisión de Vaneh, 19/11). Cloudflare Pages, rama `main`, sin build.
- `/marketing` (marketing.html): profesionales en general. `/marketing/agenda` (marketing/agenda.html): agenda. `/` redirige a `/marketing` hasta que haya selector.
- Backend: core `cosmart-training-core`. Formulario -> `POST /leadmagnet/captura` con `magnetId: 'profesionales-marketing'`; agenda -> `/emprendedores/slots` y `/emprendedores/reservar` con `origen: 'profesionales-marketing'` (agenda única para todos los nichos, 1 turno por día 10:00).
- Pendiente: desplegar el core con el nicho nuevo (manual, avisando a Vaneh); og-profesionales.png es copia de la de Emprendedores (diseñar una propia); autodiagnóstico, mail de entrega y secuencia sin definir.
- Reglas: fondos oscuros con letras claras, nada de salir de la página, responsive primero (viene de Instagram).

## 11/12 — `/bienestar` agregado (profesionales del bienestar)
- `bienestar/index.html` (landing) y `bienestar/agenda.html` (agenda, noindex). Preview aprobada en el artifact PXrBwDeALGXSi3uBqExsse. Dolores propios del rubro (cancelaciones/faltazos, gimnasio o estudio ajeno, cobrar poco y agotarse, perseguir pagos, vacaciones sin ingreso, videos que nadie ve, mostrar sin "vender"), sección "Para quiénes es" (hombres y mujeres), cuadrante del flujo de dinero de Kiyosaki en español (E, A, D, I; izquierda E arriba y A abajo, derecha D arriba e I abajo; **sin porcentajes**: Vaneh los busca en el libro) y producto digital solo como "evaluamos la posibilidad".
- Backend: `magnetId: 'profesionales-bienestar'` y `origen: 'profesionales-bienestar'` en `/emprendedores/reservar` (core, ya desplegado el 19/11).
- Paleta propia: marino COSMART + menta `#5ED8BC`. `images/og-bienestar.png` propia. Autodiagnóstico "Mapa de tu ingreso: ¿vendés horas o vendés conocimiento?" (4 niveles) pendiente de armar (PDF + mail de entrega + secuencia).
