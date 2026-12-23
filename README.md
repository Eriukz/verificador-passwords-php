# Verificador de Contraseñas

Herramienta web simple en PHP que evalúa la fortaleza de una contraseña contra reglas básicas de seguridad, sin almacenarla ni enviarla a ningún lado.

## Qué evalúa

| Regla | Punto |
|---|---|
| 12 caracteres o más | ✓ |
| Contiene mayúsculas | ✓ |
| Contiene números | ✓ |
| Contiene símbolos | ✓ |

Según los puntos obtenidos, clasifica la contraseña en: **Muy débil · Débil · Aceptable · Fuerte · Muy fuerte**.

## Por qué

Ejercicio práctico sobre criterios de contraseñas seguras (longitud, complejidad de caracteres) y manejo correcto de entrada de usuario en PHP (`htmlspecialchars` contra XSS reflejado, verificación de `REQUEST_METHOD`).

## Uso

Requiere PHP con su servidor de desarrollo integrado:

```bash
php -S localhost:8000
```

Abre `http://localhost:8000` en el navegador, escribe una contraseña y evalúa.

## Tecnologías

PHP · HTML

## Posibles mejoras

- Verificar la contraseña contra una lista de las más comunes/filtradas
- Medir entropía en lugar de solo contar categorías de caracteres
- Dar retroalimentación específica de qué falta, no solo el nivel final
