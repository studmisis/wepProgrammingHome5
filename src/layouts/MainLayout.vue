<script setup>
import { ref } from "vue";

const leftDrawerOpen = ref(true);

const menuItems = [
  { title: "Students", icon: "school", path: "/" },
  { title: "Contacts", icon: "contacts", path: "/contacts" },
  { title: "Profile", icon: "person", path: "/profile" },
  { title: "Registration", icon: "app_registration", path: "/registration" },
  { title: "Courses", icon: "menu_book", path: "/courses" },
];
</script>

<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated>
      <q-toolbar>
        <q-btn
          flat
          dense
          round
          icon="menu"
          @click="leftDrawerOpen = !leftDrawerOpen"
        />

        <q-toolbar-title>Учебное приложение</q-toolbar-title>
      </q-toolbar>
    </q-header>

    <q-drawer v-model="leftDrawerOpen" show-if-above bordered>
      <q-list padding>
        <q-item
          v-for="item in menuItems"
          :key="item.path"
          clickable
          v-ripple
          :to="item.path"
          exact
        >
          <q-item-section avatar>
            <q-icon :name="item.icon" />
          </q-item-section>

          <q-item-section>
            {{ item.title }}
          </q-item-section>
        </q-item>
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>
