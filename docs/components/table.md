<script setup lang="ts">
import { ref } from 'vue'

const addIcon = '<svg viewBox="0 0 16 16" aria-hidden="true"><path d="M7 2h2v5h5v2H9v5H7V9H2V7h5z" /></svg>'
const refreshIcon = '<svg viewBox="0 0 16 16" aria-hidden="true"><path d="M13.5 2v4h-4l1.6-1.6A4.5 4.5 0 1 0 12.5 8H14a6 6 0 1 1-1.8-4.3L13.5 2z" /></svg>'

const columns = ref([
  { title: 'Имя', dataIndex: 'name', key: 'name', width: 160 },
  { title: 'Роль', dataIndex: 'role', key: 'role', width: 180 },
  { title: 'Команда', dataIndex: 'team', key: 'team', width: 140 },
])
const rows = [
  { key: 1, name: 'Анна', role: 'Аналитик', team: 'Core' },
  { key: 2, name: 'Никита', role: 'Разработчик', team: 'Platform' },
  { key: 3, name: 'Мария', role: 'Дизайнер', team: 'Product' },
]
const selected = ref<typeof rows>([])
</script>

# Table

Таблица с локальной пагинацией, выбором строк, панелью действий над выбранными объектами, изменением ширины и сохраняемым представлением колонок.

::: info Основа компонента
Компонент построен на [Table из Ant Design Vue](https://antdv.com/components/table).
:::

Кнопки «Добавить» и «Обновить» размещены в слоте `start` и показаны без обработчиков действий.

В демо можно перетаскивать границы заголовков для изменения ширины. Нажмите на шестерёнку над чекбоксом выбора строк, чтобы скрыть, вернуть или переставить столбцы. Нажатие «Сохранить» запишет настроенный вид в браузере, а «Сбросить вид» вернёт исходные столбцы.

<div class="demo">
  <Table
    v-model:columns="columns"
    v-model:selected-objects="selected"
    title="Команда"
    :data-source="rows"
    :pagination="false"
    :min-column-width="90"
    view-storage-key="docs-team-table-view"
    show-view-select
    :views="[
      { title: 'Основной вид', columns: columns },
      { title: 'Компактный вид', columns: columns.slice(0, 1) },
    ]"
  >
    <template #start>
      <Button type="default" :icon="addIcon">Добавить</Button>
      <Button type="default" :icon="refreshIcon" aria-label="Обновить" />
    </template>
    <template #selectedObjectsActions>
      <Button type="text" @click="selected = []">Снять выделение</Button>
    </template>
  </Table>
</div>

```vue
<script setup lang="ts">
import { ref } from 'vue'

const addIcon = '<svg viewBox="0 0 16 16" aria-hidden="true"><path d="M7 2h2v5h5v2H9v5H7V9H2V7h5z" /></svg>'
const refreshIcon = '<svg viewBox="0 0 16 16" aria-hidden="true"><path d="M13.5 2v4h-4l1.6-1.6A4.5 4.5 0 1 0 12.5 8H14a6 6 0 1 1-1.8-4.3L13.5 2z" /></svg>'
import { Button, Table } from '@minitwiks/nsmp-vue-components'

const columns = ref([
  { title: 'Имя', dataIndex: 'name', key: 'name', width: 160 },
  { title: 'Роль', dataIndex: 'role', key: 'role', width: 180 },
  { title: 'Команда', dataIndex: 'team', key: 'team', width: 140 },
])

const rows = [
  { key: 1, name: 'Анна', role: 'Аналитик', team: 'Core' },
  { key: 2, name: 'Никита', role: 'Разработчик', team: 'Platform' },
  { key: 3, name: 'Мария', role: 'Дизайнер', team: 'Product' },
]

const selected = ref<typeof rows>([])
</script>

<template>
  <Table
    v-model:columns="columns"
    v-model:selected-objects="selected"
    title="Команда"
    :data-source="rows"
    :pagination="false"
    :min-column-width="90"
    view-storage-key="docs-team-table-view"
    :views="[
      { title: 'Основной вид', columns: columns },
      { title: 'Компактный вид', columns: columns.slice(0, 1) },
    ]"
  >
    <template #start>
      <Button type="default" :icon="addIcon">Добавить</Button>
      <Button type="default" :icon="refreshIcon" aria-label="Обновить" />
    </template>
    <template #selectedObjectsActions>
      <Button type="text" @click="selected = []">Снять выделение</Button>
    </template>
  </Table>
</template>
```

## Действия над выбранными объектами

Слот `selectedObjectsActions` добавляет панель действий над выбранными строками. Отметьте строки в примере выше, чтобы увидеть панель со счётчиком выбранных объектов и кнопкой «Снять выделение».

Панель появляется между верхними инструментами таблицы и строками, только если передан слот и выбрана хотя бы одна строка. При снятии выделения со всех строк или при `:selectable="false"` она скрывается. Счётчик добавляется автоматически; панель использует `Alert` без иконки и кнопки закрытия.

Слот не передаёт параметры. Получайте выбранные записи через `v-model:selected-objects` и используйте их в обработчиках действий. Присваивание пустого массива снимает выделение:

```vue
<Table
  :columns="columns"
  :data-source="rows"
  v-model:selected-objects="selected"
>
  <template #selectedObjectsActions>
    <Button type="text" @click="selected = []">Снять выделение</Button>
  </template>
</Table>
```

Для действий в панели предполагается использование компонента [`Button`](/components/button) с `type="text"`: внутри неё такие кнопки отображаются с обычным начертанием.

## Расположение пагинации
Пагинацию можно разместить сверху, снизу или одновременно с обеих сторон таблицы. Передайте массив позиций в `pagination.position`. По умолчанию она отображается снизу слева (`['bottomLeft']`), по 20 строк на странице.

Чтобы полностью отключить пагинацию, передайте `:pagination="false"`.

| Расположение | `pagination.position` |
| --- | --- |
| Только сверху | `['topLeft']` |
| Только снизу | `['bottomLeft']` |
| Сверху и снизу | `['topLeft', 'bottomLeft']` |

## Изменение ширины столбцов

Ширину столбца можно изменить перетаскиванием его правой границы. Возможность включена по умолчанию и управляется prop `resizableColumns`. Ширина перераспределяется между текущим и следующим столбцами, поэтому отдельный маркер изменения размера не добавляется последнему столбцу.

При перетаскивании минимальная ширина определяется по заголовку и содержимому ячеек текущей страницы с учётом их отступов, но не может быть меньше `minColumnWidth` (по умолчанию `70` пикселей). Компонент ограничивает движение границы сразу с двух сторон: текущий и соседний столбцы не смогут стать уже допустимого минимума. Благодаря этому изменение ширины не ломает структуру таблицы и не схлопывает содержимое.

```vue
<Table
  :columns="columns"
  :data-source="rows"
  :min-column-width="90"
  resizable-columns
/>
```

Для отдельного столбца изменение ширины можно отключить с помощью `resizable: false`. После завершения перетаскивания компонент вызывает событие `columnResize` и обновляет `v-model:columns`.

## Сохраняемые виды отображения

Prop `viewStorageKey` включает настройку и сохранение вида таблицы. В окне настройки пользователь может:

- скрывать ненужные столбцы;
- возвращать скрытые столбцы;
- менять порядок столбцов перетаскиванием или кнопками со стрелками;
- сбрасывать вид к исходной конфигурации.

После нажатия «Сохранить» компонент записывает в `localStorage` выбранные столбцы, их правильный порядок и текущую ширину. При следующем открытии страницы вид восстанавливается автоматически. Для надёжного сопоставления сохранённых настроек каждому столбцу рекомендуется задавать стабильный уникальный `key`.

```vue
<Table
  v-model:columns="columns"
  :data-source="employees"
  view-storage-key="employees-table-view"
/>
```

Разным таблицам или независимым видам нужно передавать разные ключи. Если в коде позже появится новый столбец, которого не было в сохранённом состоянии, компонент сохранит существующий пользовательский порядок и добавит новый столбец после восстановленных.

Так же доступна возможность указания кастомных видов столцов, которые можно будет выбрать.

```vue
<Table
  v-model:columns="columns"
  :data-source="employees"
  show-view-select
  :views="[
    { title: 'Основной вид', columns: columns },
    { title: 'Компактный вид', columns: columns.slice(0, 1) },
  ]"
/>
```


## Основные props

| Prop | Тип | По умолчанию | Описание |
| --- | --- | --- | --- |
| `columns` | `TableColumn[]` | обязательный | Конфигурация колонок |
| `dataSource` | `Record[]` | `[]` | Строки таблицы |
| `rowKey` | `string \| ((record) => Key)` | `key` | Поле или функция для получения стабильного ключа строки |
| `childrenColumnName` | `string` | `children` | Поле с дочерними строками древовидной таблицы |
| `expandable` | `ExpandableConfig` | — | Настройки раскрытия строк: `defaultExpandAllRows`, `rowExpandable`, `indentSize`, `columnWidth` и другие |
| `pagination` | `false \| TablePaginationConfig` | 20 строк, снизу слева | Настройки пагинации; `position` задаёт размещение сверху и/или снизу, `false` отключает пагинацию |
| `selectable` | `boolean` | `true` | Выбор строк |
| `selectedObjects` | `TableRecord[]` | `[]` | Выбранные записи; поддерживает `v-model:selected-objects` |
| `resizableColumns` | `boolean` | `true` | Изменение ширины |
| `minColumnWidth` | `number` | `70` | Минимальная ширина |
| `viewStorageKey` | `string` | — | Сохранение порядка, видимости и ширины |
| `show-view-select` | `boolean` | `false` | Выпадающий список кастомных видов |
| `views` | `TableView[]` | `false` | Предзаполненные настройки отображения колонок |
| `title` | `string \| null` | `null` | Заголовок |

Доступны слоты `start`, `selectedObjectsActions`, `bodyCell`, `headerCell`, `emptyText`, `expandColumnTitle`, `expandedRowRender` и `summary`. Слот `start` содержит общие инструменты над таблицей, а `selectedObjectsActions` — действия над выбранными объектами (без параметров слота).

## События

| Событие | Аргументы | Описание |
| --- | --- | --- |
| `columnClick` | `key: Key` | Вызывается при нажатии на заголовок столбца. Передаёт `key`, `dataIndex` или индекс столбца |
| `columnResize` | `column: TableColumn`, `width: number`, `index: number` | Вызывается после завершения изменения ширины. Передаёт столбец, его новую ширину и индекс среди видимых столбцов |
| `update:columns` | `columns: TableColumn[]` | Передаёт обновлённую конфигурацию столбцов после изменения ширины, сохранения или сброса вида. Поддерживает `v-model:columns` |
| `update:selectedObjects` | `objects: TableRecord[]` | Передаёт выбранные строки после изменения выбора. Поддерживает `v-model:selected-objects` |

## Вложенные строки

Для древовидной таблицы добавьте массив `children` к родительской записи. Плоские наборы данных продолжают работать без изменений. Настройки раскрытия передаются через `expandable`.

```vue
<script setup lang="ts">
const rows = [
  {
    id: 'development',
    name: 'Разработка',
    children: [
      { id: 'frontend', name: 'Frontend' },
      {
        id: 'backend',
        name: 'Backend',
        children: [{ id: 'employee-1', name: 'Анна Смирнова' }],
      },
    ],
  },
]
</script>

<template>
  <Table
    :columns="columns"
    :data-source="rows"
    :expandable="{ defaultExpandAllRows: true, indentSize: 20 }"
    :pagination="false"
    row-key="id"
  />
</template>
```

Если данные используют другое поле, например `nodes`, укажите `children-column-name="nodes"`. Значение по умолчанию — `children`.


### Вложенные таблицы с разными столбцами

Если у каждого уровня своя структура данных и свои столбцы, размещайте отдельный `Table` в слоте `expandedRowRender`. Например, демо показывает цепочку «Подразделения → Сотрудники → Задачи → Файлы», где последняя таблица содержит кнопки действий в `bodyCell`.

В отличие от дерева с `children`, вложенная таблица получает собственные `columns`, `dataSource`, пагинацию и настройки выбора. Ниже — пример с двумя уровнями:

```vue
<script setup lang="ts">
import { Table } from '@minitwiks/nsmp-vue-components'
import type { TableColumn, TableRecord } from '@minitwiks/nsmp-vue-components'

const departmentColumns: TableColumn[] = [
  { title: 'Подразделение', dataIndex: 'name', key: 'name' },
]
const employeeColumns: TableColumn[] = [
  { title: 'Сотрудник', dataIndex: 'fullName', key: 'fullName' },
  { title: 'Должность', dataIndex: 'position', key: 'position' },
]
const departments = [
  {
    id: 'development',
    name: 'Разработка',
    employees: [
      { id: 'employee-1', fullName: 'Анна Смирнова', position: 'Frontend-разработчик' },
    ],
  },
  { id: 'design', name: 'Дизайн', employees: [] },
]

const getEmployees = (record: TableRecord): TableRecord[] =>
  record.employees as TableRecord[]
</script>

<template>
  <Table
    row-key="id"
    :columns="departmentColumns"
    :data-source="departments"
    :pagination="false"
    :selectable="false"
    view-storage-key="departments-table-view"
    :expandable="{
      defaultExpandAllRows: true,
      rowExpandable: record => getEmployees(record).length > 0,
    }"
  >
    <template #expandedRowRender="{ record }">
      <Table
        row-key="id"
        :columns="employeeColumns"
        :data-source="getEmployees(record)"
        :pagination="false"
        :selectable="false"
        :resizable-columns="false"
        size="small"
      />
    </template>
  </Table>
</template>
```

`rowExpandable` скрывает возможность раскрытия для записей без дочерних данных, а `defaultExpandAllRows` задаёт раскрытие строк при начальном отображении. Для следующих уровней повторите вложение через `expandedRowRender`. Ключи строк должны быть уникальны в пределах соответствующей таблицы.

В примере выбор и пагинация отключены отдельно на каждом уровне. Изменение ширины вложенной таблицы также отключено; если ей нужны сохраняемые настройки столбцов, передайте собственный `viewStorageKey`.

### Слоты раскрытия

| Слот | Параметры | Назначение |
| --- | --- | --- |
| `expandedRowRender` | `{ record, index, indent, expanded }` | Содержимое раскрытой строки, в том числе вложенная таблица |
| `expandColumnTitle` | — | Заголовок столбца с кнопками раскрытия |

Ширину столбца раскрытия можно задать через `expandable.columnWidth`, а заголовок — через слот:

```vue
<Table
  :columns="columns"
  :data-source="rows"
  :expandable="{ columnWidth: 120 }"
>
  <template #expandColumnTitle>Подробности</template>
  <template #expandedRowRender="{ record }">
    {{ record.description }}
  </template>
</Table>
```
