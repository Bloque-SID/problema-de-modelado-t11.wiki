# **Description of entities**

## ***Team***

```sql
CREATE TABLE Team(  
  teamCode char(6),  
  PRIMARY KEY (teamCode)  
)
;
```

Nombre: Team

Definición: La entidad Equipo representa un equipo conformado por vendedores del evento.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de los atributos:

*teamCode*

El atributo teamCode representa el código identificador único asignado a un equipo. Este código se utiliza para distinguir y referirse a un equipo en el contexto de la base de datos.

Dominio: El atributo teamCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.



## ***Seller***

```sql
CREATE TABLE Seller(  
    sellerCode char(6),  
    teamCode char(6),  
    firstName varchar(20),  
    lastName varchar(20),  
    salary decimal(6,2),  
    PRIMARY KEY (sellerCode),  
    FOREIGN KEY (teamCode) REFERENCES Team(teamCode)  
)
;
```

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

```sql
CREATE TABLE Country(   
    countryCode char(6),   
    countryName varchar(15),   
    PRIMARY KEY(countryCode)   
)
;
```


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

```sql
CREATE TABLE Commission(  
    commissionCode char(6),  
    CommissionPercentage decimal(4,3),  
    PRIMARY KEY (commissionCode)  
)
;
```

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

```sql
CREATE TABLE Sponsor(  
    sponsorCode char(6),  
    countryCode char(6),  
    companyName varchar(20),  
    PRIMARY KEY (sponsorCode),  
	FOREIGN KEY (countryCode) REFERENCES Country(countryCode)  
)
;
```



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

```sql
CREATE TABLE Contact(  
    sponsorCode char(6),  
    codeContact char(6),  
    firstName varchar(20),  
    lastName varchar(20),  
    contactCellPhoneNumber varchar(20),  
    emailAdress varchar(30),  
    FOREIGN KEY (sponsorCode) REFERENCES Sponsor(sponsorCode),   
    PRIMARY KEY (sponsorCode,codeContact)  
)
;
```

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

```sql
CREATE TABLE Service(  
    serviceCode char(6),  
    serviceName varchar(20),  
    serviceDescription varchar(200),  
    servicePrice decimal(6,2),  
  
    PRIMARY KEY (serviceCode)  
)
;
```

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


```sql
CREATE TABLE Package(  
    packageCode char(6),  
    packageName varchar(20),  
    PRIMARY KEY (packageCode)  
)
;
```

Nombre: Package

Definición: La entidad Paquete representa un paquete que incluye servicios para el evento de charlas de negocios.

Dominio y tipo de entidad: Entidad principal.

Descripción de los atributos:

*packageCode*

El atributo packageCode representa el código identificador único asignado a un paquete.

Dominio: El atributo packageCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*packageName*

El atributo packageName representa el nombre del paquete.

Dominio: El atributo packageName es de tipo varchar(20), lo que significa que puede contener cualquier combinación de hasta 20 caracteres, incluyendo letras, números y caracteres especiales

## ***Package_Service***

```sql
CREATE TABLE Package_Service(   
    packageCode char(6),   
    serviceCode char(6),   
    FOREIGN KEY (packageCode) REFERENCES Package(packageCode),   
    FOREIGN KEY (serviceCode) REFERENCES Service(serviceCode),   
    PRIMARY KEY (packageCode,serviceCode)   
       
)  
;
```

Nombre: Package_Service

Definición: Tabla que representa la relación muchos a muchos entre los paquetes y los servicios ofrecidos.

Dominio y tipo de entidad: Entidad débil.

Descripción de los atributos:

*packageCode*

El atributo packageCode representa el código identificador único asignado a un paquete.

Dominio: El atributo packageCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*serviceCode*

El atributo serviceCode representa el código identificador único asignado a un servicio incluido en un paquete.

Dominio: El atributo serviceCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

## ***Contract***

```sql
CREATE TABLE Contract(  
    contractCode char(6),  
    teamCode char(6),  
    sponsorCode char(6),  
    commissionCode char(6),  
    packageCode char(6),  
      
  
    FOREIGN KEY (teamCode) REFERENCES Team(teamCode),  
    FOREIGN KEY (sponsorCode) REFERENCES Sponsor(sponsorCode),  
    FOREIGN KEY (commissionCode) REFERENCES Commission(commissionCode),  
    FOREIGN KEY (packageCode) REFERENCES Package(packageCode),  
  
    PRIMARY KEY (contractCode,teamCode,sponsorCode)  
      
)
;
```

Nombre: Contract

Definición: Tabla que representa un contrato firmado entre un equipo deportivo, un patrocinador y una comisión por el uso de un paquete de servicios.

Dominio y tipo de entidad: Entidad débil.

Descripción de los atributos:

*contractCode*

El atributo contractCode representa el código identificador único asignado a un contrato.

Dominio: El atributo contractCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*teamCode*

El atributo teamCode representa el código identificador único asignado a un equipo que participa en el contrato.

Dominio: El atributo teamCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*sponsorCode*

El atributo sponsorCode representa el código identificador único asignado a un patrocinador involucrado en el contrato.

Dominio: El atributo sponsorCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*commissionCode*

El atributo commissionCode representa el código identificador único asignado a una comisión aplicada al contrato.

Dominio: El atributo commissionCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*packageCode*

El atributo packageCode representa el código identificador único asignado a un paquete de servicios incluido en el contrato.

Dominio: El atributo packageCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

## ***Record***

```sql
CREATE TABLE Record( 
    recordCode char(6), 
    sponsorCode char(6), 
    teamCode char(6), 
    dateSaleRecord date, 
 
    FOREIGN KEY (teamCode) REFERENCES Team(teamCode), 
    FOREIGN KEY (sponsorCode) REFERENCES Sponsor(sponsorCode), 
    PRIMARY KEY (recordCode) 
     
)
;
```

Nombre: Record

Definición: Esta tabla representa los registros de ventas de los equipos de patrocinadores en una fecha específica.

Dominio y tipo de entidad: Entidad fuerte.

Descripción de cada atributo de la entidad:

*recordCode*

El atributo recordCode representa el código identificador único asignado a un registro de venta.

Dominio: El atributo recordCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*sponsorCode*

El atributo sponsorCode representa el código identificador único asignado a un patrocinador que ha realizado una venta.

Dominio: El atributo sponsorCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*teamCode*

El atributo teamCode representa el código identificador único asignado a un equipo que ha realizado una venta.

Dominio: El atributo teamCode es de tipo char(6), lo que significa que puede contener cualquier combinación de hasta 6 caracteres, incluyendo letras, números y caracteres especiales.

*dateSaleRecord*

El atributo dateSaleRecord representa la fecha en la que se ha registrado la venta.

Dominio: El atributo dateSaleRecord es de tipo date, lo que significa que puede contener cualquier fecha válida en formato AAAA-MM-DD






