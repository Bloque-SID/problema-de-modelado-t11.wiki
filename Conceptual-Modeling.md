# Modelo Conceptual Usando Notación De Chen:
El siguiente enlace lo llevará al modelo conceptual en diagramas.net:

[Conceptual Modeling](https://drive.google.com/file/d/1J54XcVhNk38gWVfoLQZhDOVdtKsvfmUL/view?usp=sharing)

Imagen modelo conceptual:

![Modelo conceptual sin transformar](https://github.com/Bloque-SID/problema-de-modelado-t11/blob/main/images/ConceptualModelingPrimero.png?raw=true)



# Transformación del modelo ER a esquema relacional de la base de datos

## Paso 0 - Refinar el diagrama 

![Modelo conceptual](https://github.com/Bloque-SID/problema-de-modelado-t11/blob/main/images/ConceptualModeling.drawio.png?raw=true)

# Paso 1 - Creación entidades fuertes


```sql
CREATE TABLE Seller(
  sellerCode char(6),
  firstName varchar(20),
  lastName varchar(20),
  salary decimal(6,2),
  singleComission decimal(6,2),
  cellPhoneNumber varchar(15),
  PRIMARY KEY (sellerCode)
);

CREATE TABLE Sponsor(
  sponsorCode char(6),
  companyName varchar(20),
  PRIMARY KEY (sponsorCode)
);

CREATE TABLE Team(
  teamCode char(6),
  commissons decimal(6,2),
  PRIMARY KEY (teamCode)
);



```
# Paso 2