# **Description of entities**

## ***Team***
Nombre: Team

Definición: La entidad Equipo representa un equipo conformado por vendedores del evento.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

*teamCode*

El atributo teamCode representa el código identificador único asignado a un equipo. Este código se utiliza para distinguir y referirse a un equipo en el contexto de la base de datos.

Dominio: El atributo teamCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.



## ***Seller***

Nombre: Seller

Definición: La entidad Vendedor representa un vendedor asociado a un equipo de ventas.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

*sellerCode*


El atributo sellerCode representa el código identificador único asignado a un vendedor. Este código se utiliza para distinguir y referirse a un vendedor en el contexto de la base de datos.

Dominio: El atributo sellerCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*teamCode*



El atributo teamCode representa el código identificador único asignado a un equipo al cual pertenece el vendedor. Este código se utiliza para distinguir y referirse a un equipo en el contexto de la base de datos.

Dominio: El atributo teamCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*firstName*

El atributo firstName representa el nombre de pila del vendedor.

Dominio: El atributo firstName es de tipo varchar(20), lo que significa que puede contener cualquier combinación de hasta 20 caracteres, incluyendo letras, números y caracteres especiales.

*lastName*

El atributo lastName representa el apellido del vendedor.

Dominio: El atributo lastName es de tipo varchar(20), lo que significa que puede contener cualquier combinación de hasta 20 caracteres, incluyendo letras, números y caracteres especiales.

*salary*

El atributo salary representa el salario del vendedor.

Dominio: El atributo salary es de tipo decimal(6,2), lo que significa que puede contener un número con hasta 6 dígitos, de los cuales 2 son decimales.


## ***Country***

Nombre: País

Definición: La entidad País representa un país en el mundo.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

*countryCode*

El atributo countryCode representa el código identificador único asignado a un país. Este código se utiliza para distinguir y referirse a un país en el contexto de la base de datos.

Dominio: El atributo countryCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*countryName*

El atributo countryName representa el nombre del país.

Dominio: El atributo countryName es de tipo varchar(15), lo que significa que puede contener cualquier combinación de hasta 15 caracteres, incluyendo letras, números y caracteres especiales


## ***Commission***

Nombre: Commission

Definición: La entidad Comisión representa una comisión en un sistema.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

*commissionCode*

El atributo commissionCode representa el código identificador único asignado a una comisión. Este código se utiliza para distinguir y referirse a una comisión en el contexto de la base de datos.

Dominio: El atributo commissionCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*CommissionPercentage*

El atributo CommissionPercentage representa el porcentaje de comisión asignado a una venta. Este porcentaje se utiliza para calcular la comisión que un vendedor recibe por la venta.

Dominio: El atributo CommissionPercentage es de tipo decimal(4,3), lo que significa que puede contener un número con hasta 4 dígitos, de los cuales 3 son decimales, y representa un porcentaje entre 0.000 y 1.000.

## ***Sponsor***

Nombre: Sponsor

Definición: La entidad Patrocinador representa una empresa que patrocina un evento.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

*sponsorCode*

El atributo sponsorCode representa el código identificador único asignado a un patrocinador. Este código se utiliza para distinguir y referirse a un patrocinador en el contexto de la base de datos.

Dominio: El atributo sponsorCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*countryCode*

El atributo countryCode representa el código identificador único asignado a un país al cual pertenece el patrocinador. Este código se utiliza para distinguir y referirse a un país en el contexto de la base de datos.

Dominio: El atributo countryCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*companyName*

El atributo companyName representa el nombre de la compañía del patrocinador.

Dominio: El atributo companyName es de tipo varchar(20), lo que significa que puede contener cualquier combinación de hasta 20 caracteres, incluyendo letras, números y caracteres especiales.

## ***Contact***

Nombre: Contact

Definición: La entidad Contacto representa una persona de contacto de una empresa patrocinadora.

Dominio y tipo de entidad: Entidad débil.

Descripción de los atributos:

*sponsorCode*

El atributo sponsorCode representa el código identificador único asignado a un patrocinador al cual pertenece un contacto. Este código se utiliza para distinguir y referirse a un patrocinador en el contexto de la base de datos.

Dominio: El atributo sponsorCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*codeContact*

El atributo codeContact representa el código identificador único asignado a un contacto. Este código se utiliza para distinguir y referirse a un contacto en el contexto de la base de datos.

Dominio: El atributo codeContact es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*firstName*

El atributo firstName representa el nombre del contacto.

Dominio: El atributo firstName es de tipo varchar(20), lo que significa que puede contener cualquier combinación de hasta 20 caracteres, incluyendo letras, números y caracteres especiales.

*lastName*

El atributo lastName representa el apellido del contacto.

Dominio: El atributo lastName es de tipo varchar(20), lo que significa que puede contener cualquier combinación de hasta 20 caracteres, incluyendo letras, números y caracteres especiales.

*contactCellPhoneNumber*

El atributo contactCellPhoneNumber representa el número de teléfono celular del contacto.

Dominio: El atributo contactCellPhoneNumber es de tipo varchar(20), lo que significa que puede contener cualquier combinación de hasta 20 caracteres, incluyendo números y caracteres especiales.

*emailAdress*

El atributo emailAdress representa la dirección de correo electrónico del contacto.

Dominio: El atributo emailAdress es de tipo varchar(30), lo que significa que puede contener cualquier combinación de hasta 30 caracteres, incluyendo letras, números y caracteres especiales.

## ***Service***

Nombre: Service

Definición: La entidad Servicio representa un servicio ofrecido en el evento de charlas de negocios.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

*serviceCode*

El atributo serviceCode representa el código identificador único asignado a un servicio. Este código se utiliza para distinguir y referirse a un servicio en el contexto de la base de datos.

Dominio: El atributo serviceCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*serviceName*

El atributo serviceName representa el nombre del servicio.

Dominio: El atributo serviceName es de tipo varchar(20), lo que significa que puede contener cualquier combinación de hasta 20 caracteres, incluyendo letras, números y caracteres especiales.

*serviceDescription*

El atributo serviceDescription representa la descripción del servicio.

Dominio: El atributo serviceDescription es de tipo varchar(200), lo que significa que puede contener cualquier combinación de hasta 200 caracteres, incluyendo letras, números y caracteres especiales.

*servicePrice*

El atributo servicePrice representa el precio del servicio.

Dominio: El atributo servicePrice es de tipo decimal(6,2), lo que significa que puede contener un número decimal con un máximo de 6 dígitos en total, incluyendo 2 dígitos después del punto decimal. Por ejemplo, el precio máximo que se puede almacenar es de 9999.99.

## ***Package***

Nombre: Package

Definición: La entidad Paquete representa un paquete que incluye servicios para el evento de charlas de negocios.

Dominio y tipo de entidad: Entidad principal.

Descripción de los atributos:

- packageCode: (tipo de dato: char(6)) Identificador único del paquete en el sistema. Es la clave primaria de la tabla.
- packageName: (tipo de dato: varchar(20)) Nombre del paquete que incluye servicios para el evento.

## ***Package_Service***

Nombre: Package_Service

Definición: Tabla que representa la relación muchos a muchos entre los paquetes y los servicios ofrecidos.

Dominio y tipo de entidad: Entidad débil.

Descripción de los atributos:

- packageCode: código de identificación del paquete al que se le asigna un servicio. Es de tipo char(6).
- serviceCode: código de identificación del servicio que se asocia a un paquete. Es de tipo char(6).

## ***Contract***

Nombre: Contract

Definición: Tabla que representa un contrato firmado entre un equipo deportivo, un patrocinador y una comisión por el uso de un paquete de servicios.

Dominio y tipo de entidad: Entidad débil.

Descripción de los atributos:

- contractCode: código de identificación único del contrato (char(6)). Hace parte de la clave primaria del contrato.
- teamCode: código de identificación del equipo de ventas involucrado en el contrato (char(6)).Es clave foránea Hace parte de la clave primaria del contrato del contrato.
- sponsorCode: código de identificación del patrocinador involucrado en el contrato (char(6)).Es clave foránea Hace parte de la clave primaria del contrato del contrato.
- commissionCode: código de identificación de la comisión involucrada en el contrato (char(6)).Es clave foránea Hace parte de la clave primaria del contrato del contrato.
- packageCode: código de identificación del paquete de servicios involucrado en el contrato (char(6)).Es clave foránea Hace parte de la clave primaria del contrato del contrato.

## ***Record***

Nombre: Record

Definición: Esta tabla representa los registros de ventas de los equipos de patrocinadores en una fecha específica.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de cada atributo de la entidad:

- recordCode: código de registro único para identificar cada registro de venta.
sponsorCode: código único del patrocinador asociado con el registro de venta.
- teamCode: código único del equipo asociado con el registro de venta.
- dateSaleRecord: fecha de la venta registrada en el registro.






