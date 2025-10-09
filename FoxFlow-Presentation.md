# Fox Team. FoxFlow - Task Management Angular Application, 2025.

## [Ievgeniia Abdulina](https://github.com/ievgeniiaabdulina)

> Role: Team Lead

<details>

<summary> Completed tasks </summary>

0. Set up GitHub Projects, task distribution, and documentation.
  - Разработка проекта проводилась по технике Scrum
  - Задачи были разбиты на спринты, всего 3 спринта.
  - Каждый день проводили Дейли митинг, определяли приоритет и эстимейты задач. 
  - Обсуждали возникшие трудности и проблемы в разработке.

  - Качество кода мы улучшали благодаря повсеместным комментариям нашего ментора Алексея к каждому Пул Реквесты. Так же мы проверяли код друг у друга.

1. FOXFLOW-1-01: Development Environment Configuration.
    * Set up Angular project
    * Configure TypeScript
    * Configure ESLint
    * Configure Prettier
    * Configure Husky
    * Configure Lint-Staged
2. FOXFLOW-1-02: Development Scripts.
3. FOXFLOW-1-03: Comprehensive README.
4. FOXFLOW-2-01: Authentication Service.
    * Configure OAuth Firebase Authentication.
    * Login & Registration page
    * Complex form with custom validators
    * Implement error handling
    * Handle user authentication (Firebase authentication state observer)
5. FOXFLOW-2-02: Redirection.
    * AuthGuard & IsLoggedGuard.
    * Notification Service.
6. FOXFLOW-3-01: Project service
    * Set up Firebase Projects Collection
    * Methods get, create, update, and delete the project.
7. FOXFLOW-3-05: Project view Header.
8. FOXFLOW-3-10: Drag-and-drop-task.
9. FOXFLOW-3-11: Save Users to Firebase Collection after registration.
10. FOXFLOW-3-22: Firebase documentation.
11. FOXFLOW-3-24: Angular animations.
12. FOXFLOW-3-25: Task Progress with angular animation.
13. FOXFLOW-3-26: Fix Dark Theme with custom colors.

</details>

---

## [Ina Flaryanovich-Kukharava](https://github.com/inafk)
> Role: Developer

<details>

<summary> Completed tasks </summary>

1. FOXFLOW-1-05: App Hosting Firebase
    * Configure Firebase Hosting.
    * Deployment application.
2. FOXFLOW-1-06: Internationalization [PL|EN]
    * `ngx-translate` — Angular Translation Library.
3. FOXFLOW-2-03: Main Page Header
    * Header for unauthorized users.
    * Centralized Navigation.
    * Routing between `login`, `registration`, and `main` pages.
    * Implement a 404 (Not Found) page.
    * Theme switcher.
    * Language switcher.

4. FOXFLOW-3-04: Home Page Implementation 
    * Header for authorized users. 
    * Sidebar with projects list.
5. FOXFLOW-3-17: Unit Testing services.

</details>

--- 

## [Olga Rekun](https://github.com/rekunolya)

> Role: Developer


<details>

<summary> Completed tasks </summary>

1. FOXFLOW-1-04: Firebase project
    * Configure Firebase [Firebase Console].
    * Add Firebase to the application.
2. FOXFLOW-2-04: Main Page content
    * Application Title, Description, Main Goals.
    * Team Members, role in project, GitHub links.
3. FOXFLOW-3-02: Task Service
    * HTTP requests, Firebase connection (Realtime Firebase Database)
    * Methods to create, edit, and delete tasks.
4. FOXFLOW-3-07: Kanban board
    * Tasks column (todo, in-progress, done)
    * Tasks list (cads)
    * "Add task" component.
5. FOXFLOW-3-08: Task details component.
6. FOXFLOW-3-12: Add assigned users to the task.
7. FOXFLOW-3-14: Unit Testing Task component.
8. FOXFLOW-3-16: Refactor task component.

</details>

---
## Application Description 

**FoxFlow** is an intuitive task management application designed to streamline your workflow and enhance productivity. 

Easy collaboration with team members, setting deadlines, and tracking progress in real-time make **FoxFlow** a great tool for individuals and teams looking to optimize task management.

<details>

<summary> Description RU </summary>

FoxFlow — это интуитивно понятное приложение для управления задачами, разработанное для оптимизации рабочего процесса и повышения производительности.

Удобное взаимодействие с участниками команды, установка сроков и отслеживание прогресса в режиме реального времени делает приложение отличным инструментом для отдельных лиц и команд, стремящихся оптимизировать управление задачами.

</details>

---

## Built With

- Angular CLI: 20.2.1
- Node: 24.7.0
- Package Manager: npm 10.9.2

FoxFlow is built using a modern tech stack that includes:

- ✅ Angular - Frontend framework for building the UI.
- ✅ TypeScript - Programming language for Angular development.
- ✅ Firebase - Backend services including Firestore for database, Authentication, and Hosting.
- ✅ OAuth - Secure authentication for user login.
- ✅ RxJS - For reactive programming in Angular.
- ✅ SCSS - stylesheets using the Angular CLI.
- ✅ Angular Material - For responsive UI design.
- ✅ Google Fonts & Icons & custom icons.
- ✅ ESLint, Prettier, Husky, Lint-Staged - Clear coding guidelines for a clean and consistent codebase.
- ✅ Testing Jasmine/Karma - unit tests for core logic.
- ✅ `ngx-translate` — Angular Translation Library.

## Roadmap

<details>

<summary> Note: </summary>

- В сжатые сроки мы реализовали основной функционал приложения. 
- Остальные пункты будут использоваться для дальнейшего масштабирования функционала аппликации.

</details>

| Done | Feature                                    | Description                                                                                                               |
|------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------| 
| ✅    | User Authentication                        | Implement OAuth for secure login and user management. Google, GitHub (OAuth)                                              |
| 📊   | **Boards:**                                |
| ✅    | Kanban Board                               | Track work in a Kanban view.                                                                                              |
| 🔲   | List Board                                 | Organize tasks in a powerful table.                                                                                       |
| 🔲   | Analytics Dashboard                        | Generate real-time reports with customizable charts. (Use Signals & Reactivity)                                           |
| 🎯   | **Actions:**                               |
| ✅    | Task Creation and Assignment               | Users can create tasks, assign them to team members, and set deadlines.                                                   |
| 🔲   | Subtasks                                   | Allow users to break down tasks into smaller, manageable subtasks.                                                        |
| 🔲   | Search and Filter                          | Enable users to search and filter tasks based on various criteria.                                                        |
| 🔲   | Sort                                       | Enable users to sort tasks by Due date or Assignee members.                                                               |
| 🚀   | **Collaboration features:**                |
| ✅    | Task Tracking                              | Monitor task progress and status updates.                                                                                 |
| 🔲   | Collaboration Tools                        | Allow users to comment on tasks and share files.                                                                          |
| 🔲   | Labels and Tags                            | Organize tasks with customizable labels and tags.                                                                         |   |
| 🎨   | **Visual implementation:**                 |
| ✅    | Dark Mode                                  | Offer a dark mode option for customizing the user interface.                                                              |
| ✅    | Mobile Responsiveness                      | Ensure the application is usable on mobile devices.                                                                       |
| ✅    | Angular animations                         | That improve UX.                                                                                                          |
| ✅    | Good empty/error states | Show user-friendly messages and view without content.                                                                     |
| 🌐   |                                            |
| ✅    | Internationalization                       | Two languages using `ngx-translate` (EN, PL).                                                                        |
| 💻   | **User Experience Enhancements:**          |
| ✅    | Drag-and-Drop Interface                    | Implement a user-friendly drag-and-drop interface for task management.    
| ✅    | Tooltips                                   | Provide brief, contextual information about a UI element for better accessibility.                                             |                                                
| 🔲    | Keyboard Shortcuts                         | Provide keyboard shortcuts for common actions to improve efficiency.                                                      |
| 🔲   | Mark task Complete                         | Show success notification or animated image.                                                                              |

---


## Project structure

<details>

<summary> Note: </summary>

- Архитектура приложения основывается на подходе `Feature Oriented`.

- В процессе разработки возникали вопросы с архитектурой приложения. По мере роста количества компонентов, было сложно скомпоновать из вместе.

- Мы учли свои ошибки на будущее)

</details>

```
src/
├── app/
│   ├── core/
│   │   ├── services/                      # Application business logic
│   │   ├── guards/
│   │   │   ├── auth-guard.ts              # Protects routes based on authentication
|   |   |   |── is-logged-guard.ts
│   ├── auth/
│   │   ├── components/
│   │   │   ├── login/
│   │   │   │   ├── login.ts               # Login page component
│   │   │   ├── register/
│   │   │   │   ├── register.ts            # Registration page component
│   │   ├── services/
│   │   │   ├── auth-service.ts            # Handles authentication logic
│   │   │   ├── users-service.ts           
│   │   │   ├── firebase-structure-and-services.md  # Firebase documentation        
│   ├── features/
│   │   ├── components/
│   │   │   ├── task-list/
│   │   │   │   ├── task-list.ts           # Displays list of tasks
│   │   │   ├── task-detail/
│   │   │   │   ├── task-detail.ts         # Shows details of a selected task
│   │   │   ├── home-page/
│   │   │   │   ├── home-page.ts           # Page for authorized user
│   │   │   ├── kanban-board/
│   │   │   │   ├── kanban-board.ts        # Kanban Board view page
│   │   │   ├── main/
│   │   │   │   ├── main.ts                # Page for unauthorized user
│   │   │   ├── project-page/
│   │   │   │   ├── project-page.ts        # Page with current project data
│   │   ├── services/
│   │   │   ├── projects-firebase-service.ts    # Manages project-related API calls
│   │   │   ├── project-service.ts
│   │   │   ├── owners-service.ts
│   ├── services/
│   │   │   ├── firebase-service.ts         # Manages task-related API calls
│   │   │   ├── language.ts                 # Manages translation
│   ├── shared/
│   │   ├── interfaces/
│   │   ├── directives/
│   │   ├── pipes/
│   │   ├── types/
│   │   ├── enums/
│   │   ├── utils/                         # Simple functions
│   │   ├── components/
│   │   │   ├── header.ts                  # Application header component
│   │   │   ├── footer.ts                  # Application footer component
│   │   │   ├── divider
│   │   │   ├── sidebar
│   │   │   ├── project-owner
│   │   ├── style/
│   │   │   ├── abstract/
|   │   │   │   ├── _constant.scss        
|   │   │   │   ├── _mixins.scss
|   │   │   │   ├── _placeholders.scss
│   ├── app.routes.ts                      # Defines application routes
│   ├── app.ts                             # Root component
├── assets/                                # Static assets (images, styles, etc.)
├── environments/                          # Environment-specific configurations
│   ├── environment.ts                     # Production environment settings
│   ├── environment.development.ts         # Development environment settings
└── index.html                             # Main HTML file
```

---

## Architecture diagram

<img width="1011" height="auto" alt="architecture-diagram" src="https://github.com/user-attachments/assets/33b220ae-3497-4d90-ac2a-e8bccaa929d8" />


---

## Screenshots

<details>

<summary> Main Page </summary>

<img width="960" height="auto" alt="main-page" src="https://github.com/user-attachments/assets/cd75e270-c3f3-4f69-95ff-2b9b6f208f6a" />

</details>

<details>

<summary> Page Not Found (404) </summary>

<img width="960" height="auto" alt="page-not-found" src="https://github.com/user-attachments/assets/04577046-267e-4d1e-a812-dc4965e93c4f" />

</details>

<details>

<summary> Log in Page </summary>

<img width="960" height="auto" alt="log-in-page" src="https://github.com/user-attachments/assets/d1eda4ee-c018-4554-9588-0825c0004fcd" />

</details>

<details>

<summary> Sign up Page </summary>

<img width="960" height="auto" alt="sign-up-page" src="https://github.com/user-attachments/assets/21c28417-432f-409e-a54f-2333edabc541" />

</details>

<details>

<summary> Home Page with projects </summary>

<img width="960" height="auto" alt="home-page" src="https://github.com/user-attachments/assets/23a43c5c-3839-4820-814f-3d697500999b" />

<img width="1079" height="auto" alt="afternoon" src="https://github.com/user-attachments/assets/cec922a7-74ed-4b75-b9e6-c22b1b9ea136" />

<img width="1080" height="auto" alt="afternoon-pl" src="https://github.com/user-attachments/assets/7dfdffaf-bd04-4c2b-9a28-c0c616484fbe" />

</details>

<details>

<summary> Kanban Board Page </summary>

<img width="1080" height="auto" alt="kanban-page-progress" src="https://github.com/user-attachments/assets/89b9d5b0-4caa-4048-b23b-3330bd6beaaf" />

<img width="1080" height="auto" alt="kanban-page-progress-dark" src="https://github.com/user-attachments/assets/ddbd9a06-eacc-4d43-beb0-3bf86174b524" />

</details>

<details>

<summary> Task Details </summary>

<img width="960" height="auto" alt="task-deteils" src="https://github.com/user-attachments/assets/97a36f91-12bf-44ef-bb63-48b8f6885a50" />

</details>

---

## Test coverage

<details>

<summary> Note: </summary>

- Для тестирования приложения использовали Jasmine & Karma.
  - Были протестированы компоненты и сервисы. 
  - Для тестирования компонентов использующие сервисы создавались `mock services`.

</details>

<img width="1882" height="auto" alt="image" src="https://github.com/user-attachments/assets/2ae75efe-9615-4114-9b58-504106452815" />
<img width="1877" height="auto" alt="image" src="https://github.com/user-attachments/assets/04b68f5f-eff1-403c-a896-aa756bbb940a" />

---

<details>

<summary> Демонстрация функционала </summary>

1. [Main page] Главная страница
    - Краткое описание проекта
    - Основные функции аппликации
    - Участники разработки
    - Информацио о курсе и RS School 

2. [Header] В шапке приложения имеется:
    - Переключатель языка
    - Переключатель светлой & тёмной темы приложения
    - Всплывающие подсказки с информацией о элементе помогают пользователю понять его назначение.
    - Если пользователь имеет аккаунт, можно перейти на страницу логина.
    - Если аккаунта нет, пользователь может перейти на страницу регистрации в шапке страницы и в секции описания проекта.

3. [Login page] Пользователь может войти в систему используя аккаунты Google или GitHub, либо емаил & пароль.

4. [Register page] Пользователь может зарегистрироваться с помощью аккаунта Google или GitHub, либо использовать имя, емаил и пароль.
    - Все поля ввода является обязательными.
    - Поле ввода имени имеет валидацию на минимальное количество символов.
    - Поле ввода емаила имеет валидацию правильного формата.
    - Поле ввода пароля имеет кастомную валидацию.

5. [Home page] Домашняя страница включает в себя отображение
    - шапки профиля с иконой пользователя и кнопкой "выйти"
    - если у пользователя нет Аватарки, подставляем дефолтную иконку "user".
    - "Выход" из приложения направляет пользователя на главную страницу.

6. Секция "Приветствия пользователя" показывает сегодняшнюю дату и приветствие.
    - Фраза приветствия меняется в зависимости от времени суток, также имеет перевод на польский язык.
    - Здесь же мы можем создать новый проект (В проекте, где ещё не созданы задачи, отображается соответствующий текст)
    - Ниже отображается список созданных проектов

7. [Sidebar]
    - С левой стороны находится `Sidebar` для удобного переключения между проектами
    - Кнопка "Home" направляет пользователя на домашнюю страницу 
    - "<" Кнопка скрывает Sidebar
    - ">" а также раскрывает его 
    - Sidebar скрывается когда ширина экрана меньше 600рх

8. [Project page] Страница проекта содержит
    - Хедер проекта: Имя проекта, имя владельца проекта, кнопки действия.
    - Три секции задач: новые задачи, в процессе и выполненные задачи.
    - Список задач.

9. [Project Header] 
    - Отредактировать имя проекта или удалить его может только пользователь создавший его.
    - Для других пользователей кнопки действия заблокированы.

10. [Kanban board]
    - Создать задачу
    - Задачи в колонках отображаются по дате создания задачи.
    - На карточке задачи отображается:
      - Заголовок задачи
      - Иконка статуса
      - Статус задачи выделен иконкой соответствующего цвета
      - Иконка "user" - заглушка, если нет назначенного аользователя.
      - В ином случае, Иконка добавленного юзера
      - Если добавлено несколько пользователей, отображается иконка и + количество юзеров, при наведении раскрывается список пользователей.
      - Иконка календаря, если дедлайн не назначен 
      - В ином случае, Дата дедлайна
      - Если до окончания выполнения задачи меньше 2 дней, текст выделен красным цветом.
      - Если задача выполнена, отображается соответствующая иконка зелёного цвета.
      
11. [Task Details]

      - Редактирование заголовка
      - данные сохраняются в реальном времени
      - Назначить пользователей
      - Назначить дату
      - выбрать статус
      - добавить описание
      - сохранить задачу
      - Удалить задачу

12. Смена статуса задачи
      - детальное описание
      - Drag and Drop 
      - При смене статуса задачи, соответственно меняется "task progress bar"

13. Респонсив аппликации.


14. Основные сложности:

- На старте финального проекта мы представили каким хотим видеть наш проект, затем разбили его на задачи (Roadmap). В силу крайне сжатых сроков на выполнение, мы выделили только самые необходимые функции, разбили на подзадачи и начали разработку. 
Было сложно определить приоритеты выполнения задач.

- Возникали проблемы с отображением контента. С решением данного вопроса нам очень помог наш ментор Алексей, он провел для нас специально лекцию с примерами кода. 

</details>
