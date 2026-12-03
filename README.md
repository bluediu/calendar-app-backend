# Calendar App | Back-end 📅

Arquitecture: Implementation of services (API) & intended to be a scalable app thank the good folder structure and the architecture based MRC (Model, Route, Controller)

# Execute this project:

1. First step, install dependencies with the command: `yarn install`
2. Second step, run app with the command: `yarn dev`

> Tecnologies

- Node.js
- Express
- JWT (jsonwebtokens)
- MongoDB
- Mongoose

### Backend project 🗝️

https://github.com/bluediu/calendar-app-backend

> Docker configs

## Commands

**Dev** (hot-reload):

```bash
docker compose -f docker-compose.yml --profile <dev:prod> up --build --watch
```

**Production:**

````bash
docker compose -f docker-compose.prod.yml up --build -d
```

**Images:**

```bash
docker build --target <dev:prod> -t calendar-backend:<tag> .
docker run -d --env-file .env -p 8080:8080 calendar-backend:<tag>
````

### Contributions

Contributions are welcome! Please fork the repository and submit a pull request for any enhancements or bug fixes.

### License

This project is licensed under the MIT License.
