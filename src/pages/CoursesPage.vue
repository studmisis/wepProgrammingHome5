<script setup>
import { ref } from "vue";

const courses = ref([
  { id: 1, title: "Vue", category: "Front" },
  { id: 2, title: "JS", category: "Front" },
  { id: 3, title: "HTML", category: "Front" },
  { id: 4, title: "Node", category: "Back" },
  { id: 5, title: "CSS", category: "Front" },
  { id: 6, title: "SQL", category: "Bd" },
]);
</script>

<template>
  <div class="page">
    <q-page padding>
      <h1 class="text-h5 q-mt-none">Курсы ({{ courses.length }})</h1>

      <div class="row q-col-gutter-md">
        <div
          v-for="course in courses"
          :key="course.id"
          class="col-12 col-sm-6 col-md-4"
        >
          <q-card bordered>
            <q-card-section>
              <div class="text-h6">{{ course.title }}</div>
              <div class="text-caption text-grey">
                {{ course.category }}
              </div>
            </q-card-section>
          </q-card>
        </div>
      </div>
    </q-page>
  </div>
</template>

<style scoped>
.page {
  max-width: 720px;
  margin: 0 auto;
}
</style>
