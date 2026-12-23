<script setup>
import { ref } from "vue";

const formRef = ref(null);

const name = ref("");
const email = ref("");
const age = ref(null);
const agreed = ref(false);

const submittedData = ref(null);

const nameRules = [
  (val) => (val && val.trim().length >= 2) || "Минимум 2 символа",
];

const emailRules = [
  (val) =>
    (val && val.includes("@") && val.includes(".")) ||
    "Введите корректную почту",
];

const ageRules = [
  (val) => (val >= 18 && val <= 100) || "Возраст должен быть от 18 до 100",
];

function submitForm() {
  submittedData.value = {
    name: name.value,
    email: email.value,
    age: age.value,
  };
}

function resetForm() {
  name.value = "";
  email.value = "";
  age.value = null;
  agreed.value = false;
  submittedData.value = null;
}
</script>

<template>
  <div class="page">
    <q-page padding>
      <h1 class="text-h5 q-mt-none">Регистрация</h1>

      <q-card bordered style="max-width: 500px">
        <q-card-section>
          <q-form ref="formRef" @submit="submitForm" @reset="resetForm">
            <q-input
              v-model="name"
              label="Имя"
              outlined
              class="q-mb-md"
              :rules="nameRules"
              lazy-rules
            />

            <q-input
              v-model="email"
              label="Почта"
              outlined
              class="q-mb-md"
              :rules="emailRules"
              lazy-rules
            />

            <q-input
              v-model.number="age"
              type="number"
              label="Возраст"
              outlined
              class="q-mb-md"
              :rules="ageRules"
              lazy-rules
            />

            <q-toggle
              v-model="agreed"
              label="Согласен с условиями"
              class="q-mb-md"
            />

            <div class="row q-gutter-sm">
              <q-btn
                type="submit"
                label="Отправить"
                color="primary"
                :disable="!agreed"
              />

              <q-btn type="reset" label="Очистить" color="secondary" flat />
            </div>
          </q-form>
        </q-card-section>
      </q-card>

      <q-banner
        v-if="submittedData"
        rounded
        class="bg-green-2 text-green-10 q-mt-md"
        style="max-width: 500px;"
      >
        <div class="text-weight-bold">Регистрация прошла успешно!</div>
        Имя: {{ submittedData.name }}<br />
        Почта: {{ submittedData.email }}<br />
        Возраст: {{ submittedData.age }}
      </q-banner>
    </q-page>
  </div>
</template>

<style scoped>
.page {
  max-width: 720px;
  margin: 0 auto;
}
</style>
