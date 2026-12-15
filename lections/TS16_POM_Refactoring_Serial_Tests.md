# TypeScript. Лекция 16: ревью POM, test flows, последовательные тесты

Конспект лекции от 30.11.2026 (3 ч 19 мин).

## Содержание

**Часть 1. Ревью: правила POM на проекте**

1. [Названия карточек: TC, TC POM, RF POM](#1-названия-карточек-tc-tc-pom-rf-pom)
2. [Один describe на спек](#2-один-describe-на-спек)
3. [Тест — в спеке страницы, где проверка](#3-тест--в-спеке-страницы-где-проверка)
4. [Папки для Configure и Status, страница ошибки](#4-папки-для-configure-и-status-страница-ошибки)
5. [Данные: по страницам и глобальные](#5-данные-по-страницам-и-глобальные)
6. [Чего не должно быть в классах и тестах](#6-чего-не-должно-быть-в-классах-и-тестах)

**Часть 2. Test flows вместо action-фикстур**

7. [Почему без action-фикстур](#7-почему-без-action-фикстур)
8. [CreateItemFlow](#8-createitemflow)
9. [Выбор типа item: selectItemType](#9-выбор-типа-item-selectitemtype)
10. [jobInfoData: общие данные о job](#10-jobinfodata-общие-данные-о-job)
11. [Flow в App и тест](#11-flow-в-app-и-тест)
12. [Нужно ли создавать item всех типов](#12-нужно-ли-создавать-item-всех-типов)

**Часть 3. Тесты по порядку**

13. [Serial mode](#13-serial-mode)
14. [test.step](#14-teststep)

**Часть 4. Вопросы**

15. [Локатор по тексту или CSS](#15-локатор-по-тексту-или-css)
16. [Почему методы не возвращают следующую страницу](#16-почему-методы-не-возвращают-следующую-страницу)
17. [Домашнее задание и что дальше](#17-домашнее-задание-и-что-дальше)
18. [Шпаргалка и типичные ошибки](#18-шпаргалка-и-типичные-ошибки)

---

# Часть 1. Ревью: правила POM на проекте

Лектор разобрал, что студенты написали в POM за неделю. Ниже — правила, которые из этого получились. Всё, что не так, переделывается через RF-карточки; делать это может любой, не только автор.

## 1. Названия карточек: TC, TC POM, RF POM

| Карточка | Что значит |
|---|---|
| **TC** | тест-кейс **до POM**; в POM таких не создаём |
| **TC POM** | новый тест **сразу в POM**, карточка от user story (раньше карточки TC не было) |
| **RF POM** | переписать на POM тест, у которого была закрытая карточка TC; карточка от неё |

---

## 2. Один describe на спек

**Правило проекта: в спек-файле один `describe` на верхнем уровне** — по имени страницы. Несколько `describe` подряд (по одному на user story) — нельзя.

```typescript
test.describe("Home Page Tests", () => {
    test("TC_01.001.01 | Verify item creation", async ({ app }) => { /* ... */ });
    test("RF_02.003.01 | ...", async ({ app }) => { /* ... */ });
});
```

- `describe` — какая это страница. В `main`: `"Home Page Tests"`.
- Номера user story в `describe` больше нет. Откуда тест — видно по номеру карточки в имени теста (TC или RF).
- Имя теста — номер карточки и короткое название. Подробности — в карточке, «сочинение» в имени не нужно.

Единственное исключение — вложенный `describe` для последовательных тестов (раздел 13).

---

## 3. Тест — в спеке страницы, где проверка

**Тест лежит в спеке той страницы, на которой ассерт**, а не той, с которой начали. Начинаем почти всегда с главной (её открывает базовая фикстура).

| Что проверяем | Где ассерт | Спек |
|---|---|---|
| item появился в таблице | главная | `HomePage.spec.ts` |
| список типов на странице New Item | New Item | `NewItemPage.spec.ts` |
| после клика в footer открылась About Jenkins с правильным URL | About Jenkins | `AboutJenkinsPage.spec.ts` + класс `AboutJenkinsPage` |
| у ссылки в footer правильный `href` | любая страница — footer везде одинаковый | например, `HomePage.spec.ts` |

**Страниц Footer и Header не бывает.** Это компоненты, у них нет своего URL. Поэтому `FooterPage.spec.ts`, `FooterPage.ts`, `footerPageData.ts` — ошибка: тесты разносятся по спекам реальных страниц.

---

## 4. Папки для Configure и Status, страница ошибки

**Configure** — у каждого типа item своя страница. **Status** (страница item после создания) — тоже. Поэтому для них — папки:

```text
pageObjects/pages/
├── ConfigurePage/
│   ├── index.ts                   ← общий файл папки (сейчас называется ConfigurePage.ts)
│   ├── ConfigureFreestylePage.ts
│   └── ConfigurePipelinePage.ts
└── StatusPage/
    ├── StatusPipelinePage.ts
    └── StatusFolderPage.ts
```

- Главный файл папки называют **`index.ts`** — так принято для «начального» файла папки.
- Страницы `PipelinePage`, `FolderPage` и подобные — на самом деле страницы Status, их переносим в папку Status (её пока нет, имя — по аналогии с `ConfigurePage`).
- В `tests/` и `testData/` — такие же папки, чтобы структура везде совпадала.
- Папка `ConfigurePage/` в `main` уже есть, но общий файл в ней пока `ConfigurePage.ts`. `ConfigurePage.spec.ts` и `configurePageData.ts` нужно удалить, тесты и данные перенести в другие файлы. Лектор предложил одну RF-карточку на всю перестройку Configure: переименовать в `index.ts`, сделать папки в `tests/` и `testData/`, перенести файлы.

**Страница ошибки** (например, после переименования item в имя со спецсимволом) — скорее всего одна на все случаи. Её делают одним классом (`ErrorPage.ts` в `main` уже есть, пока пустой), а разный текст ошибки проверяют в тестах.

---

## 5. Данные: по страницам и глобальные

**Данные страницы используются только на этой странице.** `newItemPageData` — только для New Item, `homePageData` — только для главной. Брать в тесте Configure данные из `newItemPageData` нельзя.

**Если одни и те же данные нужны на нескольких страницах**, их выносят в общий файл. Например, имя item вводят на New Item, а потом проверяют на главной — это уже общие данные. Лектор сделал для этого файл `jobInfoData.ts` (раздел 10).

**Глобальный файл** — `testData/globalData.ts` (в `main` пока только комментарий «глобальные данные идут сюда»). Туда пока складываем всё, что повторяется на нескольких страницах:

- данные header и footer;
- тексты ошибок (спецсимволы в имени, неверный формат ссылки на GitHub и так далее).

Если файл разрастётся и станет непонятным — разобьём, например, вынесем `errorData`. Лектор: важно найти баланс — не плодить десятки мелких файлов, но и не сваливать всё в один.

Название файла подсказывает, что данные используются в нескольких местах. Поменял их — проверь все страницы, где они используются.

---

## 6. Чего не должно быть в классах и тестах

- **Ассертов в классах.** `expect` в `.ts`-файлах страниц и компонентов не бывает. Классы — для подготовки и действий, проверки — только в `.spec.ts`.
- **Абстрактных классов.** На проекте их нет.
- **Циклов, которые создают одно и то же много раз.** Цикл «для каждого типа item — создать item и проверить» лектор попросил убрать (почему — раздел 12). Цикл, который перебирает данные для одной проверки (например, разные спецсимволы в имени), — нормально.
- **Нескольких `describe` внутри цикла и `describe` внутри `describe`.**
- **Action-фикстур** вроде `createNewItem` или `navigateToHome` — раздел 7.

---

# Часть 2. Test flows вместо action-фикстур

## 7. Почему без action-фикстур

Напоминание (лекция 12.1): **state-фикстура** создаётся автоматически для каждого теста (`page`, `app`), **action-фикстура** — выполняет действие, когда её вызвали.

Лектор: **в POM action-фикстуры практически не используют.** Они были нужны до POM, когда других способов не было. В POM повторяющиеся куски кода оформляют **классами** (или функциями, утилитами). Фикстуры вроде `createNewItem` из проекта нужно убрать.

**Flow** (поток) — последовательность действий, которая переходит со страницы на страницу. Например, создание item: главная → New Item → OK. Такие flow кладут в отдельные классы в папке `POM/testFlows`.

Изменения архитектуры (новые flow и подобное) — только с ревью лектора: не мержить без его проверки.

---

## 8. CreateItemFlow

### Пример

`POM/testFlows/CreateItemFlow.ts`:

```typescript
import type { HomePage } from "@/POM/pageObjects/pages/HomePage";
import type { NewItemPage } from "@/POM/pageObjects/pages/NewItemPage";
import { SourceLink, ItemType } from "../testData/jobInfoData";

export class CreateItemFlow {
    constructor(
        private readonly homePage: HomePage,
        private readonly newItemPage: NewItemPage
    ) {}

    async createItem(sourceLink: SourceLink, itemName: string, itemType: ItemType): Promise<void> {
        if (sourceLink === SourceLink.CreateJobLink) {
            await this.homePage.clickCreateJobLink();
        } else {
            await this.homePage.clickNewItemLink();
        }

        await this.newItemPage.fillItemNameField(itemName);
        await this.newItemPage.selectItemType(itemType);
        await this.newItemPage.clickOkButton();
    }
}
```

- Flow не создаёт страницы сам: готовые объекты `HomePage` и `NewItemPage` приходят в конструктор (их передаёт `App`, раздел 11).
- Каждый шаг — уже существующий метод страницы. Новых локаторов во flow нет.
- `Promise<void>`: после OK мы уходим на другую страницу (правило из лекции 15).

### import type

`import type { HomePage }` импортирует **только тип**, не сам класс. Здесь классы нужны только как типы параметров конструктора — создавать их flow не будет. Если попытаться написать `new HomePage(...)` при `import type`, TypeScript не пропустит (проверено): `TS1361: 'HomePage' cannot be used as a value because it was imported using 'import type'`.

### Откуда начинать: параметр sourceLink

Студентка заметила: item создают не только через **New Item** в левой панели, но и через **Create a job** на пустой главной. Лектор: flow один и тот же, отличается только первый клик. Поэтому — параметр, откуда начать:

```typescript
export enum SourceLink {
    NewItemLink,
    CreateJobLink
}
```

В `HomePage` — новый локатор и метод для Create a job:

```typescript
createJobLink = () => this.page.locator(".empty-state-section a[href$='newJob']");

async clickCreateJobLink(): Promise<void> {
    await this.createJobLink().click();
}
```

Лектор: `if/else` здесь не самое изящное решение, потом можно переделать. Если бы варианты отличались не только началом, но и серединой и концом — это были бы уже разные flow.

---

## 9. Выбор типа item: selectItemType

В проекте был метод, который выбирал тип через `getByText(itemType)`. Лектор не одобрил.

- Найти элемент по тексту, а потом проверить его текст — «масло масляное». Тест «список типов правильный» с таким локатором бессмысленен.
- Плюс для Folder уже был отдельный локатор по классу — **два способа найти один элемент**. Так нельзя.

Решение: **один локатор по CSS-классу на каждый тип** и метод, который принимает тип и кликает нужный локатор.

```typescript
import { BasePage } from "./@components";
import { ItemTypeByName } from "../../testData/newItemPageData";
import { ItemType } from "@/POM/testData/jobInfoData";

export class NewItemPage extends BasePage {
    itemNameField = () => this.page.locator("#name");

    validationMessage = () => this.page.locator(".error");

    itemType = (itemType: ItemTypeByName) => this.page.getByText(itemType, { exact: true });

    // item type locators
    pipelineType = () => this.page.locator(".org_jenkinsci_plugins_workflow_job_WorkflowJob");
    freestyleProjectType = () => this.page.locator(".hudson_model_FreeStyleProject");
    multiConfigurationType = () => this.page.locator(".hudson_matrix_MatrixProject");
    folderType = () => this.page.locator(".com_cloudbees_hudson_plugins_folder_Folder");
    multibranchPipelineType = () =>
        this.page.locator(".org_jenkinsci_plugins_workflow_multibranch_WorkflowMultiBranchProject");
    organizationFolderType = () => this.page.locator(".jenkins_branch_OrganizationFolder");

    okButton = () => this.page.locator("#ok-button");

    async selectItemType(itemType: ItemType): Promise<this> {
        switch (itemType) {
            case ItemType.Pipeline:
                this.pipelineType().click();
                break;
            case ItemType.FreestyleProject:
                this.freestyleProjectType().click();
                break;
            case ItemType.MultiConfigurationProject:
                this.multiConfigurationType().click();
                break;
            case ItemType.Folder:
                this.folderType().click();
                break;
            case ItemType.MultibranchPipeline:
                this.multibranchPipelineType().click();
                break;
            case ItemType.OrganizationFolder:
                this.organizationFolderType().click();
                break;
        }

        return this;
    }

    // fillItemNameField, clickOkButton и методы для duplicate item — без изменений
}
```

**Уточнение (проверено): в `main` перед `click()` в `switch` нет `await`.** Метод `selectItemType` возвращается, не дождавшись клика. Пока элемент на месте, это обычно сходит с рук: следующие команды Playwright выполняются после клика. Но если локатор типа не найдётся, ошибки в этом месте не будет. На макете без нужного элемента `selectItemType` вернулся без ошибки, тест нажал OK без выбранного типа, и только в конце упал с невнятным `locator.click: Test ended`. Правильно — `await this.pipelineType().click();` в каждом `case`.

Длинные имена классов — из-за того, что типы item в Jenkins добавляют плагины.

- **`switch`** (оператор выбора) вместо цепочки `if`. После каждого `case` нужен `break`: без него выполнение «проваливается» в следующий `case`, и кликнулись бы несколько типов подряд.
- Тип остаётся на той же странице — `Promise<this>` и один `return this` в конце.
- **Порядок локаторов — как на странице**: Pipeline, Freestyle, Multi-configuration, Folder, Multibranch, Organization. Так легче искать.
- Старые локатор `itemType` (по тексту) и метод `clickItemType` в `main` пока остались — их используют старые тесты. Удаляются при рефакторинге.

---

## 10. jobInfoData: общие данные о job

Типы item нужны не только на New Item: на Configure, Status, может быть, на главной. Поэтому лектор вынес их из `newItemPageData` в отдельный файл. 

```typescript
// testData/jobInfoData.ts
import { faker } from "@faker-js/faker";

export enum SourceLink {
    NewItemLink,
    CreateJobLink
}

export enum ItemType {
    Pipeline,
    FreestyleProject,
    MultiConfigurationProject,
    Folder,
    MultibranchPipeline,
    OrganizationFolder
}

export const jobInfoData = {
    itemName: faker.word.noun()
};
```

- Enum **числовые**: значения не указаны, поэтому `ItemType.Pipeline` — это `0`, `FreestyleProject` — `1` и так далее. Для `switch` текст не нужен — важно только, какой это тип.
- Старый enum с текстами (`ItemTypeByName` в `newItemPageData.ts`: `"Freestyle project"`, `"Pipeline"`…) пока остался для старых тестов.
- Имя item тоже переехало сюда: его вводят на New Item, а проверяют на главной.

**Пробелы в имени item.** В проекте появился локатор, который заменял пробелы в имени на `%20`. Лектор попросил вернуть простой: `faker.word.noun()` даёт одно слово, пробелов нет. В `main` пока есть оба: старый `itemLinkWithName` и новый `itemName`. Пробелы кодируются как `%20` только в URL; имя в таблице проверяется как текст.

---

## 11. Flow в App и тест

### App

Чтобы не писать в каждом тесте `new CreateItemFlow(...)`, flow добавляют в `App`, как страницы:

```typescript
import { Page } from "@playwright/test";
import { CreateItemFlow } from "@/POM/testFlows/CreateItemFlow";
import { HomePage } from "./pages/HomePage";
import { NewItemPage } from "./pages/NewItemPage";
import { ConfigureFreestylePage } from "./pages/ConfigurePage/ConfigureFreestylePage";
// ... остальные страницы

export class App {
    // test flows
    private _createItemFlow: CreateItemFlow | null = null;

    // page props
    private _homePage: HomePage | null = null;
    private _newItemPage: NewItemPage | null = null;
    private _configureFrestylePage: ConfigureFreestylePage | null = null;
    // ...

    constructor(private readonly page: Page) {}

    // test flow getters
    get createItemFlow() {
        return (this._createItemFlow ??= new CreateItemFlow(this.homePage, this.newItemPage));
    }

    // page props getters
    get homePage() {
        return (this._homePage ??= new HomePage(this.page));
    }

    get newItemPage() {
        return (this._newItemPage ??= new NewItemPage(this.page));
    }

    get configureFreestylePage() {
        return (this._configureFrestylePage ??= new ConfigureFreestylePage(this.page));
    }
    // ...
}
```

- Комментарии `// test flows`, `// page props` — чтобы визуально отделить группы в длинном списке. Flow стоят первыми.
- В поле `_configureFrestylePage` опечатка (`Frestyle`), но геттер называется правильно — `configureFreestylePage`, тесты работают через него.
- Flow получает страницы через геттеры `this.homePage` и `this.newItemPage`, поэтому объекты страниц те же, что у теста.

### Тест

```typescript
import { test, expect, App } from "@/POM/fixtures/baseFixture";
import { SourceLink, ItemType, jobInfoData } from "@/POM/testData/jobInfoData";

test.describe("Home Page Tests", () => {
    test("TC_01.001.01 | Verify item creation", async ({ app }: { app: App }) => {
        await app.createItemFlow.createItem(
            SourceLink.NewItemLink,
            jobInfoData.itemName,
            ItemType.FreestyleProject
        );

        await app.configureFreestylePage.header.clickLogo();

        await expect(app.homePage.itemName()).toHaveText(jobInfoData.itemName);
    });
});
```

В `main` `test` в этом файле пока импортируется из `itemCreationFixtures` — потому что ниже лежат старые тесты с action-фикстурами. Под ними комментарий лектора: «все что ниже нужно переделать используя один describe!!!! и убрать циклы и обе фикстуры». Когда старые тесты переделают, импорт станет как выше — из `baseFixture`.

Проверено на макете: проходит; `SourceLink.CreateJobLink` с `ItemType.Folder` тоже работает.

- Создание item — **одна строка**, в любом тесте. Ни циклов, ни фикстур.
- После OK мы на Configure Freestyle — поэтому `app.configureFreestylePage.header.clickLogo()`.
- `itemName` в `HomePage` — локатор имени item в таблице главной (`#projectstatus .jenkins-table__link`).

**Тест, где item нужен как precondition.** Вызвать flow в начале теста. Нужно два item — вызвать дважды.

**Нужна ли отдельная action-фикстура «перейти на главную»?** Нет: это одна строка `header.clickLogo()`.

---

## 12. Нужно ли создавать item всех типов

Студенты спорили: раньше цикл в фикстуре создавал item каждого типа и проверял имя на главной. Позиция лектора:

- Тест «item создался и появился на главной» не зависит от типа. Проверять это для всех шести типов — много тестов в CI, которые ничего нового не проверяют (перед каждым тестом Jenkins всё равно очищается).
- **Важнее другое:** после создания item определённого типа ты попал на **правильную** страницу Configure, и на ней есть то, что должно быть у этого типа (у Freestyle есть одна кнопка, у Folder её нет). Такой тест пишут в спеке Configure, а на главную вообще не ходят.
- Если тесту тип не важен — можно взять любой или случайный.
- Если всё-таки нужен перебор, лектор предложил не `switch`, а массив объектов «тип + страница Configure» — и брать из него нужную пару (или случайную). Но сам считает такой тест ненужным.

---

# Часть 3. Тесты по порядку

Лектор: нам на проекте это, скорее всего, не понадобится — перед каждым тестом Jenkins очищается, тесты независимые. Показано, чтобы знать, что такая возможность есть.

## 13. Serial mode

Примеры этой части лектор оставил закомментированными в `POM/tests/_playground.spec.ts` («Playground Tests - not real tests»).

### Зачем

Обычно тесты не ждут друг друга (могут идти параллельно). Иногда нужно: второй тест запускается, **только если первый прошёл**. Например, если не открылась страница, нет смысла проверять то, что на ней.

### Базовый синтаксис

```typescript
test.describe("<страница> tests", () => {
    test.describe("<имя группы>", () => {
        test.describe.configure({ mode: "serial" });

        test("<тест 1>", async ({ app }) => { /* ... */ });
        test("<тест 2>", async ({ app }) => { /* ... */ });
    });
});
```

`test.describe.configure({ mode: "serial" })` — тесты этого `describe` идут строго по порядку. Если один упал, следующие **не запускаются**.

Поэтому serial-тесты кладут во **вложенный `describe`** — это единственный случай, когда `describe` внутри `describe` разрешён.

**Проверено:**

```text
✘  Item creation flow › step 1 fails
-  Item creation flow › step 2
-  Item creation flow › step 3
   1 failed, 2 did not run
```

Очистка Jenkins перед каждым тестом остаётся: второй тест начинает с нуля, просто после первого.

---

## 14. test.step

### Зачем

Разбить один тест на именованные шаги и проверять результат после каждого. Следующий шаг выполняется только после того, как прошёл предыдущий.

### Базовый синтаксис

```typescript
test("<имя>", async ({ page }) => {
    // общий код для всех шагов

    const результат = await test.step("<шаг 1>", async () => {
        // действия, ассерты
        return значение;
    });

    await test.step("<шаг 2>", async () => {
        // можно использовать результат шага 1
    });
});
```

### Пример лектора (выдуманный, в Jenkins такого нет)

Из `_playground.spec.ts`, там он закомментирован:

```typescript
test("create order and verify it appears in search", async ({ page }: { page: Page }) => {
    // Общий код
    const status: string = "My Status";
    const orederPage: OrderPage = new OrderPage(page);

    // step 1
    const createdOrderId = await test.step("submit new order and capture id", async () => {
        const id = await orederPage.submitNewOrder("laptop");
        expect(id).toBeTruthy();
        return id;
    });

    // step 2
    await test.step("search for created order", async () => {
        await orederPage.searchOrder(createdOrderId);
        await expect("locator").toBeVisible();
    });
});
```

- Шаг может **вернуть значение** (`return`), следующий шаг его использует.
- Между шагами ничего не очищается: страница, куки, созданные данные остаются.
- Студентка спросила, где писать общий код (например, взять имя из faker для всех шагов) — в начале теста, до шагов.

Лектор: так можно сделать проверку после каждого шага длинного flow (каждый шаг — свой ассерт). Например, дойти до Configure и по пути проверить, что кнопка ведёт куда надо. Но обычно длинный тест-кейс лучше разбить на несколько.

**Soft-ассерт в шаге.** С `expect.soft(...)` шаг отмечается упавшим, но следующий шаг **выполняется**. Сам тест в итоге всё равно красный. С обычным `expect` следующий шаг не выполняется. Лектор: `soft` здесь можно, но тогда теряется смысл «следующий шаг только после успешного».

| | Serial mode | test.step |
|---|---|---|
| Что это | несколько **тестов** | шаги **одного** теста |
| Очистка Jenkins между ними | да | нет |
| Передать значение дальше | нет | да, через `return` |
| Упал первый | остальные не запускаются | следующие шаги не выполняются |

---

# Часть 4. Вопросы

## 15. Локатор по тексту или CSS

Студентка спросила, как называть локаторы, если CSS-селектор нечитаемый (`.org_jenkinsci_plugins_workflow_job_WorkflowJob`).

- Селектор мы не контролируем: он такой, как сделал разработчик. Если бы разработчики добавили атрибуты вроде `data-qa="pipeline-type"`, CSS-локаторы были бы чистыми, но их в Jenkins нет.
- Контролируем **имя метода** — оно должно объяснять, что за элемент: `pipelineType`, а не `locator1`.

**Встроенный локатор по тексту** (`getByText`):

- для элемента, через который просто проходим (кликнуть и дальше), — можно;
- для элемента, текст которого будут проверять, — нельзя: найдём по тексту и проверим тот же текст;
- локатор один на всех, поэтому для важных элементов (как типы item) лучше не по тексту — тогда он подойдёт и для клика, и для проверки текста.

**Пример со страницей ошибки.** Переименовать item в `#test` → страница ошибки с текстом про недопустимый символ. На странице только `h1` и `p`. Варианты:

- `getByText("...unsafe character...")` + `toBeVisible()` — косвенно проверяет и текст, и видимость;
- `h1 + p` + `toHaveText(...)` — проверяет текст напрямую, но неизвестно, всегда ли на странице один `p`.

Лектор: хорошего варианта нет, все так себе; выбирайте, а на ревью можно обсудить. Сам склоняется к проверке текста, а не видимости: `toBeVisible()` проверяет меньше.

---

## 16. Почему методы не возвращают следующую страницу

Студент спросил, будет ли «улучшение»: метод-действие возвращает объект следующей страницы. Лектор: нет, это шаг назад. На прошлых потоках так делали и получили **циклическую зависимость** (circular dependency): страница A создаёт объект страницы B, а B — объект A, и код перестаёт работать. Поэтому о всех страницах знает только `App`, а тесты ходят между страницами через него.

---

## 17. Домашнее задание и что дальше

Отдельного ДЗ нет. По проекту:

- Flow лектор запушил. Теперь тесты с созданием item можно переписывать на `app.createItemFlow`. 
- Большой рефакторинг (убрать action-фикстуры, циклы, лишние `describe`, перенести в папки Configure/Status, `index.ts`). PR с изменениями архитектуры — на ревью лектору (написать в Slack).
- Глобальный файл `globalData.ts` лектор создал пустым — заполнять по мере необходимости.

**Четверг:** как запускать **smoke-тесты** (небольшой набор самых важных тестов) и **доступность** (accessibility — насколько сайтом могут пользоваться люди с нарушениями зрения, слуха, восприятия цвета).

**Дальше:** осталось два занятия — одно про API, второе пока свободное, можно предложить тему. Generics проходить не будут.

---

## 18. Шпаргалка и типичные ошибки

### Структура

```text
POM/
├── fixtures/baseFixture.ts
├── pageObjects/
│   ├── App.ts                     страницы + flows
│   └── pages/
│       ├── @components/           Header, Footer, index.ts
│       ├── ConfigurePage/         index.ts + Configure<Тип>Page.ts
│       ├── StatusPage/            Status<Тип>Page.ts (пока нет)
│       ├── HomePage.ts
│       └── NewItemPage.ts
├── testFlows/
│   └── CreateItemFlow.ts
├── testData/
│   ├── globalData.ts              header, footer, ошибки — всё общее
│   ├── jobInfoData.ts             ItemType, SourceLink, имя item
│   └── <страница>Data.ts          только для этой страницы
└── tests/
    └── <страница, где ассерт>.spec.ts   один describe "<Страница> tests"
```

### Flow

```typescript
// testFlows/CreateItemFlow.ts
export class CreateItemFlow {
    constructor(
        private readonly homePage: HomePage,
        private readonly newItemPage: NewItemPage
    ) {}

    async createItem(sourceLink: SourceLink, itemName: string, itemType: ItemType): Promise<void> {
        if (sourceLink === SourceLink.CreateJobLink) {
            await this.homePage.clickCreateJobLink();
        } else {
            await this.homePage.clickNewItemLink();
        }
        await this.newItemPage.fillItemNameField(itemName);
        await this.newItemPage.selectItemType(itemType);
        await this.newItemPage.clickOkButton();
    }
}

// App.ts
get createItemFlow() {
    return (this._createItemFlow ??= new CreateItemFlow(this.homePage, this.newItemPage));
}

// тест
await app.createItemFlow.createItem(SourceLink.NewItemLink, jobInfoData.itemName, ItemType.FreestyleProject);
```

### Serial и step

```typescript
test.describe("Item creation flow", () => {
    test.describe.configure({ mode: "serial" });
    test("тест 1", async ({ app }) => { /* ... */ });
    test("тест 2", async ({ app }) => { /* запустится, только если тест 1 прошёл */ });
});

test("один тест с шагами", async ({ page }) => {
    const id = await test.step("шаг 1", async () => { /* ... */ return 42; });
    await test.step("шаг 2", async () => { /* id доступен */ });
});
```

### Типичные ошибки

1. **Несколько `describe` в спеке.** Один — по странице; вложенный — только для serial.
2. **Номер user story в `describe`.** Теперь `describe` — имя страницы, номер карточки — в имени теста.
3. **Спек и класс для Footer или Header.** Таких страниц нет; тест — в спеке страницы, где ассерт.
4. **Тест в спеке страницы, с которой начали.** Нужно — где проверка.
5. **Данные другой страницы.** `newItemPageData` — только на New Item; общее — в `globalData` или `jobInfoData`.
6. **`expect` в классе страницы.** Только в `.spec.ts`.
7. **Action-фикстура для повторяющихся шагов.** В POM — flow-класс в `testFlows`.
8. **Цикл, который создаёт item всех типов.** Проверять тип — на странице Configure этого типа.
9. **Локатор по тексту для элемента, текст которого проверяют.** И второй локатор на тот же элемент.
10. **`switch` без `break`.** Выполнятся следующие `case`.
11. **`click()` без `await`.** Метод вернётся раньше клика, ошибка всплывёт не там (или не всплывёт).
12. **Configure или Status без папки.** Папка + `index.ts`.
13. **Мержить изменения архитектуры без ревью лектора.**
