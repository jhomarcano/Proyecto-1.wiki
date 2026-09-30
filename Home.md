# Diagramas
<img width="3545" height="2312" alt="facade_proxy2 drawio" src="https://github.com/user-attachments/assets/568da54d-3942-4a2b-9d30-e64dc66b5abf" />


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
<img width="3347" height="2102" alt="DiagramaUMLBridge_Wrapper drawio" src="https://github.com/user-attachments/assets/4296b742-8f82-4cf5-89bf-8f8bcda5c575" />


## Diagrama con Adapter y Composite

<img width="3222" height="1932" alt="nuevoAdapter1 drawio" src="https://github.com/user-attachments/assets/916ca693-c433-4701-bbcb-306e48f9768e" />

## Diagrama con Facade y Proxy
<img width="3545" height="2312" alt="facade_proxy1 drawio" src="https://github.com/user-attachments/assets/43423f3c-a3e5-47c5-b4c2-3f3fab31127f" />

# queries PostgreSQL

```

-- ---------- Tabla: piloto ----------
CREATE TABLE piloto (
    id          SERIAL NOT NULL,
    nombre      VARCHAR(100),
    experiencia INTEGER,
    telefono    VARCHAR(20),

    CONSTRAINT piloto_pkey PRIMARY KEY (id),
    CONSTRAINT piloto_experiencia_check CHECK (experiencia >= 0)
);

-- ---------- Tabla: dron ----------
CREATE TABLE dron (
    id          SERIAL NOT NULL,
    serial      VARCHAR(50),
    fabricante  VARCHAR(100),
    peso        NUMERIC(6,2),
    piloto_id   INTEGER,
    modelo      VARCHAR(100),
    tipo        VARCHAR(20),
    id_piloto   INTEGER,

    CONSTRAINT dron_pkey PRIMARY KEY (id),
    CONSTRAINT dron_serial_key UNIQUE (serial),
    CONSTRAINT chk_tipo CHECK (tipo IN ('AGRICULTURA', 'VIGILANCIA')),
    CONSTRAINT dron_peso_check CHECK (peso > 0),
    CONSTRAINT dron_piloto_id_fkey FOREIGN KEY (piloto_id) REFERENCES piloto(id) ON DELETE SET NULL,
    CONSTRAINT dron_id_piloto_fkey FOREIGN KEY (id_piloto) REFERENCES piloto(id) ON DELETE SET NULL
);

-- ---------- Tabla: dron_agricultura ----------
CREATE TABLE dron_agricultura (
    id_dron          INTEGER NOT NULL,
    capacidad_tanque DOUBLE PRECISION,

    CONSTRAINT dron_agricultura_pkey PRIMARY KEY (id_dron),
    CONSTRAINT dron_agricultura_id_dron_fkey FOREIGN KEY (id_dron) REFERENCES dron(id) ON DELETE CASCADE,
    CONSTRAINT dron_agricultura_capacidad_tanque_check CHECK (capacidad_tanque > 0)
);

-- ---------- Tabla: dron_vigilancia ----------
CREATE TABLE dron_vigilancia (
    id_dron           INTEGER NOT NULL,
    deteccion_termica BOOLEAN,

    CONSTRAINT dron_vigilancia_pkey PRIMARY KEY (id_dron),
    CONSTRAINT dron_vigilancia_id_dron_fkey FOREIGN KEY (id_dron) REFERENCES dron(id) ON DELETE CASCADE
);

-- ---------- Tabla: mision ----------
CREATE TABLE mision (
    id        SERIAL NOT NULL,
    nombre    VARCHAR(100),
    ubicacion VARCHAR(150),
    fecha     VARCHAR(20),

    CONSTRAINT mision_pkey PRIMARY KEY (id)
);

-- ---------- Tabla intermedia: dron_mision ----------
CREATE TABLE dron_mision (
    id_dron   INTEGER NOT NULL,
    id_mision INTEGER NOT NULL,

    CONSTRAINT dron_mision_pkey PRIMARY KEY (id_dron, id_mision),
    CONSTRAINT dron_mision_id_dron_fkey FOREIGN KEY (id_dron) REFERENCES dron(id) ON DELETE CASCADE,
    CONSTRAINT dron_mision_id_mision_fkey FOREIGN KEY (id_mision) REFERENCES mision(id) ON DELETE CASCADE
);

-- ---------- Tabla: sensor ----------
CREATE TABLE sensor (
    id         SERIAL NOT NULL,
    tipo       VARCHAR(100),
    fabricante VARCHAR(100),
    id_dron    INTEGER,

    CONSTRAINT sensor_pkey PRIMARY KEY (id),
    CONSTRAINT sensor_id_dron_fkey FOREIGN KEY (id_dron) REFERENCES dron(id) ON DELETE SET NULL
);
```
