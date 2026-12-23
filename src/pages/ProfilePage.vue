<script setup>
import { ref } from "vue";

const isSubscribed = ref(false);

function toggleSubscription() {
  isSubscribed.value = !isSubscribed.value;
}
</script>

<template>
  <div class="page">
    <q-page padding>
      <h1 class="text-h5 q-mt-none">Профиль</h1>

      <q-card bordered style="max-width: 400px">
        <q-card-section>
          <div class="text-h5">Иван Иванов</div>
          <div class="text-subtitle2 text-grey">Frontend-разработчик</div>
        </q-card-section>

        <q-card-section>
          <div class="text-subtitle1 q-mb-sm">Навыки</div>

          <div class="row q-gutter-md">
            <q-icon name="code" size="md" color="primary" />
            <q-icon name="terminal" size="md" color="primary" />
            <q-icon name="javascript" size="md" color="primary" />
          </div>
        </q-card-section>

        <q-card-actions>
          <q-btn
            :label="isSubscribed ? 'Вы подписаны' : 'Подписаться'"
            :color="isSubscribed ? 'positive' : 'primary'"
            :icon="isSubscribed ? 'check' : 'person_add'"
            @click="toggleSubscription"
          />

          <q-btn label="Написать" color="secondary" icon="mail" />
        </q-card-actions>
      </q-card>
    </q-page>
  </div>
</template>

<style scoped>
.page {
  max-width: 720px;
  margin: 0 auto;
}
</style>
