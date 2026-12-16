# План вивчення Docker

Практичний курс для Frontend-розробника: **14 уроків, 3–4 тижні**, приблизно 1–1,5 години на день, 5 днів на тиждень.

Кожен урок додає нову можливість до одного проєкту — **Task Manager** (Angular + Node.js API + PostgreSQL + Nginx). Наприкінці весь застосунок запускається однією командою.

```
Browser → Frontend (Angular, Nginx) → Backend (Node.js API) → PostgreSQL
```

Референс дизайну: [My task kanban – Task Management Dashboard (VKTR Supply, Dribbble)](https://dribbble.com/shots/24671911-My-task-kanban-Task-Management-Dashboard)

## Мета навчання

- Створювати Docker-образи для Frontend-застосунків.
- Працювати з контейнерами, мережами та томами.
- Запускати Frontend + Backend + Database разом через Docker Compose.
- Оптимізувати Dockerfile для production.
- Розуміти, як Docker використовується в CI/CD та AWS.

## Мій прогрес: 0/14

- [ ] 1. Що таке Docker і перший контейнер
- [ ] 2. Робота з контейнерами
- [ ] 3. Docker Images
- [ ] 4. Dockerfile
- [ ] 5. Volumes та Bind Mounts
- [ ] 6. Docker Networking
- [ ] 7. Docker Compose
- [ ] 8. Docker для Angular / React
- [ ] 9. Multi-stage Builds та Production
- [ ] 10. Environment Variables та конфігурація
- [ ] 11. Debugging
- [ ] 12. Security та Best Practices
- [ ] 13. Docker Hub та публікація Images
- [ ] 14. CI/CD та AWS

---

## Етап 1. Основи Docker (уроки 1–4)

### Урок 1. Що таке Docker і навіщо він потрібен

**Теорія:** яку проблему вирішує Docker; контейнеризація; контейнер vs віртуальна машина; Docker Engine; Image та Container; як Frontend-розробник використовує Docker щодня.

**Практика:**
1. Встановити Docker Desktop і перевірити, що він працює.
2. Запустити тестовий контейнер `hello-world`.
3. Запустити Nginx у фоні з пробросом порту й відкрити його в браузері.

**Результат:** розумієш, що таке Image, Container і Docker Engine; запустив перший контейнер.

**Матеріали:** [What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) · [Docker overview](https://docs.docker.com/get-started/docker-overview/) · [Get Docker](https://docs.docker.com/get-started/get-docker/)

### Урок 2. Робота з контейнерами

**Теорія:** життєвий цикл контейнера; запуск, зупинка, перезапуск, видалення; detached та interactive режими; port mapping; змінні середовища; логи.

**Практика:**
1. Запусти два Nginx-контейнери одночасно на різних портах (8080 і 8081).
2. Зайди всередину кожного й знайди HTML-файл, який віддає Nginx.
3. Зміни його, щоб контейнери показували «Hello from container 1» і «Hello from container 2».
4. Перевір у браузері, подивись логи, потім зупини й видали обидва контейнери.

**Результат:** вмієш керувати контейнерами й розумієш, як працюють порти.

**Матеріали:** [Publishing ports](https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/) · [Overriding container defaults](https://docs.docker.com/get-started/docker-concepts/running-containers/overriding-container-defaults/)

### Урок 3. Docker Images

**Теорія:** що таке Image; Docker Hub; шари (layers); теги та версії; різниця між Image і Container.

**Практика:**
1. Знайди офіційні образи Node.js та Nginx на Docker Hub.
2. Завантаж Node.js 22, подивись його розмір та історію шарів.
3. Запусти інтерактивний контейнер Node.js і перевір версії node та npm.
4. Порівняй образи `node:22` та `node:22-alpine`: розмір, вміст, для чого кожен.

**Результат:** розумієш, звідки беруться образи, як вони зберігаються та чим відрізняються.

**Матеріали:** [What is an image?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/) · [Understanding image layers](https://docs.docker.com/get-started/docker-concepts/building-images/understanding-image-layers/)

### Урок 4. Власний образ: Dockerfile ⭐

**Теорія:** що таке Dockerfile; інструкції FROM, WORKDIR, COPY, RUN, CMD, EXPOSE; build context; `.dockerignore`; різниця між RUN та CMD.

**Практика:**
1. Створи мінімальний Node.js HTTP-сервер, що відповідає «Hello from Docker!» на порту 3000.
2. Напиши для нього Dockerfile на базі `node:22-alpine`.
3. Збери образ, запусти контейнер, перевір у браузері.
4. Зміни текст відповіді, перезбери й подивись, які шари Docker узяв з кешу.
5. Додай `.dockerignore` (щонайменше `node_modules`).

**Результат:** самостійно створив Docker-образ для Node.js-застосунку.

**Матеріали:** [Writing a Dockerfile](https://docs.docker.com/get-started/docker-concepts/building-images/writing-a-dockerfile/) · [Using the build cache](https://docs.docker.com/get-started/docker-concepts/building-images/using-the-build-cache/)

## Етап 2. Дані та мережа (уроки 5–7)

### Урок 5. Volumes та Bind Mounts

**Теорія:** чому дані контейнера зникають; Volume; Bind Mount; різниця між ними; де Docker зберігає дані.

**Практика:**
1. Запусти PostgreSQL 17 без тому, створи таблицю й додай кілька записів.
2. Видали контейнер, створи заново й переконайся, що дані зникли.
3. Повтори з іменованим Volume: видали й перестворюй контейнер, дані мають залишитися.

**Результат:** розумієш, як зберігати дані незалежно від життєвого циклу контейнера.

**Матеріали:** [Persisting container data](https://docs.docker.com/get-started/docker-concepts/running-containers/persisting-container-data/) · [Sharing local files](https://docs.docker.com/get-started/docker-concepts/running-containers/sharing-local-files/) · [Volumes](https://docs.docker.com/engine/storage/volumes/)

### Урок 6. Docker Networking

**Теорія:** як контейнери спілкуються; bridge network; DNS у мережі Docker; чому `localhost` у контейнері — не твій комп'ютер.

**Практика:**
1. Створи власну мережу `app-network`.
2. Запусти в ній PostgreSQL з іменем `database`.
3. Запусти в тій самій мережі контейнер з Node.js і підключись до бази за hostname `database`.
4. Перевір, що з'єднання працює, і поясни, чому без спільної мережі воно не працювало б.

**Результат:** розумієш, як Backend звертається до Database в іншому контейнері.

**Матеріали:** [Networking overview](https://docs.docker.com/engine/network/) · [Multi-container applications](https://docs.docker.com/get-started/docker-concepts/running-containers/multi-container-applications/)

### Урок 7. Docker Compose ⭐

**Теорія:** що таке Compose і `compose.yaml`; services; залежності між сервісами; змінні середовища; запуск і зупинка всього однією командою.

**Практика:**
1. Опиши в `compose.yaml` два сервіси: `backend` (Node.js) і `database` (PostgreSQL з іменованим томом).
2. Напиши Backend, який підключається до PostgreSQL.
3. Підніми все однією командою, перевір зв'язок Backend → Database, подивись логи.
4. Зупини проєкт і переконайся, що том із даними зберігся.

**Результат:** вмієш піднімати систему з кількох сервісів однією командою.

**Матеріали:** [What is Docker Compose?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-docker-compose/) · [Compose quickstart](https://docs.docker.com/compose/gettingstarted/)

## Етап 3. Docker для Frontend-розробника (уроки 8–10)

### Урок 8. Angular у Docker (development)

**Теорія:** як контейнеризувати Angular; Node.js у контейнері; dev-режим; bind mount для live reload; навіщо Node.js не ставити прямо на сервер.

**Практика:**
1. Створи Angular-застосунок для Task Manager у `frontend/`.
2. Напиши dev-Dockerfile, який запускає dev-сервер на порту 4200 (зверни увагу на host `0.0.0.0`).
3. Запусти з bind mount коду, але так, щоб `node_modules` залишались з образу.
4. Зміни компонент і переконайся, що браузер оновився сам.

**Результат:** Angular працює в Docker у dev-режимі з автооновленням.

**Матеріали:** [Angular language-specific guide](https://docs.docker.com/guides/angular/)

### Урок 9. Multi-stage Builds та Production ⭐

**Теорія:** чому dev-образ не для production; multi-stage build; як працює Nginx; як віддавати Angular build через Nginx; чому в production-образі не потрібен Node.js.

**Практика:**
1. Напиши production-Dockerfile з двома стадіями: збірка на Node.js → статичні файли в Nginx.
2. Знайди правильний шлях до результату збірки у своєму проєкті.
3. Збери, запусти, перевір у браузері.
4. Порівняй розміри dev- і prod-образів; перевір, що Node.js у фінальному образі немає.

**Результат:** вмієш збирати оптимізований production-образ для Angular.

**Матеріали:** [Multi-stage builds](https://docs.docker.com/get-started/docker-concepts/building-images/multi-stage-builds/) · [Multi-stage builds (manual)](https://docs.docker.com/build/building/multi-stage/)

### Урок 10. Environment Variables та конфігурація

**Теорія:** змінні середовища; ENV vs ARG; `.env`-файли; як зберігати секрети; чому паролі не можна класти в Dockerfile.

**Практика:**
1. Зроби так, щоб Backend брав порт і адресу бази зі змінних середовища.
2. Передай їх через Compose, а значення винеси в `.env`.
3. Зміни порт через `.env`, перезапусти й перевір.
4. Додай `.env` у `.gitignore`, а в репозиторій поклади `.env.example`.

**Результат:** вмієш конфігурувати застосунок для різних середовищ без зміни коду.

**Матеріали:** [Environment variables in Compose](https://docs.docker.com/compose/how-tos/environment-variables/)

## Етап 4. Production і реальні сценарії (уроки 11–14)

### Урок 11. Debugging

**Теорія:** як діагностувати проблеми; логи; стан контейнера; healthcheck; перевірка мережевих з'єднань; що робити, коли контейнер постійно перезапускається.

**Практика:** навмисно зламай Task Manager і знайди причину кожної поломки лише через логи, `inspect` та список контейнерів:
1. Неправильний пароль PostgreSQL.
2. Зупинена база під час роботи Backend.
3. Неправильний порт.
4. Backend не може знайти Database за hostname.

Потім додай healthcheck для бази й зроби так, щоб Backend чекав на «здорову» базу.

**Результат:** вмієш самостійно діагностувати проблеми в Docker.

**Матеріали:** [Control startup order in Compose](https://docs.docker.com/compose/how-tos/startup-order/)

### Урок 12. Security та Best Practices

**Теорія:** чому не запускати від root; інструкція USER; `.dockerignore`; чому секрети не можна зберігати в образі; сканування вразливостей; конкретні версії замість `latest`.

**Практика:**
1. Переведи Backend-образ на запуск від не-root користувача.
2. Додай `.dockerignore` і переконайся, що `.env` не потрапляє в образ.
3. Проскануй образ через Docker Scout і розібрати його рекомендації.

**Результат:** вмієш створювати безпечніші образи.

**Матеріали:** [Building best practices](https://docs.docker.com/build/building/best-practices/) · [Docker Scout](https://docs.docker.com/scout/)

### Урок 13. Docker Hub та публікація образів

**Теорія:** що таке registry; Docker Hub; теги; завантаження образів; як інший розробник запустить твій застосунок.

**Практика:**
1. Створи безкоштовний акаунт Docker Hub і авторизуйся.
2. Познач свій production-образ тегом з версією і завантаж його.
3. Видали локальний образ, завантаж з Docker Hub заново й запусти.

**Результат:** вмієш ділитися образами з іншими.

**Матеріали:** [What is a registry?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-registry/) · [Build, tag, and publish an image](https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/)

### Урок 14. CI/CD та AWS

**Теорія:** що відбувається після `git push`; збирання образів у GitHub Actions; автоматичні тести; публікація в registry; AWS ECR; як Docker використовується в ECS.

**Практика:**
1. Створи GitHub Actions workflow: push → тести → збірка образу → публікація в Docker Hub.
2. Додай кешування збірки й теги за версією/коміт-хешем.
3. За бажанням: заміни Docker Hub на AWS ECR.

**Результат:** розумієш повний цикл від коду до готового для деплою образу.

**Матеріали:** [GitHub Actions with Docker](https://docs.docker.com/build/ci/github-actions/) · [Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)

---

## Фінальний проєкт: Task Manager у Docker

Цільова структура репозиторію:

```
task-manager/
├── frontend/        # Angular + Dockerfile
├── backend/         # Node.js API + Dockerfile
├── nginx/           # default.conf
├── compose.yaml
├── .env.example
├── .dockerignore
└── README.md
```

Вимоги:

- [ ] Angular Frontend працює в окремому контейнері.
- [ ] Node.js Backend працює в окремому контейнері.
- [ ] PostgreSQL працює в окремому контейнері.
- [ ] Nginx віддає Frontend і проксує API-запити.
- [ ] Дані PostgreSQL зберігаються після перезапуску.
- [ ] Усі сервіси запускаються через `docker compose up`.
- [ ] Є окремі Development та Production конфігурації.
- [ ] Образи оптимізовані за допомогою multi-stage builds.
- [ ] Образи опубліковані в Docker Hub.
- [ ] GitHub Actions автоматично збирає образи та запускає тести.

## Безкоштовні курси для підтримки

1. **[Docker Get Started](https://docs.docker.com/get-started/)** — офіційний шлях від першого контейнера до Compose. Основний матеріал.
2. **[Docker 101 Tutorial](https://www.docker.com/101-tutorial/)** — короткий інтерактивний курс для закріплення бази.
3. **[Play with Docker](https://labs.play-with-docker.com/)** — Docker у браузері, якщо треба поекспериментувати без встановлення.

## Як проходити уроки

- 20–30 хв теорії → 30–40 хв практики → 10–15 хв експериментів (зламати, виправити, перевірити).
- Після кожного уроку в Git має залишитись результат і короткий конспект.
- Не переходь далі, поки не можеш пояснити тему своїми словами.

## Рекомендації

- **Пиши команди руками, а не копіюй.** Через тиждень пальці пам'ятатимуть `docker ps`, `logs`, `exec`.
- **Ламай навмисно.** Найкраще розуміння приходить, коли ти бачиш помилку й шукаєш причину сам.
- **Слідкуй за розміром образів.** Після кожного уроку дивись `docker images` і `docker system df`; час від часу прибирай непотрібне через `docker system prune`.
- **Завжди вказуй версії образів** (`node:22-alpine`, `postgres:17`), а не `latest`, вже з перших уроків.
- **Порядок у Dockerfile важливий для кешу:** спершу те, що змінюється рідко (залежності), потім код.
- **Kubernetes — пізніше.** Спершу впевнено Docker, Dockerfile, Compose, Volumes і Networking. Цього вже достатньо для щоденної роботи Frontend-розробника.
