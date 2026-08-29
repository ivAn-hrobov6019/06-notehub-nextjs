# 06-notehub-nextjs

Рефакторинг NoteHub (з попереднього ДЗ 05-notehub) на **Next.js (App Router)**
з підтримкою SSR/CSR, багатосторінковою структурою та TanStack Query.

## Маршрути

- `/` — головна сторінка із загальною інформацією про застосунок.
- `/notes` — список нотаток (SSR-компонент з prefetch + гідратацією,
  клієнтська логіка в `Notes.client.tsx`): пошук із дебаунсом, пагінація
  (`react-paginate`), створення нотатки через модалку з формою Formik + Yup,
  видалення нотатки.
- `/notes/[id]` — деталі однієї нотатки (SSR-компонент з prefetch +
  гідратацією, клієнтська логіка в `NoteDetails.client.tsx`).

## Структура проєкту

```
app/                     # маршрути (App Router)
  layout.tsx             # спільний Header/Footer/TanStackProvider
  page.tsx                # головна сторінка
  loading.tsx             # спільний loading-стан для всіх маршрутів
  notes/
    page.tsx              # SSR + prefetch списку нотаток
    Notes.client.tsx       # клієнтська логіка (useQuery, пошук, пагінація, форма)
    error.tsx               # обробка помилок для /notes
    [id]/
      page.tsx              # SSR + prefetch деталей нотатки
      NoteDetails.client.tsx # клієнтська логіка деталей нотатки
      error.tsx               # обробка помилок для /notes/[id]
components/              # компоненти, не привʼязані до маршруту
  Header/, Footer/, TanStackProvider/
  NoteList/, NoteForm/, Modal/, SearchBox/, Pagination/
lib/
  api.ts                  # усі HTTP-запити (axios) до notehub-public API
types/
  note.ts                 # спільні типи Note, NoteTag, і т.д.
```

## Встановлення

```bash
npm install
```

Створіть файл `.env.local` за зразком `.env.local.example` і впишіть свій токен:

```
NEXT_PUBLIC_NOTEHUB_TOKEN=ваш_токен
```

Запуск у режимі розробки:

```bash
npm run dev
```

Проєкт буде доступний на `http://localhost:3000`.

## Стилі

Готові CSS-класи в `.module.css` файлах — базова робоча верстка. Якщо
завдання вимагає використання конкретних стилів курсу, скопіюйте їх із
репозиторію `https://github.com/goitacademy/react-notehub-styles/tree/hw-06`
у відповідні `*.module.css` файли компонентів і сторінок (назви класів уже
узгоджені з розміткою, вказаною в ТЗ, тож заміна стилів не повинна ламати
JSX).

## Деплой

Задеплойте на Vercel і не забудьте додати змінну середовища
`NEXT_PUBLIC_NOTEHUB_TOKEN` у налаштуваннях проєкту на Vercel.
