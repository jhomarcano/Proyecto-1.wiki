# Diagrmas

## Primer diagrama

Aca el primer diagrama de clases de la aplicación de gestión de drones

<img width="831" height="624" alt="Diagrama sin título (1)" src="https://github.com/user-attachments/assets/26507efe-3731-48a2-9fc8-4c58a64a3a7b" />

## diagramas actualizados

Segundo diagrama de clases de la aplicacion de gestion de drones con dron como clase abstracta y sus dos clases que se crean apartir de estas

<img width="989" height="856" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/1de0d718-4b76-476b-99c9-c26873b6fc8f" />


Se implementó el patrón Factory Method. DroneFactory define el contrato crearDrone(); cada factoría concreta (AgriculturaFactory, VigilanciaFactory)

<img width="1144" height="776" alt="4b9d7e51-89ee-4811-a2a9-3b392af7af73" src="https://github.com/user-attachments/assets/8001c3b4-a764-48e7-bea6-eae722a800c9" />

ConexionBD implementa el patrón Singleton: su constructor es privado, así que ninguna otra clase puede crear instancias con new. La única forma de obtenerla es getInstancia(), un método estático que crea la instancia la primera vez que se llama y reutiliza esa misma instancia en todas las llamadas posteriores.


<img width="667" height="564" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/2d15e120-f60c-4c1c-a7f2-5a4e95c15e27" />


## Corrección diagrama y nuevas implementaciones

se corrige los diagramas para presentarlos en una única imagen, dividida por paquetes. además, se implementan los patrones de diseño de builder para la clase vigilancia.
también se implemento el patrón prototipe para ambas clases, la agricultura y vigilancia, ya que esta lo que hace es implementarse en la clase dron directamente para que estas dos por herencia ya tengan esta capacidad.

### Correcciones
<img width="2938" height="1041" alt="Diagrama sin título drawio (1)" src="https://github.com/user-attachments/assets/16eba12e-0b74-4b15-9697-0814f46d4e51" />

### nuevas implementaciones 

<img width="2968" height="1864" alt="Diagrama sin título (1) drawio" src="https://github.com/user-attachments/assets/f6bbb104-eb8c-4f37-905d-30647ce05114" />



## Diagrama con Bridge y Decorator

Se añade al diagrama los patrones de bridge y Decortor 

<img width="3348" height="2101" alt="bateria drawio" src="https://github.com/user-attachments/assets/62d9935a-7397-4bf0-8002-902a7b2c25b1" />



# querrys PostrgreSQL

```
DROP TABLE IF EXISTS dron_sensor CASCADE;

CREATE TABLE dron_mision (
    id_dron   INTEGER NOT NULL REFERENCES dron(id)   ON DELETE CASCADE,
    id_mision INTEGER NOT NULL REFERENCES mision(id) ON DELETE CASCADE,
    PRIMARY KEY (id_dron, id_mision)
);

INSERT INTO piloto (nombre, experiencia, telefono) VALUES
    ('Carlos Ramirez', 5, '3001234567'),
    ('Laura Gomez',    3, '3009876543'),
    ('Andres Torres',  8, '3012345678');

INSERT INTO sensor (tipo, fabricante) VALUES
    ('Termico',        'FLIR'),
    ('Multiespectral', 'MicaSense'),
    ('LiDAR',          'Velodyne');


ALTER TABLE dron
    ADD COLUMN id_piloto INTEGER REFERENCES piloto(id);


ALTER TABLE sensor
    ADD COLUMN id_dron INTEGER REFERENCES dron(id) ON DELETE CASCADE;
```
