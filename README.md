# Gisys - Arbetsprov

## Introduktion

Detta dokument innehåller en arbetsuppgift som Gisys använder vid rekrytering av ny personal. När uppgiften är slutförd skickar du antingen en zip-fil med din lösning eller en länk till ett GitHub-repo till [rekrytering@gisys.se](mailto:rekrytering@gisys.se).
Vi återkopplar så snart som möjligt för att bekräfta att vi mottagit din lösning. Kort därefter bokas ett uppföljningssamtal där vi går igenom din lösning och du får möjlighet att motivera designbeslut m.m.

Arbetsprovet ska vara inskickat inom en vecka från utskickat datum eller enligt överenskommelse.

## Uppgift

Du ska bygga en applikation som hämtar data från ett externt API och presentera på ett snyggt sätt.

Krav:
- Uppgiften måste lösas med **Angular** eller **React** (meta-ramverk som Nextjs, TanStack Start och Remix/React Router är okej) om inget annat anges.
- Uppgiften måste lösas med **TypeScript**.

Meriterande:
- Använda **Tailwind** för styling.
- Använda signaler (om Angular)
- Använda hooks (om React)
- Använda **Zod**

Vi bedömer:
- Kodstruktur och arkitektur
- Typning och användning av TypeScript
- Felhantering och robusthet (API:et som används kan vara instabil)
- Läsbarhet och dokumentation
- Resonemang kring designval (vid uppföljningssamtal)

## Vyer

### Alla anställda
En vy på alla anställda där man ser namnet på varje anställd där man kan klicka för att komma till den anställdes vy.

**API**
- http://dummy.restapiexample.com/api/v1/employees

### Specifik anställd
En vy där man ser all information om den anställde

**API**
- http://dummy.restapiexample.com/api/v1/employee/{id}
