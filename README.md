# RUTYN AI Mobile

Стартовый проект Android-приложения RUTYN AI: Flutter-клиент + FastAPI backend.

## Что уже есть
- Чёрно-жёлтый интерфейс RUTYN AI.
- Экран чата-заготовка.
- Экран настроек и статуса лимита.
- Backend API с регистрацией устройства, входом администратора/создателя и дневными лимитами генерации.
- Лимиты: пользователь — 10 изображений/день, администратор — 50/день, создатель — без лимита.

## Важно
Это исходный проект, а не готовый APK. Генерация изображений и ответы ИИ пока требуют подключения API-провайдера. Не вставляй секретные ключи в приложение или GitHub — только в `.env` на сервере.

## Сборка APK на Windows
1. Установи Flutter SDK и Android Studio.
2. Распакуй архив.
3. Открой папку `mobile` в Android Studio (или терминале).
4. Выполни:
   ```bash
   flutter pub get
   flutter build apk --release
   ```
5. APK появится здесь:
   `mobile/build/app/outputs/flutter-apk/app-release.apk`

Если Android-проект не создан, в папке `mobile` сначала выполни:
   ```bash
   flutter create . --platforms=android
   ```
Затем повтори `flutter pub get` и `flutter build apk --release`.

## Backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload
```
