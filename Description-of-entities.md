# **Description of entities**

## ***Team***
Nombre: Team

Definición: La entidad Equipo representa un equipo conformado por vendedores del evento.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

- teamCode: (tipo de dato: char(6)) Identificador único del equipo en el sistema. Es la clave primaria de la tabla.

## ***Seller***

Nombre: Seller

Definición: La entidad Vendedor representa un vendedor asociado a un equipo de ventas.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

- sellerCode: (tipo de dato: char(6)) Identificador único del vendedor en el sistema. Es la clave primaria de la tabla.
- teamCode: (tipo de dato: char(6)) Identificador del equipo asociado al vendedor. Es una clave foránea que referencia a la tabla Equipo.
- firstName: (tipo de dato: varchar(20)) Nombre del vendedor.
- lastName: (tipo de dato: varchar(20)) Apellido del vendedor.
- salary: (tipo de dato: decimal(6,2)) Salario del vendedor, expresado con dos decimales.

## ***Country***

Nombre: País

Definición: La entidad País representa un país en el mundo.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

- countryCode: (tipo de dato: char(6)) Identificador único del país en el sistema. Es la clave primaria de la tabla.
- countryName: (tipo de dato: varchar(15)) Nombre del país.

## ***Commission***

Nombre: Commission

Definición: La entidad Comisión representa una comisión en un sistema.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

- commissionCode: (tipo de dato: char(6)) Identificador único de la comisión en el sistema. Es la clave primaria de la tabla.
- commissionPercentage: (tipo de dato: decimal(4,3)) Porcentaje de la comisión, expresado con tres decimales.

## ***Sponsor***

Nombre: Sponsor

Definición: La entidad Patrocinador representa una empresa que patrocina un evento.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

- sponsorCode: (tipo de dato: char(6)) Identificador único del patrocinador en el sistema. Es la clave primaria de la tabla.
- countryCode: (tipo de dato: char(6)) Identificador del país donde está ubicada la empresa patrocinadora. Es una clave foránea que referencia a la tabla País.
- companyName: (tipo de dato: varchar(20)) Nombre de la empresa patrocinadora.

## ***Contact***

Nombre: Contact

Definición: La entidad Contacto representa una persona de contacto de una empresa patrocinadora.

Dominio y tipo de entidad: Entidad débil.

Descripción de los atributos:

- sponsorCode: (tipo de dato: char(6)) Identificador único del patrocinador en el sistema. Es una clave foránea que referencia a la tabla Patrocinador.
- codeContact: (tipo de dato: char(6)) Identificador único del contacto en el sistema. Es la clave primaria de la tabla, junto con el -- - identificador del patrocinador.
- firstName: (tipo de dato: varchar(20)) Nombre del contacto.
- lastName: (tipo de dato: varchar(20)) Apellido del contacto.
- contactCellPhoneNumber: (tipo de dato: varchar(20)) Número de teléfono celular del contacto.
-emailAdress: (tipo de dato: varchar(30)) Dirección de correo electrónico del contacto.

## ***Service***

Nombre: Service

Definición: La entidad Servicio representa un servicio ofrecido en el evento de charlas de negocios.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

- serviceCode: (tipo de dato: char(6)) Identificador único del servicio en el sistema. Es la clave primaria de la tabla.
- serviceName: (tipo de dato: varchar(20)) Nombre del servicio ofrecido.
- serviceDescription: (tipo de dato: varchar(200)) Descripción detallada del servicio ofrecido.
- servicePrice: (tipo de dato: decimal(6,2)) Precio del servicio ofrecido.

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






