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

# Pasos para Instalar MongoDB en Ubuntu 22.04.5


**PASO 1: Verificar e instalar herramientas importantes**

Para poder comenzar con la instalacion de MongoDB es importante asegurarse con que el sistema tenga estas herramientas: gnupg y curl, ya que con gnupg se usa para manejar claves GPT para verificar la autenticidad de los paquetes, mientras que curl permite descargar archivos desde la web desde la terminal.

En caso de no contar con estas herramientas se debe instalar mediante el siguiente comando:

```bash
sudo apt install gnupg curl -y
```
![image](https://github.com/user-attachments/assets/b56f840c-32b1-4b8c-80bd-c684f9c45f08)


**PASO 2: Importar la clave GPG de MongoDB**

Con este comando se descarga la clave publica del servidor oficial de MongoDB. Esta clave se usa para verificar que los paquetes que se instalaron sean legitimos. Luego, se almacena en una ruta especifica del sistema en formato binario.

```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor

```

![image](https://github.com/user-attachments/assets/c639dd9a-c849-4618-b3bd-2d19a0c20b5b)


**PASO 3: Crear el archivo de lista de repositorio de MongoDB**

En este paso se añade el repositorio oficial de MongoDB en el sistema. 

```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

```
![image](https://github.com/user-attachments/assets/447675f7-3bd5-4480-8ffd-2af2f1eaf574)

**PASO 4: Actualizar la base de datos de paquetes**

Una vez agregado al repositorio, es necesario actualizar la base de datos de los paquetes mediante el comando

```bash
sudo apt update
```

![image](https://github.com/user-attachments/assets/70fbb796-f372-48a7-8f94-293f81ada743)

**PASO 5: Instalar MongoDB**

En este paso se descargara e instalara mongodb desde el repositorio donde se agrego. Este comando instala todo lo necesario para que mongoDB funcione de manera correcta, incluyendo el servidor mongod, al cliente mongo y herramientas de administracion.


```bash
sudo apt install -y mongodb-org
```

![image](https://github.com/user-attachments/assets/7daa3939-209a-4c39-8a86-f1d6afd55454)

**PASO 5: Inciar MongoDB**

Despues de instalarlo se debe iniciar el servidor de Mongo y trabajar con el mismo.

```bash
sudo systemctl start mongod
```

![image](https://github.com/user-attachments/assets/75207e12-dadb-4110-afc0-ebb7d4cf2467)


Una vez hecho estos pasos MongoDB queda disponible para el sistema.

Refenrencias:

https://www.mongodb.com/es/company/what-is-mongodb


https://www.hostinger.com/co/tutoriales/como-instalar-mongodb-ubuntu


https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/
