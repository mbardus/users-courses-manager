# users-courses-manager

Applicazione dimostrativa a microservizi per la gestione di utenti, corsi e iscrizioni. Il backend è composto da servizi Spring Boot, Eureka per la service discovery, RabbitMQ per gli eventi asincroni e MongoDB come database. Un frontend Angular 14 consente di gestire le risorse esposte dall'API Gateway.

## Funzionalità

- Gestione degli utenti
- Gestione dei corsi
- Creazione ed eliminazione delle iscrizioni
- Comunicazione tra i servizi tramite API REST ed eventi RabbitMQ
- Routing delle richieste tramite Spring Cloud Gateway
- Registrazione dei servizi presso Eureka

## Architettura

```text
frontend (Angular)
        |
        v
api-gateway:8080
        |
        +--> users-service:8080
        +--> courses-service:8080
        +--> enrollments-service:8080

eureka-server:8761
rabbitmq:5672 / 15672
mongo:27017
```

I servizi sono esposti localmente dalle porte definite da Docker Compose:

| Componente | Porta host |
| --- | --- |
| API Gateway | 8080 |
| Users Service | 8081 |
| Courses Service | 8082 |
| Enrollments Service | 8083 |
| Eureka | 8761 |
| RabbitMQ AMQP | 5672 |
| RabbitMQ management | 15672 |
| MongoDB | 27017 |

## Struttura del progetto

```text
.
├── api-gateway/           # Spring Cloud Gateway
├── common/                # Costanti ed eventi condivisi
├── courses-service/       # Gestione dei corsi
├── enrollments-service/   # Gestione delle iscrizioni
├── eureka/                # Eureka server
├── frontend/              # Applicazione Angular
├── k8s/                   # Manifest Kubernetes
├── mongo/                 # Manifest MongoDB
├── rabbitmq/              # Configurazione RabbitMQ
├── users-service/         # Gestione degli utenti
├── docker-compose.yml
└── pom.xml                # Modulo Maven padre
```

## Tecnologie

- Java 17
- Spring Boot e Spring Cloud
- Spring Data MongoDB
- RabbitMQ
- Eureka
- MongoDB
- Angular 14
- Bootstrap e Tailwind CSS
- Docker Compose
- Kubernetes
- Maven
- GitHub Actions

## Avvio con Docker Compose

Prerequisiti:

- Docker con Docker Compose

Dalla radice del repository:

```bash
docker-compose up --build
```

Per arrestare i container:

```bash
docker-compose down
```

I dati MongoDB vengono mantenuti nel volume `mongo-data`.

Endpoint principali tramite API Gateway:

- `GET http://localhost:8080/api/users`
- `GET http://localhost:8080/courses`
- `GET http://localhost:8080/enrollments`

La porta `8081` espone anche direttamente il users service, la `8082` il courses service e la `8083` il enrollments service. Eureka e la dashboard RabbitMQ sono disponibili rispettivamente su:

- <http://localhost:8761>
- <http://localhost:15672>

Credenziali RabbitMQ predefinite definite da Docker Compose: `guest` / `guest`.

## Avvio del frontend

Prerequisiti:

- Node.js
- npm

Il frontend usa i percorsi configurati nei service Angular:

- utenti: `/api/users`
- corsi: `http://localhost:8080/courses`
- iscrizioni: `http://localhost:8080/enrollments`

Per avviare il frontend in sviluppo:

```bash
cd frontend
npm install
npm start
```

L'applicazione Angular viene normalmente avviata su `http://localhost:4200`.

Comandi disponibili nel package:

```bash
npm start
npm run build
npm test
npm run lint
```

Nota: `npm test` usa ChromeHeadless e richiede Chrome o Chromium disponibile nell'ambiente.

## Build backend

Il progetto contiene un POM Maven padre con i moduli backend. Per compilare i moduli configurati:

```bash
mvn clean package
```

I servizi Docker devono essere avviati con Docker Compose perché le configurazioni locali fanno riferimento agli host `eureka-server`, `mongo` e `rabbitmq`.

## Kubernetes

Il repository include un file `kustomization.yaml` alla radice e manifest per le distribuzioni dei servizi.

Con `kubectl` configurato e le immagini dei servizi disponibili nel registro, la distribuzione può essere avviata dal root:

```bash
kubectl apply -k .
```

I manifest aggiungono anche manifest MongoDB e configurazioni relative. Verificare le immagini e i nomi dei servizi nel file `kustomization.yaml` prima della distribuzione.

## CI/CD

Le GitHub Actions nella directory `.github/workflows` contengono pipeline separate per:

- users service
- courses service
- enrollments service
- API Gateway
- frontend

## Licenza

Questo progetto è distribuito con licenza MIT. Vedere il file [LICENSE](LICENSE).
