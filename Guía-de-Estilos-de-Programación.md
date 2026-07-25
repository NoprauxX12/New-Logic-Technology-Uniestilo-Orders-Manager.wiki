Esta guía ayudará a los desarrolladores del proyecto a tener una estructura organizada y estilizada del código. El objetivo de esto es mantener un código limpio, consistente y mantenible para el futuro.
---
# 1. Herramientas de formato
## **Prittier**
Prettier es un formateador de código automático para JavaScript, TypeScript, CSS, HTML, JSON, entre otros. Aplica un estilo de código consistente en todo el proyecto (indentación, comillas, punto y coma, saltos de línea) sin necesidad de configuración ni debates de equipo sobre estilo.

No corrige errores lógicos ni bugs — solo formatea.

Para su instalación se debe de correr
```bash
npm install --save dev --save-exact prettier
```

Luego para correr se debe usar
```bash
npx prettier --write .
```

### Recomendación
Antes de subir cualquier commit a una rama debes hacer uso de prittier para poder dejar organizado el código limpio.


# Conversiones de nombramiento 
## Componentes de react
Se usará PascalCase
```bash
UserCard.tsx
NavBar.tsx
```

## Solicitudes de API's, funciones y variables normales
En este caso se usará camelCase
```bash
useAuth.ts
formatData.ts
getUserData()
getOrdersData()
```

## Variables de entorno
Para las variables de entorno se usará UPPER_SNAKE_CASE
```bash
NEXT_PUBLIC_API_URL
SUPABASE_SECRET_KEY
```




