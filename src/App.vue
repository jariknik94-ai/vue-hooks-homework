<template>
  <div class="container">
    <!-- Текст появляется после загрузки страницы -->
    <h1>{{ message }}</h1>

    <!-- Иконка -->
    <p class="icon">{{ icon }}</p>

    <!-- Кнопка смены иконки -->
    <button @click="changeIcon">
      Сменить иконку
    </button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      // Пустое сообщение
      message: "",

      // Начальная иконка
      icon: "🌙",
    };
  },

  // Хук mounted
  // Срабатывает после загрузки компонента
  mounted() {
    this.message = "Добро пожаловать!";
  },

  methods: {
    // Метод смены иконки
    changeIcon() {
      this.icon = this.icon === "🌙" ? "☀️" : "🌙";
    },
  },

  // Хук updated
  // Срабатывает после обновления данных
  updated() {
    console.log("Иконка обновлена:", this.icon);
  },
};
</script>

<style>
.container {
  text-align: center;
  margin-top: 50px;
  font-family: Arial, sans-serif;
}

.icon {
  font-size: 60px;
  margin: 20px 0;
}

button {
  padding: 10px 20px;
  font-size: 18px;
  cursor: pointer;
}
</style>