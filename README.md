TG Mini-Shop (простая версия)

Запуск серверной части:

1) Перейти в папку `server`
2) Скопировать `.env.example` в `.env` и заполнить необходимые переменные:
   - `YK_SHOP_ID` - идентификатор магазина из личного кабинета ЮKassa
   - `YK_SECRET_KEY` - секретный ключ из личного кабинета ЮKassa
   - Другие настройки можно оставить по умолчанию
3) Установить зависимости и запустить:

```bash
cd server
npm install
npm run dev
```

Эндпоинты:
- `GET /api/products` - получить список товаров
- `GET /api/products/:id` - получить товар по ID
- `GET /api/cart` (заголовок `x-user-id` для изоляции) - получить корзину
- `POST /api/cart` { productId, qty } - добавить товар в корзину
- `DELETE /api/cart/:productId` - удалить товар из корзины
- `POST /api/orders` - создать заказ
- `POST /api/payments/yookassa` - создать платеж через ЮKassa
- `GET /api/payments/status/:paymentId` - проверить статус платежа
- `POST /api/payments/webhook` - webhook для уведомлений от ЮKassa
- `GET /api/health` - проверка статуса сервера

Далее будет добавлен фронтенд (Vite React, JS) c карточками 4:5 и плейсхолдерами изображений «как у Золотого Яблока».

## Настройка ЮKassa

1. **Получение учетных данных:**
   - Зарегистрируйтесь в [ЮKassa](https://yookassa.ru/)
   - В личном кабинете перейдите в раздел "Интеграция" → "Ключи API"
   - Скопируйте `shopId` (идентификатор магазина) и создайте `Секретный ключ`

2. **Тестовое окружение:**
   - Для тестирования используйте тестовый магазин
   - Тестовый секретный ключ начинается с `test_`
   - Тестовые карты: [документация](https://yookassa.ru/developers/payments/testing/test-bank-card)

3. **Настройка webhook (опционально):**
   - В личном кабинете ЮKassa укажите URL: `https://ваш-домен.com/api/payments/webhook`
   - Это позволит получать уведомления об изменении статуса платежей

## Deployment

This project consists of two parts: a client (frontend) and a server (backend).

### Frontend (Client)

The frontend is a React application built with Vite. It can be deployed as a static site to GitHub Pages.

1.  **Push to GitHub:** Push your code to a GitHub repository.
2.  **Automatic Deployment:** A GitHub Actions workflow is included (`.github/workflows/deploy-pages.yml`) that will automatically build and deploy the client to GitHub Pages when you push to the `main` or `master` branch.
3.  **Configure API URL:** The deployed client needs to know the URL of your deployed backend.
    *   Go to your GitHub repository's `Settings` > `Secrets and variables` > `Actions`.
    *   Click `New repository secret`.
    *   Create a secret named `VITE_API_URL` and set its value to the URL of your deployed server (e.g., `https://your-server-app.onrender.com`).
4.  **Enable GitHub Pages:**
    *   In your repository settings, go to the `Pages` section.
    *   For the `Source`, select `Deploy from a branch`.
    *   Then switch the source to `GitHub Actions`.

After the workflow runs successfully, your site will be available at `https://<your-username>.github.io/<your-repo-name>/`.

### Backend (Server)

The backend is a Node.js Express server. It cannot be hosted on GitHub Pages and needs to be deployed to a service that supports Node.js applications, such as Render, Heroku, or Vercel.

Here are instructions for deploying to **Render** (which has a free tier):

1.  **Create a new Web Service** on Render and connect your GitHub repository.
2.  **Configuration:**
    *   **Root Directory:** `server`
    *   **Build Command:** `npm install`
    *   **Start Command:** `npm start`
    *   **Environment:** Select `Node`.
    *   A `render.yaml` file is included in the root of the project to simplify this setup. Render might detect it automatically.
3.  **Add Environment Variables:**
    *   In Render dashboard, go to your service's Environment tab and add:
        - `YK_SHOP_ID` - your YooKassa shop ID
        - `YK_SECRET_KEY` - your YooKassa secret key
        - `ORIGIN` - URL of your frontend (e.g., `https://your-username.github.io`)
        - `RETURN_URL` - URL where users return after payment (e.g., `https://your-username.github.io/your-repo-name/payment-success`)
        - `ADMIN_KEY` - secure admin key for protected endpoints
    *   Other variables like `PORT` will be set automatically by Render.
4.  **Deploy:** Click `Create Web Service`. Render will build and deploy your server.
5.  **Get the URL:** Once deployed, Render will provide you with a public URL for your server (e.g., `https://your-app-name.onrender.com`). Use this URL for the `VITE_API_URL` secret in your GitHub repository for the frontend.


