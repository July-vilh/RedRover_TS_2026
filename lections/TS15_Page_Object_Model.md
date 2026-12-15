# TypeScript. Лекция 15: Page Object Model

Конспект лекции от 23.11.2026 (3 ч 20 мин).

## Содержание

**Часть 1. Как теперь работаем на проекте**

1. [Что такое POM](#1-что-такое-pom)
2. [Новые правила: всё общее](#2-новые-правила-всё-общее)
3. [Карточка RF и label POM](#3-карточка-rf-и-label-pom)
4. [Карточка ER](#4-карточка-er)

**Часть 2. Переписываем тест на POM**

5. [Структура папок](#5-структура-папок)
6. [Класс страницы: HomePage](#6-класс-страницы-homepage)
7. [Promise\<void\> или Promise\<this\>](#7-promisevoid-или-promisethis)
8. [Глобальные компоненты: Header и Footer](#8-глобальные-компоненты-header-и-footer)
9. [BasePage: геттеры и ??=](#9-basepage-геттеры-и-)
10. [Страницы наследуют BasePage](#10-страницы-наследуют-basepage)
11. [NewItemPage и тестовые данные](#11-newitempage-и-тестовые-данные)
12. [App: один класс для всех страниц](#12-app-один-класс-для-всех-страниц)
13. [Фикстура app](#13-фикстура-app)
14. [Готовый тест](#14-готовый-тест)
15. [Ветка, PR и CI](#15-ветка-pr-и-ci)
16. [Повторяющийся блок: куда его класть](#16-повторяющийся-блок-куда-его-класть)
17. [Домашнее задание и что дальше](#17-домашнее-задание-и-что-дальше)
18. [Шпаргалка и типичные ошибки](#18-шпаргалка-и-типичные-ошибки)

---

# Часть 1. Как теперь работаем на проекте

## 1. Что такое POM

**Page Object Model** (POM) — паттерн организации кода тестов. Код делится на части, у каждой своя обязанность — та же идея, что в ООП. Отсюда те же плюсы: код переиспользуется, тесты легче читать, ошибку проще найти и исправить в одном месте.

Правила POM на проекте:

- **Каждая страница — отдельный класс** TypeScript. Главная — `HomePage`, страница создания item — `NewItemPage` и так далее.
- В классе два вида методов: **методы-локаторы** (находят элемент) и **методы-действия** (кликают, заполняют).
- **Тест вызывает только методы классов.** Локаторов в тесте нет.
- **Ассерты — только в тестах.** В классах страниц ассертов нет.
- **Данные — в отдельных файлах**, не в тестах и не в классах.

Связь с работой QA прямая: поменялся локатор кнопки — правишь его в одном классе, а не в 15 тестах, которые на неё кликают.

---

## 2. Новые правила: всё общее

С этой лекции работаем как на настоящем проекте:

- **Своих и чужих тестов больше нет.** Любой файл может править любой участник.
- **Повторять код нельзя.** Если метод или локатор уже есть — используем его. Плохо написан — улучшаем через карточку RF (раздел 3), а не пишем второй.
- **Старые тесты** лектор не удалил: они нужны как образец, с чего переписывать. Но в CI они больше не запускаются — лектор переключил `playwright.config.ts` на новую папку. Новые тесты в старом формате **не пушить**. Недоделанные старые можно доделывать локально для практики.
- **Твои изменения могут сломать чужой тест.** Метод в классе страницы используют многие тесты. Если после твоего PR упал чужой тест, это теперь и твоя проблема: велика вероятность, что упал из-за тебя. Проверять нужно все тесты, не только свой.
- **Не делать одну работу вдвоём.** Если на тест-кейс уже есть RF-карточка и кто-то её делает, вторую не заводить. 

Что делать, если после `pull` из `main` оказалось, что твою работу уже сделали:

- **Тот же тест уже переписан** — закрыть PR с комментарием, что уже сделано, взять другой тест. Свой вариант можно оставить локально.
- **Кто-то сделал общий шаг** (например, создание item), а твой тест про другое — убрать свою версию шага, использовать чужие методы и дописать только то, чего не хватает. Если чужой метод не подходит — договориться с автором и поправить; в описании карточки указать, что изменено.

Конфликтов теперь будет больше: все правят одни и те же файлы классов.

---

## 3. Карточка RF и label POM

**RF** (refactoring, рефакторинг — изменение кода без изменения поведения) — новый тип карточки.

### Переписать существующий тест на POM

1. Открыть **закрытую карточку TC** (в колонке Done). Её саму не меняем.
2. Создать от неё новую карточку по шаблону **Create RF Test Case**. 
3. Номер — тот же, что у TC, только `RF` вместо `TC`: `RF_01.001.01`. Название короткое, например `Convert old test to POM`.
4. Заполнить Title, Description, Assignee. В Description — что изменилось; можно подробно, для тренировки.
5. **Parent issue** — закрытая карточка TC.
6. Добавить Status (In Progress), labels **AT** и **POM**.
7. Проверить, что выбран правильный репозиторий.
8. Тест пишем в папке `POM/tests`.

Рефакторинг тест-кейса на POM делается **один раз**. Если потом найдётся ошибка (например, неправильный локатор), заводят новую RF уже от этой. Как её нумеровать, лектор предложил обсудить, когда такое случится.

### Написать новый тест сразу в POM

Карточка **TC от user story**, как раньше, плюс label **POM** (и AT). RF не нужна. Тест — тоже в `POM/tests`.

### Чем RF отличается от ER

RF — улучшение работающего кода: перевод на POM, плохой локатор, flaky-тест. ER — исправление ошибки (раздел 4).

---

## 4. Карточка ER

**ER** (error) — если ошибка в тесте **уже попала в `main`**.

1. Карточка по шаблону **Create ER Test Case**, от карточки, в которой допустили ошибку.
2. Title, Description, Assignee, Status, AT.
3. Исправить тест.

Если PR ещё не влит — ER не нужна: автор просто исправляет в своём PR.

Если ошибка в чужом тесте, сначала сказать автору, чтобы карточку завёл и исправил он сам. Если автор не отвечает или ошибка блокирует работу — можно завести карточку и исправить самому.

---

# Часть 2. Переписываем тест на POM

Лектор переписал свой тест из лекции 13 (создание Freestyle project). 

## 5. Структура папок

```text
POM/
├── fixtures/
│   └── baseFixture.ts            фикстура app
├── pageObjects/
│   ├── App.ts                    объединяет все классы страниц
│   └── pages/
│       ├── @components/          общие компоненты, которые есть на всех страницах
│       │   ├── Header.ts
│       │   ├── Footer.ts
│       │   └── index.ts          BasePage — собирает компоненты
│       ├── HomePage.ts
│       ├── NewItemPage.ts
│       └── ConfigureFreestylePage.ts
├── testData/
│   └── newItemPageData.ts
└── tests/
    └── HomePage.spec.ts
```

Соглашения об именах:

| Что | Как называем | Пример |
|---|---|---|
| Класс страницы | по странице, PascalCase | `HomePage.ts`, `NewItemPage.ts` |
| Спек | по странице, **на которой ассерт** | `HomePage.spec.ts` |
| Данные | по странице + `Data` | `newItemPageData.ts` |

Один класс — одна страница, один спек — одна страница.

**Почему тест в `HomePage.spec.ts`.** Тест «создать item» проверяет результат на главной странице: item появился в таблице. Значит, спек — главной страницы.

**Почему `@` в `@components`.** Лектор: так на проекте помечают **локальные** компоненты — только для страниц из папки `pages`. Это соглашение об именах папки, TypeScript символ `@` здесь ничего не делает.

**Configure — отдельный класс на каждый тип item.** Страница настройки Freestyle project и Pipeline выглядит по-разному, хотя обе называются Configure. Поэтому: `ConfigureFreestylePage`, потом `ConfigurePipelinePage`, `ConfigureFolderPage` и так далее. 

---

## 6. Класс страницы: HomePage

Сначала — простой вариант, с конструктором. В разделе 10 он станет короче.

### Базовый синтаксис

```typescript
import { Page } from "@playwright/test";

export class ИмяPage {
    constructor(private readonly page: Page) {}

    // locators
    имяЭлемента = () => this.page.locator("селектор");

    // actions
    async clickИмяЭлемента(): Promise<void> {
        await this.имяЭлемента().click();
    }
}
```

Файл — обычный класс TypeScript, не спек Playwright.

**`constructor(private readonly page: Page) {}`** — короткая запись (лекция про классы). То же самое длинно:

```typescript
private readonly page: Page;
constructor(page: Page) {
    this.page = page;
}
```

`readonly` — потому что `page` менять не нужно. `page` приходит снаружи — из теста, а позже из фикстуры.

### Пример

```typescript
import { Page } from "@playwright/test";

export class HomePage {
    constructor(private readonly page: Page) {}

    // locators
    newItemLink = () => this.page.locator("#side-panel a[href$='newJob']");

    // actions
    async clickNewItemLink(): Promise<void> {
        await this.newItemLink().click();
    }
}
```

Внутри класса всё через `this`: `this.page`, `this.newItemLink()`.

**Стрелочная функция как локатор.** `newItemLink = () => this.page.locator(...)` — свойство класса, в котором лежит стрелочная функция. Вызывается со скобками, как метод: `this.newItemLink()`. Тело короткое — `return` и фигурные скобки не нужны, функция сразу возвращает локатор.

### Имена методов

- Локатор — по элементу: `newItemLink`, `okButton`, `itemNameField`.
- Действие — глагол + элемент: `clickNewItemLink`, `fillItemNameField`.
- Комментарии `// locators` и `// actions` лектор написал один раз для наглядности, дальше писать не будем.

### Вопросы с лекции

**Зачем метод на одну строку клика?** Его вызывают из многих тестов. Если что-то поменяется, правка будет в одном месте. И не все методы будут такими короткими.

**Почему локаторы не `private`?** Их используют снаружи — в ассертах тестов: `expect(app.homePage.projectStatusItemName())`. Локаторы и методы публичные.

**Почему локатор — функция, а не готовый локатор в поле?** Лектор: так договорились, позже станет понятнее. Технически сработало бы и поле `newItemLink = this.page.locator(...)`: локатор ничего не ищет при создании (лекция 14). На проекте — стрелочные функции, вызываются со скобками.

**Встроенные локаторы по тексту — осторожно.** Один элемент — один локатор, его используют все тесты. Если найти кнопку через `getByText("Jenkins 2.580.1")`, тест «у кнопки правильный текст» с этим локатором писать бессмысленно: элемент нашли по тому же тексту, который проверяем. Тогда понадобится второй локатор на тот же элемент, а это запрещено.

---

## 7. Promise\<void\> или Promise\<this\>

Правило проекта для методов-действий:

| Действие | Возвращает | Тип |
|---|---|---|
| Уводит на **другую** страницу (клик по ссылке, OK) | ничего | `Promise<void>` |
| Оставляет на **той же** странице (заполнить поле, выбрать тип, открыть pop-up) | `return this;` | `Promise<this>` |

```typescript
async fillItemNameField(name: string): Promise<this> {
    await this.itemNameField().fill(name);
    return this;
}

async clickOkButton(): Promise<void> {
    await this.okButton().click();
}
```

`this` в типе — **тот класс, в котором сейчас работаем**: в `NewItemPage` это `NewItemPage`, в `HomePage` — `HomePage`. Лектор специально не пишет имя конкретного класса.

**Зачем `return this`.** Лектор: заготовка для **цепочки вызовов** (chaining), её разберём позже. Если не планируешь цепочки — ничего не сломается, но на проекте пишем по правилу, чтобы цепочки потом работали.


**Уточнение.** Если объявить `Promise<this>` и забыть `return this`, компилятор не пропустит: `TS2355: A function whose declared type is neither 'undefined', 'void', nor 'any' must return a value` (проверено).

---

## 8. Глобальные компоненты: Header и Footer

### Зачем

Логотип, header, footer есть **на всех страницах**. Писать локатор логотипа в каждом классе страницы — повтор. Поэтому их выносят в отдельные классы-**компоненты** в `pages/@components`. Позже, возможно, добавится breadcrumb (строка навигации «Dashboard > item1»). Sidebar — скорее нет: он разный на разных страницах.

### Header

```typescript
import { Page } from "@playwright/test";

export class Header {
    constructor(private readonly page: Page) {}

    logoLink = () => this.page.locator(".app-jenkins-logo");

    async clickLogo(): Promise<void> {
        await this.logoLink().click();
    }
}
```

Остальные элементы шапки добавит тот, кому они понадобятся в тесте.

### Footer и ожидание pop-up

Кнопка версии Jenkins в footer открывает pop-up на той же странице. Поэтому `Promise<this>`. Pop-up может появиться не сразу (например, если ему нужны данные с сервера), поэтому метод его **дожидается**:

```typescript
import { Page } from "@playwright/test";

export class Footer {
    constructor(private readonly page: Page) {}

    jenkinsVersionButton = () => this.page.locator("button.jenkins_ver");
    jenkinsVersionPopUp = () => this.page.locator("div[id^='tippy-']");   // div с классом tippy

    async clickJenkinsVersionButton(): Promise<this> {
        await this.jenkinsVersionButton().click();
        await this.jenkinsVersionPopUp().waitFor({ state: "visible" });
        return this;
    }
}
```

`locator.waitFor({ state: "visible" })` — ждёт, пока элемент станет видимым. Это не ассерт: ничего не проверяет, только ждёт.

---

## 9. BasePage: геттеры и ??=

### Зачем

Компонентов будет несколько. Подключать каждый в каждый класс страницы — снова повтор. Поэтому делают один **базовый класс** `BasePage`, который знает обо всех компонентах. Страницы наследуют его (раздел 10).

Файл — `@components/index.ts`. Лектор: `index` — частое имя для файла, который что-то собирает. Плюс: при импорте папки Node.js сам берёт из неё `index.ts`, поэтому импорт короткий — `from "./@components"` (проверено).

### Пример

```typescript
import { Page } from "@playwright/test";
import { Header } from "./Header";
import { Footer } from "./Footer";

export class BasePage {
    private _header: Header | null = null;
    private _footer: Footer | null = null;

    constructor(protected readonly page: Page) {}

    get header() {
        return (this._header ??= new Header(this.page));
    }

    get footer() {
        return (this._footer ??= new Footer(this.page));
    }
}
```

Новый компонент — ещё одно поле и ещё один геттер.

### protected вместо private

`page` в `BasePage` — **`protected`**: снаружи не виден, но виден классам-наследникам. Нужно, потому что `HomePage` и другие страницы пишут `this.page.locator(...)`.



### ??= — присвоить, если пусто

`a ??= b` (logical nullish assignment) — если `a` равно `null` или `undefined`, присвоить `b`. Иначе ничего не делать. Результат выражения — значение `a`.

```typescript
return (this._header ??= new Header(this.page));

// то же длинно:
if (this._header === null || this._header === undefined) {
    this._header = new Header(this.page);
}
return this._header;
```

Первый вызов `header` создаёт объект, следующие возвращают уже созданный. Поэтому поля сначала `null`, а тип — `Header | null`. Оператор появился в ES2021.

Лектор назвал это кешированием (caching — сохранение уже созданного для повторного использования).


### Метод или геттер

Сначала лектор написал обычные методы `header()`, потом переделал в **геттеры** (`get`). Геттер вызывается без скобок: `app.homePage.header.clickLogo()` вместо `app.homePage().header().clickLogo()`. В длинных цепочках так легче читать.


---

## 10. Страницы наследуют BasePage

### Базовый синтаксис

```typescript
import { BasePage } from "./@components";

export class ИмяPage extends BasePage {
    // locators, actions
}
```

Конструктор у страницы больше не нужен: он есть в `BasePage`. Все будущие страницы наследуют `BasePage` и сразу получают `header` и `footer`.

### Пример

```typescript
import { BasePage } from "./@components";

export class HomePage extends BasePage {
    newItemLink = () => this.page.locator("#side-panel a[href$='newJob']");
    projectStatusItemName = () => this.page.locator("#projectstatus .jenkins-table__link");
    
    async clickNewItemLink(): Promise<void> {
        await this.newItemLink().click();
    }
}
```

`projectStatusItemName` — локатор для ассерта (таблица items на главной). Действия у него нет.

Страница, на которой ничего не нужно, остаётся пустым классом — её заполнит тот, кому понадобится:

```typescript
import { BasePage } from "./@components";

export class ConfigureFreestylePage extends BasePage {
    // locators

    // actions
}
```

---

## 11. NewItemPage и тестовые данные

### NewItemPage

```typescript
import { BasePage } from "./@components";

export class NewItemPage extends BasePage {
    itemNameField = () => this.page.locator("#name");
    freestyleProjectType = () => this.page.locator(".hudson_model_FreeStyleProject");
    okButton = () => this.page.locator("#ok-button");

    async fillItemNameField(name: string): Promise<this> {
        await this.itemNameField().fill(name);
        return this;
    }

    async clickFreestyleProjectType(): Promise<this> {
        await this.freestyleProjectType().click();
        return this;
    }

    async clickOkButton(): Promise<void> {
        await this.okButton().click();
    }
}
```

**Данные в класс не пишем.** Имя item приходит **параметром** `name`: метод вызывают из разных тестов с разными именами.


### Тестовые данные

Папка `POM/testData`, файл — по странице: `newItemPageData.ts`, `homePageData.ts`, `configurePageData.ts`. Файлы общие, не «свои», как раньше.

```typescript
import { faker } from "@faker-js/faker";

export const newItemPageData = {
    itemName: faker.word.noun(),
};
```

Формат — объект с парами «ключ: значение». Лектор ещё добавил объект `itemType` с названиями типов item (Pipeline, Freestyle project, Multi-configuration project, Folder, Multibranch Pipeline, Organization Folder) — на будущее, в тесте он не используется.

---

## 12. App: один класс для всех страниц

### Зачем

Без `App` каждый тест создаёт объекты страниц сам:

```typescript
const homePage = new HomePage(page);
await homePage.clickNewItemLink();
const newItemPage = new NewItemPage(page);
// ...
```

В каждом тесте, для каждой страницы. `App` — **один класс, который знает обо всех страницах**. Тест работает только с ним.

### Пример 

```typescript
import { Page } from "@playwright/test";
import { HomePage } from "./pages/HomePage";
import { NewItemPage } from "./pages/NewItemPage";
import { ConfigureFreestylePage } from "./pages/ConfigureFreestylePage";

export class App {
    private _homePage: HomePage | null = null;
    private _newItemPage: NewItemPage | null = null;
    private _configureFreestylePage: ConfigureFreestylePage | null = null;

    constructor(private readonly page: Page) {}

    get homePage() {
        return (this._homePage ??= new HomePage(this.page));
    }

    get newItemPage() {
        return (this._newItemPage ??= new NewItemPage(this.page));
    }

    get configureFreestylePage() {
        return (this._configureFreestylePage ??= new ConfigureFreestylePage(this.page));
    }
}
```

Тот же приём, что в `BasePage`: поле `null` + геттер с `??=`.

### Правила

- **Новый класс страницы — сразу добавить в `App`**: import, поле, геттер.
- **Похожие держать рядом**: все Configure вместе, все Status вместе. Порядок на работу не влияет, но так легче искать.
- **В `App` нет селекторов.** `App` знает только классы. Локаторы принадлежат классам страниц и компонентов.

**Почему `app.configureFreestylePage.header`, а не просто «header».** Студент спросил: шапка одна на весь сайт, зачем писать страницу? Лектор: это организация кода. В тесте видно, на какой странице ты нажал логотип, а при ошибке — откуда ты пришёл. Архитектуру проекта на работе обычно задаёт опытный сотрудник или лид; если она не подходит, её обсуждают и меняют.

---

## 13. Фикстура app

### Зачем

`new App(page)` нужен в каждом тесте. Значит, его место — в фикстуре (лекция 12.1).

### Пример

`POM/fixtures/baseFixture.ts`. Фикстуры для всего проекта храним в этой папке; скорее всего, она будет одна, в неё будут добавлять.

```typescript
import { test as base, expect } from "@/base";
import { App } from "@/POM/pageObjects/App";

interface Fixtures {
    app: App;
}

export const test = base.extend<Fixtures>({
    app: async ({ page }, use) => {
        const app = new App(page);
        await use(app);
    },
});

export { expect, App };
```

- `base` — базовый `test` проекта (открывает главную Jenkins и очищает данные, лекция 13). Импорт по аналогии с лекцией 13; точную строку сверьте с проектом.
- `page` по-прежнему используется — он передаётся в `App`.
- `expect` и `App` экспортируются отсюда же, чтобы тест импортировал всё из одного места.

Импорт — от корня проекта через `@/`. Лектор: так меньше проблем, чем с относительными путями, когда файлы лежат на разной глубине.

---

## 14. Готовый тест


```typescript
import { test, expect, App } from "@/POM/fixtures/baseFixture";
import { newItemPageData } from "../testData/newItemPageData";

test.describe("US_01.001 | Create new item", () => {
    test("TC_01.001.01 | Verify item creation", async ({ app }: { app: App }) => {
        await app.homePage.clickNewItemLink();

        await app.newItemPage.fillItemNameField(newItemPageData.itemName);
        await app.newItemPage.clickFreestyleProjectType();
        await app.newItemPage.clickOkButton();

        await app.configureFreestylePage.header.clickLogo();

        await expect(app.homePage.projectStatusItemName()).toHaveText(newItemPageData.itemName);
    });
});
```

- В параметрах только `app`, `page` больше не нужен.
- Каждая строка — вызов метода. Видно, на какой странице шаг.
- Ассерт — в тесте, локатор для него — метод класса.
- Названия `describe` и `test` лектор пока оставил прежние; возможно, поменяет.

**Что ещё может быть в тесте.** Ожидание или цикл, нужный только этому тесту. Если цикл нужен многим тестам — его место внутри метода класса.

---

## 15. Ветка, PR и CI

Порядок тот же, что в лекции 13, с префиксом **RF**:

1. Ветка от свежего `main`, имя по номеру RF-карточки (у лектора — `RF_01.001.01` + короткое описание вроде `Refactoring to POM`).
2. Коммит, push, PR. Ссылку на карточку — в PR, PR — в Development карточки.
3. Перед мержем: `main` → Pull → своя ветка → Merge `main` → Push.
4. После мержа карточка сама уходит в Done. Локально: перейти на `main`, удалить ветку, Pull.

Assignee у PR не обязателен, у карточки — обязателен.

**CI: запускать несколько раз.** В GitHub Actions → прогон → **Re-run jobs**. Flaky-тест (то проходит, то падает) с первого раза может не проявиться. Прошло 2–3 раза подряд — можно мержить. 

---

## 16. Повторяющийся блок: куда его класть

Студенты спросили про notification bar — зелёную плашку после **Apply** или **Save** («Saved», «Build scheduled»). Она есть на многих страницах, но не на всех.

Разобрали так:

- **В `@components` — только то, что есть на всех (или почти всех) страницах и везде одинаково.** Блок, похожий на 50–60%, туда не идёт.
- **Если общий блок только у группы страниц** (например, у всех Configure) — лектор сделал бы папку `configure/` со своими `@components` внутри. На прошлых потоках это не понадобилось.
- **В `App` селекторов нет** — предложение «прописать селектор плашки в `App`» лектор отклонил.
- **Для notification bar договорились:** класс `NotificationBar.ts` в `@components`, подключить его в `BasePage` (поле + геттер), как Header и Footer.
- Текст плашки разный («Saved», «Build scheduled»), поэтому ожидаемый текст проверяется **в тесте**. В классе — локатор и методы, которые что-то делают или **получают** значение: например, `getText()` через `innerText()`. Ассертов (`toHaveText`, `toHaveCSS`) в классе нет.

Лектор: в реальных проектах архитектуру делают по-разному, у каждой компании своё мнение. Если на проекте что-то не работает — предлагайте, обсудим и поменяем.

---

## 17. Домашнее задание и что дальше

Отдельного ДЗ не было. С этой недели:

- переписывать свои тесты (и любые другие) на POM через карточки RF или писать новые сразу в POM;
- перед началом проверить, что на этот тест-кейс ещё нет RF-карточки.

Что дальше:

- **Ревью в четверг**, скорее всего, отменяется. Возможно, лектор сделает ревью в другой день — сообщит.
- **Следующий понедельник** — проверка написанного и немного нового материала.
- **Отложено:** цепочки вызовов (chaining); нумерация повторных RF; кнопка, которая то уводит на другую страницу, то открывает модальное окно.

---

## 18. Шпаргалка и типичные ошибки

### Класс страницы

```typescript
import { BasePage } from "./@components";

export class NewItemPage extends BasePage {
    itemNameField = () => this.page.locator("#name");   // локатор — стрелочная функция, публичный
    okButton = () => this.page.locator("#ok-button");

    async fillItemNameField(name: string): Promise<this> {   // остаёмся на странице
        await this.itemNameField().fill(name);
        return this;
    }

    async clickOkButton(): Promise<void> {         // уходим на другую страницу
        await this.okButton().click();
    }
}
```

### Components и BasePage

```typescript
// @components/Header.ts
export class Header {
    constructor(private readonly page: Page) {}
    logoLink = () => this.page.locator(".app-jenkins-logo");
    async clickLogo(): Promise<void> { await this.logoLink().click(); }
}

// @components/index.ts
export class BasePage {
    private _header: Header | null = null;
    constructor(protected readonly page: Page) {}
    get header() { return (this._header ??= new Header(this.page)); }
}
```

### App, фикстура, тест

```typescript
// App.ts
export class App {
    private _homePage: HomePage | null = null;
    constructor(private readonly page: Page) {}
    get homePage() { return (this._homePage ??= new HomePage(this.page)); }
}

// fixtures/baseFixture.ts
export const test = base.extend<{ app: App }>({
    app: async ({ page }, use) => { await use(new App(page)); },
});

// tests/HomePage.spec.ts
test("TC_01.001.01 | Verify item creation", async ({ app }) => {
    await app.homePage.clickNewItemLink();
    await app.newItemPage.fillItemNameField(newItemPageData.itemName);
    await app.configureFreestylePage.header.clickLogo();
    await expect(app.homePage.projectStatusItemName()).toHaveText(newItemPageData.itemName);
});
```

### Что куда

| Что | Где |
|---|---|
| Локатор элемента страницы | метод в классе этой страницы |
| Действие | метод в классе страницы |
| Общие для всех страниц элементы (логотип, footer) | класс в `@components` + геттер в `BasePage` |
| Новая страница | класс в `pages/` + поле и геттер в `App` |
| Ассерт | только в тесте |
| Данные | `testData/<страница>Data.ts` |
| Тест | `POM/tests/<страница с ассертом>.spec.ts` |

### Карточки

| Ситуация | Карточка | От чего |
|---|---|---|
| Переписать готовый тест на POM | RF + labels AT, POM | от закрытой TC |
| Новый тест сразу в POM | TC + labels AT, POM | от US |
| Улучшить код (локатор, flaky) | RF | от карточки с этим кодом |
| Ошибка уже в `main` | ER + AT | от карточки с ошибкой |


### Типичные ошибки

1. **Локатор прямо в тесте.** В POM тест вызывает только методы классов.
2. **Ассерт в классе страницы.** `expect` — только в тесте; в классе можно получить значение (`innerText()`), но не проверять.
3. **Данные внутри класса.** Значение передаётся параметром метода, берётся из `testData`.
4. **Второй локатор на тот же элемент.** Один элемент — один локатор. Значит, нельзя находить элемент по тексту, если этот текст будут проверять.
5. **`Promise<this>` без `return this`.** Ошибка компиляции TS2355.
6. **Новый класс страницы без геттера в `App`.** Тест его не увидит через `app`.
7. **Селектор в `App`.** `App` знает только классы.
8. **Складывать в `@components` всё, что повторяется.** Только то, что есть почти на всех страницах и везде одинаково.
9. **Проверить только свой тест.** Правка общего метода может сломать чужие — смотрите весь прогон CI, запускайте его несколько раз.
10. **Писать тест, который уже кто-то делает.** Сначала проверить, нет ли RF-карточки.
11. **Пушить тесты в старом формате.** Они больше не запускаются.
