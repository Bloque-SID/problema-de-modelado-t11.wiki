# Descripción de entidades:
## Seller

Nombre: Seller

Definición: Entidad que representa a los vendedores de la compañía.

Dominio: Esta entidad pertenece al dominio del evento que la utiliza, en el contexto de su sistema de gestión de ventas.

Tipo de entidad: Esta es una entidad fuerte, ya que tiene una clave primaria (sellerCode) y no depende de ninguna otra entidad en el modelo.

Atributos:

- sellerCode: Clave única de identificación del vendedor en la compañía. Tipo de dato char(6).
- firstName: Nombre del vendedor. Tipo de dato varchar(20).
- lastName: Apellido del vendedor. Tipo de dato varchar(20).
- salary: Salario base del vendedor. Tipo de dato decimal(6,2).
- singleComission: Comisión por venta individual del vendedor. Tipo de dato decimal(6,2).
- cellPhoneNumber: Número de teléfono celular del vendedor. Tipo de dato varchar(15).

La entidad Seller almacena información importante sobre los vendedores de la compañía, incluyendo su nombre, salario, comisiones y número de teléfono. Esta información se puede utilizar para llevar un registro detallado de las ventas y desempeño de cada vendedor en la organización. La clave primaria (sellerCode) es importante para garantizar que cada vendedor tenga una identificación única en el sistema.