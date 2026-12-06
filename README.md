# Neltratech — primera versión (0.1.0)

Aplicación privada de control comercial para Mercado Libre Argentina. Interfaz responsive, modos claro y oscuro. Base Supabase ya creada en São Paulo: `okskzmfpgcqnmvcftmag`.

## 1. Crear tu acceso privado

En https://supabase.com/dashboard/project/okskzmfpgcqnmvcftmag/auth/users, elegí Add user / Create new user, ingresá tu correo y una contraseña segura y marcá la confirmación automática del correo. En Authentication > Sign In / Providers desactivá el registro público si solo utilizarás una cuenta. No compartas la contraseña ni claves secretas en chat. La app no tiene registro público.

## 2. Desplegar en Vercel

1. Descomprimí el ZIP y subí el contenido a un repositorio privado de GitHub. No subas archivos .env con secretos.
2. En Vercel, Add New > Project, importá ese repositorio. Framework: Other. Root Directory: raíz del repositorio; Output Directory: public (ya definido por vercel.json). Node 22. El build verifica sintaxis del JS.
3. Deploy. Para uso comercial Vercel requiere un plan habilitado para ello; Hobby es no comercial. Revisá https://vercel.com/pricing antes de operar. No se contrató ningún plan pago.
4. Abrí la URL y entrá con la cuenta creada en Supabase. Probá inventario y compras sin ML.

La clave publicable de Supabase ya está incorporada en el frontend. No es una clave privilegiada. La protección depende de las políticas RLS. No vuelvas a ejecutar las migraciones en el proyecto actual; ya se aplicaron.

## 3. Mercado Libre (requiere configurar y probar)

Creá una aplicación en https://developers.mercadolibre.com.ar/ con el permiso de lectura de ventas y PKCE habilitado. Registrá como redirect URI exactamente `https://TU-DOMINIO.vercel.app/api/ml`. En Vercel > Settings > Environment Variables, completá las variables del archivo `.env.example`: clave legacy service_role del proyecto (solo servidor), ID de aplicación, secret, URL de retorno y una clave aleatoria de cifrado (por ejemplo `openssl rand -hex 32`). Redeploy. No cambies la clave de cifrado sin volver a vincular la cuenta.

Desde Mercado Libre en la app, vinculá y autorizá. En Inventario, asigná a cada producto su ID de publicación MLA. Pulsá Sincronizar ventas. El conector importa únicamente líneas pagadas de las últimas 100 órdenes de los últimos 30 días, descontando stock al importar; no vuelve a descontar líneas con la misma referencia. Las líneas sin producto asociado, sin comisión o sin stock suficiente se informan como incidencias. No hay sincronización en segundo plano ni publicación de stock en ML. No contempla múltiples variantes asignadas a distintos SKU de una misma publicación, cambios de estado, devoluciones ni conciliación de pagos/envíos; no usar sin revisar estos puntos. Comisión tomada del campo sale_fee por unidad (validar con una operación real antes de confiar en el resultado). El consultor de tarifas devuelve la respuesta de la API, no la incorpora automáticamente al simulador.

## 4. Prueba inicial

- Creá un producto ficticio con SKU TEST-001, precio 25000, embalaje 500, impuesto estimado 0 (solo prueba).
- Registrá una compra de 10 unidades a 10000. Stock esperado 10, valor 100000.
- Registrá una venta de 2 unidades por 50000 con comisión 7500 y envío 2000. Stock esperado 8, contribución esperada 19500 (incluye 1000 de embalaje).
- Registrá un gasto general de 1000. Resultado esperado 18500 y margen 37% en el mes correspondiente.
- Probá una referencia duplicada y una venta superior al stock. No deberían descontarse dos veces ni admitir stock negativo mediante el flujo de la app.
- Recomendación: usar una cuenta de prueba separada; sus registros estarán aislados por RLS. No registrar datos ficticios en la cuenta que usarás en producción.

## 5. Alcance y límites

Costo promedio móvil calculado al registrar salidas. Ingresar movimientos en orden cronológico: no recalcula movimientos históricos. No se guardan archivos de factura; PDF y fotos se procesan en el navegador con PDF.js y Tesseract descargados de CDN. Se extrae texto y luego se registran líneas manualmente; no existe reconocimiento estructurado ni alta masiva. Para factura, usar referencia única proveedor + número + línea. No es un sistema contable o fiscal certificado. Impuestos editables, resultados estimados y proyecciones simples, no predicción estadística. La comparación semanal exige al menos 3 unidades en el período anterior y una variación >=25%. No hay alertas por email. No hay webhook o tarea programada. No hay conciliación de devoluciones ni historial de precios independiente. La edición de producto usa diálogos del navegador.

Verificación realizada: sintaxis de ambos scripts mediante node --check; tablas principales y RLS comprobadas en Supabase. Pendiente: pruebas reales de autenticación, despliegue, OCR, API de Mercado Libre y recorrido integral con datos de prueba. No se generaron registros de ventas reales ni se desplegó en Vercel. Esta versión es un MVP para validar antes de operar.
