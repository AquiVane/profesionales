# HANDOFF — profesionales.cosmart.com.ar (30/11/2026)
- Repo `AquiVane/profesionales`, un solo dominio y una carpeta por nicho (decisión de Vaneh, 19/11). Cloudflare Pages, rama `main`, sin build.
- `/marketing` (marketing.html): profesionales en general. `/marketing/agenda` (marketing/agenda.html): agenda. `/` redirige a `/marketing` hasta que haya selector.
- Backend: core `cosmart-training-core`. Formulario -> `POST /leadmagnet/captura` con `magnetId: 'profesionales-marketing'`; agenda -> `/emprendedores/slots` y `/emprendedores/reservar` con `origen: 'profesionales-marketing'` (agenda única para todos los nichos, 1 turno por día 10:00).
- Pendiente: desplegar el core con el nicho nuevo (manual, avisando a Vaneh); `/bienestar` (otra sesión, el commit local se perdió; la preview está en el artifact PXrBwDeALGXSi3uBqExsse); og-profesionales.png es copia de la de Emprendedores (diseñar una propia); autodiagnóstico, mail de entrega y secuencia sin definir.
- Reglas: fondos oscuros con letras claras, nada de salir de la página, responsive primero (viene de Instagram).
