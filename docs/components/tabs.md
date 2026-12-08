<script setup lang="ts">
const items = [
  { key: 'overview', label: 'Обзор' },
  { key: 'history', label: 'История', badge: 3 },
  { key: 'settings', label: 'Настройки', disabled: true },
]
</script>

# Tabs

Типизированные вкладки с именованными слотами для содержимого.

::: info Основа компонента
Компонент построен на [Tabs из Ant Design Vue](https://antdv.com/components/tabs).
:::

<div class="demo">
  <Tabs :items="items">
    <template #overview>
      <div class="section">Общая информация об объекте.</div>
    </template>
    <template #history>
      <div class="section">История изменений.</div>
    </template>
  </Tabs>
</div>

```vue
<script setup lang="ts">
import { Tabs } from '@minitwiks/nsmp-vue-components'

const items = [
  { key: 'overview', label: 'Обзор' },
  { key: 'history', label: 'История', badge: 3 },
  { key: 'settings', label: 'Настройки', disabled: true },
]
</script>

<template>
  <Tabs :items="items">
    <template #overview>
      <div class="section">Общая информация об объекте.</div>
    </template>
    <template #history>
      <div class="section">История изменений.</div>
    </template>
  </Tabs>
</template>

<style scoped>
.section {
  padding: 15px;
}
</style>
```

## Значение рядом с подписью вкладки

Поле `badge` в элементе `items` принимает строку или число. Значение отображается в скобках после `label`: например, `{ key: 'history', label: 'История', badge: 3 }` создаёт подпись «История (3)». В примере выше показана такая вкладка.

Это часть текстовой подписи, а не отдельный компонент Badge. Число `0`, пустая строка и отсутствие `badge` оставляют только `label`; строка `'0'` отображается как `(0)`.

### Поля TabItem

| Поле | Тип | Описание |
| --- | --- | --- |
| `key` | `string \| number` | Обязательный ключ вкладки |
| `label` | `string` | Обязательная подпись вкладки |
| `badge` | `string \| number` | Дополнительное значение в скобках после подписи |
| `disabled` | `boolean` | Отключает вкладку |
| `forceRender` | `boolean` | Рендерит содержимое до первого открытия вкладки |
| `slot` | `string` | Имя слота содержимого; по умолчанию `String(key)` |

Содержимое вкладки передавайте через соответствующий именованный слот. Например, для `{ key: 'history', label: 'История', slot: 'historyContent' }` используйте `<template #historyContent>`. Слот получает `{ active, item }`; обычное содержимое без именованного слота не выводится.

## Активная вкладка

Компонент сам хранит активную вкладку в реактивном состоянии. По умолчанию выбирается `items[0]?.key`, поэтому объявлять `ref` и передавать `v-model:active-key` не требуется. Если `items` изначально пустой, первая вкладка выбирается после появления элементов.

Чтобы начать с другой вкладки, передайте `default-tab`:

```vue
<Tabs :items="items" default-tab="history" />
```

Для управления из родительского компонента по-прежнему доступен `v-model:active-key`:

```vue
<script setup lang="ts">
import { ref } from 'vue'

const activeTab = ref('history')
</script>

<template>
  <Tabs v-model:active-key="activeTab" :items="items" />
</template>
```

Явный `activeKey` имеет приоритет над `defaultTab`. Метод `home()` возвращает к `defaultTab`, а если он не задан — к первой вкладке.

## Основные props

| Prop | Тип | По умолчанию |
| --- | --- | --- |
| `items` | `TabItem[]` | обязательный |
| `activeKey` | `string \| number` | Внутреннее реактивное состояние |
| `defaultTab` | `string \| number` | `items[0]?.key` |
| `type` | Ant Tabs type | `'card'` |
| `tabPosition` | Ant Tabs position | `'top'` |

Методы `set(key)` и `home()` доступны через template ref. Компонент отправляет `change`, `tabClick` и `update:activeKey`.


<style scoped>
.section {
  padding: 15px;
}
</style>
