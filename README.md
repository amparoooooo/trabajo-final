# AeroBrew — Landing dinámica

## Tema
Landing promocional para **AeroBrew**, una cafetera inteligente portátil.

## Tecnologías usadas
- Vite + React
- Tailwind CSS
- React Router
- Fetch API (Fake Store API para demo)
- TensorFlow.js (soporte para IA client-side)

## Cómo correr el proyecto
1. Clona el repositorio
```bash
git clone <url>
cd aerobrew-landing
npm install
npm run dev
```

2. Abrir `http://localhost:5173` (o la URL mostrada por Vite)

## Despliegue
- Puedes desplegar en Vercel o Netlify conectando tu repo.
- Asegúrate de construir: `npm run build`.

## Notas sobre IA
- El módulo `src/ai/sentimentModel.js` usa una heurística simple por defecto. 
- Para usar un modelo TFJS real, coloca el modelo en `public/models/sentiment/model.json` y habilita la carga en `loadModel()`.
