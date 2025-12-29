# Тестування та налаштування збірки

## 1. Тестування функції "Show chat users"

### Чи можна протестувати без авторизації?

**Відповідь: Частково, але для повної перевірки потрібна мануальна перевірка.**

### Варіанти тестування:

#### ✅ **Можна протестувати автоматично (Unit тести):**
- Логіку фільтрації користувачів
- Обробку помилок
- Роботу з базою даних (через моки)

**Приклад unit тесту:**
```kotlin
@Test
fun testFilterChatUsers() {
    val selectedAuthors = setOf(recipientId1, recipientId2)
    val allUsers = listOf(recipientId1, recipientId2, recipientId3, recipientId4)
    val filtered = allUsers.filter { it !in selectedAuthors }
    
    assertEquals(2, filtered.size)
    assertTrue(filtered.contains(recipientId3))
    assertTrue(filtered.contains(recipientId4))
}
```

#### ⚠️ **Потрібна мануальна перевірка:**
- UI відображення кнопки в ActionMode меню
- Показ pop-up з користувачами
- Поведінка в реальних чатах (індивідуальних та групових)
- Інтеграція з існуючим UI

### Як мануально протестувати:

1. **Запустіть debug build на телефоні:**
   ```bash
   ./gradlew installPlayProdDebug
   ```

2. **Створіть тестовий чат:**
   - Відкрийте Signal
   - Створіть груповий чат з кількома учасниками
   - Або використайте існуючий чат

3. **Перевірте функцію:**
   - Виберіть повідомлення (довгий клік → "Select")
   - Перевірте, що з'явилася кнопка з іконкою людини
   - Натисніть на неї
   - Перевірте, що pop-up показує правильних користувачів

4. **Тестові сценарії:**
   - ✅ Індивідуальний чат (має показати іншого учасника)
   - ✅ Груповий чат з одним вибраним повідомленням
   - ✅ Груповий чат з кількома вибраними повідомленнями від різних авторів
   - ✅ Груповий чат, де всі вибрані повідомлення від одного автора

---

## 2. Налаштування для встановлення поруч з існуючим Signal

### Що було зроблено:

✅ **Додано `applicationIdSuffix = ".dev"` для debug build**

**Файл:** `app/build.gradle.kts` (рядок 297)

```kotlin
getByName("debug") {
    // ... інші налаштування ...
    
    // Add suffix to install alongside production Signal app
    applicationIdSuffix = ".dev"
    
    buildConfigField("String", "BUILD_VARIANT_TYPE", "\"Debug\"")
}
```

### Результат:

- **Оригінальний Signal:** `org.thoughtcrime.securesms`
- **Ваша версія (debug):** `org.thoughtcrime.securesms.dev`

Тепер обидва застосунки можуть бути встановлені одночасно на одному пристрої!

### Додатково (опціонально): Змінити назву застосунку

Якщо хочете, щоб застосунок мав іншу назву на екрані:

1. **Додайте новий рядок в `app/src/main/res/values/strings.xml`:**
   ```xml
   <string name="app_name_dev">Signal Dev</string>
   ```

2. **Створіть `app/src/main/res/values-debug/strings.xml`:**
   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <resources>
       <string name="app_name">Signal Dev</string>
   </resources>
   ```

   Або використайте buildConfigField для динамічної зміни.

### Як зібрати та встановити:

```bash
# Зібрати debug APK
./gradlew assemblePlayProdDebug

# Або встановити безпосередньо на пристрій
./gradlew installPlayProdDebug
```

### Важливо:

⚠️ **Release build все ще матиме той самий applicationId!**

Якщо потрібно змінити і для release:
```kotlin
getByName("release") {
    // ...
    applicationIdSuffix = ".dev"  // або інший суфікс
}
```

---

## Підсумок

### Тестування:
- ✅ Unit тести можна написати для логіки
- ⚠️ UI потрібно перевіряти мануально
- ✅ Використовуйте debug build для тестування

### Встановлення:
- ✅ Debug build тепер встановлюється поруч з оригінальним Signal
- ✅ ApplicationId: `org.thoughtcrime.securesms.dev`
- ✅ Можна встановити обидва застосунки одночасно

### Наступні кроки:
1. Запустіть debug build на телефоні
2. Мануально перевірте функцію "Show chat users"
3. Перевірте різні сценарії (індивідуальні/групові чати)
4. Напишіть unit тести для логіки (опціонально)


