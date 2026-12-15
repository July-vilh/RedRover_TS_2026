# TypeScript. Лекция 10: setTimeout и setInterval, синхронный и асинхронный код, Promise, then/catch/finally, async/await

Конспект лекции от 19.10.2026 (2 ч 27 мин).

## Содержание

**Часть 1. Таймеры**

1. [setTimeout и clearTimeout](#1-settimeout-и-cleartimeout)
2. [setInterval и clearInterval](#2-setinterval-и-clearinterval)

**Часть 2. Асинхронность и промисы**

3. [Синхронный и асинхронный код](#3-синхронный-и-асинхронный-код)
4. [Promise: как создаётся](#4-promise-как-создаётся)
5. [Тип промиса: Promise\<T\>](#5-тип-промиса-promiset)
6. [then: получить результат](#6-then-получить-результат)
7. [Цепочка промисов](#7-цепочка-промисов)
8. [catch и finally](#8-catch-и-finally)
9. [async/await](#9-asyncawait)
10. [Реальный пример: fetch и API](#10-реальный-пример-fetch-и-api)
11. [Домашнее задание и организационное](#11-домашнее-задание-и-организационное)
12. [Шпаргалка и типичные ошибки](#12-шпаргалка-и-типичные-ошибки)

---

## 1. setTimeout и clearTimeout

**Зачем это нужно.** Иногда код нужно выполнить не сразу, а через какое-то время. `setTimeout` — встроенная функция, которая откладывает выполнение. 

### Базовый синтаксис

```ts
const timeoutId = setTimeout(() => {
  // код выполнится примерно через 2000 мс
}, 2000);

clearTimeout(timeoutId); // отменить, если код ещё не выполнился
```

- Первый аргумент — функция, которую нужно выполнить.
- Второй — задержка в миллисекундах (2000 = 2 секунды).
- `setTimeout` возвращает идентификатор таймера. Он нужен только для `clearTimeout`. Если отменять ничего не нужно, сохранять его в переменную не обязательно.

### Пример

```ts
setTimeout(() => {
  console.log("A");
  console.log("B");
}, 2000);
console.log("C");
```

Вывод:

```
C
A        ← через 2 секунды
B
```

Код идёт сверху вниз. Встретив `setTimeout`, программа не ждёт, а сразу идёт дальше и печатает `C`. Отложенная функция выполнится позже.

Отмена:

```ts
const timeoutId = setTimeout(() => {
  console.log("A");
}, 4000);
console.log("C");
clearTimeout(timeoutId);
```

Вывод: только `C`. Таймер отменили до срабатывания, и `A` не напечатается никогда.

`clearTimeout` можно вызвать в любом месте, где доступен `timeoutId`. Например, ждали ответа 10 секунд, но данные пришли через 2 — ожидание больше не нужно.


---

## 2. setInterval и clearInterval

**Зачем это нужно.** `setInterval` повторяет действие каждые N миллисекунд, как цикл, — пока его не остановят.

### Базовый синтаксис

```ts
const intervalId = setInterval(() => {
  // выполняется каждые 2000 мс
}, 2000);

clearInterval(intervalId); // остановить повторы
```

### Пример

```ts
let i = 0;
console.log("starting");
const intervalId = setInterval(() => {
  console.log(i);
  i++;
  if (i === 3) {
    clearInterval(intervalId);
  }
}, 2000);
```

Вывод:

```
starting
0        ← через 2 с
1        ← ещё через 2 с
2        ← ещё через 2 с, после этого интервал остановлен
```

Первый вызов происходит не сразу, а после первой задержки.

**Подводный камень.** Без `clearInterval` функция будет вызываться бесконечно. В Node.js программа при этом не завершится.

---

## 3. Синхронный и асинхронный код

**Синхронный код** (synchronous) — всё, что мы писали до сих пор. Строки выполняются по порядку, следующая ждёт, пока закончится предыдущая.

```ts
const name = "John";
const greeting = `Hello, my name is ${name}`;
console.log(greeting);
```

Вызов функции тоже синхронный: программа заходит в функцию, ждёт результат и только потом идёт дальше.

**Проблема.** Если функция внутри ждёт чего-то долгого — ответа API, запроса к базе данных, — вся программа стоит. Пользователь смотрит на белый экран 5, 10, 20 секунд.

**Асинхронный код** (asynchronous): долгую операцию запускают и **не ждут** её на месте. Программа идёт дальше, а результат обрабатывается позже, когда он придёт.

```
Синхронно:   Hello → my name is → [ждём 5 с] → John → дальше
Асинхронно:  Hello → my name is → (запустили) → дальше → ... → John (через 5 с)
```

В основе асинхронного программирования в JavaScript/TypeScript лежат **промисы**.

---

## 4. Promise: как создаётся

**Промис** (Promise) — объект, который представляет результат операции, ещё не завершённой. Создаётся от встроенного класса `Promise`.

Лектор подчеркнул: на курсе и на проекте мы промисы **создавать не будем** — их пишут разработчики или авторы библиотек. Мы будем их **использовать**. Создание показано, чтобы понимать, что происходит внутри.

### Базовый синтаксис

```ts
const promise = new Promise<string>((resolve, reject) => {
  // долгая операция...
  // успех:  resolve(значение)
  // ошибка: reject(причина)
});
```

- Конструктор принимает функцию — **функцию-исполнитель** (executor).
- Исполнитель получает два параметра, обе — функции:
  - первая — вызывается при успехе, обычно называется `resolve`;
  - вторая — вызывается при ошибке, обычно называется `reject`.
- Названия любые (лектор использовал `success`/`failure`, потом `resolve`/`reject`). Важен **порядок**: первый параметр всегда «успех», второй всегда «ошибка».

### Пример

```ts
const thingsAreGreat = true;

const promise = new Promise<string>((resolve, reject) => {
  setTimeout(() => {
    if (thingsAreGreat) {
      resolve("Done, success!");
    } else {
      reject(new Error("Sorry, something went wrong"));
    }
  }, 3000);
});
```

`setTimeout` здесь только **имитирует** ожидание. В реальном коде на его месте запрос к API или к базе данных («принеси все книги Пушкина»), который занимает пару секунд.

### Подводные камни и уточнения

**Уточнение: промис не «возвращает функцию».** На лекции несколько раз прозвучало «промис возвращает одну из двух функций», и из-за этой формулировки возникло много путаницы. Точнее так:

- `resolve` и `reject` — функции, которые промис **передаёт** исполнителю.
- Исполнитель **вызывает** одну из них и передаёт в неё значение.
- Результат промиса — это **значение**, переданное в `resolve` (или причина ошибки, переданная в `reject`), а не сама функция.

В примере выше результат промиса — строка `"Done, success!"`.

**Уточнение: у промиса три состояния.** Ожидание (pending) — операция идёт. Выполнен (fulfilled) — вызван `resolve`. Отклонён (rejected) — вызван `reject`. Состояние меняется **один раз**: после первого `resolve` или `reject` повторные вызовы ничего не меняют.

**Исполнитель запускается сразу.** Лектор называл это «промис self-executing». Код внутри `new Promise(...)` выполняется в момент создания, синхронно:

```ts
const p = new Promise<string>((resolve) => {
  console.log("executor runs");
  resolve("done");
});
console.log("after new Promise");
```

Вывод: `executor runs`, затем `after new Promise`.

**`reject` можно не указывать, `resolve` — нельзя.** Если ошибок быть не может, пишут только первый параметр: `new Promise<number>(resolve => ...)`. Пропустить первый и оставить только «ошибку» не получится: первый параметр — всегда успех, как его ни назови. 


**Ошибку обычно передают объектом `Error`.** Можно передать в `reject` строку, но на практике пишут `reject(new Error("текст"))`: у объекта есть `message` и стек вызовов (stack trace), с ним удобнее работать.

---

## 5. Тип промиса: Promise\<T\>

В TypeScript нужно указать, какой тип данных промис отдаст при успехе.

### Базовый синтаксис

```ts
const p1 = new Promise<string>(resolve => resolve("текст"));
const p2 = new Promise<number>(resolve => resolve(42));
const p3 = new Promise<string[]>(resolve => resolve(["a", "b"]));
```

В угловых скобках — тип значения для `resolve`. Тип ошибки не указывают: у `reject` он всегда `any`, потому что ошибка может быть любой.

### Пример ошибки компиляции

```ts
const p = new Promise<string>((resolve) => {
  resolve(5);
});
```

```
error TS2345: Argument of type 'number' is not assignable to parameter of type 'string | PromiseLike<string>'.
```

А `reject(123)` в том же `Promise<string>` компилируется без ошибок: параметр `reject` имеет тип `any`.


**Подсказка из лекции.** Наведите мышку на функцию или метод в редакторе. Если в типе возвращаемого значения есть `Promise`, — это асинхронная операция и её нужно ждать (`await`).

---

## 6. then: получить результат

**Зачем это нужно.** Сам промис только выполняет операцию. Чтобы что-то сделать с результатом, нужны методы-обработчики — лектор называл их **потребителями**: `then`, `catch`, `finally`.

`then` работает с успешным результатом.

### Базовый синтаксис

```ts
promise.then(result => {
  // result — значение, переданное в resolve
});
```

### Пример

```ts
console.log("start");
promise.then(result => console.log(result));
console.log("end");
```

Вывод:

```
start
end
Done, success!     ← через 3 секунды
```

`start` и `end` напечатались сразу: программа не стала ждать промис. Результат пришёл позже.

### Как писать колбэк

Все три варианта делают одно и то же:

```ts
// обычная функция
promise.then(function (result: string) {
  console.log(result);
});

// стрелочная — так пишут чаще всего
promise.then((result: string) => {
  console.log(result);
});

// без переменной: then сразу на new Promise
new Promise<string>(resolve => setTimeout(() => resolve("Done"), 3000))
  .then(result => console.log(result));
```

Параметр `result` называется как угодно — это обычный параметр функции. Его тип совпадает с `T` из `Promise<T>`. Внутри колбэка с результатом можно делать что угодно: `split`, `filter`, условия — как с любой строкой, числом, объектом.


---

## 7. Цепочка промисов

**Зачем это нужно.** Бывает, что асинхронные шаги должны идти строго по порядку и каждый следующий использует результат предыдущего. Пример с лекции: загрузить скрипт 1, потом 2, потом 3.

`then` сам возвращает **новый промис**. Значение, которое вернул колбэк (`return`), становится результатом этого нового промиса. Поэтому можно писать `.then(...).then(...)` — это и есть **цепочка промисов** (promise chaining).

### Базовый синтаксис

```ts
new Promise<number>(resolve => resolve(1))
  .then(a => a + 1)      // результат: 2
  .then(b => b * 10)     // результат: 20
  .then(c => console.log(c));
```

### Пример

```ts
const promise = new Promise<number>(resolve => {
  setTimeout(() => resolve(2), 2000);
});

promise
  .then(result => {
    const x = result * 2;
    console.log(x);
    return x;
  })
  .then(result => {
    const x = result * 2;
    console.log(x);
    return x;
  })
  .then(result => {
    const x = result * 2;
    console.log(x);
    return x;
  });
```

Вывод через 2 секунды: `4`, `8`, `16`.

В следующих `then` не нужно вызывать `resolve` самим: каждый `then` создаёт промис, и `return` внутри колбэка выполняет роль `resolve`.

**Подводный камень: если забыть `return`.** Следующий `then` получит `undefined`.

### Частая ошибка: `then` на одной и той же переменной

```ts
promise.then(result => { console.log(result * 2); return result * 2; });
promise.then(result => { console.log(result * 2); return result * 2; });
promise.then(result => { console.log(result * 2); return result * 2; });
```

Вывод: `4`, `4`, `4`, а не `4`, `8`, `16`.

Каждая строка обращается к **исходному** промису (тому, что в переменной `promise`), а не к результату предыдущего `then`. Промис не мутирует. Новые промисы, которые возвращает каждый `then`, никуда не сохранены. Лектор назвал это очень распространённой ошибкой.


---

## 8. catch и finally

### catch

**Зачем это нужно.** `catch` обрабатывает ошибку — то, что передано в `reject` (или выброшено через `throw` внутри `then`).

```ts
promise.catch(error => {
  // error — то, что передано в reject (тип any)
});
```

### finally

`finally` выполняется **всегда**, независимо от того, успешен промис или нет. Колбэк не получает аргументов. Используют его для уборки: закрыть соединение, освободить ресурсы, почистить временные данные, чтобы они не висели в памяти.

```ts
promise.finally(() => {
  // выполнится и при успехе, и при ошибке
});
```

### Пример: все три вместе

```ts
const num = 3;

const check = new Promise<string>((resolve, reject) => {
  setTimeout(() => {
    if (num % 2 === 0) {
      resolve(`${num} — чётное`);
    } else {
      reject(`${num} — нечётное`);
    }
  }, 2000);
});

check
  .then(result => console.log("then:", result))
  .catch(error => console.log("catch:", error))
  .finally(() => console.log("Промис завершён"));
```

Вывод при `num = 3`:

```
catch: 3 — нечётное
Промис завершён
```

При `num = 2`:

```
then: 2 — чётное
Промис завершён
```

Выполнится либо `then`, либо `catch`, никогда оба. `finally` — всегда.

Рекомендованный порядок с лекции: сначала `then`, потом `catch`, потом `finally`. `catch` и `finally` можно не писать.


**Уточнение: «порядок then и catch неважен».** Важен. `catch` ловит ошибки только **из того, что выше него** в цепочке. Поэтому `catch` ставят в конец — тогда он поймает ошибку из любого шага:

```ts
Promise.resolve(1)
  .then(() => { throw new Error("ошибка в первом then"); })
  .then(() => console.log("не выполнится"))
  .catch((e: Error) => console.log("catch в конце поймал:", e.message));
// catch в конце поймал: ошибка в первом then
```

После ошибки промежуточные `then` пропускаются, управление переходит к ближайшему `catch`. Если поставить `catch` в начало, ошибки следующих `then` он не увидит.

**`throw` внутри `then`** — работает: выброшенная ошибка отклоняет промис, который вернул `then`, и её поймает ближайший `catch` ниже по цепочке.

---

## 9. async/await

**Зачем это нужно.** Цепочки `then/catch` быстро становятся громоздкими. В 2017 году (стандарт ES2017, он же ES8) в JavaScript добавили `async/await` — более простой способ работать с теми же промисами. Код выглядит почти как синхронный.

Лектор: на проекте в 99% случаев будем использовать именно `async/await`, а не `then`.

### Базовый синтаксис

```ts
async function имяФункции() {
  try {
    const result = await какойТоПромис;
    // работаем с result
  } catch (error) {
    // обрабатываем ошибку
  } finally {
    // уборка — выполнится всегда
  }
}
```

- `async` перед функцией говорит: внутри будет асинхронная работа. Такая функция **всегда возвращает промис**.
- `await` приостанавливает выполнение **этой функции**, пока промис не завершится, и отдаёт его результат — уже значение, без колбэка.
- `await` можно писать только внутри `async`-функции.
- Вместо `.catch` — обычный `try/catch`.

### Пример

```ts
const thingsAreGreat = true;

const promise = new Promise<string>((resolve, reject) => {
  setTimeout(() => {
    if (thingsAreGreat) {
      resolve("Done, success!");
    } else {
      reject(new Error("You are not authorized to use this service"));
    }
  }, 3000);
});

async function fetchData() {
  try {
    const myResult: string = await promise;
    console.log(myResult);
  } catch (error) {
    if (error instanceof Error) {
      console.log("Error:", error.message);
    }
  }
}

console.log("starting");
fetchData();
console.log("end");
```

Вывод:

```
starting
end
Done, success!     ← через 3 секунды
```

При `thingsAreGreat = false`:

```
starting
end
Error: You are not authorized to use this service
```

`await` останавливает только `fetchData`, а не всю программу: `end` напечатался до результата.

### Подводные камни и уточнения

**Тип `error` в `catch`.** Лектор сказал: «`unknown` или `any`, зависит от настроек». Верно. При `--strict` это `unknown`, и обратиться к `error.message` напрямую нельзя:

```ts
async function f() {
  try {
    await Promise.reject(new Error("x"));
  } catch (error) {
    console.log(error.message);
  }
}
```

```
error TS18046: 'error' is of type 'unknown'.
```

Сначала проверяют тип: `if (error instanceof Error) { ... }` — как в примере выше. А в колбэке `.catch(err => ...)` параметр имеет тип `any`, и компилятор не скажет ничего.

**Уточнение: в `try/catch` есть `finally`.** На вопрос «в конструкции `try/catch` нельзя написать `finally`?» лектор ответил «нет». Есть: `try/catch/finally` — стандартная конструкция, и с `await` она работает как обычно. Проверено:

```ts
async function load(ok: boolean) {
  try {
    const data = await (ok ? Promise.resolve("data") : Promise.reject(new Error("fail")));
    console.log(data);
  } catch (error) {
    if (error instanceof Error) console.log("Error:", error.message);
  } finally {
    console.log("закрываем соединение");
  }
}
```

`закрываем соединение` печатается в обоих случаях. Это прямой ответ на вопрос с лекции, как закрыть соединение и при успехе, и при ошибке, не дублируя код.

**Если забыть `await`.** Вместо результата получите сам промис, ещё не завершённый:

```ts
function getData() {
  const r = new Promise<string>(res => setTimeout(() => res("data"), 1000));
  console.log(r);
}
getData(); // Promise { <pending> }
```

Если указан тип, компилятор поймает ошибку:

```ts
async function getData() {
  const p = new Promise<string>(res => res("data"));
  const s: string = p;
}
```

```
error TS2322: Type 'Promise<string>' is not assignable to type 'string'.
```

А `await` вне `async`-функции:

```
error TS1308: 'await' expressions are only allowed within async functions and at the top levels of modules.
```

**Связь с QA.** Лектор напомнил о проекте: когда забывали `await`, тест иногда работал, а иногда давал неверный результат. Это классический источник нестабильных тестов в Playwright: `page.click(...)` без `await` запускает клик, а следующая строка выполняется, не дождавшись его. Каждый тест в Playwright — `async`-функция, и почти каждая строка в ней начинается с `await`:

```ts
// так выглядит тест Playwright (нужен пакет @playwright/test)
// test("login", async ({ page }) => {
//   await page.goto("https://example.com/login");
//   await page.fill("#email", "user@test.com");
//   await page.click("button[type=submit]");
// });
```

Правило ESLint `@typescript-eslint/no-floating-promises` находит промисы, которые забыли дождаться.

---

## 10. Реальный пример: fetch и API

**Зачем это нужно.** Посмотреть, как промисы выглядят в настоящем коде, где их никто не создаёт вручную.

`fetch` — встроенная функция для HTTP-запросов. Она уже возвращает промис, а он даёт объект `Response`. У `Response` есть метод `json()`, который читает тело ответа и превращает JSON в объекты. `json()` тоже возвращает промис.

### Пример

```ts
interface Book {
  title: string;
  author: string;
  pages: number;
}

async function getData() {
  const response: Response = await fetch("https://example.com/api/books");
  const books: Book[] = await response.json();
  console.log(books);
}

getData();
```

Адрес API в записи не разобрать, здесь он условный. Лектор показал вывод: массив объектов — по одному на книгу.

Два `await`: первый ждёт ответа сервера, второй — чтения и разбора тела.

### Подводные камни и уточнения

**Уточнение: `fetch` — не часть TypeScript.** Это API среды выполнения: браузера или Node.js (встроен с версии 18). TypeScript только знает его типы (из `lib.dom`).

**`json()` возвращает `Promise<any>`.** TypeScript не знает, какая структура придёт с сервера. Поэтому мы описываем её интерфейсом и говорим: это `Book[]`. Структуру берём из документации API.

**Уточнение: типы не проверяют ответ во время выполнения.** Лектор сказал, что если структура в API другая, «будет ошибка». Не будет: типы стираются при компиляции, а `any` можно присвоить чему угодно. Неверные данные молча пройдут:

```ts
interface Book { title: string; pages: number }
const books: Book[] = await new Response('[{"name":"X"}]').json();
console.log(books[0].title); // undefined — никакой ошибки
```

Для QA это важно: интерфейс в тесте API — не проверка схемы. Чтобы тест упал на неверной структуре, нужна явная проверка (`expect(...).toHaveProperty(...)`) или валидация схемы (например, библиотекой zod).

**`fetch` не выдаёт ошибку на 404 и 500.** Промис отклоняется только при сетевом сбое (нет соединения, DNS). Ответ 404 считается успешным получением ответа. Статус проверяют сами:

```ts
const resp = new Response("not found", { status: 404 });
console.log(resp.ok, resp.status); // false 404
```

```ts
async function getBooks(): Promise<Book[]> {
  const response = await fetch("https://example.com/api/books");
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }
  return await response.json();
}
```

Лектор согласился с вопросом из зала, что реальный код должен обрабатывать ошибки, и сказал, что показал упрощённый вариант. Тема API будет разобрана подробнее позже.

---

## 11. Домашнее задание и организационное

- **Домашнего задания нет.** Это последнее теоретическое занятие курса.
- **В четверг — review.** Нужно заранее прослушать лекцию Сергея про GitHub board: на review обсудят, как будет устроена доска проекта и как к ней готовиться.
- **Со следующего понедельника начинается проект.** На нём будут применять материал курса.
- Отложено на review: вопросы про `then` и про то, что именно получает колбэк. 

---

## 12. Шпаргалка и типичные ошибки

### Синтаксис на одной странице

```ts
// Таймеры
const tId = setTimeout(() => console.log("once"), 1000);
clearTimeout(tId);

const iId = setInterval(() => console.log("repeat"), 1000);
clearInterval(iId);

// Создание промиса
const p = new Promise<string>((resolve, reject) => {
  setTimeout(() => {
    const ok = true;
    if (ok) resolve("result");
    else reject(new Error("fail"));
  }, 1000);
});

// then / catch / finally
p.then(result => console.log(result))
  .catch(error => console.log(error))
  .finally(() => console.log("всегда"));

// Цепочка
new Promise<number>(resolve => resolve(2))
  .then(x => x * 2)
  .then(x => x * 2)
  .then(x => console.log(x)); // 8

// async/await
async function run(): Promise<void> {
  try {
    const result = await p;
    console.log(result);
  } catch (error) {
    if (error instanceof Error) console.log(error.message);
  } finally {
    console.log("уборка");
  }
}
run();
```

### Сводная таблица

| Конструкция | Что делает | Получает |
|---|---|---|
| `setTimeout(fn, ms)` | выполнить `fn` один раз, не раньше чем через `ms` | — |
| `setInterval(fn, ms)` | выполнять `fn` каждые `ms` | — |
| `new Promise<T>((resolve, reject) => …)` | запускает операцию сразу | — |
| `.then(fn)` | обработать успех; возвращает новый промис | значение из `resolve` |
| `.catch(fn)` | обработать ошибку; возвращает новый промис | причину из `reject` (`any`) |
| `.finally(fn)` | выполнить всегда | ничего |
| `async function` | функция всегда возвращает промис | — |
| `await p` | ждать промис внутри `async`-функции | значение из `resolve` |
| `try/catch/finally` с `await` | замена `.catch/.finally` | `error: unknown` при `--strict` |

### Термины по-английски

| Русский | Английский |
|---|---|
| Синхронный / асинхронный код | synchronous / asynchronous |
| Промис | Promise |
| Функция-исполнитель | executor |
| Ожидание / выполнен / отклонён | pending / fulfilled / rejected |
| Цепочка промисов | promise chaining |
| Цикл событий | event loop |
| Нестабильный тест | flaky test |
| `await` на верхнем уровне модуля | top-level await |

### Типичные ошибки

1. **Забыть `clearInterval`.** Интервал работает бесконечно.
2. **Вызывать `then` несколько раз на одной переменной** вместо цепочки: `p.then(); p.then();` — каждый раз от исходного результата (4, 4, 4 вместо 4, 8, 16).
3. **Забыть `return` в `then`** — следующий `then` получит `undefined`.
4. **Ставить `catch` в начало цепочки** — он не поймает ошибки из следующих `then`.
5. **Забыть `await`** — вместо данных получите `Promise { <pending> }`; в тестах — нестабильные результаты.
6. **Писать `await` вне `async`-функции** — TS1308.
7. **Обращаться к `error.message` без проверки** — TS18046 при `--strict`; сначала `error instanceof Error`.

