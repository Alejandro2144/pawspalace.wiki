# PawsPalace API

## Endpoint 
### GET /api/products 
Este endpoint retorna una lista de productos disponibles. 

**Campos de respuesta:**
- **id**: Identificador único del producto.
- **name**: Representa el nombre del producto.
- **description**: Descripción del producto.
- **category**: Categoría a la que pertenece el producto.
- **price**: Precio del producto en la moneda local.
- **stock**: Cantidad de unidades disponibles en inventario.
- **image**: Nombre del archivo de imagen del producto.
- **user_id**: ID del usuario que creó o es dueño del producto.
- **created_at**: Fecha y hora de creación del producto en el sistema.
- **updated_at**: Fecha y hora de la última actualización del producto en el sistema.

### Example response

```json
{
    "id": 1,
    "name": "Cuido Cipa Can",
    "description": "El mejor cuido para cuidar a tu mascota.",
    "category": "Alimentos",
    "price": 18600,
    "stock": 10,
    "image": "1.jpg",
    "user_id": null,
    "created_at": "2024-05-17T01:18:16.000000Z",
    "updated_at": "2024-05-17T01:35:17.000000Z"
}
