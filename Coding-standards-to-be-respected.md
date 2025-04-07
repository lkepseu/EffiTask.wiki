### 1. Naming conventions
- **Variables**: Use a consistent naming style, such as **camelCase** for variables and **PascalCase** for classes and components.
- **Constants**: Constants should be written in **UPPER_SNAKE_CASE**.
- **Files**: File names must correspond to the name of the main module or function, in **kebab-case**.

Example:
- `userController.js`
- user-profile.vue`

### 2. Code organization and structure
- Follow a logical, modular structure. Organize files and folders by specific functionalities or domains (e.g. `services/`, `models/`, `controllers/`, etc.).

### 3. Error handling
- Explicit error handling**: Use `try-catch` blocks to handle errors, especially for asynchronous operations and network calls.
- Error logging with Winston**: Use **Winston** to centralize and log errors in your application. This enables efficient log management to detect problems and perform rapid diagnostics.
*** Translated with www.DeepL.com/Translator (free version) ***

