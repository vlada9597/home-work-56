# 🧩Home-work-55  
## Тема: Асинхронні операції в Node.js (process.nextTick, setImmediate, setTimeout)

---

### 📖 Мета роботи
Демонстрація порядку виконання асинхронних операцій у Node.js та ознайомлення з принципами роботи циклу подій (Event Loop).

---

### 🧠 Завдання
Розробити функцію **`asyncOperationDemo(callback)`**, яка:
- Використовує `process.nextTick`, `setImmediate` та `setTimeout`.
- Демонструє порядок виконання асинхронних операцій у Node.js.
- Логує етапи виконання.
- Викликає callback-функцію після завершення кожної асинхронної дії.

---

### ⚙️ Реалізація

#### Файл: `main.js`
console.log('#55. JavaScript homework example file');

// Функція демонструє порядок виконання асинхронних викликів Node.js
function asyncOperationDemo(callback) {
  console.log('Перший виклик');

  // process.nextTick виконується після поточного стеку
  process.nextTick(() => {
    console.log('Виконано nextTick');
    callback('nextTick');
  });

  // setImmediate виконується в кінці поточного циклу подій
  setImmediate(() => {
    console.log('Виконано setImmediate');
    callback('setImmediate');
  });

  // setTimeout(0) виконується після поточного циклу
  setTimeout(() => {
    console.log('Виконано setTimeout');
    callback('setTimeout');
  }, 0);

  console.log('Останній виклик');
}

// Виклик функції
asyncOperationDemo(operation => {
  console.log(`Завершено виконання: ${operation}`);
});

// Експорт для тестування (Jest)
export { asyncOperationDemo };

----------------

🧩 Пояснення роботи
1. process.nextTick
Виконується після поточного стеку викликів.

Має найвищий пріоритет серед асинхронних функцій.

2. setTimeout(callback, 0)
Планується на наступну ітерацію циклу подій.

Виконується після всіх nextTick і перед setImmediate.

3. setImmediate(callback)
Виконується в кінці поточного циклу подій, після I/O операцій.

📊 Очікуваний результат виконання
При запуску програми у терміналі :

#55. JavaScript homework example file
Перший виклик
Останній виклик
Виконано nextTick
Завершено виконання: nextTick
Виконано setTimeout
Завершено виконання: setTimeout
Виконано setImmediate
Завершено виконання: setImmediate


📝 Порядок між setTimeout і setImmediate може дещо відрізнятись залежно від версії Node.js, але зазвичай setTimeout виконується раніше.

🧪 Приклад тесту (Jest)

import { asyncOperationDemo } from './main.js';

test('callback викликається для всіх асинхронних операцій', done => {
  const results = [];

  asyncOperationDemo(op => {
    results.push(op);
    if (results.length === 3) {
      expect(results).toContain('nextTick');
      expect(results).toContain('setImmediate');
      expect(results).toContain('setTimeout');
      done();
    }
  });
});

🚀 Як запустити проект
Відкрити термінал у директорії проєкту.

Виконати команду:

node main.js

Переглянути вивід у консолі.


різницю між process.nextTick, setTimeout, і setImmediate;

основи циклу подій (Event Loop);

практику роботи з callback-функціями та логуванням у Node.js.

