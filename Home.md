### Documentación de la API
La API nos permite conocer la cantidad de mujeres que viven por vivienda en todos los barrios de Barcelona.

### **Llamada:**
* api/viviendas

### **/api/barris**

|Request|
|------------------------------|
| GET /api/barris |
|-------|--------|-------------|
| Param | Values | Descripción |
|||no hay parametros|

Aquesta response retorna les dades en format **JSON**.

| Response : JSON |
| GET /api/barris |
| Param | Values | Descripción |
|| Array JSON [] |{ "id": int, "created_at": date, "updated_at": date, "barri": string, "districte": int, "total": int, "cap": int, "dosmujeres": int, "tresomasmujeres": int} |