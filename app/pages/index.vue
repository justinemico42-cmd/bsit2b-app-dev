<template>
  <div>
    <h1>welcome to my nuxt app</h1>
  </div><br>
  <v-row>
   <v-col cols="12" md="3"> 
    <v-card color="blue" height="120px">

      <v-card-text>
        <v-row>
          <v-cols cols="6">
        <v-icon size="80">mdi-account circle</v-icon>
          </v-cols>
          <v-col cols="10">
            <v-row no-gutters>
              <v-col cols="15" class="text -h6 text-right">student</v-col>
              <v-col cols="12" class="text -h3 text-right">+450</v-col>
            </v-row>
          </v-col>
        </v-row>
      </v-card-text>
    </v-card>
   </v-col><br>
   

   <v-col cols="12" md="3"> 
    <v-card color="red" height="120px">
      
      <v-card-text>
        <v-row>
          <v-cols cols="6">
        <v-icon size="80">mdi-account circle</v-icon>
          </v-cols>
          <v-col cols="10">
            <v-row no-gutters>
              <v-col cols="15" class="text -h6 text-right">teacher</v-col>
              <v-col cols="12" class="text -h3 text-right">+450</v-col>
            </v-row>
          </v-col>
        </v-row>
      </v-card-text>

    </v-card>
   </v-col><br>

   <v-col cols="12" md="3"> 
    <v-card color="green" height="120px"></v-card>
   </v-col><br>
   <v-col cols="12" md="3"> 
    <v-card color="yellow" height="120px"></v-card>
   </v-col><br>
   </v-row>
</template>
<script lang="ts" setup>

</script>

