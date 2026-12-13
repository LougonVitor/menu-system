# 🍔 menu-system
A full-stack project where we can manage menus using clean architecture, java with spring boot and react. In this project, I used Java on the back end and React with TypeScript on the front, to build a responsive and beautiful menu page.

___It is worth mentioning that I decided to put the front-end and the back-end in the same repository because this is a small project.___

## 📷 Preview

![Home](docs/images/home.jpg)

![Foods](docs/images/foods.jpg)

## 🚀 Technologies Used

- **Java** ☕
- **Spring Boot** 🌱
- **PostgreSQL** 🐘
- **React** ⚛️
- **TypeScript** 🔷
- **Clean Architecture** 🧼🏛️

## 🔧 How It Works

1. The Java API receives a request from the front-end through a hook, which stores the data in a postgresql database.
2. The API automatically captures all the data saved in the database and sends it to the front-end to assemble the menu.
3. On the **Foods** page, each dish can be created, edited or deleted through modals.

```mermaid
flowchart LR
    UI["React front-end<br/>(hooks + axios)"] -->|"GET · POST · PUT · DELETE /food"| Controller
    subgraph API["menu-backend (Spring Boot)"]
        Controller["controller"] --> UseCase["application<br/>FoodUseCase"]
        UseCase --> Domain["domain<br/>Food · IFoodUseCase · exceptions"]
        UseCase --> Repo["infrastructure<br/>IFoodRepository"]
    end
    Repo --> DB[(PostgreSQL)]
```

## 📂 Project Structure

```
menu-system/
├── menu-backend/src/main/java/com/lougon/menu/
│   ├── controller/       # FoodController (REST endpoints)
│   ├── application/      # Use case implementation and DTOs
│   ├── domain/           # Food entity, use case contract and exceptions
│   ├── infrastructure/   # JPA repository
│   ├── advice/           # Global exception handler
│   └── config/cors/      # CORS configuration
└── menu-frontend/src/
    ├── components/       # Header, footer, card and create/update/delete modals
    ├── hook/             # useFoodData, useFoodDataMutate, useFoodDataUpdate, useFoodDataDelete
    ├── interface/        # FoodData type
    └── pages/            # Home and Foods
```

## 🔌 Endpoints

| Method | Route | Description |
| --- | --- | --- |
| `GET` | `/food` | List all dishes |
| `POST` | `/food` | Create a dish |
| `PUT` | `/food/{id}` | Update a dish |
| `DELETE` | `/food/{id}` | Delete a dish |

Request body example:

```json
{
  "title": "Pancake Stack",
  "image": "https://example.com/pancakes.jpg",
  "price": 32.9
}
```

## ⚙️ Configuration
- Back-End

The API connects to a local PostgreSQL database (`application.properties`):
```properties
spring.datasource.url=jdbc:postgresql://localhost:5434/menu_system
spring.datasource.username=${POSTGRE_USERNAME}
spring.datasource.password=${POSTGRE_PASSWORD}
```
Create the `menu_system` database and set the `POSTGRE_USERNAME` and `POSTGRE_PASSWORD` environment variables (or adjust the URL to your own port).

Then run the API:
```sh
cd menu-backend
./mvnw spring-boot:run
```

- Front-End

Access the menu-frontend folder, install all dependencies and start the dev server:
```sh
cd menu-frontend
npm install
npm run dev
```

The front-end expects the API at `http://localhost:8080`.

## 📜 License
This project is licensed under the MIT License - feel free to use and improve it! 😊

---

Made with ❤️ and **Java** and **React** by [VitorLougon](https://github.com/LougonVitor)! 🚀
