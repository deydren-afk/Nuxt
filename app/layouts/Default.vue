<template>
  <div>
    <v-app>


      <v-navigation-drawer
       
      >
        <v-list>
          <v-list-item
            prepend-avatar="https://randomuser.me/api/portraits/women/85.jpg"
            subtitle="tdeydren@gmail.com"
            title="Deydren Taju"
          ></v-list-item>
        </v-list>


        <v-divider></v-divider>


        <v-list density="compact" nav>
          <v-list-item to="/" prepend-icon="mdi-view-dashboard" title="Dashboard" value="myfiles"></v-list-item>
          <v-list-item to="/inventory" prepend-icon="mdi-cart-outline" title="Inventories" value="shared"></v-list-item>
          <v-list-item to="/category" prepend-icon="mdi-invoice-list-outline" title="Categories" value="starred"></v-list-item>
          <v-list-item prepend-icon="mdi-star" title="Users" value="starred"></v-list-item>
        </v-list>
      </v-navigation-drawer>


      <v-main style="height: 250px"></v-main>
      <v-app-bar :elevation="2">
  <template v-slot:prepend>
    <v-app-bar-nav-icon></v-app-bar-nav-icon>
  </template>


  <v-app-bar-title>Application Bar</v-app-bar-title>
</v-app-bar>
      <v-main>
        <v-container>
    <slot />
        </v-container>
      </v-main>
    </v-app>
  </div>
</template>


<script lang="ts" setup>


</script>


<style>


</style>
