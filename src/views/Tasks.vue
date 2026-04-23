<template>
  <div class="tasks-container">
    <h1 class="page-title">📋 Задания</h1>
    
    <div class="tasks-grid">
      <!-- Задание 3 -->
      <div class="task-card">
        <h3>Задание 3</h3>
        <div class="task-content">
          <p class="hello-world">Hello, World!</p>
        </div>
      </div>

      <!-- Задание 4 -->
      <div class="task-card">
        <h3>Задание 4</h3>
        <div class="task-content">
          <p>john</p>
          <p>smit</p>
        </div>
      </div>

      <!-- Задание 5 -->
      <div class="task-card">
        <h3>Задание 5</h3>
        <div class="task-content">
          <a href="#" class="task-link">page</a>
        </div>
      </div>

      <!-- Задание 6 -->
      <div class="task-card">
        <h3>Задание 6</h3>
        <div class="task-content">
          <p class="big-number">25</p>
          <p class="big-number">6</p>
        </div>
      </div>

      <!-- Задание 7 -->
      <div class="task-card">
        <h3>Задание 7</h3>
        <div class="task-content">
          <p>x</p>
          <p>y</p>
          <p>z</p>
          <p class="big-number">6</p>
        </div>
      </div>

      <!-- Задание 8 -->
      <div class="task-card">
        <h3>Задание 8</h3>
        <div class="task-content">
          <p class="big-number">6</p>
        </div>
      </div>

      <!-- Задание 9 -->
      <div class="task-card">
        <h3>Задание 9</h3>
        <div class="task-content">
          <button @click="showDate" class="small-btn">Показать дату</button>
        </div>
      </div>

      <!-- Задание 10 -->
      <div class="task-card">
        <h3>Задание 10</h3>
        <div class="task-content">
          <button @mouseover="showHello" class="small-btn">Наведи курсор</button>
        </div>
      </div>

      <!-- Задание 11 -->
      <div class="task-card">
        <h3>Задание 11</h3>
        <div class="task-content">
          <button @click="showSum" class="small-btn">Показать сумму</button>
        </div>
      </div>

      <!-- Задание 12 -->
      <div class="task-card">
        <h3>Задание 12</h3>
        <div class="task-content">
          <button @click="showCurrentDay" class="small-btn">Показать день недели</button>
        </div>
      </div>

      <!-- Задание 13 -->
      <div class="task-card">
        <h3>Задание 13</h3>
        <div class="task-content">
          <p>2² = <strong>4</strong></p>
          <p>3² = <strong>9</strong></p>
        </div>
      </div>

      <!-- Задание 14 -->
      <div class="task-card">
        <h3>Задание 14</h3>
        <div class="task-content">
          <p class="editable-text">{{ editableText }}</p>
          <div class="button-group">
            <button @click="editableText = 'Начальный текст'" class="small-btn">Сброс</button>
            <button @click="editableText = 'Текст 1'" class="small-btn">Текст 1</button>
            <button @click="editableText = 'Текст 2'" class="small-btn">Текст 2</button>
          </div>
        </div>
      </div>

      <!-- Задание 15 -->
      <div class="task-card">
        <h3>Задание 15</h3>
        <div class="task-content">
          <p>💰 Цена: <strong>{{ price }} ₽</strong></p>
          <p>📦 Количество: <strong>{{ quantity }}</strong></p>
          <p>💵 Итого: <strong>{{ price * quantity }} ₽</strong></p>
          <button @click="changePrice" class="small-btn">Изменить цену (150₽)</button>
        </div>
      </div>

      <!-- Задание 16 -->
      <div class="task-card">
        <h3>Задание 16</h3>
        <div class="task-content">
          <a href="#" class="warning-link" @click.prevent="showWarning">Не переходи по ссылке</a>
          <button @click="showClickMessage" class="small-btn">Нажми меня один раз</button>
        </div>
      </div>

      <!-- Задание 17 -->
      <div class="task-card">
        <h3>Задание 17</h3>
        <div class="task-content">
          <p v-if="visible" class="visible-text">Этот абзац отображается, если visible равно true</p>
          <button @click="toggleVisible" class="small-btn">Показать/Скрыть</button>
        </div>
      </div>

      <!-- Задание 18 -->
      <div class="task-card">
        <h3>Задание 18</h3>
        <div class="task-content">
          <input type="text" v-model="inputText" placeholder="Введите текст" class="task-input">
          <p>Вы ввели: <strong>{{ inputText || '...' }}</strong></p>
        </div>
      </div>

      <!-- Задание 19.1 -->
      <div class="task-card">
        <h3>Задание 19.1</h3>
        <div class="task-content">
          <p v-if="showParagraph" class="visible-text">Этот абзац появляется по кнопке!</p>
          <button @click="showParagraph = !showParagraph" class="small-btn">Показать/Скрыть абзац</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// Задание 9
const showDate = () => {
  alert(new Date().toLocaleDateString());
};

// Задание 10
const showHello = () => {
  alert('Привет!');
};

// Задание 11
const showSum = () => {
  alert('1 + 2 = 3');
};

// Задание 12
const showCurrentDay = () => {
  const days = ['Воскресенье', 'Понедельник', 'Вторник', 'Среда', 'Четверг', 'Пятница', 'Суббота'];
  alert(days[new Date().getDay()]);
};

// Задание 14
const editableText = ref('Начальный текст');

// Задание 15
const price = ref(100);
const quantity = ref(5);
const changePrice = () => {
  price.value = 150;
};

// Задание 16
const showWarning = () => {
  alert('Не переходи по ссылке! Это предупреждение.');
};
const showClickMessage = () => {
  alert('Ты нажал на кнопку!');
};

// Задание 17
const visible = ref(true);
const toggleVisible = () => {
  visible.value = !visible.value;
};

// Задание 18
const inputText = ref('');

// Задание 19.1
const showParagraph = ref(false);
</script>

<style scoped>
.tasks-container {
  padding: 20px 0;
}

.page-title {
  text-align: center;
  font-size: 2rem;
  margin-bottom: 40px;
  color: white;
  font-weight: 500;
}

/* СЕТКА 3 КОЛОНКИ */
.tasks-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.task-card {
  background: #1f1f1f;
  border-radius: 20px;
  padding: 24px;
  transition: all 0.25s ease;
  border: 1px solid #2c2c2c;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
}

.task-card:hover {
  transform: translateY(-4px);
  border-color: #2b9cff40;
  background: #232323;
}

.task-card h3 {
  font-size: 1.2rem;
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 2px solid #333;
  color: #2b9cff;
  font-weight: 600;
}

.task-content {
  color: #d9d9d9;
  line-height: 1.6;
  font-size: 14px;
}

.hello-world {
  font-size: 1.5rem;
  font-weight: bold;
  text-align: center;
  color: #2b9cff;
  margin: 10px 0;
}

.big-number {
  font-size: 1.8rem;
  font-weight: bold;
  color: #2b9cff;
  margin: 5px 0;
}

.task-link {
  color: #2b9cff;
  text-decoration: none;
  font-weight: 500;
}

.task-link:hover {
  text-decoration: underline;
}

.warning-link {
  color: #ff6b6b;
  text-decoration: none;
  font-weight: 500;
  display: block;
  margin-bottom: 12px;
}

.warning-link:hover {
  text-decoration: underline;
}

.small-btn {
  background: #2b9cff;
  border: none;
  color: white;
  padding: 8px 18px;
  border-radius: 30px;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  margin-top: 8px;
  margin-right: 8px;
  transition: all 0.2s ease;
}

.small-btn:hover {
  background: #3ea5ff;
  transform: translateY(-1px);
}

.button-group {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 10px;
}

.editable-text {
  background: #2a2a2a;
  padding: 10px;
  border-radius: 12px;
  margin: 10px 0;
  text-align: center;
  font-weight: 500;
  color: #fff;
}

.visible-text {
  background: #1a3a2a;
  border-left: 3px solid #4caf50;
  padding: 10px;
  border-radius: 12px;
  margin: 10px 0;
  color: #a5d6a7;
}

.task-input {
  background: #2c2c2c;
  border: 1px solid #3a3a3a;
  color: white;
  padding: 10px 15px;
  border-radius: 30px;
  width: 100%;
  margin: 10px 0;
  font-size: 14px;
}

.task-input:focus {
  outline: none;
  border-color: #2b9cff;
}

strong {
  color: #2b9cff;
}

/* Адаптив */
@media (max-width: 1000px) {
  .tasks-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 650px) {
  .tasks-grid {
    grid-template-columns: 1fr;
  }
  
  .page-title {
    font-size: 1.5rem;
  }
}
</style>