# **Description of relations**

## **Package->Service**

La relación entre estas dos tablas es de muchos a muchos (N:M), lo que significa que un paquete (Package) puede tener varios servicios (Service) y que un servicio puede estar en varios paquetes diferentes. Para representar esta relación, se ha creado una tabla intermedia llamada Package_Service que incluye las claves primarias de ambas tablas. La cardinalidad se expresa a través de las claves foráneas en la tabla Package_Service que establecen una relación entre las tablas Package y Service. 

## **Team->Seller**

La relación entre estas dos tablas es de uno a muchos (1:N), lo que significa que un equipo (Team) puede tener varios vendedores (Seller) pero un vendedor solo puede pertenecer a un equipo. La tabla Seller incluye una clave foránea que referencia la clave primaria de la tabla Team, lo que indica que cada registro de la tabla Seller se asocia a un único registro de la tabla Team. Por tanto, la cardinalidad de la tabla Team es de uno a muchos (1:N) con respecto a la tabla Seller, ya que un equipo puede tener varios vendedores, mientras que la cardinalidad de la tabla Seller es de uno a uno (1:1) con respecto a la tabla Team, ya que un vendedor solo puede pertenecer a un equipo.

## **Team->Contract**

La relación entre estas dos tablas es compleja, pero se puede identificar una cardinalidad de uno a muchos (1:N) entre las tablas Team y Contract. Esto se debe a que un equipo (Team) puede tener varios contratos (Contract) asociados, mientras que un contrato solo puede pertenecer a un equipo.

## **Contract->Commission**

La relación entre estas dos tablas es de uno a muchos (1:N), ya que varios contratos (Contract) pueden tener una única comisión (Commission) asociada. Esto se debe a que la tabla Contract incluye una clave foránea que referencia la clave primaria de la tabla Commission.

En otras palabras, la cardinalidad de la tabla Commission es de uno a muchos (1:N) con respecto a la tabla Contract, ya que un registro en la tabla Commission puede estar relacionado con varios registros en la tabla Contract, pero un registro en la tabla Contract solo puede estar relacionado con un único registro en la tabla Commission.

## **Contract->Package**

La relación entre estas dos tablas es de uno a muchos (1:N), ya que varios contratos (Contract) pueden estar asociados con un mismo paquete (Package), pero un paquete solo puede estar asociado a un único contrato.

## **Contract->Sponsor**

La relación entre estas dos tablas es de uno a muchos (1:N), ya que varios contratos (Contract) pueden estar asociados con un mismo patrocinador (Sponsor), pero un patrocinador solo puede estar asociado a un único contrato.

## **Sponsor->Contact**

La relación entre las dos tablas es una relación de uno a muchos (1:N). Cada registro en la tabla "Contact" pertenece a un solo registro en la tabla "Sponsor", mientras que un registro en la tabla "Sponsor" puede tener muchos registros en la tabla "Contact". Esto se debe a que la clave primaria de la tabla "Contact" incluye la clave foránea de la tabla "Sponsor", lo que indica que cada registro en la tabla "Contact" está asociado con un solo registro en la tabla "Sponsor". Por lo tanto, la cardinalidad es 1:N.

## **Sponsor->Country**

 Esta relación es de uno a muchos, ya que varios patrocinadores pueden estar en el mismo país pero un patrocinador solo puede estar en un país. La cardinalidad en esta relación es 1:N.

## **Record->Team**

La relación entre estas dos tablas es de cardinalidad 1:N (uno a muchos). Un equipo (Team) puede tener muchos registros de ventas (Record), pero cada registro de venta está asociado a un solo equipo. Por lo tanto, la clave foránea "teamCode" en la tabla Record hace referencia a la clave primaria "teamCode" en la tabla Team.


## **Record->Sponsor**

La tabla "Sponsor" tiene una relación uno a muchos con la tabla "Record", ya que un patrocinador puede tener muchos registros de ventas, pero cada registro de venta pertenece solo a un patrocinador. Por lo tanto, la cardinalidad sería 1:N. Además, la tabla "Record" también tiene una relación uno a muchos con la tabla "Team", ya que un equipo puede tener muchos registros de ventas, pero cada registro de venta pertenece solo a un equipo. Por lo tanto, la cardinalidad sería 1:N.


