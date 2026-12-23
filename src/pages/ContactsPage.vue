<template>
  <div class="page">
    <q-page padding>
      <h1 class="text-h5 q-mt-none">Контакты</h1>

      <q-list bordered separator>
        <q-item>
          <q-item-section avatar>
            <q-icon name="email" color="primary" size="md" />
          </q-item-section>

          <q-item-section>
            <q-item-label>Почта</q-item-label>
            <q-item-label caption>student@misis.com</q-item-label>
          </q-item-section>
        </q-item>

        <q-item>
          <q-item-section avatar>
            <q-icon name="phone" color="primary" size="md" />
          </q-item-section>

          <q-item-section>
            <q-item-label>Телефон</q-item-label>
            <q-item-label caption>+123456789</q-item-label>
          </q-item-section>
        </q-item>
      </q-list>
    </q-page>
  </div>
</template>

<style scoped>
.page {
  max-width: 720px;
  margin: 0 auto;
}
</style>
