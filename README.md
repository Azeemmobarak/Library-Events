<div align="center">



\# 📚 Library Events



\### 🚀 Event-Driven Microservices with Spring Boot \& Apache Kafka



A production-oriented \*\*event-driven application\*\* demonstrating asynchronous communication between independent Producer and Consumer microservices using \*\*Spring Boot\*\* and \*\*Apache Kafka\*\*.



<br>



\*\*📤 Producer\*\*   →   \*\*📨 Apache Kafka\*\*   →   \*\*📥 Consumer\*\*



<br>



🟢 Spring Boot   •   📨 Apache Kafka   •   🐳 Docker   •   ☸️ Kubernetes   •   🔨 Gradle



</div>



\---



\## ✨ What is this project?



\*\*Library Events\*\* is a hands-on event-driven microservices project built to demonstrate how services can communicate asynchronously using Apache Kafka.



The system contains two independent Spring Boot applications:



| 📦 Service      | 🎯 Responsibility                     |

| --------------- | ------------------------------------- |

| 📤 \*\*Producer\*\* | Creates and publishes library events  |

| 📨 \*\*Kafka\*\*    | Transports and stores events          |

| 📥 \*\*Consumer\*\* | Receives and processes library events |



This architecture keeps the Producer and Consumer \*\*loosely coupled\*\*, allowing each service to be developed, deployed, and scaled independently.



\---



\## 🏗️ Architecture



```text

&#x20;                        📚 LIBRARY EVENT

&#x20;                               │

&#x20;                               ▼

&#x20;                   ┌─────────────────────┐

&#x20;                   │                     │

&#x20;                   │    📤 PRODUCER      │

&#x20;                   │    Spring Boot      │

&#x20;                   │                     │

&#x20;                   └──────────┬──────────┘

&#x20;                              │

&#x20;                              │ Publish Event

&#x20;                              ▼

&#x20;                   ┌─────────────────────┐

&#x20;                   │                     │

&#x20;                   │   📨 APACHE KAFKA   │

&#x20;                   │                     │

&#x20;                   │     Kafka Topic     │

&#x20;                   │                     │

&#x20;                   └──────────┬──────────┘

&#x20;                              │

&#x20;                              │ Consume Event

&#x20;                              ▼

&#x20;                   ┌─────────────────────┐

&#x20;                   │                     │

&#x20;                   │    📥 CONSUMER      │

&#x20;                   │    Spring Boot      │

&#x20;                   │                     │

&#x20;                   └──────────┬──────────┘

&#x20;                              │

&#x20;                              ▼

&#x20;                        ⚙️ PROCESS EVENT

```



\### 🔄 Event Flow



```text

&#x20; 1️⃣ Create Event

&#x20;       │

&#x20;       ▼

&#x20; 📤 Producer

&#x20;       │

&#x20;       │ Publish

&#x20;       ▼

&#x20; 📨 Kafka Topic

&#x20;       │

&#x20;       │ Consume

&#x20;       ▼

&#x20; 📥 Consumer

&#x20;       │

&#x20;       ▼

&#x20; 5️⃣ Process Event

```



\---



\# 📁 Project Structure



```text

library-events/

│

├── 📤 library-events-producer-v2/

│   │

│   ├── src/

│   ├── docs/

│   ├── .github/

│   ├── Dockerfile

│   ├── compose.yaml

│   ├── build.gradle

│   ├── library-events-producer-configmap.yaml

│   └── library-events-producer-deployment-v1.yaml

│

├── 📥 library-events-consumer-v2/

│   │

│   ├── src/

│   ├── docs/

│   ├── .github/

│   ├── Dockerfile

│   ├── compose.yaml

│   ├── build.gradle

│   ├── library-events-consumer-configmap.yaml

│   └── library-events-consumer-deployment-v1.yaml

│

└── 📄 README.md

```



\---



\# 🛠️ Technology Stack



<div align="center">



|      Technology     | Purpose                     |

| :-----------------: | --------------------------- |

|      ☕ \*\*Java\*\*     | Application development     |

|  🌱 \*\*Spring Boot\*\* | Microservice framework      |

| 📨 \*\*Apache Kafka\*\* | Event streaming \& messaging |

| 🔗 \*\*Spring Kafka\*\* | Kafka integration           |

|    🔨 \*\*Gradle\*\*    | Build automation            |

|    🐳 \*\*Docker\*\*    | Containerization            |

|  ☸️ \*\*Kubernetes\*\*  | Container orchestration     |

|     🧪 \*\*JUnit\*\*    | Automated testing           |



</div>



\---



\# 📤 Producer Service



The \*\*Producer\*\* is responsible for creating library events and publishing them to an Apache Kafka topic.



\### 📍 Project



```text

library-events-producer-v2/

```



\### ▶️ Start Producer



\*\*Linux / macOS\*\*



```bash

cd library-events-producer-v2

./gradlew bootRun

```



\*\*Windows\*\*



```powershell

cd library-events-producer-v2

.\\gradlew.bat bootRun

```



\### 🎯 Responsibility



```text

Application

&#x20;    │

&#x20;    ▼

Create Library Event

&#x20;    │

&#x20;    ▼

Serialize Event

&#x20;    │

&#x20;    ▼

Publish to Kafka

```



\---



\# 📥 Consumer Service



The \*\*Consumer\*\* listens to the configured Kafka topic and processes events published by the Producer.



\### 📍 Project



```text

library-events-consumer-v2/

```



\### ▶️ Start Consumer



\*\*Linux / macOS\*\*



```bash

cd library-events-consumer-v2

./gradlew bootRun

```



\*\*Windows\*\*



```powershell

cd library-events-consumer-v2

.\\gradlew.bat bootRun

```



\### 🎯 Responsibility



```text

Kafka Topic

&#x20;    │

&#x20;    ▼

Receive Event

&#x20;    │

&#x20;    ▼

Deserialize Event

&#x20;    │

&#x20;    ▼

Process Event

```



\---



\# 📨 Apache Kafka



Kafka acts as the \*\*messaging backbone\*\* between the Producer and Consumer.



```text

┌───────────────┐

│   📤 PRODUCER │

└───────┬───────┘

&#x20;       │

&#x20;       │ Event

&#x20;       ▼

┌───────────────────────┐

│     📨 KAFKA TOPIC    │

│                       │

│   Library Events      │

└───────────┬───────────┘

&#x20;           │

&#x20;           │ Event

&#x20;           ▼

┌───────────────┐

│   📥 CONSUMER │

└───────────────┘

```



\### Kafka Configuration



Depending on the environment, configuration can include:



\* Kafka broker address

\* Topic name

\* Consumer group

\* Serialization / deserialization

\* Application-specific properties



Application configuration is located under:



```text

library-events-producer-v2/src/main/resources/

library-events-consumer-v2/src/main/resources/

```



\---



\# 🐳 Docker



Both services include Docker configuration.



\### Start Services



```bash

docker compose up -d

```



\### Check Containers



```bash

docker ps

```



\### Stop Services



```bash

docker compose down

```



The individual services also contain their own `Dockerfile` for containerized deployment.



\---



\# 🔨 Build



\### 📤 Producer



```bash

cd library-events-producer-v2

./gradlew clean build

```



\### 📥 Consumer



```bash

cd library-events-consumer-v2

./gradlew clean build

```



\### 🪟 Windows



```powershell

.\\gradlew.bat clean build

```



\---



\# 🧪 Testing



\### Producer



```bash

cd library-events-producer-v2

./gradlew test

```



\### Consumer



```bash

cd library-events-consumer-v2

./gradlew test

```



Gradle generates the test reports after execution.



\---



\# ☸️ Kubernetes



The project includes Kubernetes configuration for deploying both microservices.



\### 📤 Producer



```text

library-events-producer-configmap.yaml

library-events-producer-deployment-v1.yaml

```



\### 📥 Consumer



```text

library-events-consumer-configmap.yaml

library-events-consumer-deployment-v1.yaml

```



These manifests can be used to configure and deploy the services to a Kubernetes cluster.



\---



\# ⚙️ Configuration



Application-specific configuration can be found in:



```text

📁 library-events-producer-v2

&#x20;  └── 📁 src

&#x20;      └── 📁 main

&#x20;          └── 📁 resources



📁 library-events-consumer-v2

&#x20;  └── 📁 src

&#x20;      └── 📁 main

&#x20;          └── 📁 resources

```



Typical configuration includes:



```text

Kafka Broker

Kafka Topic

Consumer Group

Application Port

Environment Variables

```



> ⚠️ \*\*Security:\*\* Never commit passwords, API keys, tokens, or other sensitive credentials to the repository.



\---



\# 🚀 Run the Complete Application



Follow this sequence to run the complete system:



\### 1️⃣ Start Kafka



```bash

docker compose up -d

```



\### 2️⃣ Start Consumer



```bash

cd library-events-consumer-v2

./gradlew bootRun

```



\### 3️⃣ Start Producer



Open another terminal:



```bash

cd library-events-producer-v2

./gradlew bootRun

```



\### 4️⃣ Publish a Library Event



Send/create a library event using the Producer.



\### 5️⃣ Kafka Receives the Event



The event is published to the configured Kafka topic.



\### 6️⃣ Consumer Processes the Event



The Consumer receives the event and performs the configured business logic.



\---



\# 📖 Documentation



Additional documentation is available in:



```text

📁 library-events-producer-v2/docs/



📁 library-events-consumer-v2/docs/

```



\---



\# 🌟 Key Features



|     | Feature                     |

| :-: | --------------------------- |

|  ⚡  | Event-driven architecture   |

|  📤 | Kafka Producer microservice |

|  📥 | Kafka Consumer microservice |

|  📨 | Apache Kafka messaging      |

|  🔄 | Asynchronous communication  |

|  🌱 | Spring Boot microservices   |

|  🐳 | Docker containerization     |

|  ☸️ | Kubernetes deployment       |

|  🧪 | Automated testing           |

|  🔨 | Gradle build system         |

|  📖 | Dedicated documentation     |



\---



\# 🔮 Future Improvements



\* \[ ] 🔧 Centralized configuration

\* \[ ] 📊 Application monitoring \& observability

\* \[ ] 📨 Kafka schema management

\* \[ ] 🧪 Extended integration testing

\* \[ ] 🔄 CI/CD pipeline

\* \[ ] ❤️ Health \& readiness checks

\* \[ ] 🔍 Distributed tracing

\* \[ ] 📝 Structured logging

\* \[ ] ☸️ Improved Kubernetes deployment



\---



\# 🤝 Contributing



Contributions, issues, and feature requests are welcome!



\### Contribution Flow



```text

Fork

&#x20; │

&#x20; ▼

Create Feature Branch

&#x20; │

&#x20; ▼

Make Changes

&#x20; │

&#x20; ▼

Run Tests

&#x20; │

&#x20; ▼

Commit Changes

&#x20; │

&#x20; ▼

Open Pull Request

```



\---



\# 📄 License



This project currently does not specify an open-source license.



If you plan to publish this project as open source, add an appropriate `LICENSE` file to the repository.



\---



<div align="center">



\### ⭐ If you find this project useful, consider starring the repository!



\*\*Built with ☕ Java · 🌱 Spring Boot · 📨 Apache Kafka · 🐳 Docker · ☸️ Kubernetes\*\*



</div>



