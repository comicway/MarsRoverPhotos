# Mars Rover Photos

## Descripción

Este proyecto es una aplicación web que permite a los usuarios explorar las fotos de los rovers de Marte. La aplicación utiliza la API de la NASA para obtener las fotos de los rovers y muestra las fotos en una galería.

## Configuración de la API key

1. Genera una API key en [https://api.nasa.gov/](https://api.nasa.gov/).
2. Copia `.env.example` a `.env.local`.
3. Reemplaza el valor de ejemplo por tu key:

```env
VITE_NASA_API_KEY=tu_api_key_de_api.nasa.gov
```

`.env.local` está ignorado por git y no debe versionarse. Ten en cuenta que, al ser una aplicación puramente cliente (Vite), cualquier variable `VITE_*` queda incrustada en el bundle y es visible para el usuario final. Para mantener la key realmente secreta haría falta un proxy o backend que la inyecte.

## Estado de la API de NASA

El endpoint oficial `https://api.nasa.gov/mars-photos/api/v1/...` fue retirado del catálogo de NASA. Actualmente responde `404` (`No such app`) para todas las rutas, incluso con `DEMO_KEY`. La aplicación mantiene la integración original y quedará operativa si NASA repone el servicio; no existe un reemplazo oficial equivalente que conserve el manifest y los datos de los tres rovers.

## Visita mi Sitio Web

[https://www.moises-script.cl/](https://www.moises-script.cl/)

## Información de los rovers Spirit y Opportunity

Para obtener más información sobre los rovers Spirit y Opportunity, puedes visitar el siguiente enlace:

[https://science.nasa.gov/mission/mars-exploration-rovers-spirit-and-opportunity/](https://science.nasa.gov/mission/mars-exploration-rovers-spirit-and-opportunity/)