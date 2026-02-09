<template>
  <v-app>
    
     <v-navigation-drawer v-model="drawer" :rail="rail" permanent >
        <template v-slot:prepend>
          <v-list-item
            lines="two"
            prepend-avatar="https://static.wikia.nocookie.net/ageofempires/images/1/14/AoMRT_Greek_Zeus.webp/revision/latest/scale-to-width/360?cb=20250701110532"
            subtitle="Logged in"
            title="justine"
          ></v-list-item>
        </template>

        <v-divider></v-divider>

        <v-list density="compact" nav>
          <v-list-item prepend-icon="mdi-home-city" title="Home" value="home"></v-list-item>
          <v-list-item prepend-icon="mdi-account" title="My Account" value="account"></v-list-item>
          <v-list-item prepend-icon="mdi-account-group-outline" title="Users" value="users"></v-list-item>
        </v-list>
        
      </v-navigation-drawer>
      
      <v-app-bar :elevation="2" color="blue">
  <template v-slot:prepend>
    <v-app-bar-nav-icon @click="rail = !rail"></v-app-bar-nav-icon>
  </template>

  <v-app-bar-title>Application Bar</v-app-bar-title>
</v-app-bar>
       <v-main>
        <v-container fluid>
    <slot />
      </v-container >
      </v-main>
  </v-app>
   <v-card
    class="mx-auto"
    max-width="400"
  >
    <v-img
      class="align-end text-white"
      height="200"
      src="https://cdn.vuetifyjs.com/images/cards/docks.jpg"
      cover
    >
      <v-card-title>Top 10 Australian beaches</v-card-title>
    </v-img>

    <v-card-subtitle class="pt-4">
      Number 10
    </v-card-subtitle>

    <v-card-text>
      <div>Whitehaven Beach</div>

      <div>Whitsunday Island, Whitsunday Islands</div>
    </v-card-text>

    <v-card-actions>
      <v-btn color="orange" text="Share"></v-btn>

      <v-btn color="orange" text="Explore"></v-btn>
    </v-card-actions>
  </v-card>
</template>

<script setup>
const drawer = ref(true)
const rail = ref(true)
</script>

<style>

</style>