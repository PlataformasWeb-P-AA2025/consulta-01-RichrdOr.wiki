Consulta 1 Bim

# Instalación de MongoDB en Ubunto 22.04.5

**Qué es MongoDB?**

Mongo DB es una base de datos NoSQL orientada en documentos que ofrece una mayor flexibilidad y escalabilidad frente a modelos tradicionales de bases de datos. A diferencia de una base de datos Relacional esta no lleva tablas y filas, si no que almacena la informacion mediante documentos similares a un Json lo que permite que la información se almacene de manera dinamica.

Esto permite que cada documento dentro de la base de datos cuente con sus propios atributos, lo que hace que la misma pueda cambiar con el tiempo sin necesidad de hacer migraciones etc.

**Ejemplo de Documentos:**

```json
{
  "_id": "64f8a1b2c7e8d9f123456789",
  "nombre": "Pirulino",
  "edad": 4,
  "raza": "Labrador",
  "vacunado": true
}
```
**Ventajas de MongoDB** 

MogoDB ofrece grandes ventajas frente a bases de datos tradicionales como:

**Escalabilidad:** Usada para grandes volumenes de datos y alta disponibilidad.

**Flexibilidad:** Puede tener campos distintos dentro de un documento diferente.

**Rapida:** Es ideal para aplicaciones que envien informacion en tiempo real.

**Facil de Integrar:** Se puede implementar de manera sencilla en aplicaciones modernas como Node.js, Python etc.

## Pasos para Instalar MongoDB en Ubuntu 22.04.5


 
